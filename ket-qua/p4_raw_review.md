# Kiểm lại dữ liệu gốc — P4 · Day 27

## 1. Dữ liệu và cách kiểm

Đã giải nén `day27_practice.zip` vào `data/`: 4 sequence, mỗi sequence 20 frame, tổng cộng 80 tệp LiDAR PCD, 240 ảnh camera và 12 tệp JSON số liệu. Chỉ đọc nhãn, calibration, detection 2D và điểm LiDAR để tính toán; số lượt xem ảnh phát sinh là 0. Dữ liệu gốc và mã kiểm nháp nằm trong thư mục được Git bỏ qua.

SHA-256 của zip thực hành: `e9658dbe3b1be48026c7af204320ba160a3138e49269f185fd0f313a2ee53c99`.

Đã chạy lại mã `fusion_checks_l2.py` đang có, dùng nguyên `ket-qua/thresholds.yaml`, xuất bản kiểm lại trong `local/p4_raw_review/` để giữ trạng thái `checked`/`correct` của nhóm. Lệnh cho từng sequence, thay `01` bằng `02`, `03`, `04`:

```powershell
.\.venv\Scripts\python.exe -X utf8 scripts\fusion_checks_l2.py --seq data/sequence_01 --thresholds ket-qua/thresholds.yaml --out local/p4_raw_review/flags_01.csv --health local/p4_raw_review/track_health_01.csv
```

| Sequence | Cờ được tái tạo | Dòng sức khỏe khớp bản nhóm |
| --- | ---: | ---: |
| 01 | 2 | 10 |
| 02 | 0 | 10 |
| 03 | 4 | 10 |
| 04 | 2 | 11 |
| Tổng | 8 | 41 |

Nội dung 8 cờ, bỏ qua hai cột xác nhận thủ công, khớp bản đang có tại commit `3a98ed1`; cả 41 dòng bảng sức khỏe cũng khớp. Đây là tái tạo kết quả bằng tính toán, không phải precision 8/8 hoặc xác nhận đã xem đủ ảnh.

Bảng theo camera và frame có 240 dòng. Tại mỗi frame, phép đo ghép tâm hình chiếu với tâm detection 2D mô phỏng gần nhất trong bán kính 120 px. Tốc độ track trên 1 m/s thuộc nhóm xe chạy. `moving_minus_slow_px` bằng trung vị nhóm chạy trừ trung vị nhóm chậm. Giá trị cho một đoạn là trung vị của các chênh lệch từng frame. `calib_proxy_deg` được quy đổi từ độ lệch trung vị của mọi vật thể trên camera. [Bảng số đo](p4_camera_metrics.csv)

## 2. Calibration cam03 và kích thước track 3 ở sequence 01

Cam03 có thay đổi góc mount xấp xỉ **0,900°** từ frame 8 đến 19 so với frame 0. Các camera khác trong bốn sequence không có thay đổi mount theo frame. Khi tính góc, ma trận quay trong JSON đã được chuẩn hóa về ma trận quay hợp lệ để tránh sai số từ việc làm tròn.

Giá trị cờ **1,10°** là góc quy đổi từ độ lệch hình chiếu qua `atan(residual/fx)`, không phải phép đo trực tiếp góc mount 0,900°. Hai đại lượng đều vượt tiêu chí 0,5° nhưng không được gọi là cùng một phép đo.

| Camera/frame | Xe chậm trung vị | Xe chạy trung vị |
| --- | ---: | ---: |
| cam03 / 7 | 1,46 px | 3,49 px |
| cam03 / 8 | 19,09 px | 22,17 px |
| cam01 / 8 | 2,84 px | 2,67 px |
| cam05 / 8 | 3,23 px | 2,86 px |

Track 3 có chiều dài tham chiếu ba frame đầu **4,351687 m**; frame 9 vẫn giữ mức này, frame 10 tăng thành **5,439609 m**, tức tăng **25%**, và giữ thay đổi đến frame 19. Kết quả tái tạo đúng đoạn cờ 10–19. Số điểm sau lọc trong box ít nhất 352 trên các frame của track; vẫn cần chọn kích thước đúng theo vật thể, không tự coi box đầu track là nhãn chuẩn.

P1 đã xác nhận hai cờ. Kết hợp số đo với quan sát của P1, P4 ghi Rework cam03 frame 8–19 (SNS) và track 3 frame 10–19 (LBL). Nhật ký có hai lượt cam03 ở frame 7 và 8, đều do P1 xem. [Quyết định](decision.md) · [Nhật ký](audit_log.csv)

## 3. Sáu cờ còn thiếu xác nhận ảnh

### 3.1 Sequence 03, cam05: chữ ký đồng bộ

Chuỗi chênh độ lệch xe chạy trừ xe chậm vượt 6 px liên tiếp ở đúng frame **0–9**. Trung vị chênh trên đoạn là **9,665433 px** (cờ làm tròn 9,7 px). Frame 10–19 có trung vị **2,415935 px**, tối đa **5,817571 px**, đều không tạo cờ theo ngưỡng hiện tại.

Ở frame 0, trung vị gốc là **1,562398 px** cho xe chậm và **14,975629 px** cho xe chạy; chênh tính từ số gốc là **13,413231 px**, làm tròn **13,41 px**. Số 13,42 px trong phép trừ 14,98 − 1,56 dùng hai giá trị đã làm tròn trước đó.

Mount của cam05 không đổi trong sequence 03. Trường timestamp trong tệp nhãn và detection đều trùng nhau, chênh 0 s; do đó không suy ra một độ trễ thời gian thực từ hai trường này. Mẫu residual hỗ trợ giả thuyết đồng bộ SNS/PRC, cần ảnh xe chậm/xe chạy và kiểm ghép detection để kết luận nguyên nhân.

### 3.2 Sequence 03, track 2: yaw

Yaw đổi từ **−180° sang 0°** tại bước frame **5 → 6**, rồi từ **0° về −180°** tại bước **9 → 10**. Mỗi bước nhảy là 180°, vượt ngưỡng 120°, xác định đúng đoạn khác biệt frame **6–9**. Chưa dùng ảnh để xác nhận đầu/đuôi thật của xe; cờ vẫn chờ xác nhận ảnh.

### 3.3 Sequence 03, track 4 và 6: dấu hiệu đổi ID

Tại bước frame 11 → 12, thời gian chênh 0,1 s:

| Track giữ cùng ID | Quãng dịch XY | Tốc độ suy ra | Khoảng cách tới box mang ID kia ở frame 12 |
| --- | ---: | ---: | ---: |
| 4 | 8,445827 m | 84,458270 m/s | 0,099048 m tới ID 6 |
| 6 | 8,444385 m | 84,443851 m/s | 0,061242 m tới ID 4 |

Nếu ghép chéo ID theo vị trí, tốc độ tương ứng chỉ còn **0,990481** và **0,612415 m/s**. Ba kích thước l/w/h của mỗi box cũng khớp chính xác bộ kích thước mang ID kia ở frame trước. Mẫu đổi bộ kích thước kéo dài trên cả **8 frame 12–19**.

Đây là bằng chứng số mạnh cho giả thuyết đổi ID 4/6, mã LBL khi xác nhận. Hai cờ tốc độ chỉ chỉ ra bước 11–12; phạm vi cần kiểm và sửa ID nếu được xác nhận là **từ frame 12 đến 19**, không chỉ hai frame gây bước nhảy. Chưa ghi thành quan sát nhận dạng bằng ảnh.

### 3.4 Sequence 04, track 5: chiều dài

Nhãn gốc ghi lớp **Car**, chiều dài **9,50 m** trong cả **20 frame**, lớn hơn giới hạn lớp xe con 6 m là **3,50 m**. Trong box có **357–386 điểm** sau lọc mặt đường. Trung vị chiều dài vùng điểm chiếm chỗ theo trục dọc box là **4,766188 m**, nhỏ hơn đáng kể chiều dài box.

Các số này hỗ trợ nghi ngờ box quá dài hoặc sai lớp, mã LBL nếu xác nhận. Không tự thay chiều dài thành 4,766188 m: đây là độ phủ điểm quan sát trong box, không phải nhãn kích thước chuẩn hoặc phép đo đầy đủ thân xe. Cần đối chiếu vật thể trên ảnh trước khi chọn cách sửa.

### 3.5 Sequence 04, track 90: điểm hỗ trợ

Đã đếm lại cả 8 frame **4–11**:

| Frame | Điểm trong box trước lọc | Điểm sau lọc mặt đường |
| --- | ---: | ---: |
| 4 | 39 | 0 |
| 5 | 37 | 0 |
| 6 | 32 | 0 |
| 7 | 37 | 0 |
| 8 | 39 | 0 |
| 9 | 36 | 0 |
| 10 | 40 | 0 |
| 11 | 33 | 0 |

Điều kiện lọc của bộ kiểm tra là `z > box.z - box.h/2 + 0.2`. Vì vậy phát hiện chính xác là **0 điểm sau lọc trong 8 frame liên tiếp**, không phải point cloud gốc hoàn toàn trống. Có cơ sở nghi box ma, cần ảnh để loại trừ che khuất hoặc thiếu dữ liệu cảm biến trước khi chốt LBL/MDL.

## 4. Sequence 02 và ngưỡng

Tái tạo **0 cờ**. Độ lệch trung vị camera lớn nhất là **4,134314 px**, chênh xe chạy trừ xe chậm lớn nhất **4,482197 px**. Hạ ngưỡng chênh giả định xuống 4 px chỉ có frame 1 vượt ở cam03/cam05, mỗi camera một frame, chưa đủ chuỗi 3 frame. Đây là phép rà trên sequence thực hành, không đổi `thresholds.yaml`.

Số liệu hỗ trợ giữ ngưỡng hiện tại. Ba camera sequence 02 vẫn Hold cho tới khi có mẫu ảnh xác nhận; 0 cờ không thay thế kết quả kiểm ảnh.

## 5. Kết luận cho hồ sơ và hold-out

Giữ nguyên 2 cờ P1 đã xác nhận và 6 cờ chưa xác nhận ảnh. Không thêm lượt ảnh vào nhật ký, không ghi reviewer P4 đã quan sát CVAT. Các giá trị gốc bổ sung điều kiện kiểm trong [decision.md](decision.md); [qc6.csv](qc6.csv) tiếp tục giữ Hold cho các đơn vị chưa đủ bằng chứng.

`day27_holdout_seq05.zip` hiện ở trạng thái chưa mở, số lần chạy sequence 05 là 0. Tại thời điểm kiểm, `origin/main` ở commit `3a98ed1` và `refs/tags/lock-d27` chưa có trên máy hoặc trên `origin`. Khi nhóm đẩy tag khóa ngưỡng, P2 chạy sequence 05 đúng 1 lần rồi bàn giao `flags_holdout.csv` cho P4. [Quy định hold-out](../RULES.md)
