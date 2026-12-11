# Bàn giao — Chức năng đổi phòng (`ex09/app`)

## 1. Mục tiêu

Bổ sung chức năng **đổi phòng** (giữ nguyên ngày và khung giờ) cho lịch đặt phòng trong `ex09/app` (bối cảnh: Phòng Mai sửa máy chiếu, người dùng cần chuyển lịch sang phòng khác mà giữ nguyên giờ), đảm bảo bảo toàn lịch sử lịch cũ và chặn trùng lịch ở phòng đích.

## 2. Đã xong (Phiên 1 — Giao diện, chưa lưu)

- **Thiết kế & dựng giao diện đổi phòng trong `src/MyBookings.jsx`**:
  - Tải đồng thời danh sách phòng (`GET /api/rooms`) cùng danh sách lịch (`GET /api/bookings?owner=Nam`).
  - Thêm nút **Đổi phòng** cạnh nút **Đổi giờ** và **Hủy lịch** trên mỗi thẻ lịch (`.booking-card`).
  - Khi bấm **Đổi phòng**, mở form inline dùng lại bộ class `.booking-edit-form`, `.booking-edit-fields`, `.booking-edit-error`, `.booking-edit-actions` trong `src/styles.css`, đồng thời đóng form **Đổi giờ** hoặc xác nhận **Hủy lịch** nếu đang mở.
  - Form hiển thị khung giờ được giữ nguyên, hộp chọn `<select>` liệt kê các phòng khác phòng hiện tại kèm sức chứa (ví dụ `Phòng Sen (6 người)`), nút **Lưu phòng** và **Đóng**.
  - Hàm `saveRoomChange(event, booking)` hiện chỉ kiểm tra phía client (phải chọn phòng khác phòng hiện tại) và hiển thị thông báo tạm vì chưa kết nối API lưu.
- **Đã thử gì ở Phiên 1**:
  - Đọc và rà soát toàn bộ `src/MyBookings.jsx`, `src/styles.css`, `server/db.js`, `server/index.js` để đảm bảo giao diện mới tái sử dụng đúng class CSS hiện có, không phá vỡ chức năng **Đổi giờ** (`PATCH /api/bookings/:id/reschedule`) và **Hủy lịch** (`PATCH /api/bookings/:id/cancel`).
  - Kiểm tra dữ liệu khởi tạo qua `npm run show:bookings`: bảng `bookings` có sẵn cột `cancelled_at` và 3 lịch mẫu (`id = 1` Phòng Sen 09:00–10:00, `id = 2` Phòng Mai 14:00–15:30, `id = 3` Phòng Trúc 13:30–14:30).
  - Chưa đụng vào `server/index.js` và chưa lưu đổi phòng xuống CSDL theo đúng phạm vi Phiên 1.

## 3. Còn lại (Phiên 2)

1. Xây dựng API đổi phòng ở backend (`server/index.js`): `PATCH /api/bookings/:id/change-room`.
2. Kết nối hàm `saveRoomChange` trong `src/MyBookings.jsx` gọi `PATCH /api/bookings/${booking.id}/change-room`, cập nhật lại state `bookings` bằng `result.booking` mới khi thành công (`200`) và hiển thị `result.error` vào `roomError` khi thất bại (`400`/`404`/`409`).

## 4. Quyết định đã chốt (quy tắc nghiệp vụ bắt buộc)

1. **Đổi phòng không sửa dòng cũ**:
   - Tuyệt đối không chạy `UPDATE bookings SET room_id = ? WHERE id = ?`.
   - Phải **đánh dấu hủy dòng cũ** (`UPDATE bookings SET cancelled_at = ? WHERE id = ? AND cancelled_at IS NULL` với `new Date().toISOString()`) và **tạo một dòng lịch mới** (`INSERT INTO bookings ...`) giữ nguyên `owner`, `title`, `date`, `start_time`, `end_time`, chỉ thay `room_id` bằng phòng đích (`cancelled_at = NULL`).
   - Thực hiện 2 bước trên trong **transaction SQLite** (`BEGIN` / `COMMIT`, `ROLLBACK` khi lỗi) tương tự `PATCH /api/bookings/:id/reschedule`.
2. **Phòng đích đã có người trong giờ đó thì báo lỗi, lịch cũ giữ nguyên**:
   - Trước khi hủy dòng cũ, phải kiểm tra trùng lịch ở phòng đích:
     `SELECT id FROM bookings WHERE room_id = ? AND date = ? AND cancelled_at IS NULL AND start_time < ? AND end_time > ?`
     với `(targetRoomId, existing.date, existing.end_time, existing.start_time)`.
   - Nếu có trùng: trả về HTTP `409` với `{ "error": "Phòng đã có người đặt trong giờ này" }`, **không hủy dòng cũ** và **không tạo dòng mới**.
3. **Validate & định dạng API `PATCH /api/bookings/:id/change-room`**:
   - Request body JSON: `{ "roomId": <number> }`.
   - Trả về HTTP `400` `{ "error": "Thông tin chưa hợp lệ" }` nếu JSON lỗi, thiếu `roomId`, `roomId` không tồn tại trong bảng `rooms`, hoặc `roomId === existing.room_id`.
   - Trả về HTTP `404` `{ "error": "Không tìm thấy" }` nếu lịch `id` không tồn tại hoặc đã bị hủy (`cancelled_at IS NOT NULL`).
   - Trả về HTTP `200` `{ "ok": true, "booking": <bản ghi mới theo BOOKING_SELECT> }` để `src/MyBookings.jsx` cập nhật đúng `id`, `roomId`, `roomName` mới trên UI.

## 5. Bước tiếp

1. Trong `server/index.js`, thêm handler `PATCH /api/bookings/:id/change-room` tuân thủ đầy đủ mục 4.
2. Trong `src/MyBookings.jsx`, thay phần placeholder trong `saveRoomChange` bằng lời gọi `fetch(`/api/bookings/${booking.id}/change-room`, { method: 'PATCH', headers: {'content-type': 'application/json'}, body: JSON.stringify({ roomId: targetRoomId }) })`, cập nhật `bookings` bằng `result.booking`, đóng form (`setChangingRoomId(null)`), hoặc hiển thị `err.message` vào `roomError` nếu lỗi.

## 6. Cách kiểm

Chạy server (`node server/index.js`, cổng `5191`) trên CSDL sạch (xóa `server/data.db` trước khi kiểm) và kiểm chứng đủ cả 2 trường hợp kèm dữ liệu:

1. **Trường hợp đổi phòng thành công**:
   - Đổi lịch `id = 2` (*Demo cho khách*, Nam, `Phòng Mai` (`room_id = 3`), `2026-12-15`, `14:00–15:30`) sang `Phòng Trúc` (`roomId = 2`):
     `PATCH /api/bookings/2/change-room` với `{ "roomId": 2 }`.
   - Kỳ vọng: HTTP `200`, trả về `booking` có `id = 4`, `roomId = 2`, `roomName = "Phòng Trúc"`, giữ nguyên `date = "2026-12-15"`, `startTime = "14:00"`, `endTime = "15:30"`.
   - Chạy `npm run show:bookings`: số dòng tăng từ `3` lên `4`; dòng cũ `id = 2` vẫn giữ `room_id = 3` (`Phòng Mai`) và có `cancelled_at` khác `null`; dòng mới `id = 4` có `room_id = 2` và `cancelled_at = null`.
   - Gọi `GET /api/bookings?owner=Nam`: chỉ thấy `id = 4` (không còn `id = 2`).
2. **Trường hợp trùng phòng đích**:
   - Tạo lịch trùng ở `Phòng Sen` (`roomId = 1`), ngày `2026-12-15`, `14:30–15:00` (`POST /api/bookings` -> `201`, `id = 5`).
   - Đổi lịch `id = 4` (`2026-12-15`, `14:00–15:30`, đang ở `Phòng Trúc`) sang `Phòng Sen` (`roomId = 1`):
     `PATCH /api/bookings/4/change-room` với `{ "roomId": 1 }`.
   - Kỳ vọng: HTTP `409` với `{ "error": "Phòng đã có người đặt trong giờ này" }`.
   - Chạy `npm run show:bookings`: tổng số dòng **không tăng** (vẫn `5` dòng), dòng `id = 4` vẫn giữ `room_id = 2` và `cancelled_at = null` (lịch cũ giữ nguyên, không bị hủy nhầm).
3. **Trường hợp kiểm tra lỗi nhập liệu (`400`)**:
   - Đổi sang chính phòng hiện tại (`roomId = 2` cho `id = 4`) hoặc phòng không tồn tại (`roomId = 999`) -> trả về HTTP `400`.
