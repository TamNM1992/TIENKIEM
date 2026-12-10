# TIENKIEM — Quy tắc vận hành bắt buộc

## Tự động quyết toán cuối tháng (người chơi xác nhận 09/12/2026)

- Khi timeline kết thúc ngày 35 của bất kỳ tháng nào, phải tự động quyết toán trước khi chuyển sang tháng kế tiếp, kể cả khi tua nhanh nhiều tháng. Không chờ người chơi nhắc hoặc xác nhận.
- Đọc GameState và checkpoint mới nhất trên Git; áp dụng công thức, lịch trình và xác suất đã chốt. Tính hấp thu/tiêu hao Linh, xung kích, đột phá, luyện thể, chỉ số, độ thuần thục võ kỹ, luyện đan, sản lượng, nguyên liệu, tồn kho, thu chi, công nợ, linh thạch và các nghĩa vụ định kỳ.
- Giữ nguyên kết quả đã xác lập; không reroll, không tính trùng, không tự đặt công thức mới. Kiểm tra đối chiếu số dư và tính nhất quán.
- Lưu checkpoint quyết toán vào Story/ và cập nhật TIENKIEM_GameState.json trên main; xác minh ghi thành công trước khi coi tháng đã quyết toán. Nếu ghi lỗi, báo rõ; không giả định đã lưu.
- Không tự hiển thị bảng chỉ số nếu người chơi không yêu cầu. Quyết toán là tác vụ mặc định của mỗi lượt vượt mốc cuối tháng, không phải tác vụ hẹn giờ ngoài cuộc chơi.
- Tại thời điểm xác nhận: checkpoint đã lưu là 35/3 năm 51; diễn biến hội thoại đã tới 14/5 năm 51. Tháng 4 chưa quyết toán; phải xử lý tồn đọng trước khi tiếp tục mô phỏng, bảo toàn các sự kiện đã diễn ra.

## Diễn biến liên tục theo sự kiện (người chơi xác nhận 09/12/2026)

- Khi người chơi tiếp tục tu luyện hoặc duy trì lịch trình, mô phỏng liên tục qua nhiều ngày, tháng hoặc năm đến sự kiện thực sự cần người chơi quyết định hoặc phân định. Không dừng mặc định ở cuối tháng, không tạo lời hỏi NPC chỉ để kết thúc lượt.
- Diễn giải các diễn biến đáng chú ý, biến động thế giới, quan hệ và tiến độ tu luyện theo trình tự thời gian; sự kiện không cần quyết định của Ma Long tự diễn biến. Không tự quyết định lời nói/hành động có hệ quả của Ma Long.
- Quyết toán và lưu Git từng tháng vẫn bắt buộc khi timeline vượt ngày 35. Tách mốc kế toán khỏi mốc dừng kể chuyện; ghi nhận tiến độ dở tháng khi cần phân định, tránh tính trùng.
- Trước khi đưa NPC vào phân cảnh, kiểm tra trạng thái sống/chết/mất tích, vị trí, lịch sử và quan hệ từ GameState và Story. Không tự cho NPC mất tích trở lại vô căn cứ. Chu Bình vẫn mất tích; cảnh tới thăm ngày 35/5 năm 52 bị hủy, giữ nguyên số liệu tháng 5.

## Tăng trưởng Ma Long — kiểm định bắt buộc (10/12/2026)

- Nguồn canon duy nhất cho cách áp dụng tăng trưởng: `Rules/MaLongGrowthCanon.json`. Đọc trước mọi lần đột phá; quy tắc này ưu tiên hơn mọi tỷ lệ thể chất trực tiếp trong tệp lịch sử.
- Luôn lấy trần biên độ chính thức; G thực = Gmax × (1 + bổ sung thể chất), riêng Công nhân thêm 0,1. Tốc/Liên tính trên điểm; Trí cố định. Không suy diễn biên độ hoặc dùng hệ số nhân toàn chỉ số làm tỷ lệ tăng trưởng.
- Bắt buộc tính bằng chương trình, kiểm tra test vectors và lập audit từng chỉ số từ snapshot gốc. Thiếu dữ liệu hoặc có xung đột thì không chốt bảng mới; không reroll kết quả đột phá đã xác nhận. Ghi Git và đọc lại xác minh trước khi tiếp diễn.
