# Báo cáo cá nhân — Nguyễn Viết Quang

## 1. Thông tin thành viên

- Họ tên: Nguyễn Viết Quang
- MSSV: 2A202603056
- Bí danh và vai trò: P1 — Trưởng guideline, phân tích phân bố và đề xuất ngưỡng.
- Email: nguyenvietquang25032001@gmail.com (theo thông tin tác giả commit của tài khoản quangts2531).

## 2. Phần việc phụ trách và đóng góp cụ thể

### Phân tích phân bố và đề xuất ngưỡng

Đã phân tích 41 track của bốn sequence, lần lượt có 10, 10, 10 và 11 track. Tốc độ trung vị theo track chia thành hai cụm, với 25 track trong khoảng 0–0,75 m/s và 16 track trong khoảng 6,77–13,36 m/s. Chọn `moving_speed_ms = 1.0` nằm giữa hai cụm để tách xe chậm và xe chạy.

| Ngưỡng | Giá trị đề xuất | Căn cứ và giới hạn |
| --- | ---: | --- |
| `calib_deg` | 0,5° | Giữ tiêu chí lô của đề bài. |
| `calib_min_frames` | 3 frame | Số đo cam03 của sequence 01 vượt 0,5° trong 12 frame liên tiếp, từ 8–19. Yêu cầu 3 frame liên tiếp giúp lọc dao động ngắn, đồng thời có thể bỏ sót lệch chỉ kéo dài 1–2 frame. |
| `moving_px` | 6 px | Chênh lệch trung vị xe chạy trừ xe chậm cao nhất theo camera/frame ở sequence 01–04 lần lượt là 3,85 / 4,48 / 13,79 / 4,03 px. Cần đủ cả hai nhóm xe và ghép detection phù hợp. |
| `size_cv` | 0,05 | 38/41 track có CV bằng 0, hai track có CV 0,0208 và 0,0210, riêng track 3 của sequence 01 đạt 0,1111. Luật dùng mức thay đổi kích thước trên 10% so với trung vị ba frame đầu. |
| `yaw_jump_deg` | 120° | 40/41 track có bước nhảy hướng lớn nhất bằng 0° theo CSV, còn track 2 của sequence 03 đạt 180°. Mẫu thiếu các góc trung gian để xác định ngưỡng tối ưu. |
| `v_max_car_ms` | 50 m/s | Tính theo tọa độ và timestamp cho thấy 765/767 bước dịch tâm hộp không quá 14,07 m/s sau làm tròn. Hai bước ở sequence 03 đạt 84,44 và 84,46 m/s. CSV tốc độ trung vị có thể che khuất các bước nhảy đơn lẻ. |
| `no_support_frames` | 3 frame | Track 90 của sequence 04 có 8 frame liên tiếp dưới 10 điểm trong hộp sau lọc mặt đường. Cần đếm từ dữ liệu LiDAR và xét khoảng cách, mật độ điểm, vị trí hộp để giải thích nguyên nhân. |

Các ngưỡng trên là đề xuất cần nhóm rà trước khi khóa. Lý do của sáu ngưỡng bắt buộc được ghi cùng dòng sau `# lý do:` trong YAML. Những đại lượng theo camera và frame được tính bổ sung từ dữ liệu thực hành bằng script của repo. [Ngưỡng và cách tự kiểm](../../ket-qua/thresholds.yaml)

Sequence 02 hiện có 0 cờ. Độ lệch trung vị lớn nhất theo camera/frame là 4,13 px, thấp hơn khoảng 8,73 px tương ứng 0,5° với tiêu cự 1000 px. Chênh lệch hai nhóm xe lớn nhất là 4,48 px. Khi đối chiếu với mức 4 px, chỉ một frame riêng lẻ trên mỗi camera cam03 và cam05 vượt mức, chưa đủ chuỗi 3 frame. Đề xuất giữ ngưỡng hiện tại và cùng P4 rà khả năng bỏ sót lệch ngắn hoặc lệch trên ít xe. [Phân tích sequence 02](../../ket-qua/check_report.md)

### Quan sát T1 và cờ đã xem trên CVAT

Ở sequence 01, frame 0, so với điểm LiDAR, tám cuboid lệch nhẹ theo các hướng khác nhau, còn track 8 và 9 khớp theo quan sát bằng mắt. Track 1 đại diện nhóm xe đỗ/chậm, track 7 đại diện nhóm xe chạy. Trên cam01, hộp của track 1 lệch rất ít so với thân xe, hộp của track 7 lệch khá nhiều. Các hướng lệch 3D theo từng track đã được ghi vào phần bổ sung của P1. [Ghi nhận T1](../../TEAM.md)

Cờ `size_drift` của sequence 01, track 3, báo khoảng frame 10–19. Khi xem trên CVAT, chiều dài hộp ở frame 9 là 4,35 m, tăng lên 5,44 m ở frame 10, frame 19 giữ cùng kích thước như frame 10. Mức tăng khoảng 25% vượt mức kích hoạt 10%, phù hợp cờ thay đổi kích thước. Cờ được ghi `checked=yes`, `correct=yes`. Quan sát này xác nhận thay đổi kích thước, còn đánh giá chất lượng hộp cần đối chiếu với xe và điểm LiDAR. Camera của lượt xem này chưa được ghi nhận. [Cờ sequence 01](../../ket-qua/flags_01.csv)

Trên cam03 của sequence 01, khi xem track 7, frame 7 hộp lệch trái, frame 8 lệch trái và xuống dưới. Khi so với xe chậm track 2, track 7 lệch nhiều hơn track 2. Các mô tả này chưa kèm số đo độ lệch của riêng từng xe. Sau khi tính lại số đo nhóm và đối chiếu quan sát, P1 đánh giá cờ `calib_step` đúng và đề xuất nguyên nhân calibration. Khoảng frame 8–19 lấy từ script, giá trị cờ 1,10° vượt tiêu chí 0,5°. Các frame đã báo xem trên cam03 vẫn là 7 và 8. Phạm Đức Manh rà tiếp nhận định cho phần QC. [Bảng xác nhận cờ](../../ket-qua/check_report.md)

### Diễn biến nhận định khi có thêm bằng chứng

Ban đầu mới có nhận xét chung rằng cuboid bao tương đối vừa xe và một số hộp lệch nhẹ. Khi đối chiếu theo thời gian, đã ghi nhận riêng bước tăng chiều dài của track 3 từ frame 9 sang 10. Khi đối chiếu theo camera, đã ghi riêng hướng lệch của track 7 trên cam03 và mức lệch tương đối so với track 2. Những thông tin này giúp nhận định cụ thể hơn về từng hiện tượng. Phiên làm việc chưa ghi nhận một lần đảo ngược kết luận đã xác nhận để làm ví dụ đổi ý.

### Dấu hiệu phân biệt calibration và đồng bộ

Dấu hiệu cần đối chiếu là mức lệch của xe chậm và xe chạy trên cùng camera, cùng frame, cùng diễn biến thời gian. Hai nhóm cùng tăng độ lệch gợi ý calibration. Xe chạy lệch nhiều hơn xe chậm, với độ lệch tăng theo tốc độ, gợi ý đồng bộ.

| Sequence | Camera | Frame | Trung vị nhóm xe chậm | Trung vị nhóm xe chạy |
| --- | --- | ---: | ---: | ---: |
| 01 | cam03 | 7 | 1,46 px | 3,49 px |
| 01 | cam03 | 8 | 19,09 px | 22,17 px |
| 03 | cam05 | 0 | 1,56 px | 14,98 px |

Số đo là khoảng cách giữa tâm cuboid chiếu và tâm detection 2D gần nhất theo script. Detection 2D của lab là dữ liệu mô phỏng. P1 dùng số đo hai nhóm cùng tăng ở sequence 01 cam03, cộng với quan sát lệch trên ảnh, để đánh giá cờ calibration đúng. Ở sequence 03 cam05, chênh lệch hai nhóm gợi ý đồng bộ và cần nhóm xem xác nhận. Việc một xe chạy lệch nhiều hơn một xe chậm cần được xét cùng các số đo và khả năng ghép nhầm detection. [Chi tiết phép đo](../../ket-qua/check_report.md)

## 3. Bằng chứng và trạng thái bàn giao

- Đã phân tích bốn bảng `track_health_01.csv` đến `track_health_04.csv`, có tổng cộng 41 track. [Bảng sequence 01](../../ket-qua/track_health_01.csv), [sequence 02](../../ket-qua/track_health_02.csv), [sequence 03](../../ket-qua/track_health_03.csv), [sequence 04](../../ket-qua/track_health_04.csv)
- Đã điền ngưỡng và lý do. Checkpoint `thresholds` và `flags` đã đạt kiểm tra cấu trúc ở lần kiểm tra gần nhất. Nội dung ngưỡng và các cờ vẫn cần nhóm đánh giá. [Tệp ngưỡng](../../ket-qua/thresholds.yaml)
- Trong tám cờ, P1 đã chốt hai cờ của sequence 01 là đúng, gồm `size_drift` và `calib_step`. Sáu cờ ở sequence 03–04 chưa được xác nhận trong các tệp hiện có. Nhận định cờ cam03 được bàn giao cho Phạm Đức Manh để rà QC. [Bảng kết quả](../../ket-qua/check_report.md)
- Đã đồng bộ main tại commit `4c7febe`, bao gồm báo cáo bàn giao mới của Giang và hai lượt cam03 ở frame 7 và 8, track 7, reviewer P1 do Nguyễn Trường Giang ghi tại commit `c35f55e`. Mức đã ghi là 2/30 lượt toàn nhóm, 2/10 lượt sequence 01 và 2/3 lượt track 7. Các con số này cần được cập nhật nếu xác nhận có mở thêm ảnh. Tag `lock-d27` và kết quả hold-out chưa có trong workspace. [Nhật ký Giang đã cập nhật](https://github.com/rifujin123/K5-L2A-DAY27-T12-FusionAudit/blob/c35f55e/ket-qua/audit_log.csv)
- Báo cáo và phần phân tích ngưỡng có hỗ trợ AI trên mã và số liệu. Nhóm cần bảo đảm việc dùng AI được coach cho phép. Cách tự kiểm gồm đếm lại phân bố CSV, tính lại các đại lượng theo frame bằng script, đối chiếu CVAT và ghi kết quả vào nhật ký trước khi chốt cờ. [Checklist cá nhân](../../plan.md)

## 4. Exit ticket

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**

   Nghi lệch đồng bộ thời gian giữa camera với LiDAR/nhãn. Xe chuyển động đã đổi vị trí giữa hai thời điểm thu nhận nên hình chiếu lệch, còn xe đỗ ít chịu ảnh hưởng. Mã nguyên nhân có thể là `SNS` hoặc `PRC`. Cần kiểm tra mức lệch theo tốc độ và theo thời gian để củng cố nhận định.

2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**

   Sequence 05 dùng để kiểm tra khả năng áp dụng ngưỡng trên dữ liệu giữ lại. Khóa ngưỡng bằng tag `lock-d27` giúp giữ nguyên bộ ngưỡng đã chọn từ sequence 01–04 và tránh điều chỉnh theo chính dữ liệu kiểm tra. Nhóm chạy bộ kiểm tra một lần với ngưỡng đã khóa.

3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**

   Có thể track bị nhầm ID giữa hai xe hoặc tâm cuboid bị đặt sai ở một frame. Kiểm tra cùng track tại hai frame trước và sau bước nhảy, đối chiếu vị trí xe trên ảnh và điểm LiDAR. Nếu ID chuyển sang một xe khác, nghi nhầm ID. Nếu cùng chiếc xe nhưng hộp nhảy khỏi các điểm thuộc xe, nghi sai vị trí hộp. Cần phối hợp P3 để sử dụng các ảnh đã mở hoặc ghi lượt mở mới theo quỹ của nhóm.


## 5. Phản hồi và bàn giao phát hiện cho Nguyễn Trường Giang, Lê Tuấn Khôi

Đã đối chiếu nhật ký và báo cáo bàn giao mới nhất của Giang trong main tại commit `4c7febe`. Danh sách dưới đây tổng hợp những quan sát Quang đã báo để Giang đối chiếu khi quản lý lượt xem.

| Sequence | Frame | Camera | Track | Phát hiện Quang đã báo | Trạng thái nhật ký |
| --- | --- | --- | --- | --- | --- |
| 01 | 0 | cam01 | 1, 7 | Xe chậm track 1 lệch rất ít, xe chạy track 7 lệch khá nhiều trên ảnh. | Lượt làm quen T1 được miễn quỹ. |
| 01 | 7 | cam03 | 7, đối chiếu 2 | Hộp track 7 lệch trái. Khi so hai xe, track 7 lệch nhiều hơn track 2. | Đã có dòng trong audit_log, track đại diện 7, reviewer P1. |
| 01 | 8 | cam03 | 7, đối chiếu 2 | Hộp track 7 lệch trái và xuống dưới. | Đã có dòng trong audit_log, track đại diện 7, reviewer P1. |
| 01 | 9, 10, 19 | Chưa ghi nhận | 3 | Chiều dài lần lượt 4,35 m, 5,44 m, 5,44 m. | Chờ Quang xác nhận có mở ảnh camera hay chỉ xem khung 3D. |
| 01 | Chưa ghi nhận | cam05 trong lượt so với cam03 | Chưa ghi rõ | Đã có nhận xét ban đầu về khác biệt giữa các camera. | Chờ Quang xác nhận frame của lượt xem. |

Số lượt đã ghi và xác minh vẫn là **2/30**, gồm **2/10** của sequence 01 và **2/3** của track 7. Việc xem track 2 trên chính ảnh đã mở được Giang đối chiếu trong kế hoạch nhật ký. Hai trường hợp chờ xác nhận có thể làm thay đổi số lượt thực tế. Danh sách hiện tại chưa có phát hiện CVAT mới ở sequence 03–04 hoặc sequence 05 để bổ sung. [Nhật ký hiện tại](../../ket-qua/audit_log.csv)

## 6. Nội dung chuẩn bị trình bày phần ngưỡng

Phần tôi phụ trách là phân tích 41 track và chọn ngưỡng có căn cứ từ cả bốn sequence. Hai nhóm tốc độ tách biệt giúp chọn mức 1 m/s. Với kích thước, 38 track có CV bằng 0, hai track khoảng 0,021 và một track đạt 0,1111. Tôi đề xuất `size_cv = 0.05`, tương ứng mức kiểm thay đổi kích thước từng frame trên 10% so với ba frame đầu. Quan sát track 3 cho thấy chiều dài tăng khoảng 25%, phù hợp cờ kích thước thay đổi.

Các số đo theo frame bổ sung thông tin mà bảng trung vị theo track chưa thể hiện. Ví dụ, hai bước dịch tâm đạt khoảng 84 m/s trong khi phần lớn bước không quá 14,07 m/s. Ngưỡng 50 m/s giữ hai trường hợp này để nhóm xem xét. Ngưỡng ba frame liên tiếp giúp giảm cờ từ dao động đơn lẻ, đồng thời có nguy cơ bỏ sót hiện tượng ngắn. Tôi giữ `calib_deg = 0.5` theo tiêu chí lô và đề xuất giữ các ngưỡng hiện tại sau khi rà sequence 02 có 0 cờ.

Khi trình bày, tôi sẽ phân biệt bằng chứng số đo, quan sát đã xác nhận và các kết luận đang chờ nhóm chốt. P1 đánh giá hai cờ ở sequence 01 là đúng. Phần QC của Phạm Đức Manh vẫn cần đối chiếu nhận định cam03. Các giới hạn hiện tại gồm lịch sử mở ảnh còn thiếu xác nhận và kết quả sequence 05 chưa có. Sau khi nhóm khóa ngưỡng, cần đối chiếu kết quả hold-out và báo cáo cuối với đúng commit của tag.


Đánh giá chốt của P1 là giữ bộ ngưỡng hiện tại và ghi cờ `calib_step` của seq01 cam03 là đúng dựa trên số đo và quan sát đã ghi. Phạm Đức Manh tiếp tục rà cho QC và quyết định lô. Hai thông tin lịch sử mở ảnh còn thiếu trong mục 5 vẫn chờ xác nhận từ Quang.
