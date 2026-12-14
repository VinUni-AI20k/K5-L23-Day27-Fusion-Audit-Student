# Báo cáo cá nhân · Day 27 – Fusion Audit

## 1. Thông tin cá nhân

- Họ và tên: Nguyễn Tấn Dũng
- MSSV: 2A202603031
- Lớp: K5-L23
- Nhóm: 01
- Bí danh: P2
- Vai trò: Trưởng nhóm – Người chạy lệnh
- Nhánh thực hiện: A
- Sequence phụ trách: 01 và Holdout 05

## 2. Công việc đã thực hiện

### T1 – Ba nhân chứng

- Phân công công việc cho 5 thành viên và cập nhật TEAM.md.
- Chuẩn bị môi trường Python và dữ liệu sequence 01–04.
- Nâng cấp CVAT lên v2.85.0, sao lưu dữ liệu trước khi nâng cấp.
- Tạo task Sequence 01 và nạp cuboid có sẵn.
- Xác định Track 4 thuộc nhóm xe đỗ/chậm, vận tốc 0.36 m/s.
- Xác định Track 10 là xe đang chạy, vận tốc 13.36 m/s.
- Tại frame 0, cuboid của hai track cơ bản khớp point cloud và hình chiếu camera. Một số ít điểm LiDAR nằm ngoài biên nhưng chưa đủ căn cứ kết luận lỗi.

Checkpoint team: PASS.

### T2 – Track Health và ngưỡng kiểm định

- Chạy Track Health trên cả bốn sequence, tổng cộng 41 track.
- Bàn giao kết quả cho P1 phân tích và lựa chọn ngưỡng.
- Nghiệm thu bộ ngưỡng nhánh A do P1 đề xuất.
- Giữ tiêu chí calibration cố định 0.5 độ.
- Không sử dụng dữ liệu Holdout để lựa chọn ngưỡng.

Checkpoint thresholds: PASS.

### T3 – Xác minh cờ lỗi

| Luật | Sequence | Frame | Track/Camera | Số đo từ script | Kết quả |
| --- | --- | --- | --- | --- | --- |
| calib_step | 01 | 8 | Track 4, 10 / cam03 | 1.10 độ | Đúng |
| size_drift | 01 | 10–19 | Track 3 | Tăng 25% | Đúng |

Calibration: Tại frame 8, hình chiếu của cả Track 4 và Track 10 đều lệch trên cam03. Kết quả phù hợp với dấu hiệu sai lệch calibration từ bộ luật kiểm định.

Size drift: Quan sát thấy chiều dài cuboid Track 3 bị phóng đại so với point cloud của vật thể. Kết quả phù hợp với cờ size_drift.

- Số cờ đã xác minh: 2.
- Số cờ đúng: 2.
- Số cờ sai: 0.
- Precision trên phần cờ cá nhân: 2/2.
- Không chỉnh sửa cuboid hoặc thay đổi Track ID.
- Đã cập nhật checked=yes và correct=yes trong flags_01.csv.

### T4 – Khóa ngưỡng và kiểm định Holdout

- Tổng hợp kết quả xác minh Sequence 01–04: 8/8 cờ đúng.
- Hoàn thiện check_report.md và nghiệm thu checkpoint flags.
- Tạo và push tag lock-d27 tại commit 1a6f0d9.
- Chạy kiểm định Sequence 05 bằng bộ ngưỡng đã khóa.
- Không thay đổi ngưỡng hoặc mã luật sau khi khóa.
- Xác minh ba cờ Holdout bằng ba lượt kiểm tra được P3 cấp.

| Luật | Frame | Camera / Track | Giá trị | Kết quả |
| --- | --- | --- | --- | --- |
| calib_step | 12 | cam01 / Track 3 và 8 | 0.75 độ | Đúng |
| implied_speed | 14–15 | cam01 và 3D / Track 3 | 95 m/s | Đúng |
| implied_speed | 14–15 | cam01 và 3D / Track 8 | 91 m/s | Đúng |

Tại frame 12, cuboid ôm sát point cloud nhưng hình chiếu của hai xe đều lệch theo cùng một hướng, phù hợp dấu hiệu sai calibration.

Tại frame 14–15, Track 3 và Track 8 bị hoán đổi ID, xác nhận lỗi ID Switch.

- Precision Holdout: 3/3.
- Tổng số cờ cá nhân xác minh: 5/5.
- Precision tập thực hành toàn nhóm: 8/8.
- Recall chưa xác định do chưa có bộ nhãn chuẩn đầy đủ.
- Checkpoint holdout: PASS.

### T5–T6 – Điều phối và nghiệm thu

- Bàn giao kết quả Holdout cho P3, P4 và P5.
- Sửa cấu trúc TEAM.md để Labkit đọc đúng năm MSSV.
- Tổng hợp và nghiệm thu các sản phẩm của thành viên.
- Thống nhất dừng mở ảnh tại ngân sách dự kiến 14/30 lượt.
- Giữ Hold đối với các trường hợp chưa đủ bằng chứng.
- Checkpoint submit: PASS về cấu trúc hồ sơ.

## 3. Phiếu cá nhân

| Câu | Trả lời |
| --- | --- |
| Vai của tôi hôm nay | P2 – Trưởng nhóm, chạy lệnh, quản lý repo, nghiệm thu và tổng hợp kết quả kiểm định. |
| Một ngưỡng tôi đề xuất, con số làm căn cứ | Tôi đồng thuận với đề xuất size_cv=0.05 của P1 vì 40/41 track có size_cv không vượt 0.0210, trong khi Track 3 của Sequence 01 đạt 0.1111. |
| Một cờ tôi đã xem | calib_step, Sequence 01, frame 8, cam03, Track 4 và 10. Cả hai hình chiếu đều lệch, phù hợp với nghi vấn calibration. |
| Một lần tôi đổi ý khi thấy số liệu mới | Ban đầu việc đánh giá trực quan trên camera gặp khó khăn do ảnh mô phỏng. Tôi kết hợp số liệu residual, vận tốc và quan sát CVAT để xác minh thay vì chỉ dựa vào cảm quan. |
| Calibration hay đồng bộ: dấu hiệu nào tôi tin nhất | So sánh độ lệch giữa xe đỗ và xe chạy trên cùng camera. Nếu cả hai nhóm cùng lệch thì nghi calibration; nếu chủ yếu xe chạy lệch thì nghi đồng bộ thời gian. |

## 4. Exit ticket

### Câu 1

Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px.

Nhiều khả năng đây là lỗi đồng bộ thời gian giữa camera và LiDAR. Xe đứng yên ít chịu ảnh hưởng của sai lệch thời gian, trong khi xe đang chạy thay đổi vị trí giữa hai thời điểm ghi nhận.

Mã nguyên nhân: SNS (Sensor), nếu xác nhận sai đồng bộ cảm biến.

### Câu 2

Phải khóa ngưỡng trước khi chạy Sequence 05 để đảm bảo tập Holdout độc lập với quá trình lựa chọn ngưỡng.

Nếu điều chỉnh ngưỡng sau khi xem Sequence 05, kết quả kiểm định không còn phản ánh khách quan khả năng tổng quát hóa của bộ luật.

### Câu 3

Cờ implied_speed báo 80 m/s ở một xe con.

Hai nguyên nhân có thể:

- ID swap: Track ID bị chuyển sang một vật thể khác, làm vị trí thay đổi đột ngột.
- Sai lệch vị trí cuboid: Tâm cuboid bị đặt sai tại một frame dù vẫn thuộc cùng vật thể.

Chọn frame xảy ra bước nhảy và camera có khả năng quan sát rõ vật thể. Đối chiếu hình ảnh, point cloud, cuboid và vị trí track ở frame liền trước để phân biệt nhầm ID với lỗi vị trí.

## 5. Bằng chứng kết quả

- TEAM.md
- ket-qua/track_health_01.csv
- ket-qua/track_health_02.csv
- ket-qua/track_health_03.csv
- ket-qua/track_health_04.csv
- ket-qua/thresholds.yaml
- ket-qua/flags_01.csv
- Commit T1: 0a5811f
- Commit xác minh T3: 14c837a

## 6. Tổng kết cá nhân

Tôi đã hoàn thành nhiệm vụ P2, bao gồm chuẩn bị môi trường, chạy bộ luật kiểm định, xác minh Sequence 01 và Holdout Sequence 05, khóa ngưỡng, quản lý repository và điều phối quá trình hoàn thiện hồ sơ.

Kết quả xác minh cá nhân đạt 5/5 cờ đúng. Kết quả toàn nhóm đạt 8/8 trên tập thực hành và 3/3 trên Holdout.

Bằng chứng bổ sung:

- ket-qua/flags_holdout.csv
- ket-qua/check_report.md
- ket-qua/audit_log.csv
- ket-qua/qc6.csv
- ket-qua/decision.md
- Tag lock-d27
- Commit khóa ngưỡng: 1a6f0d9

Checkpoint submit đã đạt. Hồ sơ cuối cần được đối chiếu với nhật ký audit và quyết định QC trước khi nộp.