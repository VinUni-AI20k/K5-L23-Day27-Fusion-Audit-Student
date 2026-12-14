# Checklist Day 27 — Nguyễn Viết Quang

- **MSSV:** 2A202603056 · **Bí danh:** P1 · **Vai trò:** Trưởng guideline, phân tích phân bố và chốt ngưỡng.
- Đánh dấu `[x]` khi hoàn thành. Mốc phút tính từ lúc bắt đầu lab; các lệnh chạy tại thư mục gốc repo bằng Bash / Git Bash.
- Nguồn phân công: [TEAM.md](TEAM.md) và [CHECKLIST-THANH-VIEN.md](CHECKLIST-THANH-VIEN.md).

## Trước buổi lab — Tóm tắt cần nhớ

- **Vai P1:** xem phân bố track của cả bốn sequence, chọn ngưỡng có căn cứ bằng số liệu và giải thích cho nhóm. Giữ `calib_deg: 0.5`; khóa ngưỡng trước khi xem sequence 05.
- **Chỉ số chính:** `speed_ms` là tốc độ (m/s), `l_mean` là chiều dài trung bình, `size_cv` là độ biến thiên kích thước, `max_yaw_jump_deg` là độ nhảy hướng lớn nhất, `median_residual_px` là độ lệch hình chiếu trung vị (px). Chọn ngưỡng dựa trên vùng thông thường và các giá trị bất thường, không đặt sát trung vị.
- **Phân biệt lỗi:** xe đỗ và xe chạy cùng lệch gợi ý lỗi calibration; xe đỗ khớp nhưng xe chạy lệch, tăng theo tốc độ, gợi ý lỗi đồng bộ. Đối chiếu số liệu và ảnh trước khi kết luận.
- **Lượt xem:** cả nhóm tối đa 30 lượt mở ảnh, 10 lượt mỗi sequence, 3 lượt mỗi track; lượt làm quen frame 0 sequence 01 không tính. Chỉ P3 ghi nhật ký chung.

## T1 · 0–15 phút — Quan sát ba nhân chứng

- [x] Mở task sequence 01 trên CVAT ở máy được nhóm phân công. Đăng nhập bằng **tên và mật khẩu CVAT thật**; `TAI_KHOAN_CVAT` trong ví dụ là chỗ cần thay, không phải tên tài khoản mặc định.
- [x] Ghi nhận quan sát ban đầu ở frame 0: Quang báo cuboid 3D bao tương đối vừa xe, một số hộp lệch vị trí nhẹ; đã lưu vào `TEAM.md` và báo cáo cá nhân.
- [x] Ghi đủ 10 track ở frame 0 vào [TEAM.md](TEAM.md) theo quan sát cuboid so với điểm LiDAR của Quang. Track 1 đại diện nhóm đỗ/chậm, track 7 đại diện nhóm chạy.
- [x] Trên cam01 ở frame 0, P1 thấy hộp của track 1 (xe đứng im) lệch rất ít so với thân xe, còn hộp của track 7 (xe chạy) lệch khá nhiều.

## T2 · 15–40 phút — Phân tích và chốt ngưỡng

- [x] Có đủ bốn bảng `ket-qua/track_health_01.csv` đến `ket-qua/track_health_04.csv` và tệp `ket-qua/thresholds.yaml` để phân tích.
- [x] Mở cả bốn CSV; so sánh các chỉ số, giá trị trung vị, vùng thông thường và giá trị bất thường. Ghi số lượng track và các con số thực tế làm căn cứ.
- [x] Lập đề xuất ngưỡng từ bốn sequence và ghi các trường hợp cần rà trong `ket-qua/thresholds.yaml` và `ket-qua/check_report.md`.
- [ ] Trao đổi với P4 về các trường hợp có thể bỏ sót khi lỗi kéo dài 1–2 frame hoặc chỉ xuất hiện trên ít xe.
- [x] Sửa `ket-qua/thresholds.yaml`: giữ `calib_deg: 0.5`; ghi `# lý do:` kèm số liệu thật sau từng dòng ngưỡng cần giải thích. Đây là đề xuất ban đầu, cần nhóm rà và xác nhận trước khi khóa.
- [x] Rà sáu ngưỡng checkpoint yêu cầu: `calib_min_frames`, `size_cv`, `yaw_jump_deg`, `v_max_car_ms`, `no_support_frames`, `moving_px`; mẫu còn có `moving_speed_ms` cần ghi lý do. Với ngưỡng số frame hoặc chênh lệch xe đỗ/xe chạy, bổ sung căn cứ từ dữ liệu theo frame/kết quả kiểm tra khi cần.
- [x] Chạy checkpoint sau khi rà đủ sáu lý do và giữ `calib_deg: 0.5`.

  ```bash
  python -X utf8 -m labkit --checkpoint thresholds
  ```

  Đã đạt kiểm tra cấu trúc (mã thoát 0). P2 tự tính lại các trường hợp ghi trong YAML trước khi chạy T3. Nhóm rà ngưỡng và xác nhận các cờ trên CVAT.

## T3 · 40–80 phút — Giải thích cờ và hoàn thiện ngưỡng

- [x] Đọc các cờ trong `ket-qua/flags_01.csv` đến `flags_04.csv`; ghi giải thích sơ bộ theo ngưỡng đã chọn vào `ket-qua/check_report.md`.
- [x] Phân tích sequence 02 có 0 cờ. Đã ghi số liệu, phép thử ngưỡng 4 px và lý do đề xuất giữ 6 px trong `ket-qua/check_report.md`.
- [ ] Cùng P4 rà nhận xét về seq02 trước khi thống nhất ngưỡng.
- [ ] Tham gia chọn và xem các cờ giúp phân biệt nguyên nhân; trước khi mở ảnh mới, phối hợp P3 để ghi lượt và kiểm tra quỹ. Với mỗi luật, nhóm xem ít nhất 3 cờ hoặc tất cả nếu có ít hơn 3.

  **Đã xác nhận cờ đầu tiên:** sequence 01, track 3, `size_drift`, frame 10–19. Quang thấy chiều dài từ 4.35 ở frame 9 tăng lên 5.44 ở frame 10 và giữ như frame 10 tại frame 19; đã đánh dấu cờ đúng. Chưa có xác nhận hộp có ôm đúng xe hay không. Nếu đã mở ảnh camera mới, phối hợp P3 ghi nhật ký theo quy định. Các cờ khác vẫn chưa được xác nhận.

  - [x] So track 7 trên cam03 của sequence 01 ở frame 7 và 8. Quang báo frame 7 lệch trái, frame 8 lệch trái và xuống dưới. Đã lưu quan sát vào báo cáo; cờ `calib_step` đang chờ kết luận đúng/sai.
  - [ ] **Bước xem tiếp.** Trên cùng hai ảnh cam03 vừa xem, chọn track 2 (xe chậm). Ghi hộp lệch thế nào ở frame 7 và frame 8, mức lệch ở frame 8 có rõ hơn frame 7 không. So với xe chậm để đánh giá dấu hiệu lệch chung của camera.
- [x] Ghi bảng độ lệch xe chậm và xe chạy trong `ket-qua/check_report.md`, gồm seq01 cam03 ở frame 7–8 và seq03 cam05 ở frame 0.
- [ ] Trao đổi với P4 sau khi có quan sát CVAT để chốt nhận định calibration hay đồng bộ.
- [ ] Nếu cần chỉnh ngưỡng **trước phút 80**, sửa giá trị và lý do trong `ket-qua/thresholds.yaml`, diễn giải trong `ket-qua/check_report.md`; báo P2 chạy lại 01–04 và cùng đối chiếu các kết quả liên quan.
- [ ] Trước khi khóa, đối chiếu với P3 các lượt xem ảnh thực tế. Sau khi đồng bộ main, `ket-qua/audit_log.csv` đã có nhưng mới chứa tiêu đề cột. P3 cần bổ sung các lượt xem thực tế trước khi khóa ngưỡng.
- [ ] Xác nhận với nhóm ngưỡng đã được khóa bằng tag `lock-d27` và tag đã được push trước khi nhận sequence 05.

## T4 · 80–95 phút — Kiểm tra ngưỡng đã khóa

- [ ] Kiểm tra tệp ngưỡng đang dùng trùng bản đã khóa; nếu lệnh sau không có đầu ra thì tệp hiện tại không khác bản trong tag:

  ```bash
  git diff lock-d27 -- ket-qua/thresholds.yaml
  ```

- [ ] Giữ nguyên ngưỡng khi nhóm kiểm tra sequence 05; không chỉnh ngưỡng theo dữ liệu hold-out. Nếu cần xem cờ và còn quỹ, phối hợp P3 trước khi mở ảnh.

## T5 · 95–135 phút — Rà kết quả và báo cáo cá nhân

- [ ] Đối chiếu ngưỡng đã khóa với số liệu, các cờ và phần giải thích trong `ket-qua/check_report.md` / báo cáo nhóm; báo người phụ trách khi thấy không nhất quán.
- [x] Tạo báo cáo cá nhân từ mẫu **nếu chưa có**, để không chép đè nội dung đã viết:

  ```bash
  cp report/team/MSSV_HoTen.md report/team/2A202603056_NguyenVietQuang.md
  ```

- [ ] Điền thông tin, vai P1, ngưỡng đã đề xuất và số liệu căn cứ; mô tả một cờ đã xem (sequence/frame/track/camera, đúng hay sai và lý do), một lần đổi ý, dấu hiệu phân biệt calibration/đồng bộ và đường dẫn bằng chứng.
- [ ] Trả lời đủ 3 câu Exit ticket trong báo cáo: xe đỗ khớp/xe chạy lệch; lý do khóa ngưỡng trước sequence 05; hai nguyên nhân có thể của cờ `implied_speed` 80 m/s và một lượt xem để phân biệt. Đã có câu trả lời dự thảo; Quang cần đọc và hoàn thiện.

## T6 · 135–180 phút — Trình bày và tự nộp

- [ ] Trình bày ngưỡng nhóm đã chọn, phân bố và số liệu làm căn cứ; chuẩn bị giải thích cách chọn ngưỡng và giới hạn của kết luận.
- [ ] Tự nộp URL fork công khai của nhóm lên LMS bằng tài khoản cá nhân. Hạn mặc định GMT+7: ca sáng 23:59 cùng ngày; ca chiều/tối 11:59 hôm sau; ưu tiên hạn coach công bố nếu khác.

## Lưu ý

- Không commit dữ liệu, ảnh camera, ảnh chụp CVAT, zip task hoặc mật khẩu; không đưa ảnh dữ liệu vào PDF.
- Chỉ dùng AI khi coach cho phép, chỉ với mã và số liệu, không đưa ảnh vào; ghi cách nhóm kiểm lại gợi ý.
