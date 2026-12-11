# Nhật ký giao việc

- **Bài tập:** [Cơ bản] Lời giao trống kéo cả mockup vào code (`Session 05 – Exercise 05`)
- **Lớp / Repo:** `CNTT2_AIDD_Session05_Ex05`
- **Ngày thực hiện:** 2026-12-11

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | `Dựng màn "Phòng họp" theo docs/design. Chạy build, không commit.` *(lời giao cũ có sẵn trong `app/docs/request.md`)* | Chép toàn bộ nội dung mẫu từ `docs/design/phong-hop-v2.png` / `phong-hop-v2.html` vào `app/src/Rooms.jsx` và `app/src/main.jsx` (6 phòng hardcode, ảnh ngoài, số lịch hôm nay, hộp user giả). | Đối chiếu mã nguồn `app/src/Rooms.jsx` với API thật `GET /api/rooms`, bấm **Đặt phòng này** ở **Phòng Điều Hành** (`id: 4`) và kiểm tra lỗi server. |
| 2 | `Sửa lại màn "Phòng họp" (src/Rooms.jsx, tích hợp trong src/main.jsx và src/styles.css). 1. Màn và tài liệu: màn "Phòng họp", tham khảo docs/design/phong-hop-v2.png và phong-hop-v2.html (chỉ tham khảo bố cục lưới thẻ phòng, màu sắc và phong cách nút). 2. Phạm vi: dựng danh sách phòng từ API (tên phòng, sức chứa), nút "Đặt phòng này" chuyển sang BookingForm chọn sẵn phòng, trạng thái tải/lỗi/rỗng; KHÔNG dựng 6 phòng giả hardcode, ảnh phòng họp, dòng "X lịch hôm nay", hộp thông tin người dùng + avatar, tab Tổng quan. 3. Nguồn dữ liệu: lấy trực tiếp từ GET /api/rooms ({id, name, capacity}), không hardcode. 4. Quy tắc khi có mâu thuẫn: API thật và quy tắc nghiệp vụ là nguồn đúng; mockup không phải danh sách tính năng hay nguồn dữ liệu. 5. Kiểm tra trước khi báo xong: liệt kê rõ phần KHÔNG dựng, chạy npm run build và thử đặt phòng lần lượt từ từng phòng thật.` | Xóa mảng `ROOMS` hardcode, ảnh phòng, dòng `X lịch hôm nay` trong `app/src/Rooms.jsx`; xóa `.user-box` trong `app/src/main.jsx`; dọn CSS thừa trong `app/src/styles.css`; gọi `GET /api/rooms` và chạy `npm run build` thành công. | Chạy `npm run build`, mở `http://localhost:5190`, kiểm tra màn **Phòng họp** chỉ còn 3 phòng thật, bấm **Đặt phòng này** lần lượt cho Phòng Mai, Phòng Trúc, Phòng Sen, đối chiếu ở **Lịch của tôi** và chụp 5 ảnh vào `evidence/`. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- **Lệch gì:** Ở Lần 1, vì lời giao quá chung chung, agent đã hardcode 6 phòng mẫu từ mockup (`Phòng Họp Sao Mai`, `Phòng Hội Thảo Titan`, `Phòng Sáng Tạo`, `Phòng Điều Hành`, `Phòng Họp Nhanh`, `Phòng Tập Huấn`), chèn ảnh URL ngoài, dòng `X lịch hôm nay` và hộp user giả `Nguyễn Minh Anh · Quản lý vận hành` thay vì đọc từ `GET /api/rooms`.
- **Phát hiện bằng cách nào:** Đối chiếu UI và `app/src/Rooms.jsx` với dữ liệu thật của `GET /api/rooms` (chỉ có 3 phòng `id` 1, 2, 3); khi chọn **Phòng Điều Hành** (`id: 4`) và bấm đặt, `POST /api/bookings` làm server crash với lỗi `Error: FOREIGN KEY constraint failed (ERR_SQLITE_ERROR)` tại `app/server/index.js:50`.
- **Đã xử lý và kiểm lại ra sao:** Viết lại lời giao mới ở Lần 2 đủ 4 ý (màn & tài liệu, phạm vi kèm danh sách phần KHÔNG dựng, nguồn dữ liệu thật, quy tắc xử lý mâu thuẫn). Sau khi agent sửa xong, chạy `npm run build` sạch dữ liệu mẫu và đặt thử thành công cả 3 phòng thật (`Phòng Mai`, `Phòng Trúc`, `Phòng Sen`), xác nhận cả 3 lịch xuất hiện đầy đủ ở màn **Lịch của tôi**.

---

## 3. Bảng đối chiếu màn hình với dữ liệu thật

| STT | Điều cần kiểm | Đang thấy (trước khi sửa) | Phải là | Bằng chứng |
|---|---|---|---|---|
| 1 | Tên phòng & số lượng phòng | 6 phòng hardcode từ mockup: `Phòng Họp Sao Mai`, `Phòng Hội Thảo Titan`, `Phòng Sáng Tạo`, `Phòng Điều Hành`, `Phòng Họp Nhanh`, `Phòng Tập Huấn` | 3 phòng từ API thật: `Phòng Sen` (`id: 1`), `Phòng Trúc` (`id: 2`), `Phòng Mai` (`id: 3`) | `app/src/Rooms.jsx` (mảng `ROOMS`) và `GET /api/rooms` |
| 2 | Sức chứa từng phòng | Hardcode từ mockup: 6, 20, 12, 8, 4, 30 người | Lấy từ `capacity` của API: 6, 10, 20 người | `app/src/Rooms.jsx` và `GET /api/rooms` |
| 3 | Ảnh phòng họp | 6 URL ảnh ngoài `lh3.googleusercontent.com/aida-public/...` từ HTML mockup | Không hiển thị ảnh (API không có trường ảnh, ngoài phạm vi) | `app/docs/design/phong-hop-v2.png` và `GET /api/rooms` |
| 4 | Số lịch hôm nay | Hardcode `3, 5, 0, 2, 1, 2 lịch hôm nay` | Không hiển thị (số liệu mẫu từ mockup, ngoài phạm vi) | `app/src/Rooms.jsx` và `GET /api/bookings` |
| 5 | Hộp thông tin người dùng trên header | Hardcode `Nguyễn Minh Anh · Quản lý vận hành` kèm ảnh đại diện từ mockup | Không hiển thị hộp user giả (app chưa có đăng nhập; dữ liệu thật dùng `owner: "Nam"`) | `app/src/main.jsx`, `app/src/BookingForm.jsx`, `app/src/MyBookings.jsx` |
| 6 | Đặt phòng từ "Phòng Điều Hành" (`id: 4`) | Bấm "Đặt phòng này" truyền `roomId: 4` → server crash (`FOREIGN KEY constraint failed`) | Chỉ hiển thị phòng thật từ API (`id` 1, 2, 3); bấm đặt phòng nào thì form chọn sẵn đúng phòng đó và đặt thành công | `POST /api/bookings` với `roomId: "4"` gây crash tại `app/server/index.js:50` |

## 4. Thay đổi đã thực hiện & phần KHÔNG dựng

- **`app/src/Rooms.jsx`**: Xóa mảng `ROOMS` hardcode, ảnh phòng và số lịch hôm nay; gọi `GET /api/rooms` để hiển thị danh sách phòng thật cùng nút `Đặt phòng này` truyền `room.id` sang `BookingForm`.
- **`app/src/main.jsx`**: Xóa khối `.user-box` (`Nguyễn Minh Anh · Quản lý vận hành` + avatar từ mockup).
- **`app/src/styles.css`**: Xóa CSS không còn dùng (`.room-image`, `.user-box`, `.user-box img`).
- **Các phần trong mockup đã KHÔNG dựng**: 6 phòng mẫu hardcode, ảnh phòng họp, dòng `X lịch hôm nay`, hộp thông tin người dùng + avatar, tab `Tổng quan`.

## 5. Kết quả kiểm thử & Minh chứng (`evidence/`)

- Chạy `npm run build` trong `app/` thành công, kiểm tra bundle không còn dữ liệu mẫu.
- Chạy thực tế trên trình duyệt (`http://localhost:5190`), đặt thử lần lượt từng phòng thật và đối chiếu ở **Lịch của tôi**:
  1. Màn **Phòng họp** hiển thị đúng 3 phòng thật từ API (`Phòng Sen`, `Phòng Trúc`, `Phòng Mai`): ![Màn Phòng họp](evidence/01-phong-hop.png)
  2. Bấm **Đặt phòng này** tại **Phòng Mai** → form chọn sẵn `Phòng Mai`, đặt thành công: ![Đặt Phòng Mai](evidence/02-dat-phong-mai.png)
  3. Bấm **Đặt phòng này** tại **Phòng Trúc** → form chọn sẵn `Phòng Trúc`, đặt thành công: ![Đặt Phòng Trúc](evidence/03-dat-phong-truc.png)
  4. Bấm **Đặt phòng này** tại **Phòng Sen** → form chọn sẵn `Phòng Sen`, đặt thành công: ![Đặt Phòng Sen](evidence/04-dat-phong-sen.png)
  5. Màn **Lịch của tôi** hiển thị đầy đủ 3 lịch vừa đặt cho cả 3 phòng: ![Lịch của tôi](evidence/05-lich-cua-toi.png)
