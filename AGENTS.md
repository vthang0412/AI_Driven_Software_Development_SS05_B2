# Quy ước dự án

## 1. Hủy lịch đặt phòng (Soft Delete)
- Khi hủy lịch, **không được xóa dòng dữ liệu** (`DELETE`) khỏi bảng `bookings`; chỉ cập nhật thời điểm hủy (ISO string hoặc timestamp) vào cột `cancelled_at`.
- API hủy lịch phải là `PATCH /api/bookings/:id/cancel`.
- Lịch đã có `cancelled_at` (khác `NULL`) **không hiển thị** trong danh sách lịch đặt (`GET /api/bookings`).
- Khung giờ của lịch đã hủy (`cancelled_at IS NOT NULL`) **được phép đặt lại** bình thường (không tính là trùng lịch khi kiểm tra xung đột giờ).
- Script `npm run show:bookings` phải hiển thị cả cột `cancelled_at` để kiểm tra dữ liệu lịch sử.
