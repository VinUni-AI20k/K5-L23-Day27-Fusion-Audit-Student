# Thiết lập CVAT Day27 · P1 Quang · sequence 02

Đã tạo [task #60 D27-NHOM01-seq02](http://localhost:8080/tasks/60), job #60, trên CVAT local của Quang. Task chứa đúng sequence_02 từ day27_practice.zip; không dùng sequence 05.

Tệp này và JSON đi kèm ghi kết quả thiết lập trước khi xem ảnh. Phản hồi ảnh thực hiện sau đó nằm trong review_quang_seq02.md/csv; không diễn giải visual_checked=false trong snapshot thiết lập là chưa có phản hồi ảnh về sau.

## Kết quả kiểm tra thiết lập

| Thành phần | Kết quả |
| --- | --- |
| CVAT | Đã cập nhật từ 2.83.0 lên 2.84.0 |
| Dữ liệu 3D | 20 point cloud, frame 0–19, thứ tự lexicographical |
| Camera | cam01, cam03, cam05; 3 ảnh/frame, tổng 60 ảnh |
| Calibration | Cả 60 ảnh có intrinsic/extrinsic; mỗi frame liên kết đúng 3 camera |
| Nhãn | Car, thuộc tính text track_id bất biến |
| Cuboid | 10 track ×20 keyframe = 200 cuboid |
| Track ID | Giữ nguyên 1–10 theo labels.json |
| Tọa độ, kích thước, yaw | Đối chiếu toàn bộ 16 số native/cuboid với payload từ push_cvat_labels.py: khớp, sai số <1e-9 |
| Ảnh đã mở để kiểm | 0 trong phần thiết lập này |
| Xác minh đúng/sai | Chưa thực hiện; không coi nạp nhãn thành xác nhận chất lượng |

Số kiểm chứng ở `cvat_seq02_setup.json`. Đây là metadata tổng hợp; không chứa ảnh, point cloud hoặc nhãn nguồn.

## Cách thực hiện

Đóng gói bằng script build_cvat_task.py của repo, gồm 20 PCD, 60 JPG và 60 sidecar calibration. Tạo task qua giao diện CVAT đã đăng nhập trên Chrome của Quang, image quality=100.

Nạp cuboid qua API annotation nội bộ CVAT bằng payload từ build_tracks_payload() của push_cvat_labels.py. Trước khi nạp đã kiểm task ID/tên/chủ sở hữu, dimension=3d, frame map 0–19, nhãn Car/track_id và task trống. Dùng giao dịch tạo mới, từ chối ghi nếu task có sẵn annotation; sau đó đọc lại và đối chiếu toàn bộ track/frame/tọa độ. Không đọc hoặc tạo mật khẩu/token.

## Dữ liệu local và bản sao lưu

- ZIP task: `D:\d27-cvat\seq02.zip`, ngoài repo.
- File cuboid XML đã chuẩn bị: `D:\d27-cvat\seq02_cuboids.xml`; chưa dùng để import vì giao diện 3D không hỗ trợ định dạng XML CVAT này.
- Sao lưu lạnh trước nâng cấp: `D:\d27-cvat\backups\before-v2.84-20261214-164707`. Ba volume database/data/keys đều được đóng gói và kiểm tra đọc archive thành công trước khi khởi động phiên bản mới.
- Cấu hình cố định phiên bản: `D:\d27-cvat\cvat-v2.84.override.yml`.
- Hồ sơ nâng cấp: `D:\d27-cvat\upgrade-record.json`; hướng dẫn khởi động: `D:\d27-cvat\README-CVAT-DAY27.md`.
- Chỉ cập nhật project Docker `cvat`; project `day08` không thay đổi.

Không commit các tệp dữ liệu, ZIP, backup, XML hoặc môi trường Python. Các task cũ được giữ trong cùng volume; không xóa task hoặc annotation cũ.

## Việc còn lại trước khi nghiệm thu seq02

P3 đã cấp Quang 2–3 lượt. Báo Trại điểm dự kiến **sequence_02 | frame10 | cam03 | track4 và track8** trước khi mở. Chưa có bằng chứng trong phiên làm việc rằng tin báo điểm cụ thể đã được gửi đến Trại.

Đã chốt hai mẫu tại frame10/cam03 và báo cáo cá nhân; review_quang_seq02.md/csv ghi kết quả và đủ sáu mục. P4 đã dùng kết quả này trong QC6/decision, chốt Hold cam03/seq02 với điều kiện kiểm track8/frame9–11 và phép ghép detection. Trại hoàn thiện nhật ký/ngân sách, Dũng nghiệm thu trước khi khóa. Số px 1.55/18.72 là số máy, không tự chuyển thành số đo bằng mắt. Các bước thiết lập và kiểm tọa độ nêu trên được kiểm bằng dữ liệu; phần nhận xét ảnh được ghi riêng trong báo cáo cá nhân.
