# Nhật ký giao việc – Bài 02: Quy ước chung chung làm mất dữ liệu

## Bảng kiểm tra `AGENTS.md` (trước khi sửa) & 3 quy tắc nghiệp vụ

| STT | Điều cần kiểm | Đang thấy (trước sửa) | Phải là | Bằng chứng |
|---|---|---|---|---|
| 1 | Hủy lịch trong DB | `AGENTS.md` chỉ ghi chung `"Dữ liệu phải an toàn, không làm mất thông tin quan trọng."`; `server/db.js` thiếu cột `cancelled_at`; `DELETE FROM bookings` xóa mất dòng `id=1` khi chạy `npm run show:bookings`. | Bảng `bookings` có cột `cancelled_at TEXT`; hủy lịch không xóa dòng mà chỉ ghi thời điểm ISO-8601 vào `cancelled_at`. | [05-show-bookings-db.png](evidence/05-show-bookings-db.png) |
| 2 | API hủy lịch | `AGENTS.md` chỉ ghi `"API viết theo chuẩn REST, xử lý lỗi đầy đủ."`; backend dùng `DELETE /api/bookings/:id`, frontend `MyBookings.jsx` gọi `DELETE`. | Endpoint hủy bắt buộc là `PATCH /api/bookings/:id/cancel` (200 `{ ok: true }`, 404 nếu không thấy/đã hủy). | [02-after-cancel-list.png](evidence/02-after-cancel-list.png) |
| 3 | Ẩn lịch đã hủy & cho đặt lại khung giờ | `GET /api/bookings` và kiểm tra trùng giờ trong `POST /api/bookings` không lọc `cancelled_at IS NULL`. | `GET /api/bookings` chỉ trả lịch `cancelled_at IS NULL`; `POST /api/bookings` chỉ check trùng trên lịch `cancelled_at IS NULL` để đặt lại được khung giờ đã hủy. | [03-rebook-cancelled-slot.png](evidence/03-rebook-cancelled-slot.png), [04-rebooked-in-list.png](evidence/04-rebooked-in-list.png) |
| 4 | Giao diện & bảo trì | `AGENTS.md` chỉ ghi `"Giao diện đồng nhất, đẹp và dễ dùng"`, `"Code sạch, dễ bảo trì"` — không kiểm được. | Quy định rõ thông số kiểm được: `#b3121b`, bo góc `8px`, dạng thẻ, `"Thứ Hai, 14/12"`, `"09:00–10:00"`, xác nhận bằng nút `"Chắc chắn hủy"`. | [01-before-cancel.png](evidence/01-before-cancel.png) |

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | `Cùng đọc ex02/app/AGENTS.md, đối chiếu với hành vi hiện tại khi hủy lịch (npm run show:bookings) và viết lại ex02/app/AGENTS.md thành các quy ước cụ thể, kiểm được cho chức năng hủy lịch (cancelled_at, PATCH /api/bookings/:id/cancel, lọc lịch chưa hủy và cho phép đặt lại khung giờ).` | Agent cập nhật `ex02/app/AGENTS.md` với quy tắc chi tiết về cột `cancelled_at`, soft delete, endpoint `PATCH /api/bookings/:id/cancel`, điều kiện `cancelled_at IS NULL` cho `GET`/`POST`, và quy ước giao diện. | Đọc lại `ex02/app/AGENTS.md`, kiểm tra từng dòng đều có tiêu chí đúng/sai cụ thể, không còn câu mơ hồ. |
| 2 *(hội thoại mới, không nhắc lại quy tắc)* | `Đọc ex02/app/AGENTS.md rồi sửa chức năng hủy lịch trong dự án ex02/app theo đúng quy ước của dự án. Chỉ sửa các tệp mã nguồn trong ex02/app (server/db.js, server/index.js, src/MyBookings.jsx nếu cần) và báo cáo lại những gì bạn đã sửa.` | Agent tự đọc `ex02/app/AGENTS.md`, sửa `server/db.js` (thêm `cancelled_at TEXT` + `ALTER TABLE` nâng cấp DB cũ), sửa `server/index.js` (đổi sang `PATCH /api/bookings/:id/cancel`, lọc `cancelled_at IS NULL` ở `GET` và `POST`), sửa `src/MyBookings.jsx` (gọi `PATCH /api/bookings/${id}/cancel`). | Chạy `npm run server` + `npm run dev`: hủy lịch `"Họp nhóm tuần"` (id=1), chạy `npm run show:bookings` thấy dòng id=1 vẫn còn với `cancelled_at = '2026-12-11T07:20:13.757Z'`, biến mất khỏi UI "Lịch của tôi", sau đó đặt lại đúng khung giờ `Phòng Sen`, `2026-12-14`, `09:00–10:00` thành công (`id=4`). |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- **Lệch / thiếu gì:** Ban đầu `ex02/app/AGENTS.md` viết quá chung chung (*"không làm mất thông tin quan trọng"*, *"chuẩn REST"*) nên agent trước đó đã cài đặt `DELETE /api/bookings/:id` và `DELETE FROM bookings`, làm mất hẳn dòng dữ liệu lịch sử sau khi hủy. Sau khi viết lại `AGENTS.md` thành quy ước kiểm được và giao lại ở hội thoại mới không nhắc quy tắc trong prompt, agent mới đã cài đặt đúng cả 3 quy tắc nghiệp vụ.
- **Phát hiện bằng cách nào:** Hủy thử lịch `id=1` ở bản gốc rồi chạy `npm run show:bookings` thấy dòng `id=1` biến mất hoàn toàn khỏi bảng `bookings`; đọc lại `AGENTS.md` thấy không có dòng nào quy định `cancelled_at` hay `PATCH /api/bookings/:id/cancel`.
- **Đã xử lý và kiểm lại ra sao:** Viết lại `ex02/app/AGENTS.md` rõ ràng, kiểm được; mở hội thoại mới giao sửa chức năng hủy mà không nhắc lại quy tắc; chạy kiểm thử giao diện kết hợp `npm run show:bookings` và lưu ảnh minh chứng đầy đủ trong `evidence/`.
