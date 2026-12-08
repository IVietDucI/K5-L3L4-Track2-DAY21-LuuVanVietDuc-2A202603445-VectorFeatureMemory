# Báo cáo Lab 21 — Tra giao dịch tương tự trong luồng phê duyệt thẻ

**Họ tên** Lưu Văn Việt Đức · **MSSV và mã học viên** `2A202603445`

**Máy đo** Intel Core i7-11800H, 8 nhân vật lý và 16 luồng logic, Windows, Python 3.12.10, Docker Desktop/WSL2. Windows nhận 7,71 GiB RAM và Docker nhận 3,68 GiB RAM. Benchmark dùng `compose.yaml`, ghim 4 CPU logic cho mỗi engine. Bộ sinh tải và Docker chạy trên cùng máy.

## Phần A: ngân sách SLO

**A1. Phân bổ 100 ms.** Các giá trị dưới đây là ngân sách thiết kế cho luồng phê duyệt.

| Bước | Ngân sách (ms) | Lý do |
|---|---:|---|
| Truyền nhận qua mạng | 15 | Dành thời gian nhận yêu cầu và trả phản hồi. |
| Xác thực và giải mã | 10 | Xác minh yêu cầu trước khi cho phép xử lý. |
| Áp dụng quy tắc nghiệp vụ | 15 | Tra và kiểm tra các quy tắc phê duyệt. |
| Tra cứu vector | 25 | Giới hạn đuôi độ trễ của bước lấy hàng xóm tương tự. |
| Tính điểm và ra quyết định | 25 | Dành thời gian tổng hợp tín hiệu và tính kết quả. |
| Ghi log | 10 | Ghi dấu vết giao dịch và quyết định. |
| **Tổng** | **100** | |

Đặt SLO tra cứu ở **p99 ≤ 25 ms** để theo dõi phần đuôi phân phối. Ở 2.000 lượt tra/giây, 1% tương ứng khoảng 20 lượt/giây. Giá trị trung bình có thể che khuất nhóm yêu cầu chậm. Ngân sách trong bảng là mục tiêu cho từng bước. p99 của toàn luồng cần được đo riêng từ đầu đến cuối.

**A2. Exact search.** Với một client và 70.119 giao dịch PaySim trong bộ nhớ (`step ≤ 327`, 10 chiều, theo đầu ra `lab.py fraud`), exact kNN đạt p50 **11,441 ms**, p99 **20,339 ms** và recall **1,0000** (`results/fraud.csv`, dòng 2). Exact đáp ứng 25 ms trong điều kiện đã đo. Nếu độ trễ tăng tuyến tính theo số dòng ở cùng phần cứng, chiều vector và tải, ngưỡng 25 ms tương ứng với khoảng **86 nghìn dòng** (70.119 × 25 / 20,339). Đây là ngoại suy để chọn quy mô kiểm tra tiếp.

**A3. Đầu gối và số replica.** Với `pg-hnsw`, `ef_search=40`, QPS đạt **2.319,8** ở 16 client rồi giảm còn **2.214,2** ở 32 client, trong khi p99 tăng từ **15,09** lên **34,30 ms**. Đầu gối nằm quanh mức 16 client, với CPU phía máy chủ gần mức được cấp (**3,92/4** lõi). Kiểm định luật Little tại mức này cho L = 2.319,8 × 6,90 / 1.000 ≈ **16,01**, gần 16 client. Các mức 1, 2, 4, 32 và 64 cho L lần lượt là **1,00 / 2,00 / 4,00 / 32,04 / 64,30**. Mức 8 có L = **7,94** và 8 lỗi ở lượt chính. Lượt kiểm riêng mức 8 có L = **8,01**, 0 lỗi (`results/ramp.csv`, dòng 14–21).

Nếu mỗi giao dịch gọi tra vector một lần, tải chỉ đọc giống benchmark và mỗi replica có năng lực tương đương, làm tròn lên 2.000 / 2.319,8 cho kết quả **1 replica**. Thiết kế thực tế cần tính thêm ghi/xoá đồng thời, tải đột biến và dự phòng. Đọc ngưỡng từ CSV vì các dòng `nan` cũ làm trục p99 của `results/ramp.png` hiển thị theo nhãn phân loại.

## Phần B: index và đánh đổi

**B1. So sánh index.** Bảng lấy điểm có QPS cao nhất đạt recall ≥ 0,90 trong các lượt sạch lỗi của hai engine PostgreSQL. Dòng Qdrant là điểm đạt recall với `ef` thấp nhất đã đo, kèm giới hạn của lượt tải. Các phép đo tải dùng 8 client, 8 giây mỗi điểm.

| Engine | `--opt` | Build (s) | `size_mb` | `mem_mb` | Tham số tìm kiếm | Recall@10 | QPS | p99 (ms) | Lỗi |
|---|---|---:|---:|---:|---|---:|---:|---:|---:|
| `pg-hnsw` | `""` | 68,5 | 371,1 | 837,8 | `ef_search=20` | 0,9044 | 2.273,8 | 9,60 | 0 |
| `pg-vchordrq` | `""` | 32,8 | 394,4 | 978,3 | `probes=10` | 0,9023 | 1.363,5 | 23,10 | 0 |
| `qd-int8` | `""` | 25,1 | 755,0 | 821,4 | `ef=32` | 0,9061 | 1.697,8 | 9,19 | 8 |

Nguồn bảng: `results/sweep.csv`, dòng 3, 14 và 19. Đường Pareto nằm trong `results/pareto.png` và có gộp các lượt lặp B2 của HNSW.

VectorChord build mất khoảng **48%** thời gian HNSW ở hai lượt trên. Tại các điểm được chọn, VectorChord có QPS thấp hơn, p99 cao hơn và index lớn hơn. HNSW tìm theo đồ thị và điều chỉnh phạm vi bằng `ef_search`. VectorChord dùng IVF kết hợp RaBitQ và điều chỉnh số cụm được xét qua `probes`. Với Qdrant, recall đến từ lượt truy vấn tuần tự. QPS và p99 bảng trên đến từ lượt tải có lỗi client sẵn sàng muộn, do đó khó so ngang với các lượt sạch. `size_mb` của PostgreSQL là kích thước index, còn Qdrant là dung lượng lưu trữ tại lúc ghi số. Về lý thuyết, `halfvec` giảm một nửa số byte của thành phần vector khi chuyển float32 sang float16. Tổng dung lượng index còn gồm cấu trúc phụ. Cải thiện cache và băng thông có thể giúp QPS, nhưng chưa có phép đo `pg-halfvec` trong bài.

**B2. Dao động giữa các lượt.** Ba lượt `pg-hnsw` tại `ef_search=40` đều có recall **0,9540**. QPS lần lượt là **1.172,1 / 2.040,4 / 2.144,8** (`results/sweep.csv`, dòng 8–10). Biên độ **972,7 QPS** bằng khoảng **54,5%** QPS trung bình của ba lượt. Dùng mức xấp xỉ **55%** làm mốc thận trọng cho một so sánh sơ bộ từ dữ liệu này. Nếu chênh lệch nhỏ hơn mức dao động quan sát, cần đo lặp cả hai cấu hình trong điều kiện tương đương trước khi xếp hạng. Mốc này là quy tắc thực nghiệm, chưa phải ngưỡng có ý nghĩa thống kê.

**B3. PaySim.** Bảng ghi min–max theo ba lần build HNSW ở cùng tham số. Exact và IVFFlat là các điểm đo đơn.

| Index | Tham số | Recall@10 | Fill | Catch@1% | AUC | p99 (ms) |
|---|---|---:|---:|---:|---:|---:|
| Exact | `index=none` | 1,0000 | 1,0000 | 89,15% | 0,9796 | 20,339 |
| HNSW m=16 | `ef_search=5` | 0,4780–0,4889 | 0,5005–0,5006 | 86,88–89,35% | 0,9632–0,9677 | 1,523–1,814 |
| HNSW m=16 | `ef_search=40` | 0,9564–0,9783 | 1,0000 | 87,94–88,84% | 0,9775–0,9791 | 1,941–3,686 |
| HNSW m=4 | `ef_search=5` | 0,4296–0,4476 | 0,5003–0,5005 | 82,99–86,68% | 0,9535–0,9602 | 1,358–1,525 |
| HNSW m=4 | `ef_search=40` | 0,8148–0,8497 | 1,0000 | 87,67–88,44% | 0,9760–0,9778 | 1,437–1,521 |
| IVFFlat | `lists=265, probes=1` | 0,8765 | 0,9992 | 89,57% | 0,9773 | 1,567 |

Nguồn bảng: `results/fraud.csv`, dòng 2–34, nhóm theo `index`, `build` và `setting`.

- **B3a.** Với HNSW, `ef_search=5` nhỏ hơn `k=10`, giới hạn tập ứng viên và khiến fill chỉ khoảng 0,50. Với IVFFlat, `probes=1` chỉ tìm trong một cụm nên một số truy vấn trả thiếu, fill là **0,9992**. Phép đo vẫn sinh kết quả. Để phát hiện tình trạng này khi vận hành, theo dõi fill và tỷ lệ truy vấn trả dưới k.
- **B3b.** Ở cùng `ef_search=40`, giảm m từ 16 xuống 4 đẩy khoảng recall từ **95,64–97,83%** xuống **81,48–84,97%**, nhưng hai khoảng catch vẫn chồng lấp. Với `m=16, ef_search=5`, recall chỉ còn **47,80–48,89%** trong khi catch đạt **86,88–89,35%**. Biến động catch giữa ba build ở điểm này là **2,47 điểm phần trăm**. Recall tính cả danh sách hàng xóm còn điểm rủi ro cân theo khoảng cách, nên mất hàng xóm ít ảnh hưởng tới điểm có thể làm recall giảm mạnh mà catch ít đổi. Nên đặt mục tiêu cho cả recall để giám sát chất lượng truy xuất và catch tại FPR cố định để kiểm tra tác dụng nghiệp vụ.
- **B3c.** Exact đã đạt 25 ms trong phép đo PaySim hiện tại. IVFFlat `probes=1` giảm p99 từ **20,339 xuống 1,567 ms** và đổi lại mất recall. Ở quy mô 100 triệu giao dịch, chi phí quét exact tăng theo số vector. Nếu lấy phép nhân tuyến tính rất thô từ A2, p99 vào khoảng **29 giây**. Quy mô đó cần thử ANN và đo lại cùng độ trễ, recall, catch và chi phí tài nguyên.
- **B3d.** Tỷ lệ gian lận PaySim tăng từ **0,225% tuần 0** lên **2,815% tuần 4**, khoảng **12,5 lần** (`data/paysim/paysim-stats.json`, `fraud_rate_by_week`). Độ trôi này làm dữ liệu và ngưỡng điểm cũ dễ mất tính đại diện. Giới hạn insert lag p99 **2 giây** hỗ trợ đưa tín hiệu mới vào tìm kiếm sớm. Vẫn cần theo dõi catch theo các cửa sổ thời gian để kiểm tra chất lượng.

## Phần C: lọc theo chi nhánh và RLS

Bảng tổng hợp 21 dòng trong `results/branch.csv` (dòng 2–22). Mỗi ô lần lượt ghi **fill / recall / p99 (ms)**. Cả 21 dòng có `foreign_rows=0`.

| Chế độ | CN 1 · 9,78% | CN 18 · 1,04% | CN 95 · 0,20% |
|---|---|---|---|
| `post-filter` | 0,389 / 0,3617 / 3,458 | 0,045 / 0,0440 / 6,209 | 1 / 1 / 1,508 |
| `iterative-strict` | 1 / 0,8920 / 3,490 | 1 / 0,8760 / 26,127 | 1 / 1 / 1,375 |
| `iterative-relaxed` | 1 / 0,9053 / 3,294 | 1 / 0,9380 / 8,225 | 1 / 1 / 1,921 |
| `exact-btree` | 1 / 1 / 13,685 | 1 / 1 / 5,460 | 1 / 1 / 1,866 |
| `rls` | 0,389 / 0,3617 / 5,843 | 0,045 / 0,0440 / 5,071 | 1 / 1 / 4,588 |
| `rls-iterative` | 1 / 0,8920 / 7,381 | 1 / 0,8760 / 26,147 | 1 / 1 / 4,821 |
| `qdrant` | 1 / 1 / 8,693 | 1 / 1 / 3,805 | 1 / 1 / 2,986 |

- **C1.** Với `ef_search=40` và `k=10`, fill kỳ vọng khi lọc sau HNSW xấp xỉ **0,391** ở CN 1 và **0,042** ở CN 18. Fill đo được của `post-filter` và `rls` lần lượt là **0,389** và **0,045**. Ở CN 18, danh sách thường rất ngắn hoặc rỗng. Chỉ số 0 dòng ngoài phạm vi cho biết khả năng cô lập trong phép đo, còn fill và recall cho biết người dùng có nhận đủ kết quả hữu ích hay không.
- **C2.** PostgreSQL dùng HNSW cho các chế độ ANN ở CN 1 và 18, còn CN 95 chọn `btree bitmap + sort` và trả đủ với recall 1. Ở CN 1, exact có p99 **13,685 ms**. Có thể ưu tiên exact khi số ứng viên theo chi nhánh đủ nhỏ và p99 còn trong ngân sách. Với chi nhánh lớn, đo ANN có lọc lặp để chọn điểm đạt cả p99 và fill. Chọn ngưỡng theo số ứng viên tuyệt đối và tải thực tế.
- **C3.** Tại CN 18, relaxed và strict đều đủ fill. Relaxed đạt recall **0,9380** và p99 **8,225 ms**, còn strict đạt **0,8760** và **26,127 ms** trong lượt này. Với relaxed, bước sắp xếp ngoài CTE đã materialize đưa các ứng viên về thứ tự khoảng cách trước khi trả kết quả. Nếu bỏ bước này, vị trí trong danh sách có thể sai thứ tự. Số đo là của một lượt ở 300 truy vấn trên một client.
- **C4.** Chưa có `results/leak-*.json` để báo kết quả tám phép thử. Bảng dưới đây ghi các biện pháp phòng ngừa và kiểm thử CI đề xuất.

  | Rủi ro | Biện pháp phòng ngừa | Điều kiện CI cần xác nhận |
  |---|---|---|
  | Pool kết nối | Đặt ngữ cảnh chi nhánh trong phạm vi giao dịch. | Yêu cầu tiếp theo thiếu ngữ cảnh nhận 0 dòng. |
  | View | Dùng quyền người gọi cho view phục vụ ứng dụng. | Role ứng dụng chỉ thấy dữ liệu thuộc chi nhánh được cấp quyền. |
  | Hàm đặc quyền | Dùng quyền người gọi cho hàm truy vấn và giới hạn quyền gọi hàm quản trị. | Role dịch vụ chỉ có quyền gọi các hàm trong danh sách cho phép. |
  | Role đặc quyền | Tách role ETL/quản trị khỏi role dịch vụ và cấp quyền tối thiểu. | Role dịch vụ không có quyền bỏ qua RLS. |
- **C5.** Qdrant dùng filtered HNSW tại CN 1 (**17.605** điểm khớp), và quét exact qua payload index tại CN 18 và 95 (**1.864** và **358** điểm), theo ngưỡng khoảng **2.560** vector ghi trong cột `plan`. Đề xuất để dịch vụ xác thực suy ra `branch_id` từ phiên người dùng và luôn chèn filter ở tầng truy cập dữ liệu. Khách gọi API chỉ được truy cập dịch vụ trung gian. Chi phí là thêm logic phân quyền cùng kiểm thử và giám sát tại tầng này.

## Phần D: cuộc đua giờ cao điểm

Lượt chính thức lúc **06:52:48 ICT ngày 08/12/2026** dùng `team=2A202603445`, `pg-vchordrq`, build mặc định, `probes=20`. Kết quả là **1.373,8 QPS**, recall **0,9565**, **0 lỗi**, **0 ghost hit**, insert lag p99 **0,101 s**, erasure lag p99 **0,083 s** và write ratio **99,58%** (2.995/3.000 insert, 239/240 lượt xoá khách hàng). Lượt đạt **5/6**. p99 truy vấn **34,11 ms** vượt trần 25 ms, nên `slo_met=False` và `score=0`. Đây là kết quả trên máy đo. Điểm và thứ hạng xét theo quy trình chạy lại của giảng viên. Nguồn: `results/leaderboard.csv`, dòng 2, và `results/race-2A202603445-pg-vchordrq-20261208-065248.json`.

1. Ramp HNSW ở A3 cho thấy khi tăng từ 16 lên 32 client, p99 tăng từ **15,09 lên 34,30 ms**, nên p99 toàn lượt là tiêu chí quan trọng khi cân nhắc cấu hình (`results/ramp.csv`, dòng 18–19).
2. VectorChord build trong **32,8 s** so với **68,5 s** của HNSW. Mức build ngắn hơn giúp rút thời gian dựng index trong môi trường đã đo (`results/sweep.csv`, dòng 3 và 14).
3. Tại B1, tăng VectorChord từ `probes=10` lên `20` nâng recall từ **0,9023 lên 0,9533**. Dư địa recall lớn hơn là lý do ưu tiên kiểm cấu hình `20` dưới tải hỗn hợp (`results/sweep.csv`, dòng 14–15).
4. Trong hai lượt dượt VectorChord không lỗi, `probes=20` có p99 **31,82 ms** và recall **0,9565**, còn `probes=10` có p99 **42,45 ms** và recall **0,9056**. Kết quả này củng cố lựa chọn `20`, dù cấu hình vẫn chưa đạt p99 (`results/churn-pg-vchordrq-20261208-062058.json` và `results/churn-pg-vchordrq-20261208-064716.json`).
5. Ở CN 18, RLS mặc định có fill **0,045**, còn RLS lặp đạt fill **1**. Vì vậy, lựa chọn engine cho lượt đua vẫn phải đi kèm thiết kế và kiểm chứng đường tìm kiếm theo chi nhánh (`results/branch.csv`, dòng 13–14).

## Phần E: memo kiến trúc cho hội đồng rủi ro

**Đề xuất:** dùng PostgreSQL hiện có và đánh giá VectorChord tiếp ở môi trường thử nghiệm trước khi triển khai. Cách này giữ phân quyền, kiểm toán và quản trị sao lưu trong cùng hệ quản trị. Lượt race còn trượt ngưỡng p99.

1. **Bằng chứng.** Trên Cohere, race đạt **1.373,8 QPS**, recall **0,9565** và p99 **34,11 ms** (`results/leaderboard.csv`, dòng 2). Kết quả PaySim của exact là **catch@1% = 89,15%** (`results/fraud.csv`, dòng 2). Chưa đo catch trực tiếp cho VectorChord dự đua. Tại CN 18, RLS mặc định có fill **0,045**, còn RLS lặp đạt **1** (`results/branch.csv`, dòng 13–14).
2. **Cô lập.** Dùng PostgreSQL RLS, role dịch vụ quyền tối thiểu và ngữ cảnh chi nhánh theo giao dịch. Giám sát fill, recall và kết quả ngoài phạm vi. Kết quả branch có 0 dòng ngoài phạm vi ở các đường đã đo. Bằng chứng tám phép thử C4 còn thiếu.
3. **Dữ liệu và quyền xoá.** Xử lý vector có thể liên kết với hồ sơ giao dịch theo mức bảo vệ dành cho dữ liệu cá nhân nhạy cảm, đối chiếu Luật 91/2025/QH15 Điều 2 khoản 1 và NĐ 356/2025/NĐ-CP Điều 4 khoản 1 điểm k. Dùng lineage theo `customer_id` để tìm và xoá bản sao trong luồng tìm kiếm, xác minh truy vấn và theo dõi index, cache, sao lưu. Erasure lag p99 **0,083 s** là số đo kỹ thuật trong race. Mốc xử lý thông thường **20 ngày** tại Điều 5 khoản 4 NĐ 356 áp dụng cho quy trình xử lý yêu cầu. Bảo trì index bằng VACUUM hoặc optimizer hỗ trợ thu hồi dung lượng. Quy trình xoá an toàn còn phải kiểm soát khả năng khôi phục trái phép. Nếu có căn cứ giữ hồ sơ theo Điều 14 và Điều 19 của Luật, cách ly bản cần giữ khỏi kho tra cứu và ghi nhận căn cứ, thời hạn và quyền truy cập.
4. **Vận hành.** Giả định luồng phê duyệt phục vụ khách hàng 24/7 và không chấp nhận dừng ngoài kế hoạch, lấy cấp độ 3 làm giả định thiết kế ban đầu theo Điều 5 TT 09/2020/TT-NHNN. Xếp vector có liên kết với giao dịch vào vùng dữ liệu hạn chế tiếp cận, áp dụng mã hóa lưu trữ, sao lưu và thử khôi phục, log tập trung, tài khoản dịch vụ tách biệt và quyền tối thiểu (Điều 4, 8, 22, 26, 28 và 30). Nếu thêm hệ thống thứ hai, cần quản lý thêm định danh, sao lưu, xoá đồng bộ và log. Đối chiếu hiệu lực và văn bản sửa đổi trước khi áp dụng thực tế.
5. **Rollback.** Duy trì đường đọc cũ cùng phiên bản index ổn định trong giai đoạn chuyển đổi. Nếu catch tại FPR cố định giảm hoặc p99 vượt ngưỡng, chuyển lưu lượng về đường cũ, kiểm độ tươi và xác minh lại chấm điểm. Mục tiêu thiết kế là chuyển trong vài phút khi đường cũ còn sẵn. Chưa đo thời gian rollback đầu cuối.
6. **Giới hạn.** PaySim mô phỏng giao dịch. Cohere đại diện cho độ khó tìm kiếm. Closed loop có thể đánh giá thấp đuôi độ trễ khi tải thực tiếp tục đến trong lúc hệ thống chậm. Kho 100K vector nằm trong RAM và bộ sinh tải chạy chung host, nên cần đo lại ở quy mô và môi trường đích.

Nguồn pháp lý: [Luật 91/2025/QH15](https://vanban.chinhphu.vn/?docid=214590&pageid=27160) · [Nghị định 356/2025/NĐ-CP](https://vanban.chinhphu.vn/?classid=0&docid=216387&pageid=27160) · [Thông tư 09/2020/TT-NHNN](https://vbpl.moj.gov.vn/nganhangnhanuoc/Pages/vbpq-van-ban-goc.aspx?ItemID=144532).

## Ghi chú dùng AI

ChatGPT và các trợ lý AI trong IDE được dùng để hỗ trợ đọc yêu cầu lab, giải thích mã benchmark, chẩn đoán lỗi client sẵn sàng muộn trên Windows và biên tập báo cáo. Quá trình đối chiếu xác định được các lượt đo có lỗi khởi tạo, giới hạn hiển thị của biểu đồ ramp và ngưỡng p99 chưa đạt ở lượt race chính thức. Các nhận xét về benchmark được đối chiếu với `ramp.csv`, `sweep.csv`, `fraud.csv`, `branch.csv`, `leaderboard.csv` và các tệp JSON trong `results/`. Đầu ra `labkit` được dùng để phân biệt điều kiện thi đua với các tệp và mục báo cáo còn thiếu.
