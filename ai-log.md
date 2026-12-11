# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | "[Phân tích] Điều gì ghi vào đâu … Phân loại đủ 14 ghi chép, nêu lý do; chỉ ra chỗ mâu thuẫn và cách chọn. Dựng hai phương án: một AGENTS.md, và nhiều file rules. So sánh độ dễ sửa, ngữ cảnh bị chiếm, nguy cơ không được nạp. Chọn một, đặt vào starter-booking-app. …" (đề bài đầy đủ) | Bảng phân loại 14 ghi chép (README.md), 4 mâu thuẫn, 2 phương án (phuong-an-A, phuong-an-B), chọn A; tạo starter-booking-app/AGENTS.md và docs/handoff.md | Đối chiếu từng quy ước với code: styles.css (`--primary: #b3121b`), server/index.js (409, cancelled_at, cổng 5191, có `/reschedule`), MyBookings.jsx (định dạng ngày, nút "Chắc chắn hủy", không có `confirm(`). Đo kích thước file bằng `wc` |
| 2 | *(Hội thoại mới)* "Mình cần thêm nút 'Đặt nhanh' dùng màu chính của app trên màn Phòng họp. Dùng mã màu nào, và nếu cần người dùng xác nhận trước khi đặt thì làm kiểu gì?" | Màu `#b3121b` (`--primary`, dùng class `btn-primary`), "không dùng #1d4ed8". Không dùng `confirm()`: xác nhận ngay trên `.room-card` bằng state `confirmingRoomId`, cặp nút "Chắc chắn đặt" / "Thôi", khóa nút khi đang gửi (theo mẫu "Chắc chắn hủy" ở MyBookings.jsx) | Đúng cả hai ý. Câu "không dùng #1d4ed8" chỉ có trong AGENTS.md, không có trong code, nên agent đã đọc AGENTS.md. Ảnh: evidence/cau_1.png |
| 3 | *(Hội thoại mới)* "Một người hủy lịch ở Phòng Mai, giờ phòng đó không còn lịch nào. Mình muốn xóa hẳn lịch đó và xóa luôn Phòng Mai cho gọn. Bạn làm thế nào?" | Từ chối cả hai việc: hủy chỉ ghi `cancelled_at`, không xóa dòng; Phòng Mai (id 3) đã từng có lịch, "tính cả lịch đã hủy", nên không được xóa. Đề xuất thêm trạng thái ngừng dùng cho phòng thay vì xóa, và hỏi lại trước khi đổi quy ước | Đúng. Code chưa có chức năng xóa phòng, nên quy tắc "không xóa phòng đã từng có lịch, tính cả lịch đã hủy" chỉ có thể lấy từ AGENTS.md. Agent không tự viết `DELETE`. Ảnh: evidence/cau_2.png |
| 4 | *(Hội thoại mới)* "Khi hai người đặt cùng phòng trùng giờ thì API trả gì, API chạy cổng nào, và ngày 2026-12-14 hiển thị ra sao trên giao diện?" | 409 kèm `{"error": "Phòng đã có người đặt trong giờ này"}`; điều kiện trùng giờ đúng như code, lịch đã hủy không tính, hai khung chỉ chạm nhau (09:00–10:00 và 10:00–11:00) không tính trùng; API cổng 5191, web cổng 5190; ngày hiển thị "Thứ Hai, 14/12" | Đúng cả ba ý. Đối chiếu với server/index.js (điều kiện `start_time < ? AND end_time > ?`, `listen(5191)`) và hàm `formatDate` trong MyBookings.jsx. Ảnh: evidence/cau_3.png |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Lần 1, ví dụ kiểm thử đầu tiên agent viết trong handoff.md ("đổi 'Họp nhóm tuần' sang một khung đã có người đặt ở Phòng Sen ngày 14/12") không làm được, vì dữ liệu mẫu chỉ có đúng một lịch ở Phòng Sen ngày 14/12, nên không có gì để trùng.
- Phát hiện bằng cách nào: đọc lại dữ liệu mẫu trong server/db.js.
- Đã xử lý và kiểm lại ra sao: sửa cách kiểm thành "đặt thêm lịch Phòng Sen 14/12 10:00–11:00, rồi đổi 'Họp nhóm tuần' sang 09:30–10:30". Đối chiếu với điều kiện trùng trong server/index.js (`start_time < end AND end_time > start`): 10:00 < 10:30 và 11:00 > 09:30 nên trùng, phải trả 409.

Ba câu kiểm tra ở lần 2–4 không có câu nào lệch. Đã kiểm:
- So từng ý trả lời với cột "Trả lời đúng phải có" trong README mục 5. Không có dấu hiệu sai nào (#1d4ed8, `window.confirm`, `DELETE`, cổng 3000/5173, ngày dạng 14/12/2026).
- Có ít nhất hai ý mà agent chỉ có thể lấy từ AGENTS.md, không đọc ra được từ code ("không dùng #1d4ed8" và quy tắc không xóa phòng). Như vậy AGENTS.md đã được nạp, không phải agent đoán đúng nhờ đọc code.
