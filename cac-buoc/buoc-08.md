# Bước 8 - Đưa lên mạng

**Mục tiêu:** có một đường link gửi được cho người khác, và có bản lưu để sửa tiếp khi máy hỏng.

## Cần có sẵn
- App đã qua Bước 6 (Bước 7 là tuỳ người dùng).

## Làm gì
1. Hỏi người dùng đang dùng máy Windows hay Mac, và đã có tài khoản GitHub chưa. Chưa có thì hướng dẫn họ tự tạo; bạn không tạo tài khoản thay họ.
2. Nói trước 2 điều rồi hỏi họ muốn tự làm theo hướng dẫn hay để bạn làm:
   - Với gói GitHub miễn phí, ai có đường link cũng mở được app và xem được mã bên trong. Không để mật khẩu, khoá, dữ liệu khách hàng trong mã.
   - Dữ liệu đã nhập khi mở app bằng tệp trên máy không tự sang bản trên mạng. Dữ liệu dùng thật nhập ở đường link chính thức; cần chuyển thì dùng nút sao lưu: xuất ở bản trên máy, nạp lại ở bản trên mạng.
3. Người dùng tự làm: viết hướng dẫn từng bước đúng với máy của họ, mỗi bước ghi bấm vào đâu và thế nào là xong. Bốn việc, làm hết bằng trình duyệt, không cần cài gì:
   1. Vào github.com, bấm nút dấu cộng góc trên bên phải, chọn New repository. Đặt tên không dấu không khoảng trắng, để chế độ Public, bấm Create repository.
   2. Ở trang kho vừa tạo, bấm chữ uploading an existing file, kéo thả tất cả tệp của app vào, rồi bấm Commit changes.
   3. Vào thẻ Settings, cột trái chọn Pages, mục Branch chọn main và thư mục /(root), bấm Save.
   4. Chờ vài phút rồi tải lại trang Pages, đường link hiện ra ở đầu trang.
4. Người dùng để bạn làm: chỉ làm khi họ đã đồng ý rõ ràng.
   - **Trước hết kiểm máy có công cụ dòng lệnh GitHub chưa**, chạy thử `gh --version`. Phần lớn máy không có.
   - Có công cụ đó và máy đã đăng nhập: tạo kho, đẩy mã, bật GitHub Pages.
   - Không có: đừng bảo họ đi cài. Làm một trong hai cách, hỏi họ chọn: bạn thao tác trên trình duyệt đang đăng nhập GitHub của họ nếu công cụ của bạn điều khiển được trình duyệt; hoặc họ tự làm 4 việc ở mục 3, bạn đọc hướng dẫn cho họ từng bước và chờ sau mỗi bước.
   - Kho đã tạo rồi, lần sau đưa bản mới lên thì chỉ cần kéo thả tệp đã sửa vào kho và bấm Commit changes, không phải làm lại từ đầu.
5. Chờ đường link cập nhật (có lúc vài phút), rồi tự mở đường link thật để kiểm: app mở được, không lỗi, đúng bản mới nhất. Có lúc trang không cập nhật mà không báo: so nội dung trên link với tệp trên máy.

## Điểm dừng
- Chờ người dùng đồng ý trước khi đưa bất cứ thứ gì lên GitHub.
- Cần họ đăng nhập hoặc bấm xác nhận trên GitHub: dừng chờ họ làm.

## Thế nào là xong
- Có đường link chạy được, đã kiểm trên link thật. Nhắc người dùng mở link trên điện thoại và nhờ một người khác dùng thử. Ghi đường link vào `tien-do.md`, nói bước tiếp theo (tuỳ chọn) là cài thành app trên điện thoại.
