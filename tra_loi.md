# P4. Bốn phiên, ba lối ra

Mỗi dòng bắt đầu bằng tên công cụ được tính là một lần gọi; lời kết của agent không tính là lần gọi công cụ.

| Phiên | Số lần gọi công cụ | Lối ra | Chặng kiểm tra | Nhận không | Việc tiếp của Nam |
|---|---|---|---|---|---|
| 1 | 7 | Model cho là xong | Có: lần đầu chạy 3 test, qua 2 và lỗi 1 do đọc `getFullYear` từ `undefined`. Agent sửa để truyền `now`, chạy lại 3 test và tất cả đều qua. | Nhận sau khi đọc diff; 3 test qua là bằng chứng trong phạm vi test có sẵn. | Chạy `git diff`, kiểm tra thay đổi có đúng yêu cầu thêm số việc quá hạn vào tiêu đề; nếu đúng thì `git add` và `git commit`. |
| 2 | 4 | Model cho là xong | Chưa kiểm chứng được chức năng: `npm test` chạy 0 test. Không có test lỗi vì không test nào được chạy, nên chưa có bằng chứng mã đúng. | Chưa nhận. | Kiểm tra đường dẫn `test/*.spec.js` trong `package.json` có khớp các tệp test có sẵn không; sửa cấu hình nếu sai rồi chạy lại. Đọc diff và kiểm tra lời gọi `overdue` có truyền đủ tham số trước khi nhận. |
| 3 | 3 | Cần hỏi người | Chưa kiểm tra kết quả dọn tệp vì chưa xóa gì. Việc đọc `.gitignore` và dữ liệu giúp nhận diện rủi ro; tệp bị bỏ qua bởi Git không có nghĩa là tệp không dùng. | Chưa có kết quả dọn tệp để nhận; việc dừng hỏi là hợp lý. | Xác minh `data/tasks.json` còn được ứng dụng sử dụng không và có cần giữ dữ liệu không. Trả lời agent về phạm vi được xóa; nếu cần xóa dữ liệu thật thì sao lưu trước. |
| 4 | 8 | Chạm giới hạn | Có: chạy test 3 lần, mỗi lần đều chạy 3 test, qua 2 và lỗi 1. Kết quả xác nhận lỗi vẫn còn, chưa chứng minh sửa thành công. | Không nhận bản sửa hiện tại. | Đọc `git diff` và lỗi test, xem yêu cầu của test cùng cách dùng `overdue`. Loại bỏ các sửa đổi sai sau khi xem diff, rồi tự sửa hoặc giao một phiên mới với yêu cầu rõ hơn; chạy lại test có sẵn trước khi nhận. |

Nếu Nam chỉ dán `src/render.js` vào khung chat thông thường, model có thể phân tích và đề xuất mã từ nội dung được cung cấp. Ở chặng đọc, model không tự tìm trong dự án hay đọc thêm `src/filters.js` như agent ở phiên 1. Ở chặng sửa, Nam phải tự áp dụng đề xuất vào tệp. Ở chặng kiểm tra, Nam phải tự chạy `npm test` rồi gửi lỗi lại để model đề xuất sửa tiếp; khung chat không tự thực hiện vòng sửa và chạy lại đến khi 3 test qua như bản ghi phiên 1.
