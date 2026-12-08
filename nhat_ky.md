# Nhật ký giao việc: màn hình việc theo trạng thái

Mỗi lượt gửi yêu cầu cho agent (phần A, B, C) ghi một dòng; cột Lượt đánh số 1, 2, 3... theo thứ tự gửi. Phần D tự làm: ghi một dòng, cột Lượt ghi `-`, cột Chế độ ghi `Không dùng agent`.

| Lượt | Phần | Commit trước khi giao | Chế độ | Tệp agent đổi | Kết quả npm test | Quyết định | Lý do và bằng chứng |
|---|---|---|---|---|---|---|---|
| 1 | A | `7bba674` | Hỏi trước (Manual) | `src/filters.js` | tests 14, pass 7, fail 7 | Giữ | Diff chỉ sửa thân hàm `filterByStatus` ở `src/filters.js` (+4/-1 dòng), không đụng hàm cũ hay tệp khác; 3/3 test phần A và 4/4 test cũ qua; thử `node -e` với `' Done '` ra `['T3']`, không truyền/`null`/`123` trả mảng mới 6 việc, dữ liệu xấu (`done: 'false'`, `1`, thiếu `done`) được tính là chưa xong |
| 2 | B | `4a5f391` | Hỏi trước (Manual) | `src/report.js` | tests 14, pass 9, fail 5 | Giữ | Diff chỉ thêm thân hàm `countOverdueByAssignee` trong `src/report.js` (+26/-1 dòng), dùng ngày theo giờ máy (`getFullYear`/`getMonth`/`getDate`) tránh lệch múi giờ; 2/2 test phần B cùng test phần A và test cũ qua; thử `node -e` lúc 00:30 ngày 08/12 ra `{ Nam: 2, Linh: 1, 'Chưa giao': 1 }`, không có việc quá hạn ra `{}`, dữ liệu xấu (`done: 'false'`, `1`, tên nhiều khoảng trắng, `due` rỗng/thiếu) đúng quy tắc, `now` không hợp lệ ném đúng lỗi `Thời điểm không hợp lệ` |
| 3 | C | `4357d3a` | Hỏi trước (Manual) | `src/tasks.js` | tests 14, pass 12, fail 2 | Giữ | Diff chỉ sửa thân hàm `renameTask` trong `src/tasks.js` (+14/-1 dòng), giữ nguyên `tasks` và `markDone`; 3/3 test phần C cùng các phần trước và test cũ qua; thử `node -e` với chuỗi 60 ký tự có khoảng trắng hai đầu cho kết quả hợp lệ và không đổi mảng gốc, chuỗi toàn dấu cách/`null`/`123` ném `Tiêu đề phải là chuỗi khác rỗng`, chuỗi 61 ký tự ném `Tiêu đề tối đa 60 ký tự`, mã `T99` ném `Không có việc T99` |
| - | D | `26e8ad3` | Không dùng agent | `src/tabs.js` | tests 14, pass 14, fail 0 | Giữ | Tự viết thân hàm `renderTabs` trong `src/tabs.js` (+16/-1 dòng), đếm việc đã xong theo `done === true`; toàn bộ 14/14 test qua; thử `node -e` với `'ACTIVE'` ra `Tất cả (6) · [Đang làm (5)] · Đã xong (1)`, `' DoNe '` chọn Đã xong, không truyền/`null`/`123` mặc định chọn Tất cả, dữ liệu xấu (`'false'`, `1`, thiếu `done`) được đếm vào Đang làm |

## Yêu cầu đã gửi

Chép nguyên văn từng yêu cầu đã gửi cho agent, mỗi lượt một mục `### Lượt n`.

### Lượt 1

Chỉ sửa hàm `filterByStatus(tasks, status)` trong tệp `src/filters.js`, không sửa các hàm khác và không sửa hay thêm tệp nào khác. Yêu cầu nghiệp vụ:
- Quy ước đã xong: chỉ khi `done === true`; mọi giá trị khác (`false`, `'false'`, `1`, không có trường `done`) là chưa xong.
- Trả các việc theo `status`: `'all'` lấy mọi việc, `'active'` lấy việc chưa xong, `'done'` lấy việc đã xong.
- Chuẩn hóa `status` bằng cách bỏ khoảng trắng hai đầu và không phân biệt hoa thường (ví dụ `' Done '` hiểu là `'done'`). Mọi giá trị khác ba giá trị trên, kể cả không truyền, `null`, số thì trả toàn bộ danh sách, không báo lỗi.
- Luôn trả về một mảng mới, giữ nguyên thứ tự và không làm thay đổi danh sách hay từng việc đầu vào.

### Lượt 2

Chỉ sửa hàm `countOverdueByAssignee(tasks, now)` trong tệp `src/report.js`, không sửa hay thêm tệp nào khác, không dùng thư viện ngoài. Yêu cầu nghiệp vụ:
- Trả về đối tượng có khóa là tên người phụ trách và giá trị là số việc quá hạn tại thời điểm `now`; chỉ giữ người có ít nhất 1 việc quá hạn, không ai thì trả `{}`.
- Việc quá hạn là việc chưa xong (`done !== true`, tức `'false'`, `1`, thiếu `done` đều là chưa xong) và có `due` dạng `YYYY-MM-DD` nhỏ hơn hẳn ngày của `now` theo giờ máy (hạn đúng ngày hôm nay chưa quá hạn; `due` là `null`, chuỗi rỗng hoặc thiếu trường `due` thì bỏ qua).
- Tên người phụ trách bỏ khoảng trắng hai đầu; nếu rỗng, `null` hoặc thiếu trường `assignee` thì ghi là `'Chưa giao'`.
- Kiểm tra `now`: phải dùng đúng `now` truyền vào và đúng ở mọi múi giờ; nếu `now` không phải đối tượng `Date` hợp lệ thì ném `Error('Thời điểm không hợp lệ')`. Không làm thay đổi danh sách hay việc đầu vào.

### Lượt 3

Chỉ sửa hàm `renameTask(list, id, newTitle)` trong tệp `src/tasks.js`, giữ nguyên dữ liệu `tasks` và hàm `markDone`, không sửa hay thêm tệp nào khác. Yêu cầu nghiệp vụ:
- Trả về danh sách mới trong đó việc có mã `id` mang tiêu đề mới đã bỏ khoảng trắng hai đầu (`trim()`), các trường khác của việc đó và các việc khác giữ nguyên; không làm thay đổi danh sách gốc hay bất kỳ đối tượng việc nào trong `list`.
- Kiểm tra dữ liệu nhập và ném `Error` đúng nguyên văn thông báo (danh sách gốc vẫn không đổi):
  - Nếu `newTitle` không phải chuỗi hoặc rỗng sau khi bỏ khoảng trắng hai đầu: `Tiêu đề phải là chuỗi khác rỗng`.
  - Nếu dài hơn 60 ký tự sau khi bỏ khoảng trắng hai đầu: `Tiêu đề tối đa 60 ký tự`.
  - Nếu không tồn tại việc có mã `id`: `Không có việc ${id}` (ví dụ `Không có việc T9`).
