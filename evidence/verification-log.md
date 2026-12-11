# Bằng chứng kiểm chứng — Session 05 Ex09

## 1. Kết quả kiểm tra API (đổi phòng thành công, trùng phòng đích, validate `400`)

```text
1. PATCH /api/bookings/2/change-room (to Phong Truc) => 200 {"ok":true,"booking":{"id":4,"roomId":2,"roomName":"Phòng Trúc","owner":"Nam","title":"Demo cho khách","date":"2026-12-15","startTime":"14:00","endTime":"15:30"}}
2. GET /api/bookings?owner=Nam => 200 [{"id":1,"roomId":1,"roomName":"Phòng Sen","owner":"Nam","title":"Họp nhóm tuần","date":"2026-12-14","startTime":"09:00","endTime":"10:00"},{"id":4,"roomId":2,"roomName":"Phòng Trúc","owner":"Nam","title":"Demo cho khách","date":"2026-12-15","startTime":"14:00","endTime":"15:30"}]
3. POST /api/bookings (clash blocker on Phong Sen) => 201 {"ok":true}
4. PATCH /api/bookings/4/change-room (clash 409) => 409 {"error":"Phòng đã có người đặt trong giờ này"}
5. PATCH /api/bookings/4/change-room (same room 400) => 400 {"error":"Thông tin chưa hợp lệ"}
```

## 2. Dữ liệu bảng `bookings` qua `npm run show:bookings`

```text
┌─────────┬────┬─────────┬───────┬──────────────────┬──────────────┬────────────┬──────────┬────────────────────────────┐
│ (index) │ id │ room_id │ owner │ title            │ date         │ start_time │ end_time │ cancelled_at               │
├─────────┼────┼─────────┼───────┼──────────────────┼──────────────┼────────────┼──────────┼────────────────────────────┤
│ 0       │ 1  │ 1       │ 'Nam' │ 'Họp nhóm tuần'  │ '2026-12-14' │ '09:00'    │ '10:00'  │ null                       │
│ 1       │ 2  │ 3       │ 'Nam' │ 'Demo cho khách' │ '2026-12-15' │ '14:00'    │ '15:30'  │ '2026-12-11T09:01:42.196Z' │
│ 2       │ 3  │ 2       │ 'Hà'  │ 'Phỏng vấn'      │ '2026-12-14' │ '13:30'    │ '14:30'  │ null                       │
│ 3       │ 4  │ 2       │ 'Nam' │ 'Demo cho khách' │ '2026-12-15' │ '14:00'    │ '15:30'  │ null                       │
│ 4       │ 5  │ 1       │ 'An'  │ 'Họp Phòng Sen'  │ '2026-12-15' │ '14:30'    │ '15:00'  │ null                       │
└─────────┴────┴─────────┴───────┴──────────────────┴──────────────┴────────────┴──────────┴────────────────────────────┘
```

- Dòng `id = 2` (`Phòng Mai`, `room_id = 3`) giữ nguyên dữ liệu cũ và được ghi `cancelled_at`.
- Dòng `id = 4` (`Phòng Trúc`, `room_id = 2`) là lịch mới sau khi đổi phòng thành công.
- Sau khi thử đổi `id = 4` sang `Phòng Sen` bị trùng với `id = 5` (`409`), dòng `id = 4` vẫn giữ nguyên `room_id = 2` và `cancelled_at = null`.
