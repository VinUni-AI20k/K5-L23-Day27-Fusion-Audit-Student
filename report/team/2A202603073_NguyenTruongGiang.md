# Báo cáo cá nhân — NguyenTruongGiang-2A202603073

## 1. Thông tin thành viên

- Họ tên: Nguyễn Trường Giang
- MSSV: 2A202603073
- Email: truonggiangbg00@gmail.com
- Tài khoản: Derr
- Bí danh & vai trò trong nhóm: P3 — Trưởng nhật ký (`ket-qua/audit_log.csv`, quản lý và giữ quỹ 30 lượt mở ảnh; tối đa 10 lượt/sequence, 3 lượt/track)

## 2. Phần việc phụ trách và đóng góp cụ thể

- Phạm vi phụ trách chính: Chuẩn bị và làm đầu mối duy nhất ghi nhận `ket-qua/audit_log.csv`, điều phối thứ tự xem cờ trên CVAT sao cho mỗi luật được kiểm ≥ 3 cờ (hoặc toàn bộ nếu ít hơn), đảm bảo giới hạn 30 lượt cả nhóm / 10 lượt mỗi sequence / 3 lượt mỗi track, và dành quỹ lượt dự phòng cho `sequence_05`.
- Ngưỡng đã đề xuất và con số làm căn cứ: ...
  *(Chờ hoàn thiện sau T2 khi nhóm có `ket-qua/track_health_01..04.csv` và chốt `ket-qua/thresholds.yaml`)*
- Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao): ...
  *(Chờ hoàn thiện sau T3 khi nhóm giải nén `data/` và xác nhận cờ thực tế trên CVAT)*
- Một lần đổi ý khi thấy số liệu mới: ...
  *(Chờ hoàn thiện sau T3–T4 dựa trên số liệu thực tế trong `flags_01..04.csv` / `audit_log.csv`)*
- Dấu hiệu tin nhất để phân biệt calibration và đồng bộ: So sánh độ lệch hình chiếu trung vị (px) giữa **xe đỗ** và **xe chạy** trên cùng một camera và cùng khoảng frame. Nếu cả xe đỗ lẫn xe chạy đều lệch một khoảng tương đương nhau và nhảy bậc từ một frame k rồi giữ nguyên (vượt tiêu chí lô 0,5° ≈ 9 px tại tâm ảnh với fx = 1000 px) thì là lỗi **calibration** (`SNS`). Nếu xe đỗ vẫn khớp nhưng chỉ xe chạy bị lệch theo hướng di chuyển và độ lệch tăng theo vận tốc thì là lỗi **đồng bộ thời gian** (`SNS`/`PRC`). *(Sẽ bổ sung số đo px cụ thể của nhóm sau T3.)*

## 3. Bằng chứng

- Các dòng đã ghi / phụ trách trong `ket-qua/` (`thresholds.yaml`, `audit_log.csv`, `flags_0N.csv`, `qc6.csv`, `decision.md`, `present.pdf`): ...
  *(Đã khởi tạo `ket-qua/audit_log.csv` đúng chuẩn cột từ mẫu; chờ cập nhật tổng số lượt thực tế `X/30`, phân bố theo sequence/track và các dòng bằng chứng cụ thể sau khi hoàn tất T3–T5)*

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Lỗi nhiều khả năng là **lệch đồng bộ thời gian (time-sync)** giữa camera và LiDAR. Vì xe đỗ đứng yên (v ≈ 0) nên dù thời điểm chụp ảnh và quét LiDAR chênh nhau một khoảng Δt, vị trí xe không đổi và hình chiếu cuboid vẫn khớp ảnh; trong khi xe đang chạy đã di chuyển được một quãng Δs = v · Δt trong khoảng trễ đó nên cuboid bị lệch 10 px khỏi thân xe theo hướng di chuyển (khác với lỗi calibration làm cả xe đỗ lẫn xe chạy lệch như nhau). Mã nguyên nhân gốc: **`SNS`** (cảm biến/timestamp) hoặc **`PRC`** (quy trình đồng bộ/xử lý dữ liệu).
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Vì `sequence_05` là tập kiểm tra độc lập (**hold-out**) dùng để đánh giá khách quan khả năng tổng quát hóa của bộ ngưỡng và luật kiểm tra trên dữ liệu chưa từng thấy. Nếu chỉnh ngưỡng sau khi đã xem kết quả `sequence_05`, bộ kiểm tra sẽ bị **rò rỉ dữ liệu / quá khớp (data leakage / overfitting)** vào tập kiểm tra, làm kết quả đánh giá tỉ lệ bắt lỗi và cờ sai mất tính trung thực khi áp dụng cho các lô dữ liệu mới. Khóa bằng tag `lock-d27` ở phút 80 đảm bảo ngưỡng được chọn hoàn toàn từ `sequence_01..04`.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời:
     - **Hai nguyên nhân có thể:** (1) **Đổi ID (ID switch / ID swap — `LBL`)**: cùng một `track_id` ở frame trước gắn cho xe A nhưng sang frame kế tiếp bị gán nhảy sang một xe B khác cách đó ~8 m (với chu kỳ 0,1 s tương ứng 8 / 0,1 = 80 m/s), hoặc nối nhầm track qua khoảng mất dữ liệu (`PRC`); (2) **Lỗi vị trí cuboid đột biến (bad box / nhảy tọa độ cục bộ — `LBL`)**: ở một frame, cuboid của chính `track_id` đó bị đặt lệch hẳn sang chỗ trống không khớp thân xe, tạo bước nhảy tâm giả.
     - **Một lượt mở ảnh để phân biệt:** Mở đúng 1 lượt tại frame xảy ra bước nhảy (`frame_to` của cờ `implied_speed`) trên camera nhìn rõ khu vực cuboid đó trong CVAT (kết hợp kiểm tra cụm điểm LiDAR): nếu cuboid của `track_id` đang **ôm khít một chiếc xe con thật khác** trên ảnh và điểm LiDAR thì là **đổi ID (ID switch)**; nếu cuboid nằm **lơ lửng ở khoảng trống / không khớp với chiếc xe nào** trên ảnh và điểm LiDAR (trong khi xe cũ vẫn ở gần vị trí trước) thì là **lỗi vị trí cuboid / box nhảy sai**.
