# Bàn giao P1 Quang · sequence 02

## Phân lượt T3 đợt 1 đã nhận từ P3 Trại

Quang được cấp 2–3 lượt: kiểm mẫu một xe đỗ và một xe chạy, ưu tiên track8 có median_residual_px=4.6 px. Phải báo trước khi mở frame/camera mới. Sau khi mở gửi đủ sáu mục: seq | frame | track_id | cam | lý do mở | kết quả + số px lệch (đúng/sai). Luôn ghi track_id kể cả kiểm camera.

Trạng thái tại lúc bàn giao: chưa mở ảnh, chưa tiêu lượt, chưa có nhật ký hoặc kết luận CVAT. CVAT localhost:8080 không kết nối được. P3 giữ audit_log.csv; tệp này là kế hoạch và số đo máy, không thay nhật ký mở ảnh.

## Số đo để chọn điểm kiểm

Sáu luật cho 0 cờ trên seq02. Bảng health có 10 track ×20 frame; size_cv và max_yaw_jump_deg đều bằng 0. Track8 chạy 8.72 m/s, track4 chậm 0.41 m/s. Số đo residual dưới đây lấy từ phép chiếu/ghép detection của script, chưa phải số px xác nhận bằng mắt.

| Camera | N residual | Trung vị nhóm chậm (px) | Trung vị nhóm chạy (px) |
| --- | ---: | ---: | ---: |
| cam01 | 170 | 1.70 | 2.31 |
| cam03 | 131 | 1.60 | 3.06 |
| cam05 | 140 | 2.07 | 2.50 |

Mỗi dòng gộp các residual hợp lệ của nhóm trong toàn sequence theo camera; không phải trung vị của từng track hoặc chênh theo từng frame.

## Điểm đề xuất để báo Trại trước khi mở

Ưu tiên cam03 frame10: script cho residual track8=18.72 px, track4=1.55 px trong cùng ảnh. Chọn điểm này vì track8 có residual cao tại frame cụ thể dù trung vị toàn track chỉ 4.6 px; cần kiểm xem là lệch thật, ghép nhầm detection hay ngoại lệ ngắn. Chưa đủ chuỗi để kết luận đồng bộ.

Hai mục đề xuất, chưa phải lượt đã mở:

- sequence_02 | 10 | 4 | cam03 | kiểm mẫu xe đỗ làm mốc cùng frame với track8 | CHƯA MỞ; script 1.55 px, chưa có số đo bằng mắt hoặc kết luận đúng/sai.
- sequence_02 | 10 | 8 | cam03 | kiểm mẫu xe chạy có residual cao để rà bỏ sót khi seq02 có 0 cờ | CHƯA MỞ; script 18.72 px, chưa có số đo bằng mắt hoặc kết luận đúng/sai.

Hai track dùng chung một bộ sequence/frame/camera; Trại đối chiếu quy tắc ảnh mới để ghi ngân sách, không tự tạo hai lượt ảnh khác nhau hoặc mở thêm trước khi báo. Giữ lượt còn lại chờ kết quả rồi mới đề xuất frame khác.

## Bàn giao theo người

- Dũng: duyệt thresholds.yaml và báo cáo số liệu; bổ sung ba nhân chứng T1 trong TEAM.md để qua checkpoint trước khi khóa ngưỡng.
- Trại: nhận hai điểm đề xuất trên, theo dõi ngân sách và ghi nhật ký sau khi có kết quả thật.
- Hương: hiện seq02 chưa được xác minh. Nếu phải tổng hợp QC trước khi xem thì dùng sync_signature=chua_kiem, Hold và điều kiện kiểm mẫu xe đỗ/chạy trên cả ba camera theo quỹ; chưa có mã nguyên nhân xác nhận.
- Quang: sau khi xem gửi sáu mục cho Trại, chuyển bằng chứng cho Hương và cập nhật phần CVAT trong báo cáo cá nhân. Báo cáo và ngưỡng đã có trên nhánh quang; chưa hoàn tất nghiệm thu CVAT.
