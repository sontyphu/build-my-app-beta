# Bước 5 - Tự kiểm và tự tối ưu theo vòng lặp

**Mục tiêu:** lỗi thao tác, lỗi giao diện và lỗi tính sai được tìm và sửa trước khi app đến tay người dùng.

## Cần có sẵn
- App chạy trên máy (Bước 4 xong), `dinh-hinh.md`.

## Làm gì
1. **Xin các ca kiểm có đáp án trước khi chạy vòng đầu.** Hỏi người dùng 5 ca, mỗi ca dạng "Khi ..., app phải hiện ...". Dặn họ ghi kết quả nhìn thấy cụ thể: chữ gì, con số nào, nằm ở đâu, màu gì. Người dùng chưa nghĩ ra thì gợi ý 5 tình huống lấy từ quy tắc trong `yeu-cau.md` nhưng để chính họ điền phần kết quả đúng. Không tự tính đáp án bằng app. Người dùng có bảng tính gốc thì xin để so cả bảng.
2. Mỗi vòng làm đủ 5 việc:
   1. Tự bấm thử mọi chức năng và mọi tình huống trong `dinh-hinh.md`, ở cả hai trạng thái: app trống như lần đầu người dùng mở, và app đã có dữ liệu. Trong lúc bấm, đọc mục báo lỗi của trình duyệt (console): mỗi thông báo lỗi là một lỗi phải sửa, kể cả khi màn hình trông vẫn bình thường.
   2. Mở app ở 3 cỡ màn hình: điện thoại rộng 390 điểm ảnh, máy tính bảng 768, máy tính 1440. Chụp màn hình, tìm chỗ bị che, lệch, chữ tràn, chữ bị bẻ dòng vô lý, nút nhỏ hơn 40 điểm ảnh trên điện thoại. Xem ảnh bằng mắt, không chỉ tin phép đo bằng máy.
   3. Chạy các ca kiểm của người dùng, so với kết quả họ đưa.
   4. Kiểm phần dùng để thử không lọt ra app thật: mở app bình thường như người dùng mở, không còn dòng giả lập ngày, dữ liệu mẫu tự nạp hay chữ ghi chú cho người làm.
   5. Sửa mọi lỗi tìm được, ghi vòng này tìm thấy gì, đã sửa gì vào `KIEM-THU-VONG.md`.
3. Sửa xong chạy lại cả vòng, không chỉ chỗ vừa sửa. Dừng khi một vòng không còn lỗi, hoặc sau tối đa 5 vòng.
4. Công cụ của bạn không mở được trình duyệt: nói người dùng mở app ở cỡ điện thoại và máy tính, chụp gửi lại, rồi tự soi ảnh.

## Điểm dừng
- Chờ người dùng đưa 5 ca kiểm (hoặc đồng ý điền đáp án cho các tình huống bạn gợi ý).

## Thế nào là xong
- Một vòng sạch lỗi, hoặc đã chạy 5 vòng và báo rõ lỗi còn lại.
- Báo người dùng: mỗi vòng tìm thấy gì, đã sửa gì, ca kiểm khớp bao nhiêu trên tổng số, đường dẫn ảnh 3 cỡ màn hình. Ghi `tien-do.md`, nói bước tiếp theo là người dùng tự dùng thử.
