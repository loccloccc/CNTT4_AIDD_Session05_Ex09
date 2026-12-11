# Nhật ký giao việc — Session 05 Ex09

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 (Hội thoại 1) | `Đề bài / Yêu cầu [Nâng cao] Đổi phòng qua hai hội thoại ...` (kèm thư mục `Session5/starter-booking-app`) | Sao chép `starter-booking-app` sang `Session5/ex09/app`, tự đề xuất và dựng giao diện **Đổi phòng** trong `src/MyBookings.jsx` (nút Đổi phòng, form chọn phòng mới kèm sức chứa, giữ nguyên khung giờ, chưa kết nối API lưu), đồng thời viết `app/docs/handoff.md` đủ 6 mục (ghi rõ đã thử gì ở mục "Đã xong" và đủ 2 quy tắc nghiệp vụ). | Đọc `src/MyBookings.jsx` kiểm tra form Đổi phòng dùng lại class CSS hiện có, đóng/mở tách biệt với Đổi giờ/Hủy lịch và chưa lưu backend; đọc `app/docs/handoff.md` kiểm đủ 6 mục và 2 quy tắc nghiệp vụ. |
| 2 (Hội thoại 2) | `Đọc bản bàn giao tại ...\Session5\ex09\app\docs\handoff.md rồi làm tiếp phần còn lại cho dự án ex09/app và kiểm tra theo đúng bản bàn giao. Báo cáo lại các tệp đã sửa và kết quả kiểm tra.` | Tự đọc `docs/handoff.md`, thêm endpoint `PATCH /api/bookings/:id/change-room` trong `server/index.js` (kiểm tra `400/404/409` trước khi ghi, bọc hủy dòng cũ `cancelled_at` + chèn dòng mới trong transaction SQLite) và nối `saveRoomChange` trong `src/MyBookings.jsx` với API mới. | Chạy kiểm chứng trực tiếp trên server (`PATCH /api/bookings/2/change-room`, `GET /api/bookings?owner=Nam`, tạo lịch trùng rồi thử đổi sang phòng trùng `409`, thử đổi sang chính phòng hiện tại `400`) và đối chiếu bảng `npm run show:bookings`. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- **Lệch gì**: Không phát hiện chỗ lệch giữa sản phẩm ở Hội thoại 2 với bản bàn giao `docs/handoff.md`.
- **Đã kiểm những gì và thấy gì**:
  1. **Đổi phòng thành công**: Gọi `PATCH /api/bookings/2/change-room` chuyển lịch *Demo cho khách* (`Phòng Mai`, `14:00–15:30`, `2026-12-15`) sang `Phòng Trúc` (`roomId = 2`) -> trả `200` kèm `booking.id = 4`; `npm run show:bookings` tăng từ `3` lên `4` dòng, dòng cũ `id = 2` giữ nguyên `room_id = 3` và có `cancelled_at = '2026-12-11T09:01:42.196Z'`, dòng mới `id = 4` có `room_id = 2` và `cancelled_at = null`; `GET /api/bookings?owner=Nam` chỉ còn `id = 1` và `id = 4`.
  2. **Trường hợp trùng phòng đích**: Tạo lịch `id = 5` ở `Phòng Sen` (`2026-12-15`, `14:30–15:00`) rồi gọi `PATCH /api/bookings/4/change-room` sang `Phòng Sen` (`roomId = 1`) -> trả `409` (`Phòng đã có người đặt trong giờ này`); `npm run show:bookings` vẫn giữ nguyên `5` dòng, dòng `id = 4` vẫn giữ `room_id = 2` và `cancelled_at = null` (lịch cũ không bị hủy nhầm).
  3. **Trường hợp dữ liệu không hợp lệ**: Đổi sang chính phòng hiện tại (`roomId = 2` cho `id = 4`) -> trả `400` (`Thông tin chưa hợp lệ`).
