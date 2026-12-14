# Bảng đúng/sai của bộ kiểm tra · Day 27

Kết quả sơ bộ với ngưỡng đề xuất trong `thresholds.yaml`; cần nhóm rà lại trước khi khóa. Cột Đã xem tính cờ có `checked=yes`. Precision được tính sau khi các cờ đã xem trong dòng được chốt `correct=yes/no`. Cờ đang chờ kết luận được nêu ở ghi chú.

| Luật / loại cờ | Sequence | Cờ báo | Đã xem | Đúng | Sai | Precision (đúng/đã xem) | Ghi chú |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| calib_step | 01 | 1 | 1 | 1 | 0 | 1/1 | P1 đánh giá đúng. Tính lại từ hình chiếu cho cờ 1,10°. Ngoại tham số của cam03 đổi 0,90° so với frame 0 trên đoạn 8–19. Hai ảnh P1 đã xem là frame 7 và 8. P4 ghi Rework cam03, mã SNS. |
| moving_only | 03 | 1 | 0 | 0 | 0 | Chưa tính | cam05, frame 0–9; chênh trung vị xe chạy trừ xe đỗ 9.7 px. |
| size_plausible | 04 | 1 | 0 | 0 | 0 | Chưa tính | track 5, chiều dài 9.50 m, vượt khoảng mẫu 3–6 m. |
| size_drift | 01 | 1 | 1 | 1 | 0 | 1/1 | track 3: P1 thấy chiều dài 4.35 ở frame 9, 5.44 ở frame 10 và 19. |
| yaw_flip | 03 | 1 | 0 | 0 | 0 | Chưa tính | track 2, frame 6–9; cờ do luật `size_drift` phát ra khi góc hướng nhảy. |
| implied_speed | 03 | 2 | 0 | 0 | 0 | Chưa tính | track 4 và 6, frame 11–12, khoảng 84 m/s. |
| no_support | 04 | 1 | 0 | 0 | 0 | Chưa tính | track 90, frame 4–11, dưới 10 điểm LiDAR theo cách đếm của script. |

**Sequence 02 có 0 cờ.** Qua 20 frame, độ lệch trung vị lớn nhất theo camera là 4,13 px, dưới tiêu chí 0,5° (khoảng 8,73 px ở tiêu cự 1000 px). Chênh trung vị xe chạy trừ xe chậm cao nhất là 4,48 px, dưới ngưỡng 6 px. Nếu thử mức 4 px trên cùng số liệu, chỉ frame 1 của cam03 và cam05 vượt mức, mỗi camera một frame riêng lẻ. Cả hai vẫn thiếu chuỗi 3 frame liên tiếp để kích hoạt luật. P1 đề xuất giữ ngưỡng hiện tại. Luật có thể bỏ sót lệch ngắn 1–2 frame hoặc lệch chỉ ảnh hưởng một số ít xe. P4 cần rà các trường hợp đó trước khi nhóm kết luận về chất lượng sequence.

## Xe đỗ / xe chạy — số liệu để đối chiếu

Các giá trị dưới đây là trung vị khoảng cách giữa **tâm cuboid chiếu** và **tâm detection 2D gần nhất** do script ghép, không phải khoảng lệch đo tay từ ảnh; detection 2D là dữ liệu mô phỏng. Nhóm chậm/nhanh được phân theo `moving_speed_ms = 1.0`; số trong ngoặc là số quan sát trong nhóm ở frame đó.

| Sequence | Camera | Frame | Xe đỗ/chậm (px) | Xe chạy (px) |
| --- | --- | ---: | ---: | ---: |
| 01 | cam03 | 7 | 1.46 (4) | 3.49 (4) |
| 01 | cam03 | 8 | 19.09 (4) | 22.17 (4) |
| 01 | cam01 | 8 | 2.84 (6) | 2.67 (4) |
| 01 | cam05 | 8 | 3.23 (5) | 2.86 (3) |
| 03 | cam05 | 0 | 1.56 (5) | 14.98 (4) |

Ở sequence 01 cam03, số đo của hai nhóm đều tăng từ frame 7 sang 8, gợi ý calibration. Khi xem track 7 trên ảnh, P1 báo frame 7 đã lệch trái, frame 8 lệch trái và xuống dưới. P1 đối chiếu thêm track 2 và thấy track 7 lệch nhiều hơn track 2. Mô tả này chưa kèm số đo theo từng xe và từng frame. Sau khi tính lại bảng số liệu và đối chiếu các quan sát đã ghi, P1 đánh giá cờ calib_step đúng. Khoảng 8–19 được xác định bằng script, còn các frame P1 đã báo xem trên cam03 là 7 và 8. Ở sequence 03 cam05, số đo xe chạy cao hơn xe chậm, gợi ý đồng bộ và cần xem xác nhận trên CVAT.


## Ghi chú bàn giao từ Quang cho Phạm Đức Manh

Ở seq01 cam03, trung vị nhóm xe chậm tăng từ 1,46 lên 19,09 px, nhóm xe chạy tăng từ 3,49 lên 22,17 px giữa frame 7 và 8. Ở frame 8, chênh hai trung vị là 3,08 px, dưới ngưỡng `moving_px = 6`. P1 chốt đánh giá cờ calib_step đúng, phù hợp calibration trên cam03 trong đoạn 8–19 theo số đo. Đề xuất mã SNS để Phạm Đức Manh rà phần QC. Nhận xét track 7 lệch nhiều hơn track 2 được xét cùng số đo hai nhóm. Kết luận này dựa trên quan sát đã ghi và phép tính từ dữ liệu, còn phạm vi ảnh đã mở được giữ theo nhật ký hiện có.

Phần phân tích của Quang đề xuất giữ bộ ngưỡng hiện tại. Các rủi ro đã ghi gồm lỗi chỉ kéo dài 1–2 frame, lỗi chỉ ảnh hưởng ít xe và detection được ghép với vật thể gần nhau. Phạm Đức Manh cần xác nhận đánh giá này cùng nhận xét sequence 02 trước khi nhóm khóa ngưỡng.

Về nhật ký, hai lượt cam03 ở frame 7–8 do Nguyễn Trường Giang ghi tại commit `c35f55e` đã được tích hợp vào main tại `922fe18` và đã pull về nhánh của Quang. Lượt xem kích thước track 3 và frame của lượt so cam05 vẫn thiếu thông tin camera/frame từ Quang. Chi tiết phản hồi nằm trong mục 5 của báo cáo cá nhân Quang. [Báo cáo Quang](../report/team/2A202603056_NguyenVietQuang.md)

## Rà QC của P4 · Phạm Đức Manh

Đã tính lại từ `day27_practice.zip`: tái tạo đủ 8 nội dung cờ và 41 dòng sức khỏe giống bản nhóm tại commit `3a98ed1`, giữ nguyên ngưỡng và hai cột xác nhận thủ công. Có 2 cờ P1 đã đánh giá đúng, 0 cờ đánh giá sai, 6 cờ chưa xác nhận ảnh. Precision mẫu đã chốt là 2/2; việc tái tạo 8 nội dung cờ không phải precision 8/8. P4 chưa có lượt ảnh riêng. Trạng thái trong `flags_01.csv` là nguồn hiện hành; một số câu chờ kết luận trong bản báo cáo P3 được viết trước khi P1 chốt cờ calibration.

Ở seq01 cam03, mức tăng trung vị giữa frame 7 và 8 là 17,63 px cho xe chậm và 18,68 px cho xe chạy. Chênh giữa hai nhóm tại frame 8 tính từ số gốc là **3,07482 px**, dưới `moving_px=6`. Giá trị 3,08 px trong bàn giao của P1 là phép trừ hai trung vị đã làm tròn đến 0,01 px. Ngoại tham số ghi nhận góc xoay 0,90° trong cả 12 frame 8–19, phù hợp với cờ 1,10° quy đổi từ độ lệch hình chiếu và hai ảnh P1 đã xem. Quyết định Rework riêng cam03, mã SNS. [Số liệu camera/frame](p4_camera_metrics.csv)

Đếm lại bốn bảng sức khỏe cho 41 track, gồm 25 track chậm và 16 track chạy theo ngưỡng 1 m/s; 38 track có `size_cv=0`. P4 đồng thuận về số liệu với đề xuất giữ ngưỡng hiện tại, chưa coi là đã khóa hoặc đã trao đổi trực tiếp với P1. Riêng luật `size_drift` dùng mức thay đổi trên `2 × size_cv = 10%` so với ba frame đầu; cờ track 3 tăng 25% phù hợp trường hợp cần xử lý.

Sequence 02 được tính lại và vẫn có 0 cờ, chưa có lượt ảnh trong log. Độ lệch trung vị camera lớn nhất là 4,134314 px, chênh hai nhóm lớn nhất 4,482197 px. Giữ đề xuất 6 px/3 frame, đồng thời giữ Hold cho từng camera đến khi có mẫu ảnh xác nhận. Các rủi ro cần giữ trong báo cáo gồm lỗi 1–2 frame, lỗi chỉ ảnh hưởng ít xe và detection bị ghép nhầm; bảng trung vị không loại trừ các trường hợp này.

Phiếu QC có 15 dòng camera × sequence, gồm 1 Rework, 14 Hold và 0 Release. Quyết định Rework thứ hai dành riêng cho track 3 vì cờ nguồn để trống cột camera. Sáu cờ của sequence 03–04 chờ kiểm ảnh. Ba camera sequence 05 chờ kết quả hold-out. Nhật ký đã xác minh 2 lượt và P1/P3 đang đối chiếu phần lịch sử còn thiếu. [Phiếu QC](qc6.csv) · [Phạm vi xử lý](decision.md)

## Đối chiếu dữ liệu gốc cho 6 cờ chưa xác nhận ảnh

Đã đọc lại nhãn, calibration, detection 2D và LiDAR trong gói thực hành, không xem ảnh. Mọi khoảng frame của 6 cờ đều nằm trong 0–19. Bản đầy đủ nằm ở [p4_raw_review.md](p4_raw_review.md); bảng trung vị theo camera/frame có [240 dòng số liệu](p4_camera_metrics.csv).

| Sequence / đơn vị | Phép đối chiếu số liệu | Phần còn thiếu để chốt |
| --- | --- | --- |
| 03 / cam05, frame 0–9 | Tính lại chênh trung vị đoạn là 9,665433 px; đoạn 10–19 còn 2,415935 px, tối đa 5,817571 px. Chênh frame 0 từ số gốc là 13,413231 px. | Cần ảnh để phân biệt đồng bộ với ghép nhầm detection. Timestamp hai tệp trùng nhau không đo được độ trễ thật. |
| 03 / track 2, frame 6–9 | Nhãn đổi yaw −180° → 0° tại 5→6 và đổi lại tại 9→10; mỗi bước 180°. | Cần quan sát hướng đầu/đuôi thật của xe. |
| 03 / track 4, frame 11–12 | Tính từ tọa độ được 84,458270 m/s. Ghép tới box ID 6 ở frame 12 chỉ dịch 0,099048 m, kích thước l/w/h cũng khớp chéo. | Nghi đổi ID mạnh hơn lỗi tâm ngẫu nhiên; kiểm nhận dạng và phạm vi 12–19 trước khi sửa. |
| 03 / track 6, frame 11–12 | Tính từ tọa độ được 84,443851 m/s. Ghép tới box ID 4 ở frame 12 chỉ dịch 0,061242 m; kích thước khớp chéo trong 8 frame 12–19. | Cần xác nhận nhận dạng hai xe; cờ tốc độ 11–12 không đại diện toàn phạm vi ID bị đổi. |
| 04 / track 5, frame 0–19 | Lớp trong nhãn là Car, chiều dài 9,50 m suốt 20 frame; có 357–386 điểm sau lọc. Trung vị độ phủ dọc của điểm trong box là 4,766188 m. | Cần phân biệt box quá dài với sai lớp; độ phủ điểm không phải kích thước chuẩn để tự thay nhãn. |
| 04 / track 90, frame 4–11 | Đếm lại được 0 điểm sau lọc mặt đường ở cả 8 frame. Trước lọc vẫn có 32–40 điểm trong box. | Cần ảnh để xác nhận box ma hay thiếu điểm do che khuất/cảm biến; không gọi point cloud gốc hoàn toàn trống. |

Hai cột `checked` và `correct` của 6 cờ đang chờ nhận xét từ CVAT. P4 dùng 0 lượt ảnh cho lần tính số này. Zip hold-out đã có, còn tag `lock-d27` chưa xuất hiện trên máy hoặc trên `origin`. Sau khi nhóm đẩy tag, P2 dùng ngưỡng tại tag cho lần chạy duy nhất của sequence 05. [Quy định hold-out](../RULES.md)
