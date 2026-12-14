# Báo cáo cá nhân — Nguyễn Viết Quang

## 1. Thông tin thành viên

- Họ tên: Nguyễn Viết Quang
- MSSV: 2A202603056
- Email: Chưa bổ sung
- Bí danh & vai trò: P1 — Trưởng guideline, phân tích phân bố và chốt ngưỡng.

## 2. Phần việc phụ trách và đóng góp cụ thể

- **Quan sát T1 ở sequence 01, frame 0.** So với điểm LiDAR, 8/10 cuboid lệch nhẹ theo các hướng khác nhau. Hai track 8 và 9 khớp. Trong hai nhóm tốc độ, track 1 (đỗ/chậm) lệch về sau, phải, dưới và track 7 (chạy) lệch về trước, trái, dưới. Trên cam01 ở frame 0, P1 thấy hộp của track 1 (xe đứng im) lệch rất ít so với thân xe, còn hộp của track 7 (xe chạy) lệch khá nhiều. Các hướng lệch so với LiDAR được ghi trong mục T1 của TEAM.md.
- Ngưỡng đề xuất ban đầu: `size_cv: 0.05`; trong 41 track, 38 track có CV 0, hai track ở sequence 03 có CV 0.0208 và 0.0210, track 3 ở sequence 01 có CV 0.1111. Luật `size_drift` so thay đổi kích thước với `2 * size_cv`, không so trực tiếp CV với ngưỡng. Các ngưỡng và lý do khác trong `ket-qua/thresholds.yaml`; cần nhóm rà trước khi khóa.
- Một cờ đã xem trên CVAT: sequence 01, track 3, `size_drift`, frame 10–19. P1 xác nhận chiều dài hộp tăng từ 4.35 ở frame 9 lên 5.44 ở frame 10, và frame 19 giống frame 10; cờ thay đổi kích thước là đúng. Chưa ghi nhận camera hoặc kết luận hộp có ôm đúng xe hay không.
- Quan sát thêm tại sequence 01 do P1 báo: trên cam03, hộp của cả xe chạy và xe không chạy đều lệch rõ sang trái; ở lượt so sánh đó P1 không thấy hiện tượng tương tự trên cam01 và cam05. Dấu hiệu gợi ý sai lệch theo camera, có thể liên quan calibration; chưa xác nhận frame bắt đầu, track cụ thể hoặc nguyên nhân cuối cùng.
- Khi đối chiếu riêng track 7 trên cam03, P1 báo frame 7 hộp lệch trái, frame 8 hộp lệch trái và xuống dưới. Cờ `calib_step` đã được xem một phần, đang chờ kết luận đúng/sai. Cần so thêm một xe chậm ở cùng hai frame và mức lệch.
- Một lần đổi ý khi thấy số liệu mới: Chưa bổ sung.
- Dấu hiệu để phân biệt calibration và đồng bộ: so độ lệch của xe đỗ và xe chạy trên cùng camera; cần xác nhận thêm trên CVAT trước khi kết luận cho dữ liệu nhóm.

## 3. Bằng chứng

- Bảng sức khỏe `ket-qua/track_health_01.csv` đến `track_health_04.csv`; ngưỡng đề xuất trong `ket-qua/thresholds.yaml`; cờ `size_drift` của track 3 đã được P1 xác nhận trong `ket-qua/flags_01.csv`, các cờ còn lại chưa xác nhận.
- Ghi nhận T1 của nhóm: [TEAM.md](../../TEAM.md).

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời dự thảo: Nghi lệch đồng bộ thời gian; mã nguyên nhân có thể là `SNS` hoặc `PRC`. Cần thêm bằng chứng trước khi chốt.
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời dự thảo: Để sequence 05 kiểm tra ngưỡng đã chọn trên dữ liệu độc lập, tránh điều chỉnh ngưỡng theo chính dữ liệu kiểm tra.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời dự thảo: Có thể bị nhầm ID giữa hai xe hoặc vị trí box bị gán sai. Xem frame trước và sau bước nhảy trên cùng track trong CVAT để đối chiếu xe và điểm LiDAR, qua đó tìm dấu hiệu phân biệt.
