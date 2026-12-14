# Báo cáo cá nhân — Phạm Đức Manh · 2A202603079

## 1. Thông tin thành viên

- Họ tên: Phạm Đức Manh.
- MSSV: 2A202603079.
- Tài khoản: PDManh23.
- Email: Chưa cung cấp.
- Bí danh và vai trò: P4 — Trưởng QC, rà bằng chứng, tổng hợp `qc6.csv` và quyết định theo phạm vi nhỏ nhất.

## 2. Phần việc phụ trách và đóng góp cụ thể

### Rà số liệu và đề xuất ngưỡng

Đã tính lại bốn sequence trong `day27_practice.zip` bằng ngưỡng nhóm dùng tại commit `3a98ed1`. Kết quả khớp 8 cờ và 41 dòng sức khỏe track của nhóm. Ở ngưỡng 1 m/s có 25 track chậm và 16 track chạy. Có 38/41 track có `size_cv=0`. Các số liệu hỗ trợ đề xuất giữ ngưỡng của P1 và tiêu chí `calib_deg=0.5`. [Bảng đối chiếu dữ liệu gốc](../../ket-qua/p4_raw_review.md)

Ngưỡng được rà cụ thể là `size_cv=0.05`. Mã luật tạo cờ khi kích thước từng frame thay đổi trên `2 × 0.05 = 10%` so với ba frame đầu. Cờ track 3 của sequence 01 báo tăng 25%, lớn hơn mức kích hoạt. Không dùng CV theo track làm số thay thế cho mức tăng kích thước từng frame.

Tính lại sequence 02 cho 0 cờ. Qua 20 frame, độ lệch trung vị camera tối đa là 4,13 px và chênh hai nhóm tối đa là 4,48 px. Nếu hạ ngưỡng thử xuống 4 px, cam03 và cam05 chỉ vượt tại frame 1, mỗi camera 1 frame. Đề xuất giữ 6 px và điều kiện 3 frame liên tiếp. Sequence 02 vẫn Hold vì nhật ký còn thiếu mẫu kiểm ảnh. [Số đo từng camera](../../ket-qua/p4_camera_metrics.csv)

### Cờ đã rà từ bằng chứng của nhóm

Hai lượt ảnh đã ghi đều do P1 xem. P4 đã đối chiếu nhận xét của P1 với nhãn 3D, nhật ký calibration, detection 2D và điểm LiDAR. Nhật ký có 0 lượt ảnh do P4 thực hiện. [Nhật ký nhóm](../../ket-qua/audit_log.csv)

- **Sequence 01, cam03, frame 8–19.** Ngoại tham số đổi góc 0,90° so với frame 0. Cờ quy đổi độ lệch hình chiếu ra 1,10°. Ở frame 7 và 8, trung vị xe chậm tăng từ 1,46 lên 19,09 px và xe chạy từ 3,49 lên 22,17 px. P1 đã xem track 7 và so với track 2 trên cùng ảnh. Quyết định Rework phần calibration của cam03, mã SNS.
- **Sequence 01, track 3, frame 10–19.** Tính lại chiều dài từ nhãn được 4,35 m ở frame 9 và 5,44 m trên đoạn 10–19. Mức tăng 25% khớp với cờ P1 đã đánh dấu đúng. Quyết định Rework riêng track 3, mã LBL. Khi chọn kích thước sửa, cần đối chiếu cuboid với vật thể và điểm LiDAR.
- **Sequence 03–04.** Đã tái tạo sáu cờ đang Hold và xác định camera, track, frame cho từng lần đối chiếu tiếp theo. Chẳng hạn, track 90 có 0 điểm hỗ trợ sau lọc ở cả 8 frame 4–11, trong khi số điểm trong box trước lọc là 32–40 mỗi frame. Cam01 frame 7 chiếu được box này để người kiểm xác định có xe hay che khuất. [Quyết định và vị trí cần kiểm](../../ket-qua/decision.md)

### Diễn biến nhận định và giới hạn

Trước khi có nhãn gốc, hai cờ 84 m/s của track 4 và 6 ở sequence 03 còn hai cách giải thích là nhầm ID hoặc đặt sai tâm hộp. Khi tính trên cặp frame 11 và 12, ghép chéo ID cho khoảng dịch chỉ 0,099 m và 0,061 m. Ba kích thước hộp cũng theo ID đối diện đến frame 19. Vì thế phần QC ưu tiên kiểm giả thuyết đổi ID cho đoạn 12–19. Nhóm còn cần xác nhận hai xe trên cam03.

Dấu hiệu phân biệt là độ lệch của hai nhóm trên cùng camera và cùng frame. Ở seq01 cam03 frame 8, cả hai nhóm đều lệch trên 19 px và chênh nhau 3,07482 px. Ở seq03 cam05 frame 0, xe chậm lệch 1,56 px và xe chạy 14,98 px. Tính trực tiếp từ số gốc cho chênh 13,41 px tại frame 0 và trung vị chênh 9,67 px trên đoạn 0–9. Cờ thứ hai gợi ý lệch đồng bộ và đang chờ kiểm hướng lệch trên ảnh.

## 3. Bằng chứng và các tệp phụ trách

- [ket-qua/qc6.csv](../../ket-qua/qc6.csv): 15 dòng camera × sequence; 1 dòng Rework cho seq01 cam03, 14 dòng Hold, 0 Release. Các camera chưa kiểm đủ dùng `chua_kiem`.
- [ket-qua/decision.md](../../ket-qua/decision.md): hai phạm vi Rework đã có cờ đúng, gồm cam03 frame 8–19 và track 3 frame 10–19 của seq01; sáu cờ còn lại giữ Hold, có điều kiện kiểm tiếp.
- [ket-qua/check_report.md](../../ket-qua/check_report.md): tổng hợp phần rà P4, precision theo cờ đã đánh giá và phân biệt calibration/đồng bộ bằng px.
- [ket-qua/flags_01.csv](../../ket-qua/flags_01.csv): nguồn cho 2 cờ đã được P1 xác nhận. P4 không thay trạng thái 6 cờ chưa kiểm trong sequence 03–04.
- [ket-qua/audit_log.csv](../../ket-qua/audit_log.csv): 2 lượt được P3 ghi cho P1 tại cam03 frame 7 và 8. Không thêm dòng reviewer P4 vì chưa phát sinh lượt ảnh.

Quy ước đếm: tổng cờ đúng trong các dòng camera của QC 6 là 1. Cờ đúng của track 3 có camera trống nên được ghi riêng trong `decision.md`, không nhân lên ba camera. Tổng nhóm vẫn là 2/8 cờ đã đánh giá đúng; precision trên mẫu đã chốt là 2/2, không phải 2/8. Không có cờ được xác nhận sai.

Trợ lý AI hỗ trợ xử lý số liệu và soạn báo cáo. Để kiểm lại, nhóm có thể chạy bộ luật cho sequence 01–04 với cùng `thresholds.yaml`, đối chiếu các trường cờ và bảng sức khỏe, rồi kiểm ảnh trên máy CVAT phụ trách. Phần tính số dùng 0 lượt mở ảnh. [Lệnh và kết quả tính lại](../../ket-qua/p4_raw_review.md)

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**

   Nghi lệch đồng bộ thời gian giữa ảnh và LiDAR, mã SNS hoặc PRC. Xe đứng yên ít đổi vị trí khi lệch thời điểm, còn xe chạy đã di chuyển nên hình chiếu bị lệch. Cần so cùng camera/frame, hướng chuyển động và các xe khác trước khi chốt; 10 px của một xe chưa đủ chứng minh nguyên nhân.

2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**

   Sequence 05 đo hiệu quả của bộ ngưỡng chọn từ sequence 01–04 trên dữ liệu mới. Tag `lock-d27` ghi lại chính xác bộ ngưỡng trước khi xem kết quả. P2 dùng ngưỡng tại tag và chạy sequence 05 đúng 1 lần.

3. **Cờ implied_speed báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**

   Hai khả năng là nhầm ID giữa hai xe hoặc tâm cuboid bị đặt sai ở một frame, đều có thể thuộc LBL khi xác nhận. Ở nhịp 0,1 s, 80 m/s tương ứng bước dịch 8 m. Chọn một ảnh tại `frame_to` trên camera nhìn rõ track, đối chiếu cuboid với xe và điểm LiDAR; dùng số tọa độ/ID frame trước để kiểm xem box bám sang xe khác hay bị đặt lệch khỏi vật thể. Không mặc định box ôm một xe khác là đủ chứng minh ID swap nếu chưa đối chiếu nhận dạng trước đó. Nếu một ảnh chưa đủ, giữ Hold và đề xuất lượt bổ sung qua P3.

## 5. Bàn giao để hoàn tất kiểm ảnh và nộp

- Đã chuẩn bị hai gói nhập CVAT cho sequence 03 và 04 tại `../d27-cvat/`, mỗi gói có 20 frame và 3 camera. Nhóm xem 6 cờ trên máy phụ trách từng sequence. P3 ghi frame, camera, track và phát hiện thực tế. P2 cập nhật trạng thái cờ sau khi có nhận xét. [Sổ lệnh nạp task và cuboid](../../ngay-27/lab-27.md)
- Xác nhận mẫu ảnh sequence 02 theo từng camera trước khi xét Release; 0 cờ chỉ là kết quả bộ kiểm tra.
- P1/P3 hoàn thiện hai chi tiết lịch sử mở ảnh còn thiếu. Số 2/30 hiện chỉ là số lượt đã xác minh trong log.
- Zip hold-out đã có. P2/P5 cần đẩy `lock-d27` trước khi P2 chạy sequence 05 đúng 1 lần. Sau đó P4 đối chiếu ba dòng camera với cùng `flags_holdout.csv`.
- Hồ sơ cuối của nhóm còn cần kết quả hold-out, PDF và báo cáo nhóm/cá nhân còn thiếu. Báo cáo này chưa tuyên bố toàn nhóm đủ điều kiện nộp hoặc đã Release dữ liệu.

## 6. Kiểm tra hồ sơ sau khi tổng hợp

`python -m labkit --checkpoint flags` đạt kiểm tra cấu trúc. Phiếu QC có đủ 15 cặp sequence/camera. Số dòng bằng chứng đã xác nhận là 1 cờ camera cộng 1 cờ track. Bảng số đo bao phủ 240 cặp camera/frame của gói thực hành.

Tại lần kiểm hồ sơ này, `submit` còn thiếu `flags_holdout.csv`, `present.pdf`, phần nội dung của báo cáo nhóm và báo cáo cá nhân P2/P5. Sáu cờ ở sequence 03–04 đang chờ người xem ảnh ghi kết quả.
