# Báo cáo cá nhân — Ngô Thị Minh Quang — 2A202603146

## 1. Thông tin thành viên

- Họ tên: Ngô Thị Minh Quang.
- MSSV: 2A202603146.
- Email: chưa được khai báo trong TEAM.md.
- Bí danh và vai trò: P1, trưởng guideline, chốt ngưỡng nhánh A; phụ trách sequence 02.
- Trạng thái: đã chốt phần việc P1 cho Seq01–04: phân tích/chọn ngưỡng, chuẩn bị CVAT seq02, hai mẫu kiểm và báo cáo cá nhân. Kết quả seq02 giữ Hold theo QC của P4; còn điều kiện kiểm thêm track8, không kết luận Release. P3 hoàn thiện sổ và P2 nghiệm thu/khóa ngưỡng theo phân công nhóm.

Đã chuẩn bị task CVAT Day27 seq02: sao lưu và cập nhật CVAT 2.83 lên 2.84, tạo task #60 D27-NHOM01-seq02 với 20 frame, ba camera được hiệu chuẩn và 10 track/200 cuboid. Đọc lại annotation để đối chiếu giữ nguyên tọa độ, kích thước, yaw và track_id. Đây là kiểm tra thiết lập bằng số liệu, chưa xác minh ảnh.

## 2. Phần việc phụ trách và đóng góp cụ thể

Phân tích 41 track từ track_health_01–04.csv, không sử dụng sequence 05. Chốt ket-qua/thresholds.yaml và ghi lý do từng ngưỡng. Giữ calib_deg=0.5 theo tiêu chí lô.

- Chọn size_cv=0.05: 40/41 track <=0.0210, riêng track3 seq01 là 0.1111. Luật dùng độ lệch kích thước >10% so ba frame đầu, không trực tiếp so CV của bảng health.
- Chọn moving_speed_ms=1.0: tách 25 track 0–0.75 m/s khỏi 16 track 6.77–13.36 m/s.
- Chọn yaw_jump_deg=90 thay mặc định 120: 40 track có cực đại 0°, một track 180°. Hai ngưỡng đều tách được cú lật hiện có; chưa khẳng định 90 có precision tốt hơn 120.
- Các ngưỡng thiếu số liệu trực tiếp như min_points và độ dài chuỗi lỗi được giữ mặc định, ghi rõ giới hạn thay vì gán lý do không có trong CSV.

Chạy sáu luật có sẵn trên sequence 01–04, thu 2/0/4/2 cờ. Tái tạo bốn bảng health từ dữ liệu practice và đối chiếu khớp từng dòng với CSV đã push. Dũng đã hoàn thiện T1 tại commit 0a5811f và merge phần ngưỡng/báo cáo Quang qua PR #1. Hương đã hoàn thiện QC6/decision tại main d133ef7; nhóm thống nhất đúng 8/8 cờ ở seq01/03/04. Hai mẫu seq02 không nằm trong mẫu số 8/8. P2 cập nhật flags_03.csv và check_report.md; P3 hoàn thiện audit_log.csv. Checkpoint thresholds đã PASS, phần nhật ký/khóa tag chờ P2 nghiệm thu đủ điều kiện.

**Kiểm mẫu trên CVAT:** seq02 không có cờ, nên ghi nhận hai mẫu kiểm tra thay vì đánh giá đúng/sai một cờ không tồn tại. Đối chiếu cam03 tại frame10 và thuộc tính track_id=4/8: track4 gần khớp; track8 có hộp lớn bị cắt ở mép dưới và lệch đường biên. Residual tâm từ script tương ứng 1.55/18.72 px; chưa có phép đo pixel độc lập trên screenshot. Chốt Hold cam03/seq02 theo QC P4, điều kiện kiểm thêm track8/frame9–11 và phép ghép detection sau phân lượt P3. Cam01/cam05 chưa kiểm nên giữ Hold/chua_kiem. Hồ sơ sáu mục ở review_quang_seq02.csv; nhận xét và giới hạn ở review_quang_seq02.md.

**Điều chỉnh cách diễn giải khi kiểm thêm số liệu:** ban đầu bảng health chỉ cho thấy max residual trung vị track là 8.5 px, thấp hơn 8.73 px tương đương 0.5°. Sau khi kiểm dữ liệu theo camera/frame, seq01 cam03 frame8–19 vẫn báo 1.10°. Việc kiểm theo camera/frame làm rõ sai lệch khu trú mà trung vị gộp che đi; giữ nguyên tiêu chí calib_deg và dùng đúng đơn vị kiểm.

**Dấu hiệu phân biệt calibration và đồng bộ:** so xe đỗ và xe chạy trên cùng camera/frame. Seq01 cam03 frame8–19 có trung vị theo frame của hai nhóm lần lượt 18.78/20.41 px, phù hợp dấu hiệu calibration. Seq03 cam05 frame0–9 có 2.06/12.62 px, chênh theo frame trung vị 9.67 px, phù hợp đồng bộ. Cần xác minh bằng ảnh và LiDAR trước khi gán nguyên nhân cuối cùng.

## 3. Bằng chứng và bàn giao

- ket-qua/thresholds.yaml: cấu hình và lý do từng ngưỡng.
- ket-qua/threshold_analysis.md: phân bố 41 track, giới hạn suy luận và kiểm lại số liệu.
- ket-qua/flags_01.csv đến flags_04.csv: kết quả các luật; cập nhật checked/correct của thành viên khác lấy theo main. Seq02 không có dòng cờ, không tạo cờ giả từ hai mẫu kiểm.
- ket-qua/check_report.md: tám cờ và số đo tách hai dấu hiệu cảm biến.
- ket-qua/handoff_quang_seq02.md: phân lượt được cấp, số đo seq02 và điểm đề xuất để báo trước khi mở.
- ket-qua/seq02_sample_metrics.csv: residual máy theo frame cho track4/8 trên cam03, mọi dòng visual_checked=no. Frame10 track8=18.72 px nhưng chênh trung vị cả nhóm chạy–chậm=-0.02 px; không có frame cam03 nào vượt ngưỡng chênh 6 px. Đây là lý do vẫn cần kiểm mẫu dù luật không báo cờ.
- ket-qua/cvat_seq02_setup.md và cvat_seq02_setup.json: task #60 đã nạp đủ dữ liệu/nhãn, calibration và annotation được kiểm bằng metadata; không có ảnh/nhãn nguồn trong các tệp nộp này.
- ket-qua/review_quang_seq02.md và review_quang_seq02.csv: đã chốt hai mẫu, số đo có nguồn và phản hồi đủ sáu mục cho Trại. Kết quả Hold cam03/seq02 đã được P4 đưa vào QC6/decision; kiểm thêm track8/frame9–11 trước khi gán nguyên nhân.
- ket-qua/qc6.csv và decision.md do P4 phụ trách: đã đối chiếu các dòng seq02, thống nhất cả ba camera giữ Hold; cam03 có điều kiện track8 cụ thể, cam01/cam05 chưa kiểm.
- audit_log.csv do P3 hoàn thiện và đối chiếu ngân sách, P2 nghiệm thu. P1 không đổi track ID hoặc tạo lượt mở ảnh để làm đạt checkpoint.
- Kiểm lại nhận xét và số liệu trước khi nộp; số đo script được ghi riêng với quan sát trên ảnh.

## 3.1. Chốt bàn giao theo phân công nhóm

- P1 đã hoàn thiện hồ sơ seq02 và báo cáo cá nhân, giữ nguyên bộ ngưỡng đã chọn từ seq01–04.
- P3 nhận hai dòng phản hồi mẫu để ghi sổ theo lượt/track thực tế; P4 đã dùng kết quả mẫu trong QC6/decision. Điều kiện kiểm thêm không được bỏ chỉ vì nhóm xác nhận 8/8 cờ đúng.
- P2 tổng hợp flags_03.csv/check_report.md, nghiệm thu audit log, tạo tag lock-d27 và chạy holdout khi đủ điều kiện. Phần việc P1 không bao gồm tự khóa tag hoặc chạy seq05.

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Nghi lệch đồng bộ thời gian giữa camera và LiDAR/nhãn. Xe đỗ không đổi vị trí nên vẫn khớp; xe chạy dịch chuyển trong khoảng lệch thời gian nên lệch ảnh. Mã SNS hoặc PRC theo quy định lab. Cần kiểm cùng camera/frame và nhiều xe để loại khả năng nhãn riêng lẻ sai; 10 px một mình chưa đủ kết luận.
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Để sequence 05 là dữ liệu kiểm tra độc lập, tránh chỉnh ngưỡng theo kết quả holdout rồi báo chất lượng quá lạc quan. Khóa commit bằng tag lock-d27 trước khi chạy đúng một lần; không dùng seq05 để chọn ngưỡng. Phần việc hiện tại chưa mở/chạy seq05.
3. **Cờ implied_speed báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Hai khả năng là đổi ID giữa hai xe, hoặc cuboid đặt sai tâm/nhảy vị trí. Báo Trại đúng sequence/frame/track_id/camera tại bước bị nhảy, rồi dùng một lượt mở tại frame nghi vấn để so xe thật, điểm LiDAR và cuboid: box ôm một xe khác gợi ý ID swap; box lệch khỏi thân xe/điểm gợi ý sai vị trí. Một frame đơn lẻ có thể chưa chứng minh lịch sử ID; khi chưa đủ bằng chứng phải giữ nghi vấn và xin phân thêm lượt cho frame kề.
