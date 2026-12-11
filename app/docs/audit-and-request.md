# Đối chiếu thực tế & Lời giao mới cho màn "Phòng họp"

## 1. Đối chiếu màn hình với dữ liệu thật

Khi chạy ứng dụng và kiểm tra trực tiếp với API thật (`GET /api/rooms`, `GET /api/bookings`, `POST /api/bookings`), màn hình hiện tại bị lọt nhiều nội dung mẫu từ `docs/design/phong-hop-v2.png` / `phong-hop-v2.html`:

| STT | Điều cần kiểm | Đang thấy | Phải là | Bằng chứng |
| --- | --- | --- | --- | --- |
| 1 | Tên phòng & số lượng phòng | 6 phòng hardcode từ mockup: `Phòng Họp Sao Mai`, `Phòng Hội Thảo Titan`, `Phòng Sáng Tạo`, `Phòng Điều Hành`, `Phòng Họp Nhanh`, `Phòng Tập Huấn` | 3 phòng từ API thật: `Phòng Sen` (`id: 1`), `Phòng Trúc` (`id: 2`), `Phòng Mai` (`id: 3`) | `src/Rooms.jsx` (mảng `ROOMS`) và `GET /api/rooms` |
| 2 | Sức chứa từng phòng | Hardcode từ mockup: 6, 20, 12, 8, 4, 30 người | Lấy từ trường `capacity` của API: 6, 10, 20 người | `src/Rooms.jsx` và `GET /api/rooms` |
| 3 | Ảnh phòng họp | 6 URL ảnh ngoài `lh3.googleusercontent.com/aida-public/...` chép từ HTML mockup | Không hiển thị ảnh (API không có trường ảnh, không nằm trong phạm vi) | `src/Rooms.jsx` dòng 2–7, 17 và `GET /api/rooms` |
| 4 | Số lịch hôm nay | Hardcode `today: 3, 5, 0, 2, 1, 2` (`X lịch hôm nay`) | Không hiển thị (nội dung mẫu từ mockup, ngoài phạm vi) | `src/Rooms.jsx` dòng 2–7, 21 và `GET /api/bookings` |
| 5 | Thông tin người dùng trên header | Hardcode `Nguyễn Minh Anh · Quản lý vận hành` kèm ảnh đại diện từ mockup | Không hiển thị hộp user giả (app chưa có đăng nhập; dữ liệu thật dùng `owner: "Nam"`) | `src/main.jsx` dòng 50–53, `src/BookingForm.jsx`, `src/MyBookings.jsx` |
| 6 | Đặt phòng từ "Phòng Điều Hành" (`id: 4`) | Bấm "Đặt phòng này" truyền `roomId: 4` vào form; khi bấm "Đặt phòng" thì server crash với `ERR_SQLITE_ERROR: FOREIGN KEY constraint failed` | Chỉ hiển thị phòng thật từ API (`id` 1, 2, 3); bấm đặt ở phòng nào thì form chọn sẵn đúng phòng đó và đặt thành công | `POST /api/bookings` với `roomId: "4"` gây crash tại `server/index.js:50` |

## 2. Lời giao mới (đủ 4 ý + liệt kê phần không dựng)

```text
Sửa lại màn "Phòng họp" (`src/Rooms.jsx`, tích hợp trong `src/main.jsx` và `src/styles.css`).

1. Màn và tài liệu:
- Màn cần dựng: màn "Phòng họp".
- Tài liệu tham khảo giao diện: `docs/design/phong-hop-v2.png` và `docs/design/phong-hop-v2.html` (chỉ tham khảo bố cục lưới thẻ phòng, màu sắc và phong cách nút).

2. Phạm vi:
- Phần cần dựng:
  - Danh sách phòng họp hiển thị tên phòng và sức chứa (`Sức chứa: <capacity> người`).
  - Nút "Đặt phòng này" trên mỗi thẻ phòng; bấm vào phòng nào thì chuyển sang màn đặt phòng với phòng đó được chọn sẵn trong form (`BookingForm`).
  - Trạng thái đang tải, báo lỗi nếu gọi API thất bại, và trạng thái rỗng nếu chưa có phòng.
- Phần KHÔNG dựng (xóa bỏ nếu đã lọt vào code):
  - Dữ liệu phòng mẫu hardcode từ mockup (6 phòng giả).
  - Ảnh minh họa phòng họp (`room-image` và các URL ảnh từ mockup).
  - Dòng số lịch hôm nay (`X lịch hôm nay`).
  - Hộp thông tin người dùng trên header (`Nguyễn Minh Anh · Quản lý vận hành` và ảnh đại diện).
  - Tab `Tổng quan` hay các mục điều hướng không có trong ứng dụng hiện tại.

3. Nguồn dữ liệu:
- Lấy danh sách phòng trực tiếp từ API thật `GET /api/rooms` (trả về mảng `{id, name, capacity}`).
- Không hardcode danh sách phòng hay bất kỳ thông tin phòng nào trong mã nguồn.

4. Quy tắc khi có mâu thuẫn:
- API thật (`GET /api/rooms`) và quy tắc nghiệp vụ là nguồn đúng.
- Mockup trong `docs/design/` không phải danh sách tính năng và không phải nguồn dữ liệu.

5. Kiểm tra trước khi báo xong:
- Liệt kê rõ các phần trong mockup đã KHÔNG dựng.
- Chạy `npm run build` và thử đặt phòng lần lượt từ từng phòng thật trả về bởi `GET /api/rooms`.
```
