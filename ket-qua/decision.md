# Quyết định QC — P4 · Phạm Đức Manh

## 1. Phạm vi và trạng thái bằng chứng

Phép tính lại từ `day27_practice.zip` tái tạo đủ 8 cờ và 41 dòng sức khỏe track của sequence 01–04 tại commit `3a98ed1`. Hai cờ P1 đã xác nhận ở sequence 01 dẫn đến hai quyết định Rework dưới đây. Sáu cờ còn lại giữ Hold để kiểm ảnh trên CVAT. [Số đo từ gói thực hành](p4_raw_review.md)

Nhật ký ghi nhận 2/30 lượt, đều do P1 xem cam03 của sequence 01 tại frame 7 và 8. P4 đã rà số liệu với 0 lượt mở ảnh. P3 còn chờ P1 xác nhận lịch sử xem kích thước track 3 và frame dùng để so cam05. [Nhật ký nhóm](audit_log.csv)

Gói `day27_holdout_seq05.zip` đã có. Nhóm đang chờ `lock-d27` trên `origin` để P2 chạy sequence 05 đúng một lần bằng ngưỡng tại tag. [Quy định chạy hold-out](../RULES.md)

## 2. Các lỗi đã xác nhận và phạm vi Rework

| Sequence | Đơn vị | Quyết định | Con số và nguồn bằng chứng | Điều kiện xử lý và kiểm lại |
| --- | --- | --- | --- | --- |
| sequence_01 | cam03, frame 8–19 | Rework · SNS | Độ lệch hình chiếu quy đổi ra 1,10°. Đối chiếu ngoại tham số với frame 0 cho góc xoay 0,90° trong cả 12 frame. Từ frame 7 sang 8, trung vị xe chậm tăng từ 1,46 lên 19,09 px, xe chạy từ 3,49 lên 22,17 px. P1 đã kiểm ảnh ở frame 7 và 8. | Hiệu chuẩn lại cam03 rồi đo lại đoạn 8–19. Xét bàn giao khi bộ kiểm tra không còn báo vượt 0,5° trong 3 frame liên tiếp và hình chiếu của cả hai nhóm xe khớp khi xem lại. |
| sequence_01 | track 3, frame 10–19 | Rework · LBL | Chiều dài 4,35 m ở frame 9 tăng lên 5,44 m ở frame 10 và giữ đến frame 19. Mức tăng 25% vượt ngưỡng 10%. P1 đã đánh dấu cờ đúng. | Dùng vật thể và điểm LiDAR để chọn kích thước đúng cho track 3. Sau khi sửa, đối chiếu hình dạng cuboid và kiểm lại ngưỡng thay đổi 10% so với ba frame đầu. |

Lỗi calibration chỉ gán cho cam03 từ frame 8 theo bằng chứng hiện có. Lỗi kích thước chỉ gán cho track 3; không suy rộng thành lỗi calibration của cả sequence hoặc cả ba camera.

## 3. Sáu cờ còn chờ xác nhận

Sáu cờ dưới đây đã được tái tạo từ nhãn, detection 2D và LiDAR. Camera gợi ý được chọn bằng cách chiếu cuboid lên khung ảnh. P3 ghi lượt khi thành viên thực sự mở ảnh và P2 cập nhật kết quả sau khi có nhận xét. [Cờ sequence 03](flags_03.csv) · [Cờ sequence 04](flags_04.csv)

| Sequence | Đơn vị / khoảng frame | Quyết định | Số liệu đang có | Giả thuyết và điều kiện kiểm tiếp |
| --- | --- | --- | --- | --- |
| sequence_03 | cam05, frame 0–9 | Hold | Trung vị chênh lệch xe chạy trừ xe chậm là 9,67 px trên đoạn 0–9, còn 2,42 px trên đoạn 10–19. Riêng frame 0 chênh 13,41 px. Ngưỡng là 6 px. | Nghi đồng bộ SNS/PRC. Mở cam05 frame 0, so track 3 (chậm) với track 10 (chạy) trên cùng ảnh. Kiểm hướng lệch và xe được ghép với detection. Đối chiếu một frame sau frame 9 nếu cần xác nhận điểm kết thúc. |
| sequence_03 | track 2, frame 6–9 | Hold | Yaw nhảy 180° ở bước 5→6 rồi nhảy lại 180° ở bước 9→10, vượt ngưỡng 120°. | Dùng cam01 frame 7 để đối chiếu hướng cuboid với đầu/đuôi xe. Nếu hướng nhãn sai, sửa track 2 trong đoạn 6–9 theo mã LBL. |
| sequence_03 | track 4, bước 11→12 | Hold | Tâm box dịch 8,446 m trong 0,1 s, tương ứng 84,46 m/s. Từ ID 4 tới box mang ID 6 ở frame kế chỉ cách 0,099 m và bộ kích thước khớp. | Trên cam03, đối chiếu cùng hai xe ở frame 11 và 12 với cờ track 6. Nếu xác nhận đổi ID, rà chuỗi ID từ frame 12 đến 19 theo mã LBL. |
| sequence_03 | track 6, bước 11→12 | Hold | Tâm box dịch 8,444 m trong 0,1 s, tương ứng 84,44 m/s. Tới box mang ID 4 ở frame kế chỉ cách 0,061 m. Hai bộ kích thước đổi chéo suốt 8 frame 12–19. | Dùng lại đúng hai ảnh cam03 của track 4 để xác định hai xe có tiếp tục mang đúng ID. Khi xác nhận đổi ID, xử lý cặp 4/6 cùng nhau. |
| sequence_04 | track 5, frame 0–19 | Hold | Nhãn `Car` dài 9,50 m suốt 20 frame, vượt giới hạn 6 m. Trong box có 357–386 điểm sau lọc. Độ phủ dọc trung vị của số điểm này là 4,77 m. | Xem cam01 frame 9 để xác định lớp xe và xem hai đầu box có khớp thân xe. Chọn sửa chiều dài hoặc lớp theo vật thể thực tế (LBL). |
| sequence_04 | track 90, frame 4–11 | Hold | Cả 8 frame đều có 0 điểm hỗ trợ sau lọc mặt đường. Trước lọc, mỗi frame có 32–40 điểm trong box. | Xem cam01 frame 7 để xác định có vật thể, che khuất hoặc vùng thiếu dữ liệu. Nếu xác nhận box ma, xử lý riêng track 90 theo mã LBL/MDL. |

## 4. Các camera chưa đủ bằng chứng Release

[qc6.csv](qc6.csv) có 15 dòng riêng cho 5 sequence × 3 camera. Có 1 dòng Rework (seq01 cam03), 14 dòng Hold, 0 dòng Release. Các phạm vi Hold dưới đây được áp dụng riêng cho từng camera được liệt kê, không phải kết luận cả sequence cùng có lỗi.

| Sequence | Camera giữ Hold | Bằng chứng hiện có và điều kiện |
| --- | --- | --- |
| sequence_01 | cam01, cam05 | 0 cờ riêng cho hai camera. Bảng số liệu frame 8 có xe chậm/chạy lần lượt 2,84/2,67 px ở cam01 và 3,23/2,86 px ở cam05; đây là số script, không thay thế kiểm ảnh. Cần xác nhận mẫu ảnh của từng camera và xử lý track 3 theo mục 2 trước khi xét bàn giao phạm vi liên quan. |
| sequence_02 | cam01, cam03, cam05 | 0 cờ trong 20 frame. Tính lại được trung vị camera cao nhất 4,13 px và chênh hai nhóm cao nhất 4,48 px. Nhật ký có 0 lượt ở sequence này. Ưu tiên cam03 hoặc cam05 frame 1, ghi kết quả cho phạm vi đã xem trước khi xét Release. |
| sequence_03 | cam01, cam03, cam05 | Đã tái tạo 4 cờ. Chờ xác nhận ảnh cho cam05 và các track 2/4/6 tại các vị trí ở mục 3. |
| sequence_04 | cam01, cam03, cam05 | Đã tái tạo 2 cờ track. Cam01 chiếu được cả track 5 ở frame 9 và track 90 ở frame 7. Kiểm hai cờ ở mục 3 và đối chiếu phần hình chiếu của camera cần bàn giao. |
| sequence_05 | cam01, cam03, cam05 | Gói zip đã có, 0 lần chạy được ghi nhận. Sau khi P2/P5 khóa và đẩy tag `lock-d27`, P2 chạy đúng 1 lần cho cả sequence. P4 dùng chung `flags_holdout.csv` để cập nhật cả 3 camera. |

## 5. Quy ước đếm cờ trong QC 6

- `flags_confirmed` và `flags_false` chỉ đếm các dòng cờ có đúng `seq` và `cam` của dòng QC, đã `checked=yes` và đã có kết luận tương ứng. Số frame và số lượt ảnh không phải số cờ.
- Tổng `flags_confirmed` theo 15 dòng camera là 1: cờ calibration của seq01 cam03. Cờ đúng còn lại là `size_drift` của track 3, cột `cam` trống; được giữ riêng ở mục 2 để không gán tùy ý hoặc nhân thành 3 cờ. Như vậy 1 cờ camera + 1 cờ track = 2 cờ đúng của nhóm.
- Tổng `flags_false` là 0. Sáu cờ chưa kiểm không được đếm là đúng hoặc sai. Không dùng 2/8 làm precision; precision mẫu đã chốt là 2/2, riêng hai loại `calib_step` và `size_drift` là 1/1 mỗi loại.
- `sync_signature=khong` ở seq01 cam03 áp dụng cho chữ ký `moving_only` theo ngưỡng đang dùng. Chênh hai nhóm tính từ số gốc ở frame 8 là 3,07482 px, dưới 6 px. [Bảng theo camera và frame](p4_camera_metrics.csv)
- Các dòng chưa kiểm đủ dùng `sync_signature=chua_kiem`, để trống nguyên nhân và giữ Hold. `calib_step_frame` để trống khi chưa xác định; không dùng frame 0 làm ký hiệu không có lỗi.

## 6. Rà ngưỡng và giới hạn

P4 đồng thuận về mặt số liệu với đề xuất giữ bộ ngưỡng hiện tại, chưa coi là đã có trao đổi trực tiếp hoặc đã khóa tag. Đếm lại bốn CSV cho 41 track: 25 track chậm, 16 track chạy theo mốc 1 m/s; 38 track có `size_cv=0`. Mốc `size_cv=0.05` của luật tương ứng thay đổi kích thước trên 10% so với ba frame đầu, không phải so trực tiếp CV với 0,05 để tạo cờ. Track 3 có CV 0,1111 và cờ thay đổi 25%, phù hợp trường hợp cần sửa.

Giữ đề xuất `moving_px=6` sau khi tái tính sequence 02. Chênh cao nhất là 4,48 px. Ở mức thử 4 px, chỉ cam03 và cam05 vượt tại frame 1, mỗi camera 1 frame so với điều kiện 3 frame liên tiếp. [Kết quả theo camera](p4_camera_metrics.csv)

Rủi ro còn lại: luật cần 3 frame có thể bỏ sót lệch 1–2 frame; trung vị camera có thể che lỗi chỉ ảnh hưởng ít vật; detection mô phỏng được ghép theo khoảng cách nên có thể ghép nhầm. Release chỉ được xét sau khi điều kiện kiểm tiếp của đúng phạm vi đã có bằng chứng.

## 7. Bàn giao việc còn lại

- P1 xác nhận hai chi tiết lịch sử mở ảnh còn thiếu của track 3 và lượt so cam05; P3 bổ sung khi có đủ frame/camera, không ghi suy đoán.
- P2/P4 cùng nhóm kiểm 6 cờ ở mục 3, phối hợp P3 trước mỗi ảnh mới. Không có lượt ảnh P4 phát sinh khi lập bộ hồ sơ này.
- P2/P5 khóa và đẩy `lock-d27` sau khi nhóm rà xong T3. Dùng ngưỡng tại tag để chạy gói sequence 05 đúng 1 lần.
- P5 dùng các phạm vi và điều kiện trong bản này cho báo cáo nhóm và slide; cập nhật từ Hold sang Release/Rework chỉ khi có bằng chứng mới.

Nguồn: [bảng đúng/sai](check_report.md), [cờ sequence 01](flags_01.csv), [cờ sequence 03](flags_03.csv), [cờ sequence 04](flags_04.csv), [ngưỡng](thresholds.yaml), [báo cáo P1](../report/team/2A202603056_NguyenVietQuang.md), [báo cáo P3](../report/team/2A202603073_NguyenTruongGiang.md). Một số câu chờ kết luận trong bản bàn giao cũ của P3 có trước lần P1 cập nhật `correct=yes`; trạng thái cờ hiện hành được đọc từ CSV tại commit nêu ở đầu bản này.
