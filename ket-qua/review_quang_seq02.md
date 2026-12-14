# Kết quả kiểm mẫu T3 · P1 Quang · sequence 02

Nguồn: ảnh CVAT task #60/job #60 tại frame10/cam03; đối chiếu DETAILS trên cùng frame để xác nhận thuộc tính track_id=4 và track_id=8. Phạm vi nhận xét giới hạn ở hai mẫu trên cùng frame/camera. Không commit ảnh chụp dữ liệu.

## Hai mẫu được kiểm

| Mẫu | Nhận xét từ ảnh | Số đo bổ sung từ script | Kết luận giới hạn ở mẫu |
| --- | --- | --- | --- |
| Track4, xe chậm/đỗ, cam03 frame10 | Hình chiếu và vật thể mô phỏng gần khớp; không thấy lệch lớn rõ ràng | Residual tâm 1.55 px; 388 điểm LiDAR trong box sau lọc mặt đường | Chưa thấy bất thường rõ; không suy thành Release cả camera/sequence |
| Track8, xe chạy, cam03 frame10 | Hộp lớn ở tiền cảnh bị cắt bởi mép dưới ảnh, có lệch giữa các đường biên; không thấy trọn hộp trên ảnh | Residual tâm 18.72 px; 365 điểm LiDAR trong box sau lọc mặt đường | Chốt bàn giao Hold cam03/seq02 theo QC của P4; phạm vi kiểm thêm là track8/frame10, chưa gán nguyên nhân |

Số 1.55/18.72 px không phải phép đo bằng mắt trên screenshot đã co giãn. Ảnh gốc theo calibration là 1920×1020. Box chiếu của track8 có y_max=1416.06 px, ngoài chiều cao ảnh; không thể kiểm đầy đủ toàn hộp chỉ từ phần hiển thị. Số điểm hỗ trợ cũng do script tính, không phải đếm bằng mắt.

Track4 DETAILS: l=4.21 m, w=1.92 m, h=1.56 m, track_id=4. Track8 DETAILS: l=4.51 m, w=1.78 m, h=1.47 m, track_id=8. Các kích thước này phù hợp bảng health và khoảng kích thước đã chốt.

## Vì sao không tự gọi đây là lỗi đồng bộ

Số 18.72 px là residual riêng track8 với detection 2D gần nhất. Luật moving_only dùng chênh trung vị của cả nhóm chạy và nhóm chậm trên cùng camera/frame, rồi yêu cầu ít nhất ba frame liên tiếp >6 px. Tại frame10/cam03, chênh trung vị chỉ -0.02 px; trên cam03 của seq02 không có frame nào vượt 6 px. Vì vậy 0 cờ đúng với cách luật đang được định nghĩa, dù có mẫu riêng cần kiểm thêm.

Một xe chạy lệch trong một frame, đặc biệt gần mép ảnh và không thấy toàn hộp, chưa đủ phân biệt lệch thời gian, ghép detection nhầm, sai vị trí box hoặc ảnh hưởng hình chiếu ở mép. Không đổi ngưỡng dựa riêng vào mẫu này và không kết luận nguyên nhân SNS/PRC/LBL khi chưa đủ bằng chứng.

## Bàn giao Trại theo đúng sáu mục

`review_quang_seq02.csv` có hai dòng, đúng sáu cột: seq | frame | track_id | cam | reason | finding. Nội dung có thể chuyển cho P3 để ghi vào sổ chính. Đây là phản hồi kiểm mẫu của P1, không phải audit_log.csv; chưa có bằng chứng tin nhắn đã được gửi tới Trại.

Sequence 02 không có cờ nên đúng/sai **cờ** là N/A; không tạo dòng cờ giả để gán checked=yes/correct=yes, và không đưa hai mẫu không cờ vào mẫu số precision của các luật. Track4 có nhận xét gần khớp, track8 cần kiểm thêm; nhận xét này không tương đương một cờ sai hoặc lỗi bỏ sót đã xác nhận.

Về ngân sách: hai track được rà trong cùng bộ (seq02, frame10, cam03), không tự tính hai ảnh mới. Màn hình kiểm tra trước đó còn hiển thị cả ba camera ở frame3 và frame10; P3 cần đối chiếu từng bộ sequence/frame/camera với sổ hiện có. Nếu cả sáu bộ đều mới thì là sáu lượt mở ảnh, không chỉ một lượt của mẫu cam03; không tự khẳng định ngân sách còn bao nhiêu khi chưa có sổ.

## Bàn giao Hương và phần còn lại

- Chốt **Hold cam03/sequence_02**, phạm vi cần làm rõ là track8/frame10, thống nhất với qc6.csv và decision.md của P4 đã merge vào main tại d133ef7. Chữ ký đồng bộ và nguyên nhân gốc chưa xác nhận.
- Điều kiện kiểm lại theo decision.md: sau khi P3 phân lượt, kiểm frame 9–11 và phép ghép detection; so track8 với xe chậm trên cùng camera, lưu ý khả năng nhìn trọn hộp. Chưa tự mở thêm ảnh.
- Các camera/track chưa được rà không được coi là sạch từ việc seq02 có 0 cờ.
- Phần kiểm hai mẫu và phản hồi T3 của P1 đã chốt. P4 đã đưa kết quả vào QC6 và decision.md; P3 tiếp nhận hai dòng sáu mục để hoàn thiện nhật ký/ngân sách. Không thay audit_log.csv hoặc qc6.csv thay người phụ trách.

## Chốt phần việc P1 · Seq01–04

Nhóm đã thống nhất xác nhận đúng 8/8 cờ theo kết quả P4. Tổng này thuộc tám cờ ở seq01/03/04; không gồm hai mẫu không cờ của seq02 và không làm thay đổi trạng thái Hold của seq02.

- Seq02 vẫn có 0 cờ; kết quả hai mẫu là track4 gần khớp, track8 cần kiểm thêm, đúng/sai **cờ** là N/A.
- Cam03 Hold với điều kiện nêu trên. Cam01 và cam05 giữ Hold/chua_kiem theo QC6; không mở rộng kết luận của mẫu cam03 sang hai camera còn lại.
- Kết quả mẫu, số đo và báo cáo cá nhân đã hoàn thiện để P2 nghiệm thu. P3 hoàn thiện sổ thật; P2 cập nhật flags_03.csv/check_report.md và quyết định thời điểm khóa tag.
- Không chỉnh ngưỡng, không tạo lock-d27 và không chạy sequence 05 trong phần việc P1 này.
