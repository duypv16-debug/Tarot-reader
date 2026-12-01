# Art of Life Tarot

Ứng dụng Tarot 78 lá, giao diện HTML/CSS/JS và backend Vercel Function gọi OpenAI Responses API.

Chọn **Destiny (13 lá)** trong mục **Kiểu trải bài** để dùng bộ vị trí mặc định về mối quan hệ. Bạn có thể chỉnh tên từng vị trí trước hoặc sau khi rút.

## Chạy trên máy tính

1. Cài Node.js 20+ và Vercel CLI: `npm install -g vercel`.
2. Clone repository và mở terminal tại thư mục chứa `index.html`.
3. Sao chép `.env.example` thành `.env.local`, điền `OPENAI_API_KEY` và `TAROT_ACCESS_PASSWORD` (mật khẩu dài, khó đoán). Không gửi file này cho ai.
4. Chạy `vercel dev` (lần đầu sẽ yêu cầu đăng nhập Vercel và liên kết project).
5. Mở URL localhost mà terminal hiển thị. Nhập mật khẩu đã cấu hình để dùng AI Interpret.

## Triển khai Vercel

1. Giữ `.env.local` trên máy. Vercel dùng các biến môi trường được cấu hình trong phần cài đặt dự án.
2. Trên Vercel: Add New > Project > Import repository; chọn Other nếu cần, root là thư mục chứa `index.html`, không cần build command.
3. Trong Project Settings > Environment Variables thêm `OPENAI_API_KEY`, `TAROT_ACCESS_PASSWORD`, và tùy chọn `OPENAI_MODEL` (mặc định `gpt-4.1-mini`).
4. Deploy/redeploy để biến môi trường có hiệu lực.
5. Bật Vercel Deployment Protection / authentication cho Production nếu gói hỗ trợ; mật khẩu API trong app là một lớp kiểm tra, không phải bảo vệ toàn bộ website. Không chia sẻ URL/mật khẩu.
6. Thiết lập giới hạn ngân sách OpenAI API và giám sát sử dụng. Mỗi lần Interpret có thể phát sinh phí.

## Lưu ý

- API key chỉ tồn tại ở backend; không đặt API key trong HTML hoặc biến `VITE_` / `NEXT_PUBLIC_`.
- Mật khẩu được gửi qua HTTPS khi triển khai; trên máy dùng localhost. Không lưu mật khẩu trong localStorage.
- Đây là bản cá nhân tối giản, chưa có rate limiting phân tán, tài khoản người dùng, database, hay triển khai tự động.
- Nếu chưa chạy server, có thể mở HTML để rút bài nhưng AI Interpret sẽ không hoạt động.
- Hình lá bài vẫn là hình minh họa tạm; phần diễn giải là nội dung sáng tạo, không sao chép sách Light Seer's Tarot.


## Phiên bản 5.1 — Hai phong cách diễn giải

Trong giao diện, chọn **Light Seer** hoặc **Shadowscapes** trước khi bấm AI Interpret. Lựa chọn được gửi lên API và quyết định hướng diễn giải. Đây là nội dung mới dựa trên chủ đề và phương pháp, không sao chép sách hướng dẫn. Cập nhật mã nguồn trên Vercel bằng cách triển khai lại toàn bộ thư mục. Giữ nguyên các biến môi trường hiện có.

## v5.2 — Font dễ đọc & hỏi tiếp bằng một lá
- Nội dung và các nút chuyển sang Arial/Segoe UI, giữ font trang trí cho tiêu đề.
- Sau khi AI Interpret thành công, phần **Hỏi tiếp — rút một lá bổ sung** hiện ra. Nhập câu hỏi, bấm rút lá; AI dùng diễn giải chính, trải bài gốc và câu hỏi mới để trả lời.
- Lá bổ sung không thay đổi trải bài gốc; các lần hỏi tiếp tránh rút lại lá đã dùng. Giới hạn 10 câu hỏi bổ sung mỗi trải bài. Mỗi lần hỏi gọi API riêng, có tính phí token.
- Upload toàn bộ dự án v5.2 lên Vercel (bao gồm `api/followup.js`); chỉ redeploy mã cũ không đủ.


## v5.3: Chế độ miễn phí JavaScript
- Chọn “Miễn phí — JavaScript trên trình duyệt” để diễn giải không cần mật khẩu và không gọi API. Đây là JavaScript chạy trên trình duyệt (không phải Java).
- Có thể rút lá hỏi tiếp miễn phí; phần diễn giải dựa trên quy tắc/ý nghĩa cài sẵn nên không linh hoạt như AI.
- Chọn “AI OpenAI” để sử dụng backend API và mật khẩu như bản 5.2.
- Đổi chế độ sẽ xóa phần diễn giải/hỏi tiếp cũ, nhưng không đổi trải bài đã rút.

## v5.5 — Ảnh tùy chỉnh
Xem `HUONG_DAN_ANH.md` và `card-images/DANH_SACH_78_LA.csv`. Hỗ trợ chọn ảnh tạm thời từ trình duyệt hoặc thêm ảnh cố định vào `card-images/manifest.json`.


## v5.6: AI Vision
Xem `HUONG_DAN_ANH.md` để đặt tên 78 ảnh và bật AI Vision.


## v5.8 — Card Knowledge Database
Xem `HUONG_DAN_DATABASE_V58.md`. AI lấy ghi chú Light/Shadow cho đúng lá rút từ `knowledge/cards.json` (78 lá).


## v5.9 — Knowledge Base hai trường chuyên sâu
Xem `HUONG_DAN_V59.md`. Mỗi lá có `image_description` và `core_message`; AI Interpret và Follow-up ưu tiên nội dung người biên soạn.


## v6.0
Xem `HUONG_DAN_V60.md`. AI ưu tiên 6 trường kiến thức biên soạn cho Interpret và Follow-up.
