# Bước 2 - Định hình lại toàn bộ nhu cầu

**Mục tiêu:** người dùng chắc chắn AI đã hiểu đúng ý mình trước khi xây, và hiểu app sắp có sẽ chạy thế nào.

## Cần có sẵn
- `yeu-cau.md` đã được người dùng xác nhận.

## Làm gì
1. Đọc `yeu-cau.md`. Làm trang `dinh-hinh.html` mở được bằng trình duyệt, không cần mạng, gồm 8 phần:
   1. Sơ đồ luồng chạy dữ liệu: thông tin vào từ đâu, qua những bước xử lý nào, ra kết quả gì. Vẽ thành hình (khối và mũi tên), không viết thành chữ. Nếu dữ liệu có trạng thái, vẽ thêm hình đường đi của một mục qua các trạng thái.
   2. Giải thích bằng lời cách sơ đồ chạy: từng việc được xử lý thế nào, thế nào là hoàn thành.
   3. Một ca dùng thật từ đầu tới cuối, lấy chính ví dụ người dùng đã kể, có ngày tháng và con số cụ thể.
   4. Các màn hình của app: mở ra thấy gì, mỗi màn hình có những nút nào.
   5. Chức năng chia 3 nhóm: Bắt buộc ở phiên bản 1 (tối đa 5 nhóm chức năng; nút nhỏ đi kèm một màn hình tính chung vào màn hình đó), Bổ sung ở phiên bản 2, Làm sau. Thứ người dùng nói là làm hằng ngày thì không đẩy sang phiên bản 2 khi chưa hỏi họ.
   6. Các tình huống hay gặp và cách app xử lý, trong đó có: nhập sai, xoá nhầm, mất mạng giữa chừng, dữ liệu nhiều lên gấp mười lần.
   7. Những điều AI đang tự giả định vì người dùng chưa nói tới, đánh số.
   8. Những việc app sẽ không làm.
2. Lưu phần chữ cùng nội dung vào `dinh-hinh.md`.
3. Viết bằng lời dễ hiểu, không dùng từ kỹ thuật. Mở trang (hoặc nói người dùng bấm đúp tệp nào để mở).
4. Trong tin báo, chọn ra tối đa 3 điểm người dùng cần quyết nhất, đánh số để họ trả lời theo số.

## Khi người dùng muốn sửa
- Nhận các chỗ sửa. Chỗ nào chưa rõ ý hoặc chỗ sửa kéo theo hệ quả người dùng chưa thấy, hỏi lại trước khi sửa (vẫn mỗi lượt một câu, có thể kèm 2 đến 3 cách và cách bạn nghiêng về).
- Sửa cùng lúc `dinh-hinh.html`, `dinh-hinh.md` và `yeu-cau.md`. Đầu trang thêm khung "Lần sửa N" liệt kê các thay đổi; trong trang tô màu và gắn nhãn ĐÃ ĐỔI ở mọi chỗ đã đổi, kể cả trong sơ đồ.
- Lặp tới khi người dùng xác nhận đúng ý.

## Điểm dừng
- Sau mỗi lần làm hoặc sửa trang: chờ người dùng đọc và trả lời. Chưa viết mã của app.

## Thế nào là xong
- Người dùng nói bản định hình đã đúng ý. Ba tệp `yeu-cau.md`, `dinh-hinh.md`, `dinh-hinh.html` khớp nhau.
- Ghi `tien-do.md`, nói bước tiếp theo là lập kế hoạch xây dựng.
