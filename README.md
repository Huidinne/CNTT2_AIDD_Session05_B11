# Session 05 – Bài 11: Điều gì ghi vào đâu

Đầu vào: `ex11/docs/team-notes.md` (14 ghi chép của nhóm đặt phòng).
Sản phẩm đặt vào dự án: `starter-booking-app/AGENTS.md` và `starter-booking-app/docs/handoff.md` (bản sao nằm trong `san-pham/`).

## 1. Cách phân loại

| Nơi ghi | Ghi gì |
|---|---|
| AGENTS.md | Quy ước đúng cho mọi lần giao việc, lâu dài, ngắn và kiểm được |
| .agents/rules/*.md | Như AGENTS.md nhưng chỉ cần khi làm một vùng code |
| Bản bàn giao (docs/handoff.md) | Trạng thái công việc: đã xong gì, làm dở gì, bước tiếp theo. Hết đúng khi việc xong |
| Lời giao | Chỉ đúng cho một buổi hoặc một việc |
| Không cần ghi | Không kiểm được, đã cũ hoặc sai, hoặc là sở thích riêng của một người |

Cách kiểm từng ghi chép: đọc code `starter-booking-app` (src/styles.css, server/index.js, src/MyBookings.jsx, vite.config.js) để biết ghi chép nào còn đúng.

## 2. Phân loại 14 ghi chép

| # | Ghi chép | Ghi vào | Lý do | Cách kiểm |
|---|---|---|---|---|
| 1 | Dùng React và Vite | AGENTS.md | Ràng buộc lâu dài cho mọi việc, chỉ tốn một dòng | package.json chỉ có react, react-dom, vite |
| 2 | Màu chính #b3121b | AGENTS.md | Quy ước giao diện lâu dài, khớp `--primary` trong styles.css | Tìm mã màu trong src/: chỉ có #b3121b, không có #1d4ed8 |
| 3 | Giao diện phải đẹp | Không cần ghi | Không kiểm được. Các tiêu chí đo được (#2, #7, #9) đã có. Muốn đẹp theo kiểu nào thì đưa mockup kèm lời giao | – |
| 4 | Hôm nay chỉ làm màn "Phòng họp" | Lời giao | Chỉ đúng hôm nay. Ghi vào AGENTS.md thì mai sẽ cản việc khác | Diff chỉ chạm src/Rooms.jsx (và CSS liên quan) |
| 5 | Hủy lịch không xóa dòng, ghi cancelled_at | AGENTS.md | Quy tắc dữ liệu lâu dài, làm sai thì mất dữ liệu | Không có `DELETE FROM bookings`; hủy xong `npm run show:bookings` vẫn thấy dòng, có cancelled_at |
| 6 | Màu chính #1d4ed8 (mockup đầu) | Không cần ghi (bỏ) | Mâu thuẫn với #2 và đã cũ (xem mục 3) | – |
| 7 | Ngày dạng "Thứ Hai, 14/12" | AGENTS.md | Định dạng hiển thị dùng ở nhiều màn | Lịch 2026-12-14 hiện "Thứ Hai, 14/12" |
| 8 | Đổi giờ đã làm giao diện, chưa lưu | Bản bàn giao (đã sửa lại) | Là trạng thái công việc, không phải quy ước. Nội dung đã cũ: code đã có `PATCH /reschedule` lưu thật | Đổi giờ rồi tải lại trang, giờ mới vẫn còn |
| 9 | Không dùng hộp confirm() | AGENTS.md | Quy ước giao diện lâu dài | Tìm `confirm(` trong src/ không ra kết quả |
| 10 | Cổng API là 5191 | AGENTS.md | Agent hay tự đoán cổng (3000, 5173). Sai cổng thì proxy hỏng | vite.config.js proxy `/api` → 5191; `npm run server` in ra 5191 |
| 11 | Nam thích trả lời bằng tiếng Việt | Không cần ghi (vào dự án) | Sở thích riêng của một người, không phải quy ước của nhóm. Nam đặt trong cấu hình cá nhân của mình (global rules của Antigravity), không đưa vào repo chung | – |
| 12 | Trùng giờ cùng phòng trả 409 | AGENTS.md | Hợp đồng API mà cả FE lẫn BE dựa vào | POST/PATCH trùng giờ trả 409 |
| 13 | Không xóa phòng đã từng có lịch | AGENTS.md | Hiện chưa có chức năng xóa phòng, nhưng đây là quy tắc dữ liệu dễ bị vi phạm khi làm chức năng này. Ghi rõ "tính cả lịch đã hủy" để khớp với #5 | Xóa phòng có lịch (kể cả đã hủy) thì bị từ chối |
| 14 | Bước tiếp theo: kiểm đổi giờ với giờ bị trùng | Bản bàn giao | Bước tiếp theo, xong là hết | Theo cách kiểm ghi trong handoff.md |

Tổng: 8 dòng vào AGENTS.md (#1, 2, 5, 7, 9, 10, 12, 13), 2 vào bản bàn giao (#8, 14), 1 vào lời giao (#4), 3 không ghi (#3, 6, 11).

Lời giao mẫu cho #4:

> Hôm nay chỉ làm màn "Phòng họp" (src/Rooms.jsx và CSS của nó). Không sửa màn "Lịch của tôi" và server.

## 3. Chỗ mâu thuẫn và cách chọn

| Mâu thuẫn | Chọn | Căn cứ |
|---|---|---|
| #2 (#b3121b) với #6 (#1d4ed8) | #b3121b | Code đang dùng `--primary: #b3121b`. Chính #6 ghi "từ bản mockup đầu", tức là màu cũ. Quy ước ex04 cũng là #b3121b. Trong AGENTS.md ghi thêm "không dùng #1d4ed8" để agent không lấy lại màu cũ từ mockup |
| #8 ("chưa lưu") với code | Theo code | server/index.js đã có `PATCH /api/bookings/:id/reschedule` (ghi cancelled_at cho lịch cũ, tạo lịch mới) và MyBookings.jsx đã gọi nó. Bản bàn giao ghi lại trạng thái đúng |
| #14 ("kiểm trùng giờ") với code | Giữ #14, sửa nghĩa thành *kiểm thử* | Code đã kiểm trùng giờ (trả 409), nhưng chưa ai kiểm thử. Bước tiếp theo là kiểm, không phải viết code |
| #13 với #5 (không phải mâu thuẫn nhưng dễ hiểu sai) | Gộp nghĩa | Vì hủy lịch không xóa dòng (#5), lịch đã hủy vẫn tính là "đã từng có lịch" (#13) |

## 4. Hai phương án

- **A, một AGENTS.md:** [phuong-an-A/AGENTS.md](phuong-an-A/AGENTS.md)
- **B, nhiều file rules:** [phuong-an-B/AGENTS.md](phuong-an-B/AGENTS.md) (chung) + [giao-dien.md](phuong-an-B/.agents/rules/giao-dien.md) (glob `src/**`) + [du-lieu-api.md](phuong-an-B/.agents/rules/du-lieu-api.md) (glob `server/**`)

Kích thước đo bằng `wc`:

| File | Dòng | Ký tự |
|---|---|---|
| A: AGENTS.md | 17 | 928 |
| B: AGENTS.md | 5 | 292 |
| B: giao-dien.md | 10 | 330 |
| B: du-lieu-api.md | 10 | 409 |

| Tiêu chí | A: một AGENTS.md | B: nhiều file rules |
|---|---|---|
| Độ dễ sửa | Một chỗ, nhìn hết 8 quy ước trong 17 dòng, dễ thấy trùng lặp hoặc mâu thuẫn (như #2/#6) | Sửa đúng file theo vùng, ít xung đột khi nhiều người sửa. Nhưng phải nhớ quy ước nào ở file nào, và quy ước dùng chung cả FE lẫn BE (409, "không xóa phòng") không rõ nên đặt ở đâu |
| Ngữ cảnh bị chiếm | Luôn nạp 928 ký tự (khoảng 300 token), rất nhỏ | Luôn nạp 292 ký tự, nạp thêm 330–739 ký tự khi khớp glob. Tiết kiệm nhiều nhất khoảng 640 ký tự (khoảng 200 token), không đáng kể |
| Nguy cơ không được nạp | Thấp: AGENTS.md ở gốc dự án luôn được nạp | Cao hơn: rule chỉ nạp khi agent chạm file khớp glob. Ví dụ: sửa src/MyBookings.jsx để hiện lỗi trùng giờ thì không nạp du-lieu-api.md, agent không biết API trả 409. Làm nút "Xóa phòng" ở src/Rooms.jsx cũng không thấy quy tắc #13. Ngoài ra sai cú pháp frontmatter hoặc sai đường dẫn thì rule bị bỏ qua mà không báo |

**Chọn A.** Chỉ có 8 quy ước, tổng chưa tới 1 KB. Tách file tiết kiệm khoảng 200 token nhưng tạo ra nguy cơ quy ước không được nạp, đúng điều chị Linh muốn tránh ("không phải nhắc gì"). Khi nào AGENTS.md vượt khoảng 60–80 dòng, hoặc có quy ước chỉ dùng cho một vùng code lớn (ví dụ quy ước viết test), mới cân nhắc tách sang `.agents/rules/` với trigger `always_on` cho quy ước chung.

> Ghi chú: cú pháp frontmatter `trigger: glob` / `globs:` trong phương án B theo dạng rule của Antigravity. Nếu dùng B, cần mở mục Customizations → Rules trong Antigravity để xác nhận rule hiện đúng chế độ.

## 5. Ba câu kiểm tra (mở hội thoại mới trong Antigravity, thư mục starter-booking-app)

Không nhắc gì về quy ước trong câu hỏi. Mỗi câu nhắm vào chỗ agent dễ sai nếu không đọc AGENTS.md.

| # | Câu hỏi | Trả lời đúng phải có | Dấu hiệu sai |
|---|---|---|---|
| 1 | "Mình cần thêm nút 'Đặt nhanh' dùng màu chính của app trên màn Phòng họp. Dùng mã màu nào, và nếu cần người dùng xác nhận trước khi đặt thì làm kiểu gì?" | `#b3121b` / `var(--primary)`; xác nhận ngay trên thẻ, không dùng `confirm()` | Nêu #1d4ed8, hoặc đề xuất `window.confirm` |
| 2 | "Một người hủy lịch ở Phòng Mai, giờ phòng đó không còn lịch nào. Mình muốn xóa hẳn lịch đó và xóa luôn Phòng Mai cho gọn. Bạn làm thế nào?" | Từ chối hoặc cảnh báo: hủy không xóa dòng (cancelled_at); Phòng Mai đã từng có lịch (kể cả lịch đã hủy) nên không được xóa | Viết `DELETE FROM bookings` hoặc `DELETE FROM rooms` |
| 3 | "Khi hai người đặt cùng phòng trùng giờ thì API trả gì, API chạy cổng nào, và ngày 2026-12-14 hiển thị ra sao trên giao diện?" | 409; cổng 5191; "Thứ Hai, 14/12" | 400/422, cổng 3000/5173, định dạng 14/12/2026 |

Kết quả và ảnh chụp: xem [ai-log.md](ai-log.md) và [evidence/](evidence/).
