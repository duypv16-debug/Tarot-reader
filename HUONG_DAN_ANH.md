# Art of Life Tarot 5.6 — 78 ảnh + AI Vision

## Ảnh mặc định

Ứng dụng đi kèm 78 tranh Rider–Waite–Smith (1909) của Pamela Colman Smith. Bản scan thuộc phạm vi công cộng, lấy từ [Taro’s Tarot](https://tarostarot.com/tarot-card-data#public-domain-card-images). Có thể nạp ảnh riêng bằng nút **Ảnh lá bài tùy chỉnh**.

## Chọn bộ ảnh

Dùng **Bộ ảnh lá bài** để chọn Rider–Waite–Smith hoặc Light Seer. Đổi bộ giữ các lá đã rút và phần diễn giải. Khi bật AI Vision, lượt diễn giải mới dùng ảnh của bộ đang chọn.

Rider–Waite–Smith dùng `card-images/manifest.json`. Light Seer dùng `card-images/light-seer/manifest.json` và ảnh cùng thư mục. Mỗi manifest ánh xạ chỉ số thẻ từ 0 đến 77 đến tên file ảnh theo `card-images/DANH_SACH_78_LA.csv`. Nếu bộ ảnh chưa tải được, có thể chọn bộ đó và nạp ảnh từ máy để dùng tạm trong phiên.

## Đặt ảnh vào đâu?
Đặt ảnh vào thư mục `card-images/` cùng cấp `index.html`, đặt tên **00.webp** đến **77.webp** theo `DANH_SACH_78_LA.csv`. `manifest.json` đã khai báo sẵn đủ 78 đường dẫn. Không cần sửa manifest nếu dùng đúng tên `.webp`.

Nếu dùng `.png`/`.jpg`, sửa tên file tương ứng trong `manifest.json`, ví dụ `"0": "00.png"`. File thiếu ảnh vẫn dùng biểu tượng mặc định. Nên dùng ảnh tự tạo hoặc có quyền sử dụng, tỷ lệ 2:3, dung lượng tối ưu.

## AI Vision
Chọn **AI OpenAI**, bật **AI Vision**, rút bài và nhấn Interpret. Trình duyệt tự thu nhỏ ảnh của các lá được rút, gửi qua backend cùng câu hỏi, bối cảnh và nhãn vị trí. OpenAI được yêu cầu đọc biểu tượng *nhìn thấy thực sự* rồi liên hệ bối cảnh và câu hỏi. Ở câu hỏi bổ sung, Vision đọc ảnh lá bổ sung. Không gửi cả 78 ảnh, chỉ ảnh của các lá được rút.

Tắt Vision để chỉ diễn giải tên lá. Chế độ JavaScript miễn phí không gửi ảnh và không tốn API token. Ảnh nạp trực tiếp từ máy chỉ tồn tại trong phiên trình duyệt; muốn lưu vĩnh viễn phải đưa ảnh vào `card-images/` rồi triển khai lại.

**Chi phí:** AI Vision tiêu thụ thêm token hình ảnh. Cần model hỗ trợ image input, ví dụ `gpt-4.1`. Tính năng chưa được kiểm thử end-to-end với API thật.

**Bảo mật:** Chỉ gửi ảnh đến OpenAI khi bật Vision và dùng chế độ AI; không đặt API key trong frontend. Hình ảnh nạp vào trình duyệt sẽ được thu nhỏ thành JPEG trước khi gửi.
