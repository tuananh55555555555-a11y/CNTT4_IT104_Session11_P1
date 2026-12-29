## P1. Đoán rồi đo: thẻ viewport và sáu ảnh của bảo tàng hóa thạch

- Mức: Phân tích (nâng cao, tùy chọn)
- Mức AI: AI-0
- Kiến thức: thẻ viewport, bề rộng bố cục trên điện thoại, các cách viết quy tắc ảnh (Lesson 01)

**Bối cảnh.** Bảo tàng hóa thạch Đá Cổ thử ba trang giống hệt nhau, chỉ khác thẻ viewport: trang A không có thẻ, trang B có dòng chuẩn, trang C ghi `width=640`. Mỗi trang có sáu tủ A đến F, mỗi tủ một ảnh với một quy tắc khác nhau trong `css/style.css`.

**Yêu cầu.** Đọc ba trang và `css/style.css`, chưa mở trình duyệt:

1. Dự đoán bề rộng phần tử `html` của trang A, B, C ở chế độ thiết bị 390 px.
2. Dự đoán rộng x cao của sáu ảnh trên trang B ở 390 px và 1280 px; trang B có cuộn ngang ở 390 px không.
3. Đo bằng chế độ thiết bị (rê chuột lên phần tử trong Elements); đánh dấu dự đoán sai và giải thích.
4. Vì sao ảnh tủ B méo ở 390 px còn ảnh tủ C thì không? Ảnh tủ D ở 1280 px rộng hơn cỡ gốc 400 px: có ổn không, sửa thế nào?

Tệp phát: `P1.zip` (link sẽ gắn trên LMS).

**Đầu vào.** `trang-a.html`, `trang-b.html`, `trang-c.html`, `css/style.css`, `images/`.

**Đầu ra.** `tra_loi.md` gồm bảng (dòng đầu là mẫu, đã đo) và câu trả lời ý 4.

| Phần cần đoán | Dự đoán | Đo được | Đúng/Sai |
|---|---|---|---|
| Trang B, ảnh tủ C ở 390 px | 358 x 119.3 (rộng bằng vùng nội dung, cao một phần ba) | 358 x 119.33 | Đúng |
| Trang A, B, C; các ảnh còn lại | ... | ... | ... |
