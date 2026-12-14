# Bàn giao P1 Quang · sequence 02

## Phân lượt T3 đợt 1 đã nhận từ P3 Trại

Quang được cấp 2–3 lượt: kiểm mẫu một xe đỗ và một xe chạy, ưu tiên track8 có median_residual_px=4.6 px. Phải báo trước khi mở frame/camera mới. Sau khi mở gửi đủ sáu mục: seq | frame | track_id | cam | lý do mở | kết quả + số px lệch (đúng/sai). Luôn ghi track_id kể cả kiểm camera.

Trạng thái cập nhật: chưa mở ảnh, chưa tiêu lượt, chưa có nhật ký hoặc kết luận CVAT. API localhost:8080 hiện hoạt động và báo CVAT 2.83.0, thấp hơn mức >=2.84.0 của lab; danh sách task yêu cầu đăng nhập (401). P3 giữ audit_log.csv; tệp này là kế hoạch và số đo máy, không thay nhật ký mở ảnh.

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

## Kiểm thêm bằng số liệu, không mở ảnh

`seq02_sample_metrics.csv` lưu các residual hợp lệ của track4/8 trên cam03 theo frame, ghi source=script_only và visual_checked=no. Thiếu một dòng không có nghĩa residual bằng 0: phép chiếu/ghép không tạo residual hợp lệ cho track đó tại frame đó.

| Frame | Track4 residual (px) | Track8 residual (px) | Chênh trung vị cả nhóm chạy–chậm (px) |
| --- | ---: | ---: | ---: |
| 8 | 2.16 | 9.35 | 2.97 |
| 9 | 2.97 | 9.08 | 0.80 |
| 10 | 1.55 | 18.72 | -0.02 |

Trên cam03 không có frame nào chênh trung vị cả nhóm >6 px, do đó không có chuỗi >=3 frame để phát cờ moving_only. Luật kiểm trung vị nhóm, không kiểm riêng mọi residual track: trường hợp track8=18.72 px tại frame10 cần rà bằng mắt dù sequence có 0 cờ. Không dùng 18.72 px từ script để điền số đo quan sát hoặc kết luận đúng/sai.

## Thao tác Quang cần thực hiện để hoàn tất lượt được cấp

1. Báo Trại trước: “P1 dự kiến mở sequence_02, frame10, cam03; kiểm xe đỗ track4 và xe chạy track8 trong cùng ảnh, ưu tiên rà track8 có residual máy 18.72 px. Nhờ Trại ghi nhận điểm mở và ngân sách.” Chưa có bằng chứng tin báo này đã được gửi.
2. Dùng CVAT >=2.84.0 theo yêu cầu lab, đăng nhập và xác nhận task seq02 có ba ảnh camera được hiệu chuẩn/cuboid chiếu được. Không nâng cấp dịch vụ khi chưa chuẩn bị sao lưu.
3. Mở đúng cam03 frame10 sau khi đã báo; đối chiếu điểm LiDAR, ảnh và cuboid cho từng track. Ghi số px theo cùng cách đo residual, kèm mô tả nếu ghép detection hoặc vị trí box không hợp lý. Không tự mở thêm frame/camera ngoài điểm đã báo.
4. Gửi Trại hai dòng sáu mục như mẫu ở trên, thay CHƯA MỞ bằng kết quả thật. Vì không có cờ seq02, nêu rõ “kiểm mẫu không cờ: có/không phát hiện bất thường”, tránh gán “cờ đúng” cho một cờ không tồn tại; nếu Trại cần nhãn đúng/sai, thống nhất đối tượng đánh giá là phép kiểm mẫu.
5. Bàn giao Hương bằng chứng đủ phạm vi track/camera/frame, rồi cập nhật báo cáo cá nhân. Nếu vẫn thiếu bằng chứng thì giữ chua_kiem/Hold và nêu điều kiện kiểm thêm.

RULES.md quy định AI chỉ dùng trên số liệu/mã nguồn, không đưa ảnh vào. Vì vậy trợ lý chỉ tổng hợp số đo máy và hướng dẫn; phần quan sát ảnh cần Quang thực hiện và cung cấp kết quả thật. Chưa tự điền nhật ký, chưa xác nhận Release/Rework.

## Bàn giao theo người

- Dũng: đã hoàn thiện T1 tại 0a5811f và merge PR #1 vào main 554bdc9. Checkpoint thresholds đầy đủ đã PASS sau đồng bộ. Không còn chờ bổ sung T1 hoặc merge bản ngưỡng; bước khóa tag vẫn thuộc quy trình nhóm sau xác minh.
- Trại: nhận hai điểm đề xuất trên, theo dõi ngân sách và ghi nhật ký sau khi có kết quả thật.
- Hương: hiện seq02 chưa được xác minh. Nếu phải tổng hợp QC trước khi xem thì dùng sync_signature=chua_kiem, Hold và điều kiện kiểm mẫu xe đỗ/chạy trên cả ba camera theo quỹ; chưa có mã nguyên nhân xác nhận.
- Quang: sau khi xem gửi sáu mục cho Trại, chuyển bằng chứng cho Hương và cập nhật phần CVAT trong báo cáo cá nhân. Báo cáo và ngưỡng đã có trên nhánh quang; chưa hoàn tất nghiệm thu CVAT.

## Tình trạng bàn giao sau cập nhật của Dũng

| Phần việc Quang | Trạng thái / bằng chứng |
| --- | --- |
| Track Health seq02, phân tích cả 4 sequence, chốt ngưỡng | Hoàn thành; đã có trên main qua PR #1 |
| Đồng bộ thresholds.yaml và flags_01–04.csv | Hoàn thành; main 554bdc9 chứa các tệp |
| Checkpoint thresholds sau T1 | PASS |
| Báo cáo cá nhân và 3 câu Exit ticket | Đã có nội dung, cần bổ sung kết quả CVAT thật |
| T3: mẫu xe đỗ track4 và xe chạy track8, cam03 frame10 seq02 | Đã cấp 2–3 lượt; chưa có kết quả quan sát trong repo |
| T5: bằng chứng seq02 cho Hương | Số đo máy đã có; nhận định ảnh còn chờ T3 |
| Nhật ký mở ảnh | Chưa có audit_log.csv; P3 giữ sổ, không tạo log từ số đo máy |
