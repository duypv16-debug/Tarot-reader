# Art of Life Tarot v6.1

## Thay đổi
- `knowledge/cards.json`: toàn bộ 78 lá lấy từ Excel, đủ sáu trường biên soạn.
- Tùy chọn **Chiều lá bài**: ngẫu nhiên cả hai / chỉ xuôi / chỉ ngược. Áp dụng khi rút bài chính và lá bổ sung.
- Mô tả ngắn khi lật lá bài lấy trực tiếp từ `light_insight` hoặc `shadow_insight` trong JSON.
- Diễn giải offline dùng nội dung của JSON thay vì các câu mô tả cố định trong JavaScript.
- API AI tiếp tục đọc `knowledge/cards.json` từ server, dùng nguyên văn sáu trường.

## Triển khai
Giải nén ZIP, tải toàn bộ nội dung thư mục lên repository/Vercel như bản v6.0. Không xóa thư mục `knowledge/`.

## Lưu ý
Không cần API cho mô tả ngắn và diễn giải offline. Mở app qua Vercel hoặc local server (không dùng `file://` vì `fetch` JSON có thể bị chặn).
