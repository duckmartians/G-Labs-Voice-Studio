# G-Labs Voice Studio: hướng dẫn chi tiết

[Về README](../README.vi.md) · [duckspace.net/voice-studio](https://duckspace.net/voice-studio/)

---

## Đăng nhập & chọn gói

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
  <img alt="Giao diện G-Labs Voice Studio" width="900" src="screenshots/vi/cover.webp" />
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

![Sao chép giọng](screenshots/vi/clone.webp)

Bấm **Chọn...** để nạp tệp âm thanh mẫu, rồi kéo khung sáng trên sóng âm để chọn đoạn 3-30 giây (thả tay là mép tự khớp vào khoảng lặng) hoặc bấm **Tự chọn đoạn tốt nhất**.

- **Mẫu âm thanh quyết định chất lượng:** bản sao học cả giọng lẫn tiếng ồn, tiếng vang và nhạc có trong mẫu. Chọn đoạn sạch nhất 5-15 giây; có nhạc nền thì bấm **Tách lời khỏi nhạc** trước.
- **Văn bản mẫu phải khớp lời trong đoạn mẫu từng chữ** (đủ dấu câu, đúng chính tả). Nút **AI gợi ý** nhận dạng giúp bạn, nhưng hãy vừa nghe vừa đọc lại và sửa chỗ sai: lời mẫu sai thì giọng sao chép cũng sai.

Gõ một câu thử, **Bắt đầu chạy**, nghe thử rồi đặt tên và **Lưu vào Kho giọng** ở khung bên phải.

### 🎛️ Đọc văn bản

![Đọc văn bản](screenshots/vi/tts.webp)

Ở thẻ **Giọng** bên phải, chọn **Giọng có sẵn** trong kho, hoặc **Giọng ngẫu nhiên** để tạo giọng mới theo *Giới tính, Độ tuổi, Cao độ* (khẩu âm cho tiếng Anh nằm ở **Cài đặt → Cài đặt chung**). Tạo lại một câu vẫn giữ đúng giọng vừa tạo; ưng thì **Lưu** vào kho để dùng lại.

Bấm một câu để sửa chữ, thêm **khoảng nghỉ** trước câu hoặc **tạo lại** riêng câu đó; timeline bên dưới phát cả bài, kéo vạch phát để tua. **Từ điển** dạy ứng dụng cách đọc ký tự như `25°C`, `100%` (lưu cho mọi lần sau); **Thẻ biểu cảm** chèn `[laughter]`, `[sigh]`… vào văn bản. Tốc độ đọc và 6 kiểu âm thanh nằm trong thẻ **Cài đặt**.

### 💬 Hội thoại nhóm

![Hội thoại nhóm](screenshots/vi/dialogue.webp)

Viết kịch bản nhiều nhân vật - hợp với podcast, kịch truyền thanh, phỏng vấn:

```
<MC>: Xin chào quý vị và các bạn.
<Mai>: Em chào anh chị, em rất vui khi được tham gia chương trình.
<Minh>: Hôm nay chúng ta sẽ nói về gì ạ?
```

Tên nhân vật đặt trong `< >` ở đầu dòng (dấu `:` có thể bỏ, tên không phân biệt hoa thường). Bấm **Mẫu hội thoại** để xem ví dụ, rồi **Phân tích hội thoại** - thẻ **Giọng** bên phải có một thẻ cho mỗi nhân vật để gán giọng trong kho và **Tốc độ** riêng (0.5× → 2×). Timeline hiện mỗi giọng một hàng; kéo câu sang hàng khác để đổi người đọc.

### 🔁 Đổi giọng

![Đổi giọng](screenshots/vi/voicechange.webp)

Nạp video hoặc âm thanh rồi bấm **Nhận dạng lời** - hoặc nhận phụ đề từ Tách phụ đề / Dịch phụ đề bằng nút **Sang Đổi giọng** (mang theo cả video gốc). Mỗi câu phụ đề thành một dòng gắn đúng mốc thời gian gốc; chọn giọng mới và ngôn ngữ đọc rồi **Tạo giọng** - **Khớp phụ đề** giữ mỗi câu gọn trong khung của nó.

Màn xem cho nghe so sánh **Gốc / Giọng mới / Giọng mới + nền** (nhạc nền được tách khỏi giọng cũ bằng Demucs, tự tải khoảng 80 MB lần đầu). Xuất 6 kiểu: chỉ giọng mới, giọng mới + nhạc nền gốc, giọng mới + tiếng gốc nhỏ - dạng âm thanh hoặc ghép thẳng vào video.

> **Lồng tiếng video sang ngôn ngữ khác:** Tách phụ đề → **Sang Dịch phụ đề** → dịch → **Sang Đổi giọng** → chọn giọng + ngôn ngữ đọc → Tạo giọng → Xuất video.

### 📝 Tách phụ đề

![Tách phụ đề](screenshots/vi/asr.webp)

Chọn tệp âm thanh/video (MP3, WAV, M4A, FLAC, MP4, MOV…), chọn ngôn ngữ đang nói và mô hình nhận dạng (Tiny → Large v3, mỗi bản ghi rõ VRAM cần dùng), rồi bấm **Nhận dạng lời**. Dòng phụ đề được dựng theo mốc thời gian từng từ, ngắt ở chỗ nghỉ hơi thật / hết câu / trần ký tự; ba ô **Tối đa mỗi câu**, **Dài nhất mỗi câu**, **Ngắt câu khi nghỉ** đổi số là bảng cập nhật ngay, không cần nhận dạng lại. Sửa trực tiếp trong bảng, xuất `.srt`, `.vtt` hoặc `.txt`.

### 🌐 Dịch phụ đề *(gói trả phí)*

![Dịch phụ đề](screenshots/vi/srt.webp)

Dịch phụ đề sang ngôn ngữ khác hoặc biên tập lại chính tả, ngắt câu - **chỉ phần chữ thay đổi, mốc thời gian và số dòng giữ nguyên**.

1. Chuẩn bị một lần ở **Quản lý mô hình → AI dịch phụ đề**, chọn một trong ba cách: **công cụ dòng lệnh** (Claude CLI, Antigravity CLI hoặc Codex CLI: bấm **Cài tự động** rồi **Đăng nhập**), **9Router** (cổng nối chạy trên máy bạn, cần Node.js 20 trở lên: bấm **Cài tự động**, **Khởi động**, rồi nối nguồn mô hình trong **Mở bảng điều khiển**), hoặc **API trực tiếp** bằng khoá của bạn (DeepSeek, Gemini, OpenRouter, Groq, Qwen, Kimi, Mistral: nút **Hướng dẫn** chỉ cách lấy khoá). Chưa thấy mô hình mới thì bấm **Làm mới danh sách**.
2. **Mở tệp** `.srt`, `.vtt`, `.ass`, `.sbv`, `.txt` - hoặc **Lấy từ Tách phụ đề**. Tệp `.txt` không có mốc thời gian thì ứng dụng tính giờ tạm và báo rõ.
3. Nên bấm **Tối ưu câu trước khi dịch**: nối các mảnh bị ngắt giữa câu (hay gặp ở phụ đề xuất từ ứng dụng dựng phim), có bảng xem trước kiểu *"120 dòng → 68 dòng"* trước khi **Áp dụng**.
4. Chọn chế độ **Dịch**, **Biên tập** hoặc **Dịch + Biên tập**, chọn ngôn ngữ đích và mô hình, bấm nút chạy (ví dụ **Dịch · 120 câu**).
5. **Bảng nhất quán** chốt tên riêng, thuật ngữ và cách xưng hô cho cả tệp rồi gửi kèm mọi đoạn; sửa tay được, và có tuỳ chọn dừng cho bạn duyệt trước khi dịch.
6. Kiểm lại cột kết quả (dòng AI trả thiếu có dấu ⚠ và giữ chữ gốc), chọn **SRT / VTT / TXT** rồi **Xuất**.

### 🗂️ Kho giọng

![Kho giọng](screenshots/vi/library.webp)

Mọi giọng ở một chỗ: tìm theo tên / mô tả / thẻ, lọc **Tất cả / Của tôi / Có sẵn / Yêu thích**, bấm ⭐ để ghim. Chọn một giọng để xem chi tiết, nghe mẫu gốc (giọng có sẵn) hoặc gõ một câu để **nghe thử**; **Dùng ở Đọc văn bản** chuyển sang trang đó với giọng đã chọn sẵn. Xuất / nhập tệp `.vcp` để sao lưu hoặc chuyển giọng sang máy khác.

### 📚 Quản lý mô hình

![Quản lý mô hình](screenshots/vi/model.webp)

Chia 3 mục: **Mô hình AI**, **AI dịch phụ đề** và **Phần cứng** (chọn GPU / CPU, tự giải phóng VRAM). Ở mục Mô hình AI, mỗi mô hình một hàng kèm dung lượng và trạng thái: mô hình giọng đọc AI và các bản nhận dạng (Tiny, Base, Small, Turbo, Large v3). Tải riêng bản nào cần, đổi được **thư mục lưu mô hình** (ví dụ sang ổ D cho nhẹ ổ C - chép thư mục mô hình cũ sang, hoặc để ứng dụng tải lại). Ở đây cũng cài đặt nhà cung cấp **LLM** cho trang Dịch phụ đề và thời gian **Tự giải phóng bộ nhớ GPU sau**.

### 🗒 Hàng chờ tạo *(gói trả phí)*

Thay vì tạo từng kịch bản rồi xuất tay, bấm **Thêm hàng chờ** để lưu kịch bản + giọng + cài đặt hiện tại thành một việc có **tên và thư mục lưu riêng**. **Chạy hàng chờ** - ứng dụng tự làm lần lượt và tự lưu tệp. Mỗi việc hiện tiến độ `X/N câu` để biết việc nào thiếu câu do lỗi; **Mở lại** nạp việc về thẻ để sửa (câu lỗi được đánh dấu ❌). Đóng ứng dụng mở lại vẫn còn nguyên hàng chờ.

### 🔗 MCP & REST API *(gói trả phí)*

![MCP & REST API](screenshots/vi/webhook.webp)

Nối AI agent (Claude Code, Codex, Cursor, Claude Desktop...) qua **MCP** chỉ bằng một câu dán vào agent, hoặc gọi REST API.

- **MCP:** chọn agent, bấm **Sao chép** rồi dán câu đó cho agent. Agent tự cài kết nối, sau đó xem được kho giọng và tạo giọng giúp bạn. Câu này có kèm khoá API nên chỉ dán vào agent của chính bạn.
- **REST API:** có sẵn mẫu **cURL**, **Python** và **n8n / Make**, thêm một câu để nhờ AI agent viết mã giúp.
- **Máy chủ:** mặc định chạy ở `127.0.0.1:8766` (chỉ máy này gọi được), có khoá API, tuỳ chọn tự khởi động và nhật ký yêu cầu. Máy chủ đang tắt thì bấm **Sao chép** ở khối MCP hoặc REST API sẽ bật giúp. Đổi IP sang `0.0.0.0` / IP LAN để máy khác gọi vào - khi đó khoá API đi qua HTTP không mã hoá.

Tài liệu đầy đủ: [`docs/WEBHOOK_INTEGRATION.vi.md`](WEBHOOK_INTEGRATION.vi.md).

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
