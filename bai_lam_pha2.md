# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 02
- **Họ tên:** Phạm Ngọc Duy
- **Lớp:** CNTT3
- **Link repository:** https://github.com/Phamduy2206/HN-KS26-CNTT3_GDWeb_H01.git
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** GEmini
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:** https://share.gemini.google/TByFidys6XNX

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file luami/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 2 / 3 thẻ mỗi hàng
- [x] Header xếp dọc dưới 768px, một hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | `img { width: 100%; height: 300px; }` | Ở mọi bề rộng màn hình (đặc biệt là 390px và 1280px), ảnh bị cố định chiều cao 300px nên bị méo, giãn hoặc bẹt, mất tỷ lệ khung hình gốc. | Thay bằng `max-width: 100%; height: auto; display: block;` để ảnh tự co giãn đúng tỷ lệ. |
| 2 | Thứ tự `@media (min-width: 1024px)` đặt trước `@media (min-width: 768px)` | Ở màn hình từ 1024px trở lên (ví dụ 1280px), cả hai media query đều khớp; quy tắc `min-width: 768px` viết sau sẽ ghi đè `flex-basis: 31%` thành `48%`, khiến danh sách chỉ hiện 2 thẻ/hàng thay vì 3 thẻ/hàng. | Đổi thứ tự theo đúng nguyên tắc mobile-first: đặt `@media (min-width: 768px)` trước, rồi mới đến `@media (min-width: 1024px)`. |
| 3 | `@media (min-width: 768)` | Thiếu đơn vị `px` nên cú pháp CSS không hợp lệ; trình duyệt bỏ qua toàn bộ khối lệnh này. Hậu quả là từ 768px trở lên, header vẫn xếp dọc và `.card` không nhận `flex-basis: 48%`. | Bổ sung đơn vị `px` thành `@media (min-width: 768px)`. |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1 | ~358px | Không |
| 768px | 2 | ~358px | Không |
| 1280px | 3 | ~376px | Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Số đo thực tế khớp đúng yêu cầu Mục 4.7: 1 thẻ/hàng ở 390px, 2 thẻ/hàng ở 768px, 3 thẻ/hàng ở 1280px và không bị cuộn ngang.






