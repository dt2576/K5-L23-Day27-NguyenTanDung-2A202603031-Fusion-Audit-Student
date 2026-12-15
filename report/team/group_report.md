# Báo cáo nhóm · Day 27 · Nhóm 01 (NHOM01)

## 1. Thông tin nhóm

- Tên nhóm (mã nhóm): Nhóm 01 (NHOM01) — Lớp `K5-L23`
- Nhánh thực hiện: **A** (giữ nguyên 6 luật có sẵn trong `scripts/fusion_checks_l2.py`, chỉ chỉnh ngưỡng có giải trình tại `ket-qua/thresholds.yaml`, giữ nguyên tiêu chí lô `calib_deg: 0.5`)
- Repo nhóm: `K5-L23-Day27-NguyenTanDung-2A202603031-Fusion-Audit-Student`
- Danh sách thành viên, MSSV và phân công vai: xem [TEAM.md](../../TEAM.md)

## 2. Tóm tắt ngưỡng và kết quả kiểm định tập thực hành (`sequence_01..04`)

- **Bảng ngưỡng đã khóa tại tag `lock-d27` (commit `1a6f0d9`)**: xây dựng từ phân bố 41 track của `ket-qua/track_health_01..04.csv` (chi tiết tại `ket-qua/thresholds.yaml` và `ket-qua/threshold_analysis.md`):
  - `calib_deg: 0.5` (tiêu chí lô cố định, ≈ 9 px tại `fx = 1000 px`), `calib_min_frames: 3`
  - `moving_px: 6.0`, `moving_speed_ms: 1.0` (tách 25 track chậm `0.00–0.75 m/s` và 16 track chạy `6.77–13.36 m/s`)
  - `size_cv: 0.05` (40/41 track `≤ 0.0210`; `seq01 track 3 = 0.1111`), `yaw_jump_deg: 90` (40/41 track `= 0°`; `seq03 track 2 = 180°`)
  - `v_max_car_ms: 50` (tốc độ trung vị tối đa `13.36 m/s`), `no_support_frames: 3`, `min_points: 10`, `car_size_range.l: [3.0, 6.0]` (40/41 track `4.21–4.90 m`; `seq04 track 5 = 9.50 m`)
- **Kết quả xác minh 6 luật trên `sequence_01..04`** (`ket-qua/check_report.md`, `ket-qua/flags_01..04.csv`):
  - Tổng **8 cờ** (`flags_01 = 2`, `flags_02 = 0`, `flags_03 = 4`, `flags_04 = 2`), đã xác minh CVAT **8/8 cờ đúng, 0 cờ sai (`Precision tập thực hành = 8/8`)**: `calib_step` (`1/1`), `moving_only` (`1/1`), `size_plausible` (`1/1`), `size_drift` gồm `yaw_flip` (`2/2`), `implied_speed` (`2/2`), `no_support` (`1/1`).
  - **Sequence 02 (0 cờ)**: P1 kiểm mẫu `cam03 frame 10` (`review_quang_seq02.md`): `track 4` (`1.55 px`) gần khớp; `track 8` (`18.72 px`) hộp bị cắt mép dưới và lệch biên trong khi chênh trung vị nhóm là `-0.02 px` — không cộng vào precision, giữ `Hold` kiểm thêm `frame 9–11`.
- **Phân biệt Calibration và Đồng bộ thời gian**:
  - `sequence_01 / cam03 / frame 8–19`: trung vị nhóm chậm `18.78 px`, nhóm chạy `20.41 px`, chênh `2.06 px` → cả hai nhóm lệch đều (`calib_step = 1.10° > 0.5°`), xác nhận **Calibration (`SNS`)**.
  - `sequence_03 / cam05 / frame 0–9`: trung vị nhóm chậm `2.06 px`, nhóm chạy `12.62 px`, chênh `9.67 px` (frame 5: xe đỗ `track 6` `0.45 m/s` lệch `2.39 px`, xe chạy `track 9` `11.0 m/s` lệch `8.76 px`, gấp ~3.7 lần) → xe đỗ khớp, chỉ xe chạy lệch, xác nhận **Đồng bộ thời gian (`SNS` / `PRC`)**.
- **Quỹ lượt mở ảnh đã dùng (chốt cuối)**: **`14 / 30` lượt** trong `ket-qua/audit_log.csv` (`seq01 = 2`, `seq02 = 1`, `seq03 = 7`, `seq04 = 1`, `seq05 = 3`; còn dư **16 / 30** lượt). Trong đó: `track 3` & `track 8` của `sequence_05` và `track 9` của `sequence_03` đã chạm trần 3/3 lượt nên không mở thêm; ghi nhận trung thực `track 6` của `sequence_03` xuất hiện trong 4 ảnh (gồm 1 lượt đối chứng `moving_only` và 3 lượt `implied_speed`), không mở thêm ảnh và không sửa ID để né kiểm tra.

## 3. Kết quả sequence kiểm tra (`sequence_05` — Hold-out)

Chạy đúng **1 lần** bằng bộ ngưỡng giữ nguyên theo tag `lock-d27` (commit `75316b3`), sau đó P2 xác minh CVAT cả 3 cờ bằng 3 lượt trên `cam01` (frame 12, 14, 15; commit `be032d3`, `ket-qua/flags_holdout.csv`). **Precision tập Hold-out: `3/3` (0 cờ sai):**

| Luật | Camera / Track | Khoảng frame | Giá trị đo từ script | Kết quả xác minh CVAT | Mã nguyên nhân |
| --- | --- | --- | --- | --- | --- |
| `calib_step` | `cam01` | 12–19 | `0.75 deg` (> `0.5°`) | **Đúng (`yes`)**: Cuboid ôm sát point cloud nhưng hình chiếu xe đỗ và xe chạy (track 3 và track 8) cùng lệch khỏi vật thể theo một hướng trên `cam01` tại frame 12. | `SNS` (Calibration) |
| `implied_speed` | `track 3` | 14–15 | `95 m/s` (> `50 m/s`) | **Đúng (`yes`)**: Track 3 bị hoán đổi ID với Track 8 giữa frame 14 và 15. | `LBL` (ID Switch) |
| `implied_speed` | `track 8` | 14–15 | `91 m/s` (> `50 m/s`) | **Đúng (`yes`)**: Track 8 bị hoán đổi ID với Track 3 giữa frame 14 và 15. | `LBL` (ID Switch) |

Bộ ngưỡng khóa tại `lock-d27` tổng quát hóa tốt trên dữ liệu Hold-out (`Precision thực hành = 8/8`, `Precision Hold-out = 3/3`), bắt đúng đồng thời lỗi cảm biến (`calib_step`) và lỗi gán nhãn (`ID switch`) mà không phát sinh cờ sai.

## 4. Quyết định bàn giao và điều kiện

Tổng hợp quyết định ở **đơn vị nhỏ nhất** (khớp hoàn toàn với `ket-qua/qc6.csv` và `ket-qua/decision.md` của P4):

- **Rework (9 đơn vị đã xác nhận lỗi trên `sequence_01..05`)**:
  1. `sequence_01 · cam03 (f8–19)` — **`SNS`** (`calib_step 1.10°`): hiệu chuẩn lại `cam03` hoặc loại đoạn f8–19, chạy lại `calib_step = 0` cờ.
  2. `sequence_01 · track 3 (f10–19)` — **`LBL`** (`size_drift +25%`): vẽ lại chiều dài cuboid khớp cụm điểm LiDAR, kiểm lại tối thiểu 1 frame.
  3. `sequence_03 · cam05 (f0–9)` — **`SNS` / `PRC`** (`moving_only 9.7 px`): đồng bộ lại timestamp `cam05` f0–9 hoặc loại đoạn (nếu do pipeline ghi `PRC`), chạy lại `moving_only = 0` cờ.
  4. `sequence_03 · track 2 (f6–9)` — **`LBL`** (`yaw_flip 180°`): sửa heading/yaw `track 2`, kiểm lại 1 frame.
  5. `sequence_03 · track 4 & track 6 (f11–12)` — **`LBL`** (`implied_speed 84 m/s`, ID swap): gán lại đúng ID theo vật thể, kiểm lại f11–12.
  6. `sequence_04 · track 5 (f0–19)` — **`LBL`** (`size_plausible l = 9.50 m`): thu gọn chiều dài cuboid khớp xe con theo LiDAR (`l ∈ [3.0, 6.0] m`), kiểm lại 1 frame.
  7. `sequence_04 · track 90 (f4–11)` — **`MDL` / `LBL`** (`no_support 0 pts`, box ma): xóa cuboid ma f4–11, chạy lại `no_support = 0` cờ.
  8. `sequence_05 · cam01 (f12–19)` — **`SNS`** (`calib_step 0.75°`, xe đỗ và xe chạy cùng lệch một hướng trên `cam01`): hiệu chuẩn lại `cam01` về ≤ `0.5°` hoặc loại đoạn f12–19, chạy lại `calib_step = 0` cờ.
  9. `sequence_05 · track 3 & track 8 (f14–15)` — **`LBL`** (`implied_speed 95 & 91 m/s`, ID switch giữa f14–15): gán lại đúng ID theo vật thể, kiểm lại f14–15 (`track 3/8` đã hết quỹ 3 lượt).
- **Release (2 đơn vị camera đã xác minh sạch mức camera)**:
  1. `sequence_03 · cam01` *(mẫu frame 5; lỗi ID swap `track 4 & 6` f11–12 tách Rework riêng)*: `track 9` lệch trái `~1.29 px`, mốc đỗ `track 5` lệch phải `~2.56 px` (ngược chiều, đều dưới `moving_px = 6.0`; nhóm đỗ `2.96` / chạy `2.40 px`, chênh `-0.56 px` → không có chữ ký calib/đồng bộ; `track 9` đã dùng 3/3 lượt).
  2. `sequence_04 · cam05` *(ngoài `track 5` và `track 90` tách Rework riêng)*: không cờ `calib_step`/`moving_only`, các xe còn lại khớp thân xe trên `cam05` frame 6.
- **Hold (10 đơn vị camera kèm điều kiện mở lại rõ ràng)**:
  1. `sequence_02 · cam03` (`track 8`, frame 10): hộp bị cắt mép dưới (`18.72 px`, chênh trung vị nhóm `-0.02 px`) → kiểm thêm f9–11 và phép ghép detection trước khi gán mã lỗi.
  2. `sequence_03 · cam03` (frame 5): đã mở nhưng `track 9` bị cắt mép ảnh; mốc đỗ `track 2` lệch trái/dưới `~4.80 px` (`< 6.0 px`), `track 5` không có trong ảnh → giữ `Hold` (`chua_kiem`), cần frame thấy trọn `track 9` hoặc kiểm `track 7` cùng ảnh.
  3. **8 camera chưa mở ảnh** (`seq01 cam01/05`, `seq02 cam01/05`, `seq04 cam01/03`, `seq05 cam03/05`): mở kiểm mẫu 1 frame có cả xe đỗ và xe chạy mỗi camera để xác minh calib/đồng bộ (với `seq05 cam03/05`, tránh dùng `track 3/8` vì đã hết quỹ 3 lượt).

## 5. Tổng hợp đóng góp và phần nâng cao

- Đủ 5 báo cáo cá nhân và Exit ticket (3 câu) cho từng MSSV trong `TEAM.md`:
  - `report/team/2A202603031_NguyenTanDung.md` (P2)
  - `report/team/2A202603146_NgoThiMinhQuang.md` (P1)
  - `report/team/2A202603176_BuiKimTrai.md` (P3)
  - `report/team/2A202603143_HoangThuHuong.md` (P4)
  - `report/team/2A202603147_NguyenTrongHung.md` (P5)
- Phần nâng cao Xưởng tính năng CVAT: nhóm tập trung hoàn thiện đầy đủ và chuẩn xác phần chính Nhánh A, không thực hiện phần điểm cộng tùy chọn.
