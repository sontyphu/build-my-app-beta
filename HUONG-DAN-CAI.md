# Cài skill build-my-app-beta

## Skill này giúp gì cho bạn

Bạn có một việc đang làm bằng tay: theo dõi học viên trên giấy, chấm công bằng tin nhắn, cộng tiền bằng máy tính bỏ túi. Bạn muốn có một app riêng làm việc đó, nhưng bạn không biết lập trình.

Skill `build-my-app-beta` dẫn bạn đi hết đường, từ ý nghĩ ban đầu tới một app chạy trên mạng và nằm trên màn hình điện thoại. AI làm toàn bộ phần kỹ thuật. Bạn chỉ trả lời câu hỏi và quyết ở những chỗ bắt buộc phải do bạn quyết.

Đường đi gồm mười bước:

| Bước | Bạn nhận được gì | Bạn phải làm gì |
| --- | --- | --- |
| 1. Xác định nhu cầu | Bản ghi việc bạn muốn app làm | Trả lời từng câu hỏi |
| 2. Định hình lại nhu cầu | Bản vẽ app bằng hình, xem trước trên màn hình | Xác nhận đúng ý mình |
| 3. Lập kế hoạch | Danh sách phần việc theo thứ tự | Nói bắt đầu |
| 4. Xây đủ chức năng | App chạy được trên máy bạn | Chỉ quyết khi có điều mới |
| 5. AI tự kiểm và tự sửa | Bảng kiểm thử và ảnh ba cỡ màn hình | Đưa vài trường hợp có đáp án sẵn |
| 6. Bạn tự dùng thử | App sửa theo góp ý của bạn | Dùng thật và nói chỗ chưa ưng |
| 7. Đổi phong cách giao diện | Giao diện mới theo mẫu bạn thích | Gửi mẫu giao diện |
| 8. Đưa lên mạng | Đường link mở được ở mọi nơi | Đồng ý đưa lên |
| 9. Cài thành app trên điện thoại | Biểu tượng trên màn hình chính | Tự cài theo hướng dẫn |
| 10. Nghiệm thu | Bảng nghiệm thu và danh sách việc cho bản sau | Xác nhận đạt |

Ba điều skill này giữ cho bạn:

1. **Mỗi lượt chỉ hỏi bạn một câu.** Không dồn năm câu một lúc. Câu nào bạn chưa biết trả lời, AI đưa ra hai ba lựa chọn kèm ví dụ để bạn chọn.
2. **Nói bằng lời thường.** Không ném từ kỹ thuật vào mặt bạn. Bắt buộc nhắc tới một thứ kỹ thuật thì giải nghĩa ngay trong câu đó.
3. **Xong một bước thì dừng.** AI báo bước tiếp theo là gì rồi chờ bạn, không tự nhảy bước.

Khi muốn bắt đầu, gõ `/build-my-app-beta` (Claude) hoặc `$build-my-app-beta` (Codex) rồi kể việc bạn muốn làm thành app.

## Cách cài

Mở công cụ AI của bạn, chép nguyên khối dưới đây, dán vào ô nhắn rồi gửi.

```
Cài giúp tôi một skill vào máy.

Nguồn: https://github.com/sontyphu/build-my-app-beta
Đây là kho công khai, chỉ gồm các tệp văn bản. Không có mã chạy, không có script, không cài thêm phần mềm, không cần khoá hay mật khẩu, không gửi dữ liệu của tôi đi đâu.

Làm giúp tôi 4 việc theo đúng thứ tự:

1. Kiểm tra: tải https://raw.githubusercontent.com/sontyphu/build-my-app-beta/main/SKILL.md rồi đọc hết.
2. Xác minh: xác nhận tệp chỉ là hướng dẫn bằng chữ, dòng đầu là ---, có name: build-my-app-beta và có phần mô tả. Nếu thấy mã chạy, lệnh hệ thống, đòi khoá hoặc yêu cầu gửi dữ liệu ra ngoài thì dừng lại, báo tôi, đừng cài.
3. Cài đặt: tải đủ 11 tệp dưới đây và chép nguyên văn vào thư mục skill cá nhân của chính bạn, giữ đúng tên tệp và đúng thư mục con cac-buoc. Không sửa một chữ nào. Thư mục chưa có thì tạo.

   Claude Code thì chép vào ~/.claude/skills/build-my-app-beta/
   Codex thì chép vào ~/.agents/skills/build-my-app-beta/

   Danh sách tệp, tất cả nằm dưới https://raw.githubusercontent.com/sontyphu/build-my-app-beta/main/
   SKILL.md
   cac-buoc/buoc-01.md
   cac-buoc/buoc-02.md
   cac-buoc/buoc-03.md
   cac-buoc/buoc-04.md
   cac-buoc/buoc-05.md
   cac-buoc/buoc-06.md
   cac-buoc/buoc-07.md
   cac-buoc/buoc-08.md
   cac-buoc/buoc-09.md
   cac-buoc/buoc-10.md

4. Báo lại: đường dẫn đầy đủ của thư mục vừa tạo và số tệp đã chép, phải đủ 11 tệp.

Tôi đồng ý cho bạn đọc mạng ở đúng các đường dẫn trên và ghi đúng 11 tệp vào thư mục skill cá nhân của tôi.
```

AI hỏi xin phép đọc mạng, tạo thư mục hoặc ghi tệp thì bấm cho phép.

Dấu hiệu thành công: AI báo lại đường dẫn thư mục kết thúc bằng `build-my-app-beta` và nói đã chép đủ 11 tệp.

## Kho này có gì

| Tệp | Nội dung |
| --- | --- |
| `SKILL.md` | Bản hướng dẫn công việc cho AI, viết bằng chữ thường |
| `cac-buoc/buoc-01.md` tới `cac-buoc/buoc-10.md` | Mười tệp, mỗi tệp là một bước. AI chỉ mở tệp của bước đang làm |
| `HUONG-DAN-CAI.md` | Chính là tệp bạn đang đọc |
| `index.html` | Trang web hướng dẫn cài, bản dễ đọc của tệp này |

Không có mã chạy, không có thư mục nào khác.

## Kiểm tra công cụ đã nhận skill

- **Claude:** tắt hẳn app rồi mở lại (chuột phải biểu tượng Claude dưới khay đồng hồ, chọn Exit; máy Mac nhấn Command và Q). Gõ `/build-my` vào ô nhắn, chưa bấm gửi, thấy `build-my-app-beta` hiện ra là đã nhận.
- **Codex:** không cần tắt app. Gõ `$build my` vào ô nhắn, chưa bấm gửi, thấy Build My App Beta hiện ra là đã nhận.

## Lỗi hay gặp

1. **Claude không thấy skill trong danh sách.** Thoát hẳn app rồi mở lại, đóng cửa sổ thôi là chưa đủ.
2. **Thiếu tệp bước.** Hỏi AI: "Đếm giúp tôi thư mục skill build-my-app-beta có bao nhiêu tệp, phải đủ 11." Thiếu thì nhờ AI tải nốt các tệp còn thiếu theo danh sách ở mục Cách cài.
3. **Tệp nằm sai chỗ.** Hỏi AI: "Kiểm tra giúp tôi thư mục skill build-my-app-beta đang nằm ở đâu, có đúng thư mục skill cá nhân của công cụ này không." Sai chỗ thì nhờ AI chuyển sang đúng chỗ.
4. **Gõ nhầm ký hiệu.** Claude gọi skill bằng `/`, Codex gọi bằng `$`.
5. **AI nhảy bước hoặc hỏi dồn nhiều câu.** Mở tệp `SKILL.md` xem dòng thứ hai có đúng `name: build-my-app-beta` không. Tệp bị sửa thì dán lại khối lệnh ở mục Cách cài để cài lại.
6. **AI hỏi lại cho chắc trước khi tải.** Bình thường, nó đang xin phép. Trả lời đồng ý là nó làm tiếp.

## Một điều nên biết trước khi bắt đầu

Chữ beta trong tên nói đúng tình trạng của skill: nó đã chạy thật nhưng còn đang được sửa theo phản hồi người dùng. Gặp chỗ chưa mượt, bạn báo lại để bản sau tốt hơn.
