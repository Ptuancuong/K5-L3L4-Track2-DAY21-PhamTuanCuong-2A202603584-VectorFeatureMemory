# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Phạm Tuấn Cường · MSSV: 2A202603584 · Mã học viên (`--team`): hv2A202603584

Máy đo: CPU AMD Ryzen 7 5700X (8 lõi / 16 luồng), số lõi 16 luồng logic (Postgres ghim lõi 0–3, Qdrant ghim lõi 4–7), RAM 16 GB, hệ điều hành Windows 11 Pro (build 26300) + Docker Desktop (WSL2), compose dùng: `compose.yaml` (không thêm `compose.small.yaml`). Load generator chạy trên cùng máy. Không có container nào khác ngoài `d21lab-pg` và `d21lab-qdrant` khi đo.

Quy ước: mọi con số lấy từ `results/`. Ghi chú kỹ thuật: trên Windows, `localhost` phân giải sang `::1` trước và Docker Desktop không trả lời ở đó, nên psycopg treo khi kết nối. Tôi đặt biến môi trường `PGHOSTADDR=127.0.0.1` khi chạy `lab.py`. Không tệp frozen nào bị sửa.

## Phần A: ngân sách SLO

**A1.** Bảng chia ngân sách 100 ms (p99 từng bước, ước lượng):

| Bước trong luồng phê duyệt                                  |    Ước lượng (ms) | Lý do                                                                         |
| ---------------------------------------------------------------- | --------------------: | ------------------------------------------------------------------------------ |
| Mạng: POS/acquirer → switch → host phát hành và chiều về |                    20 | Nhiều chặng mạng, TLS, hàng đợi switch; phần không kiểm soát được |
| Kiểm tra thẻ, PIN/3DS, hạn mức, số dư (core banking)       |                    15 | Truy vấn OLTP có khoá                                                       |
| Rule engine (velocity, blacklist, MCC, quốc gia)                |                    10 | Luật in-memory, đọc vài feature                                            |
| Lấy feature + mã hoá giao dịch thành vector                 |                     5 | Tra feature store và tính 10 feature trước giao dịch                      |
| **Tra vector (kNN) + tính điểm từ nhãn hàng xóm**   | **≤ 25 (p99)** | Bước mới, phần lớn nhất còn lại sau các bước bắt buộc             |
| Model chấm điểm tổng hợp + quyết định                    |                    10 | GBM/NN nhỏ, kết hợp điểm kNN với điểm rule                             |
| Ghi log/audit (bất đồng bộ) + phản hồi                     |                     5 | Ghi đệm, không chặn đường chính                                        |
| Dự phòng (retry, GC, jitter)                                   |                    10 | Đuôi của các bước cộng dồn không đều                                |
| **Tổng**                                                  |         **100** |                                                                                |

Vì sao SLO đặt trên p99 chứ không phải trung bình: một lần phê duyệt gọi nhiều thành phần nối tiếp, nên độ trễ của cả luồng bị chi phối bởi đuôi của từng bước. Trung bình che đuôi. Ở `results/ramp.csv` với conc=16, trung bình chỉ 5,82 ms nhưng p99 tới 13,21 ms (gấp 2,3 lần); ở conc=32 thì mean 11,84 ms vẫn "trong ngân sách" nhưng p99 36,54 ms đã trượt. Với 2 000 giao dịch/giây, 1% chậm là 20 giao dịch mỗi giây rơi khỏi ngân sách và sang giám sát bất đồng bộ, đúng chỗ gian lận lọt qua (GUIDE 2.1).

**A2.** Exact kNN trên PaySim (`results/fraud.csv`, dòng `index=none`, 70 119 dòng × 10 chiều, 9 526 truy vấn, 1 client): **p50 = 8,66 ms, p99 = 10,15 ms**, recall 1,0, catch@1% 0,8915.

- Ở quy mô này exact vẫn nằm trong ngân sách 25 ms về độ trễ. Nhưng một truy vấn chiếm một lõi khoảng 8,7 ms, tức khoảng 115 QPS mỗi lõi. 2 000 TPS cần khoảng 17 lõi chỉ để quét tuần tự, nên không cần ANN về độ trễ nhưng rất cần về thông lượng. Cùng bảng, HNSW m=16 cho p99 0,83–0,84 ms (rẻ hơn 12 lần).
- Nhân số dòng lên, giả sử thời gian quét tuyến tính theo số dòng và chi phí cố định khoảng 0,6 ms (p50 của truy vấn HNSW): (25 − 0,6) / (10,15 − 0,6) × 70 119 ≈ 180 000 dòng. **Từ khoảng 150–200 nghìn dòng (10 chiều), exact trượt p99 25 ms ngay ở 1 client, nên ANN là bắt buộc.** Với vector 768 chiều, mỗi dòng đắt hơn khoảng 77 lần nên ngưỡng này rơi xuống vài nghìn dòng.

**A3.** Đầu gối trong `results/ramp.csv` và `results/ramp.png` (pg-hnsw, ef_search=40, Cohere 768 chiều): QPS tăng gần tuyến tính từ 1→4 client (599,8 → 2 234,3), sang 8 client chỉ thêm 26% (2 825,7, server dùng 3,78/4 lõi), từ 16 client trở đi QPS đi ngang hoặc giảm (2 751,3; 2 704,5; 2 640,8) trong khi p99 tăng vọt (13,21 → 36,54 → 64,51 ms). **Đầu gối ở khoảng 8 client, ~2 800 QPS**, do CPU 4 lõi của Postgres bão hoà (server_cores 3,94). Từ conc=32 trở lên thì p99 trượt 25 ms.

Kiểm `L=X*R` so với `conc`: cột `littles_L` = 1,00; 2,00; 4,00; 8,00; 16,01; 32,02; 64,12, khớp `conc` ở mọi mức. Định luật Little đúng với closed loop: sau đầu gối, client thêm vào chỉ làm dài hàng đợi (R tăng) mà X không tăng.

Số replica cho 2 000 TPS: một replica chịu được tối đa khoảng 2 750 QPS mà p99 vẫn ≤ 25 ms (conc=16: 2 751,3 QPS, p99 13,21 ms). Không nên vận hành sát đầu gối, nên tôi giới hạn mỗi replica ở 70% của 2 825,7 QPS, tức khoảng 1 980 QPS. ⌈2 000 / 1 980⌉ = **2 replica cho tải**, cộng 1 replica dự phòng (N+1, vì hệ thống cấp độ 3 không được ngừng ngoài kế hoạch), **tổng 3 replica** như máy này. Con số này áp dụng cho vector 768 chiều, ef_search=40, closed loop, nên đánh giá thấp đuôi thật (Phần E, mục 6).

## Phần B: index và đánh đổi

**B1.** Bảng cấu hình (`results/sweep.csv`, 8 client, 8 s/điểm; `results/pareto.png`):

| engine | `--opt` | build (s) | dung lượng (MB) | RAM (MB) | `--set` rẻ nhất đạt recall ≥ 0,90 | recall | QPS |
| --------------------------------- | -------------------------------------- | --------------: | -----------------------: | -------: | ---------------------------------------- | -----: | ------: |
| pg-hnsw (HNSW float32) | mặc định (m=16, ef_construction=64) | 53,5 | 371,1 (index) | 899,0 | ef_search=20 | 0,9061 | 4 268,2 |
| pg-halfvec (HNSW float16) | mặc định | 43,0 | 185,6 (index) | 895,9 | ef_search=40 | 0,9528 | 3 579,4 |
| pg-vchordrq (IVF + RaBitQ) | lists=300,build_threads=4 | 8,9 | 394,4 (index) | 913,9 | probes=10 | 0,9034 | 2 601,2 |
| qd-int8 (Qdrant HNSW + int8) | mặc định | 7,0 (+6,6 nạp) | 1 095 (đĩa collection) | 1 168,4 | ef=32 | 0,9045 | 4 248,0 |
| qd-binary (1 bit, oversampling 2) | mặc định | 4,0 | 635 | 724,6 | không đạt (trần 0,6547 ở ef=256) | – | – |
| qd-binary, oversampling=8 | mặc định | 4,0 | 635 | 724,6 | không đạt (0,8797 ở ef=128) | – | – |

Ghi chú: dung lượng pg là kích thước index (bảng 380,8 MB riêng), Qdrant là thư mục collection gồm vector gốc, bản nén và đồ thị.

- **VectorChord so với HNSW:** build nhanh hơn **6,0 lần** (8,9 s so với 53,5 s). IVF chỉ cần k-means 300 tâm cụm rồi gán, còn HNSW phải chèn từng điểm vào đồ thị với ef_construction=64 lần tìm kiếm. Cái giá: ở cùng mức recall khoảng 0,954, VectorChord probes=20 đạt 1 868,0 QPS, p99 10,10 ms, còn HNSW ef_search=40 đạt 3 087,9 QPS, p99 5,27 ms, tức **QPS thấp hơn 40%**. Đường cong của nó cũng dốc hơn (probes=1 recall chỉ 0,5066): mỗi probe thêm phải quét cả một cụm, trong khi đồ thị HNSW đi thẳng tới vùng lân cận. Dung lượng index không nhỏ hơn (394,4 so với 371,1 MB).
- **halfvec:** index giảm từ 371,1 xuống 185,6 MB (**−50%**). Ở ef_search=40, QPS tăng từ 3 087,9 lên 3 579,4 (**+16%**), p99 giảm từ 5,27 xuống 4,57 ms, recall chỉ giảm từ 0,9544 xuống 0,9528. QPS tăng vì mỗi lần tính khoảng cách đọc 1,5 KB thay vì 3 KB: ít trang 8 KB phải đọc từ shared_buffers hơn, ít cache miss hơn, và băng thông bộ nhớ là nút thắt của HNSW 768 chiều. Sai số float16 quá nhỏ so với khoảng cách giữa các hàng xóm nên thứ hạng gần như không đổi.
- **qd-binary** chạm trần recall do nén 1 bit/chiều, không phải do đồ thị. Tăng ef từ 16 lên 256 recall chỉ đi từ 0,6229 lên 0,6547. Tăng oversampling từ 2 lên 8 (rescore 80 ứng viên bằng vector gốc) nâng recall lên 0,87–0,88 nhưng vẫn dưới 0,90: thứ hạng theo mã 1 bit lệch đến mức hàng xóm thật nằm ngoài top-80.
- **Qdrant ở 8 client** chỉ dùng 2,2–2,8 lõi (`server_cores`), còn pg dùng 3,4–3,9 lõi. QPS của qd-int8 gần như phẳng từ ef=16 đến ef=64 (4 113–4 248). Tức là Qdrant chưa bão hoà, client Python/gRPC mới là giới hạn. Số QPS của Qdrant vì vậy là cận dưới.

**B2.** Bốn lần đo cùng điểm (cấu hình: `pg-hnsw` ef_search=40, cùng một index; `results/sweep.csv`, dòng 3 và 7–9): QPS 3 087,9 / 3 090,6 / 3 079,0 / 3 084,6, tức khoảng 3 079–3 091, chênh tối đa 0,4%. p99 5,26–5,27 ms. Recall 0,9544 cả 4 lần, vì đồ thị và tập truy vấn cố định nên kết quả tất định.

- Nhưng **đo lại trên index build lại thì dao động lớn hơn nhiều**. Ở B3 (`results/fraud.csv`), cùng HNSW m=16, ef_search=40, ba lần build cho recall 0,9725 / 0,9606 / 0,9363 (chênh 3,6 điểm) và catch 0,8727 / 0,8869 / 0,8679 (chênh 1,9 điểm), vì HNSW chọn tầng ngẫu nhiên.
- **Ngưỡng khác biệt đáng tin:** trên cùng index, QPS chênh dưới khoảng 2% là nhiễu (tôi dùng 5% để chừa cho nhiệt độ CPU và tải nền của Windows). Giữa hai cấu hình phải build riêng, recall chênh dưới khoảng 0,04 và catch dưới khoảng 0,02 chưa đáng tin nếu chỉ có 1 lần build. Phải build lại 3 lần và so khoảng dao động.

**B3.** Bảng PaySim (`results/fraud.csv`, k=10; 70 119 dòng bộ nhớ, 9 526 truy vấn gồm 4 526 gian lận). HNSW có 3 lần build cho mỗi cấu hình, ghi theo thứ tự lần 1 / lần 2 / lần 3:

| index | tham số | recall@k | fill | catch@1% | AUC | p99 (ms) |
| ----------------- | ------------ | -----------------------: | -------------: | -----------------------: | -----------------------: | ---------: |
| none (exact) | – | 1,0000 | 1,00 | 0,8915 | 0,9796 | 10,15 |
| hnsw m=16, efc=64 | ef_search=5 | 0,4833 / 0,4856 / 0,4571 | **0,50** | 0,8637 / 0,8756 / 0,8511 | 0,9640 / 0,9662 / 0,9599 | 0,73–0,75 |
| hnsw m=16, efc=64 | ef_search=10 | 0,9636 / 0,9498 / 0,9105 | 1,00 | 0,8665 / 0,8833 / 0,8537 | 0,9743–0,9777 | 0,78–0,80 |
| hnsw m=16, efc=64 | ef_search=40 | 0,9725 / 0,9606 / 0,9363 | 1,00 | 0,8727 / 0,8869 / 0,8679 | 0,9755–0,9783 | 0,83–0,84 |
| hnsw m=4, efc=16 | ef_search=10 | 0,8250 / 0,8537 / 0,7947 | 1,00 | 0,8800 / 0,8778 / 0,8416 | 0,9623–0,9774 | 0,73–0,76 |
| hnsw m=4, efc=16 | ef_search=40 | 0,8475 / 0,8819 / 0,8257 | 1,00 | 0,8900 / 0,8878 / 0,8692 | 0,9704–0,9789 | 0,76–0,80 |
| ivfflat lists=265 | probes=1 | 0,8783 | 1,00 | 0,8911 | 0,9775 | 0,80 |
| ivfflat lists=265 | probes=2 | 0,9775 | 1,00 | 0,8911 | 0,9790 | 0,97 |
| ivfflat lists=265 | probes=32 | 1,0000 | 1,00 | 0,8915 | 0,9796 | 4,37 |

- **B3a.** `hnsw.ef_search=5` có **fill = 0,50** ở cả 6 lần build. HNSW của pgvector chỉ giữ tối đa `ef_search` ứng viên trong hàng đợi kết quả. ef_search=5 < k=10 nên index trả tối đa 5 dòng và `LIMIT 10` chỉ nhận được 5. **Không có exception, không có warning**: SQL vẫn thành công, catch chỉ tụt nhẹ (0,8511–0,8756) nên dễ bị bỏ sót. Phát hiện trong production bằng metric **số dòng trả về / k** (fill, histogram theo truy vấn) với cảnh báo khi p1(fill) < 1. Kèm theo đó là canary recall: định kỳ chạy mẫu truy vấn bằng exact search và so khoảng cách.
- **B3b.** So với exact (recall 1, catch 0,8915):
  - (i) HNSW m=16 với `ef_search` nhỏ nhất (=5, kèm fill 0,5): recall giảm khoảng 0,52 điểm, catch chỉ giảm 1,6–4,0 điểm. Ở ef_search=10 (fill 1), recall 0,91–0,96 nhưng catch 0,854–0,883, tức giảm 0,8–3,8 điểm.
  - (ii) m=4: recall giảm 12–21 điểm (0,79–0,88), catch chỉ giảm 0,2–5 điểm. Lần build 1 của m=4 ef_search=40 có recall 0,8475 mà catch 0,8900, cao hơn cả ba lần m=16 ef_search=40 có recall 0,94–0,97.
  - Hai cách làm recall giảm **không** làm catch giảm như nhau, và recall không đơn điệu với catch. Chênh lệch giữa m=16 và m=4 (vài điểm catch) cũng nhỏ cỡ dao động giữa các lần build (1,9–3,6 điểm), nên không thể kết luận cấu hình nào bắt gian lận tốt hơn.
  - Cơ chế: gian lận PaySim tụ thành cụm rất chặt (chỉ TRANSFER/CASH_OUT, cờ "rút cạn tài khoản" 0,9755 ở gian lận, theo `bank-prepare`), và điểm dùng trọng số 1/(d + 0,001), nên hàng xóm trùng hoặc rất gần chiếm gần hết điểm. ANN thường bỏ sót các hàng xóm hạng 7–10 ở xa hơn, có trọng số nhỏ và cùng nhãn, nên điểm gần như không đổi. Catch chỉ giảm khi ANN bỏ sót hàng xóm gần nhất ở vùng biên trộn nhãn. IVFFlat probes=1 là ví dụ rõ: recall 0,8783 nhưng catch 0,8911 ≈ exact, vì hàng xóm gần nhất hầu như luôn nằm cùng cụm IVF với truy vấn.
  - **Kết luận cho hội đồng: đặt SLO trên cả hai, với vai trò khác nhau.** catch@1% FPR là SLO nghiệp vụ, đo offline trên tập replay có nhãn, mỗi lần đổi index và hằng tuần. Recall (cùng với fill) là guardrail kỹ thuật, đo online rẻ bằng canary exact. Recall không đủ một mình vì nó không dự đoán được catch. Nhưng chỉ dùng catch thì không thấy được lỗi kỹ thuật như fill < 1 trước khi nó ăn vào nghiệp vụ.
- **B3c.** p99 exact ở A2 là 10,15 ms, đã nằm trong ngân sách. ANN (HNSW p99 0,83 ms, IVFFlat probes=2 p99 0,97 ms với catch 0,8911) mua được: (1) **thông lượng**, khoảng 12 lần ít CPU mỗi truy vấn, tức ít replica hơn ở 2 000 TPS; (2) **khoảng trống ngân sách** cho các bước khác; (3) **khả năng mở rộng**. Ở 100 triệu giao dịch, exact tuyến tính là 100 000 000 / 70 119 ≈ 1 426 lần, tức p99 khoảng 14,5 s mỗi truy vấn, gấp 580 lần ngân sách. Vector 10 chiều float32 chỉ khoảng 4 GB, vừa RAM, nhưng mỗi truy vấn phải quét hết, nên không chia replica nào cứu được. HNSW tăng khoảng log N, và IVF với `lists` ≈ √N (khoảng 10 000) chỉ quét vài cụm, nên vẫn ở mức ms. Đổi lại là recall < 1 và chi phí build, mà B3b cho thấy hầu như không ảnh hưởng catch.
- **B3d.** Bộ nhớ là giao dịch đến step 327 (phân vị 70), truy vấn là giao dịch sau đó. Tỉ lệ gian lận PaySim tăng mạnh ở các tuần sau, nên truy vấn chứa nhiều ca gian lận mới (4 526 trên 9 526). Khi hồ sơ gian lận trong bộ nhớ "già" đi, kiểu gian lận mới không có hàng xóm có nhãn gần. Khi đó điểm do hàng xóm hợp lệ quyết định, và catch giảm âm thầm, không báo lỗi (cùng kiểu lỗi với fill < 1). Vì vậy cần luật độ tươi ở Phần D: ca gian lận vừa xác nhận phải tra được sau ≤ 2 s (đo được insert lag p99 0,093 s trên Qdrant). Ngoài ra cần cửa sổ trượt, giảm trọng số theo thời gian, theo dõi catch theo tuần, và với IVF thì train lại tâm cụm khi phân phối trôi. Lab không đo trực tiếp độ trôi theo tuần, vì luồng insert ở Phần D cùng phân phối với dữ liệu gốc.

## Phần C: lọc theo chi nhánh và RLS

Bảng Phần C (`results/branch.csv`, 180 000 dòng, 300 truy vấn, k=10, ef_search=40, 1 client). p99 ghi theo lần 1 / lần 2; fill và recall giống hệt giữa hai lần:

| chi nhánh (tỉ lệ) | chế độ | fill | recall | p99 (ms) | `foreign_rows` | `plan` |
| -------------------- | --------------------------------------- | -------------: | -----: | ------------: | ---------------: | ---------------------------------------- |
| 1 (9,78%) | post-filter | 0,39 | 0,3697 | 0,91 / 1,08 | 0 | HNSW index scan |
| 1 (9,78%) | iterative-strict | 1,00 | 0,9280 | 1,58 / 2,35 | 0 | HNSW index scan |
| 1 (9,78%) | iterative-relaxed | 1,00 | 0,9420 | 1,32 / 1,28 | 0 | HNSW index scan |
| 1 (9,78%) | exact-btree | 1,00 | 1,0000 | 8,21 / 6,44 | 0 | btree bitmap + sort |
| 1 (9,78%) | rls | 0,39 | 0,3697 | 3,42 / 3,16 | 0 | HNSW index scan |
| 1 (9,78%) | rls-iterative | 1,00 | 0,9280 | 4,04 / 3,65 | 0 | HNSW index scan |
| 1 (9,78%) | qdrant | 1,00 | 1,0000 | 3,28 / 1,54 | 0 | filtered HNSW (17 605 điểm) |
| 18 (1,04%) | post-filter | **0,04** | 0,0447 | 0,88 / 0,87 | 0 | HNSW index scan |
| 18 (1,04%) | iterative-strict | 1,00 | 0,9083 | 13,28 / 12,82 | 0 | HNSW index scan |
| 18 (1,04%) | iterative-relaxed | 1,00 | 0,9473 | 4,89 / 4,77 | 0 | HNSW index scan |
| 18 (1,04%) | exact-btree | 1,00 | 1,0000 | 1,79 / 1,80 | 0 | btree bitmap + sort |
| 18 (1,04%) | rls | **0,04** | 0,0447 | 3,13 / 3,17 | 0 | HNSW index scan |
| 18 (1,04%) | rls-iterative | 1,00 | 0,9083 | 14,80 / 16,09 | 0 | HNSW index scan |
| 18 (1,04%) | qdrant | 1,00 | 1,0000 | 2,77 / 1,35 | 0 | payload-index scan, exact (1 864 điểm) |
| 95 (0,20%) | post-filter / iterative-* / exact-btree | 1,00 | 1,0000 | 0,86–0,99 | 0 | btree bitmap + sort |
| 95 (0,20%) | rls / rls-iterative | 1,00 | 1,0000 | 3,10–3,69 | 0 | btree bitmap + sort |
| 95 (0,20%) | qdrant | 1,00 | 1,0000 | 2,20 / 1,50 | 0 | payload-index scan, exact (358 điểm) |

- **C1.** Fill kỳ vọng = ef_search × tỉ lệ chi nhánh / k: chi nhánh 1 là 40 × 0,0978 = 3,9 dòng → **0,39**, đo được 0,39. Chi nhánh 18 là 40 × 0,01036 = 0,41 dòng → **0,04**, đo được 0,04. **Khớp chính xác**: HNSW trả 40 ứng viên toàn ngân hàng, rồi `WHERE`/policy RLS loại ứng viên của chi nhánh khác. `rls` cho đúng số của `post-filter`, vì policy RLS cũng chỉ là bộ lọc sau index. Chi nhánh 95 kỳ vọng 0,008 nhưng đo được 1,00, vì planner không dùng HNSW (xem C2).
  - Giao dịch viên ở chi nhánh 1% nhìn thấy trung bình 0,4 giao dịch tương tự thay vì 10, phần lớn màn hình trống. Điểm gian lận tính trên 0 hoặc 1 hàng xóm, nên hoặc mặc định "không có lịch sử", hoặc nhiễu theo một nhãn. Gian lận ở chi nhánh nhỏ lọt qua mà không ai nhận ra.
  - Kiểm thử chỉ đếm "0 dòng của chi nhánh khác" báo đạt ở **mọi** dòng trong bảng, kể cả post-filter với fill 0,04: một kết quả rỗng thì tất nhiên không rò. Kiểm thử phải kiểm cả hai phía: `foreign_rows = 0` **và** fill = 1 **và** recall so với exact trong chi nhánh ≥ ngưỡng. Nếu không, một hệ thống "an toàn vì không trả gì" vẫn qua CI.
- **C2.** Ở chi nhánh nhỏ nhất (95, 358 dòng), mọi chế độ Postgres đều có plan `btree bitmap + sort`. Planner ước lượng `branch_id = 95` chỉ khớp khoảng 0,2% bảng, nên đọc 358 dòng qua btree rồi tính khoảng cách chính xác rẻ hơn đi đồ thị HNSW. Vì vậy recall = 1,0 (exact) và p99 dưới 1 ms. Ở chi nhánh 10% (17 605 dòng), exact-btree tốn p99 **8,21 / 6,44 ms**, p50 5,03 ms, gấp khoảng 5 lần iterative-relaxed (1,32 ms), dù vẫn trong 25 ms ở 1 client. Ở chi nhánh 1% (1 864 dòng), exact-btree chỉ 1,79 ms và nhanh hơn iterative-strict (13,28 ms).
  - **Luật chọn đường đề xuất:** số dòng chi nhánh N_b ≤ khoảng 5 000 (khoảng 3% bảng 180K) thì exact qua btree (recall 1, p99 < 2 ms). N_b lớn hơn thì HNSW + `iterative_scan = relaxed_order` + sắp xếp lại, với `ef_search` ≥ k. Chi nhánh rất lớn, khoảng 20% trở lên, thì cân nhắc partial index hoặc partition riêng. Luật nên đặt rõ ở tầng ứng dụng (hai câu SQL theo N_b), không phó mặc cho thống kê của planner.
- **C3.** `iterative-strict` bảo đảm thứ tự khoảng cách tuyệt đối trong lúc quét, còn `relaxed` cho phép trả kết quả hơi lệch thứ tự để quét ít ràng buộc hơn. Đo được: chi nhánh 1% strict có recall 0,9083, p99 13,28 ms, relaxed có recall 0,9473, p99 4,89 ms. Chi nhánh 10% strict 0,9280 và 1,58 ms, relaxed 0,9420 và 1,32 ms. Ở dữ liệu này relaxed vừa nhanh hơn (2,7 lần ở chi nhánh 1%) vừa có recall cao hơn: strict phải giữ thứ tự nên dừng sớm hơn trong giới hạn `hnsw.max_scan_tuples`, còn relaxed gom được nhiều ứng viên hơn rồi để truy vấn ngoài sắp xếp lại. Đổi lại, relaxed đổi tính đúng thứ tự lấy tốc độ. Vì vậy bắt buộc bọc trong `WITH c AS MATERIALIZED (...) SELECT ... ORDER BY d + 0`: `MATERIALIZED` chặn planner gộp CTE, `+ 0` chặn PG 17+ dùng lại thứ tự bên trong mà bỏ bước sort. Nếu quên, top-k trả về sai thứ tự: hàng xóm thứ 1 có thể không phải gần nhất, các `LIMIT` hay `DISTINCT ON` phía sau cắt sai, và phần hiển thị "giao dịch giống nhất" sai.
- **C4.** Kết quả `leak` (`results/leak-20261207-171249.json`, chi nhánh 18 làm người gọi, chi nhánh 1 làm request trước):

| phép thử | số dòng thấy | dòng chi nhánh khác | ý nghĩa |
| ------------------------------------------------------ | --------------: | ---------------------: | -------------------------------------------------------------------------------------------------------------------------------------- |
| analyst + SET LOCAL branch | 1 864 | 0 | Đường an toàn: role thường, ngữ cảnh gắn với transaction |
| analyst, quên đặt branch | 0 | 0 | Fail-closed: không có ngữ cảnh → 0 dòng, không phải cả bảng |
| pool: request trước SET (session), request sau quên | 17 605 | **17 605** | **Rò**: `app.branch_id` của chi nhánh 1 còn bám trên connection, request của chi nhánh 18 thấy toàn bộ chi nhánh 1 |
| view của superuser (security_invoker=false) | 180 000 | **178 136** | **Rò**: view chạy bằng quyền owner (superuser), bỏ qua RLS, thấy cả ngân hàng |
| view security_invoker=true | 1 864 | 0 | Cách sửa: view chạy bằng quyền người gọi |
| hàm SECURITY DEFINER (top-k) | 10 | **8** | **Rò**: top-k toàn ngân hàng, 8/10 hàng xóm thuộc chi nhánh khác |
| hàm SECURITY INVOKER (top-k) | 2 | 0 | Cách sửa đúng về rò rỉ, nhưng chỉ còn 2/10 dòng (lỗi fill của C1) |
| role BYPASSRLS (etl_job) | 180 000 | **178 136** | Đúng thiết kế cho ETL, nhưng là quyền đọc toàn ngân hàng, phải audit |

  Cả 8 phép thử đều `pass` (đúng kỳ vọng). Cách sửa và kiểm thử CI cho bốn đường lách (GUIDE 2.4):

1. **Connection pool.** Sửa: chỉ dùng `SET LOCAL` / `set_config('app.branch_id', b, true)` bên trong transaction (role và chi nhánh chết cùng transaction), và pool chạy `DISCARD ALL` khi trả connection. CI: trên cùng một connection, chạy request 1 với `set_config(..., false)` cho chi nhánh A, sau đó request 2 không đặt ngữ cảnh rồi đếm dòng, assert = 0. Kèm một lint chặn `set_config(...,'false')` hoặc `SET app.branch_id` không có `LOCAL` trong mã ứng dụng.
2. **View thường.** Sửa: mọi view trên bảng có RLS khai báo `WITH (security_invoker = true)`, và owner không phải superuser/BYPASSRLS. CI chạy SQL sau, phải trả 0 dòng:

   ```sql
   SELECT c.relname
   FROM pg_class c
   JOIN pg_depend d ON d.refobjid = 'tx_branch'::regclass
   JOIN pg_rewrite r ON r.oid = d.objid AND r.ev_class = c.oid
   WHERE c.relkind = 'v'
     AND NOT coalesce(c.reloptions @> '{security_invoker=true}', false);
   ```

   Thêm một kiểm thử hành vi: `SET ROLE analyst` với chi nhánh A rồi `SELECT` từ mọi view, assert `foreign = 0`.
3. **Hàm `SECURITY DEFINER`.** Sửa: mặc định `SECURITY INVOKER`. Nếu bắt buộc phải là DEFINER thì hàm tự lọc theo `current_setting('app.branch_id')`, có `SET search_path`, owner là role không BYPASSRLS. CI: `SELECT proname FROM pg_proc WHERE prosecdef AND pronamespace = 'public'::regnamespace` phải nằm trong allowlist đã review. Đồng thời gọi từng hàm bằng role analyst và assert không có `branch_id` khác.
4. **Role `BYPASSRLS`.** Sửa: ứng dụng chỉ chạy bằng role NOBYPASSRLS và không phải superuser. `etl_job` NOLOGIN, chỉ được gán cho tài khoản dịch vụ ETL có người chịu trách nhiệm, và ghi audit (pgaudit) mọi câu lệnh. CI: `SELECT rolname FROM pg_roles WHERE rolbypassrls OR rolsuper` phải đúng bằng allowlist `{postgres, etl_job}`, và `SELECT rolbypassrls OR rolsuper FROM pg_roles WHERE rolname = '<app_role>'` phải là `false`.

- **C5.** Cột `plan` của Qdrant: chi nhánh 1 (17 605 điểm) đi **filtered HNSW**, tức xấp xỉ, nhưng recall vẫn 1,0000 nhờ payload index tạo trước khi nạp, nên đồ thị có thêm liên kết theo `branch_id`. Chi nhánh 18 (1 864 điểm) và 95 (358 điểm) đi **payload-index scan (exact)**, vì số điểm khớp nhỏ hơn `full_scan_threshold` khoảng 2 560 vector (100 KB / (10 chiều × 4 B), `vlab/txstore.py`). Đây cùng ý tưởng với luật C2: lọc chọn ít thì quét chính xác qua index payload/btree, lọc chọn nhiều thì đi ANN có lọc. Khác biệt là Qdrant tự áp ngưỡng theo kích thước, còn Postgres phụ thuộc ước lượng của planner và tôi phải tự viết luật.
  - **Qdrant không có RLS**: filter chỉ có khi client tự gửi. Cơ chế đề xuất là một **search gateway** nội bộ, nắm giữ API key Qdrant duy nhất (mạng chỉ cho gateway gọi cổng 6334). Gateway nhận JWT của nhân viên, lấy claim `branch_id` đã ký, và **luôn** chèn `must: branch_id = <claim>` vào mọi request. Client không được gửi filter tự do. CI kiểm rằng mọi đường gọi Qdrant đi qua hàm `branch_scoped_search` của gateway (lint chặn `QdrantClient` ngoài module gateway), kèm phép thử rò như C4 (token chi nhánh A, assert `foreign = 0` và fill = 1).
  - **Cái giá:** thêm một dịch vụ trên đường nóng (thêm khoảng 1 chặng mạng, độ trễ và điểm hỏng), một bộ khoá/JWT phải xoay vòng, và gateway trở thành tài sản cấp độ 3 phải audit. Phương án thay thế là collection hoặc shard key riêng cho mỗi chi nhánh: cô lập vật lý mạnh hơn, nhưng 100 collection làm tốn RAM và tăng chi phí vận hành, và truy vấn liên chi nhánh (đội chống gian lận trung tâm) phải gọi nhiều lần.

## Phần D: cuộc đua giờ cao điểm

Dòng leaderboard tốt nhất (`results/leaderboard.csv`) và `results/race-hv2A202603584-qd-int8-20261207-172048.json` tương ứng: team `hv2A202603584`, engine `qd-int8`, build mặc định (`opt` = ""), `set` = `ef=64`. **QPS 4 485,4**, p99 6,87 ms, recall 0,9495, 0 ghost, 0 lỗi, `slo_met = True`, score 4 485,4. Đã dùng 1/3 lượt race (`results/race-attempts.csv`).

`insert_lag_p99_s`: 0,093 (p50 0,047, max 0,367) · `erasure_lag_p99_s`: 0,07 (p50 0,058, max 0,153) · `write_ratio`: 0,996 (2 995/3 000 insert, 239/240 khách, 656 dòng bị xoá). Server Qdrant dùng 3,5/4 lõi, `littles_L` 15,97 ≈ 16.

Năm câu giải thích, mỗi câu dẫn số đo Phần A–C:

1. **Không chọn pg-hnsw vì 16 client đã nằm sau đầu gối của Postgres.** Ramp A3 cho thấy pg-hnsw bão hoà ở khoảng 8 client (2 825,7 QPS, 3,78–3,94 lõi). Ở 16 client QPS không tăng (2 751,3) mà p99 gấp đôi (13,21 ms). Lượt dượt `churn-pg-hnsw-20261207-171910.json` (16 client, có ghi/xoá) xác nhận: 2 651,0 QPS, p99 14,92 ms. Đạt SLO nhưng chỉ bằng 59% QPS của Qdrant, và VACUUM sau lượt mất 30,58 s.
2. **Chọn int8 chứ không chọn binary.** B1: qd-binary chạm trần recall 0,6547 (oversampling 2) và 0,8797 (oversampling 8), không bao giờ đạt 0,90. Int8 giữ thứ hạng đủ tốt để rescore 2 lần oversampling cho recall 0,9498 ở ef=64. Qdrant chạy trên 4 lõi riêng (4–7), không tranh CPU với Postgres.
3. **Chọn ef=64 chứ không chọn ef=32 dù ef=32 rẻ hơn.** Sweep qd-int8: ef=32 có recall 0,9045, và dượt `churn-qd-int8-20261207-171547.json` cho recall 0,9035, chỉ cách ngưỡng 0,0035. B2/B3 cho thấy recall dao động tới 0,036 giữa các lần build, nên giảng viên build lại có thể trượt. ef=64 cho recall 0,9528 (dượt) và 0,9495 (race), biên khoảng 0,05, mà QPS chỉ mất khoảng 2% (4 723,6 so với 4 818,3 khi dượt). Lý do QPS gần như không đổi: ở sweep 8 client, Qdrant chỉ dùng 2,2–2,4 lõi, nên client mới là giới hạn chứ không phải ef.
4. **Biên an toàn về độ trễ và độ tươi rất rộng.** p99 6,87 ms so với ngưỡng 25 ms (biên 3,6 lần). Insert lag p99 0,093 s so với 2 s. Upsert với `wait=True` vào segment ghi của Qdrant, còn pg-hnsw dượt là 0,497 s vì phải chèn vào đồ thị trong trang 8 KB. Cấu hình không sát ngưỡng nào nên chịu được máy khác hoặc tải nền khác.
5. **Recall 0,95 đủ cho nghiệp vụ, và lọc chi nhánh không phá ngân sách.** B3b cho thấy catch@1% gần như không nhạy với recall trên khoảng 0,85 (IVFFlat recall 0,8783 đã đạt catch 0,8911 ≈ exact), nên trả thêm QPS để lên recall 0,99 không đáng. Lượt đua không đo lọc chi nhánh, nhưng Phần C cho thấy Qdrant có payload index giữ fill 1,00, recall 1,0000 và p99 ≤ 3,28 ms ở cả ba cỡ chi nhánh. Thêm filter vào đường production không làm trượt 25 ms, khác với pg post-filter (fill 0,04).

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

Lựa chọn: **kết hợp**. Postgres sẵn có là nguồn gốc dữ liệu (bảng giao dịch, bảng lineage `customer_id → vector_id`, RLS, audit, backup). Qdrant là index phục vụ trên đường phê duyệt, chỉ truy cập qua search gateway. pgvector HNSW được giữ làm đường dự phòng đã đo đạt SLO.

1. **Số đo** (máy 8 lõi, `results/`): cấu hình chọn `qd-int8 ef=64` dưới 16 client, ghi 50/s và xoá 4 khách/s, cho **p99 6,87 ms, 4 485,4 QPS, recall 0,9495**, 0 ghost. Sweep ở recall ≥ 0,90 đạt 4 248,0 QPS (ef=32). catch@1% trên PaySim là 0,868–0,887 với HNSW m=16 ef_search=40 (3 lần build), so với 0,8915 của exact. Lưu ý đây là catch của HNSW trong Postgres, cùng họ thuật toán; catch chưa đo riêng trên Qdrant. Fill ở chi nhánh 1%: **0,04** nếu dùng pgvector post-filter hoặc RLS thuần, **1,00** với Qdrant payload index, iterative scan hoặc btree.
2. **Cô lập chi nhánh:**
   - Trong Postgres là RLS fail-closed với role `analyst` NOBYPASSRLS và `SET LOCAL` theo transaction. Đã kiểm 8 phép thử, trong đó có 4 đường lách: pool, view owner, SECURITY DEFINER, BYPASSRLS. Ba đường đầu cho rò 17 605 / 178 136 / 8 dòng khi cố ý cấu hình sai, và mỗi đường có kiểm thử CI (C4).
   - Trong Qdrant là gateway chèn filter từ claim JWT (C5).
   - Rủi ro còn lại: (a) Qdrant không có cơ chế cô lập ở tầng dữ liệu, nên một lỗi ở gateway hoặc một key bị lộ là rò toàn ngân hàng; (b) role ETL BYPASSRLS; (c) kiểm thử "0 dòng lạ" vẫn đạt khi fill = 0,04, nên CI phải kiểm cả fill và recall.
3. **Dữ liệu nhạy cảm và quyền xoá:**
   - Lịch sử giao dịch và thông tin thẻ là dữ liệu cá nhân nhạy cảm (NĐ 356/2025, Điều 4 khoản 1 điểm k), nên phải phân quyền hạn chế truy cập (Điều 4 khoản 2). Tôi coi embedding của giao dịch vẫn là dữ liệu cá nhân: nó tính từ giao dịch của một khách, có lineage tới `customer_id`, và dữ liệu mã hoá vẫn là dữ liệu cá nhân (Luật 91/2025, Điều 12 khoản 1). Nó không phải dữ liệu đã khử nhận dạng theo Điều 2 khoản 1.
   - Quyền xoá theo Luật 91, Điều 4 khoản 1 điểm d và Điều 14 khoản 1, trong hạn 20 ngày (NĐ 356, Điều 5 khoản 4). Cơ chế: tra bảng lineage theo `customer_id` → xoá mọi `vector_id` trong Qdrant và Postgres trong cùng một job có log. Đo được **erasure_lag_p99 0,07 s** (race), so với 20 ngày, nên **nút thắt nằm ở quy trình** (xác minh yêu cầu, tìm mọi bản sao trong backup, log, replica, snapshot, hệ thống downstream), không ở kỹ thuật.
   - Xoá logic chưa phải biến mất khỏi đĩa. Postgres để lại dead tuple cho tới VACUUM: sau churn còn 656 dead rows, VACUUM mất 30,58 s. Ngay cả sau VACUUM, trang chỉ được tái sử dụng chứ không bị ghi đè, và WAL cùng backup vẫn giữ bản cũ. Qdrant chỉ đánh dấu xoá, rồi optimizer gộp segment mới loại bỏ vật lý.
   - Để đáp ứng "biện pháp an toàn, chặn khôi phục trái phép" (Luật 91, Điều 14 khoản 3): mã hoá đĩa và backup, đặt thời hạn sống cho backup và WAL archive ngắn hơn hạn xử lý, VACUUM hoặc rebuild collection định kỳ, và ghi biên bản thời điểm bản sao cuối cùng hết hạn.
   - **Được giữ lại** khi thuộc Điều 14 khoản 2, dẫn chiếu Điều 19, ví dụ giao dịch liên quan ca gian lận đang điều tra (phòng chống tội phạm, Điều 19 khoản 1 điểm b) hoặc khi luật chuyên ngành bắt lưu hồ sơ. Khi đó vector **rời khỏi index phục vụ** và chuyển sang bảng lưu giữ pháp lý trong Postgres, chỉ role điều tra đọc được, có log. Ngân hàng thông báo lý do cho khách theo Điều 14 khoản 5.
4. **Vận hành theo TT 09/2020** (cần xác minh văn bản sửa đổi):
   - **Cấp độ:** đường phê duyệt thẻ chạy 24/7, không chấp nhận ngừng ngoài kế hoạch, nên là **cấp độ 3** (Điều 5 khoản 4 điểm c); cấp độ 4 nếu từ 10 triệu khách trở lên (khoản 5 điểm b). Hệ thống lấy cấp độ cao nhất của các thành phần (khoản 7), nên Qdrant và gateway cũng mang cấp này.
   - **Loại thông tin và mã hoá:** vector là thông tin cá nhân về giao dịch (Điều 4 khoản 3). Tôi đề xuất xếp thêm vào thông tin hạn chế tiếp cận, tức thông tin bí mật (khoản 4), nên **mã hoá khi lưu và khi truyền** (Điều 8 khoản 3: TLS giữa gateway và Qdrant, mã hoá volume), cộng phương án chống thất thoát dữ liệu (khoản 4).
   - **Sao lưu (Điều 22):** Postgres sao lưu tự động trong 24 giờ, đưa ra nơi khác trước ngày làm việc kế tiếp, thử khôi phục hằng năm. Qdrant có thể dựng lại từ Postgres: build 95K vector mất 6–7 s nạp + 6–7 s index (`results/state.json`), nên snapshot chỉ để rút ngắn thời gian khôi phục.
   - **Log (Điều 26):** đăng nhập, thay đổi cấu hình, truy cập dữ liệu, lỗi và hiệu năng (p99, fill, recall canary); 3 tháng trực tuyến tập trung, 1 năm sao lưu; admin không sửa được log của mình; đồng bộ thời gian.
   - **Tài khoản (Điều 28, 30):** tài khoản dịch vụ của gateway và `etl_job` gán cho người chịu trách nhiệm; admin đi qua máy trung gian, có giới hạn thời gian; quyền tối thiểu.
   - **Thêm Qdrant là thêm một hệ thống,** nên phải làm thêm: tài liệu thiết kế an toàn và báo cáo kiểm thử được duyệt (Điều 37), quản lý thay đổi có phương án khôi phục (Điều 41), kiểm tra an toàn trước khi lên production (Điều 42), dự phòng thay thế trong 4 giờ (Điều 49–52), tách môi trường dev, test và prod (Điều 20 khoản 3).
5. **Rollback:** gateway có feature flag chọn backend. Nếu catch@1% trên tập replay hằng ngày giảm quá 0,02 (ngưỡng nhiễu ở B2) sau khi đổi index, tôi chuyển flag về pgvector HNSW. Index này luôn được giữ ấm và đã đo đạt SLO dưới cùng tải (2 651,0 QPS, p99 14,92 ms, recall 0,954), nên việc chuyển mất vài giây. Đổi cấu hình Qdrant làm trên collection mới rồi đổi alias, nên quay lại cũng chỉ là đổi alias. Dựng lại từ đầu mất khoảng 1 phút cho 95K vector (HNSW Postgres 53,5 s). Ở quy mô thật thì lâu hơn nhiều, nên luôn giữ index cũ tới khi qua hết giai đoạn theo dõi.
6. **Giới hạn của bằng chứng:**
   - PaySim là dữ liệu mô phỏng, và catch đo bằng HNSW của pgvector chứ không trên Qdrant.
   - Cohere 100K là văn bản Wikipedia, chỉ là proxy độ khó, không phải phân phối giao dịch.
   - Closed loop 16 client đánh giá thấp đuôi (coordinated omission), trong khi giao dịch thẻ thật là open loop.
   - 95–100K vector nằm gọn trong RAM, còn ở quy mô hàng trăm triệu thì index, RAM và thời gian build khác hẳn.
   - Load generator chạy cùng máy, và QPS của Qdrant bị client giới hạn (2,2–2,4 lõi server ở sweep).
   - Mỗi số chỉ đo 1–4 lần trên một máy Windows/WSL2.

## Ghi chú dùng AI

Công cụ: Claude Code (Anthropic, model Claude Opus 5.5). Dùng vào:

- Đọc tài liệu lab và mã `lab.py`/`vlab/`.
- Gỡ lỗi kết nối psycopg treo do `localhost` phân giải sang IPv6.
- Chọn cấu hình đua `qd-int8 ef=64`

Cách kiểm lại: mọi con số trong báo cáo được đối chiếu với `results/*.csv` và `results/*.json` do `lab.py` sinh. Các phép tính tay (fill kỳ vọng, ngưỡng quy mô, số replica) được tính lại từ số đo. Điều khoản pháp lý lấy theo `docs/LEGAL_NOTES.md` và cần đối chiếu bản chính thức. Không sửa tay tệp nào trong `results/`.
