---
trigger: glob
globs: server/**
---

# Quy ước dữ liệu và API

- Hủy lịch không xóa dòng: ghi `cancelled_at` = thời điểm hủy. Lịch còn hiệu lực là `cancelled_at IS NULL`.
- Đặt hoặc đổi giờ trùng giờ với lịch còn hiệu lực của cùng phòng, cùng ngày thì API trả mã 409.
- Không xóa phòng đã từng có lịch (tính cả lịch đã hủy).
