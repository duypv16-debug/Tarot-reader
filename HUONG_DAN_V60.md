# Art of Life Tarot v6.0 — Knowledge Base 6 trường

Excel là bản biên soạn. Website không đọc Excel trực tiếp. Khi hoàn thiện, gửi lại file Excel để chuyển thành `knowledge/cards.json`.

Mỗi lá có các trường:
1. `main_theme`: Câu chủ đề chính
2. `light_insight`: Tiên kiến ánh sáng (nghĩa xuôi)
3. `shadow_insight`: Tiên kiến bóng tối (nghĩa ngược)
4. `image_description`: Mô tả hình ảnh lá bài
5. `core_message`: Thông điệp của lá bài
6. `guiding_question`: Câu hỏi dẫn dắt

File JSON có sẵn 78 lá. `main_theme` của Major Arcana, `image_description` và `core_message` ban đầu để trống; các trường còn lại lấy từ kiến thức v5.9 để có thể dùng ngay. Bạn được quyền sửa tất cả sáu trường trong Excel.

## Thay đổi code
`api/card-knowledge.js` chỉ gửi 6 trường nói trên cho AI, cho cả Interpret và Follow-up. Những trường v5.9 cũ còn được giữ trong JSON để tương thích, nhưng không được gửi trực tiếp khi đã có giá trị tương ứng ở trường mới.

## Triển khai
1. Giải nén ZIP và cập nhật project trên Vercel, giữ nguyên cấu hình biến môi trường.
2. Sau khi biên soạn xong, thay `knowledge/cards.json` được chuyển đổi từ Excel rồi redeploy.
3. Không cần sửa API mỗi lần cập nhật nội dung 6 trường.

Lưu ý: chưa thử nghiệm live API trên Vercel. Mỗi lần Interpret chỉ gửi hồ sơ của các lá được rút, không gửi cả 78 lá.
