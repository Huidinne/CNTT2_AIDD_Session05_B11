# Bàn giao: đổi giờ lịch đặt phòng

Cập nhật 11/12/2026, đã đối chiếu với code.

## Đã xong
- Đổi giờ ở màn "Lịch của tôi": đã có giao diện và đã lưu qua `PATCH /api/bookings/:id/reschedule` (lịch cũ được ghi `cancelled_at`, rồi tạo lịch mới).
- Ghi chép cũ "Đổi giờ đã làm giao diện, chưa lưu" đã lỗi thời.

## Việc tiếp theo
- Kiểm đổi giờ sang khung giờ trùng với lịch khác của cùng phòng: phải nhận 409, lỗi hiện ngay trên thẻ, lịch cũ giữ nguyên.
  Cách kiểm: đặt thêm một lịch Phòng Sen 14/12 10:00–11:00, rồi đổi "Họp nhóm tuần" (Phòng Sen, 14/12 09:00–10:00) sang 09:30–10:30.
