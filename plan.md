# Checklist Day 27 — Nguyễn Viết Quang

- **MSSV:** 2A202603056 · **Bí danh:** P1 · **Vai trò:** Trưởng guideline, phân tích phân bố và chốt ngưỡng.
- Tích `[x]` khi công việc có bằng chứng hoàn thành. Các mục cần quan sát thực tế, thống nhất với nhóm hoặc thực hiện trên LMS được giữ mở cho đến khi có xác nhận.
- Phân công gốc nằm trong [TEAM.md](TEAM.md) và [CHECKLIST-THANH-VIEN.md](CHECKLIST-THANH-VIEN.md). Quy định nộp nằm trong [SUBMISSION.md](SUBMISSION.md).

## Trước buổi lab — Các lưu ý cần nhớ

Chọn ngưỡng từ cả bốn sequence. `speed_ms` là tốc độ trung vị theo track, `size_cv` là độ biến thiên kích thước, `max_yaw_jump_deg` là bước nhảy hướng lớn nhất và `median_residual_px` là độ lệch trung vị. Cần dữ liệu theo frame để đánh giá thời điểm bắt đầu lỗi, tốc độ đột biến và số điểm trong hộp. Giữ `calib_deg = 0.5`.

Cả nhóm có quỹ 30 lượt mở ảnh, tối đa 10 lượt/sequence và 3 lượt/track. Lượt làm quen frame 0 sequence 01 được miễn quỹ. Nguyễn Trường Giang giữ nhật ký chung. Nhóm chỉ dùng AI khi coach cho phép, làm việc với mã và số liệu theo quy định của bài lab.

## T1 · 0–15 phút — Quan sát ba nhân chứng

- [x] Mở task sequence 01 và ghi nhận quan sát tại frame 0.
- [x] Ghi đủ 10 track khi đối chiếu cuboid với điểm LiDAR trong `TEAM.md`. Track 1 đại diện nhóm xe chậm, track 7 đại diện nhóm xe chạy.
- [x] Ghi nhận trên cam01, frame 0, hộp track 1 lệch rất ít, hộp track 7 lệch khá nhiều so với thân xe.

## T2 · 15–40 phút — Phân tích và đề xuất ngưỡng

- [x] Phân tích bốn bảng `track_health_01.csv` đến `track_health_04.csv`, tổng cộng 41 track.
- [x] Hoàn thiện `ket-qua/thresholds.yaml`, ghi đủ lý do cho sáu ngưỡng bắt buộc và giữ `calib_deg: 0.5`.
- [x] Nêu rõ dữ liệu còn thiếu trong bảng track health và bổ sung số đo theo frame từ script của repo.
- [x] Chạy `python -X utf8 -m labkit --checkpoint thresholds`. Kết quả đạt cấu trúc.
- [x] Chuẩn bị nhận xét về rủi ro bỏ sót lỗi ngắn 1–2 frame, lỗi chỉ ảnh hưởng ít xe và khả năng ghép nhầm detection trong `ket-qua/check_report.md`.
- [ ] Cùng **Phạm Đức Manh** thống nhất ngưỡng và các giới hạn trên trước khi nhóm khóa ngưỡng. Ghi nhận sự thống nhất thực tế vào báo cáo.

## T3 · 40–80 phút — Giải thích và xác nhận cờ

- [x] Đọc tám cờ từ bốn CSV, ghi giải thích theo ngưỡng trong `ket-qua/check_report.md`.
- [x] Rà sequence 02 có 0 cờ. Đề xuất giữ ngưỡng hiện tại, đã ghi số đo và giới hạn của nhận xét.
- [x] Xác nhận thay đổi chiều dài track 3, sequence 01, từ 4,35 m ở frame 9 lên 5,44 m ở frame 10 và 19. Cờ `size_drift` được ghi đúng.
- [x] Ghi quan sát track 7 trên cam03 ở frame 7 và 8, lần lượt lệch trái và lệch trái, xuống dưới.
- [x] Ghi so sánh track 7 lệch nhiều hơn track 2 trên cam03.
- [x] Chuẩn bị bảng độ lệch trung vị xe chậm/xe chạy và nhận xét để **Phạm Đức Manh** đối chiếu. Ở seq01 cam03 frame 8, hai nhóm có số đo 19,09 và 22,17 px.
- [x] Soạn phản hồi cho **Nguyễn Trường Giang** và **Lê Tuấn Khôi** về các ảnh đã mở trong mục 5 của báo cáo cá nhân. Đã xác định cam01 frame 0 và cam03 frame 7–8.
- [ ] **Quang xác nhận hai chi tiết lịch sử còn thiếu** để Nguyễn Trường Giang hoàn thiện log. Khi xem kích thước track 3 ở frame 9/10/19 có mở ảnh camera nào không, và lượt so cam05 với cam03 diễn ra ở frame nào. Nếu có mở ảnh, cần đúng cặp frame/camera của từng lượt.
- [x] Quang chốt đánh giá cờ cam03 đúng dựa trên quan sát đã ghi và số đo hai nhóm cùng tăng, cập nhật `checked=yes`, `correct=yes`, precision 1/1. Khoảng 8–19 lấy từ script. Giữ đề xuất ngưỡng hiện tại và nhận xét sequence 02.
- [ ] **Phạm Đức Manh** rà đánh giá của Quang cho phần QC. Sáu cờ ở sequence 03–04 cần nhóm phân chia xác nhận theo phân công.
- [x] Rà nhu cầu điều chỉnh ngưỡng dựa trên số liệu hiện có. Phần đề xuất của Quang giữ nguyên bộ ngưỡng, ghi lý do trong `check_report.md`.
- [ ] Khi nhóm có kết luận làm thay đổi ngưỡng trước khóa, cập nhật lý do và nhờ **Lê Tuấn Khôi** chạy lại sequence 01–04, đối chiếu lại cờ và báo cáo.
- [x] Pull main tại `4c7febe`, đã nhận nhật ký và báo cáo bàn giao mới nhất của **Nguyễn Trường Giang**. Nhật ký có hai dòng cam03 ở frame 7–8, track 7, reviewer P1.
- [x] Tổng hợp danh sách phát hiện đã xác nhận và các trường hợp còn thiếu camera/frame trong mục 5 của báo cáo cá nhân để Giang đối chiếu. Số lượt đã ghi và xác minh là 2/30. Hiện chưa có phát hiện mới của Quang ở sequence 03–04 hoặc 05.
- [ ] Sau khi Quang xác nhận hai chi tiết lịch sử còn thiếu, phối hợp **Nguyễn Trường Giang** đối chiếu số lượt đầy đủ trước khi khóa ngưỡng.
- [ ] Xác nhận **Lê Tuấn Khôi** và **Bùi Thị Trường** đã khóa kết quả T1–T3, tạo và push `lock-d27` trước khi nhận sequence 05.

## T4 · 80–95 phút — Đối chiếu ngưỡng đã khóa

- [ ] Khi có tag `lock-d27`, kiểm tra ngưỡng đang dùng bằng lệnh dưới đây. Khi tệp trùng bản khóa, lệnh không in khác biệt.

  ```bash
  git diff lock-d27 -- ket-qua/thresholds.yaml
  ```

- [ ] Xác nhận bộ ngưỡng giữ nguyên khi **Lê Tuấn Khôi** chạy sequence 05 một lần theo sổ lab. Hiện workspace chưa có sequence 05 hoặc kết quả hold-out.

## T5 · 95–135 phút — Báo cáo cá nhân và đối chiếu cuối

- [x] Hoàn thiện `report/team/2A202603056_NguyenVietQuang.md` bằng số liệu, quan sát, giới hạn và các tệp bằng chứng.
- [x] Bổ sung email theo thông tin tác giả commit của tài khoản `quangts2531`. Báo cáo ghi rõ chưa có ví dụ thực tế về một lần đảo ngược kết luận đã xác nhận.
- [x] Viết đủ ba câu Exit ticket.
- [x] Đối chiếu báo cáo với ngưỡng và các cờ hiện tại, phân biệt cờ đã chốt với cờ đang chờ nhóm.
- [ ] Sau khi nhóm có tag, hold-out và báo cáo cuối, rà lại tính nhất quán với đúng commit khóa và báo người phụ trách nếu có sai khác.

## T6 · 135–180 phút — Trình bày và nộp

- [x] Chuẩn bị nội dung trình bày phần ngưỡng, số liệu và giới hạn trong mục 6 của báo cáo cá nhân.
- [ ] Đọc lại báo cáo và trình bày phần của Quang cùng nhóm.
- [ ] Tự nộp URL fork công khai của nhóm lên LMS bằng tài khoản cá nhân. Áp dụng hạn coach công bố. Hạn mặc định GMT+7 là 23:59 cùng ngày cho ca sáng, 11:59 ngày hôm sau cho ca chiều hoặc tối.

## Điểm dừng cần xác nhận

Các phần viết, phân tích và chuẩn bị trình bày có đủ dữ liệu đã được hoàn thiện. Hai chi tiết về lịch sử mở ảnh ở T3 cần Quang xác nhận thực tế. Các bước thống nhất với Phạm Đức Manh, hoàn thiện nhật ký, khóa tag, hold-out và trình bày/nộp được thực hiện theo tiến độ của nhóm.

Lần kiểm tra sau khi nhận báo cáo mới của Giang cho kết quả `flags` đạt cấu trúc, `submit` chưa đạt. Các tệp nhóm còn thiếu gồm `flags_holdout.csv`, `qc6.csv`, `decision.md`, `present.pdf`, báo cáo nhóm còn chỗ điền mẫu và ba báo cáo cá nhân chưa có. Báo cáo và nhật ký mới của Giang đã được tích hợp từ main. Các việc này cần phối hợp theo người phụ trách trong `CHECKLIST-THANH-VIEN.md`.


## Đối chiếu yêu cầu Giang và phần Quang

| Việc được nhắc | Trạng thái và phần Quang cần phối hợp |
| --- | --- |
| Gửi phát hiện để Giang ghi lượt | Đã tổng hợp ở mục 5 báo cáo cá nhân. Hai cặp cam03 frame 7–8 đã có trong nhật ký. Lịch sử camera khi xem track 3 và frame khi so cam05 còn cần Quang xác nhận. |
| Chốt đúng/sai cờ cam03 | Quang đã đánh giá đúng và điền correct=yes dựa trên số đo cùng quan sát đã ghi. Phạm Đức Manh rà tiếp phần QC. |
| Sáu cờ sequence 03–04 | Nhóm phân chia lượt xem theo kế hoạch của Giang. Quang tham gia theo phân công thực tế và bàn giao phát hiện nếu có. |
| Tag khóa, hold-out, PDF, báo cáo nhóm | Lê Tuấn Khôi và Bùi Thị Trường phụ trách các bước nhóm đã phân công. Quang rà ngưỡng khóa và báo cáo khi có kết quả. |
| QC và quyết định | Phạm Đức Manh phụ trách. Quang cung cấp số đo và giới hạn ngưỡng để đối chiếu. |
| Báo cáo cá nhân | Báo cáo Quang đã có đủ nội dung và ba câu Exit ticket. Lê Tuấn Khôi, Phạm Đức Manh, Bùi Thị Trường cần bổ sung báo cáo của mình để đủ bộ hồ sơ. |
