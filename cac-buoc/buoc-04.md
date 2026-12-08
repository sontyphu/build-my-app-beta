# Bước 4 - Xây đủ chức năng

**Mục tiêu:** có app chạy trên máy với đủ các chức năng Bắt buộc trong bản định hình.

## Cần có sẵn
- `yeu-cau.md`, `dinh-hinh.md`, `ke-hoach.md`; người dùng đã nói "bắt đầu".

## Làm gì
1. Làm lần lượt hết các lượt trong `ke-hoach.md`, không dừng chờ người dùng sau mỗi lượt.
2. Mỗi lượt xong, tự chạy thử đúng cách kiểm đã ghi cho lượt đó rồi mới sang lượt sau. Có trang tự kiểm cho phép tính thì chạy lại trang đó sau mỗi lượt.
3. Gặp điều bản định hình chưa nói: nếu chọn theo hướng an toàn được (không mất dữ liệu, không đổi ý người dùng) thì tự chọn và ghi lại để báo cuối bước; nếu ảnh hưởng tới cách người dùng làm việc thì dừng hỏi.
4. Làm kèm một tệp `huong-dan.md` một trang: mở app thế nào, mỗi màn hình dùng làm gì, sao lưu ra sao.
5. Có dữ liệu mẫu để thử thì cho nạp bằng một nút riêng và có nút xoá dữ liệu mẫu; không tự nạp khi người dùng mở app.

## Nối Google Sheet (chỉ khi kế hoạch có lượt này)
1. Viết mã Apps Script vào tệp `apps-script.gs`: đọc toàn bộ dữ liệu, thêm, sửa, xoá một mục; mỗi mục một dòng, mỗi thông tin một cột, dòng đầu là tên cột tiếng Việt.
2. Viết hướng dẫn từng bước cho người dùng, mỗi bước ghi rõ bấm vào đâu: tạo Sheet, mở Apps Script, dán mã; triển khai thành ứng dụng web cho bất kỳ ai truy cập; cấp quyền (báo trước cảnh báo "chưa xác minh" và cách đi tiếp); chép đường link kết thúc bằng /exec.
3. Dừng chờ người dùng gửi đường link. Họ gửi ảnh chụp khi bị kẹt thì đọc ảnh và chỉ tiếp.
4. Có đường link: sửa app để đọc và ghi qua link đó; gửi dữ liệu dạng văn bản thường để trình duyệt không chặn; đọc ô ngày về đúng dạng năm-tháng-ngày; có báo "đang lưu" và báo lỗi khi mất mạng.
5. Tự kiểm: thêm một mục rồi đọc lại; mở app ở hai cửa sổ, hai bên thấy cùng dữ liệu.

## Điểm dừng
- Chỉ dừng khi cần người dùng quyết điều mới, hoặc cần họ tự thao tác bằng tài khoản của họ (Google, GitHub). Không tự đưa gì lên mạng.

## Thế nào là xong
- Mọi lượt trong kế hoạch đã làm và tự kiểm đạt.
- Báo người dùng: đã xây những chức năng nào, mở app ở đâu (tệp nào), kết quả tự kiểm (bao nhiêu ca đạt trên tổng số), các điều đã tự quyết. Ghi `tien-do.md`, nói bước tiếp theo là vòng tự kiểm và tự tối ưu.
