# Báo cáo cá nhân — NguyenTruongGiang-2A202603073

## 1. Thông tin thành viên

- Họ tên: Nguyễn Trường Giang
- MSSV: 2A202603073
- Email: truonggiangbg00@gmail.com
- Tài khoản: Derr
- Bí danh & vai trò trong nhóm: P3 — Trưởng nhật ký (`ket-qua/audit_log.csv`, quản lý và giữ quỹ 30 lượt mở ảnh; tối đa 10 lượt/sequence, 3 lượt/track)

## 2. Phần việc phụ trách và đóng góp cụ thể

- **Quản lý nhật ký và điều phối quỹ 30 lượt:** Khởi tạo và là đầu mối duy nhất cập nhật `ket-qua/audit_log.csv`; đã đối chiếu kết quả chạy T2–T3 của nhóm (41 track trong `track_health_01..04.csv`, 8 cờ trong `flags_01..04.csv`), ghi nhận 2 lượt mở ảnh đầu tiên của P1 trên `sequence_01` (`cam03`, frame 7 và 8, track 7; giữ nguyên nguyên tắc xem lại `track 2` trên cùng ảnh đã mở không tính thêm lượt) và lập kế hoạch ưu tiên kiểm nốt 6 cờ chưa xem trên `sequence_03..04` kèm quỹ dự phòng cho `sequence_05` (mỗi luật hiện chỉ có 1–2 cờ nên bắt buộc xem toàn bộ 8/8 cờ trước mốc `lock-d27`).
- **Ngưỡng đã đối chiếu / đồng thuận cùng P1 và con số làm căn cứ:** Dựa trên 41 track của 4 sequence trong `ket-qua/track_health_01..04.csv` và phân tích theo frame trong `ket-qua/thresholds.yaml` / `ket-qua/check_report.md`:
  - `moving_speed_ms: 1.0` tách rõ hai cụm vận tốc: 25/41 track chậm/đỗ (0–0,75 m/s) và 16/41 track chạy (6,77–13,36 m/s).
  - `moving_px: 6.0` (chênh trung vị xe chạy trừ xe chậm lớn nhất ở `seq01/02/03/04` lần lượt là 3,85 / 4,48 / 13,79 / 4,03 px; riêng `seq02` có 0 cờ, thử hạ về 4 px chỉ phát sinh 1 frame đơn lẻ trên `cam03` và `cam05` chưa đủ 3 frame liên tiếp nên giữ 6,0 px để tránh cờ nhiễu làm hao quỹ 30 lượt).
  - `calib_min_frames: 3` giữ đoạn `cam03` của `seq01` vượt tiêu chí lô 0,5° suốt 12 frame liên tiếp (frame 8–19) và lọc dao động 1–2 frame.
- **Một cờ đã xem trên CVAT (`seq / frame / track / camera`, đúng hay sai, vì sao):** ...
  *(Hiện nhật ký đã ghi 2 lượt xem cờ `calib_step` của P1 tại `sequence_01 / frame 7–8 / track 7 / cam03`; sẽ cập nhật cờ P3 trực tiếp xem và kết luận đúng/sai sau khi nhóm hoàn tất kiểm chứng 6 cờ còn lại của T3 và hold-out T4)*
- **Một lần đổi ý khi thấy số liệu mới:** ...
  *(Chưa phát sinh tình huống đảo ngược kết luận đã chốt; sẽ cập nhật sau khi hoàn tất đối chiếu CVAT ở T3–T4)*
- **Dấu hiệu tin nhất để phân biệt calibration và đồng bộ:** So sánh độ lệch hình chiếu trung vị (px) giữa **xe đỗ/chậm** và **xe chạy** trên cùng một camera và cùng khoảng frame (theo số đo trong `ket-qua/check_report.md`):
  - **Calibration (`SNS`):** cả hai nhóm xe cùng tăng độ lệch theo bước nhảy từ một frame k rồi giữ nguyên, vượt tiêu chí lô 0,5° (≈ 8,73 px tại fx = 1000 px). Trên `sequence_01` `cam03`, từ frame 7 sang frame 8, trung vị xe chậm nhảy từ **1,46 px → 19,09 px** và xe chạy nhảy từ **3,49 px → 22,17 px**, trong khi cùng frame 8 trên `cam01` chỉ **2,84 / 2,67 px** và `cam05` chỉ **3,23 / 2,86 px**.
  - **Đồng bộ thời gian (`SNS`/`PRC`):** xe đỗ/chậm vẫn khớp nhưng xe chạy lệch lớn hơn rõ rệt và tăng theo vận tốc. Trên `sequence_03` `cam05` tại frame 0, xe chậm chỉ lệch **1,56 px** còn xe chạy lệch **14,98 px** (chênh trung vị toàn đoạn frame 0–9 là **9,7 px** — cần xác nhận bằng lượt mở ảnh CVAT ở T3).

## 3. Bằng chứng

- Các dòng đã ghi / phụ trách trong `ket-qua/` (`audit_log.csv`, đối chiếu với `thresholds.yaml`, `flags_01..04.csv`, `check_report.md`): ...
  - [ket-qua/audit_log.csv](../../ket-qua/audit_log.csv): hiện đã ghi **2 / 30** lượt thực tế (dòng 2–3: `sequence_01`, `cam03`, frame 7 và 8, track 7, reviewer `P1`), trong giới hạn `2/10` lượt của `sequence_01` và `2/3` lượt của track 7; chờ ghi đủ các lượt xác nhận 6 cờ còn lại (`sequence_03..04`), đối chiếu lượt của P1 nếu có mở thêm camera, và lượt hold-out `sequence_05` để chốt tổng `X/30` gửi P5.
  - Đối chiếu nguồn: [ket-qua/thresholds.yaml](../../ket-qua/thresholds.yaml), [ket-qua/flags_01.csv](../../ket-qua/flags_01.csv) đến [ket-qua/flags_04.csv](../../ket-qua/flags_04.csv), [ket-qua/check_report.md](../../ket-qua/check_report.md).

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Lỗi nhiều khả năng là **lệch đồng bộ thời gian (time-sync)** giữa camera và LiDAR. Vì xe đỗ đứng yên (v ≈ 0) nên dù thời điểm chụp ảnh và quét LiDAR chênh nhau một khoảng Δt, vị trí xe không đổi và hình chiếu cuboid vẫn khớp ảnh; trong khi xe đang chạy đã di chuyển được một quãng Δs = v · Δt trong khoảng trễ đó nên cuboid bị lệch 10 px khỏi thân xe theo hướng di chuyển (khác với lỗi calibration làm cả xe đỗ lẫn xe chạy lệch như nhau). Mã nguyên nhân gốc: **`SNS`** (cảm biến/timestamp) hoặc **`PRC`** (quy trình đồng bộ/xử lý dữ liệu).
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Vì `sequence_05` là tập kiểm tra độc lập (**hold-out**) dùng để đánh giá khách quan khả năng tổng quát hóa của bộ ngưỡng và luật kiểm tra trên dữ liệu chưa từng thấy. Nếu chỉnh ngưỡng sau khi đã xem kết quả `sequence_05`, bộ kiểm tra sẽ bị **rò rỉ dữ liệu / quá khớp (data leakage / overfitting)** vào tập kiểm tra, làm kết quả đánh giá tỉ lệ bắt lỗi và cờ sai mất tính trung thực khi áp dụng cho các lô dữ liệu mới. Khóa bằng tag `lock-d27` ở phút 80 đảm bảo ngưỡng được chọn hoàn toàn từ `sequence_01..04`.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời:
     - **Hai nguyên nhân có thể:** (1) **Đổi ID (ID switch / ID swap — `LBL`)**: cùng một `track_id` ở frame trước gắn cho xe A nhưng sang frame kế tiếp bị gán nhảy sang một xe B khác cách đó ~8 m (với chu kỳ 0,1 s tương ứng 8 / 0,1 = 80 m/s), hoặc nối nhầm track qua khoảng mất dữ liệu (`PRC`); (2) **Lỗi vị trí cuboid đột biến (bad box / nhảy tọa độ cục bộ — `LBL`)**: ở một frame, cuboid của chính `track_id` đó bị đặt lệch hẳn sang chỗ trống không khớp thân xe, tạo bước nhảy tâm giả.
     - **Một lượt mở ảnh để phân biệt:** Mở đúng 1 lượt tại frame xảy ra bước nhảy (`frame_to` của cờ `implied_speed`) trên camera nhìn rõ khu vực cuboid đó trong CVAT (kết hợp kiểm tra cụm điểm LiDAR): nếu cuboid của `track_id` đang **ôm khít một chiếc xe con thật khác** trên ảnh và điểm LiDAR thì là **đổi ID (ID switch)**; nếu cuboid nằm **lơ lửng ở khoảng trống / không khớp với chiếc xe nào** trên ảnh và điểm LiDAR (trong khi xe cũ vẫn ở gần vị trí trước) thì là **lỗi vị trí cuboid / box nhảy sai**.
