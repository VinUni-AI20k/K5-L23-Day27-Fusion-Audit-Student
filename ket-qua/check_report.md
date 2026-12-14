# Kết quả chạy sáu luật · sequence 01–04 · nhánh A

Dùng `ket-qua/thresholds.yaml`; không dùng sequence 05. Cập nhật bốn cờ checked=yes/correct=yes của seq01 và seq04 theo main tại 14c837a/9a8882e; seq03 còn chưa xác minh trong các file flags. Bảng dưới đếm cờ, không đếm số ảnh đã mở. Nhật ký/ngân sách do Trại quản lý; hiện chưa có audit_log.csv để đối chiếu độc lập số lượt.

| Luật | Sequence | Cờ báo | Đã xem | Đúng | Sai | Precision (đúng/đã xem) |
| --- | --- | ---: | ---: | --- | --- | --- |
| calib_step | 01 | 1 | 1 | 1 | 0 | 1/1 theo flags trên main |
| moving_only | 03 | 1 | 0 | Chưa xác minh | Chưa xác minh | Chưa xác định (0 đã xem) |
| size_plausible | 04 | 1 | 1 | 1 | 0 | 1/1 theo flags trên main |
| size_drift (gồm yaw_flip) | 01, 03 | 2 | 1 | 1 | 0 | 1/1 theo flags; yaw_flip seq03 chưa xem |
| implied_speed | 03 | 2 | 0 | Chưa xác minh | Chưa xác minh | Chưa xác định (0 đã xem) |
| no_support | 04 | 1 | 1 | 1 | 0 | 1/1 theo flags trên main |

Đầu ra: flags_01=2, flags_02=0, flags_03=4, flags_04=2 (8 cờ). Sáu luật đều chạy trên cả bốn sequence; bảng chỉ liệt kê sequence có cờ. Không có cờ không đồng nghĩa không có lỗi.

## Điểm bàn giao xác minh

| Sequence | Camera / track | Frame | Luật / số đo từ script |
| --- | --- | --- | --- |
| 01 | cam03 | 8–19 | calib_step: 1.10° |
| 01 | track3 | 10–19 | size_drift: 25% so ba frame đầu |
| 03 | cam05 | 0–9 | moving_only: chênh chạy–đỗ 9.7 px |
| 03 | track2 | 6–9 | yaw_flip: nhảy hướng vượt 90° |
| 03 | track4 và track6 | 11–12 | implied_speed: mỗi track ~84 m/s |
| 04 | track5 | 0–19 | size_plausible: l=9.50, w=1.77, h=1.50 m |
| 04 | track90 | 4–11 | no_support: <10 điểm trong box |

Trại phân lượt mở, mỗi luật xem ít nhất ba cờ hoặc tất cả nếu ít hơn. Với luật kích thước/hỗ trợ/tốc độ, nhóm chọn camera và frame phù hợp từ dữ liệu trước khi mở; không coi tên cờ là nguyên nhân gốc đã xác nhận. Quang phụ trách đối chiếu seq02 theo điểm mở được phân công.

Sequence 02 không có cờ: size_cv=0, yaw jump=0, tốc độ trung vị tối đa 13.06 m/s, residual trung vị track 1.4–4.6 px. Ngưỡng vẫn bắt các đuôi quan sát được ở sequence khác; chưa có cơ sở nới/siết chỉ để tạo cờ seq02. Đã có phản hồi ảnh của hai mẫu frame10/cam03: track4 gần khớp, track8 có hộp bị cắt ở mép dưới và lệch đường biên, cần kiểm thêm; xem review_quang_seq02.md/csv. Residual riêng từ script là 1.55/18.72 px, chênh trung vị cả nhóm tại frame đó -0.02 px. Không tạo cờ giả hoặc cộng hai mẫu không cờ vào precision. Chưa kết luận Release; bàn giao Hương đề xuất Hold cam03/seq02 với điều kiện kiểm lại track8/frame10 và phép ghép detection sau phân lượt của P3.

## Tách calibration và đồng bộ bằng số đo

Tính từ residual gốc với ngưỡng đã chốt. Mỗi frame lấy trung vị nhóm chạy/chậm theo camera, rồi lấy trung vị qua khoảng frame; chênh được tính từng frame trước khi lấy trung vị, nên không nhất thiết bằng hiệu hai cột nhóm.

| Sequence / camera / frame | Nhóm chậm (px) | Nhóm chạy (px) | Chênh chạy–chậm (px) |
| --- | ---: | ---: | ---: |
| 01 / cam03 / 8–19 | 18.78 | 20.41 | 2.06 |
| 03 / cam05 / 0–9 | 2.06 | 12.62 | 9.67 |

Seq01 cam03: cả hai nhóm đều lệch, phù hợp dấu hiệu calibration. Seq03 cam05: nhóm chậm gần nền trong khi xe chạy lệch lớn, phù hợp dấu hiệu đồng bộ. Đây là giả thuyết từ script, cần xác minh bằng ba nhân chứng trên CVAT trước khi gán nguyên nhân/quyết định QC.

## Tái lập và tình trạng kiểm tra

```powershell
foreach ($s in "01","02","03","04") {
  python scripts/fusion_checks_l2.py --seq "data/sequence_$s" --thresholds ket-qua/thresholds.yaml --out "ket-qua/flags_$s.csv"
}
python -m labkit --checkpoint thresholds
```

Lần chạy này dùng Python portable 3.12.8 trong local/ (bị Git bỏ qua), numpy 2.5.5 và PyYAML 6.0.4. Cả bốn lệnh bộ kiểm tra thành công. Sau cập nhật main `554bdc9` (Dũng đã hoàn thiện T1 và merge PR #1), checkpoint thresholds đầy đủ PASS; checkpoint flags báo thiếu `audit_log.csv`. Test labkit bổ sung từng thất bại ở dòng 82 vì fixture phụ thuộc tên thành viên mẫu đã được nhóm thay; xem threshold_analysis.md. Bốn cờ seq01/04 đã có xác nhận trên main, hai mẫu không cờ seq02 có phản hồi riêng; seq03 và sổ audit còn cần người phụ trách nghiệm thu. Việc kiểm cấu trúc không chứng minh cờ đúng/sai. Không tạo tag lock-d27.
