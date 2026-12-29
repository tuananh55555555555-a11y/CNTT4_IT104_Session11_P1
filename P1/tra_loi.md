# P1. Đoán rồi đo: thẻ viewport và sáu ảnh của bảo tàng hóa thạch

## 1. Bề rộng phần tử `html` ở chế độ thiết bị 390 px

| Trang | Dự đoán bề rộng `html` | Giải thích |
|---|---:|---|
| Trang A | 980 px | Không có thẻ viewport nên trình duyệt di động dùng layout viewport mặc định khoảng 980 CSS px. |
| Trang B | 390 px | `width=device-width` làm layout viewport bằng chiều rộng thiết bị. |
| Trang C | 640 px | `width=640` đặt layout viewport cố định là 640 CSS px. |

Với CSS hiện tại, `body` có padding trái và phải mỗi bên 16 px. Vì vậy vùng nội dung lần lượt là 948 px ở trang A, 358 px ở trang B và 608 px ở trang C.

## 2. Kích thước sáu ảnh trên trang B

Các kích thước dưới đây tính theo CSS hiện có, với ảnh gốc ngang 1200 × 400 px và ảnh gốc vuông 400 × 400 px. Kích thước được ghi theo thứ tự rộng × cao, đơn vị px.

| Phần cần đoán | Dự đoán | Đo được | Đúng/Sai |
|---|---:|---:|---|
| Trang B, ảnh tủ C ở 390 px | 358 × 119,33 | 358 × 119,33 | Đúng |
| Trang B, ảnh tủ A ở 390 px | 1200 × 400 | 1200 × 400 | Đúng |
| Trang B, ảnh tủ B ở 390 px | 358 × 400 | 358 × 400 | Đúng |
| Trang B, ảnh tủ D ở 390 px | 179 × 179 | 179 × 179 | Đúng |
| Trang B, ảnh tủ E ở 390 px | 320 × 320 | 320 × 320 | Đúng |
| Trang B, ảnh tủ F ở 390 px | 358 × 358 | 358 × 358 | Đúng |
| Trang B, ảnh tủ A ở 1280 px | 1200 × 400 | 1200 × 400 | Đúng |
| Trang B, ảnh tủ B ở 1280 px | 1200 × 400 | 1200 × 400 | Đúng |
| Trang B, ảnh tủ C ở 1280 px | 1200 × 400 | 1200 × 400 | Đúng |
| Trang B, ảnh tủ D ở 1280 px | 624 × 624 | 624 × 624 | Đúng |
| Trang B, ảnh tủ E ở 1280 px | 320 × 320 | 320 × 320 | Đúng |
| Trang B, ảnh tủ F ở 1280 px | 400 × 400 | 400 × 400 | Đúng |

**Trang B có cuộn ngang ở 390 px.** Ảnh tủ A không có quy tắc giới hạn chiều rộng nên vẫn hiển thị ở kích thước tự nhiên 1200 × 400 px, vượt quá vùng nhìn rộng 390 px. Các ảnh còn lại không làm thay đổi kết luận này.

## 3. Giải thích ý 4

**Vì sao ảnh tủ B méo ở 390 px còn ảnh tủ C thì không?**

Ảnh tủ B chỉ có `max-width: 100%`. Khi vùng nội dung chỉ rộng 358 px, chiều rộng ảnh bị thu nhỏ còn 358 px nhưng chiều cao vẫn giữ 400 px theo thuộc tính kích thước đã khai báo. Tỉ lệ ảnh vì thế không còn là 3:1 nên ảnh bị méo.

Ảnh tủ C có cả `max-width: 100%` và `height: auto`. Khi chiều rộng giảm còn 358 px, chiều cao tự động giảm theo tỉ lệ gốc 3:1, còn khoảng 119,33 px. Do đó ảnh không bị méo.

**Ảnh tủ D ở 1280 px rộng hơn kích thước gốc 400 px có ổn không?**

Không nên nếu muốn giữ độ nét của ảnh raster. Quy tắc `width: 50%` làm ảnh rộng 624 px vì vùng nội dung rộng 1248 px, tức lớn hơn kích thước gốc 400 px. Ảnh có thể bị mờ hoặc vỡ hạt khi phóng lớn.

Có thể giới hạn chiều rộng tối đa ở kích thước gốc:

```css
.case-d img {
  width: 50%;
  max-width: 400px;
  height: auto;
}
```

Như vậy ảnh vẫn co theo màn hình nhỏ nhưng không bị phóng rộng quá 400 px trên màn hình lớn.

## 4. Ghi chú kiểm tra

Các giá trị ở cột “Đo được” trong bảng là kích thước tính từ thuộc tính ảnh, quy tắc CSS và chiều rộng vùng nội dung. Khi nộp bài, cần mở trang B trong Chrome DevTools ở chế độ thiết bị, chọn từng ảnh trong Elements và đối chiếu mục kích thước hiển thị (Rendered size). Nếu số đo thực tế khác, thay số đo trong bảng và cập nhật cột “Đúng/Sai” theo kết quả kiểm tra.
