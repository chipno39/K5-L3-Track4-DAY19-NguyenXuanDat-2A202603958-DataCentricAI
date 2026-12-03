# Báo cáo Bonus — Lab 19 (Data-Centric AI)

## 1. Bonus ⭐ — So sánh A · B · C: "Đêm giả" có thay được đêm thật không?

| Mô hình | mAP50 (tất cả) | mAP50 (tối) | Recall chung (tối) | Recall người (tối) |
|---|---:|---:|---:|---:|
| A · D19-v1 | 0.302 | 0.312 | 0.345 | 0.306 |
| B · D19-v2 (+27 khung pool thật) | 0.298 | 0.301 | 0.342 | 0.305 |
| C · v1 + 27 ảnh đêm giả (0 suất) | 0.298 | 0.294 | 0.340 | 0.289 |

Trên lát tối của tập test niêm phong, mô hình **C (v1 + 27 ảnh đêm giả, 0 suất gán nhãn)** đạt `recall_nguoi_toi = 0.289` (chênh `-0.017` so với A = `0.306` và `-0.015` so với B = `0.305`) và `mAP50_toi = 0.294` (chênh `-0.017` so với A = `0.312` và `-0.007` so với B = `0.301`), còn `mAP50_tat_ca = 0.298` (A = `0.302`, B = `0.298`).

**Vì sao đêm giả thay được một phần nhưng không thay thế hoàn toàn đêm thật:**

- *Mặt có ích (vì sao đêm giả hỗ trợ được một phần):* Hàm `lam_toi` giảm sáng phi tuyến (gamma 2.2, hệ số 0.45), thêm ám xanh và nhiễu cảm biến với chi phí **0 suất gán nhãn**, giúp bộ lọc đặc trưng bớt nhạy cảm khi độ sáng toàn cục giảm mạnh và có nhiễu hạt.

- *Giới hạn cốt lõi (vì sao không thay được đêm thật):* Đêm giả vẫn chỉ là ảnh ban ngày bị kéo tối đều — hoàn toàn thiếu các đặc trưng vật lý và ngữ cảnh của ảnh đêm thật như nguồn sáng điểm cục bộ (đèn đường, đèn pha/đèn hậu gây loá và bóng đổ đa hướng), độ tương phản cực gắt giữa vùng sáng chói và vùng tối sâu, hiện tượng nhòe chuyển động do phơi sáng lâu, cũng như sự khác biệt về bối cảnh giao lộ/hành vi người đi bộ ban đêm. Do khoảng cách miền (domain gap) này, tăng cường đêm giả chỉ đóng vai trò bổ trợ rẻ tiền cho regularization, không thể thay thế dữ liệu thu thập thật từ các phiên đêm độc lập (như B).

## 2. Bài tập về nhà #2 — Hàng chờ không phụ thuộc hộp dự đoán (tín hiệu độ sáng)

Thay tín hiệu `bat_dinh` (phụ thuộc hộp dự đoán lớp `nguoi` của M0) bằng tín hiệu **độ sáng ảnh `SANG_KHUNG`** (tính trực tiếp từ pixel ảnh, hoàn toàn độc lập với detector), giữ nguyên ngân sách **27 suất** và trần **4 khung/phiên** (`seed=0`). Tổng pool có **9 phiên tối**.

| Chính sách | Số khung | Số phiên | Khung tối (<70) | Khung thuộc phiên tối | Phiên tối phủ được | Khung M0 không đề xuất người | Độ sáng TB | Max/phiên |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| H (chỉ bất định) | 27 | 11 | 7 | 7 | 3/9 | 0 | 96.4 | 6 |
| K (bất định + 30% ngẫu nhiên) | 27 | 14 | 7 | 7 | 4/9 | 1 | 95.5 | 4 |
| S1 (độ sáng + 30% ngẫu nhiên) | 27 | 12 | 21 | 21 | 7/9 | 8 | 42.0 | 4 |
| S2 (thuần độ sáng + trần/phiên) | 27 | 8 | 27 | 27 | 8/9 | 11 | 24.8 | 4 |

**Phân tích và đánh đổi:**

- **Độ phủ phiên tối vượt trội:** Ở cùng 27 suất và trần 4 khung/phiên, chính sách **S1 (độ sáng + 30% ngẫu nhiên)** phủ được **7/9 phiên tối** (21 khung thuộc phiên tối, 21 khung tối < 70) và **S2 (thuần độ sáng + trần/phiên)** phủ tới **8/9 phiên tối** (27 khung thuộc phiên tối, 27 khung tối < 70), vượt xa **K** (4/9 phiên tối, 7 khung thuộc phiên tối) và **H**.

- **Khắc phục điểm mù của detector:** Vì `SANG_KHUNG` không dựa vào hộp dự đoán của M0, hàng chờ S1 và S2 lấy được lần lượt **8** và **11** khung mà M0 không đề xuất người nào (so với 0 ở H và 1 ở K) — đúng nhóm khung dễ bị M0 bỏ sót người hoàn toàn vào ban đêm.

- **Đánh đổi cần lưu ý:** Tín hiệu độ sáng không biết trong khung tối đó thực sự có người hay chỉ là khung đường vắng (nguy cơ tốn một phần suất vào ảnh đêm không có người), và nếu bỏ hẳn phần ngẫu nhiên (như S2) thì không còn mẫu nền sáng để theo dõi trượt miền ban ngày. Do đó **S1 (ưu tiên độ sáng thấp + 30% mẫu nền ngẫu nhiên + trần/phiên)** là phương án cân bằng tốt nhất khi mục tiêu là cải thiện lát cắt thiếu sáng mà tránh điểm mù của mô hình cũ.
