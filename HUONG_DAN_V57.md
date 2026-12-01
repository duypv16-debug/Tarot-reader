# Art of Life Tarot v5.7 — Sửa lỗi AI Interpret

- Sửa lỗi `Cannot access followupHistory before initialization` bằng cách khởi tạo trạng thái trước lần gọi `prepare()`.
- Mặc định chế độ OpenAI API; JavaScript offline chỉ chạy khi chủ động chọn.
- Khi API lỗi, hiện HTTP status và nội dung lỗi; không tự chuyển sang offline.
- Kết quả hiển thị nhãn OpenAI API hoặc JavaScript Offline.
- Đặt thời gian tối đa cho cả hai endpoint API.

## Triển khai
Triển khai toàn bộ thư mục này lên Vercel, giữ `api/`, `card-images/`, `index.html`, `vercel.json`. Các biến môi trường: `OPENAI_API_KEY`, `TAROT_ACCESS_PASSWORD`, `OPENAI_MODEL` (gợi ý `gpt-4.1`). Không đưa API key vào mã nguồn.
