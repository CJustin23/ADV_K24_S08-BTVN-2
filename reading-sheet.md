# Bài tập 1: Đọc hiện trạng của GET /tasks và lời người yêu cầu

Họ tên: Sinh viên
Lớp: ADV_K24

Mức AI: AI-0 (không dùng agent hay công cụ AI). Điền vào chỗ `...`, giữ nguyên các bảng và nhãn.

## Phần A. GET /tasks hôm nay làm gì

Mở terminal trong thư mục `todo-api` của bài này (Git Bash hoặc terminal trong Antigravity), chạy từng lệnh. Cột 2 ghi mã HTTP. Cột 3 ghi các việc trả về theo dạng `#1, #2, #3` (đủ số, theo thứ tự in ra), hoặc mã lỗi (ví dụ `INVALID_JSON`) nếu HTTP là 4xx.

| Lệnh | Mã HTTP | Các việc trả về hoặc mã lỗi |
|---|---|---|
| `node scripts/try-request.js GET /tasks` | 200 | #1, #2, #3, #4, #5, #6 |
| `node scripts/try-request.js GET "/tasks?done=false"` | 200 | #2, #3, #4, #5, #6 |
| `node scripts/try-request.js GET "/tasks?done=maybe"` | 400 | INVALID_QUERY |
| `node scripts/try-request.js GET "/tasks?q=dang nhap"` | 200 | #1, #2, #3, #4, #5, #6 |
| `node scripts/try-request.js GET "/tasks?assignee=3"` | 200 | #1, #2, #3, #4, #5, #6 |

- A6. Hai lệnh cuối cho thấy server hôm nay làm gì với tham số nó không biết (một câu): Server bỏ qua (lờ đi) mọi tham số query không biết, không báo lỗi và vẫn trả HTTP 200 kèm toàn bộ danh sách việc như khi không lọc.

## Phần B. Dữ liệu thật

Mở `todo-api/data/tasks.json`. Ghi số việc theo dạng `#1, #2`.

- B1. Việc có tên chứa "đăng nhập": #1, #5
- B2. Việc chưa có hạn (`due_date` là `null`): #4
- B3. Việc của người phụ trách số 3 (`assignee_id` là 3): #1, #5

## Phần C. Lời người yêu cầu thuộc phần nào

Đọc `requester-notes.md`. Mỗi dòng dưới là một lời đã rút gọn. Cột "Thuộc phần" ghi đúng **một** trong bảy chữ: Ô tìm, Bộ lọc, Lỗi, Dạng phản hồi, Ngoài phạm vi, Cách làm, Không liên quan. Cột cuối viết một câu: lời này sẽ thành gì trong spec (một tiêu chí kiểm điều gì, một dòng Ngoài phạm vi, hay bỏ qua vì sao).

| Số | Lời (rút gọn) | Ai nói | Thuộc phần | Thành gì trong spec |
|---|---|---|---|---|
| 1 | Gõ một phần tên việc là phải ra | Hà | Ô tìm | Thành tiêu chí cho ô tìm: chỉ cần từ khóa là chuỗi con của tên việc (`title`) thì việc đó phải xuất hiện trong kết quả. |
| 2 | Hay gõ không dấu, có lúc để Caps Lock, có lúc thừa dấu cách | Hà | Ô tìm | Thành tiêu chí chuẩn hóa từ khóa tìm kiếm: so khớp không phân biệt dấu tiếng Việt, không phân biệt chữ hoa/thường và bỏ qua khoảng trắng thừa ở đầu, cuối hoặc nhiều khoảng trắng liên tiếp giữa các từ. |
| 3 | Ô tìm chỉ tìm trong tên việc; tìm theo tên người phụ trách để lần sau | Chị Linh | Ngoài phạm vi | Thành một dòng trong mục Ngoài phạm vi (chưa hỗ trợ tìm theo tên người phụ trách ở lần này) và làm rõ phạm vi ô tìm chỉ đối chiếu trên tên việc (`title`). |
| 4 | Lọc theo người phụ trách, xong hay chưa, hạn từ ngày đến ngày; bật nhiều nút thì phải thỏa hết | Hà | Bộ lọc | Thành tiêu chí cho các bộ lọc (`assignee_id`, `done`, khoảng hạn từ ngày đến ngày) và quy tắc kết hợp AND: kết quả chỉ gồm các việc thỏa mãn tất cả bộ lọc đang bật. |
| 5 | Việc chưa đặt hạn thì không tính là việc có hạn trong tuần | Chị Linh | Bộ lọc | Thành tiêu chí biên của bộ lọc theo hạn: các việc có `due_date` là `null` bị loại khỏi kết quả khi có lọc theo khoảng ngày. |
| 6 | Xóa hết chữ trong ô tìm, app vẫn gửi tham số rỗng: hiện cả danh sách | Hà | Ô tìm | Thành tiêu chí biên của ô tìm: khi tham số tìm kiếm có giá trị rỗng (hoặc toàn khoảng trắng) thì không báo lỗi mà bỏ qua điều kiện tìm và trả danh sách như chưa tìm. |
| 7 | Không tìm thấy gì thì trả mảng rỗng | Hà | Dạng phản hồi | Thành tiêu chí dạng phản hồi khi không có việc nào khớp điều kiện tìm/lọc: trả HTTP 200 với mảng rỗng `[]` thay vì báo lỗi 404. |
| 8 | Gửi tham số mà server không hiểu thì báo lỗi | Hà | Lỗi | Thành tiêu chí xử lý lỗi query: khi request chứa tên tham số query không được `GET /tasks` hỗ trợ, server trả HTTP 400 kèm mã lỗi `INVALID_QUERY` thay vì bỏ qua. |
| 9 | Phản hồi giữ nguyên dạng như `GET /tasks` hiện nay | Hà | Dạng phản hồi | Thành tiêu chí tương thích ngược cho dạng phản hồi: `GET /tasks` vẫn trả HTTP 200 là mảng JSON các việc với đủ các trường hiện có (`id`, `title`, `assignee_id`, `due_date`, `done`). |
| 10 | Lần này chưa cần sắp xếp hay chia trang | Chị Linh | Ngoài phạm vi | Thành một dòng trong mục Ngoài phạm vi: chưa làm sắp xếp (sorting) và chia trang (pagination) trong đợt này, giữ nguyên thứ tự danh sách hiện tại. |
| 11 | Chiều nay ai đi lấy bánh sinh nhật cho Bình | An | Không liên quan | Bỏ qua, không đưa vào spec vì đây là tin nhắn sinh hoạt nội bộ, không liên quan đến yêu cầu kỹ thuật của tính năng `GET /tasks`. |

## Phần D. Điều chưa ai nói

Ghi ít nhất 3 điều mà `requester-notes.md` **không** nói nhưng spec phải chốt (agent sẽ hỏi bạn, hoặc bạn tự quyết). Mỗi điều một gạch đầu dòng, viết thành câu hỏi.

- ...
- ...
- ...

## Phần E. Preset quyền (không bắt buộc, chỉ khi đã cài Antigravity)

Mở Settings > General > Global Permissions > Permission preset, ghi preset đang chọn (Request Review, Auto hoặc Turbo): ...

## Tự kiểm trước khi nộp

- [ ] Chạy `node check-sheet.js` (đứng ở thư mục bài, nơi có tệp này): mọi dòng phải là `Đạt`.
- [ ] Phần A khớp đúng điều bạn thấy khi tự chạy lệnh (công cụ cũng chạy lại các lệnh đó để so).
- [ ] Phần C mỗi dòng chỉ một chữ trong bảy chữ đã cho.
- [ ] Phần D là câu hỏi mà `requester-notes.md` thật sự không trả lời.
