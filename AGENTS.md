# TIENKIEM — Quy tắc vận hành bắt buộc

## Tự động quyết toán cuối tháng (người chơi xác nhận 09/12/2026)

- Khi timeline kết thúc ngày 35 của bất kỳ tháng nào, phải tự động quyết toán trước khi chuyển sang tháng kế tiếp, kể cả khi tua nhanh nhiều tháng. Không chờ người chơi nhắc hoặc xác nhận.
- Đọc GameState và checkpoint mới nhất trên Git; áp dụng công thức, lịch trình và xác suất đã chốt. Tính hấp thu/tiêu hao Linh, xung kích, đột phá, luyện thể, chỉ số, độ thuần thục võ kỹ, luyện đan, sản lượng, nguyên liệu, tồn kho, thu chi, công nợ, linh thạch và các nghĩa vụ định kỳ.
- Giữ nguyên kết quả đã xác lập; không reroll, không tính trùng, không tự đặt công thức mới. Kiểm tra đối chiếu số dư và tính nhất quán.
- Lưu checkpoint quyết toán vào Story/ và cập nhật TIENKIEM_GameState.json trên main; xác minh ghi thành công trước khi coi tháng đã quyết toán. Nếu ghi lỗi, báo rõ; không giả định đã lưu.
- Không tự hiển thị bảng chỉ số nếu người chơi không yêu cầu. Quyết toán là tác vụ mặc định của mỗi lượt vượt mốc cuối tháng, không phải tác vụ hẹn giờ ngoài cuộc chơi.
- Tại thời điểm xác nhận: checkpoint đã lưu là 35/3 năm 51; diễn biến hội thoại đã tới 14/5 năm 51. Tháng 4 chưa quyết toán; phải xử lý tồn đọng trước khi tiếp tục mô phỏng, bảo toàn các sự kiện đã diễn ra.
