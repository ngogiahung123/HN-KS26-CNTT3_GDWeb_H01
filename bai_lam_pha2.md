# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 03
- **Họ tên:** Ngô Gia Hưng
- **Lớp:** CNTT3
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Gemini
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:** https://share.gemini.google/GNQpHJhFIXNH
## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file meomap/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 1 / 2 thẻ mỗi hàng
- [x] .hero xếp dọc dưới 768px, cùng hàng từ 768px
- [x] Thẻ dọc dưới 768px, nằm ngang từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | Dòng 328–332 và 390–392: dùng selector .cards thay vì .card-list | Ở 1024px trở lên (ví dụ 1280px), khung chứa thẻ không nhận display: flex; flex-wrap: wrap; nên 4 thẻ vẫn xếp dọc 1 thẻ/hàng thay vì 2 thẻ/hàng, dù .card đã đặt flex-basis: 48% ở dòng 395.| Đổi .cards thành .card-list ở cả dòng 328 và 390.|
| 2 | Dòng 342–346, 377–380, 398–401: dùng selector .card img, .card .thumb thay vì .card-img| Dưới 768px (390px), khối .card-img vẫn giữ flex: 0 0 40%; từ phần "Có sẵn" nên ảnh không rộng hết 100% bề rộng thẻ. Từ 768px trở lên (768px, 1280px), rule .card img { width: 38%/40%; } lại thu nhỏ thẻ <img> bên trong khung .card-img vốn đã rộng 40%, làm ảnh bị bóp nhỏ 2 lần (chỉ còn khoảng 15–16% thẻ).| Đổi thành .card-img: ở gốc (< 768px) đặt flex: 0 0 auto; width: 100%;; ở @media (min-width: 768px) trả về flex: 0 0 40%; width: auto;.|
| 3 | Dòng 323–325 và 367–369: dùng selector .hero img thay vì .hero-img| Không khớp trực tiếp với class .hero-img dùng xuyên suốt ở Mục 4.6 (dòng 128) và phần "Có sẵn" (dòng 182), dẫn đến ảnh hero không được kiểm soát đúng width: 100% dưới 768px và width: 45% từ 768px trở lên (hoặc bị thu nhỏ sai nếu có thẻ bọc).| Đổi .hero img thành .hero-img ở cả dòng 323 và 367.|

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1| 351px| Không|
| 768px | 1| 691.2px| Không|
| 1280px | 1| 1140px| Không|

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

(Viết 1-2 câu – xoá dòng này)
