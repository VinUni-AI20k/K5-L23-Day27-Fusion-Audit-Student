# Kết quả kiểm định sáu luật · Sequence 01–04 · Nhánh A

## 1. Phạm vi kiểm định

Sử dụng bộ ngưỡng tại ket-qua/thresholds.yaml do P1 đề xuất và P2 nghiệm thu trên dữ liệu của 41 track thuộc Sequence 01–04.

Không sử dụng Sequence 05 trong quá trình lựa chọn ngưỡng và xác minh T3. Không thay đổi mã luật, không chỉnh sửa cuboid.

## 2. Kết quả xác minh

| Luật | Sequence | Cờ báo | Đã xem | Đúng | Sai | Precision |
| --- | --- | ---: | ---: | ---: | ---: | --- |
| calib_step | 01 | 1 | 1 | 1 | 0 | 1/1 |
| moving_only | 03 | 1 | 1 | 1 | 0 | 1/1 |
| size_plausible | 04 | 1 | 1 | 1 | 0 | 1/1 |
| size_drift (gồm yaw_flip) | 01, 03 | 2 | 2 | 2 | 0 | 2/2 |
| implied_speed | 03 | 2 | 2 | 2 | 0 | 2/2 |
| no_support | 04 | 1 | 1 | 1 | 0 | 1/1 |
| **Tổng** | **01–04** | **8** | **8** | **8** | **0** | **8/8** |

Toàn bộ tám cờ đã được xác minh và cập nhật checked=yes, correct=yes trong các file flags tương ứng.

Precision trên tập cờ đã xác minh là 8/8. Chưa tính Recall vì không có bộ nhãn chuẩn xác định tổng số lỗi thực tế.

## 3. Bằng chứng xác minh

| Sequence | Camera / Track | Frame nghi vấn | Luật | Bằng chứng | Kết quả |
| --- | --- | --- | --- | --- | --- |
| 01 | cam03, track 4 và 10 | 8–19 | calib_step | Tại frame 8, xe đỗ và xe chạy đều lệch hình chiếu; script đo 1.10° | Đúng |
| 01 | track 3 | 10–19 | size_drift | Tại frame 10, chiều dài cuboid bị phóng đại so với point cloud; script báo tăng 25% | Đúng |
| 03 | cam05 | 0–9 | moving_only | Xe chạy lệch nhiều hơn xe đỗ; chênh trung vị 9.67 px | Đúng |
| 03 | cam05, track 2 | 6–9 | yaw_flip | Hướng cuboid bị đảo đầu và đuôi | Đúng |
| 03 | cam01/cam05, track 4 | 11–12 | implied_speed | ID bị hoán đổi, tốc độ suy ra khoảng 84 m/s | Đúng |
| 03 | cam01/cam05, track 6 | 11–12 | implied_speed | ID bị hoán đổi, tốc độ suy ra khoảng 84 m/s | Đúng |
| 04 | cam05, track 5 | 0–19 | size_plausible | Tại frame 6, cuboid dài 9.50 m trong khi vật thể dài khoảng 4.5 m | Đúng |
| 04 | cam05, track 90 | 4–11 | no_support | Tại frame 6, không có điểm LiDAR trong hộp và không thấy xe trên ảnh | Đúng |

Các khoảng frame trong bảng là phạm vi cờ do script phát hiện. Nhóm xác minh bằng các frame đại diện, không khẳng định đã mở toàn bộ ảnh trong các khoảng này.

## 4. Kiểm mẫu Sequence 02

Sequence 02 không có cờ tự động.

P1 kiểm mẫu tại frame 10, cam03:

- Track 4: residual 1.55 px, hình chiếu cơ bản khớp.
- Track 8: residual 18.72 px, hộp bị cắt ở mép dưới và lệch đường biên.

Chưa đủ bằng chứng để xác nhận lỗi bị bỏ sót. Đề xuất Hold đối với cam03/Sequence 02 và kiểm tra thêm phép ghép detection khi được phân bổ lượt.

Hai mẫu không có cờ không được cộng vào Precision của bộ luật.

## 5. Phân biệt Calibration và Synchronization

| Sequence / Camera / Frame | Nhóm chậm (px) | Nhóm chạy (px) | Chênh chạy–chậm (px) |
| --- | ---: | ---: | ---: |
| 01 / cam03 / 8–19 | 18.78 | 20.41 | 2.06 |
| 03 / cam05 / 0–9 | 2.06 | 12.62 | 9.67 |

Sequence 01: Hai nhóm xe đều lệch đáng kể trên cam03. Quan sát thực tế tại frame 8 phù hợp dấu hiệu sai calibration.

Sequence 03: Nhóm xe chậm có residual nhỏ, nhóm xe chạy có residual lớn hơn đáng kể. Tại frame 5, Track 6 lệch 2.39 px và Track 9 lệch 8.76 px. Kết hợp số liệu toàn khoảng 0–9, nhóm xác nhận cờ moving_only phù hợp lỗi đồng bộ thời gian.

Chênh lệch trong bảng được tính theo từng frame trước khi lấy trung vị, không nhất thiết bằng hiệu hai cột trung vị.

## 6. Nhật ký và ngân sách kiểm tra

Nhật ký audit_log.csv do P3 quản lý, đã merge vào main.

- Tổng số dòng nhật ký: 9.
- Số lượt camera được ghi nhận: 8.
- Số lượt quan sát góc nhìn 3D Front: 1.
- Track 6 của Sequence 03 xuất hiện trong 4 lượt camera, bao gồm lượt đối chứng moving_only và các lượt xác minh implied_speed.

Cần ghi nhận trung thực việc Track 6 xuất hiện vượt giới hạn ba lượt nếu tính tất cả các ảnh có track tham gia kiểm tra. Không thay đổi Track ID hoặc xóa bằng chứng nhằm vượt checkpoint.

Không mở thêm ảnh cho Track 4 và Track 6 của Sequence 03.

## 7. Tình trạng kiểm tra và giới hạn

- Checkpoint team: PASS.
- Checkpoint thresholds: PASS.
- Checkpoint flags: PASS.
- Precision: 8/8.
- Chưa xác định Recall.
- Unit test từng gặp lỗi fixture phụ thuộc tên thành viên mẫu; chưa sửa mã kiểm thử.
- Labkit kiểm tra cấu trúc hồ sơ, không thay thế đánh giá nội dung và việc tuân thủ ngân sách.
- Sequence 05 chưa được sử dụng.
- Bộ ngưỡng được giữ nguyên để chuẩn bị khóa lock-d27 và kiểm định Holdout.
