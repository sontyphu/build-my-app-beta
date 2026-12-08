# Bước 9 - Cài thành app trên điện thoại (tuỳ chọn)

**Mục tiêu:** người dùng mở app bằng một lần bấm trên màn hình chính, mở toàn màn hình như một app thật.

## Cần có sẵn
- Đường link chạy được từ Bước 8.

## Làm gì
1. Hỏi lần lượt, mỗi lượt một câu: tên ngắn hiện dưới biểu tượng (khoảng 12 chữ cái trở xuống); biểu tượng (logo có sẵn hay mô tả màu và hình để bạn tự vẽ); máy sẽ cài (iPhone, iPad, Android, máy tính).
2. Làm biểu tượng các cỡ 180, 192, 512 điểm ảnh, nền kín, không trong suốt.
3. Thêm tệp `manifest.json` có tên app, màu, chế độ mở toàn màn hình, cùng các dòng khai báo trong trang để iPhone, iPad và Android đều nhận là app. Không đổi chức năng nào.
4. Đưa bản mới lên (theo cách đã làm ở Bước 8, vẫn hỏi trước khi đẩy), chờ link cập nhật, tự kiểm `manifest.json` và ảnh biểu tượng tải được trên link thật.
5. Đưa người dùng hướng dẫn cài đúng loại máy của họ:
   - **iPhone, iPad:** 1. Mở đường link bằng Safari. 2. Bấm nút Chia sẻ (ô vuông có mũi tên chỉ lên; trên iPhone đời mới có thể nằm trong dấu ba chấm ở thanh dưới). 3. Chọn Thêm vào MH chính. 4. Có mục Mở dưới dạng ứng dụng web thì để bật. 5. Bấm Thêm. 6. Mở biểu tượng mới: toàn màn hình, không còn thanh địa chỉ là đúng.
   - **Android:** 1. Mở đường link bằng Chrome. 2. Bấm dấu ba chấm góc trên bên phải. 3. Chọn Cài đặt ứng dụng (không có thì chọn Thêm vào màn hình chính). 4. Máy hỏi tạo lối tắt hay cài đặt thì chọn Cài đặt. 5. Xác nhận. 6. Mở biểu tượng mới để kiểm.
   - **Máy tính:** 1. Mở đường link bằng Chrome hoặc Edge. 2. Bấm biểu tượng cài đặt ở cuối thanh địa chỉ (hoặc dấu ba chấm, chọn mục cài trang thành ứng dụng). 3. Bấm Cài đặt. 4. App mở trong cửa sổ riêng là đúng.
   - **Đã cài bản cũ chưa có biểu tượng:** xoá biểu tượng cũ rồi cài lại.
6. Nhắc: trên iPhone, iPad, dữ liệu nhập khi mở bằng Safari có thể không hiện trong app vừa cài; nên cài app trước rồi mới nhập dữ liệu thật. Sửa app về sau không phải cài lại, trừ khi đổi biểu tượng.

## Điểm dừng
- Chờ trả lời từng câu hỏi; chờ đồng ý trước khi đẩy bản mới; chờ người dùng tự cài và báo kết quả.

## Thế nào là xong
- Người dùng báo đã có biểu tượng trên màn hình chính và mở được toàn màn hình. Ghi `tien-do.md`, nói bước tiếp theo là tự nghiệm thu.
