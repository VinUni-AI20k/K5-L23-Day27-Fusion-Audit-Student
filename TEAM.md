# Team · Day 27

## Thông tin nhóm

- Tên nhóm (mã nhóm): T12
- Lớp / Level: L2A
- Nhánh thực hiện: chưa thống nhất (A / B / C)
- Repo nhóm: `K5-L2A-DAY27-T12-FusionAudit`

## Thành viên

Điền đầy đủ thành viên (4–5 người). Dùng cột `Bí danh` (`P1` … `P5`) khi ghi cột `reviewer` trong `ket-qua/audit_log.csv`.

| STT | Họ tên | MSSV | Tài khoản | Email | Bí danh | Vai trò |
| --: | ------ | ---- | --------- | ----- | ------- | ------- |
| 1 | Nguyễn Viết Quang | 2A202603056 | quangts2531 | nguyenvietquang25032001@gmail.com | P1 | Trưởng guideline (chốt ngưỡng `thresholds.yaml`, ghi lý do từ phân bố) |
| 2 | Lê Tuấn Khôi | 2A202603024 | rifujin123 | | P2 | Người chạy lệnh (`labkit`, `fusion_checks_l2.py`, giữ tên tệp) |
| 3 | Nguyễn Trường Giang | 2A202603073 | Derr | truonggiangbg00@gmail.com | P3 | Trưởng nhật ký (`audit_log.csv`, giữ quỹ 30 lượt) |
| 4 | Phạm Đức Manh | 2A202603079 | PDManh23 | | P4 | Trưởng QC (`qc6.csv`, kiểm mỗi nhận định có một con số) |
| 5 | Bùi Thị Trường | 2A202603136 | viewer1102 | | P5 | Điều phối (giữ giờ, 5 slide) |

Chia sequence 01–04 cho các máy: một sequence chỉ nằm trên một máy CVAT; ai mở ảnh của sequence nào thì sang máy đó. Trưởng nhật ký là người duy nhất ghi `audit_log.csv` để quỹ 30 lượt không bị đếm trùng.

## Ghi nhận T1 · Ba nhân chứng (frame 0, sequence 01)

- Xe đỗ track: **1**. Có cụm điểm LiDAR tương ứng; cuboid hơi nhỏ, ước lượng lệch khoảng 3% so với cụm điểm. Trên cam01 và cam05, hình chiếu lệch theo chiều cao; chưa thấy xe trên cam03.
- Xe chạy track: **9**. Có cụm điểm LiDAR tương ứng; cuboid và cụm điểm di chuyển qua các frame. Ở frame 0, cuboid thừa khoảng 1–2% theo quan sát; các frame sau khít hơn. Hình chiếu được quan sát là khớp, không thấy lệch.
- Nhân chứng đang bất đồng (nếu có): ba nguồn nhìn chung tương đối khớp; riêng track 1, cuboid chưa ôm sát cụm điểm và hình chiếu lệch theo chiều cao trên hai camera nhìn thấy. Các tỷ lệ là ước lượng bằng mắt, chưa phải số đo chính xác. Theo người quan sát, không có phần nào bị che khuất hoặc khó quan sát; riêng track 1 chưa thấy trên cam03.

### Ghi nhận bổ sung T1 của P1 · Nguyễn Viết Quang

- Xe đỗ/chậm đại diện: track 1 (0.58 m/s theo bảng sức khỏe).
- Xe chạy đại diện: track 7 (13.05 m/s theo bảng sức khỏe).
- So với điểm LiDAR, P1 thấy cuboid của track 1–2 lệch nhẹ về sau, phải, dưới. Track 3 lệch trước, trái, lên. Track 4–5 lệch trước, phải, dưới. Track 6–7 lệch trước, trái, dưới. Track 8–9 khớp. Track 10 lệch sau, trái.
- Trên cam01 ở frame 0, P1 thấy hộp của track 1 (xe đứng im) lệch rất ít so với thân xe, còn hộp của track 7 (xe chạy) lệch khá nhiều.

## Cá nhân

Mỗi thành viên tạo một báo cáo riêng trong `report/team/` theo dạng:

```text
report/team/MSSV_HoTen.md
```

Ví dụ: `report/team/2A20260001_NguyenVanAn.md`.
