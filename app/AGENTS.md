# Quy ước dự án đặt phòng họp

## Công nghệ & Kiến trúc
- Frontend React + Vite chạy cổng `5190`, proxy `/api` sang API Node.js cổng `5191`.
- Cơ sở dữ liệu SQLite (`server/data.db`) dùng `node:sqlite`.

## Quy tắc dữ liệu & API hủy lịch
- Bảng `bookings` phải có cột `cancelled_at TEXT` (hỗ trợ cả khởi tạo mới và nâng cấp bảng cũ nếu thiếu cột).
- Hủy lịch **không xóa dòng dữ liệu** (`DELETE FROM bookings`), chỉ ghi thời điểm hủy theo chuẩn ISO-8601 vào cột `cancelled_at`.
- Endpoint hủy lịch bắt buộc là `PATCH /api/bookings/:id/cancel`:
  - Chỉ cập nhật khi `id` tồn tại và `cancelled_at IS NULL`.
  - Thành công trả `200` với `{ "ok": true }`.
  - Không tìm thấy hoặc đã hủy trước đó trả `404` với `{ "error": "Không tìm thấy" }`.
- `GET /api/bookings` chỉ trả các lịch chưa hủy (`WHERE b.cancelled_at IS NULL`).
- Kiểm tra trùng giờ trong `POST /api/bookings` chỉ xét lịch chưa hủy (`AND cancelled_at IS NULL`), để khung giờ của lịch đã hủy có thể đặt lại được; trùng giờ với lịch đang hoạt động trả `409`.

## Quy ước giao diện
- Màu chính `#b3121b`, nút bo góc `8px`.
- Danh sách lịch hiển thị bằng thẻ, không dùng bảng; ngày dạng `"Thứ Hai, 14/12"`, giờ dạng `"09:00–10:00"`.
- Hủy lịch xác nhận ngay trên thẻ bằng nút `"Chắc chắn hủy"` (kèm `"Giữ lại"`), không dùng `window.confirm()`, gọi `PATCH /api/bookings/:id/cancel`.
