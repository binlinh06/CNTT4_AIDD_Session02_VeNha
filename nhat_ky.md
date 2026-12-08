# Nhật ký giao việc: màn hình việc theo trạng thái

Mỗi lượt gửi yêu cầu cho agent (phần A, B, C) ghi một dòng; cột Lượt đánh số 1, 2, 3... theo thứ tự gửi. Phần D tự làm: ghi một dòng, cột Lượt ghi `-`, cột Chế độ ghi `Không dùng agent`.

| Lượt | Phần | Commit trước khi giao | Chế độ | Tệp agent đổi | Kết quả npm test | Quyết định | Lý do và bằng chứng |
|---|---|---|---|---|---|---|---|
| 1 | A | `7bba674` | Hỏi trước (Manual) | `src/filters.js` | tests 14, pass 7, fail 7 | Giữ | Diff chỉ sửa thân hàm `filterByStatus` ở `src/filters.js` (+4/-1 dòng), không đụng hàm cũ hay tệp khác; 3/3 test phần A và 4/4 test cũ qua; thử `node -e` với `' Done '` ra `['T3']`, không truyền/`null`/`123` trả mảng mới 6 việc, dữ liệu xấu (`done: 'false'`, `1`, thiếu `done`) được tính là chưa xong |

## Yêu cầu đã gửi

Chép nguyên văn từng yêu cầu đã gửi cho agent, mỗi lượt một mục `### Lượt n`.

### Lượt 1

Chỉ sửa hàm `filterByStatus(tasks, status)` trong tệp `src/filters.js`, không sửa các hàm khác và không sửa hay thêm tệp nào khác. Yêu cầu nghiệp vụ:
- Quy ước đã xong: chỉ khi `done === true`; mọi giá trị khác (`false`, `'false'`, `1`, không có trường `done`) là chưa xong.
- Trả các việc theo `status`: `'all'` lấy mọi việc, `'active'` lấy việc chưa xong, `'done'` lấy việc đã xong.
- Chuẩn hóa `status` bằng cách bỏ khoảng trắng hai đầu và không phân biệt hoa thường (ví dụ `' Done '` hiểu là `'done'`). Mọi giá trị khác ba giá trị trên, kể cả không truyền, `null`, số thì trả toàn bộ danh sách, không báo lỗi.
- Luôn trả về một mảng mới, giữ nguyên thứ tự và không làm thay đổi danh sách hay từng việc đầu vào.
