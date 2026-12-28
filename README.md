<h1 align="center">G-Labs Voice Studio</h1>

<p align="center"><b>Ứng dụng giọng nói AI cho máy tính, chạy ngay trên máy bạn - sao chép giọng từ mẫu vài giây, đọc văn bản đa ngôn ngữ, hội thoại nhiều giọng, tách phụ đề từ âm thanh/video và dịch phụ đề bằng AI.</b></p>

<p align="center">
  <b>Tiếng Việt</b> ·
  <a href="README.en.md">English</a> ·
  <a href="README.pt-BR.md">Português</a> ·
  <a href="README.tr.md">Türkçe</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.hi.md">हिन्दी</a> ·
  <a href="README.bn.md">বাংলা</a> ·
  <a href="README.ur.md">اردو</a> ·
  <a href="README.ru.md">Русский</a>
</p>

<p align="center">
  <a href="https://glab.duckmartians.info/download/voice/win"><img alt="Tải về cho Windows" src="https://img.shields.io/badge/T%E1%BA%A3i%20v%E1%BB%81-Windows-0078D6?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI%2BPHBhdGggZD0iTTAgMGgxMS40djExLjRIMHpNMTIuNiAwSDI0djExLjRIMTIuNnpNMCAxMi42aDExLjRWMjRIMHpNMTIuNiAxMi42SDI0VjI0SDEyLjZ6Ii8%2BPC9zdmc%2B&logoColor=white"></a>&nbsp;
  <a href="https://apps.microsoft.com/detail/XPFMB54DHFL7QS"><img alt="Tải về từ Microsoft Store" src="https://img.shields.io/badge/T%E1%BA%A3i%20v%E1%BB%81-Microsoft%20Store-0067B8?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI%2BPHBhdGggZD0iTTAgMGgxMS40djExLjRIMHpNMTIuNiAwSDI0djExLjRIMTIuNnpNMCAxMi42aDExLjRWMjRIMHpNMTIuNiAxMi42SDI0VjI0SDEyLjZ6Ii8%2BPC9zdmc%2B&logoColor=white"></a><br>
  <a href="https://glab.duckmartians.info/download/voice/mac-arm64"><img alt="Tải về cho macOS (Apple Silicon)" src="https://img.shields.io/badge/T%E1%BA%A3i%20v%E1%BB%81-macOS%20Apple%20Silicon-000000?style=for-the-badge&logo=apple&logoColor=white"></a><br>
  <a href="https://www.youtube.com/watch?v=QRePw0wIGKI"><img alt="Video hướng dẫn trên YouTube" src="https://img.shields.io/badge/YouTube-Video%20h%C6%B0%E1%BB%9Bng%20d%E1%BA%ABn-FF0000?style=for-the-badge&logo=youtube&logoColor=white"></a>
</p>

---

## Cài đặt

### Bước 1 - Chọn đúng bản cho máy của bạn

Tải bản mới nhất tại [duckspace.net](https://duckspace.net/voice-studio/) hoặc bấm liên kết dưới đây:

| Máy của bạn | Tải về | Ghi chú |
|---|---|---|
| 🪟 **Windows 10/11 (64-bit)** | [Windows](https://glab.duckmartians.info/download/voice/win) · [Microsoft Store](https://apps.microsoft.com/detail/XPFMB54DHFL7QS) | Bộ cài đã ký số, không cần quyền quản trị |
| 🍎 **Mac chip Apple (M1/M2/M3/M4…)** | [macOS Apple Silicon](https://glab.duckmartians.info/download/voice/mac-arm64) | Tệp `.dmg`, cần macOS 12 trở lên |

> **Mac chip Intel không được hỗ trợ** - chỉ có bản cho Apple Silicon. Không chắc Mac của bạn chip gì? Bấm biểu tượng  → **About This Mac**: dòng **Chip** ghi "Apple M…" là dùng được; dòng **Processor** ghi "Intel…" là không.

### Bước 2 - Cài đặt

<details open>
<summary><b>🪟 Trên Windows</b></summary>

1. Mở tệp **`G-Labs-Voice-Studio-setup.exe`** vừa tải rồi làm theo trình cài đặt tới khi xong. Ứng dụng chỉ cài cho tài khoản Windows của bạn nên không cần quyền quản trị. Ổ đĩa cần còn trống ít nhất 10 GB (mô hình AI tải sau sẽ chiếm vài GB).
2. Bộ cài đã ký số, nhà phát hành **DUCKMARTIANS**. Nếu bản mới vẫn hiện bảng **"Windows protected your PC"** (SmartScreen), kiểm tra nhà phát hành là DUCKMARTIANS rồi bấm **More info** → **Run anyway**.
3. Mở ứng dụng từ **Start Menu**. Muốn có thêm lối tắt trên Desktop thì đánh dấu ô đó trong trình cài đặt.

> ⏳ **Lần đầu mở có thể mất 30-60 giây** (màn hình chờ dừng lâu) vì Windows quét bảo mật ứng dụng và thư viện card đồ hoạ. Cứ chờ, đừng tắt - các lần sau mở nhanh hơn.

> 📦 **Đang dùng bản zip cũ?** Chỉ cần chạy bộ cài: cài đặt, kho giọng và mô hình đã tải được giữ nguyên. Chép âm thanh cần giữ ra khỏi thư mục `output` trong thư mục giải nén cũ, rồi có thể xoá thư mục đó.

</details>

<details open>
<summary><b>🍎 Trên macOS</b></summary>

1. Mở tệp **`.dmg`** vừa tải, rồi **kéo biểu tượng G-Labs Voice Studio thả vào thư mục Applications**.
2. Vào **Applications**, **bấm chuột phải** (hoặc giữ Control rồi bấm) lên **G-Labs Voice Studio** → chọn **Open** → bấm **Open** lần nữa ở hộp xác nhận. *(Ứng dụng chưa được Apple chứng thực nên phải mở kiểu này ở **lần đầu**; những lần sau mở bình thường.)*
3. Nếu macOS báo **"bị hỏng / không thể mở"** hoặc không thấy nút Open, mở **Terminal**, dán lệnh sau rồi Enter:
   ```bash
   xattr -dr com.apple.quarantine "/Applications/G-Labs Voice Studio.app"
   ```
   Sau đó mở lại ứng dụng. Cách khác: **System Settings → Privacy & Security**, kéo xuống cuối và bấm **Open Anyway** cạnh dòng báo G-Labs Voice Studio bị chặn.

> ⏳ **Lần đầu mở có thể mất 30-60 giây** vì macOS kiểm tra bảo mật toàn bộ ứng dụng. Các lần sau mở nhanh hơn.

</details>

> 🔄 **Cập nhật:** từ bản 2.0.7, ứng dụng tự tải ngầm bản mới và báo khi đã sẵn sàng. Bấm **Đóng và mở bản mới**: trên Windows, ứng dụng tự đóng, cập nhật rồi mở lại; trên macOS, tệp `.dmg` mới được mở ra, bạn kéo ứng dụng vào Applications để thay bản cũ. Bản Microsoft Store do Store cập nhật.

### Bước 3 - Đăng nhập & chọn gói

**Bạn cần đăng nhập bằng Google** (**Cài đặt** → **Tài khoản và gói** → **Đăng nhập bằng Google**) để ứng dụng kiểm tra bản quyền. Một tài khoản chạy trên **một máy tại một thời điểm** - đăng nhập ở máy khác thì phiên trên máy cũ kết thúc.

| Gói | Gồm |
|---|---|
| **Dùng thử** (miễn phí) | Giới hạn số dòng mỗi lượt tạo (mặc định 1 dòng) - đủ để kiểm tra máy bạn chạy ổn trước khi mua |
| **Gói trả phí** | Tạo không giới hạn dòng, **Hàng chờ tạo**, trang **Dịch phụ đề**, **MCP & REST API** |

- Xem giá và thanh toán ngay trong ứng dụng: **Cài đặt** → **Tài khoản và gói** → **Mua gói**. Gói theo thời hạn, không tự gia hạn, kích hoạt trên tài khoản Google bạn đăng nhập.
- Gói trả phí là gói **riêng** của Voice Studio, tách khỏi Plus/Max của G-Labs Studio.
- Hoàn tiền trong **24 giờ** đầu sau khi thanh toán - xem [Chính sách hoàn tiền](https://duckspace.net/refunds.html#vi). Hãy chạy thử bản miễn phí trước để chắc máy bạn chạy mượt.

---

## Lần chạy đầu tiên

1. **Mở ứng dụng và chọn ngôn ngữ giao diện** ở màn hình chào (đổi lại sau trong Cài đặt).
2. **Đăng nhập bằng Google** - **Cài đặt** → **Tài khoản và gói** → **Đăng nhập bằng Google**.
3. **Tải mô hình giọng đọc** - mở trang **Quản lý mô hình** (hoặc làm theo lời nhắc của ứng dụng) và tải mô hình giọng đọc AI (vài GB, chỉ tải một lần). Mô hình nhận dạng giọng nói tải riêng khi bạn dùng lần đầu.
4. **Mở trang Đọc văn bản**, chọn **Ngôn ngữ đọc**, chọn một giọng trong kho (có sẵn 30 giọng mẫu).
5. Dán văn bản → **Nhập vào bảng** → **Tạo giọng**. Nghe thử từng dòng, rồi bấm **Xuất** để lưu tệp (mặc định kèm phụ đề `.srt`).

---

## Tính năng

<p align="center">
  <img alt="Giao diện G-Labs Voice Studio" width="900" src="docs/screenshots/vi/cover.webp" />
</p>

- **Chạy trên máy bạn** - sau khi tải mô hình, tạo giọng và nhận dạng đều chạy cục bộ (GPU NVIDIA, Apple Metal hoặc CPU); âm thanh và văn bản không gửi lên máy chủ. Riêng trang Dịch phụ đề gửi nội dung phụ đề tới nhà cung cấp AI bạn chọn.
- **Sao chép giọng** - từ một mẫu âm thanh 5-10 giây, đọc bất kỳ văn bản nào bằng đúng giọng đó.
- **Giọng ngẫu nhiên** - mô tả giọng mới theo giới tính, độ tuổi, cao độ (thêm khẩu âm khi đọc tiếng Anh); không cần tệp mẫu, ưng thì lưu vào kho.
- **Đầu ra đa ngôn ngữ** - Việt, Anh, Trung, Nhật, Hàn, Pháp, Đức, Tây Ban Nha và nhiều ngôn ngữ khác.
- **Hội thoại nhiều giọng** - kịch bản `<Tên>: lời thoại`, mỗi nhân vật một giọng và tốc độ riêng.
- **Đổi giọng & lồng tiếng** - nạp video, nhận dạng lời hoặc lấy phụ đề đã dịch, đọc lại bằng giọng mới gọn trong khung thời gian gốc; xuất âm thanh hoặc video đã thay giọng, giữ nguyên nhạc nền gốc.
- **Tách phụ đề** - nhận dạng lời nói từ MP3, WAV, M4A, FLAC, MP4, MOV…; xuất SRT, VTT hoặc TXT với mốc thời gian theo từng từ.
- **Dịch phụ đề bằng AI** *(gói trả phí)* - dịch hoặc biên tập `.srt`, `.vtt`, `.ass`, `.sbv`, `.txt`; mốc thời gian và số dòng giữ nguyên tuyệt đối.
- **Kho giọng** - trang riêng: 30 giọng mẫu sẵn, lưu giọng tự tạo, nghe thử bằng câu tự gõ, ghim ⭐ yêu thích, sao lưu/phục hồi ra tệp `.vcp`.
- **Tinh chỉnh âm thanh** - 6 chế độ xử lý, cân đều âm lượng, 13 thẻ biểu cảm, từ điển phát âm nhớ cách đọc `100%`, `25°C`, `m²`.
- **Xuất linh hoạt** - WAV hoặc MP3, gộp 1 tệp hoặc mỗi câu 1 tệp, kèm `.srt`; tải riêng từng dòng bằng nút ⬇.
- **Hàng chờ tạo** *(gói trả phí)* - xếp nhiều kịch bản, ứng dụng tự chạy lần lượt và tự lưu tệp.
- **MCP & REST API** *(gói trả phí)* - nối AI agent (Claude Code, Codex, Cursor, Claude Desktop...) chỉ bằng một câu dán, hoặc gọi REST API cục bộ từ cURL, Python, n8n hay Make.
- **Tự xử lý phần cứng** - card đồ hoạ không tương thích thì tự chuyển sang CPU và báo rõ; tự giải phóng bộ nhớ GPU khi nhàn rỗi.
- **Giao diện 9 ngôn ngữ** - Tiếng Việt, English, Português, Türkçe, 简体中文, हिन्दी, বাংলা, اردو, Русский. Giao diện sáng / tối theo hệ thống.

---

## Các trang

Các trang nằm ở thanh bên trái: Đọc văn bản, Hội thoại nhóm, Đổi giọng, Tách phụ đề, Dịch phụ đề, Sao chép giọng, Kho giọng, Quản lý mô hình, MCP & REST API và Hàng chờ; Cài đặt nằm ở dưới cùng. Các trang tạo giọng có chung một nhịp: chọn **Ngôn ngữ đọc** trên thanh công cụ → dán văn bản vào **Văn bản gốc** hoặc **Nhập tệp .txt / .srt** → **Nhập vào bảng** (ứng dụng tách câu theo kiểu bạn chọn, mặc định **Gộp thông minh**) → **Tạo giọng** → nghe thử, sửa từng câu → **Xuất**.

### 🔊 Sao chép giọng

![Sao chép giọng](docs/screenshots/vi/clone.webp)

Bấm **Chọn...** để nạp tệp âm thanh mẫu, rồi kéo khung sáng trên sóng âm để chọn đoạn 3-30 giây (thả tay là mép tự khớp vào khoảng lặng) hoặc bấm **Tự chọn đoạn tốt nhất**.

- **Mẫu âm thanh quyết định chất lượng:** bản sao học cả giọng lẫn tiếng ồn, tiếng vang và nhạc có trong mẫu. Chọn đoạn sạch nhất 5-15 giây; có nhạc nền thì bấm **Tách lời khỏi nhạc** trước.
- **Văn bản mẫu phải khớp lời trong đoạn mẫu từng chữ** (đủ dấu câu, đúng chính tả). Nút **AI gợi ý** nhận dạng giúp bạn, nhưng hãy vừa nghe vừa đọc lại và sửa chỗ sai: lời mẫu sai thì giọng sao chép cũng sai.

Gõ một câu thử, **Bắt đầu chạy**, nghe thử rồi đặt tên và **Lưu vào Kho giọng** ở khung bên phải.

### 🎛️ Đọc văn bản

![Đọc văn bản](docs/screenshots/vi/tts.webp)

Ở thẻ **Giọng** bên phải, chọn **Giọng có sẵn** trong kho, hoặc **Giọng ngẫu nhiên** để tạo giọng mới theo *Giới tính, Độ tuổi, Cao độ* (khẩu âm cho tiếng Anh nằm ở **Cài đặt → Cài đặt chung**). Tạo lại một câu vẫn giữ đúng giọng vừa tạo; ưng thì **Lưu** vào kho để dùng lại.

Bấm một câu để sửa chữ, thêm **khoảng nghỉ** trước câu hoặc **tạo lại** riêng câu đó; timeline bên dưới phát cả bài, kéo vạch phát để tua. **Từ điển** dạy ứng dụng cách đọc ký tự như `25°C`, `100%` (lưu cho mọi lần sau); **Thẻ biểu cảm** chèn `[laughter]`, `[sigh]`… vào văn bản. Tốc độ đọc và 6 kiểu âm thanh nằm trong thẻ **Cài đặt**.

### 💬 Hội thoại nhóm

![Hội thoại nhóm](docs/screenshots/vi/dialogue.webp)

Viết kịch bản nhiều nhân vật - hợp với podcast, kịch truyền thanh, phỏng vấn:

```
<MC>: Xin chào quý vị và các bạn.
<Mai>: Em chào anh chị, em rất vui khi được tham gia chương trình.
<Minh>: Hôm nay chúng ta sẽ nói về gì ạ?
```

Tên nhân vật đặt trong `< >` ở đầu dòng (dấu `:` có thể bỏ, tên không phân biệt hoa thường). Bấm **Mẫu hội thoại** để xem ví dụ, rồi **Phân tích hội thoại** - thẻ **Giọng** bên phải có một thẻ cho mỗi nhân vật để gán giọng trong kho và **Tốc độ** riêng (0.5× → 2×). Timeline hiện mỗi giọng một hàng; kéo câu sang hàng khác để đổi người đọc.

### 🔁 Đổi giọng

![Đổi giọng](docs/screenshots/vi/voicechange.webp)

Nạp video hoặc âm thanh rồi bấm **Nhận dạng lời** - hoặc nhận phụ đề từ Tách phụ đề / Dịch phụ đề bằng nút **Sang Đổi giọng** (mang theo cả video gốc). Mỗi câu phụ đề thành một dòng gắn đúng mốc thời gian gốc; chọn giọng mới và ngôn ngữ đọc rồi **Tạo giọng** - **Khớp phụ đề** giữ mỗi câu gọn trong khung của nó.

Màn xem cho nghe so sánh **Gốc / Giọng mới / Giọng mới + nền** (nhạc nền được tách khỏi giọng cũ bằng Demucs, tự tải khoảng 80 MB lần đầu). Xuất 6 kiểu: chỉ giọng mới, giọng mới + nhạc nền gốc, giọng mới + tiếng gốc nhỏ - dạng âm thanh hoặc ghép thẳng vào video.

> **Lồng tiếng video sang ngôn ngữ khác:** Tách phụ đề → **Sang Dịch phụ đề** → dịch → **Sang Đổi giọng** → chọn giọng + ngôn ngữ đọc → Tạo giọng → Xuất video.

### 📝 Tách phụ đề

![Tách phụ đề](docs/screenshots/vi/asr.webp)

Chọn tệp âm thanh/video (MP3, WAV, M4A, FLAC, MP4, MOV…), chọn ngôn ngữ đang nói và mô hình nhận dạng (Tiny → Large v3, mỗi bản ghi rõ VRAM cần dùng), rồi bấm **Nhận dạng lời**. Dòng phụ đề được dựng theo mốc thời gian từng từ, ngắt ở chỗ nghỉ hơi thật / hết câu / trần ký tự; ba ô **Tối đa mỗi câu**, **Dài nhất mỗi câu**, **Ngắt câu khi nghỉ** đổi số là bảng cập nhật ngay, không cần nhận dạng lại. Sửa trực tiếp trong bảng, xuất `.srt`, `.vtt` hoặc `.txt`.

### 🌐 Dịch phụ đề *(gói trả phí)*

![Dịch phụ đề](docs/screenshots/vi/srt.webp)

Dịch phụ đề sang ngôn ngữ khác hoặc biên tập lại chính tả, ngắt câu - **chỉ phần chữ thay đổi, mốc thời gian và số dòng giữ nguyên**.

1. Chuẩn bị một lần ở **Quản lý mô hình → AI dịch phụ đề**, chọn một trong ba cách: **công cụ dòng lệnh** (Claude CLI, Antigravity CLI hoặc Codex CLI: bấm **Cài tự động** rồi **Đăng nhập**), **9Router** (cổng nối chạy trên máy bạn, cần Node.js 20 trở lên: bấm **Cài tự động**, **Khởi động**, rồi nối nguồn mô hình trong **Mở bảng điều khiển**), hoặc **API trực tiếp** bằng khoá của bạn (DeepSeek, Gemini, OpenRouter, Groq, Qwen, Kimi, Mistral: nút **Hướng dẫn** chỉ cách lấy khoá). Chưa thấy mô hình mới thì bấm **Làm mới danh sách**.
2. **Mở tệp** `.srt`, `.vtt`, `.ass`, `.sbv`, `.txt` - hoặc **Lấy từ Tách phụ đề**. Tệp `.txt` không có mốc thời gian thì ứng dụng tính giờ tạm và báo rõ.
3. Nên bấm **Tối ưu câu trước khi dịch**: nối các mảnh bị ngắt giữa câu (hay gặp ở phụ đề xuất từ ứng dụng dựng phim), có bảng xem trước kiểu *"120 dòng → 68 dòng"* trước khi **Áp dụng**.
4. Chọn chế độ **Dịch**, **Biên tập** hoặc **Dịch + Biên tập**, chọn ngôn ngữ đích và mô hình, bấm nút chạy (ví dụ **Dịch · 120 câu**).
5. **Bảng nhất quán** chốt tên riêng, thuật ngữ và cách xưng hô cho cả tệp rồi gửi kèm mọi đoạn; sửa tay được, và có tuỳ chọn dừng cho bạn duyệt trước khi dịch.
6. Kiểm lại cột kết quả (dòng AI trả thiếu có dấu ⚠ và giữ chữ gốc), chọn **SRT / VTT / TXT** rồi **Xuất**.

### 🗂️ Kho giọng

![Kho giọng](docs/screenshots/vi/library.webp)

Mọi giọng ở một chỗ: tìm theo tên / mô tả / thẻ, lọc **Tất cả / Của tôi / Có sẵn / Yêu thích**, bấm ⭐ để ghim. Chọn một giọng để xem chi tiết, nghe mẫu gốc (giọng có sẵn) hoặc gõ một câu để **nghe thử**; **Dùng ở Đọc văn bản** chuyển sang trang đó với giọng đã chọn sẵn. Xuất / nhập tệp `.vcp` để sao lưu hoặc chuyển giọng sang máy khác.

### 📚 Quản lý mô hình

![Quản lý mô hình](docs/screenshots/vi/model.webp)

Chia 3 mục: **Mô hình AI**, **AI dịch phụ đề** và **Phần cứng** (chọn GPU / CPU, tự giải phóng VRAM). Ở mục Mô hình AI, mỗi mô hình một hàng kèm dung lượng và trạng thái: mô hình giọng đọc AI và các bản nhận dạng (Tiny, Base, Small, Turbo, Large v3). Tải riêng bản nào cần, đổi được **thư mục lưu mô hình** (ví dụ sang ổ D cho nhẹ ổ C - chép thư mục mô hình cũ sang, hoặc để ứng dụng tải lại). Ở đây cũng cài đặt nhà cung cấp **LLM** cho trang Dịch phụ đề và thời gian **Tự giải phóng bộ nhớ GPU sau**.

### 🗒 Hàng chờ tạo *(gói trả phí)*

Thay vì tạo từng kịch bản rồi xuất tay, bấm **Thêm hàng chờ** để lưu kịch bản + giọng + cài đặt hiện tại thành một việc có **tên và thư mục lưu riêng**. **Chạy hàng chờ** - ứng dụng tự làm lần lượt và tự lưu tệp. Mỗi việc hiện tiến độ `X/N câu` để biết việc nào thiếu câu do lỗi; **Mở lại** nạp việc về thẻ để sửa (câu lỗi được đánh dấu ❌). Đóng ứng dụng mở lại vẫn còn nguyên hàng chờ.

### 🔗 MCP & REST API *(gói trả phí)*

![MCP & REST API](docs/screenshots/vi/webhook.webp)

Nối AI agent (Claude Code, Codex, Cursor, Claude Desktop...) qua **MCP** chỉ bằng một câu dán vào agent, hoặc gọi REST API.

- **MCP:** chọn agent, bấm **Sao chép** rồi dán câu đó cho agent. Agent tự cài kết nối, sau đó xem được kho giọng và tạo giọng giúp bạn. Câu này có kèm khoá API nên chỉ dán vào agent của chính bạn.
- **REST API:** có sẵn mẫu **cURL**, **Python** và **n8n / Make**, thêm một câu để nhờ AI agent viết mã giúp.
- **Máy chủ:** mặc định chạy ở `127.0.0.1:8766` (chỉ máy này gọi được), có khoá API, tuỳ chọn tự khởi động và nhật ký yêu cầu. Máy chủ đang tắt thì bấm **Sao chép** ở khối MCP hoặc REST API sẽ bật giúp. Đổi IP sang `0.0.0.0` / IP LAN để máy khác gọi vào - khi đó khoá API đi qua HTTP không mã hoá.

Tài liệu đầy đủ: [`docs/WEBHOOK_INTEGRATION.vi.md`](docs/WEBHOOK_INTEGRATION.vi.md).

---

## Mẹo dùng

<details>
<summary><b>Tinh chỉnh âm thanh - 6 chế độ xử lý</b></summary>

Trong mục **Tinh chỉnh âm thanh** của ba thẻ tạo giọng (đổi ở một thẻ, hai thẻ kia tự đồng bộ):

- 📻 **Phát thanh** *(mặc định)* - chuẩn radio/podcast, ấm, nén gọn.
- 🎬 **Điện ảnh** - vang rộng, nén nhẹ.
- 🎙️ **Podcast** - mic gần, nén mạnh, không vang.
- ☀️ **Ấm** - trầm dày, cảm giác ấm áp.
- ✨ **Sáng** - cao sắc nét, thoáng đãng.
- 🔇 **Nguyên bản** - giữ nguyên đầu ra của mô hình.

**Cân đều âm lượng các câu** cân theo độ to tai người nghe (RMS) nên hết câu to câu nhỏ. Muốn âm thanh thô của mô hình: chọn **Nguyên bản** và bỏ tích ô này.

</details>

<details>
<summary><b>Thẻ biểu cảm</b></summary>

Gõ thẻ vào văn bản (giữ nguyên ngoặc vuông, đặt riêng hoặc xen giữa câu, ví dụ `Buồn cười quá [laughter] mình không nhịn được.`) - giọng phát ra âm thanh tương ứng thay vì đọc thành chữ. Không cần nhớ: nút **Mẫu thẻ biểu cảm** cho tra và chèn thẳng.

| Thẻ | Âm thanh |
|---|---|
| `[laughter]` | Tiếng cười |
| `[sigh]` | Tiếng thở dài |
| `[confirmation-en]` | Đồng tình - "mm-hmm" |
| `[question-en]` · `[question-ah]` · `[question-oh]` · `[question-ei]` · `[question-yi]` | Ngữ điệu hỏi |
| `[surprise-ah]` · `[surprise-oh]` · `[surprise-wa]` · `[surprise-yo]` | Ngạc nhiên |
| `[dissatisfaction-hnn]` | Khó chịu - "hnn" |

Mức độ thể hiện thay đổi theo ngôn ngữ và giọng - nên thử trên một câu ngắn trước.

</details>

<details>
<summary><b>Từ điển phát âm</b></summary>

Văn bản có `%`, `$`, `°C`, `m²`, tên thương hiệu…? Mở **Từ điển** trên thanh công cụ bất cứ lúc nào để xem và thêm từ bằng nút **+ Thêm từ**. Trước khi tạo giọng, ứng dụng cũng hỏi cách đọc các ký tự / từ mới gặp: bạn gõ cách đọc một lần (ví dụ `%` → `phần trăm`) và ứng dụng nhớ theo từng ngôn ngữ đầu ra.

</details>

<details>
<summary><b>Tốc độ & phụ đề khi xuất</b></summary>

- **Tốc độ đọc** nằm ở thẻ **Cài đặt** bên phải, mục *Cài đặt nâng cao*; ở Hội thoại nhóm, mỗi giọng có tốc độ riêng. Tệp xuất giữ đúng tốc độ đó, không méo cao độ.
- **Xuất kèm phụ đề (.srt)** tạo tệp `.srt` cùng tên cạnh tệp âm thanh, mốc thời gian lấy từ độ dài thực của từng câu sau khi chỉnh tốc độ.
- **Khớp thời lượng phụ đề**: khi kịch bản nhập từ `.srt`, mỗi câu được đọc nhanh lại (tối đa 1.8×) để vừa ô phụ đề - không bao giờ kéo chậm.

</details>

<details>
<summary><b>Tự động giải phóng bộ nhớ</b></summary>

Để ứng dụng không dùng một lúc (mặc định 5 phút), mô hình AI tự được dỡ khỏi VRAM/RAM cho máy nhẹ; lần thao tác kế tiếp ứng dụng nạp lại. Chỉnh thời gian hoặc tắt hẳn trong **Quản lý mô hình → Phần cứng → Tự giải phóng bộ nhớ GPU sau**.

</details>

---

## Yêu cầu hệ thống

|   | Tối thiểu | Khuyến nghị |
|---|---|---|
| **Hệ điều hành** | Windows 10 (64-bit), macOS 12 trên Apple Silicon | Windows 11, macOS 13 trở lên |
| **Windows** | GPU NVIDIA có CUDA, từ **RTX 2060**; RAM 8 GB | **RTX 3060 12 GB VRAM** trở lên; RAM 16 GB |
| **Mac** | Apple Silicon **M1** trở lên, **16 GB RAM** | M2 / M3 / M4, RAM nhiều hơn |
| **Ổ cứng** | 10 GB trống (mô hình + cache) | 20 GB trở lên, SSD |
| **Mạng** | Cần Internet để đăng nhập/kiểm tra bản quyền và tải mô hình | |

- **Windows:** cần card NVIDIA có CUDA từ **RTX 2060** trở lên (compute capability ≥ 7.0) và driver hỗ trợ CUDA 12.8; để chạy ổn định nên dùng **RTX 3060 12 GB VRAM** trở lên. Card cũ hơn như GTX 10-series được tự phát hiện và chuyển sang CPU - chậm hơn khoảng 5-10 lần, chỉ nên dùng để thử.
- **macOS:** chỉ hỗ trợ **Apple Silicon M1 trở lên với 16 GB RAM trở lên**, tăng tốc bằng Metal.

---

## Nơi lưu dữ liệu

| Gì | Windows | macOS |
|---|---|---|
| Âm thanh xuất ra (mặc định) | `Documents\G-Labs Voice Studio\output` | `~/Documents/G-Labs Voice Studio/output` |
| Cài đặt, phiên đăng nhập | `%APPDATA%\G-Labs Voice Studio` | `~/Library/Application Support/G-Labs Voice Studio` |
| Kho giọng của bạn | `%APPDATA%\G-Labs Voice Studio\voice_studio\voices` | `~/Library/Application Support/G-Labs Voice Studio/voice_studio/voices` |
| Mô hình AI | `%APPDATA%\G-Labs Voice Studio\voice_studio\model` (hoặc thư mục bạn chọn) | `~/Library/Application Support/G-Labs Voice Studio/voice_studio/model` (hoặc thư mục bạn chọn) |
| Hàng chờ tạo | `%APPDATA%\G-Labs Voice Studio\voice_studio\queue` | `~/Library/Application Support/G-Labs Voice Studio/voice_studio/queue` |

Muốn chuyển kho giọng sang máy khác, dùng **sao lưu/phục hồi `.vcp`** trong khung Kho giọng.

---

## Khắc phục sự cố

**Mở lần đầu rất lâu, màn hình chờ đứng yên** - Windows/macOS đang quét bảo mật lần đầu; chờ 30-60 giây, đừng tắt. Các lần sau nhanh hơn.

**Windows hiện bảng "Windows protected your PC"** - ứng dụng đã ký số DUCKMARTIANS, nhưng SmartScreen vẫn có thể cảnh báo với bản vừa phát hành. Kiểm tra nhà phát hành là DUCKMARTIANS rồi bấm **More info → Run anyway**.

**macOS báo ứng dụng bị hỏng / không mở được** - ứng dụng chưa được Apple chứng thực. Chuột phải → **Open** ở lần đầu, hoặc chạy `xattr -dr com.apple.quarantine "/Applications/G-Labs Voice Studio.app"`.

**Thông báo "Đã chuyển sang chạy bằng CPU"** - card đồ hoạ không tương thích (ví dụ GTX 10-series). Mọi tính năng vẫn chạy, chỉ chậm hơn; muốn nhanh cần NVIDIA RTX 20-series trở lên hoặc Mac Apple Silicon.

**Mỗi lần chỉ tạo được 1 dòng** - bạn đang ở bản dùng thử. Mua gói trả phí để tạo không giới hạn dòng.

**Bị đăng xuất, báo tài khoản đăng nhập ở thiết bị khác** - một tài khoản chỉ chạy một máy tại một thời điểm; đăng nhập lại trên máy bạn muốn dùng.

**Giọng sao chép đọc sai lời / lạc giọng** - *Văn bản mẫu* phải khớp chính xác lời trong đoạn mẫu; chọn đoạn mẫu rõ, ít tạp âm.

**Ký tự đặc biệt bị đọc sai (`100%`, `25°C`…)** - thêm cách đọc trong **Từ điển**.

**Ổ C bị đầy vì mô hình** - đổi thư mục lưu mô hình trong **Quản lý mô hình**, rồi chép thư mục mô hình cũ sang hoặc để ứng dụng tải lại.

**Trang Dịch phụ đề không có mô hình để chọn** - vào **Quản lý mô hình → AI dịch phụ đề**, cài và đăng nhập một công cụ dòng lệnh (Claude CLI, Antigravity CLI, Codex CLI), thiết lập 9Router hoặc điền khoá API, rồi bấm **Làm mới danh sách**.

**Cần xem lỗi chi tiết** - mở **Cài đặt → Hỗ trợ → Nhật ký → Mở**.

---

📖 [Trang giới thiệu](https://duckspace.net/voice-studio/) · [Nhật ký thay đổi](CHANGELOG.md) · [Discord](https://discord.gg/munMZEBMw5)

© 2026 Duck Martians AI Labs. Tất cả các quyền được bảo lưu.
