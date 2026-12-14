# Bảng đúng/sai của bộ kiểm tra · Day 27

Kết quả sơ bộ với ngưỡng đề xuất trong `thresholds.yaml`; cần nhóm rà lại trước khi khóa. Cột Đã xem tính cờ có `checked=yes`. Precision được tính sau khi các cờ đã xem trong dòng được chốt `correct=yes/no`. Cờ đang chờ kết luận được nêu ở ghi chú.

| Luật / loại cờ | Sequence | Cờ báo | Đã xem | Đúng | Sai | Precision (đúng/đã xem) | Ghi chú |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| calib_step | 01 | 1 | 1 | 1 | 0 | 1/1 | P1 đánh giá đúng dựa trên quan sát cam03 và số đo hai nhóm cùng tăng. Script tính đoạn 8–19 với giá trị 1,10°. Phạm Đức Manh rà tiếp cho phần QC. |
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
