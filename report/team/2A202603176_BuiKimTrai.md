# Báo cáo cá nhân — BuiKimTrai-2A202603176

## 1. Thông tin thành viên

- Họ tên: Bùi Kim Trại
- MSSV: 2A202603176
- Email: buikimtrai2k5@gmail.com
- Bí danh & vai trò trong nhóm: P3 — Trưởng nhật ký, quản lý `ket-qua/audit_log.csv` và ngân sách 30 lượt mở ảnh cho cả nhóm

## 2. Phần việc phụ trách và đóng góp cụ thể

- Ngưỡng đã đề xuất và con số làm căn cứ: Phối hợp rà soát phân bố 41 track từ `ket-qua/track_health_01..04.csv` cùng P1 (Quang): đồng thuận `size_cv = 0.05` (40/41 track `<= 0.0210`, riêng `sequence_01 track 3 = 0.1111`), `yaw_jump_deg = 90°` (40/41 track `= 0°`, riêng `sequence_03 track 2 = 180°`), `moving_speed_ms = 1.0` (tách 25 track chậm `0–0.75 m/s` khỏi 16 track chạy `6.77–13.36 m/s`), và giữ `calib_deg = 0.5` theo tiêu chí lô.
- Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao): Với vai trò P3 quản lý sổ nhật ký chung (4 máy còn lại giữ CVAT `seq01..04`), đã cấp lượt và đối chiếu trực tiếp kết quả xác nhận từ thành viên — điển hình tại `sequence_04 / frame 6 / track 5 & track 90 / cam05` (P5 Hùng mở 1 ảnh kiểm 2 cờ): cả hai cờ đều **đúng** (`Track 5` báo `l=9.50 m` nhưng trên ảnh `cam05` và 362 điểm LiDAR thực chất là xe con `~4.5 m`, hộp tràn trống 2 đầu → `LBL`; `Track 90` có `0` điểm LiDAR và trống trên `cam05` → box ma/ghost, `LBL`/`MDL`). Ngoài ra điều phối xác nhận `calib_step` tại `sequence_01 / frame 8 / track 4 & 10 / cam03` (đúng) và `yaw_flip`, `implied_speed` tại `sequence_03`.
- Một lần đổi ý khi thấy số liệu mới: Ban đầu `sequence_02` có `0` cờ và `median_residual_px` của `track 8` chỉ là `4.6 px`, dễ nghiêng về nhận định sạch; nhưng khi xem chi tiết theo từng frame thấy `track 8` tại `frame 10 cam03` vọt lên `18.72 px` nên quyết định duyệt cấp `1` lượt kiểm mẫu (quan sát thực tế thấy hộp bị cắt mép dưới `y_max=1416.06 px` và lệch đường biên → ủng hộ giữ `Hold cam03/track8/frame10` thay vì kết luận `Release`). Đồng thời thống nhất chuẩn ghi sổ: nhiều track kiểm trong cùng 1 ảnh `(seq, frame, cam)` (như `4;10`, `4;8`, `5;90`, `6;9`, `4;6`) được ghi nguyên vẹn các `track_id` đã quan sát trong cùng 1 dòng ảnh mở để vừa phản ánh đúng `1 ảnh mới = 1 lượt`, vừa không sửa hay giấu ID của lượt mở.
- Dấu hiệu tin nhất để phân biệt calibration và đồng bộ: Đối chiếu cặp **xe đỗ và xe chạy trên cùng camera và cùng frame** kèm số đo px. Ở `sequence_01 / cam03 / frame 8–19`, cả xe đỗ (`track 4`, `0.36 m/s`, trung vị nhóm chậm `18.78 px`) và xe chạy (`track 10`, `13.36 m/s`, trung vị nhóm chạy `20.41 px`) đều lệch cùng kiểu trên ảnh (chênh `2.06 px`) → **calibration (`SNS`)**. Ngược lại ở `sequence_03 / cam05 / frame 0–9`, `P4` xác nhận tại `frame 5` xe đỗ (`track 6`, `0.45 m/s`) lệch tâm `2.39 px` (≤ `moving_px` `6.0`), còn xe chạy (`track 9`, `11.0 m/s`) lệch `8.76 px` (~3,7 lần), trung vị cả đoạn `2.06 px` vs `12.62 px` (chênh `9.7 px`) → **đồng bộ (`SNS`)**.

## 3. Bằng chứng

- Các dòng đã ghi / phụ trách trong `ket-qua/` (`thresholds.yaml`, `audit_log.csv`, `flags_0N.csv`, `qc6.csv`, `decision.md`, `present.pdf`): Phụ trách lập, điều phối quỹ 30 lượt và ghi toàn bộ `ket-qua/audit_log.csv`. Hiện đã chốt **14 / 30 lượt** (`sequence_01`: `2/10` ở frame 8 `track 4;10` `cam03` và frame 10 `track 3` `3D_front`; `sequence_02`: `1/10` ở frame 10 `track 4;8` `cam03`; `sequence_03`: `7/10` ở frame 5 `track 6;9` `cam05`, frame 6 `track 2` `cam05`, frame 11 & 12 `track 4;6` `cam01`, frame 11 `track 4;6` `cam05`, và bổ sung đợt 2 tại frame 5 `track 9` trên `cam01` & `cam03`; `sequence_04`: `1/10` ở frame 6 `track 5;90` `cam05`; `sequence_05`: `3/10` ở frame 12, 14, 15 `track 3;8` `cam01` — xác nhận `3/3` cờ holdout đúng). Ghi nhận trung thực: xét theo từng ID xuất hiện trong ảnh, `track 6` của `sequence_03` có mặt trong 4 ảnh (`frame 5 cam05`, `11 cam01`, `12 cam01`, `11 cam05` — gồm 1 lượt `6;9` và 3 lượt `4;6`), vượt trần 3 lượt/track thực tế 1 lượt; đã khóa hẳn không cấp thêm lượt cho `track 4`, `track 6`, `track 9` của `sequence_03` (đã chạm `3/3`) và `track 3`, `track 8` của `sequence_05` (đã chạm `3/3`), đồng thời ghi nhận thẳng vào sổ/báo cáo thay vì đổi ID. Cả nhóm thống nhất dừng mở thêm ảnh tại `14 / 30` lượt (còn dư `16` lượt chưa dùng, các camera chưa kiểm giữ `Hold` kèm điều kiện trong `qc6.csv` và `decision.md`). Đã hoàn tất bàn giao cho `P2` (`Dũng`), `P4` (`Hương`) và `P5` (`Hùng`).

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Lỗi nhiều khả năng là **lệch đồng bộ thời gian** (camera và LiDAR/nhãn lệch timestamp nên xe đứng yên vẫn khớp, còn xe đang chạy dịch chuyển trong khoảng lệch nên hộp trượt khỏi thân xe). Mã nguyên nhân gốc: **`SNS` hoặc `PRC`** (tài liệu Day 27 chấp nhận cả hai mã cho lỗi đồng bộ).
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Vì `sequence_05` là **sequence kiểm tra giữ lại (hold-out)**. Khóa ngưỡng bằng tag `lock-d27` trước khi chạy giúp tránh chỉnh ngưỡng theo kết quả trên tập kiểm tra (rò dữ liệu / overfit), bảo đảm tính khách quan khi đánh giá bộ kiểm tra.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: Hai nguyên nhân có thể là **(1) Đổi ID (`ID swap`)** khiến track nhảy từ xe này sang xe khác giữa hai frame liên tiếp, hoặc **(2) Lỗi vị trí cuboid / nối track qua khoảng mất dữ liệu** (box đặt sai vị trí đột ngột ở một frame). **Một lượt mở ảnh để phân biệt:** mở camera nhìn thấy track đó tại cặp frame bị gắn cờ để kiểm tra xem hai xe có bị tráo `track_id` cho nhau hay chỉ có một xe với cuboid nhảy lệch khỏi thân xe.
