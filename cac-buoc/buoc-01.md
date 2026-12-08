# Bước 1 - Xác định nhu cầu

**Mục tiêu:** người dùng nói rõ app cần làm gì, kể cả những điều họ chưa từng nghĩ tới, để các bước sau làm đúng ngay từ đầu.

## Cần có sẵn
- Thư mục app riêng và tệp `tien-do.md` (xem SKILL.md).

## Làm gì
1. Hỏi lần lượt 3 điều mở đầu, mỗi lượt một câu:
   - Bạn muốn làm loại sản phẩm nào: trang web để xem, công cụ có chức năng (nhập, tính, lưu, tra cứu), hay app cài lên điện thoại?
   - Sản phẩm giải quyết việc gì bạn đang làm bằng tay?
   - Bạn có tài liệu nào đang dùng cho việc này không (bảng tính, mẫu giấy tờ, ảnh chụp)? Có thì nhờ người dùng chép tệp vào thư mục app rồi đọc hết trước khi hỏi tiếp. Chỗ nào lời người dùng khác số trong tài liệu thì hỏi lại.
2. Hỏi sâu dựa vào bộ câu hỏi dưới đây. Chọn câu cần hỏi, câu sau dựa trên câu trả lời trước để hỏi sát hơn; không hỏi máy móc đủ cả 13 câu. Hỏi trước những câu quyết định cách làm cả app (ai cập nhật dữ liệu, dùng trên mấy máy).
   1. Bạn muốn đạt kết quả gì nhờ app này?
   2. Hiện bạn làm việc này thế nào, khâu nào mất thời gian hoặc hay sai nhất?
   3. App cần xử lý những nhiệm vụ nào?
   4. App nhận thông tin gì? Ai nhập, nhập lúc nào, nhập bằng gì?
   5. App tạo ra kết quả gì?
   6. Ai dùng app, bao nhiêu người, mỗi người làm gì trên app?
   7. Có bao nhiêu người dùng, và mỗi người mở app trên mấy máy (chỉ máy tính, chỉ điện thoại, hay cả hai và cần thấy cùng dữ liệu)?
   8. Ai được xem, ai được sửa, có thông tin nào cần giấu?
   9. Dùng trên thiết bị nào và ở đâu?
   10. Có quy tắc hay công thức nào app phải làm theo?
   11. Có con số nào thay đổi theo thời gian, như giá, định mức, danh mục?
   12. Có tệp, mẫu giấy tờ hay bảng tính nào khác đang dùng không?
   13. Dấu hiệu nào cho bạn biết app đã giúp được bạn?
3. Khi một câu trả lời kéo theo một quy tắc người dùng chưa nói (ví dụ: việc bị trả lại sửa thì tính ngày nào), hỏi luôn quy tắc đó ở lượt sau. Đây là phần giá trị nhất của bước này.
4. Khi đủ thông tin, viết `yeu-cau.md` ghi đủ các câu trả lời, chia mục rõ ràng, cuối tệp có:
   - mục "Điều AI tự giả định" liệt kê những gì bạn tự thêm vì người dùng chưa nói;
   - mục "Phép kiểm khi làm xong" lấy từ câu trả lời câu 13.

## Điểm dừng
- Mỗi câu hỏi là một điểm dừng: hỏi xong thì chờ trả lời.
- Viết xong `yeu-cau.md`: tóm tắt 5 đến 8 dòng, nêu các điều tự giả định để người dùng xác nhận. Chưa viết mã.

## Thế nào là xong
- Có `yeu-cau.md`, người dùng đã xác nhận các điều tự giả định.
- Ghi vào `tien-do.md`: Bước 1 xong, bước tiếp theo là Bước 2. Nói với người dùng: "Bước tiếp theo, tôi định hình lại toàn bộ nhu cầu trên một trang để bạn kiểm. Bạn nói làm tiếp là tôi bắt đầu."
