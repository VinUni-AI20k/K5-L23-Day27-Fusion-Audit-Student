# Checklist công việc Day 27 · Nhóm 5 người

Tài liệu này phân công theo [TEAM.md](TEAM.md). Lệnh chi tiết và điều kiện hoàn thành từng chặng xem tại [ngay-27/lab-27.md](ngay-27/lab-27.md); các mốc nộp xem tại [SUBMISSION.md](SUBMISSION.md).

## Thành viên và trách nhiệm

| Bí danh | Thành viên | Vai trò chính |
| --- | --- | --- |
| P1 | Nguyễn Viết Quang | Trưởng guideline: phân tích phân bố và chốt ngưỡng |
| P2 | Lê Tuấn Khôi | Chạy lệnh, tạo và cập nhật tệp kết quả |
| P3 | Nguyễn Trường Giang | Quản lý nhật ký và quỹ lượt xem ảnh |
| P4 | Phạm Đức Manh | Trưởng QC: nguyên nhân, quyết định và điều kiện xử lý |
| P5 | Bùi Thị Trường | Điều phối thời gian, báo cáo nhóm và slide |

## Trước buổi lab

### P1 · Quang
- [ ] Đọc cách chọn ngưỡng và ý nghĩa các chỉ số trong [ngay-27/lab-27.md](ngay-27/lab-27.md).
- [ ] Nắm sự khác nhau giữa dấu hiệu lỗi calibration và đồng bộ thời gian.

### P2 · Khôi
- [ ] Clone fork nhóm; cài phụ thuộc bằng `python -m pip install -r requirements.txt` và chạy `python check_setup.py`.
- [ ] Kiểm tra CVAT local từ phiên bản 2.84.0 trở lên; chuẩn bị cách tạo task 3D và nạp cuboid theo sổ lệnh.

### P3 · Giang
- [ ] Đọc mẫu [templates/audit_log.csv](templates/audit_log.csv), nắm quy tắc đếm lượt xem.
- [ ] Thống nhất với cả nhóm: chỉ P3 ghi nhật ký chung; mỗi lượt xem mới phải ghi `track_id`, `reason` và `finding`.

### P4 · Manh
- [ ] Đọc [templates/qc6.csv](templates/qc6.csv), [templates/decision.md](templates/decision.md) và các mã nguyên nhân `LBL`, `MDL`, `SNS`, `PRC` trong sổ lệnh.
- [ ] Nắm tiêu chí Release / Hold / Rework và yêu cầu ghi điều kiện cho Hold / Rework.

### P5 · Trường
- [ ] Điều phối tạo một fork public đúng mẫu tên, mời thành viên và chia sẻ URL để mọi người clone.
- [ ] Bổ sung thông tin nhóm, lớp, nhánh thực hiện và repo vào [TEAM.md](TEAM.md); thống nhất máy CVAT phụ trách từng sequence 01–04.
- [ ] Nhắc cả nhóm đọc [RULES.md](RULES.md), [RUBRIC.md](RUBRIC.md) và chuẩn bị báo cáo cá nhân.

## T1 · 0–15 phút: Ba nhân chứng

### P1 · Quang
- [ ] Cùng nhóm quan sát xe đỗ và xe chạy ở frame 0 sequence 01; nhận xét điểm LiDAR, ảnh và cuboid có khớp nhau không.

### P2 · Khôi
- [ ] Khi coach phát dữ liệu, giải nén vào `data/`; chạy `python check_setup.py --data data --cvat-url http://localhost:8080`.
- [ ] Đóng gói task ra ngoài repo, tạo task 3D và nạp cuboid cho sequence 01 theo sổ lệnh; phối hợp chuẩn bị sequence 02–04 trên các máy được phân công.
- [ ] Chạy `python -m labkit --checkpoint team`.

### P3 · Giang
- [ ] Cùng nhóm xem ba nhân chứng và làm quen quy trình xem CVAT. Lượt làm quen frame 0 này không tính vào quỹ.
- [ ] Nhắc nhóm chỉ xem sequence trên máy đã phụ trách sequence đó.

### P4 · Manh
- [ ] Xác định nhân chứng nào bất đồng nếu có; cùng P1 giải thích nhận định cho nhóm.

### P5 · Trường
- [ ] Ghi track xe đỗ, xe chạy và nhân chứng bất đồng vào mục T1 của `TEAM.md`.
- [ ] Kiểm tra đủ 5 họ tên, MSSV, bí danh và vai trò; báo mốc phút 15.

## T2 · 15–40 phút: Sức khỏe track và ngưỡng

### P1 · Quang
- [ ] Xem `track_health_01..04.csv` trên cả bốn sequence; dùng phân bố và các giá trị bất thường để đề xuất 6 ngưỡng.
- [ ] Ghi `# lý do:` kèm số liệu trên từng dòng ngưỡng trong `ket-qua/thresholds.yaml`; giữ `calib_deg: 0.5`.
- [ ] Trao đổi với P4 về ngưỡng có khả năng bỏ sót hoặc tạo nhiều cờ sai.

### P2 · Khôi
- [ ] Chạy `python -m labkit --health sequence_0N` cho từng sequence 01–04.
- [ ] Chép `templates/thresholds.yaml` sang `ket-qua/thresholds.yaml`; chuyển bảng sức khỏe cho P1.
- [ ] Sau khi P1 hoàn thiện, chạy `python -m labkit --checkpoint thresholds` và xử lý lỗi cấu trúc nếu có.

### P3 · Giang
- [ ] Chuẩn bị nhật ký từ mẫu; cùng P1 và P4 lên cách ưu tiên cờ để sử dụng quỹ hợp lý.

### P4 · Manh
- [ ] Đọc các bảng track health cùng P1; ghi lại những track hoặc camera cần đối chiếu sau khi có cờ.

### P5 · Trường
- [ ] Theo dõi mốc phút 40; tạo khung `report/team/group_report.md` và 5 slide theo yêu cầu.

## T3 · 40–80 phút: Chạy kiểm tra và xác nhận cờ

### P1 · Quang
- [ ] Giải thích các cờ theo ngưỡng; cùng P4 xem liệu sequence không có cờ có cho thấy ngưỡng quá lỏng hay không.
- [ ] Nếu cần điều chỉnh ngưỡng trước khi khóa, ghi diễn giải trong `ket-qua/check_report.md`, rồi phối hợp P2 chạy lại các sequence 01–04.

### P2 · Khôi
- [ ] Chạy `scripts/fusion_checks_l2.py` với ngưỡng nhóm cho từng sequence 01–04, tạo `ket-qua/flags_01..04.csv`.
- [ ] Khi nhóm xác nhận cờ, điền `checked=yes` và `correct=yes|no` vào đúng dòng cờ.
- [ ] Chạy `python -m labkit --checkpoint flags`; phối hợp P5 sửa các lỗi được báo trước khi khóa.

### P3 · Giang
- [ ] Với mỗi luật, điều phối xem ít nhất 3 cờ hoặc tất cả nếu có ít hơn; cùng nhóm ưu tiên các cờ có giá trị phân biệt nguyên nhân.
- [ ] Ghi một dòng vào `ket-qua/audit_log.csv` cho mỗi lượt mở ảnh mới, đủ `track_id`, `reason`, `finding` và reviewer P1–P5.
- [ ] Theo dõi giới hạn **30 lượt/nhóm, 10 lượt/sequence, 3 lượt/track**; thông báo số lượt còn lại để dành cho sequence 05. Xem lại ảnh đã mở không tốn thêm lượt.

### P4 · Manh
- [ ] Ghi precision của từng luật dạng đúng/đã xem vào `ket-qua/check_report.md`; nêu cả sequence không có cờ.
- [ ] So sánh độ lệch trung vị bằng px của xe đỗ và xe chạy để phân biệt calibration với đồng bộ; ghi số liệu và phạm vi lỗi.

### P5 · Trường
- [ ] Theo dõi thời gian, nhắc nhóm dừng điều chỉnh trước phút 80 và kiểm đủ tệp T1–T3.
- [ ] Sau khi checkpoint flags đạt, phối hợp P2 commit, gắn `lock-d27` vào commit kết quả rồi push nhánh và tag theo [SUBMISSION.md](SUBMISSION.md).
- [ ] Chỉ sau khi khóa và push tag mới nhận sequence 05 từ coach.

## T4 · 80–95 phút: Sequence kiểm tra 05

### P1 · Quang
- [ ] Kiểm tra đang sử dụng ngưỡng tại commit `lock-d27`; không điều chỉnh ngưỡng theo sequence 05.

### P2 · Khôi
- [ ] Sau khi có tag và dữ liệu do coach phát, chạy bộ kiểm tra **một lần** trên sequence 05, xuất `ket-qua/flags_holdout.csv`.
- [ ] Chạy `python -m labkit --checkpoint holdout`.

### P3 · Giang
- [ ] Nếu còn quỹ, điều phối xem cờ sequence 05 và tiếp tục ghi nhật ký theo cùng giới hạn.

### P4 · Manh
- [ ] Đọc kết quả sequence 05, ghi camera, track, khoảng frame và bằng chứng; phân biệt kết luận đã xác nhận với phần chưa kiểm.

### P5 · Trường
- [ ] Ghi kết quả sequence 05 vào báo cáo nhóm và slide; báo mốc phút 95.

## T5 · 95–135 phút: QC, báo cáo và khóa bài

### P1 · Quang
- [ ] Rà tính nhất quán giữa ngưỡng đã khóa, số liệu, các cờ và phần giải thích trong báo cáo.
- [ ] Viết báo cáo cá nhân theo mẫu, bao gồm 3 câu Exit ticket.

### P2 · Khôi
- [ ] Kiểm tra đủ tệp đầu ra và hỗ trợ sửa lỗi checkpoint; không chạy lại sequence 05 hoặc chỉnh ngưỡng cho hold-out.
- [ ] Viết báo cáo cá nhân và 3 câu Exit ticket.

### P3 · Giang
- [ ] Chốt `audit_log.csv`, đối chiếu tổng lượt và các giới hạn; cung cấp số lượt đã dùng cho P5.
- [ ] Viết báo cáo cá nhân và 3 câu Exit ticket.

### P4 · Manh
- [ ] Hoàn thiện `ket-qua/qc6.csv`: mỗi dòng là một camera × sequence, có bằng chứng và nguyên nhân phù hợp.
- [ ] Hoàn thiện `ket-qua/decision.md`: ghi Release / Hold / Rework ở phạm vi nhỏ nhất có bằng chứng; mọi Hold / Rework có điều kiện xử lý rõ ràng.
- [ ] Với sequence chưa kiểm xong, ghi `sync_signature=chua_kiem`, chọn Hold và nêu điều kiện kiểm tiếp.
- [ ] Viết báo cáo cá nhân và 3 câu Exit ticket.

### P5 · Trường
- [ ] Hoàn thiện `report/team/group_report.md`; nhắc từng người tạo `report/team/<MSSV>_<HoTen>.md` theo mẫu.
- [ ] Hoàn thiện 5 slide: ngưỡng; cờ đúng và sai; calibration hay đồng bộ; sequence 05; quyết định và điều kiện. Xuất `ket-qua/present.pdf`.
- [ ] Cùng P2 chạy `python -m labkit --checkpoint submit`, kiểm tệp, commit và push bản cuối trước phút 135.

## T6 · 135–180 phút: Trình bày và nộp

- [ ] **P1 · Quang:** trình bày ngưỡng và lý do bằng số liệu.
- [ ] **P2 · Khôi:** trình bày ví dụ cờ đúng, cờ sai và cách chạy kiểm tra.
- [ ] **P3 · Giang:** giải thích cách chọn lượt xem, số lượt đã dùng và nhật ký.
- [ ] **P4 · Manh:** trình bày phân biệt calibration / đồng bộ và quyết định QC.
- [ ] **P5 · Trường:** điều phối trình bày, tóm tắt kết quả sequence 05 và điều kiện bàn giao; kiểm tra fork public mở được.
- [ ] **Cả nhóm:** chuẩn bị chất vấn; mỗi thành viên tự nộp URL fork public chung trên LMS đúng hạn.

## Nhắc chung

- Không commit dữ liệu trong `data/`, ảnh camera, ảnh chụp CVAT, zip task hoặc mật khẩu; PDF không dán ảnh dữ liệu.
- Mỗi người tự tạo báo cáo cá nhân có đủ 3 câu Exit ticket. Lưu bằng chứng bằng số liệu và dẫn về đúng tệp của nhóm.
- AI chỉ dùng khi coach cho phép, chỉ trên mã và số liệu, không đưa ảnh vào; ghi cách nhóm kiểm lại gợi ý.
- Phần mở rộng nhánh B/C và tính năng CVAT làm theo [ngay-27/lab-27.md](ngay-27/lab-27.md) và [ngay-27/nang-cao-cvat.md](ngay-27/nang-cao-cvat.md), sau khi nhóm thống nhất nhánh và bảo đảm các mốc bắt buộc.
