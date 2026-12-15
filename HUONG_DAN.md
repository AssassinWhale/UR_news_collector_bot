# Bot tổng hợp tin tức gửi Telegram

Mỗi ngày bot gửi cho bạn 3 bản tin vào **6h, 12h và 21h** (giờ Việt Nam):

| Giờ nhận | Tin trong khoảng |
|---|---|
| 6h | 21h hôm trước đến 6h |
| 12h | 6h đến 12h |
| 21h | 12h đến 21h |

Chủ đề có sẵn: Bóng đá (Ngoại hạng Anh, Champions League, La Liga), CR7, Đội tuyển Việt Nam, Game, AI, Sức khỏe, Thông tin Chính phủ, Người nổi tiếng. Bạn bật hoặc tắt từng chủ đề bằng nút bấm ngay trong Telegram.

Mọi thứ chạy miễn phí trên GitHub. Bạn không cần thuê máy chủ và không cần cài gì lên máy tính.

---

## Cài đặt (khoảng 15 phút)

### Bước 1. Tạo bot Telegram

1. Mở Telegram, tìm **@BotFather** (có dấu tích xanh) rồi nhắn `/newbot`.
2. Đặt tên hiển thị (ví dụ "Bản tin của tôi"), sau đó đặt username kết thúc bằng `bot` (ví dụ `ban_tin_cua_toi_bot`).
3. BotFather gửi cho bạn một dòng **token** dạng `123456789:AAH...`. Hãy sao chép và giữ kín. Ai có token là điều khiển được bot của bạn.
4. Mở bot vừa tạo (bấm vào đường link BotFather đưa) rồi bấm **Start** và nhắn bất kỳ chữ gì, ví dụ "xin chào".

### Bước 2. Lấy Chat ID của bạn

1. Dán vào trình duyệt, thay `TOKEN` bằng token của bạn:
   `https://api.telegram.org/botTOKEN/getUpdates`
2. Tìm đoạn có dạng `"chat":{"id":123456789,...}`. Dãy số đó là **Chat ID**.
3. Nếu kết quả là `"result":[]` (trống), hãy nhắn thêm một tin cho bot rồi tải lại trang.

> Làm bước này **trước khi** đưa code lên GitHub (Bước 4), để bot chưa đọc mất tin nhắn của bạn.

### Bước 3. Lấy khóa Gemini (Google AI Studio)

1. Vào https://aistudio.google.com và đăng nhập tài khoản Google.
2. Bấm **Get API key**, rồi **Create API key** và sao chép khóa.

### Bước 4. Đưa code lên GitHub

1. Vào https://github.com/new, đặt tên kho (ví dụ `ban-tin`) và chọn **Public**.
   Chọn Public để lịch chạy tự động không bị giới hạn phút. Trong kho chỉ có code và danh sách chủ đề, **không có mật khẩu hay token** (những thứ đó nằm ở Bước 5).
2. Giải nén file zip này. Trong kho GitHub mới, bấm **uploading an existing file**, rồi kéo thả **toàn bộ nội dung** của thư mục đã giải nén vào, bao gồm cả thư mục `.github` (thư mục này chứa lịch chạy). Bấm **Commit changes**.
3. Kiểm tra: trong kho phải thấy các mục `.github/workflows/digest.yml`, `.github/workflows/buttons.yml`, `digest.py`, `topics.json`, `prefs.json`.
   Nếu thiếu thư mục `.github`: bấm **Add file → Create new file**, gõ tên `.github/workflows/digest.yml`, dán nội dung file tương ứng rồi lưu. Làm tương tự với `buttons.yml`.

### Bước 5. Nhập 3 bí mật vào GitHub

Trong kho, vào **Settings → Secrets and variables → Actions → New repository secret**, tạo 3 mục sau (tên viết đúng chính xác):

| Name | Secret (giá trị) |
|---|---|
| `TELEGRAM_BOT_TOKEN` | token ở Bước 1 |
| `TELEGRAM_CHAT_ID` | Chat ID ở Bước 2 |
| `GEMINI_API_KEY` | khóa ở Bước 3 |

### Bước 6. Chạy thử

1. Vào tab **Actions**. Nếu GitHub hỏi, bấm nút cho phép chạy workflow.
2. Chọn **Bản tin 6h-12h-21h** ở cột trái, bấm **Run workflow**, ô `mode` chọn `feeds` rồi chạy. Sau khoảng 1 phút bot gửi vào Telegram danh sách nguồn nào còn hoạt động. Nguồn nào lỗi thì có thể bỏ qua, bot vẫn chạy bình thường với các nguồn còn lại (xem phần Tuỳ chỉnh để sửa).
3. Chạy lại lần nữa, lần này `mode` chọn `digest` và ô `hours` điền `12`. Sau khoảng 2 phút bạn nhận một bản tin thử gồm tin 12 giờ gần nhất.

Xong. Từ giờ bot tự gửi vào 6h, 12h, 21h mỗi ngày.

---

## Chọn chủ đề bằng nút bấm

Trong cuộc trò chuyện với bot, gõ **/chude**. Bot hiện bảng nút ✅ / ⬜ cho từng chủ đề. Bấm để bật hoặc tắt.

- Bot đọc nút bấm định kỳ khoảng 10 phút một lần (GitHub chạy lịch không chính xác tuyệt đối, đôi khi trễ hơn). Vì vậy sau khi bấm, hãy chờ vài phút để nút đổi trạng thái và nhận tin xác nhận.
- Thay đổi áp dụng từ bản tin kế tiếp.

---

## Tuỳ chỉnh

Mọi thứ nằm trong file **`topics.json`** (sửa trực tiếp trên GitHub bằng biểu tượng cây bút):

- **Thêm hoặc bớt nguồn tin**: mỗi nguồn là một dòng `{"name": "Tên báo", "url": "link RSS"}`. Tìm link RSS bằng cách gõ "tên báo + RSS" trên Google.
- **Theo dõi một từ khóa bất kỳ** bằng Google News, ví dụ: `{"name": "Google News", "gnews": "\"Messi\"", "lang": "en"}` (`lang` là `vi` hoặc `en`).
- **Thêm chủ đề mới**: sao chép một khối chủ đề, đổi `id`, `emoji`, `name`, `hint` (mô tả để AI biết lọc tin gì) và danh sách `feeds`. Chủ đề mới tự xuất hiện trong bảng nút /chude.
- **Số tin tối đa mỗi chủ đề**: sửa `max_items`.

**Đổi model Gemini**: mặc định bot dùng `gemini-flash-latest` và tự thử các model dự phòng nếu model đó lỗi. Muốn chọn model khác, vào **Settings → Secrets and variables → Actions → tab Variables → New repository variable**, đặt tên `GEMINI_MODEL`, giá trị là tên model (xem danh sách tại https://ai.google.dev/gemini-api/docs/models).

---

## Xử lý sự cố

| Hiện tượng | Cách xử lý |
|---|---|
| Không nhận được bản tin | Vào tab **Actions**, mở lần chạy gần nhất (dấu ❌ là lỗi) để xem lý do. Lỗi hay gặp nhất là gõ sai tên bí mật ở Bước 5 hoặc sai Chat ID. |
| Bản tin chỉ có tiêu đề gốc, kèm cảnh báo ⚠️ về AI | Khóa Gemini sai hoặc hết hạn mức. Kiểm tra `GEMINI_API_KEY`. Gói miễn phí có giới hạn số lượt gọi mỗi phút và mỗi ngày, nhưng với 3 bản tin mỗi ngày thì thường đủ. |
| Một chủ đề báo "Không có tin đáng chú ý" | Khung giờ đó nguồn không có bài mới phù hợp. Điều này bình thường, nhất là ban đêm. |
| Bot ngừng chạy sau nhiều tuần | GitHub có thể tự tắt lịch chạy khi kho không có hoạt động trong 60 ngày. Bot đã tự ghi một file mỗi tuần để tránh việc này. Nếu vẫn bị tắt, vào tab **Actions** và bấm **Enable workflow**. |
| Nút /chude không phản hồi | Chờ tối đa vài chục phút. Nếu vẫn không được, vào **Actions → Xử lý nút chọn chủ đề → Run workflow** để chạy thủ công một lần. |
| Nghi lộ token | Nhắn `/revoke` cho @BotFather để tạo token mới, rồi cập nhật lại bí mật `TELEGRAM_BOT_TOKEN`. |

## Lưu ý khi dùng

- AI có thể tóm tắt chưa chính xác. Mỗi mục đều có link bài gốc, hãy mở bài gốc khi cần chắc chắn, đặc biệt với chủ đề sức khỏe và chính sách.
- Mục Sức khỏe chỉ mang tính tham khảo, không thay thế lời khuyên của bác sĩ.
- Nếu chuyển kho sang **Private**, lịch kiểm tra nút bấm mỗi 10 phút sẽ vượt hạn mức phút miễn phí của GitHub. Khi đó hãy đổi dòng `*/10` trong `.github/workflows/buttons.yml` thành `*/30`.

## Kiểm thử trên máy (không bắt buộc)

Nếu máy có Python 3: `python3 tests/test_offline.py` chạy bộ kiểm thử với dữ liệu giả, không cần mạng.
