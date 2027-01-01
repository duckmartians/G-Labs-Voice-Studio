<h1 align="center">G-Labs Voice Studio: Nhân bản giọng, đọc văn bản bằng AI trên máy</h1>

<p align="center"><b>Nhân bản giọng, đọc văn bản, hội thoại nhiều giọng và tách phụ đề bằng AI chạy ngay trên máy bạn - âm thanh không gửi lên máy chủ.</b></p>

<p align="center">
  <a href="README.md">English</a> ·
  <b>Tiếng Việt</b>
</p>

<p align="center">
  <a href="https://glab.duckmartians.info/download/voice/win"><img alt="G-Labs Voice Studio: Tải về Windows" src="https://img.shields.io/badge/T%E1%BA%A3i%20v%E1%BB%81-Windows-0078D6?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI%2BPHBhdGggZD0iTTAgMGgxMS40djExLjRIMHpNMTIuNiAwSDI0djExLjRIMTIuNnpNMCAxMi42aDExLjRWMjRIMHpNMTIuNiAxMi42SDI0VjI0SDEyLjZ6Ii8%2BPC9zdmc%2B&logoColor=white"></a>
  <a href="https://apps.microsoft.com/detail/XPFMB54DHFL7QS"><img alt="G-Labs Voice Studio: Tải về Microsoft Store" src="https://img.shields.io/badge/T%E1%BA%A3i%20v%E1%BB%81-Microsoft%20Store-0067B8?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI%2BPHBhdGggZD0iTTAgMGgxMS40djExLjRIMHpNMTIuNiAwSDI0djExLjRIMTIuNnpNMCAxMi42aDExLjRWMjRIMHpNMTIuNiAxMi42SDI0VjI0SDEyLjZ6Ii8%2BPC9zdmc%2B&logoColor=white"></a>
  <a href="https://glab.duckmartians.info/download/voice/mac-arm64"><img alt="G-Labs Voice Studio: Tải về Mac Apple Silicon" src="https://img.shields.io/badge/T%E1%BA%A3i%20v%E1%BB%81-Mac%20Apple%20Silicon-111111?style=for-the-badge&logo=apple&logoColor=white"></a>
  <a href="https://duckspace.net/voice-studio/"><img alt="Trang web" src="https://img.shields.io/badge/Trang%20web-duckspace.net-E8590C?style=for-the-badge"></a>
</p>

<p align="center"><a href="https://duckspace.net/voice-studio/"><img alt="G-Labs Voice Studio - Nhân bản giọng, đọc văn bản bằng AI trên máy" src="docs/screenshots/vi/cover.webp" width="860"></a></p>

Ứng dụng giọng nói AI chạy trên máy: nhân bản giọng từ mẫu 5-10 giây, đọc văn bản đa ngôn ngữ, hội thoại nhiều giọng, tách và dịch phụ đề, MCP &amp; REST API cho AI agent.

**Hướng dẫn đầy đủ, ảnh và video: [duckspace.net/voice-studio](https://duckspace.net/voice-studio/)**

---

## Bắt đầu

### Tải về

Tải bản mới nhất tại [duckspace.net](https://duckspace.net/voice-studio/) hoặc bấm liên kết dưới đây:

| Máy của bạn | Tải về | Ghi chú |
|---|---|---|
| 🪟 **Windows 10/11 (64-bit)** | [Windows](https://glab.duckmartians.info/download/voice/win) · [Microsoft Store](https://apps.microsoft.com/detail/XPFMB54DHFL7QS) | Bộ cài đã ký số, không cần quyền quản trị |
| 🍎 **Mac chip Apple (M1/M2/M3/M4…)** | [macOS Apple Silicon](https://glab.duckmartians.info/download/voice/mac-arm64) | Tệp `.dmg`, cần macOS 12 trở lên |

> **Mac chip Intel không được hỗ trợ** - chỉ có bản cho Apple Silicon. Không chắc Mac của bạn chip gì? Bấm biểu tượng  → **About This Mac**: dòng **Chip** ghi "Apple M…" là dùng được; dòng **Processor** ghi "Intel…" là không.

### Cài đặt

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

### Các bước đầu tiên

1. **Đăng nhập &amp; tải mô hình** - Đăng nhập Google để kiểm tra bản quyền, rồi tải mô hình giọng đọc một lần ở trang Quản lý mô hình; mô hình nhận dạng lời đã có sẵn cho 18 ngôn ngữ.
2. **Dán văn bản hoặc kịch bản** - Chọn thẻ Sao chép giọng, Đọc văn bản hoặc Hội thoại nhóm; dán văn bản hoặc nhập tệp .txt / .srt, rồi chọn giọng và ngôn ngữ.
3. **Nghe thử &amp; xuất tệp** - Nghe từng dòng, chỉnh tốc độ, tải riêng từng câu hoặc xuất gộp thành một tệp kèm phụ đề .srt.

[Xem video hướng dẫn](https://www.youtube.com/watch?v=QRePw0wIGKI)

---

## Tính năng

### Sao chép giọng

Nạp một mẫu giọng (5-10 giây là đủ), kéo khung chọn đoạn 3-30 giây ngay trên sóng âm, mép khung tự khớp vào khoảng lặng. Nút **AI gợi ý** tự nhận dạng lời trong mẫu để bạn khỏi gõ lại.

<img alt="G-Labs Voice Studio: Sao chép giọng" src="docs/screenshots/vi/clone.webp" width="760">

### Đọc văn bản &amp; thiết kế giọng

Chọn giọng trong kho hoặc tạo giọng mới theo giới tính, tuổi, cao độ (thêm khẩu âm khi đọc tiếng Anh). Đọc đa ngôn ngữ; văn bản dài được tự tách câu theo cách bạn chọn.

<img alt="G-Labs Voice Studio: Đọc văn bản &amp; thiết kế giọng" src="docs/screenshots/vi/tts.webp" width="760">

### Hội thoại nhóm

Viết kịch bản dạng `&lt;Tên&gt;: lời thoại`, gán mỗi nhân vật một giọng và tốc độ riêng, tạo cả cuộc hội thoại trong một lượt - hợp làm podcast, kịch truyền thanh.

<img alt="G-Labs Voice Studio: Hội thoại nhóm" src="docs/screenshots/vi/dialogue.webp" width="760">

### Đổi giọng &amp; lồng tiếng

Nạp video, nhận dạng lời (hoặc lấy phụ đề từ thẻ Dịch) rồi đọc lại từng dòng bằng giọng mới, vừa khít khung thời gian gốc. Xuất âm thanh hoặc video đã thay giọng, giữ nguyên nhạc nền gốc (tách bằng Demucs).

<img alt="G-Labs Voice Studio: Đổi giọng &amp; lồng tiếng" src="docs/screenshots/vi/voicechange.webp" width="760">

### Tách phụ đề

Nhận dạng lời từ MP3, WAV, M4A, FLAC, MP4, MOV…; dòng phụ đề được dựng theo mốc thời gian từng từ và ngắt ở chỗ nghỉ hơi. Mặc định dùng mô hình siêu nhẹ, chạy bằng CPU và có sẵn cho 18 ngôn ngữ; cần thì chọn Whisper từ Tiny đến Large v3. Xuất TXT hoặc SRT.

<img alt="G-Labs Voice Studio: Tách phụ đề" src="docs/screenshots/vi/asr.webp" width="760">

### Dịch phụ đề bằng AI

Dịch hoặc biên tập lại .srt, .vtt, .ass, .sbv, .txt bằng LLM bạn chọn (9Router, Claude CLI, Antigravity, Codex); mốc thời gian và số dòng giữ nguyên. **Bảng nhất quán** chốt tên riêng và cách xưng hô cho cả tệp. Claude CLI, Antigravity CLI, Codex CLI và 9Router cài được bằng một nút (gói trả phí).

<img alt="G-Labs Voice Studio: Dịch phụ đề bằng AI" src="docs/screenshots/vi/srt.webp" width="760">

### Quản lý mô hình

Mỗi mô hình một dòng kèm dung lượng và trạng thái: mô hình giọng đọc AI và 5 cỡ mô hình nhận dạng Whisper (Tiny, Base, Small, Turbo, Large v3). Mô hình nhận dạng siêu nhẹ có sẵn, không cần tải. Tải riêng từng mô hình, đổi được thư mục lưu.

<img alt="G-Labs Voice Studio: Quản lý mô hình" src="docs/screenshots/vi/model.webp" width="760">

### MCP &amp; REST API

Claude Code, Codex, Cursor, Claude Desktop điều khiển ứng dụng tạo giọng qua MCP, chép một câu là cài xong. Kèm REST API cục bộ (mặc định `127.0.0.1:8766`, có khoá API) cho n8n, Make, Zapier và script (gói trả phí).

<img alt="G-Labs Voice Studio: MCP &amp; REST API" src="docs/screenshots/vi/webhook.webp" width="760">

### Kho giọng

30 giọng mẫu có sẵn (nam và nữ, nhiều chất giọng), lưu thêm giọng tự tạo, ghim ⭐ giọng yêu thích; sao lưu ra tệp `.vcp` rồi phục hồi để chuyển sang máy khác.

<img alt="G-Labs Voice Studio: Kho giọng" src="docs/screenshots/vi/library.webp" width="760">

### Tinh chỉnh âm thanh

13 thẻ biểu cảm như `[laughter]`, `[sigh]` chèn thẳng vào văn bản; 6 chế độ âm thanh (Phát thanh, Điện ảnh, Podcast, Ấm, Sáng, Nguyên bản); từ điển phát âm ghi nhớ cách đọc những ký hiệu như `25°C`, `m²`.

<img alt="G-Labs Voice Studio: Tinh chỉnh âm thanh" src="docs/screenshots/vi/tune.webp" width="760">

### Hàng chờ tạo

Xếp nhiều việc, mỗi việc có kịch bản, giọng, cài đặt và thư mục lưu riêng; ứng dụng tự chạy lần lượt và lưu tệp, đóng ứng dụng mở lại hàng chờ vẫn còn (gói trả phí).

<img alt="G-Labs Voice Studio: Hàng chờ tạo" src="docs/screenshots/vi/queue.webp" width="760">

---

## Các gói

Dùng thử trên máy bạn trước, rồi mua gói trả phí khi cần làm số lượng lớn. Gói theo thời hạn, không tự gia hạn. Xem giá và thanh toán ngay trong ứng dụng.

| Gói | Bao gồm |
|---|---|
| **Dùng thử** | Giới hạn số dòng mỗi lượt tạo (mặc định 1 dòng) · Dùng thử các thẻ tạo giọng và Tách phụ đề · Cùng bản cài với gói trả phí |
| **Gói trả phí** | Tạo không giới hạn số dòng mỗi lượt · Hàng chờ tạo nhiều kịch bản · Dịch phụ đề bằng LLM · MCP &amp; REST API cho tự động hoá |

---

## Yêu cầu và thông tin

| | |
|---|---|
| **Hệ điều hành** | Windows 10/11 64-bit · macOS 12+ trên Apple Silicon (không hỗ trợ Mac Intel) |
| **RAM &amp; ổ cứng** | Windows tối thiểu 8 GB RAM, Mac tối thiểu 16 GB · nên có 16 GB RAM trở lên và 20 GB trống trên SSD |
| **GPU** | Windows: card NVIDIA có CUDA từ RTX 2060 trở lên (driver hỗ trợ CUDA 12.8), nên dùng RTX 3060 12 GB VRAM trở lên để chạy ổn định. Mac: Apple Silicon M1 trở lên với 16 GB RAM, chạy bằng Metal. Card cũ hơn như dòng GTX 10 sẽ tự chuyển sang CPU - chậm hơn khoảng 5-10 lần, chỉ hợp để dùng thử. |
| **Mô hình AI** | Tải vài GB ở lần đầu; sau đó việc tạo giọng và nhận dạng lời đều chạy trên máy |
| **Mạng &amp; tài khoản** | Cần Internet và đăng nhập Google để kiểm tra bản quyền. Thẻ Dịch phụ đề cần thêm một nhà cung cấp LLM (9Router, Claude CLI, Antigravity hoặc Codex). |
| **Ngôn ngữ giao diện** | 9 ngôn ngữ: Tiếng Việt, English, Português, Türkçe, 简体中文, हिन्दी, বাংলা, اردو, Русский |
| **Phân phối** | Windows: bộ cài .exe đã ký số · macOS: tệp .dmg. Có bản mới, ứng dụng tự tải ngầm rồi cài khi bạn đóng ứng dụng. |
| **Lưu ý khi cài** | Windows: ứng dụng đã ký số, nhà phát hành DUCKMARTIANS (nếu SmartScreen vẫn hiện với bản mới, bấm *More info → Run anyway*); macOS chuột phải → *Open* lần đầu. |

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

---

## Câu hỏi thường gặp

**Có dùng miễn phí được không?**<br>
Có - bản dùng thử cần đăng nhập Google và giới hạn số dòng mỗi lượt tạo (mặc định 1 dòng), đủ để kiểm tra máy bạn có chạy ổn không trước khi mua. Gói trả phí bỏ giới hạn và mở Dịch phụ đề, MCP &amp; REST API.

**Máy không có card NVIDIA dùng được không?**<br>
Được - ứng dụng tự phát hiện GPU không tương thích và chạy bằng CPU đa nhân, chậm hơn GPU khoảng 5-10 lần. Trên Mac chỉ hỗ trợ chip Apple Silicon (M1/M2/M3/M4…).

**Âm thanh có bị gửi lên máy chủ không?**<br>
Không. Sau khi tải mô hình, việc tạo giọng và nhận dạng lời đều chạy trên máy. Riêng thẻ Dịch phụ đề gửi nội dung phụ đề tới nhà cung cấp LLM bạn chọn. Máy chủ bản quyền chỉ nhận thông tin tài khoản và mã thiết bị - xem [Chính sách quyền riêng tư](https://duckspace.net/privacy.html#vi).

**Một tài khoản dùng mấy máy?**<br>
Một máy tại một thời điểm - đăng nhập ở thiết bị khác thì phiên trên máy cũ kết thúc.

**Có phải mua gói Plus/Max của G-Labs Studio không?**<br>
Không. Gói của Voice Studio là gói riêng, mua và gia hạn độc lập trên cùng tài khoản Google.

**Kết quả được lưu ở đâu?**<br>
Trong thư mục Tài liệu: `Documents/G-Labs Voice Studio`, trên cả Windows lẫn macOS; đổi được trong Cài đặt. Cài đặt và kho giọng nằm ở thư mục dữ liệu ứng dụng của hệ điều hành.

**Sao lần đầu mở ứng dụng lâu vậy?**<br>
Ở lần mở đầu tiên, Windows/macOS quét bảo mật nên có thể mất 30-60 giây; các lần sau sẽ nhanh hơn.

**macOS báo "ứng dụng bị hỏng"?**<br>
Ứng dụng chưa ký với Apple. Chuột phải → *Open*, hoặc chạy `xattr -cr "/Applications/G-Labs Voice Studio.app"`.

**Nối với n8n/Zapier được không?**<br>
Được, qua REST API của gói trả phí, cổng mặc định 8766. Mặc định chỉ máy này gọi được; nếu mở ra mạng LAN, khoá API sẽ đi qua HTTP không mã hoá.

**Xem giá và thanh toán ở đâu?**<br>
Xem giá và mua ngay trong ứng dụng (Cài đặt → Tài khoản và gói). Gói kích hoạt trên tài khoản Google bạn đăng nhập.

**Có hoàn tiền không?**<br>
Có, trong 24 giờ đầu tiên sau khi thanh toán - hãy dùng bản dùng thử để kiểm tra máy trước. Chi tiết ở [Chính sách hoàn tiền](https://duckspace.net/refunds.html#vi).

---

## Tài liệu

- [Hướng dẫn chi tiết](docs/GUIDE.vi.md): từng trang, từng tuỳ chọn và mẹo dùng
- [Lịch sử thay đổi](CHANGELOG.md)
- [Tài liệu MCP và REST API](WEBHOOK_INTEGRATION.vi.md)

---

## Công cụ khác

- [G-Labs Voiceover](https://duckspace.net/voiceover/)
- [G-Labs Story Machine](https://duckspace.net/story-machine/)
- [G-Labs Studio](https://duckspace.net/g-labs-studio/)
- [G-Labs Music Forge](https://duckspace.net/music-forge/)
- [Xem mọi ứng dụng](https://duckspace.net/apps/)

---

<p align="center"><a href="https://duckspace.net/">duckspace.net</a> · <a href="https://www.youtube.com/@duckmartians">YouTube</a> · <a href="https://t.me/+eXFkN4vi1Tg3Zjg9">Telegram</a></p>

<sub>G-Labs Voice Studio là phần mềm độc lập, không liên kết và không được NVIDIA, Apple, Google, Anthropic, OpenAI, n8n, Zapier hay Make tài trợ hoặc xác nhận. Tên các sản phẩm là thương hiệu của chủ sở hữu tương ứng. Bạn tự chịu trách nhiệm bảo đảm có quyền sử dụng giọng nói mình sao chép.</sub>
