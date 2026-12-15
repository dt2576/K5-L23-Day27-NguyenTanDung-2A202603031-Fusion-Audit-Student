# Báo cáo cá nhân — NguyenTrongHung-2A202603147

## 1. Thông tin thành viên

- Họ tên: Nguyễn Trọng Hùng
- MSSV: 2A202603147
- Email: ngtronghung004@gmail.com
- Lớp / Nhóm: K5-L23 · Nhóm 01 (NHOM01)
- Bí danh & vai trò trong nhóm: P5 — Điều phối, quản lý thời gian, phụ trách máy CVAT `sequence_04`, tổng hợp báo cáo nhóm (`group_report.md`) và 5 slide trình bày (`present.pdf`).
- Nhánh thực hiện: A
- Sequence phụ trách: `sequence_04`

## 2. Phần việc phụ trách và đóng góp cụ thể

### T1 — Chuẩn bị môi trường, nâng cấp CVAT 3D và giữ giờ
- Nâng cấp CVAT local từ `v2.83.0` lên `v2.85.0` (đã sao lưu volume trước khi nâng cấp) để bật tính năng chiếu cuboid 3D lên ảnh camera.
- Kiểm tra sẵn sàng bằng `python check_setup.py --data data --cvat-url http://localhost:8080`.
- Đóng gói `sequence_04` ra ngoài repo (`../d27-cvat/seq04.zip`, 20 frame × 3 camera) và nạp 11 track lên CVAT local (`D27-NHOM01-seq04`, Task 59 / Job 55), xác nhận hiển thị đủ 3 camera `cam01`, `cam03`, `cam05`.
- Điều phối tiến độ nhóm theo các mốc T1–T5 và kiểm soát mốc khóa `lock-d27`.

### T2 — Chạy bảng sức khỏe `sequence_04` và góp ý ngưỡng
- Chạy `python -m labkit --health sequence_04`, bàn giao `ket-qua/track_health_04.csv` (11 track) cho P2 và P1 phân tích phân bố chung trên 41 track.
- **Ngưỡng đã đề xuất và con số làm căn cứ**: Đề xuất giữ `moving_speed_ms: 1.0` dựa trên phân bố `track_health_04.csv` (7 track xe đỗ/tĩnh có `speed_ms` từ `0.00` đến `0.75 m/s`; 4 track xe chạy có `speed_ms` từ `8.37` đến `13.14 m/s`, tách biệt hoàn toàn giữa hai nhóm) và đồng thuận với bộ ngưỡng nhánh A do P1 chốt (`calib_deg: 0.5` giữ nguyên theo tiêu chí lô).
- Khoanh vùng sớm 2 track bất thường ở đuôi phân bố `sequence_04`: `track 5` (`l_mean = 9.50 m`, `median_residual_px = 8.5 px`) và `track 90` (`8` frame, `speed_ms = 0.0`, `median_residual_px` trống).

### T3 — Xác minh 2 cờ của `sequence_04` trên CVAT
- Trước khi mở ảnh, dùng script hình học đo vùng chiếu và số điểm LiDAR trên `sequence_04` (tốn 0 lượt) để chọn đúng 1 ảnh tối ưu (`frame 6`, `cam05`) quan sát đồng thời cả 2 cờ (`track 5`: `cx = 686 px`, `362` điểm LiDAR; `track 90`: `cx = 832 px`, `0` điểm LiDAR).
- Xin duyệt lượt từ Trưởng nhật ký P3 (Trại) rồi xác minh trên CVAT Task 59 / Job 55, không sửa cuboid hay Track ID:

| Luật | Sequence | Frame | Track / Camera | Số đo từ script | Quan sát CVAT & Kết luận | Mã gốc |
| --- | --- | --- | --- | --- | --- | --- |
| `size_plausible` | `sequence_04` | 0–19 (xem f6) | `track 5` / `cam05` | `l=9.50, w=1.77, h=1.50 m`, `362` pts | **Đúng (`yes`)**: Cụm điểm LiDAR và ảnh chỉ là 1 xe con (~4.5 m) ở giữa, cuboid kéo dài tràn trống hai đầu trước và sau. | `LBL` |
| `no_support` | `sequence_04` | 4–11 (xem f6) | `track 90` / `cam05` | `< 10 pts` (thực đo `0` pts suốt f4–11) | **Đúng (`yes`)**: Bên trong cuboid trống hoàn toàn điểm LiDAR và không có xe thật trên ảnh `cam05` (box ma / ghost). | `MDL` / `LBL` |

- Tổng kết phần cá nhân: xác minh `2/2` cờ của `sequence_04`, cả `2/2` đều đúng (`Precision = 2/2`), tiêu `1/10` lượt của `sequence_04`; các xe bình thường khác trên `cam05` frame 6 đều khớp thân xe (`sync_signature = khong`).
- Đã bàn giao kết quả cho P3 ghi `audit_log.csv` (dòng 4, `reviewer=P5`), P2 cập nhật `flags_04.csv` (`checked=yes, correct=yes` tại commit `9a8882e`), và P4 tổng hợp `qc6.csv` & `decision.md`.

### T5 — Tổng hợp báo cáo nhóm và 5 slide trình bày
- Tổng hợp toàn bộ kết quả T1–T5 (ngưỡng `thresholds.yaml`, kiểm định `8/8` cờ đúng, nhật ký `14/30` lượt (`seq01: 2, seq02: 1, seq03: 7, seq04: 1, seq05: 3`), Hold-out `sequence_05` đạt `3/3` cờ đúng sau tag `lock-d27`, phiếu `qc6.csv` và `decision.md`) vào `report/team/group_report.md`.
- Hoàn thiện 5 slide `ket-qua/present.pdf` chỉ dùng bảng/biểu đồ/số liệu, không chèn ảnh dữ liệu hay ảnh chụp CVAT.

### Phiếu cá nhân
- **Một cờ đã xem trên CVAT**: `sequence_04` / frame `6` / `track 5` / `cam05` (luật `size_plausible`, `l = 9.50 m`) — cờ **đúng**, vì cụm điểm LiDAR và ảnh cho thấy vật thể chỉ là một xe con bình thường (~4.5 m) nhưng cuboid bị vẽ kéo dài tràn trống hai đầu.
- **Một lần đổi ý khi thấy số liệu mới**: Khi đọc `track_health_04.csv` thấy `track 5` có `l_mean = 9.50 m` và `median_residual_px = 8.5 px`, ban đầu mình nghi đây có thể là xe tải/xe buýt dài thật bị báo cờ giả. Sau khi đối chiếu `w = 1.77 m, h = 1.50 m` và mở CVAT frame 6 thấy hộp tràn trống hai đầu cụm điểm LiDAR, mình đổi nhận định sang lỗi vẽ kích thước cuboid (`LBL`, cờ đúng).
- **Dấu hiệu tin nhất để phân biệt calibration và đồng bộ**: So sánh độ lệch hình chiếu (px) giữa nhóm **xe đỗ** và **xe chạy** trên cùng camera và khoảng frame. Nếu cả xe đỗ lẫn xe chạy lệch đều (như `seq01 cam03 f8–19`: `18.78` vs `20.41 px`, chênh `2.06 px`) là lệch calibration (`SNS`); nếu xe đỗ khớp nền còn xe chạy lệch mạnh theo tốc độ (như `seq03 cam05 f0–9`: `2.06` vs `12.62 px`, chênh `9.67 px`) là lệch đồng bộ thời gian (`SNS` hoặc `PRC`).

## 3. Bằng chứng

- `TEAM.md` (thành viên P5, phụ trách `sequence_04`, báo cáo nhóm và 5 slide)
- `ket-qua/track_health_04.csv` (11 track của `sequence_04`)
- `ket-qua/flags_04.csv` (`track 5` và `track 90` xác nhận `checked=yes, correct=yes`, commit `9a8882e`)
- `ket-qua/audit_log.csv` (dòng 4: `sequence_04,6,5;90,cam05,P5`)
- `ket-qua/qc6.csv` và `ket-qua/decision.md` (bàn giao phần `sequence_04`: `Rework` `track 5` `LBL`, `Rework` `track 90` `MDL`, `Release` `cam05`, `Hold` `cam01/cam03`)
- `report/team/group_report.md` và `ket-qua/present.pdf` (5 slide trình bày)

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Lỗi nhiều khả năng là **lệch đồng bộ thời gian** giữa camera và LiDAR/nhãn. Xe đứng yên không thay đổi vị trí trong khoảng trễ thời gian nên hình chiếu vẫn khớp thân xe, còn xe chạy đã di chuyển một quãng tỉ lệ với vận tốc nên khung cuboid chiếu bị trượt khỏi thân xe trên ảnh. Mã nguyên nhân: `SNS` hoặc `PRC`.
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Phải khóa ngưỡng tại tag `lock-d27` trước khi chạy `sequence_05` để giữ tính độc lập cho tập kiểm tra (hold-out), tránh việc chỉnh ngưỡng ăn theo dữ liệu kiểm tra (data leakage / overfitting), từ đó đánh giá khách quan khả năng phát hiện lỗi và tỷ lệ cờ sai của bộ ngưỡng trên dữ liệu mới.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: Hai nguyên nhân có thể là: (1) **nhầm/đổi ID track (ID switch)** khiến cùng một `track_id` nhảy từ xe này sang xe khác giữa hai frame liên tiếp, hoặc (2) **lỗi đặt sai vị trí cuboid / nhảy tâm đột ngột** (hoặc thiếu frame/sai timestamp) của cùng một chiếc xe. Chỉ cần **1 lượt mở ảnh/CVAT** tại cặp frame báo cờ trên camera nhìn rõ track đó: nếu cuboid ở frame sau nhảy sang ôm một chiếc xe khác (khác cụm điểm LiDAR) thì là ID switch; nếu vẫn thuộc chiếc xe cũ nhưng hộp bị đặt lệch hẳn khỏi thân xe và điểm LiDAR thì là lỗi vị trí cuboid.



