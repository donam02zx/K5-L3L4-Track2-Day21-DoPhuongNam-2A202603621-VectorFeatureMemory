# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Đỗ Phương Nam · MSSV: 2A202603621 · Mã học viên (`--team`): 2A202603621

Máy đo: CPU Intel Core i7-9750H (laptop, 6 lõi / 12 luồng), số lõi 12 luồng logic (Docker thấy 12 CPU), RAM 31,7 GB, hệ điều hành Windows 11 Home 10.0.26300 + Docker Desktop (WSL2), compose dùng: `compose.yaml` (không thêm `compose.small.yaml`).

Quy ước: mọi con số có trong `results/`; dòng CSV đánh số tính cả header (dòng 1 = header).

**Sự cố môi trường (ảnh hưởng cách đọc số):** (1) Trên máy này `localhost` phân giải `::1` trước, Postgres chỉ nghe `127.0.0.1` nên mỗi kết nối psycopg treo ~130 s. Lượt `ramp`/`sweep` đầu tiên vì thế có QPS = 0, errors = conc; hai tệp hỏng được chuyển ra ngoài repo (không sửa nội dung) và đo lại từ đầu với biến môi trường libpq `PGHOSTADDR=127.0.0.1` (không đụng tệp frozen). `fraud --index none` (dòng 2 `fraud.csv`) đo latency sau khi kết nối nên không bị ảnh hưởng. (2) Laptop hạ xung do nhiệt sau ~30 s tải đầy: cùng phép đo 16 client không ghi cho 1 260 QPS khi máy nóng và 2 480 QPS sau 10 phút nghỉ (đo ngoài `results/`). Mọi kết luận về QPS/p99 dưới đây phải đọc với dao động này (xem B2, D).

## Phần A: ngân sách SLO

**A1.** Bảng chia ngân sách 100 ms (ước lượng thiết kế, không phải số đo):

| Bước trong luồng phê duyệt | Ước lượng (ms) | Lý do |
|---|---:|---|
| Mạng POS/acquirer → switch → ngân hàng phát hành (một chiều, trong nước) | 15 | 2–3 chặng mạng + TLS đã giữ kết nối |
| Giải mã/kiểm tra định dạng ISO 8583, xác thực thẻ, kiểm số dư/hạn mức | 10 | truy vấn core banking theo khoá chính |
| Tính feature trước giao dịch (velocity 24h, số dư trước) từ feature store | 10 | 1–2 lookup key-value |
| **Tra vector top-k + điểm hàng xóm** | **≤ 25 (p99)** | phần lớn nhất vì là truy vấn ANN + lọc chi nhánh/RLS |
| Rule engine + model chấm điểm (gộp điểm kNN) | 15 | vài trăm luật + một model cây/GBM |
| Quyết định, ghi log/audit đồng bộ, trả lời | 10 | ghi log đồng bộ bắt buộc (TT 09 Điều 26) |
| Dự phòng (retry, GC, jitter mạng) | 15 | để tổng p99 không vượt 100 ms |

Tra vector nhận 25 ms vì đây là bước duy nhất có chi phí tăng theo kích thước bộ nhớ và có đuôi dài (lọc, ghi đồng thời, vacuum); các bước khác là lookup theo khoá. SLO đặt trên **p99** vì mỗi giao dịch quá ngân sách rơi sang giám sát bất đồng bộ, tức gian lận lọt qua; trung bình che đuôi. Ví dụ ở `ramp` 32 client: mean 14,79 ms nhưng p99 39,27 ms (`results/ramp.csv` dòng 7). Một giao dịch thẻ đi qua nhiều bước nối tiếp, nên đuôi các bước cộng dồn.

**A2.** Exact kNN (không index, 1 client, 70 119 dòng × 10 chiều, 9 526 truy vấn): **p50 = 13,34 ms, p99 = 21,14 ms**, catch@1% = 0,8915 (`results/fraud.csv` dòng 2, `index=none`). Ở quy mô này exact vẫn lọt 25 ms với 1 client, nhưng chỉ còn ~4 ms dư. Seq scan tuyến tính theo số dòng: p99 ≈ 21,14 × N / 70 119, nên ngưỡng 25 ms vượt ở N ≈ 83 000 dòng; 1 triệu dòng ≈ 300 ms; 100 triệu ≈ 30 s. Hơn nữa đây là 1 client: 2 000 TPS × 13,34 ms ≈ 27 giây-CPU mỗi giây, tức ~27 lõi chỉ cho exact scan. Vậy **từ khoảng 10⁵ dòng (hoặc sớm hơn khi có tải đồng thời) phải dùng ANN.**

**A3.** `ramp` pg-hnsw (m=16, ef_construction=64, ef_search=40), `results/ramp.csv` dòng 2–8, `results/ramp.png`:

| conc | 1 | 2 | 4 | 8 | 16 | 32 | 64 |
|---|---:|---:|---:|---:|---:|---:|---:|
| QPS | 460,9 | 992,2 | 1 829,1 | 2 212,0 | 2 195,6 | 2 164,4 | 2 142,8 |
| p99 (ms) | 4,73 | 3,33 | 3,90 | 8,63 | 17,56 | 39,27 | 80,25 |
| L = X·R | 1,00 | 2,00 | 4,01 | 8,01 | 16,01 | 32,01 | 64,09 |
| server cores | 0,56 | 1,09 | 2,36 | 3,70 | 3,91 | 3,89 | 3,84 |

**Đầu gối ở conc = 8**: QPS tăng gần tuyến tính tới 8 rồi phẳng (~2 200), server dùng 3,7–3,9/4 lõi; sau đó chỉ latency tăng (16 → 17,56 ms, 32 → 39,27 ms vượt SLO). Cột `L=X*R` khớp `conc` tới 2 chữ số (1,00…64,09), xác nhận định luật Little cho closed loop. **Replica cho 2 000 TPS:** dùng công suất bền vững có ghi đồng thời thay vì đỉnh không ghi: lượt race tốt nhất đạt 1 880,1 QPS (`results/leaderboard.csv` dòng 4), và giữ mỗi replica ≤ 70% đầu gối (0,7 × 2 212 ≈ 1 550 QPS) để chịu burst của luồng open loop. 2 000 / 1 550 = 1,3 → **2 replica cho tải, +1 dự phòng N+1 = 3 replica** (mỗi replica 4 lõi như container lab). Nếu tính theo pha máy đã hạ xung (~1 200 QPS), 2 000/1 200 = 1,7 → vẫn 2 + 1.

## Phần B: index và đánh đổi

**B1.** Cohere 100K (95 000 vector base, 768 chiều, 1 000 truy vấn), QPS ở closed loop 8 client (`results/sweep.csv`), `results/pareto.png`:

| engine | `--opt` | build (s) | dung lượng (MB) | RAM (MB) | `--set` rẻ nhất đạt recall ≥ 0,90 | recall | QPS |
|---|---|---:|---:|---:|---|---:|---:|
| pg-hnsw | m=16,ef_construction=64 | 67,9 | 371,1 | 891,8 | ef_search=20 (dòng 3) | 0,9042 | 2 810,0 |
| pg-halfvec | m=16,ef_construction=64 | 67,9 | 185,6 | 861,7 | ef_search=20 (dòng 12) | 0,9049 | 2 533,1 |
| pg-vchordrq | lists=300,build_threads=4 | 16,0 | 394,4 | 891,8 | probes=10 (dòng 20) | 0,9052 | 1 439,5 |
| qd-int8 | m=16,ef_construct=64 | 10,0 (+12,4 nạp) | 755,0 (đĩa) | 850,4 | ef=32 (dòng 25) | 0,9054 | 1 368,4* |

\* Mọi dòng qd-int8 có `errors = 8`: trên Windows, mỗi tiến trình client mất ~1,5 s chỉ để import `qdrant_client`, nên client sẵn sàng sau cửa sổ warm 3 s; server chỉ dùng 1,8–2,4 lõi, tức QPS Qdrant ở đây bị giới hạn phía client và là cận dưới. FAISS IVF-PQ (B1b, tuỳ chọn) không chạy được: `faiss.read_index(..., IO_FLAG_MMAP)` báo lỗi `could not load ArrayInvertedLists` trên Windows, nên không có số.

VectorChord build nhanh hơn HNSW **67,9 / 16,0 = 4,2 lần** (k-means 300 cụm + mã RaBitQ, song song 4 luồng, so với chèn tuần tự từng nút vào đồ thị). Cái giá: ở cùng recall ≈ 0,905 QPS chỉ bằng 1 439,5 / 2 810,0 = 51% HNSW, p99(c=8) 13,41 ms so với 7,33 ms; index không nhỏ hơn (394,4 MB). Lý do: IVF phải quét `probes` cụm (~3% dữ liệu ở probes=10) và chấm lại, còn HNSW chỉ duyệt vài trăm nút. `halfvec` giảm index **50%** (371,1 → 185,6 MB). QPS có thể tăng vì mỗi lần so khoảng cách đọc 1,5 KB thay vì 3 KB (ít băng thông bộ nhớ, nhiều node hơn trong shared_buffers/cache CPU). Trên máy này thì **không** tăng (2 533 so với 2 810 ở ef=20) vì 100K vector đã nằm gọn trong RAM, và truy vấn phải ép `vector → halfvec` mỗi lần. Lợi ích thấy được ở Phần D: insert vào halfvec rẻ hơn (insert lag p99 12,1 s so với 21,5 s ở cùng m=16, ef_construction=32).

**B2.** Ba lần chạy lại pg-hnsw ef_search=40 (`results/sweep.csv` dòng 9–11, cộng lượt sweep gốc dòng 4): QPS 1 646,2 / 1 898,2 / 1 951,8 (và 2 101,8); trung bình 1 832 (độ lệch chuẩn 163, CV ≈ 9%); khoảng min–max của cả 4 lượt là 456 QPS = 24% trung bình. p99(c=8) 8,89–12,24 ms. Recall **0,9552 ở cả 4 lượt** (cùng index, truy vấn tất định). Khác biệt QPS giữa hai cấu hình chỉ đáng tin khi **> ~25%** (lớn hơn khoảng dao động), ví dụ hnsw so với vchordrq (2 810 so với 1 440) là thật, còn hnsw so với halfvec ở ef=40 (2 102 so với 1 828, 13%) thì chưa đủ. Recall khác nhau 0,001 trên cùng index là thật, nhưng giữa hai lần build HNSW dao động 0,01–0,02 (B3).

**B3.** PaySim (`results/fraud.csv`; HNSW chạy 3 lần build, ghi khoảng min–max):

| index | tham số | recall@k | fill | catch@1% | AUC | p99 (ms) |
|---|---|---:|---:|---:|---:|---:|
| none (exact) | — (dòng 2) | 1,0000 | 1,00 | 0,8915 | 0,9796 | 21,14 |
| hnsw m=16, efc=64 | ef_search=5 (dòng 3, 8, 13) | 0,478–0,487 | **0,50** | 0,857–0,877 | 0,959–0,967 | 1,70–5,83 |
| hnsw m=16, efc=64 | ef_search=10 (4, 9, 14) | 0,950–0,964 | 1,00 | 0,864–0,880 | 0,974–0,978 | 1,72–2,01 |
| hnsw m=16, efc=64 | ef_search=40 (6, 11, 16) | 0,960–0,970 | 1,00 | 0,870–0,883 | 0,975–0,979 | 1,85–2,02 |
| hnsw m=16, efc=64 | ef_search=100 (7, 12, 17) | 0,969–0,974 | 1,00 | 0,877–0,891 | 0,976–0,979 | 1,97–2,48 |
| hnsw m=4, efc=16 | ef_search=10 (19, 23, 27) | 0,758–0,880 | 1,00 | 0,855–0,863 | 0,970–0,974 | 1,80–2,13 |
| hnsw m=4, efc=16 | ef_search=40 (21, 25, 29) | 0,786–0,912 | 1,00 | 0,877–0,878 | 0,975–0,977 | 1,76–1,81 |
| ivfflat lists=265 | probes=1 (dòng 30) | 0,8763 | 1,00 | 0,8891 | 0,9775 | 2,02 |
| ivfflat lists=265 | probes=8 (dòng 33) | 0,9999 | 1,00 | 0,8915 | 0,9796 | 3,61 |

- **B3a.** `fill` = 0,50 ở `hnsw.ef_search=5` với k=10 (mọi lần build, cả m=4): pgvector HNSW chỉ giữ tối đa `ef_search` ứng viên trong hàng đợi, nên `LIMIT 10` chỉ nhận được 5 dòng. **Không có exception**: SQL hợp lệ, chỉ trả ít dòng hơn. Điểm gian lận khi đó tính từ 5 hàng xóm, nên vẫn ra số và trông bình thường. Phát hiện trong production bằng metric `rows_returned / k` (histogram, cảnh báo khi p1 < 1), cùng cảnh báo cấu hình `ef_search < k` khi triển khai.
- **B3b.** (i) m=16, ef_search=5: recall giảm 1,0 → ~0,48 (−52 điểm) nhưng catch@1% chỉ giảm 0,8915 → 0,857–0,877 (−1,5 đến −3,5 điểm). (ii) m=4: recall 0,76–0,91 (ef 10–40), catch 0,855–0,878. Hai cách làm recall giảm **không** làm catch giảm như nhau. IVFFlat probes=1 có recall 0,876 nhưng catch 0,889 ≈ exact, cao hơn m=4/ef=40 ở recall 0,912 (catch 0,8765). Cơ chế: điểm = trung bình nhãn có trọng số 1/(d + 0,001), nên 1–2 hàng xóm **gần nhất** (thường là giao dịch gần trùng hệt, d ≈ 0) chiếm gần hết trọng số. Gian lận PaySim co cụm chặt (TRANSFER/CASH_OUT rút cạn tài khoản: drained share 0,98 so với 0,43 ở giao dịch hợp lệ, xem `bank-prepare`). ef_search nhỏ chỉ cắt các hàng xóm xa có trọng số nhỏ. Đồ thị m=4 thưa thì bỏ lỡ cả vùng cụm, tức mất chính hàng xóm gần. IVF probes=1 mất hàng xóm ở cụm biên nhưng giữ được hàng xóm sát nhất trong cùng cụm. Lưu ý: chênh lệch giữa các lần build m=16 ef=40 (0,870–0,883, 1,3 điểm) bằng cỡ chênh lệch giữa các cấu hình, nên kết luận chỉ đứng được nhờ 3 lần build. **Kết luận cho hội đồng: đặt SLO trên cả hai.** Recall ≥ 0,90 là guardrail kỹ thuật, đo được liên tục không cần nhãn và phát hiện index xuống cấp. catch@1% FPR là SLO nghiệp vụ, đo trên tập replay có nhãn trước mỗi thay đổi index, vì recall không dự báo được catch.
- **B3c.** Exact p99 21,14 ms đã nằm trong 25 ms với 1 client, nhưng ANN (p99 1,7–2,5 ms) giải phóng ~19 ms ngân sách cho lọc chi nhánh/RLS (rls-iterative p99 tới 40 ms ở Phần C), và giảm CPU ~10 lần, điều quyết định ở 2 000 TPS (A2: exact cần ~27 lõi). Đổi lại catch giảm 0,8–3,5 điểm (m=16) hoặc ~0 với IVFFlat probes ≥ 4. Ở **100 triệu** giao dịch: exact tuyến tính ≈ 21,14 × 1 426 ≈ 30 s/truy vấn, nên không khả thi. HNSW tăng gần log(N), vector 10 chiều × 4 B × 10⁸ = 4 GB vẫn vừa RAM, nhưng build/vacuum đồ thị kéo dài nhiều giờ. Vì vậy cần phân vùng theo thời gian/chi nhánh, hoặc IVF với khả năng train lại.
- **B3d.** Tỉ lệ gian lận PaySim tăng mạnh sau tuần đầu, nên bộ nhớ (step ≤ 327) chứa mẫu gian lận "già" so với truy vấn (step > 327). catch 0,89 ở exact đã phản ánh độ lệch thời gian này. Khi mẫu gian lận mới xuất hiện mà chưa có trong bộ nhớ, hàng xóm gần nhất là giao dịch hợp lệ, nên catch giảm âm thầm (không lỗi, recall vẫn cao). Luật độ tươi 2 s (Phần D) đảm bảo ca gian lận vừa xác nhận có ngay trong bộ nhớ cho giao dịch kế tiếp của cùng kịch bản. Với IVF, tâm cụm train trên dữ liệu cũ sẽ lệch khi phân phối trôi (cụm phình, probes cần tăng), nên phải theo dõi kích thước cụm và train lại định kỳ. HNSW không có tâm cụm. Lab **không đo được** độ trôi này vì luồng insert cùng phân phối với dữ liệu gốc.

## Phần C: lọc theo chi nhánh và RLS

Bảng Phần C (`results/branch.csv`, lượt 1 dòng 2–22 / lượt 2 dòng 23–43; k=10, ef_search=40, 180 000 dòng, 300 truy vấn; p99 ghi "lượt 1 / lượt 2"). `foreign_rows = 0` ở **mọi** ô.

| chi nhánh (tỉ lệ) | chế độ | fill | recall | p99 (ms) | `plan` |
|---|---|---:|---:|---:|---|
| 1 (9,78%) | post-filter | 0,39 | 0,364 | 1,51 / 1,60 | HNSW index scan |
| 1 (9,78%) | iterative-strict | 1,00 | 0,896 | 3,81 / 4,06 | HNSW index scan |
| 1 (9,78%) | iterative-relaxed | 1,00 | 0,907 | 3,40 / 4,71 | HNSW index scan |
| 1 (9,78%) | exact-btree | 1,00 | 1,000 | 29,09 / 12,31 | btree bitmap + sort |
| 1 (9,78%) | rls / rls-iterative | 0,39 / 1,00 | 0,364 / 0,896 | 7,42 / 8,74 (lượt 1) | HNSW index scan |
| 1 (9,78%) | qdrant | 1,00 | 1,000 | 6,17 / 3,90 | filtered HNSW (17 605 điểm) |
| 18 (1,04%) | post-filter | 0,05 | 0,044 | 1,53 / 4,84 | HNSW index scan |
| 18 (1,04%) | iterative-strict | 1,00 | 0,883 | 39,28 / 37,91 | HNSW index scan |
| 18 (1,04%) | iterative-relaxed | 1,00 | 0,927 | 15,75 / 12,71 | HNSW index scan |
| 18 (1,04%) | exact-btree | 1,00 | 1,000 | 4,15 / 4,50 | btree bitmap + sort |
| 18 (1,04%) | rls / rls-iterative | 0,05 / 1,00 | 0,044 / 0,883 | 6,51 / 44,73 (lượt 1) | HNSW index scan |
| 18 (1,04%) | qdrant | 1,00 | 1,000 | 5,00 / 3,05 | payload-index scan, exact (1 864 điểm) |
| 95 (0,20%) | mọi chế độ pg | 1,00 | 1,000 | 1,69–8,03 | btree bitmap + sort |
| 95 (0,20%) | qdrant | 1,00 | 1,000 | 3,99 / 2,86 | payload-index scan, exact (358 điểm) |

- **C1.** Fill kỳ vọng của post-filter/rls = ef_search × tỉ lệ / k: chi nhánh 9,78%: 40 × 0,0978 = 3,9 dòng → 0,39 (đo 0,39). Chi nhánh 1,04%: 0,41 dòng → 0,04 (đo 0,05). Chi nhánh 0,2%: 0,08 dòng → 0,008, nhưng đo 1,00 vì planner bỏ HNSW, chọn btree (C2). `rls` cho đúng fill như post-filter, vì policy RLS chỉ là một điều kiện lọc sau index scan. Giao dịch viên ở chi nhánh 1% thấy trung bình **0,5 giao dịch tương tự thay vì 10**, phần lớn màn hình trống, và điểm gian lận tính từ 0–1 hàng xóm, tức gần như vô nghĩa. Kiểm thử "0 dòng của chi nhánh khác" vẫn **đạt** (foreign_rows = 0 ở mọi ô) dù hệ thống hỏng: một kết quả rỗng luôn "không rò". Kiểm thử phải đi kèm khẳng định `fill = 1` và recall ≥ ngưỡng so với exact trong cùng chi nhánh.
- **C2.** Chi nhánh nhỏ nhất (0,2%, 358 dòng): planner chọn **btree bitmap trên `branch_id` + sort** cho mọi chế độ, vì ước lượng số dòng khớp nhỏ nên quét hết chi nhánh rẻ hơn duyệt HNSW. Đây là kNN chính xác, nên recall = 1,000, p99 1,7–8 ms. Ở chi nhánh 10%, exact-btree phải tính khoảng cách cho 17 605 dòng: p50 8,8–9,4 ms, p99 12,3–29,1 ms, tức chậm ~6 lần iterative-relaxed và có lượt vượt 25 ms. Ở chi nhánh 1% exact-btree (1 864 dòng) lại tốt nhất: recall 1,0, p99 4,2–4,5 ms. **Luật chọn đường:** số dòng của chi nhánh ≤ ~5 000 thì exact-btree. Lớn hơn thì HNSW + `iterative_scan = relaxed_order` + sắp xếp lại. Ngưỡng 5 000 đặt giữa 1 864 (exact p99 ~4,5 ms) và 17 605 (exact p99 tới 29 ms); triển khai bằng bảng kích thước chi nhánh cập nhật hằng ngày, chứ không phó mặc ước lượng của planner.
- **C3.** strict giữ đúng thứ tự khoảng cách, nên phải quét tiếp tới khi đủ k dòng **theo đúng thứ tự**. Ở chi nhánh 1% nó chạm giới hạn `hnsw.max_scan_tuples`: p99 37,9–39,3 ms (vượt SLO), recall 0,883. relaxed cho phép thứ tự lệch nhẹ nên dừng sớm hơn: p99 12,7–15,8 ms, recall 0,927 (ở 10%: 0,907 so với 0,896). Đổi lại relaxed trả về top-k **không theo thứ tự**, nên bắt buộc bọc trong `WITH c AS MATERIALIZED (...) SELECT ... ORDER BY d + 0`. `MATERIALIZED` ngăn planner gộp CTE; `+ 0` ngăn PG 17+ tái dùng thứ tự bên trong mà bỏ qua bước sort. Quên bước này thì hàng xóm "gần nhất" hiển thị cho giao dịch viên có thể không phải gần nhất, và mọi logic dùng top-1 hoặc cắt top-n đều sai, mà không có lỗi nào được báo.
- **C4.** Kết quả `leak` (`results/leak-20261208-012535.json`, chi nhánh người gọi = 18, chi nhánh khác = 1):

| phép thử | số dòng thấy | dòng chi nhánh khác | ý nghĩa |
|---|---:|---:|---|
| analyst + `SET LOCAL` branch | 1 864 | 0 | đường an toàn: chỉ thấy chi nhánh mình |
| analyst, quên đặt branch | 0 | 0 | fail-closed: thiếu ngữ cảnh → 0 dòng |
| pool: request trước `SET` (session), request sau quên | 17 605 | 17 605 | **rò**: thấy toàn bộ chi nhánh 1 của request trước |
| view của superuser (`security_invoker=false`) | 180 000 | 178 136 | **rò**: view chạy quyền owner, bỏ qua RLS |
| view `security_invoker=true` | 1 864 | 0 | đã sửa |
| hàm `SECURITY DEFINER` (top-k) | 10 | 8 | **rò**: top-k toàn ngân hàng |
| hàm `SECURITY INVOKER` (top-k) | 2 | 0 | đã sửa (chỉ 2 dòng: lọc sau HNSW, lại là vấn đề fill của C1) |
| role `BYPASSRLS` (`etl_job`) | 180 000 | 178 136 | đúng thiết kế cho ETL, phải audit |

  Cả 8 phép thử cho kết quả đúng kỳ vọng. Cách sửa và kiểm thử CI cho bốn đường lách:
  1. **Connection pool.** Chỉ dùng `set_config('app.branch_id', b, true)` / `SET LOCAL` trong transaction; pool chạy `DISCARD ALL` khi trả connection. *CI:* mượn connection, đặt branch A ở mức session, trả về, mượn lại cùng connection với vai trò request của branch B mà không đặt ngữ cảnh, rồi khẳng định `count(*) = 0`. Thêm một lint chặn `set_config(..., false)` và `SET app.` không có `LOCAL` trong code.
  2. **View thường.** Mọi view trên `tx_*` tạo `WITH (security_invoker = true)`, owner không phải superuser. *CI:* `SELECT c.relname FROM pg_class c WHERE c.relkind='v' AND NOT coalesce('security_invoker=true' = ANY(c.reloptions), false)` trên schema nghiệp vụ phải rỗng; đồng thời chạy từng view dưới role `analyst` với branch A và khẳng định `foreign_rows = 0`.
  3. **Hàm `SECURITY DEFINER`.** Cấm trên dữ liệu chi nhánh (mặc định INVOKER). *CI:* `SELECT proname FROM pg_proc WHERE prosecdef AND pronamespace = 'public'::regnamespace` phải nằm trong allowlist rỗng; gọi từng hàm dưới `analyst` và khẳng định 0 dòng lạ.
  4. **Role `BYPASSRLS`.** Ứng dụng chạy `analyst NOBYPASSRLS`, không bao giờ dùng superuser (superuser bỏ qua RLS kể cả khi `FORCE`). *CI:* `SELECT rolname FROM pg_roles WHERE rolbypassrls OR rolsuper` phải đúng bằng allowlist đã duyệt (`postgres`, `etl_job`); role ứng dụng phải có `rolbypassrls = false`. Phiên của `etl_job` được ghi audit (pgaudit) và gán một người chịu trách nhiệm (TT 09 Điều 28).
- **C5.** Qdrant tính **exact** ở chi nhánh 1% (1 864 điểm) và 0,2% (358 điểm): payload-index scan, vì số điểm khớp < `full_scan_threshold` = 100 KB / (10 × 4 B) ≈ 2 560 vector (`vlab/txstore.py`, `QD_FULL_SCAN_KB`). Ở chi nhánh 10% (17 605 điểm) Qdrant **xấp xỉ**, duyệt HNSW có lọc, nhưng nhờ payload index tạo trước khi nạp nên đồ thị có cạnh theo filter: fill 1,00, recall 1,000, p99 3,9–6,2 ms, tốt hơn mọi chế độ pg. Đây đúng là luật C2, chỉ khác ngưỡng: chi nhánh nhỏ thì quét chính xác, lớn thì ANN có lọc. Qdrant **không có RLS**: filter `branch_id` do client tự gửi, quên là rò toàn bộ. Đề xuất: chỉ một **dịch vụ tra cứu nội bộ** được nói chuyện với Qdrant (network policy, API key riêng). Dịch vụ lấy `branch_id` từ claim của JWT đã xác thực và luôn **tự chèn** filter `must branch_id`, bỏ qua mọi filter client gửi. Có kiểm thử CI gọi API với JWT branch A và khẳng định 0 điểm branch B, kèm audit log từng request. Cái giá: thêm một chặng mạng (~1 ms) và một thành phần phải đạt cùng cấp độ an toàn; dịch vụ trở thành điểm lỗi duy nhất cho cô lập. Phương án collection riêng cho 100 chi nhánh cô lập mạnh hơn nhưng nhân 100 lần cấu hình, index và backup, và không còn tra chéo chi nhánh cho phân tích gian lận toàn ngân hàng.

## Phần D: cuộc đua giờ cao điểm

Đã dùng **3/3 lượt** (`results/race-attempts.csv`), cùng một cấu hình `pg-halfvec`, build `m=12,ef_construction=24`, `ef_search=50` (`results/leaderboard.csv` dòng 2–4):

| lượt | json | QPS | p99 (ms) | recall | ghosts | errors | insert lag p99 (s) | erasure lag p99 (s) | write_ratio | failed |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| 1 | `-20261208-022353` | 941,6 | 55,67 | 0,9242 | 0 | 0 | 2,803 | 2,859 | 0,996 | p99, fresh |
| 2 | `-20261208-024030` | 1 769,6 | 26,79 | 0,9183 | 0 | 0 | 0,426 | 0,452 | 0,996 | p99 |
| **3 (tốt nhất)** | `-20261208-032415` | **1 880,1** | **25,02** | 0,9214 | 0 | 0 | 1,092 | 1,094 | 0,996 | p99 |

Lượt tốt nhất (`results/race-2A202603621-pg-halfvec-20261208-032415.json`): `insert_lag_p99_s`: 1,092 · `erasure_lag_p99_s`: 1,094 · `write_ratio`: 0,996. 5/6 điều kiện đạt; p99 = 25,018 ms (`p99_ms_exact`) vượt ngưỡng 25 ms **0,02 ms**, nên `slo_met=False`, score 0.

**Vì sao trượt p99:** timeline (`timeline_p99`) cho thấy máy mát thì đạt, máy nóng thì không. Lượt 2: 30 s đầu QPS 2 105–2 235, p99 mỗi 5 s 15,4–17,7 ms; từ giây 30 laptop hạ xung do nhiệt, QPS 1 138–1 398, p99 31–39 ms. Lượt 3 (build lại, nghỉ ~10 phút trước khi chạy): 20 s đầu QPS 2 007–2 301, p99 16,1–21,2 ms; 10 s cuối QPS 1 220–1 510, p99 30,0–33,3 ms. Lượt 1 chạy khi máy đã nóng sau nhiều giờ đo. Thử tắt Turbo Boost để giữ xung ổn định còn tệ hơn (`churn-pg-halfvec-20261208-030119.json`: 1 090,6 QPS, p99 47,03 ms), nên đã hoàn nguyên. Cấu hình nộp được chọn để đạt SLO trên máy ổn định của giảng viên: recall, độ tươi, ghi kịp, 0 ghost, 0 lỗi đều đạt với biên rộng ở cả 3 lượt; p99 chỉ vượt khi máy hạ xung.

Năm câu giải thích:
1. **pg thay vì Qdrant:** mọi lượt Qdrant trên máy này có lỗi khởi động client (`sweep.csv` dòng 24–28 `errors=8`; churn `results/churn-qd-int8-20261208-013457.json` có 16 lỗi, p99 84 ms), mà race đòi 0 lỗi. Postgres lại có sẵn RLS đã kiểm 8 phép thử (C4).
2. **Build thưa (m=12, ef_construction=24) để luồng ghi theo kịp:** closed loop 16 client giữ server ở 3,9/4 lõi (A3, từ conc=8), nên backend ghi chỉ nhận ~1/17 CPU. Với m=16, efc=64, insert lag p99 là 32,4 s, chỉ ghi được 2 142/3 000 dòng (`churn-pg-hnsw-20261208-013043.json`); m=16, efc=32 còn 21,5 s (`-014016`); m=12, efc=24 xuống 0,21–1,09 s (`churn-pg-halfvec-20261208-015423.json`, race lượt 2–3), dưới ngưỡng 2 s.
3. **halfvec:** index 185,6 so với 371,1 MB (B1), và insert rẻ hơn. Cùng m=16, efc=32: halfvec lag 12,1 s so với float 21,5 s (`churn-pg-halfvec-20261208-014336.json` so với `churn-pg-hnsw-20261208-014016.json`).
4. **ef_search=50 thay vì 40:** trên tập sống sau churn, ef=40 cho recall 0,905 (`churn-pg-halfvec-20261208-015223.json`), quá sát 0,90 vì mỗi lần build HNSW dao động 0,01–0,02 (B3: m=16, ef=40 recall 0,960–0,970). ef=50 cho 0,916–0,925 qua 9 lượt cùng cấu hình (6 churn `churn-pg-halfvec-20261208-015423` … `-030119` và 3 race), biên ~0,02.
5. **p99 và đầu gối:** 16 client đã qua đầu gối (A3: conc=8), nên p99 ≈ thời gian chờ hàng đợi, tỉ lệ nghịch với QPS. Ở pha máy mát, 16 client cho p99 15–18 ms (race lượt 2–3 trong 20–30 s đầu; A3 conc=16 không ghi 17,56 ms), dưới 25 ms. Hạ ef để bù lúc máy hạ xung sẽ đổi lấy rủi ro recall (câu 4) trên lượt chạy lại, nên không chọn.

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

Lựa chọn: **pgvector trong Postgres sẵn có** (HNSW halfvec + RLS). Chưa thêm Qdrant; chỉ xem lại nếu chi nhánh lớn cần filtered HNSW tốt hơn.

1. **Số đo:** p99 tra vector dưới tải 16 client + ghi 50/s + xoá 4 khách/s là 25,02 ms (vượt 25 ms 0,02 ms do máy lab hạ xung; 20 s đầu 16–21 ms); QPS tại recall ≥ 0,90: 1 880,1 ở recall 0,921 (race lượt 3), 2 810 không ghi ở recall 0,904 (`sweep.csv` dòng 3). catch@1% của HNSW m=16, ef_search=40 trên PaySim: 0,870–0,883 so với exact 0,8915 (`fraud.csv` dòng 2, 6, 11, 16). Fill ở chi nhánh 1%: 0,05 nếu chỉ dùng RLS, **1,00** với `rls-iterative` (recall 0,883) hoặc exact-btree (recall 1,0, p99 4,2–4,5 ms), tức là phải dùng luật chọn đường C2.
2. **Cô lập chi nhánh:** RLS `ENABLE + FORCE`, policy fail-closed theo `app.branch_id` đặt bằng `SET LOCAL` trong transaction, ứng dụng chạy role `analyst NOBYPASSRLS`. Đã kiểm 8 phép thử (C4): đường an toàn 0 rò, quên ngữ cảnh 0 dòng; 4 đường lách (pool, view owner, `SECURITY DEFINER`, `BYPASSRLS`) đều tái hiện rò và có cách sửa cùng kiểm thử CI. Rủi ro còn lại: superuser/DBA và `etl_job` vẫn thấy toàn bộ (cần quy trình truy cập đặc quyền); RLS không sửa fill (C1), nên phải giám sát `rows_returned/k`; kiểm thử mới chạy trên dữ liệu tổng hợp.
3. **Dữ liệu nhạy cảm và quyền xoá:** lịch sử giao dịch và thông tin thẻ là dữ liệu nhạy cảm (NĐ 356/2025 Điều 4 khoản 1 điểm k), nên phải phân quyền hạn chế (Điều 4 khoản 2) và ghi log mọi xử lý (Điều 8). Chủ thể có quyền yêu cầu xoá (Luật 91/2025 Điều 4 khoản 1 điểm d; Điều 14 khoản 1); thời hạn thực hiện 20 ngày (NĐ 356 Điều 5 khoản 4). Cơ chế: tra bảng lineage `customer_id → id` rồi `DELETE ... WHERE id = ANY(...)` trong một câu lệnh. Đo được `erasure_lag_p99_s` = 0,45–1,09 s (race lượt 2–3) với 0 ghost, nên nút thắt so với 20 ngày nằm ở **quy trình** (xác minh danh tính, lineage đủ, backup), không ở kỹ thuật. Sau `DELETE`, dòng biến mất khỏi kết quả ngay nhưng byte còn trong heap/index tới khi VACUUM (Qdrant: tới khi optimizer gộp segment), và còn trong WAL, replica, backup tới khi xoay vòng. "Biện pháp an toàn, chặn khôi phục trái phép" (Luật 91 Điều 14 khoản 3) vì vậy đòi thêm VACUUM sau đợt xoá, mã hoá lưu trữ, và chính sách hết hạn backup; lab không đo phần này. Ngoại lệ: Điều 14 khoản 2 loại trừ các trường hợp Điều 19 (ví dụ phòng, chống tội phạm, khoản 1 điểm b), khi đó phải thông báo cho chủ thể (Điều 14 khoản 5). Đề xuất kiến trúc (không phải kết luận pháp lý): hồ sơ được pháp chế xác nhận phải giữ thì chuyển vector sang bảng cách ly, không nằm trong index tra cứu trực tuyến, role riêng có audit. Embedding có còn "giúp xác định" khách hàng không (Luật 91 Điều 2 khoản 1, Điều 12 khoản 1) do pháp chế quyết; báo cáo này mặc định coi là dữ liệu cá nhân.
4. **Vận hành theo TT 09/2020** (chưa kiểm tra văn bản sửa đổi sau 2020): luồng phê duyệt thẻ chạy 24/7, không chấp nhận gián đoạn ngoài kế hoạch, nên ít nhất **cấp độ 3** (Điều 5 khoản 4 điểm c), và cấp độ 4 nếu dữ liệu từ 10 triệu khách (khoản 5 điểm b); thành phần tra vector lấy cấp cao nhất của hệ thống (khoản 7). Đề xuất xếp vector vào "thông tin cá nhân" (Điều 4 khoản 3, thông tin giao dịch) và áp mã hoá khi lưu như thông tin bí mật (Điều 8 khoản 3), có phương án chống thất thoát (Điều 8 khoản 4). Sao lưu tự động trong 24 giờ, đưa ra nơi khác chậm nhất ngày làm việc kế tiếp, thử khôi phục hằng năm (Điều 22). Log đăng nhập, cấu hình, truy cập dữ liệu, hiệu năng: 3 tháng trực tuyến tập trung, 1 năm sao lưu, quản trị viên không sửa được log của mình (Điều 26). Mỗi tài khoản dịch vụ (`analyst`, `etl_job`) gán một người chịu trách nhiệm, tài khoản quản trị đi qua máy trung gian và giới hạn thời gian (Điều 28), phân quyền tối thiểu (Điều 30). Thêm Qdrant nghĩa là thêm một hệ thống cấp độ 3: tài liệu thiết kế an toàn và báo cáo kiểm thử (Điều 37), kiểm tra an toàn trước production (Điều 42), quy trình backup/log/tài khoản riêng, cơ chế cô lập riêng (C5). pgvector dùng lại được toàn bộ những thứ đó.
5. **Rollback:** tạo index mới bằng `CREATE INDEX CONCURRENTLY` tên khác, giữ index cũ. Bật index mới qua cấu hình và theo dõi catch@1% trên tập replay có nhãn cùng recall trực tuyến. Nếu catch giảm thì `DROP INDEX` mới; planner tự quay về index cũ trong vài giây, không phải build lại (build lại sẽ mất 30–70 s ở 100K vector, `state.json`, và nhiều giờ ở quy mô thật). Phương án này là kế hoạch khôi phục bắt buộc theo Điều 41.
6. **Giới hạn của bằng chứng:** PaySim là dữ liệu mô phỏng, bộ sinh chi nhánh là dữ liệu tổng hợp (khớp tỉ lệ gian lận 0,00297 so với 0,00296 và KS log số tiền 0,005 theo `bank-prepare`); Cohere là đoạn văn Wikipedia, chỉ là proxy độ khó; closed loop đánh giá thấp đuôi độ trễ (coordinated omission), trong khi luồng thẻ thật là open loop; 100K vector nằm gọn trong RAM, khác quy mô thật; số đo làm trên laptop Windows + Docker Desktop có hạ xung do nhiệt và client Python chia CPU với VM, nên QPS dao động ~25% giữa các lượt; số Qdrant bị giới hạn phía client; B1b (FAISS) không chạy được trên Windows.

## Ghi chú dùng AI
Trong quá trình thực hiện bài lab, em có sử dụng **ChatGPT** như một công cụ hỗ trợ để:
- Tra cứu và giải thích các khái niệm kỹ thuật liên quan đến bài lab.
- Hỗ trợ đọc lỗi, phân tích và diễn giải kết quả benchmark.
- Tham khảo ý kiến về cách đánh giá, so sánh các cấu hình và rà soát lập luận kỹ thuật.
- Hỗ trợ rà soát câu chữ, cấu trúc và tính nhất quán của báo cáo.

Các số liệu thực nghiệm được đối chiếu với những tệp kết quả do chương trình lab tạo ra trong thư mục `results/`. Cấu hình và kết quả Race được đối chiếu với `race-config.json`, `leaderboard.csv` và `race-attempts.csv`.

