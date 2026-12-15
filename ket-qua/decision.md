# Quyết định bàn giao · Day 27 (P4 · Hoàng Thu Hương)

| Sequence | Đơn vị (camera/track/đoạn) | Quyết định | Con số làm bằng chứng | Điều kiện |
| --- | --- | --- | --- | --- |
| sequence_01 | cam03 · frame 8–19 | Rework · SNS | `calib_step` 1.10° (flags_01 checked=yes, correct=yes); residual hai nhóm 18.78 / 20.41 px → cả xe đỗ và xe chạy đều lệch | Hiệu chuẩn lại cam03 hoặc loại frame 8–19, chạy lại `calib_step` để 0 cờ |
| sequence_01 | track 3 · frame 10–19 | Rework · LBL | `size_drift` 25% so ba frame đầu (flags_01 đã xác nhận) | Vẽ lại chiều dài cuboid khớp cụm điểm LiDAR, kiểm lại tối thiểu 1 frame |
| sequence_01 | cam01, cam05 | Hold | Chưa mở kiểm | Mở 1 frame có cả xe đỗ và xe chạy mỗi camera; nếu xe đỗ lệch như xe chạy thì Rework SNS |
| sequence_02 | cam03 · track 8 · frame 10 | Hold | Script 18.72 px; chênh trung vị nhóm chạy–chậm tại frame −0.02 px; track 4 cùng frame 1.55 px gần khớp (review_quang_seq02) | Kiểm frame 9–11 và phép ghép detection; hộp track 8 bị cắt mép dưới nên chưa gán SNS/PRC/LBL |
| sequence_02 | cam01, cam05 | Hold | Chưa mở | Kiểm 1 frame có xe đỗ và xe chạy mỗi camera |
| sequence_03 | cam05 · frame 0–9 | Rework · SNS | `moving_only` 9.7 px: nhóm đỗ 2.06 px, nhóm chạy 12.62 px; frame 5 track 6 = 2.39 px (≤ `moving_px` 6.0), track 9 = 8.76 px → chênh 3.7 lần, khớp chữ ký đồng bộ | Đồng bộ lại timestamp cam05 frame 0–9 hoặc loại đoạn; nếu log cho thấy lỗi pipeline ghi PRC; chạy lại để 0 cờ |
| sequence_03 | track 2 · frame 6–9 | Rework · LBL | `yaw_flip` 180° > `yaw_jump_deg` 90°; frame 6 cam05 heading đảo mũi/đuôi | Sửa heading/yaw track 2, kiểm lại 1 frame |
| sequence_03 | track 4 và track 6 · frame 11–12 | Rework · LBL | `implied_speed` 84 m/s; ID 4 và 6 đổi chỗ trên cam01 và cam05 | Gán lại ID theo vật thể, kiểm lại frame 11–12 |
| sequence_03 | cam01 · frame 5 | Release (mẫu frame 5) | track 9 lệch trái ~1.29 px; mốc đỗ track 5 lệch phải ~2.56 px; ngược chiều, đều dưới `moving_px` 6.0; nhóm đỗ 2.96 / chạy 2.40 px, chênh −0.56 | Chỉ phạm vi frame 5; track 9 đã dùng 3/3 lượt, không mở thêm |
| sequence_03 | cam03 · frame 5 | Hold | track 9 bị cắt mép; mốc đỗ track 2 lệch trái và dưới ~4.80 px (< 6.0); track 5 không có trong ảnh | Cần frame/camera thấy trọn track 9, hoặc kiểm track 7 cùng ảnh; giữ `chua_kiem` |
| sequence_04 | track 5 · frame 0–19 | Rework · LBL | `size_plausible` l=9.50 m ngoài `car_size_range.l` [3.0, 6.0]; P5 frame 6 cam05 thấy cuboid dài quá thân xe | Vẽ lại chiều dài theo cụm điểm LiDAR, kiểm lại tối thiểu 1 frame |
| sequence_04 | track 90 · frame 4–11 | Rework · MDL | `no_support` < 10 điểm trong 8 frame > `no_support_frames` 3; P5 không thấy xe trên ảnh | Xóa box ma frame 4–11, chạy lại `no_support` = 0 cờ |
| sequence_04 | cam05 | Release | Không có cờ `calib_step`/`moving_only`; P5 frame 6 cam05 thấy các xe khác khớp thân xe | — |
| sequence_04 | cam01, cam03 | Hold | Chưa mở kiểm | Mở 1 frame có cả xe đỗ và xe chạy để xác nhận không lệch calib/đồng bộ |
| sequence_05 | cam01 · frame 12–19 | Rework · SNS | `calib_step` 0.75° > `calib_deg` 0.5° (flags_holdout checked=yes, correct=yes); P2 frame 12 cam01: track 3 và track 8 cùng lệch một hướng dù cuboid ôm sát point cloud → chữ ký calibration | Hiệu chuẩn lại cam01 hoặc loại frame 12–19, chạy lại `calib_step` để 0 cờ. Giới hạn: chưa ghi số px xe đỗ/xe chạy riêng cho cam01 |
| sequence_05 | track 3 và track 8 · frame 14–15 | Rework · LBL | `implied_speed` 95 m/s và 91 m/s > `v_max_car_ms` 50; P2 cam01 + 3D: ID 3 và 8 hoán đổi giữa frame 14 và 15 | Gán lại ID theo vật thể, kiểm lại frame 14–15; track 3/8 đã dùng 3/3 lượt |
| sequence_05 | cam03, cam05 | Hold | Không có cờ mức camera; chưa mở ảnh | Kiểm 1 frame có xe đỗ và xe chạy mỗi camera, tránh track 3/8 |

Mã nguyên nhân: `LBL` (người gán nhãn; box ma chấp nhận cả `MDL`), `MDL` (mô hình tiền gán nhãn / box ma), `SNS` (cảm biến/calib; đồng bộ chấp nhận cả `PRC`), `PRC` (quy trình/xử lý dữ liệu; đồng bộ chấp nhận cả `SNS`).
Hold: ghi rõ cần kiểm gì thêm.

`ket-qua/qc6.csv` chỉ đếm cờ mức camera (`calib_step`, `moving_only`); cờ mức track/label (`yaw_flip`, `implied_speed`, `size_drift`, `size_plausible`, `no_support`) được quyết định trong bảng trên.
