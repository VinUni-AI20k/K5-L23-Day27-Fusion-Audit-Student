# Bàn giao P1 Quang · sequence 02

## Phân lượt T3 đợt 1 đã nhận từ P3 Trại

Quang được cấp 2–3 lượt: kiểm mẫu một xe đỗ và một xe chạy, ưu tiên track8 có median_residual_px=4.6 px. Phải báo trước khi mở frame/camera mới. Sau khi mở gửi đủ sáu mục: seq | frame | track_id | cam | lý do mở | kết quả + số px lệch (đúng/sai). Luôn ghi track_id kể cả kiểm camera.

Trạng thái chốt P1: đã hoàn thành thiết lập task #60, hai mẫu frame10/cam03 và báo cáo cá nhân. Track4 gần khớp; track8 có lệch đường biên và bị cắt ở mép dưới, giữ nghi vấn. P4 đã chốt Hold cam03/seq02 trong QC6/decision tại main d133ef7, yêu cầu kiểm thêm track8/frame9–11 và phép ghép detection; cam01/cam05 vẫn Hold do chưa kiểm. Phản hồi sáu mục ở review_quang_seq02.csv/md. P3 giữ audit_log.csv và đối chiếu ngân sách thực tế; tệp này không thay nhật ký mở ảnh.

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

Hai điểm đề xuất ban đầu đã có phản hồi ảnh; số px dưới đây vẫn là số máy, không phải đo độc lập trên screenshot:

- sequence_02 | 10 | 4 | cam03 | kiểm mẫu xe đỗ làm mốc cùng frame với track8 | ảnh gần khớp; script 1.55 px; đúng/sai cờ=N/A vì không có cờ.
- sequence_02 | 10 | 8 | cam03 | kiểm mẫu xe chạy có residual cao để rà bỏ sót khi seq02 có 0 cờ | ảnh có lệch đường biên, box bị cắt dưới; script 18.72 px; giữ nghi vấn/Hold phạm vi này, đúng/sai cờ=N/A.

Hai track dùng chung một bộ sequence/frame/camera; Trại đối chiếu quy tắc ảnh mới để ghi ngân sách, không tự tạo hai lượt ảnh khác nhau hoặc mở thêm trước khi báo. Giữ lượt còn lại chờ kết quả rồi mới đề xuất frame khác.

## Kiểm thêm bằng số liệu, không mở ảnh

`seq02_sample_metrics.csv` lưu các residual hợp lệ của track4/8 trên cam03 theo frame, ghi source=script_only và visual_checked=no. Thiếu một dòng không có nghĩa residual bằng 0: phép chiếu/ghép không tạo residual hợp lệ cho track đó tại frame đó.

| Frame | Track4 residual (px) | Track8 residual (px) | Chênh trung vị cả nhóm chạy–chậm (px) |
| --- | ---: | ---: | ---: |
| 8 | 2.16 | 9.35 | 2.97 |
| 9 | 2.97 | 9.08 | 0.80 |
| 10 | 1.55 | 18.72 | -0.02 |

Trên cam03 không có frame nào chênh trung vị cả nhóm >6 px, do đó không có chuỗi >=3 frame để phát cờ moving_only. Luật kiểm trung vị nhóm, không kiểm riêng mọi residual track: trường hợp track8=18.72 px tại frame10 cần rà bằng mắt dù sequence có 0 cờ. Không dùng 18.72 px từ script để điền số đo quan sát hoặc kết luận đúng/sai.

## Kết quả T3 và bàn giao

1. Thiết lập hoàn thành: [task #60](http://localhost:8080/tasks/60), CVAT 2.84.0, job #60, 20 frame, ba camera được hiệu chuẩn và 200 cuboid.
2. Đã đối chiếu hai mẫu tại frame10/cam03. DETAILS xác nhận track_id=4/8; nhận xét và số đo có nguồn được ghi trong review_quang_seq02.md.
3. P3 nhận hai dòng ở review_quang_seq02.csv để nghiệm thu và ghi sổ. Chưa có bằng chứng tin báo/nhật ký đã được gửi hoặc tiếp nhận. Màn hình kiểm tra còn hiển thị ba camera tại frame3 và frame10; P3 cần rà các bộ đã mở, không mặc nhiên ghi chỉ hai lượt.
4. Seq02 không có cờ, do đó không sửa flags_02.csv để gán checked/correct cho một cờ không tồn tại và không tính hai mẫu này vào precision.
5. P4 đã chốt Hold cam03/seq02 trong QC6/decision, điều kiện kiểm thêm track8/frame9–11 và phép ghép detection sau khi P3 phân lượt. Chưa xác định nguyên nhân calibration/sync; không kết luận Release các vùng chưa được kiểm.

Nhận xét và số liệu cần được kiểm lại khi nghiệm thu. Không tự ghi nhật ký thay P3 hoặc xác nhận nguyên nhân/Release/Rework khi chưa đủ chứng cứ.

## Bàn giao theo người

- Dũng: đã hoàn thiện T1 tại 0a5811f và merge PR #1 vào main 554bdc9. Checkpoint thresholds đầy đủ đã PASS sau đồng bộ. Không còn chờ bổ sung T1 hoặc merge bản ngưỡng; bước khóa tag vẫn thuộc quy trình nhóm sau xác minh.
- Trại: nhận phản hồi hai mẫu, nghiệm thu nhật ký và đối chiếu các camera/frame đã mở với ngân sách.
- Hương: đã dùng kết quả seq02 trong QC6/decision, giữ Hold và điều kiện kiểm thêm track8; chữ ký cảm biến/nguyên nhân gốc chưa được xác nhận.
- Quang: đã chốt hồ sơ hai mẫu và báo cáo cá nhân, đối chiếu quyết định P4; bàn giao P3 ghi sổ và P2 nghiệm thu theo phân công.

Nhóm đã thống nhất đúng 8/8 cờ ở seq01/03/04 theo kết quả P4. Đây là kết quả xác nhận cờ, không phải kết luận seq02 sạch. P2 cập nhật flags_03.csv và check_report.md; P1 không thay các tệp này, không tạo tag lock-d27 và không chạy sequence 05.

## Tình trạng bàn giao sau cập nhật của Dũng

| Phần việc Quang | Trạng thái / bằng chứng |
| --- | --- |
| Track Health seq02, phân tích cả 4 sequence, chốt ngưỡng | Hoàn thành; đã có trên main qua PR #1 |
| Đồng bộ thresholds.yaml và flags_01–04.csv | Hoàn thành; main 554bdc9 chứa các tệp |
| Checkpoint thresholds sau T1 | PASS |
| Chuẩn bị CVAT Day27 seq02 | Hoàn thành; task #60, CVAT 2.84.0, đủ 20 frame/3 camera/10 track |
| Báo cáo cá nhân và 3 câu Exit ticket | Đã chốt, thống nhất QC P4 và giới hạn bằng chứng |
| T3: mẫu xe đỗ track4 và xe chạy track8, cam03 frame10 seq02 | Phần P1 đã chốt; P3 tiếp nhận hai dòng sáu mục và đối chiếu ngân sách |
| T5: bằng chứng seq02 cho Hương | P4 đã dùng trong QC6/decision; Hold có điều kiện track8/frame9–11 |
| Nhật ký mở ảnh | Chưa có audit_log.csv; P3 giữ sổ, không tạo log từ số đo máy |
