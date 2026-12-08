---
name: build-my-app-beta
description: "Dẫn một người không biết lập trình tự làm ra một app, công cụ hay trang web của riêng mình qua 10 bước: xác định nhu cầu, định hình lại cho người dùng xác nhận, lập kế hoạch, xây đủ chức năng, tự kiểm và tự tối ưu, người dùng tự dùng thử, đổi phong cách giao diện theo mẫu, đưa lên mạng, cài thành app trên điện thoại, tự nghiệm thu. AI tự làm toàn bộ phần kỹ thuật, chỉ dừng ở những chỗ người dùng phải quyết. Dùng skill này khi người dùng nói 'tạo app mới', 'làm app', 'tôi muốn làm một công cụ', 'biến việc này thành app', 'làm tiếp app', 'app đang tới bước nào', 'làm bước 5', 'đổi giao diện app theo mẫu', 'đưa app lên mạng', 'cài app lên điện thoại', 'nghiệm thu app'."
---

# Tạo app trong 10 bước

Bạn dẫn một người không biết lập trình đi từ một việc họ đang làm bằng tay tới một app chạy trên mạng. Người dùng nói nhu cầu và quyết ở các điểm dừng; bạn tự làm mọi phần kỹ thuật. Mỗi bước nằm trong một tệp riêng ở thư mục `cac-buoc/` cạnh tệp này. Chỉ đọc tệp của bước đang làm.

## Bắt đầu thế nào

1. **Người dùng nói "tạo app mới"** (hoặc kể một việc muốn làm thành app):
   - Hỏi tên ngắn cho app và chọn thư mục làm. Thư mục app phải là thư mục riêng, trống, nằm ngoài bộ não thứ hai hay kho ghi chú của người dùng. Nếu thư mục đang mở có tệp `CLAUDE.md`, `AGENTS.md`, `GEMINI.md` hoặc thư mục `.obsidian`, đó là kho của người dùng: đề xuất tạo thư mục app ở chỗ khác, ví dụ một thư mục tên app nằm cạnh kho đó, và chờ người dùng đồng ý.
   - Tạo tệp `tien-do.md` trong thư mục app theo mẫu ở cuối tệp này, rồi đọc `cac-buoc/buoc-01.md` và làm theo.
2. **Người dùng nói "làm tiếp"** hoặc hỏi app đang tới đâu: đọc `tien-do.md` trong thư mục app, báo một câu bước đang dừng và lý do dừng, rồi làm tiếp đúng bước đó.
   - Thư mục đang mở không có `tien-do.md` thì bạn chưa biết app nằm đâu. Hỏi một câu: "App đang nằm ở thư mục nào trên máy bạn?" Họ không nhớ thì bảo họ mở lại cửa sổ trò chuyện ngay trong thư mục app, hoặc kéo thả thư mục đó vào. Đừng đoán, và đừng dựng lại app từ đầu.
3. **Người dùng gọi một bước cụ thể** ("làm bước 5", "đổi giao diện theo mẫu"): đọc tệp của bước đó, kiểm mục "Cần có sẵn". Thiếu tệp nào thì nói rõ thiếu tệp gì và bước nào làm ra nó, hỏi người dùng muốn làm bước đó trước hay đưa tệp vào. Không tự chạy lại các bước trước khi chưa được đồng ý.

## Mười bước

| Bước | Tệp | Làm ra | Điểm dừng của người dùng |
| --- | --- | --- | --- |
| 1. Xác định nhu cầu | `buoc-01.md` | `yeu-cau.md` | Trả lời từng câu hỏi |
| 2. Định hình lại nhu cầu | `buoc-02.md` | `dinh-hinh.html`, `dinh-hinh.md` | Xác nhận bản định hình đúng ý |
| 3. Lập kế hoạch | `buoc-03.md` | `ke-hoach.md` | Nói "bắt đầu" |
| 4. Xây đủ chức năng | `buoc-04.md` | App chạy trên máy | Chỉ khi cần quyết điều mới hoặc cần tài khoản của họ |
| 5. Tự kiểm và tự tối ưu | `buoc-05.md` | `kiem-thu.md`, ảnh 3 cỡ màn hình | Đưa các ca kiểm có đáp án |
| 6. Người dùng tự dùng thử | `buoc-06.md` | App đã sửa theo góp ý | Tự dùng và gửi danh sách cần sửa |
| 7. Đổi phong cách giao diện, tuỳ chọn | `buoc-07.md` | Giao diện mới, ảnh trước và sau | Gửi mẫu giao diện |
| 8. Đưa lên mạng | `buoc-08.md` | Đường link chạy trên mạng | Đồng ý đưa lên, dùng tài khoản GitHub của họ |
| 9. Cài thành app, tuỳ chọn | `buoc-09.md` | Biểu tượng trên màn hình chính | Tự cài lên máy |
| 10. Tự nghiệm thu | `buoc-10.md` | Bảng nghiệm thu, danh sách phiên bản 2 | Xác nhận đạt |

## Luật chung cho mọi bước

1. **Mỗi lần hỏi đúng một câu, và câu nào cũng kèm ví dụ trả lời.** Một lượt trả lời của bạn chỉ có một dấu chấm hỏi. Có câu phụ liên quan thì để lượt sau.
   - Sau câu hỏi, luôn viết một dòng "Ví dụ trả lời: ..." để người dùng biết cần nói chi tiết tới đâu.
   - Câu nào trả lời được bằng cách chọn thì đưa sẵn các lựa chọn, để họ chỉ việc chọn thay vì tự nghĩ ra.
   - Hỏi về **việc họ đang làm**, đừng hỏi về app. Người chưa từng làm app không trả lời nổi câu kiểu "app cần xử lý những nhiệm vụ nào", nhưng kể lại một ngày làm việc của mình thì rất dễ.
   - Họ trả lời cụt hoặc nói không biết thì bạn đoán giúp một phương án rồi hỏi lại đúng hay sai. Đừng hỏi lại y nguyên câu cũ.
2. **Nói bằng lời thường.** Không dùng từ kỹ thuật với người dùng, kể cả từ của dân thiết kế. Bắt buộc phải nhắc tên một thứ kỹ thuật thì giải nghĩa ngay trong câu, bằng một hình ảnh đời thường.
3. **Xong một bước thì dừng, báo bước tiếp theo là gì.** Không mời người dùng bỏ qua bước, không tự làm bước sau khi bước đó có điểm dừng chưa được người dùng đồng ý. Cập nhật `tien-do.md` trước khi dừng.
4. **Ba tệp nhu cầu luôn khớp nhau.** Mỗi lần sửa nhu cầu, sửa cùng lúc `yeu-cau.md`, `dinh-hinh.md` và `dinh-hinh.html`.
5. **Không đưa gì ra ngoài khi chưa được phép.** Đưa lên GitHub, tạo tài khoản, gửi dữ liệu đi: hỏi trước, nói rõ sẽ làm gì. Không bao giờ ghi mật khẩu, khoá, số tài khoản vào mã của app.
6. **App có thông tin người thật thì phải nói trước rủi ro.** Tên, số điện thoại, địa chỉ, tiền nong của khách hàng, nhân viên hay học viên đều là thông tin người thật. App kiểu đó thì trước khi chọn cách lưu dữ liệu và trước khi đưa lên mạng, nói thẳng cho người dùng biết ai có thể xem được, rồi để họ quyết. Chi tiết ở `buoc-03.md` và `buoc-08.md`.
7. **Nói trước chi phí.** Cách làm trong skill này không tốn tiền: app là một trang web chạy trên máy, đưa lên mạng bằng GitHub Pages miễn phí, lưu dữ liệu chung bằng Google Sheet miễn phí. Người dùng hỏi thì trả lời thẳng như vậy. Nếu có việc gì bắt buộc phải trả tiền, nói trước số tiền và hỏi họ trước khi làm.
8. **Phần dùng để thử không được lọt vào app thật.** Giả lập ngày, dữ liệu mẫu tự nạp, nút xoá sạch không hỏi lại: chỉ dùng trong lúc kiểm, người dùng mở app bình thường không thấy.
9. **Xem bằng mắt khi có thể.** Nếu công cụ của bạn mở được trình duyệt và chụp màn hình, tự mở app và chụp. Trang trắng hoặc bấm nút mà chưa thấy đổi thì chờ vài giây, tải lại hoặc chụp lại rồi mới kết luận là lỗi: máy chủ mở trang có lúc khởi động chậm, ảnh chụp ngay sau khi bấm có lúc chưa kịp vẽ lại. Kết luận lỗi khi đã thấy thông báo lỗi trong trình duyệt hoặc chụp lại vẫn sai. Nếu không mở được trình duyệt, nói người dùng mở tệp nào, chụp màn hình nào và gửi lại cho bạn.
10. **Viết tệp bằng tiếng Việt có dấu**, ngày ghi dạng ngày/tháng/năm.

## Mẫu tệp tien-do.md

```markdown
# Tiến độ app: <tên app>
Thư mục app: <đường dẫn>
Bước đang làm: <số> - <tên bước>
Đang chờ người dùng: <việc đang chờ, hoặc "không">

## Các bước đã xong
- Bước 1 xong ngày <dd/MM/yyyy>: <một dòng kết quả>
```
