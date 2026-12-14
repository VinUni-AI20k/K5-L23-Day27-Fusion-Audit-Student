# Chốt ngưỡng nhánh A · P1 Ngô Thị Minh Quang

Nguồn chọn ngưỡng: bốn file `track_health_01.csv` đến `track_health_04.csv` trên main tại `cfb5de1`. Tổng 41 track (10/10/10/11), trong đó 40 track có 20 frame, seq04 track90 có 8 frame. Chỉ dùng sequence 01–04; không mở ZIP holdout, không dùng sequence 05, không tạo tag lock-d27 trong PR này.

## Phân bố thực tế

Phân vị nội suy tuyến tính trên từng dòng track, mỗi track có trọng số bằng nhau. Residual trống được coi là thiếu dữ liệu, không điền bằng 0.

| Chỉ số | N | Min | Q1 | Trung vị | Q3 | P95 | Max |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| speed_ms (m/s) | 41 | 0 | 0.48 | 0.58 | 10.60 | 13.06 | 13.36 |
| l_mean (m) | 41 | 4.21 | 4.31 | 4.48 | 4.64 | 4.79 | 9.50 |
| size_cv | 41 | 0 | 0 | 0 | 0 | 0.0208 | 0.1111 |
| max_yaw_jump_deg (°) | 41 | 0 | 0 | 0 | 0 | 0 | 180 |
| median_residual_px (px) | 40 | 1.40 | 1.875 | 2.55 | 3.45 | 4.89 | 8.50 |

Các điểm cần kiểm: seq01 track3 size_cv=0.1111; seq03 track4/6 lần lượt 0.0208/0.0210; seq03 track2 yaw=180°; seq04 track5 l_mean=9.50 m, residual=8.50 px; seq04 track90 speed=0, 8 frame, residual trống. Đây là dấu hiệu để chọn lượt kiểm, chưa phải nhãn lỗi đã xác nhận.

## Quyết định ngưỡng

Mỗi dòng `thresholds.yaml` có lý do riêng. Giữ các mặc định có biên hợp lý hoặc chưa đủ thông tin để thay; đổi `yaw_jump_deg` từ 120 thành 90, trung điểm khoảng trống 0–180° (40 track bằng 0, một track bằng 180). Hai mức 90 và 120 cùng tách cú lật quan sát được; chưa có bằng chứng so sánh precision của hai mức trên CVAT.

- `calib_deg=0.5`: tiêu chí lô cố định, tương đương 8.73 px tại fx=1000. Trung vị theo track gộp mọi camera/frame có thể che lỗi khu trú; không nâng/hạ tiêu chí theo max 8.5 px trong bảng.
- `moving_speed_ms=1`: tách 25 track 0–0.75 m/s khỏi 16 track 6.77–13.36 m/s. Track90 nằm trong cụm chậm nhưng không được mặc nhiên coi là xe đỗ có hỗ trợ LiDAR.
- `moving_px=6`: trung vị residual của nhóm chạy trừ nhóm chậm theo sequence là 0.10/0.50/0.85/0.50 px. Đây chỉ là hiệu giữa các trung vị track, không phải đầu vào trực tiếp của moving_only. Giữ 6 px và kiểm lại trên cùng camera/frame khi chạy luật.
- `size_cv=0.05`: 38 track bằng 0, hai track <=0.0210, một track 0.1111. Ngưỡng nằm trong khoảng trống 0.0210–0.1111. Luật không so trực tiếp CV trong CSV; nó so từng kích thước với trung vị ba frame đầu, dùng `2*size_cv=10%`.
- `v_max_car_ms=50`: CSV chỉ có tốc độ trung vị từng track, không có tốc độ bước cực đại. Giữ ngưỡng an toàn mặc định thay vì suy ra ngưỡng bước từ max trung vị 13.36 m/s.
- `calib_min_frames=3`, `no_support_frames=3`: tương ứng ba frame liên tiếp (~0.3 s theo nhịp 10 Hz). Độ dài track 8/20 frame đủ để áp dụng, nhưng không chứng minh độ dài chuỗi lỗi; giữ mặc định vì CSV thiếu chuỗi thời gian.
- `min_points=10`: CSV không có số điểm LiDAR. Residual trống của track90 không đủ chứng minh box ma; cần chạy luật đếm điểm.
- `match_gate_px=120`: CSV chỉ có trung vị residual đã qua cổng ghép. Không hạ cổng theo max trung vị 8.5 px vì có thể loại mất các frame lệch lớn khỏi phép kiểm.
- `car_size_range`: giữ l=[3,6], w=[1.4,2.3], h=[1.2,2.2]. 40 track có l_mean=4.21–4.90 m, track5 seq04 là 9.50 m. Bảng thiếu w/h và kích thước từng frame nên chưa có căn cứ thay các biên này.
- `rules_on`: đủ sáu luật có sẵn, không thêm/sửa mã. `yaw_flip` là đầu ra bổ sung của `size_drift`.

## Kiểm lại trên dữ liệu gốc và bàn giao

Chỉ giải nén labels/calibration/detections/PCD của sequence 01–04 từ `day27_practice.zip` vào `data/` bị Git bỏ qua; không mở ảnh. Tái tạo bảng health với ngưỡng đã chốt: nội dung từng dòng của cả bốn bảng khớp CSV trên main. Ngưỡng không thay đổi sau khi chạy cờ.

Sáu luật chạy thành công: seq01/02/03/04 có 2/0/4/2 cờ; chi tiết và điểm cần mở ở `check_report.md`. Kiểm tốc độ từng bước bổ sung cho thấy cực đại seq01/02/03/04 lần lượt 14.07/13.63/84.46/13.74 m/s; seq03 có đúng hai bước vượt 50 m/s. Phép kiểm này xác nhận khả năng bắt đuôi của ngưỡng đã chọn, không biến trung vị track thành tốc độ tức thời.

Kiểm riêng `labkit.check_thresholds`: PASS, YAML hợp lệ, đủ lý do, calib_deg=0.5. Sau khi Dũng hoàn thiện T1 tại commit `0a5811f` và merge PR #1 vào main (`554bdc9`), chạy lại checkpoint thresholds đầy đủ: PASS. Checkpoint flags còn báo thiếu `audit_log.csv`; kết quả kiểm cấu trúc không thay xác minh ảnh.

Chạy thêm `tests/test_labkit.py` gặp AssertionError ở dòng 82: test cố thay tên `Nguyen Van An` để tạo placeholder, trong khi TEAM.md hiện dùng tên thành viên thật nên phép thay không còn tác dụng. Mã tests/labkit/TEAM.md được giữ nguyên; lỗi kiểm thử này chưa được xử lý trong phạm vi chốt ngưỡng.

AI hỗ trợ tổng hợp phân vị, so sánh ngưỡng và chạy script trên số liệu/mã nguồn. Việc chọn ngưỡng đã hoàn tất trước phần xem ảnh. Sau đó main 14c837a/9a8882e cập nhật bốn cờ seq01/04 đã được người phụ trách xác nhận; phản hồi hai mẫu seq02 có hỗ trợ xem ảnh do Quang gửi theo yêu cầu được khai báo riêng trong review_quang_seq02.md và báo cáo cá nhân. Không điều chỉnh lại ngưỡng theo hai mẫu này. Nhóm cần đối chiếu sổ của Trại và Dũng nghiệm thu trước khi khóa ngưỡng; track8/cam03/frame10 seq02 còn cần kiểm thêm, chưa có quyết định Release/Rework cuối cùng cho seq02.
