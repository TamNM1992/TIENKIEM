# TIENKIEM

Nguồn chính: TIENKIEM_GameState.json trên nhánh main.

Rules/ lưu tài liệu thiết kế gốc; ActiveMechanics.json trích từ checkpoint hiện tại. Tài liệu cũ có thể thuộc nhánh trò chơi khác; không áp dụng hồi tố hoặc tự giải quyết xung đột.

Story/Events.json là lịch sử sự kiện có trong checkpoint, không phải bản chép toàn bộ hội thoại. Từ lượt tiếp theo, lưu thêm diễn biến thực tế vào Story/ theo ngày trong game, đồng thời cập nhật Game State. Khi có quy tắc mới được người chơi chốt, cập nhật Rules/ và Game State tương ứng.

Mỗi lượt: đọc trạng thái và quy tắc liên quan, xử lý, lưu diễn biến và trạng thái, kiểm tra lại commit. Nếu lỗi lưu, thông báo và không tiếp tục từ checkpoint chưa xác minh.

Checkpoint khởi tạo: cuối 35/11/48. Không tự phục hồi diễn biến sau mốc này nếu chưa có dữ liệu xác thực.
