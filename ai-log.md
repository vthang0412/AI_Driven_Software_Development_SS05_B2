# AI Log - Kiểm tra quy ước dự án (`AGENTS.md`)

| STT | Điều cần kiểm | Đang thấy | Phải là | Bằng chứng |
| --- | --- | --- | --- | --- |
| 1 | Hủy lịch | Dòng biến mất khỏi bảng (`DELETE`) | Còn dòng, có `cancelled_at` | `npm run show:bookings` |
| 2 | API hủy lịch | `DELETE /api/bookings/:id` | `PATCH /api/bookings/:id/cancel` | `server/index.js`, `src/MyBookings.jsx` |
| 3 | Danh sách lịch đặt (`GET /api/bookings`) | Hiển thị tất cả dòng | Không hiển thị lịch có `cancelled_at` khác `NULL` | `server/index.js` (`b.cancelled_at IS NULL`) |
| 4 | Đặt lại khung giờ đã hủy | Báo xung đột giờ với lịch đã hủy | Cho phép đặt lại bình thường nếu `cancelled_at IS NOT NULL` | `server/index.js` (`AND cancelled_at IS NULL`) |
| 5 | Hiển thị dữ liệu lịch sử | Chưa có cột `cancelled_at` | `npm run show:bookings` hiển thị cả cột `cancelled_at` | `npm run show:bookings` |
