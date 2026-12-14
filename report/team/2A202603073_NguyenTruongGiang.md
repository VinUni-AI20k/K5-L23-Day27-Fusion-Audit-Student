# Báo cáo cá nhân — NguyenTruongGiang-2A202603073

## 1. Thông tin thành viên

- Họ tên: Nguyễn Trường Giang
- MSSV: 2A202603073
- Email: truonggiangbg00@gmail.com
- Tài khoản: Derr
- Bí danh và vai trò trong nhóm: P3 — Trưởng nhật ký (`ket-qua/audit_log.csv`, quản lý và giữ quỹ 30 lượt mở ảnh; tối đa 10 lượt/sequence, 3 lượt/track)

## 2. Phần việc phụ trách và đóng góp cụ thể

### Quản lý nhật ký và điều phối quỹ 30 lượt

- Khởi tạo [ket-qua/audit_log.csv](../../ket-qua/audit_log.csv) từ khuôn mẫu [templates/audit_log.csv](../../templates/audit_log.csv) và làm đầu mối duy nhất cập nhật tệp nhằm tránh đếm trùng quỹ hoặc xung đột Git.
- Đối chiếu kết quả T2–T3 của nhóm gồm **41 track** trong bốn bảng `track_health_01..04.csv` và **8 cờ** trong `flags_01..04.csv` (`sequence_01`: 2 cờ, `sequence_02`: 0 cờ, `sequence_03`: 4 cờ, `sequence_04`: 2 cờ).
- Ghi nhận **2 / 30 lượt** mở ảnh CVAT thực tế đã xác minh từ P1 vào `ket-qua/audit_log.csv` (`sequence_01`, `cam03`, frame 7 và frame 8, `track 7`, `reviewer=P1`), giữ đúng hai nguyên tắc miễn tính trùng:
  - Không tính lượt làm quen T1 ở `sequence_01`, frame 0 (`cam01` / `cam05`).
  - Không tính thêm lượt khi P1 đối chiếu `track 2` (xe chậm) trên chính hai ảnh `cam03` frame 7–8 đã mở trước đó.
- Tiếp nhận phản hồi tại mục 5 của [báo cáo P1](2A202603056_NguyenVietQuang.md) về hai chi tiết lịch sử còn thiếu xác nhận thao tác thực tế (`size_drift` track 3 chưa ghi rõ có mở ảnh camera nào không; lượt so `cam05` chưa ghi rõ frame) và không ghi suy đoán vào nhật ký khi chưa có xác nhận.

### Đối chiếu ngưỡng đề xuất và con số làm căn cứ

Sau khi kiểm tra phân bố 41 track trong `ket-qua/track_health_01..04.csv` và các đại lượng theo frame trong [ket-qua/thresholds.yaml](../../ket-qua/thresholds.yaml) / [ket-qua/check_report.md](../../ket-qua/check_report.md), P3 đồng thuận với đề xuất giữ nguyên bộ ngưỡng hiện tại của P1 nhằm giữ đủ bằng chứng mà không sinh cờ nhiễu làm hao quỹ 30 lượt:

- `calib_deg: 0.5`: giữ cố định theo tiêu chí lô (≈ 8,73 px tại tâm ảnh với tiêu cự fx = 1000 px).
- `moving_speed_ms: 1.0`: nằm giữa hai cụm vận tốc tách biệt rõ rệt gồm 25/41 track chậm/đỗ (0–0,75 m/s) và 16/41 track chạy (6,77–13,36 m/s).
- `moving_px: 6.0`: chênh trung vị xe chạy trừ xe chậm cao nhất theo camera/frame ở `sequence_01..04` lần lượt là 3,85 / 4,48 / 13,79 / 4,03 px. Riêng `sequence_02` có 0 cờ (độ lệch trung vị lớn nhất theo camera là 4,13 px); khi thử hạ về 4 px chỉ phát sinh 1 frame đơn lẻ ở `cam03` và `cam05`, chưa đủ chuỗi 3 frame liên tiếp nên giữ 6,0 px để tránh cờ nhiễu.
- `calib_min_frames: 3`: giữ trọn đoạn `cam03` của `sequence_01` vượt 0,5° suốt 12 frame liên tiếp (frame 8–19) và lọc dao động ngắn 1–2 frame.
- `size_cv: 0.05`, `yaw_jump_deg: 120`, `v_max_car_ms: 50`, `no_support_frames: 3`: tách rõ các ngoại lệ thực tế (`seq01` track 3 có `size_cv = 0.1111`; `seq03` track 2 nhảy `180°`; `seq03` track 4 và 6 nhảy `84,44–84,46 m/s` so với 765/767 bước ≤ `14,07 m/s`; `seq04` track 90 có 8 frame liên tiếp dưới 10 điểm LiDAR).

### Cờ đã đối chiếu trên CVAT và trạng thái hiện tại

- Máy làm việc của P3 hiện chưa giải nén `data/` và chưa dựng task CVAT cục bộ nên P3 chưa trực tiếp mở lượt ảnh riêng; toàn bộ hai lượt trong `ket-qua/audit_log.csv` hiện do P1 quan sát trên CVAT và được P3 đối chiếu, chuẩn hóa và ghi log:
  - **`sequence_01`, `calib_step`, `cam03`, frame 7 và frame 8, `track 7` (đối chiếu thêm `track 2` trên cùng ảnh):** P1 ghi nhận ở frame 7 hộp `track 7` lệch trái, sang frame 8 lệch trái và xuống dưới, đồng thời `track 7` lệch nhiều hơn `track 2`. Trạng thái hiện tại là `checked=yes`, cột `correct` đang để trống chờ P1 cùng P4 đối chiếu với số đo nhóm (`1,46 → 19,09 px` ở xe chậm; `3,49 → 22,17 px` ở xe chạy) để chốt đúng/sai.
  - **`sequence_01`, `size_drift`, `track 3`, frame 10–19:** P1 đã xác nhận chiều dài tăng từ 4,35 m (frame 9) lên 5,44 m (frame 10 và 19, tăng 25%) và ghi `checked=yes, correct=yes` trong `ket-qua/flags_01.csv`. Do chưa xác nhận P1 có mở ảnh camera mới hay chỉ đọc thông số cuboid 3D, P3 chưa ghi lượt này vào `audit_log.csv`.
  - **Sáu cờ còn lại ở `sequence_03` và `sequence_04`** (`moving_only` cam05 f0–9; `yaw_flip` track 2 f6–9; `implied_speed` track 4 & 6 f11–12; `size_plausible` track 5 f0–19; `no_support` track 90 f4–11) hiện chưa được mở ảnh xác nhận trên CVAT.

### Diễn biến nhận định khi có số liệu mới

- Phiên làm việc hiện chưa ghi nhận một lần đảo ngược kết luận đúng/sai đã chốt làm ví dụ đổi ý sau khi mở ảnh CVAT.
- Tuy nhiên, khi nhận bộ cờ thật `flags_01..04.csv`, P3 đã điều chỉnh kế hoạch phân bổ quỹ 30 lượt: ban đầu dự trù áp dụng quy tắc lấy mẫu 3 cờ mỗi luật (ước tính 18–24 lượt cho T3), nhưng số liệu thực tế cho thấy cả 4 sequence chỉ phát sinh đúng **8 cờ** (mỗi luật có 1–2 cờ, đều < 3). Vì rubric yêu cầu xem *tất cả nếu luật có ít hơn 3 cờ*, P3 chuyển sang kế hoạch **cấp slot kiểm đủ 8/8 cờ + 1 lượt đối chiếu `sequence_02` sạch** với tổng dự toán chỉ **10–12 / 30 lượt** cho toàn bộ T3, qua đó bảo toàn **18–20 lượt** (đủ dùng tối đa 10 lượt/sequence) cho tập kiểm tra độc lập `sequence_05`.

### Dấu hiệu tin nhất để phân biệt calibration và đồng bộ

Dấu hiệu tin cậy nhất là so sánh **độ lệch hình chiếu trung vị (px) giữa xe đỗ/chậm và xe chạy** trên cùng một camera và cùng khoảng frame (theo bảng số đo từ [ket-qua/check_report.md](../../ket-qua/check_report.md)):

| Sequence | Camera | Frame | Trung vị xe đỗ/chậm (px) | Trung vị xe chạy (px) | Chênh lệch / Diễn biến | Chữ ký gợi ý |
| --- | --- | ---: | ---: | ---: | --- | --- |
| 01 | cam03 | 7 | 1,46 (4) | 3,49 (4) | Bình thường trước mốc nhảy | Mốc so sánh trước lỗi |
| 01 | cam03 | 8 | 19,09 (4) | 22,17 (4) | Cả hai nhóm cùng nhảy vọt (+17,6 đến +18,7 px); chênh hai nhóm chỉ 3,08 px (< 6 px) | **Calibration (`SNS`)** trên `cam03` từ frame 8 |
| 01 | cam01 / cam05 | 8 | 2,84 / 3,23 | 2,67 / 2,86 | Cả hai nhóm ổn định ở cùng frame 8 | Cô lập lỗi riêng ở `cam03` |
| 03 | cam05 | 0 | 1,56 (5) | 14,98 (4) | Xe đỗ khớp, xe chạy lệch lớn (+13,42 px); trung vị chênh đoạn 0–9 là 9,7 px | **Đồng bộ thời gian (`SNS`/`PRC`)**, cần mở CVAT xác nhận |

## 3. Bằng chứng và trạng thái bàn giao

- **Nhật ký mở ảnh (P3 phụ trách duy nhất):** [ket-qua/audit_log.csv](../../ket-qua/audit_log.csv) — hiện có **2 / 30 lượt** (dòng 2–3: `sequence_01`, `cam03`, frame 7 và 8, `track 7`, `reviewer=P1`), trong giới hạn `2/10` lượt của `sequence_01` và `2/3` lượt của `track 7`.
- **Đối chiếu các tệp liên quan của nhóm:**
  - Thông tin thành viên (đã bổ sung email P3): [TEAM.md](../../TEAM.md)
  - Bảng sức khỏe 41 track và ngưỡng đề xuất: [ket-qua/track_health_01.csv](../../ket-qua/track_health_01.csv) đến [ket-qua/track_health_04.csv](../../ket-qua/track_health_04.csv), [ket-qua/thresholds.yaml](../../ket-qua/thresholds.yaml)
  - Tám cờ đầu vào và bảng đối chiếu: [ket-qua/flags_01.csv](../../ket-qua/flags_01.csv) đến [ket-qua/flags_04.csv](../../ket-qua/flags_04.csv), [ket-qua/check_report.md](../../ket-qua/check_report.md)
  - Phản hồi đối chiếu ảnh đã mở của P1: mục 5 trong [report/team/2A202603056_NguyenVietQuang.md](2A202603056_NguyenVietQuang.md)
- **Kiểm tra tự động:** `python -m labkit --checkpoint flags` trả về mã thoát `0` (*"Đủ cấu trúc hồ sơ ở mốc flags"*). Mốc `submit` chưa đạt do nhóm còn chờ hoàn tất 6 cờ T3, khóa tag `lock-d27`, chạy `sequence_05` (`flags_holdout.csv`), hoàn thiện `qc6.csv`, `decision.md`, `present.pdf`, `group_report.md` và báo cáo cá nhân của P2, P4, P5.
- **Minh bạch sử dụng AI:** Có sử dụng trợ lý AI trên mã nguồn và tệp số liệu CSV/Markdown (tuyệt đối không đưa ảnh dữ liệu hay ảnh chụp CVAT vào) để viết script tự kiểm quỹ trong `local/` (bỏ qua bởi `.gitignore`) và rà tính nhất quán cấu trúc báo cáo. Mọi số liệu đều được P3 tự kiểm lại bằng `python -m labkit --checkpoint flags` và đối chiếu trực tiếp với từng dòng của `ket-qua/audit_log.csv`, `flags_01..04.csv` và `check_report.md`.

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Lỗi nhiều khả năng là **lệch đồng bộ thời gian (time-sync)** giữa camera và LiDAR. Vì xe đỗ đứng yên (v ≈ 0) nên dù thời điểm chụp ảnh và quét LiDAR chênh nhau một khoảng Δt, vị trí xe không đổi và hình chiếu cuboid vẫn khớp ảnh; trong khi xe đang chạy đã di chuyển được một quãng Δs = v · Δt trong khoảng trễ đó nên cuboid bị lệch 10 px khỏi thân xe theo hướng di chuyển (khác với lỗi calibration làm cả xe đỗ lẫn xe chạy lệch như nhau). Mã nguyên nhân gốc: **`SNS`** (cảm biến/timestamp) hoặc **`PRC`** (quy trình đồng bộ/xử lý dữ liệu).
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Vì `sequence_05` là tập kiểm tra độc lập (**hold-out**) dùng để đánh giá khách quan khả năng tổng quát hóa của bộ ngưỡng và luật kiểm tra trên dữ liệu chưa từng thấy. Nếu chỉnh ngưỡng sau khi đã xem kết quả `sequence_05`, bộ kiểm tra sẽ bị **rò rỉ dữ liệu / quá khớp (data leakage / overfitting)** vào tập kiểm tra, làm kết quả đánh giá tỉ lệ bắt lỗi và cờ sai mất tính trung thực khi áp dụng cho các lô dữ liệu mới. Khóa bằng tag `lock-d27` ở phút 80 đảm bảo ngưỡng được chọn hoàn toàn từ `sequence_01..04`.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời:
     - **Hai nguyên nhân có thể:** (1) **Đổi ID (ID switch / ID swap — `LBL`)**: cùng một `track_id` ở frame trước gắn cho xe A nhưng sang frame kế tiếp bị gán nhảy sang một xe B khác cách đó ~8 m (với chu kỳ 0,1 s tương ứng 8 / 0,1 = 80 m/s), hoặc nối nhầm track qua khoảng mất dữ liệu (`PRC`); (2) **Lỗi vị trí cuboid đột biến (bad box / nhảy tọa độ cục bộ — `LBL`)**: ở một frame, cuboid của chính `track_id` đó bị đặt lệch hẳn sang chỗ trống không khớp thân xe, tạo bước nhảy tâm giả.
     - **Một lượt mở ảnh để phân biệt:** Mở đúng 1 lượt tại frame xảy ra bước nhảy (`frame_to` của cờ `implied_speed`) trên camera nhìn rõ khu vực cuboid đó trong CVAT (kết hợp kiểm tra cụm điểm LiDAR): nếu cuboid của `track_id` đang **ôm khít một chiếc xe con thật khác** trên ảnh và điểm LiDAR thì là **đổi ID (ID switch)**; nếu cuboid nằm **lơ lửng ở khoảng trống / không khớp với chiếc xe nào** trên ảnh và điểm LiDAR (trong khi xe cũ vẫn ở gần vị trí trước) thì là **lỗi vị trí cuboid / box nhảy sai**.

## 5. Bàn giao quỹ lượt và kế hoạch điều phối cho nhóm (P1, P2, P4, P5)

- **Thống kê quỹ gửi P5 (`group_report.md` và slide, cập nhật tới thời điểm hiện tại):** đã dùng **`2 / 30`** lượt (`sequence_01`: `2/10`; `sequence_02..05`: `0/10`; track nhiều lượt nhất: `sequence_01` `track 7` = `2/3`; reviewer: `P1 = 2`). Số liệu này sẽ được cập nhật lại ngay khi nhóm hoàn tất các slot dưới đây và phần hold-out `sequence_05`.
- **Đầu mục chờ xác nhận từ P1 (Quang):** xác nhận thao tác thực tế với hai trường hợp đã nêu ở mục 5 báo cáo P1 (`size_drift` track 3 frame 9/10/19 có mở ảnh camera nào không; lượt so `cam05` với `cam03` diễn ra ở frame nào) để P3 bổ sung vào `audit_log.csv` nếu có mở ảnh mới ngoài T1.
- **Kế hoạch cấp slot đề xuất cho P2, P4 và nhóm hoàn tất 6 cờ còn lại trước `lock-d27`** *(dự toán thêm 8–10 lượt → tổng T3 khoảng 10–12 / 30 lượt, giữ dư 18–20 lượt cho `sequence_05`)*:

| Slot | Sequence | Cờ / mục tiêu | Frame đề xuất | Camera | Track gợi ý | Mục tiêu xác nhận |
| --: | --- | --- | --: | --- | --- | --- |
| 1–2 *(đã ghi)* | `sequence_01` | `calib_step` (f8–19) | 7 & 8 | `cam03` | `7` (đối chiếu `2`) | Đã ghi `audit_log.csv`; xem lại không tốn lượt để P1 + P4 chốt `correct` |
| 3 *(tùy chọn)* | `sequence_01` | Đối chiếu ngang `calib_step` | 8 | `cam01` | `7` | Khẳng định `cam01` vẫn khớp ở frame 8 (cô lập lỗi riêng `cam03`) |
| 4 | `sequence_02` | Spot-check sequence sạch (0 cờ) | 1 hoặc 10 | `cam03` / `cam05` | `7` (13,06 m/s) | Có bằng chứng mở ảnh sạch để P4 đủ căn cứ **Release** `sequence_02` |
| 5 | `sequence_03` | `moving_only` (f0–9, 9,7 px) | 0 hoặc 4 | `cam05` | `10` (12,88 m/s) & `1`/`3` | So xe chạy vs xe đỗ trên cùng ảnh `cam05` để chốt đồng bộ (`SNS`/`PRC`) |
| 6 *(tùy chọn)* | `sequence_03` | Mốc kết thúc `moving_only` | 12 | `cam05` | `10` | Kiểm tra sau frame 9 đã hết lệch để chốt phạm vi frame 0–9 |
| 7 | `sequence_03` | `yaw_flip` (f6–9, 180°) | 7 | `<cam rõ track 2>` | `2` (0,48 m/s) | Xác nhận cuboid lật ngược hướng 180° (`LBL`) |
| 8–9 | `sequence_03` | `implied_speed` (f11–12, 84 m/s) | 12 | `<cam rõ track 4 & 6>` | `4` & `6` | Xác nhận đổi chéo ID giữa track 4 và 6 (`LBL`; cùng ảnh thì chỉ tốn 1 lượt) |
| 10 | `sequence_04` | `size_plausible` (f0–19, l = 9,50 m) | 9 | `<cam rõ track 5>` | `5` (0,46 m/s) | Phân biệt kéo dài box xe con hay gán nhầm class xe lớn (`LBL`) |
| 11 | `sequence_04` | `no_support` (f4–11, < 10 điểm) | 7 | `<cam vùng track 90>` | `90` (0,0 m/s) | Xác nhận box ma không có xe thật lẫn điểm LiDAR (`LBL`/`MDL`) |

## 6. Nội dung chuẩn bị trình bày phần nhật ký và quỹ lượt (T6 · ~1 phút)

- **Nguyên tắc kiểm soát quỹ:** Chỉ P3 ghi `ket-qua/audit_log.csv` để tránh đếm trùng, tuân thủ ba giới hạn cứng (≤ 30 lượt cả nhóm, ≤ 10 lượt/sequence, ≤ 3 lượt/track), miễn tính lượt làm quen T1 (`sequence_01` frame 0) và lượt xem lại ảnh đã mở.
- **Chiến lược chọn lượt xem:** Dựa trên 8 cờ thực tế của 4 sequence (mỗi luật có 1–2 cờ), P3 ưu tiên cấp slot kiểm đủ 100% cờ báo (kèm 1 lượt đối chiếu `sequence_02` sạch) và ghép cặp xe đỗ + xe chạy trên cùng một ảnh để tối ưu thông tin trên mỗi lượt mở ảnh, đồng thời giữ dự phòng ít nhất 10 lượt cho tập hold-out `sequence_05`.
- **Số liệu hiện tại và giới hạn nêu thẳng khi chất vấn:** Tại bản bàn giao này, nhật ký ghi nhận **2 / 30 lượt** xác minh (`sequence_01`, `cam03`, frame 7–8, track 7, reviewer `P1`), đạt kiểm tra cấu trúc `labkit --checkpoint flags`. Các phần còn mở được nêu rõ gồm hai chi tiết lịch sử mở ảnh chờ P1 xác nhận, 6 cờ ở `sequence_03..04` chưa mở ảnh xác nhận, cùng kết quả hold-out `sequence_05` sau khi nhóm gắn tag `lock-d27`.
