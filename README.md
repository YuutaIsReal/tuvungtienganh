# English Vocabulary AI

Ứng dụng ôn từ vựng tiếng Anh chạy hoàn toàn trong trình duyệt. Mặc định ban đầu: **không có API key nào** và **chỉ 1 từ duy nhất** (`hello - xin chào`). Bạn có thể khôi phục hơn 600 từ gốc bằng một nút bấm, và dùng AI để tạo thêm từ theo chủ đề, trình độ, số lượng tùy ý.

## Tính năng

- **Thẻ từ:** lật thẻ xem nghĩa, chuyển từ trước/tiếp.
- **Trắc nghiệm:** chọn nghĩa đúng, thống kê đúng/sai.
- **Đoạn văn:** AI có thể **tạo đoạn văn tiếng Anh** theo chủ đề/trình độ/độ dài bạn chọn, điền sẵn vào ô nhập. Từ đó bạn có thể trích từ khó, từ học thuật, cụm từ đặc biệt vào danh sách học, hoặc dùng phần **✏️ Trắc nghiệm ngữ pháp** (AI tạo câu hỏi về thì, cấu trúc câu, mệnh đề quan hệ, câu bị động... từ đoạn đó, chọn đáp án → Nộp bài → xem điểm và giải thích).
- **Từ của tôi:** nhập/sửa danh sách từ theo dạng `english - nghĩa tiếng Việt`; có bảng **Lọc từ & kiểm tra nghĩa sai** (tìm kiếm, chọn từ dễ A1, nhờ AI phát hiện nghĩa dịch sai, tick và xóa hàng loạt), nút **Xóa hết từ (chừa 1 từ)** và **Khôi phục hơn 600 từ**.
- **AI & Cài đặt:** nút **Xóa API key đang nhập** xóa key khỏi ô nhập và `localStorage` (không thu hồi key ở nhà cung cấp — muốn thu hồi hãy revoke trong console).
- **Tiến độ:** tỷ lệ đúng, những từ hay sai, xóa kết quả học.
- **AI & Cài đặt:** nhập API key của chính bạn, chọn Gemini hoặc Claude, bấm nút là AI tạo thêm từ và tự gộp vào danh sách. Mặc định dùng Flash miễn phí, nhanh.

Dữ liệu từ vựng và cài đặt được lưu bằng `localStorage` của trình duyệt. Không có server, không gửi key đến bên thứ ba nào khác với nhà cung cấp AI bạn chọn.

## Cách dùng

1. Mở trực tiếp `index.html` bằng trình duyệt (không cần cài đặt gì), **hoặc**
2. Truy cập phiên bản GitHub Pages nếu repo đã bật Pages.
3. Vào tab **AI & Cài đặt**. Ngay trong tab này có phần **📖 Hướng dẫn lấy API key** với các bước và link trực tiếp cho Gemini/Claude — không cần rời khỏi ứng dụng.
4. Dán API key, chọn model rồi bấm **Lưu cài đặt**.
5. Có thể bấm **Kiểm tra** để thử kết nối, rồi nhập chủ đề và bấm **Tạo thêm từ**.
6. Tab **Đoạn văn**: có thể bấm **✨ Tạo đoạn văn** để AI viết sẵn đoạn theo chủ đề, hoặc tự dán đoạn tiếng Anh vào ô. Sau đó chọn số lượng và mức độ, bấm **Trích xuất từ khó**.
7. Cùng tab **Đoạn văn**, phần **✏️ Trắc nghiệm ngữ pháp**: chọn số câu (3/5/10) → **Tạo câu hỏi ngữ pháp** → chọn đáp án → **Nộp bài** → xem giải thích. Nút **Làm lại** để làm bài khác.
8. Tab **Từ của tôi** → phần **Lọc từ & kiểm tra nghĩa sai**: tìm từ, bấm **Chọn từ dễ** hoặc **Kiểm tra nghĩa bằng AI**, rồi bấm **Xóa từ đã chọn**. Các từ được tick sẵn đều có thể bỏ tick trước khi xóa.
9. Muốn về trạng thái ban đầu: bấm **Xóa hết từ (chừa 1 từ)** và **🗑 Xóa API key đang nhập** trong tab AI & Cài đặt. Muốn lại bộ từ lớn: bấm **Khôi phục hơn 600 từ**.

### Hướng dẫn lấy API key

#### Gemini (Google) — khuyến nghị, có bậc miễn phí

1. Vào **Google AI Studio → API keys**: <https://aistudio.google.com/apikey>
   (đăng nhập bằng tài khoản Google).
2. Bấm **Create API key** → chọn **Create API key in new project**.
3. Copy chuỗi key (dạng `AIza...`), dán vào ô **API key** trong tab **AI & Cài đặt** → bấm **Lưu cài đặt**.
4. Bấm **🔌 Kiểm tra**. Nếu hiện "Kết nối thành công" là xong.

Link khác: [Google AI Studio](https://aistudio.google.com/) (chat thử model) · [Tài liệu Gemini API](https://ai.google.dev/gemini-api/docs)

#### Claude (Anthropic)

1. Vào **Anthropic Console → API keys**: <https://console.anthropic.com/settings/keys>
   (đăng ký/đăng nhập, có thể cần xác minh số điện thoại).
2. Bấm **Create Key**, đặt tên (ví dụ `vocab-app`), copy key (dạng `sk-ant-...`).
3. Trong app chọn nhà cung cấp **Anthropic Claude**, dán key → **Lưu cài đặt** → **Kiểm tra**.
4. Claude thường cần nạp credit; xem [bảng giá](https://platform.claude.com/docs/en/about-claude/pricing).

Link khác: [Claude.ai](https://claude.ai/) (chat thử) · [Tài liệu Claude API](https://platform.claude.com/docs/en/get-started)

#### Thử các AI khác

- [Google AI Studio](https://aistudio.google.com/) · [Claude.ai](https://claude.ai/) · [ChatGPT](https://chatgpt.com/)
- OpenAI API key: <https://platform.openai.com/api-keys>. Lưu ý: ứng dụng hiện gọi trực tiếp từ trình duyệt được với Gemini và Claude; OpenAI chặn CORS nên cần thêm server proxy nếu muốn dùng.

Model mặc định: **`gemini-flash-latest`** (Flash miễn phí, phản hồi nhanh — phù hợp với người dùng không muốn chọn model) và `claude-haiku-5-5`. Nếu muốn đổi, bấm **⚙️ Đổi model (nâng cao)** trong tab AI & Cài đặt. Ở chế độ thường, bảng chọn model được ẩn để giao diện đơn giản hơn.

Nếu bạn **sở hữu hoặc có quyền dùng model khác** (model mới hơn, model riêng của tổ chức, bản dùng thử...), nhập đúng tên model vào ô **Tên model Gemini/Claude khác (nếu có)** rồi bấm **Lưu cài đặt**. Tên model phải khớp chính xác theo tài liệu của nhà cung cấp; model tuỳ chỉnh sẽ được đưa vào danh sách chọn và ưu tiên dùng.

### Tăng tốc độ AI

- **⚡ Chế độ nhanh** được bật mặc định: gửi `thinkingConfig.thinkingLevel = LOW` tới Gemini và `output_config.effort = low` tới Claude (với model hỗ trợ). AI suy luận ít hơn nên phản hồi nhanh hơn; có thể tắt trong tab AI & Cài đặt nếu cần câu trả lời kỹ hơn.
- Nút **⚡ Dùng Flash-Lite (nhanh nhất)** chuyển sang `gemini-3.5-flash-lite` — model Flash nhanh và tiết kiệm nhất hiện nay.
- Ứng dụng đã rút ngắn prompt (chỉ gửi 30 từ có sẵn để tránh trùng thay vì 150, và kiểm tra nghĩa tối đa 30 từ/lần) để giảm thời gian xử lý.
- Tốc độ cũng phụ thuộc vào khu vực mạng tới máy chủ của nhà cung cấp; nếu dùng mạng chậm, hãy thử đổi mạng hoặc dùng Gemini thay vì Claude.

## Chia sẻ cho người khác

Bạn **không cần gửi kèm API key của mình**. Người nhận chỉ cần:

- nhận file `index.html` (hoặc mở link GitHub Pages), rồi
- tự đăng ký và dán API key của họ vào tab **AI & Cài đặt**.

Mỗi người dùng key và dữ liệu học của riêng họ, lưu trong trình duyệt của họ.

## Đưa lên GitHub

### Cách A: dùng giao diện web (không cần cài git)

1. Đăng nhập GitHub → **New repository** → đặt tên, ví dụ `english-vocabulary-ai` → tạo repo.
2. Vào repo vừa tạo → **Add file → Upload files** → kéo thả `index.html`, `README.md`, `.gitignore` → **Commit changes**.
3. Vào **Settings → Pages**.
4. Phần **Build and deployment**: Source chọn **Deploy from a branch**, Branch chọn `main` / `root` → **Save**.
5. Sau vài phút, trang web có địa chỉ dạng `https://<tên-tài-khoản>.github.io/<tên-repo>/`.

### Cách B: dùng git CLI

```bash
git init
git add index.html README.md .gitignore
git commit -m "Initial commit: vocabulary app with AI generation"
git branch -M main
git remote add origin https://github.com/<tên-tài-khoản>/<tên-repo>.git
git push -u origin main
```

Sau đó bật GitHub Pages như các bước 3-5 ở trên.

## Bảo mật và giới hạn

- **Không đưa API key vào source code.** Key chỉ nằm trong `localStorage` trên máy từng người. Nếu lỡ dán key vào file và commit, hãy thu hồi (revoke) key ngay trong bảng điều khiển của nhà cung cấp và tạo key mới.
- Dữ liệu của bạn **không đồng bộ** giữa các máy/trình duyệt. Muốn đồng bộ cần có backend và đăng nhập, nằm ngoài thiết kế "một file HTML" này.
- Tốc độ và hạn mức tạo từ phụ thuộc vào tài khoản API của từng người.
- GitHub Pages chỉ phục vụ file tĩnh, nên mô hình "mỗi người tự nhập key" là cách phù hợp để public mà không cần server.

## Giấy phép

MIT. Bạn có thể tự do dùng, sửa và chia sẻ.
