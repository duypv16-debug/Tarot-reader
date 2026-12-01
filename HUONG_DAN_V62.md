# Art of Life Tarot v6.2 — Light Seer sâu hơn

## Cập nhật
- AI Interpret bắt buộc đọc `image_description` và `core_message` từ `knowledge/cards.json`, đưa chi tiết câu chuyện/hình ảnh của từng lá chủ chốt vào diễn giải.
- Bổ sung mục **Câu chuyện hình ảnh — Ánh sáng và Bóng tối** và các liên hệ biểu tượng giữa lá, không chỉ diễn giải từ khóa.
- Phân tích cả Light và Shadow như hai khả năng, tránh coi lá ngược là xấu tuyệt đối.
- Độ dài linh hoạt theo số lá, tối đa khoảng **hai trang A4 (~1.200 từ tiếng Việt)**. Giới hạn API tăng lên 5.200 output tokens để đủ chỗ viết.
- Giữ nguyên 78 lá JSON, tùy chọn xuôi/ngược, giao diện, mật khẩu và các chức năng v6.1.

## Cách triển khai
Giải nén ZIP và thay các tệp tương ứng trong repository, sau đó deploy Vercel. Nếu chỉ muốn cập nhật tính năng diễn giải, chỉ cần thay `api/interpret.js` và `api/card-knowledge.js`. Không cần đổi `cards.json`.

## Lưu ý
Thay đổi chỉ áp dụng cho **AI Interpret**. Chế độ JavaScript Offline và phần hỏi tiếp vẫn dùng cơ chế riêng. Diễn giải dài hơn có thể tiêu tốn nhiều output tokens và thời gian hơn. Hai trang A4 là giới hạn nội dung tương đối, không phải bộ đếm trang in chính xác.
