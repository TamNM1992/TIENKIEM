# Phạm vi áp dụng riêng của nhánh apocalypse

Campaign hoạt động: apocalypse-restart-2026-12-16. Mọi tham chiếu Git main trong quy tắc vận hành bên dưới hoặc runtime NPC phải đọc trên nhánh apocalypse cho phiên này; không tải checkpoint main. Các chỉ dẫn lịch sử về lịch tu tiên, môn phái, địa lý cũ, nhân vật và diễn biến cũ không phải canon mới. Danh mục hoạt động: Characters/index.json, Story/Events.json, Story/apocalypse-restart-2026-12-16/, TIENKIEM_GameState.json. Giữ công thức hệ thống còn áp dụng; Rules/ApocalypseSetup.json ưu tiên thiết lập tận thế. NPC chỉ có dữ liệu quan sát của phiên mới; không sử dụng hồ sơ tính cách cũ; khởi tạo hồ sơ mới theo runtime trước khi phát sinh hành động mới. Đoạn mở đầu do người chơi cung cấp là canon nhập trực tiếp, không phải NPC do hệ thống mô phỏng. Không tự quyết định hành động/lời nói/nội tâm Ma Long từ checkpoint mới. Luôn ghi và xác minh sau phân xử.

---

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

## Kiểm định NPC bắt buộc — không đi tắt (11/12/2026)

- Mỗi lượt có NPC hành động, phát ngôn, im lặng có chủ ý, kể cả NPC vô danh, ngoài màn hình, chiến đấu hoặc tua nhanh, phải đọc mới `Rules/NPC_Personality_Runtime.json` và `Rules/NPC_Personality_Profiles.json` từ Git main cùng GameState, AddressingCanon và lịch sử liên quan. Hồ sơ tính cách nằm trong Rules, không chỉ trong Characters.
- Thực hiện đủ 7 bước theo đúng thứ tự trong `mandatory_gate.steps` của runtime v1.1 hoặc bản mới hơn; áp dụng cho từng NPC. Không dùng trí nhớ thay cho truy xuất, không bỏ bước vì lời thoại ngắn, không suy diễn theo ý người chơi. NPC tự quyết theo nhận thức, mục tiêu, tính cách và quan hệ của mình; giữ bí mật nội tâm, không điều khiển Ma Long.
- Nếu thiếu hồ sơ, khởi tạo và lưu theo quy tắc runtime trước khi dùng; không bịa lịch sử. Nếu bất kỳ bước nào không hoàn thành, dừng ở trạng thái xác minh cuối cùng và báo đúng trở ngại. Lưu diễn biến, trạng thái thay đổi và đọc lại xác minh trước khi hiển thị phân cảnh mới. Không giả định ghi Git thành công.

## Phi hành và địa hình tu tiên (11/12/2026)

- Bắt buộc đọc `Rules/FlightAndTerrainCanon.json` trước khi phân định hành trình/chướng ngại địa hình. Tu sĩ từ Trúc Cơ có thể phi hành; linh mã dùng thường xuyên để tiết kiệm sức, không phải vì tu sĩ không bay được. Không áp đặt hạn chế kiếm hiệp phàm tục.
- Đánh giá cảnh giới, khả năng phi hành, trang bị, vật cưỡi và thành viên yếu hơn trước khi quyết định địa hình có thực sự cản trở. Chướng ngại thông thường nếu vượt được theo lệnh di chuyển hiện tại thì tự xử lý; không buộc dừng hỏi. NPC phải áp dụng đủ kiểm định 7 bước; không bịa chi phí phi hành, khả năng mang tải hoặc cấm không.

## Quy mô địa lý và hành trình (11/12/2026)

- Đọc `Rules/GeographyScaleCanon.json` trước mọi hành trình liên vùng. Tinh cầu chu vi 4 tỷ km; Thiên Nam là vùng nhỏ trên đại lục nhưng quy mô tuyệt đối rất lớn. Không dùng khoảng cách kiểu võ hiệp/Địa Cầu để rút ngắn hành trình. Cố định địa điểm, tuyến, cự ly và điều kiện môi trường trên Git khi khởi tạo; biên độ mới là tham chiếu thiết kế, không phải tất cả đã được người chơi chốt.
- Tính thời gian theo cự ly, tốc độ thực của đoàn, địa hình, nghỉ và phương tiện; phân biệt đường vòng cục bộ với đích liên vùng. Mô phỏng độc lập các sự kiện trên đường, quyết toán từng tháng khi vượt mốc. Không tự đưa đoàn đến đích, nhập tông hoặc đổi mục tiêu. Đính chính hiện tại: tìm nơi yên tĩnh gần Chung Nam Sơn để tu luyện, không có kế hoạch lên Toàn Chân giáo; xem checkpoint sửa địa lý.

## Bản đồ tọa độ cố định — nguồn phân định hành trình

- Trước mọi hành trình, đọc `Maps/WorldMap.json` (nguồn tọa độ duy nhất), `Rules/GeographyScaleCanon.json`, `Rules/FlightAndTerrainCanon.json`, checkpoint hiện tại và phương tiện thực tế. `Maps/WorldMap.svg` và `Maps/ThienNam.svg` là sơ đồ dựng từ dữ liệu. Không dùng thước tỷ lệ ảnh minh họa PNG.
- Tính khoảng cách liên vùng từ tọa độ kinh/vĩ độ theo cung tròn lớn với bán kính C/(2π); trong Thiên Nam dùng tọa độ km. Cự ly hành trình là tổng đoạn tuyến thực tế đã xác lập, không mặc định đường chim bay. Các tuyến chưa có dữ liệu phải được khởi tạo và ghi Git trước khi di chuyển; không thay đổi tọa độ để phù hợp tiến độ cốt truyện.
- Ghim các địa điểm/thế lực mới bằng ID cố định; ghi nguồn, phạm vi và đường kết nối khi xác lập. Không coi điểm trụ sở là ranh giới thế lực hoặc thông tin mặc định người chơi biết. Chỉ thay đổi tọa độ theo đính chính rõ ràng. Theo dõi tiến độ km và thời gian thực, các mốc quyết toán vẫn bắt buộc. Vị trí ngày 27/07 năm 61 và tuyến Chung Nam Sơn đã có trong WorldMap.json.
