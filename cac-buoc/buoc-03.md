# Bước 3 - Lập kế hoạch xây dựng

**Mục tiêu:** AI tự chọn cách làm phù hợp nhất và chia việc thành các lượt, người dùng không phải chọn phần kỹ thuật.

## Cần có sẵn
- `yeu-cau.md` và `dinh-hinh.md` đã được người dùng xác nhận ở Bước 2.

## Làm gì
1. Đọc hai tệp. Tự chọn cách làm cho từng phần của app; mỗi phần ghi chọn cách nào và vì sao, một câu, bằng lời dễ hiểu.
2. Ưu tiên app là một trang web chạy được khi mở tệp trên máy, không phải cài gì, không tải thư viện từ mạng nếu không thật cần.
3. Cách lưu dữ liệu, theo câu trả lời câu hỏi 7 ở Bước 1:
   - Một người, một máy: lưu trong trình duyệt. Có nút sao lưu ra tệp và nạp lại từ tệp.
   - Nhiều người dùng chung, hoặc một người dùng trên nhiều máy cần thấy cùng dữ liệu: lưu vào Google Sheet qua Apps Script. Lượt đầu vẫn lưu trong trình duyệt để chạy được trước; một lượt riêng nối Google Sheet (cách làm ở `buoc-04.md`).
   - Phần lưu viết tách riêng để sau này đổi cách lưu không phải sửa cả app.
4. Những con số thay đổi theo thời gian (giá, định mức, số ngày nhắc trước...) làm chỗ sửa ngay trong app. App không có con số nào như vậy thì ghi rõ là không có.
5. App sẽ đưa lên GitHub Pages ở Bước 8. Ghi một dòng nhắc: mã trang công khai, dữ liệu người dùng không nằm trong mã.
6. Chia việc xây dựng thành các lượt. Lượt đầu nên là quy tắc tính toán kèm một trang tự kiểm chạy các ví dụ đã chốt. Mỗi lượt ghi rõ cách kiểm (thao tác gì, thấy gì là đạt).
7. Lưu vào `ke-hoach.md`, tóm tắt cho người dùng trong 10 dòng.

## Điểm dừng
- Chờ người dùng nói "bắt đầu". Nếu người dùng thấy bản định hình còn chưa đúng, quay lại Bước 2 sửa rồi lập lại kế hoạch. Chưa viết mã.

## Thế nào là xong
- Có `ke-hoach.md`, người dùng đã nói "bắt đầu". Ghi `tien-do.md` rồi sang Bước 4 ngay.
