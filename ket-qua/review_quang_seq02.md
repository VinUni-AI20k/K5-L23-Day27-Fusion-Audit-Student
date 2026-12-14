# Kết quả kiểm mẫu T3 · P1 Quang · sequence 02

Nguồn: ảnh CVAT task #60/job #60 do Quang gửi trong cuộc trao đổi, tại frame10/cam03; đối chiếu DETAILS trên cùng frame để xác nhận thuộc tính track_id=4 và track_id=8. Trợ lý xem lại đúng ảnh đã được người dùng mở, không chuyển sang frame/camera mới. Không commit ảnh chụp dữ liệu.

## Hai mẫu được kiểm

| Mẫu | Nhận xét từ ảnh | Số đo bổ sung từ script | Kết luận giới hạn ở mẫu |
| --- | --- | --- | --- |
| Track4, xe chậm/đỗ, cam03 frame10 | Hình chiếu và vật thể mô phỏng gần khớp; không thấy lệch lớn rõ ràng | Residual tâm 1.55 px; 388 điểm LiDAR trong box sau lọc mặt đường | Chưa thấy bất thường rõ; không suy thành Release cả camera/sequence |
| Track8, xe chạy, cam03 frame10 | Hộp lớn ở tiền cảnh bị cắt bởi mép dưới ảnh, có lệch giữa các đường biên; không thấy trọn hộp trên ảnh | Residual tâm 18.72 px; 365 điểm LiDAR trong box sau lọc mặt đường | Giữ nghi vấn, đề xuất Hold cam03/track8/frame10 để kiểm thêm; chưa gán nguyên nhân |

Số 1.55/18.72 px không phải phép đo bằng mắt trên screenshot đã co giãn. Ảnh gốc theo calibration là 1920×1020. Box chiếu của track8 có y_max=1416.06 px, ngoài chiều cao ảnh; không thể kiểm đầy đủ toàn hộp chỉ từ phần hiển thị. Số điểm hỗ trợ cũng do script tính, không phải đếm bằng mắt.

Track4 DETAILS: l=4.21 m, w=1.92 m, h=1.56 m, track_id=4. Track8 DETAILS: l=4.51 m, w=1.78 m, h=1.47 m, track_id=8. Các kích thước này phù hợp bảng health và khoảng kích thước đã chốt.

## Vì sao không tự gọi đây là lỗi đồng bộ

Số 18.72 px là residual riêng track8 với detection 2D gần nhất. Luật moving_only dùng chênh trung vị của cả nhóm chạy và nhóm chậm trên cùng camera/frame, rồi yêu cầu ít nhất ba frame liên tiếp >6 px. Tại frame10/cam03, chênh trung vị chỉ -0.02 px; trên cam03 của seq02 không có frame nào vượt 6 px. Vì vậy 0 cờ đúng với cách luật đang được định nghĩa, dù có mẫu riêng cần kiểm thêm.

Một xe chạy lệch trong một frame, đặc biệt gần mép ảnh và không thấy toàn hộp, chưa đủ phân biệt lệch thời gian, ghép detection nhầm, sai vị trí box hoặc ảnh hưởng hình chiếu ở mép. Không đổi ngưỡng dựa riêng vào mẫu này và không kết luận nguyên nhân SNS/PRC/LBL khi chưa đủ bằng chứng.

## Bàn giao Trại theo đúng sáu mục

`review_quang_seq02.csv` có hai dòng, đúng sáu cột: seq | frame | track_id | cam | reason | finding. Nội dung có thể chuyển cho P3 để ghi vào sổ chính. Đây là phản hồi kiểm mẫu của P1, không phải audit_log.csv; chưa có bằng chứng tin nhắn đã được gửi tới Trại.

Sequence 02 không có cờ nên đúng/sai **cờ** là N/A; không tạo dòng cờ giả để gán checked=yes/correct=yes, và không đưa hai mẫu không cờ vào mẫu số precision của các luật. Track4 có nhận xét gần khớp, track8 cần kiểm thêm; nhận xét này không tương đương một cờ sai hoặc lỗi bỏ sót đã xác nhận.

Về ngân sách: hai track được rà trong cùng bộ (seq02, frame10, cam03), không tự tính hai ảnh mới. Ảnh người dùng gửi trước đó còn hiển thị cả ba camera ở frame3 và frame10; P3 cần đối chiếu từng bộ sequence/frame/camera với sổ hiện có. Nếu cả sáu bộ đều mới thì là sáu lượt mở ảnh, không chỉ một lượt của mẫu cam03; không tự khẳng định ngân sách còn bao nhiêu khi chưa có sổ.

## Bàn giao Hương và phần còn lại

- Đề xuất giữ **Hold cam03/sequence_02**, phạm vi cần làm rõ là track8/frame10. Chữ ký đồng bộ và nguyên nhân gốc chưa xác nhận.
- Điều kiện kiểm lại: sau khi P3 phân lượt, đối chiếu track8 với xe chậm trên cùng camera tại frame kề phù hợp, kiểm ghép detection và khả năng nhìn trọn hộp; cần chuỗi thời gian trước khi gán calibration/sync. Chưa tự mở thêm ảnh.
- Các camera/track chưa được rà không được coi là sạch từ việc seq02 có 0 cờ.
- Phần kiểm hai mẫu và soạn phản hồi T3 của P1 đã có hồ sơ. P3 cần nghiệm thu nhật ký/ngân sách; Hương quyết định QC dựa trên chứng cứ được xác nhận. Không thay audit_log.csv hoặc qc6.csv thay người phụ trách.

AI hỗ trợ xem ảnh do Quang gửi theo yêu cầu, kiểm thuộc tính trên giao diện và tổng hợp số đo/script. Nhóm cần ghi nhận cách sử dụng AI này khi nộp và Quang kiểm lại nhận xét trước nghiệm thu; không trình bày đây là kết quả quan sát độc lập do Trại hoặc Hương đã xác nhận.
