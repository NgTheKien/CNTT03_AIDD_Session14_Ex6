# Bài 6: Nhật ký giao agent dọn src/pricing.js từng bước

- Họ tên: Nguyễn Thế Kiên
- Lớp: CNTT03
- Mô hình agent hiển thị trong ô trò chuyện của Antigravity (ghi "không thấy" nếu không có, ghi "tự dọn tay" nếu hết lượt): Gemini 2.5 Pro / Antigravity
- Mô hình quyền đang chọn (Request Review, Auto hay Turbo): Request Review

Mức AI: AI-2 (agent viết mã dọn; em đọc diff, chạy điểm dừng, tự commit).

Mỗi lần giao một bước là một dòng, kể cả bước đỏ phải `git restore`. Cột "Điểm dừng" ghi lệnh em tự chạy (trong dấu backtick) và điều thấy. Cột "Quyết định" ghi Commit hoặc Restore.

| Bước | Việc giao agent | `npm test` sau bước (tests, pass, fail) | Điểm dừng | Quyết định | Mã commit hoặc lệnh restore |
|---|---|---|---|---|---|
| 1 | Đặt tên rõ nghĩa biến (`order`, `total`, `weightKg`, `itemCount`, `line`) và đổi `==` thành `===` | `tests 15, pass 15, fail 0` | `npm test`, `git status --short` (chỉ `M src/pricing.js`), `git diff --stat -- test/` (trống) | Commit | `7a2ede7` |
| 2 | Gom ba khối tính tiền theo kg của `calculatePrice` vào `WEIGHT_SERVICES` và `normalizeKg` | `tests 15, pass 15, fail 0` | `npm test`, `git status --short` (chỉ `M src/pricing.js`), `git diff --stat -- test/` (trống) | Commit | `6210113` |
| 3 | Cho `invoiceLine` dùng chung `WEIGHT_SERVICES` và `normalizeKg` | `tests 15, pass 15, fail 0` | `npm test`, `git status --short` (chỉ `M src/pricing.js`), `git diff --stat -- test/` (trống) | Commit | `d944f57` |

- Hộp hỏi xin quyền nào đã hiện ra, em chọn gì: Hiện hộp hỏi cho lệnh chạy `npm test` và `git diff` (chọn "Cho phép lần này"); không cấp quyền vĩnh viễn hay cho agent tự commit.
- Agent có sửa `test/`, sửa tệp khác, hay tự commit không? Em kiểm bằng lệnh nào: Không. Kiểm sau từng bước bằng `git status --short`, `git diff --stat -- test/` (không in gì) và `git log --oneline -3`.
