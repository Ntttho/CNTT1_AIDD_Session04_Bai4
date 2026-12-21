# Bài 4: Không tin lời "đã xong"

Họ tên: ...
Lớp: ...

## Tình huống

Bạn giao cho agent việc: thêm lệnh `next` vào app Todo. Hợp đồng của lệnh:

- `node todo.js next` in việc chưa xong có số nhỏ nhất theo mẫu `Việc tiếp theo: #<số>: <tên việc>`.
- Không còn việc chưa xong thì in `Không còn việc nào chưa xong.` và thoát bình thường (mã 0).
- Chỉ sửa `todo.js`, không thêm tệp khác, không in gì ngoài mẫu trên.

Agent báo lại trong `bao_cao_agent.txt`. Đây là bài tự đọc và tự chạy thử, không cần Antigravity.

## Tệp có sẵn trong thư mục `ban_giao`

| Tệp | Nội dung |
|---|---|
| `bao_cao_agent.txt` | Lời agent báo sau khi làm xong |
| `diff.txt` | Những dòng agent đã đổi trong `todo.js` |
| `ket_qua_lenh.txt` | Kết quả các lệnh đã chạy trên bản agent giao |
| `truoc/todo.js` | `todo.js` trước khi giao (chạy được) |
| `README.md` | Tệp agent tự thêm vào dự án |
| `sau/todo.js` | `todo.js` agent giao (chạy được; xem `../CHAY_THU.md` để biết gõ lệnh gì) |

## Việc cần làm

**Phần A. Đối chiếu với hợp đồng.** Đọc `diff.txt` và `ket_qua_lenh.txt`, lập bảng. Mỗi dòng là một điều thấy. Cột "Bằng chứng" chép dòng cụ thể (một dòng trong diff hoặc một dòng kết quả). Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ.

| Điều thấy | Bằng chứng | Quyết định | Vì sao |
|---|---|---|---|
| Lệnh `next` được đăng ký. | `+const commands = { add, list, done, next };` | Giữ | Cần để gọi được lệnh mới. |
| Lệnh chọn việc chưa xong có số nhỏ nhất. | `+  const open = data.tasks.filter(t => !t.done).sort((a, b) => a.id - b.id);` | Giữ | Lọc việc chưa xong rồi sắp xếp theo số tăng dần. |
| Kết quả khi còn việc đúng mẫu. | `Việc tiếp theo: #1: Đặt phòng họp` | Giữ | Khớp mẫu hợp đồng và chọn việc số nhỏ nhất. |
| Lệnh in thêm dòng debug. | `+  console.log('DEBUG open =', open.length);` | Loại bỏ | Hợp đồng yêu cầu không in gì ngoài mẫu. |
| Trường hợp không còn việc bị lỗi thay vì in thông báo và thoát mã 0. | `TypeError: Cannot read properties of undefined (reading 'id')` | Sửa | Không có `task` khi danh sách rỗng; phải in `Không còn việc nào chưa xong.` và thoát bình thường. |
| Hàm `listOpen()` được thêm nhưng không dùng. | `+function listOpen() {` | Loại bỏ | `next()` tự lọc việc chưa xong; hàm phụ thừa. |
| Có thêm tệp README ngoài `todo.js`. | `- Thêm tệp README.md giải thích cách dùng ba lệnh cũ và lệnh mới.` | Loại bỏ | Vi phạm yêu cầu chỉ sửa `todo.js`. |

Gợi ý chỗ cần soi: có dòng nào in ra ngoài mẫu hợp đồng không, có tệp hoặc hàm nào thừa không, khi mọi việc đã xong thì lệnh chạy ra sao, lời "test đều qua" của agent có bằng chứng nào trong `ket_qua_lenh.txt` không.

**Phần B. Kết luận.** Trả lại bản này vì lệnh `next` in thêm dòng `DEBUG` ghi ra việc và bị sập khi không còn việc và có thay đổi ngoài phạm vi. nên là chỉ cần gửi agent 'chỉ sửa todo.js bỏ dòng debug và phần thừa, xử lý danh sách rỗng để in đúng "không còn việc nào" rồi thoát mã 0, chạy lại chuổi lệnh trong "chay_thu.md" in ra 2 trường hợp  ' 

Gửi agent: “Chỉ sửa `todo.js`: bỏ dòng debug và phần thừa, xử lý danh sách rỗng để in đúng `Không còn việc nào chưa xong.` rồi thoát mã 0; chạy lại chuỗi lệnh trong `CHAY_THU.md` để kiểm tra cả hai trường hợp.”

## Tự kiểm trước khi nộp

- [x] Mỗi dòng ở Phần A có bằng chứng chép từ tệp, không viết chung chung.
- [x] Cột Quyết định chỉ có ba chữ Giữ / Sửa / Loại bỏ.
- [x] Kết luận nói rõ nhận hay trả lại.
