# Báo cáo cá nhân · Day 27 – Fusion Audit

## 1. Thông tin cá nhân

- Họ và tên: Hoàng Thu Hương
- MSSV: 2A202603143
- Lớp: K5-L23
- Nhóm: 01
- Bí danh: P4
- Vai trò: Trưởng QC – quản lý `qc6.csv`, `decision.md` và quyết định chất lượng
- Nhánh thực hiện: A
- Sequence phụ trách: 03

## 2. Công việc đã thực hiện

### T1–T2 · Môi trường, CVAT và ngưỡng

- Kiểm tra môi trường và dữ liệu `sequence_01..04`, không có thư mục `coach/`.
- CVAT nâng lên 2.85.0 sau sao lưu; task `D27-N01-seq03` (ID 55) có 20 frame, 10 track, mỗi track đủ 20 frame và đều có thuộc tính `track_id`; hình chiếu cuboid lên ba camera hoạt động.
- Không trực tiếp đề xuất ngưỡng; với vai trò QC đã đối chiếu bộ ngưỡng của P1 với phân bố `track_health_01..04.csv` trước khi P2 khóa: `calib_deg` giữ 0.5° (tiêu chí lô), `moving_px` 6.0 (chênh trung vị nhóm chạy–đỗ toàn bộ sequence chỉ 0.10–0.85 px), `yaw_jump_deg` 90 (40/41 track bằng 0, seq03 track 2 bằng 180°), `size_cv` 0.05 (40/41 track ≤ 0.0210).

### T3 · Xác minh cờ sequence 03

Đã mở 5 lượt trên CVAT, Trại ghi `ket-qua/audit_log.csv`: frame 5 cam05; frame 6 cam05; frame 11 và 12 cam01; frame 11 cam05. Kết quả xác nhận 4/4 cờ:

| Luật | Frame | Track / camera | Số đo | Kết quả |
| --- | --- | --- | --- | --- |
| `moving_only` | 0–9 | cam05 | chênh nhóm 9.7 px | Đúng – lỗi đồng bộ |
| `yaw_flip` | 6–9 | track 2 / cam05 | 180° > 90° | Đúng – heading đảo mũi/đuôi tại frame 6 |
| `implied_speed` | 11–12 | track 4 / cam01, cam05 | 84 m/s | Đúng – ID 4 và 6 đổi chỗ |
| `implied_speed` | 11–12 | track 6 / cam01, cam05 | 84 m/s | Đúng – cùng một lần đổi chỗ |

Phép so sánh quyết định cho `moving_only`:

- Tại frame 5 cam05, xe đỗ track 6 (0.45 m/s) lệch tâm 2.39 px, xe chạy track 9 (11.0 m/s) lệch 8.76 px — xe chạy lệch khoảng 3.7 lần, xe đỗ nằm trong `moving_px` 6.0.
- Trung vị cả nhóm trên frame 0–9: nhóm đỗ 2.06 px, nhóm chạy 12.62 px, chênh 9.7 px.
- Đối chiếu calibration ở seq01 cam03: nhóm đỗ 18.78 px và nhóm chạy 20.41 px, chênh chỉ 2.06 px — cả hai nhóm lệch đều. Vì vậy seq03 cam05 khớp chữ ký đồng bộ, không khớp calibration.

Một lần đổi ý: ban đầu đọc đường biên trên ảnh thấy cả xe đỗ và xe chạy đều lệch nên nghi calibration; sau khi tách residual tâm từng track tại frame 5 (2.39 px so với 8.76 px) và so trung vị hai nhóm (2.06 / 12.62 px), tôi đổi sang kết luận đồng bộ. Độ lệch biên của xe đỗ không lớn như xe chạy và nằm trong ngưỡng.

Sequence 02 không có cờ; hai mẫu frame 10 cam03 của P1 cho thấy track 4 gần khớp (1.55 px), track 8 còn nghi vấn (18.72 px, hộp bị cắt mép dưới). Hai mẫu này không phải cờ nên không đưa vào mẫu số precision.

### T5 · Phiếu QC 6 và quyết định

- `ket-qua/qc6.csv`: 15 dòng camera × sequence. Seq01 cam03 Rework SNS (`calib_step` 1.10°); seq03 cam05 Rework SNS (`moving_only` 9.7 px); seq04 cam05 Release; các camera chưa kiểm để Hold kèm điều kiện; seq05 Hold `chua_kiem` chờ tag `lock-d27`.
- `ket-qua/decision.md`: quyết định ở đơn vị nhỏ nhất. Lỗi label xử lý riêng: track 3 seq01 `size_drift` (LBL); track 2 seq03 `yaw_flip` (LBL); track 4 và 6 seq03 nhầm ID (LBL); track 5 seq04 `size_plausible` (LBL); track 90 seq04 box ma (MDL). `qc6.csv` chỉ đếm cờ mức camera; cờ mức track/label không đếm vào đó.

## 3. Phiếu cá nhân

| Câu | Trả lời |
| --- | --- |
| Vai của tôi hôm nay | P4 – Trưởng QC, phụ trách seq03, quản lý `qc6.csv` và `decision.md`, quyết định chất lượng theo bằng chứng. |
| Một ngưỡng tôi đề xuất, con số làm căn cứ | Không trực tiếp đề xuất; đã kiểm `moving_px` 6.0 vì chênh trung vị nhóm chạy–đỗ của seq03 cam05 là 9.7 px, còn xe đỗ track 6 chỉ 2.39 px — ngưỡng 6.0 tách được hai nhóm. |
| Một cờ tôi đã xem | `moving_only`, seq03 frame 5 cam05, track 6 (đỗ) và track 9 (chạy): 2.39 px so với 8.76 px; chênh nhóm 9.7 px. Đúng, lỗi đồng bộ. |
| Một lần tôi đổi ý khi thấy số liệu mới | Ban đầu nghi calibration vì thấy cả hai xe lệch biên; sau khi tách residual tâm từng track và so nhóm 2.06 / 12.62 px, thấy xe đỗ nằm trong ngưỡng nên chuyển sang đồng bộ. |
| Calibration hay đồng bộ: dấu hiệu nào tôi tin nhất | So residual tâm của xe đỗ và xe chạy trên cùng camera, cùng frame. Cả hai nhóm lệch đều → calibration (seq01: 18.78 / 20.41 px); xe đỗ trong ngưỡng, xe chạy lệch lớn → đồng bộ (seq03: 2.06 / 12.62 px). |

## 4. Exit ticket

### Câu 1

Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px nhiều khả năng là lỗi đồng bộ thời gian giữa camera và LiDAR: xe đứng yên không đổi vị trí giữa hai thời điểm ghi, còn xe chạy thì đổi. Mã nguyên nhân: `SNS` nếu sai đồng bộ cảm biến, hoặc `PRC` nếu lỗi ở pipeline xử lý timestamp.

### Câu 2

Phải khóa ngưỡng trước khi chạy sequence 05 để holdout không bị dùng vào việc chọn ngưỡng. Nếu chỉnh ngưỡng sau khi xem seq05, kết quả không còn phản ánh khả năng tổng quát hóa và tag `lock-d27` mất ý nghĩa.

### Câu 3

`implied_speed` 80 m/s ở một xe con có hai nguyên nhân chính: nhầm ID giữa hai vật thể (`LBL`) hoặc tâm cuboid bị đặt sai ở một frame dù vẫn cùng vật thể. Một lượt mở ảnh tại frame xảy ra bước nhảy, xem frame liền trước và camera thấy rõ vật thể: nếu hai ID đổi chỗ thì là nhầm ID; nếu cùng ID nhưng cuboid nhảy khỏi thân xe thì là lỗi vị trí box.

## 5. Bằng chứng

- `ket-qua/qc6.csv`, `ket-qua/decision.md`
- `ket-qua/audit_log.csv` (5 lượt seq03 do P3 ghi)
- `ket-qua/flags_03.csv` (4 cờ, P2 điền `checked=yes`, `correct=yes`)
- `ket-qua/track_health_03.csv`
- `ket-qua/review_quang_seq02.md` (đối chiếu seq02, không tính vào precision)
- Bản xác nhận cờ của P4: `local/huong/draft/flags_03_xac_nhan_P4.csv` (bị Git bỏ qua, gửi qua trao đổi nhóm)

## 6. Giới hạn và việc tiếp theo

- Seq03 cam01 và cam03 chưa kiểm calib/đồng bộ; seq02 mới có hai mẫu của P1; seq05 chưa chạy.
- Track 6 seq03 đã xuất hiện trong 4 ảnh, vượt quỹ 3 lượt/track; không mở thêm cho track 4 và track 6, cần ghi nhận trung thực khi nghiệm thu.
- AI hỗ trợ tổng hợp số đo từ script, soạn nháp `qc6.csv`, `decision.md` và báo cáo; quan sát ảnh trên CVAT do Hương thực hiện, không đưa ảnh vào AI theo `RULES.md`.
