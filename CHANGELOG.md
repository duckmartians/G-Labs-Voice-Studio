# Changelog

## v2.0.8 - duckmartians

### Tính năng mới

- **Mô hình nhận dạng lời siêu nhẹ** - nay là lựa chọn mặc định ở Tách phụ đề, Đổi giọng và gợi ý lời của Sao chép giọng. Chạy bằng CPU, không chiếm bộ nhớ card đồ hoạ.
- Mô hình này có sẵn trong bộ cài cho 18 ngôn ngữ, dùng được ngay cả khi không có mạng. Ngôn ngữ khác tải thêm khoảng 35 MB ở lần dùng đầu.

### Cải thiện

- Tải mô hình giọng đọc: mất mạng hay tắt ứng dụng giữa chừng thì lần sau tải tiếp phần còn lại, không phải tải lại từ đầu.
- Tải thủ công: tải trực tiếp một tệp, không còn qua Google Drive.
- Whisper vẫn còn trong danh sách, nên chọn khi lời nói xen nhiều từ tiếng nước ngoài. Ai đã chọn Whisper thì giữ nguyên lựa chọn.

### Sửa lỗi

- Mất mạng khi tải mô hình nhận dạng: thông báo hiện đúng ngôn ngữ giao diện.

## v2.0.7 - duckmartians

### Tính năng mới

- Giao diện mới gọn hơn, sáng / tối theo hệ thống, màu nhấn theo Windows; Cài đặt gom về một trang.
- Máy chủ MCP: Claude Code, Codex, Cursor, Claude Desktop điều khiển được ứng dụng để tạo giọng, chép một câu là cài xong. REST API có sẵn mẫu cURL, Python, n8n / Make.
- Tự cập nhật trong ứng dụng: tải ngầm bộ cài, rớt mạng thì tải tiếp, tải xong bấm "Đóng và mở bản mới" là cài.
- Cài Claude CLI, Antigravity CLI, Codex CLI và 9Router bằng một nút để dịch phụ đề.

### Cải thiện

- Hộp thanh toán đơn giản hơn: chọn thời hạn, chọn cách trả, luôn thấy hạn dùng mới; tiền về được báo ngay cả khi đã sang trang khác.
- Từ điển phát âm mở được bất cứ lúc nào và tự thêm từ.
- Ô chọn ngôn ngữ hiện tên theo ngôn ngữ giao diện, gõ tên tiếng Anh cũng tìm được.
- Bố cục gọn ở cửa sổ nhỏ và khi phóng to màn hình; biểu tượng và chữ thẳng hàng ở mọi trang.
- Card đồ hoạ không tương thích thì tự chuyển sang CPU.

### Sửa lỗi

- Hàng chờ không còn kẹt khi mô hình không nạp được hoặc bấm Dừng lúc đang nạp.
- Hỏi trước khi xoá các câu đã tạo giọng; chữ sửa trên bảng không còn mất.
- Dừng hoặc lỗi giữa chừng khi xuất không còn làm hỏng tệp cũ cùng tên.
- Dịch phụ đề: nút Dừng ngắt ngay, hỏi trước khi bỏ kết quả chưa lưu, đọc được tệp SRT thiếu dòng trống.
- Tách câu không còn cắt giữa số như 3,5 hay 1.250.000.
- Sao chép giọng dùng ngay kết quả tách lời khỏi nhạc; Đổi giọng nghe thử đúng âm lượng.
- Kết quả lưu vào Tài liệu\G-Labs Voice Studio, dễ tìm hơn; thư mục đã chọn không còn thì tự về mặc định, hàng chờ báo rõ lý do lỗi.
- Gửi bản dịch từ Dịch phụ đề sang Đổi giọng tự chọn đúng ngôn ngữ đọc.

## v2.0.3 - duckmartians

Video hướng dẫn đầy đủ: https://www.youtube.com/watch?v=3J8GdUEfFlI

### Mới

- **Đổi giọng (tab mới)**: nạp video, nhận dạng lời hoặc nhận phụ đề đã dịch, đọc lại từng câu bằng giọng mới gọn trong khung thời gian gốc. Nghe so sánh Gốc / Giọng mới / Giọng mới + nền; xuất 6 kiểu (âm thanh hoặc ghép thẳng vào video), giữ nguyên nhạc nền gốc (tách bằng Demucs). Lồng tiếng sang ngôn ngữ khác: Tách phụ đề → Dịch phụ đề → Sang Đổi giọng.
- **Kho giọng (trang mới)**: tìm, lọc Của tôi / Có sẵn / Yêu thích, nghe thử bằng câu tự gõ, dùng ngay ở Đọc văn bản, xuất / nhập `.vcp`.
- **Sao chép giọng thành "Phòng thu giọng"**: 4 bước Mẫu · Lời mẫu · Nghe thử · Lưu, nút Tự chọn đoạn tốt nhất và Tách lời khỏi nhạc.
- **Giao diện mới** cho Đọc văn bản, Hội thoại nhóm, Tách và Dịch phụ đề: thanh bên chia nhóm, khung bên phải (Câu / Giọng / Cài đặt / Hàng chờ), timeline nhiều track kéo được vạch phát, ô Ngôn ngữ đọc trên thanh công cụ.
- **Giọng ngẫu nhiên** tạo lại một câu vẫn giữ đúng giọng vừa tạo; khẩu âm (chỉ tiếng Anh) nằm ở Cài đặt → Chung.
- Mặc định tách câu **Gộp thông minh**; mở app vào Đọc văn bản, danh sách trống thì mở sẵn Văn bản gốc.

### Chất lượng giọng

- Câu ngắn (1-3 từ) không còn bị cụt chữ hay thừa tiếng: tự đọc lại câu hỏng, chọn bản rõ nhất.
- Cắt khoảng lặng đầu / cuối câu chính xác hơn, không ăn mất phụ âm đầu nhẹ.
- Phụ đề tách ra khớp tiếng hơn (trước hay sớm hơn lời khoảng 0,4 giây); tệp im lặng / chỉ có nhạc không còn ra câu bịa.

### Sửa lỗi

- Sửa ở Văn bản gốc rồi quay lại bảng không còn xoá giọng đã tạo không hỏi; Hội thoại có dòng thiếu nhãn nhân vật thì báo lỗi, không chạy trên bảng cũ.
- App đứng yên không còn tốn CPU; nút Có / Không của hộp thoại theo ngôn ngữ app.
- 9Router: model của tài khoản đăng nhập qua 9Router không còn bị ẩn.
- Bản Windows: một thư mục duy nhất, chạy thẳng `G-Labs-Voice-Studio.exe` (bỏ thư mục con `data`).

## v2.0.2 - duckmartians

### Sửa lỗi

- **Thiết kế giọng**: dấu phẩy toàn khổ `，` và phương ngữ (`河南话`…) bị hỏng mã → mô tả tiếng Trung báo lỗi, phương ngữ không ép tiếng Trung.
- **Tệp giọng `.vcp`**: nạp ở chế độ an toàn (tệp chia sẻ không chạy được mã); nhập lại giọng có sẵn đã xuất không còn bị che/không xoá được.
- **License**: nhiều nơi kiểm cùng lúc không còn gây đăng xuất oan.
- **Cài đặt**: `settings.json` không còn bị xoá trắng khi tệp lỗi/ghi chồng.
- **Xuất file**: không nạp hết audio vào RAM, RAM không còn tăng dần sau mỗi lần xuất; nút Xuất mở lại sau khi bấm Dừng hoặc gặp lỗi.
- **Tách phụ đề**: đổi model nhận dạng giữa chừng không còn làm cụt kết quả âm thầm; đoạn nhận dạng lỗi được báo ra.
- **Dịch phụ đề**: nạp tệp mới khi đang dịch bị chặn (trước ghi nhầm bản dịch cũ vào tệp mới); lỗi xác thực dừng job ngay; nhận phụ đề không có trường giờ (`00:01.000`, kiểu YouTube).
- **Hàng chờ tạo**: không sửa cấu hình mastering chung trong lúc chạy.
- **Bảng kịch bản**: khoá xoá/tách/nhập dòng khi đang tạo (trước audio có thể rơi nhầm dòng).
- **Webhook**: một client treo không còn chặn cả API; giới hạn thân request 1 MB; trạng thái `completed` luôn kèm `results`; URL kết quả đúng địa chỉ khi gọi qua LAN.
- **Cập nhật**: nút tải tự động tải được bản mới; tệp tải thiếu byte bị coi là lỗi.
- Mac: bộ mã hoá âm thanh ở lại CPU; App Nap không còn bị bật lại trong bản DMG.

### Nhanh & nhẹ hơn

- Splash hiện gần như ngay khi mở app (trước phải chờ nạp torch/transformers ~4-16 s).
- Tạo giọng tốn ít VRAM hơn (chỉ tính logits ở đoạn cần đọc); model nhận dạng được gỡ khỏi GPU khi phải nhường chỗ cho TTS.
- Hết đơ giao diện: dò phần cứng, dựng thanh nghe thử, tải MP3 từng dòng đều chạy nền; kho giọng không dựng lại danh sách mỗi lần chuyển tab.
- Ghép audio / cross-fade nhanh hơn nhiều lần với kịch bản dài.
- Gói cài nhẹ bớt: bỏ header C++ của torch, ~440 model transformers không dùng, onnxruntime; build nhanh hơn.

### Khác

- Bổ sung bản dịch còn thiếu cho 7 ngôn ngữ; launcher Windows chạy được trong thư mục có ký tự Unicode.

## v2.0.0 - duckmartians

### Dịch phụ đề (tab mới - gói trả phí)

- **Dịch & biên tập SRT bằng LLM, khoá cứng theo cue**: LLM chỉ được đổi phần chữ; timing và số dòng bất biến. Cue nào model trả thiếu/rỗng thì giữ nguyên text gốc + cờ ⚠ (fail-per-cue, không fail cả job); mỗi chunk lỗi retry 1 lần.
- **Nhập nhiều định dạng**: `.srt`, `.vtt` (parser SRT đã chịu được dấu thập phân `.` và header WEBVTT), `.ass`/`.ssa` (đọc dòng `Format:` trong `[Events]` thay vì đếm dấu phẩy, xử lý centisecond + `\N` + khối `{\pos}`), `.sbv`, và `.txt` thuần (sinh mốc thời gian tạm 2.5s/dòng, UI báo rõ). Đuôi tệp chỉ dùng để đoán thứ tự thử - file SRT lưu nhầm `.txt` vẫn nhận đúng.
- **Bảng nhất quán (STORY ANCHORS)**: lượt 1 đọc toàn file (lấy mẫu đều nếu dài) chốt `{register, terms, address}`, lượt 2 nhét NGUYÊN bảng đó vào system prompt của MỌI chunk + 2 cue giáp ranh mỗi phía + 3 câu vừa dịch xong ở chunk trước. Bảng sửa được bằng bảng nhập liệu (không phải JSON thô). Lượt 1 hỏng thì vẫn dịch tiếp, chỉ mất nhất quán.
- **Tuỳ chọn dừng sau bước lập bảng** để user duyệt trước khi tốn thời gian dịch cả file; không tick thì chạy liền mạch 2 lượt như cũ. Nút Chạy/Dừng gộp làm một.
- **Chế độ Biên tập không dùng bảng nhất quán**: giấu nút bảng + ô tick, và chặn ở worker - chạy Dịch trước rồi đổi sang Biên tập thì bảng cũ KHÔNG lọt vào prompt.
- **Tối ưu dữ liệu trước khi dịch**: gộp dòng bị ngắt giữa câu (khoảng lặng < ngưỡng **và** dòng trước chưa có dấu kết câu **và** gộp xong vẫn trong trần ký tự/thời lượng), rồi tách dòng vượt trần tại dấu kết câu → dấu phẩy → khoảng trắng, chia thời gian theo tỉ lệ ký tự. CJK nối không chèn dấu cách. Có bảng xem trước sống trong hộp thoại.
- **Xuất SRT / VTT / TXT**, tự thêm đuôi nếu user gõ thiếu.

### LLM (Quản lý Model)

- **Bốn nhà cung cấp**: 9Router (openai/anthropic/gemini, parse SSE phòng thủ, retry 429 backoff luỹ tiến ×4, 5xx retry 1 lần, 401/403 fail-fast), Claude CLI (prompt qua stdin né trần ~32KB CreateProcessW), Antigravity `agy`, và Codex CLI.
- **agy không cần PTY**: bản 1.1.x đã trả đủ output trên pipe thường và có `--output-format json` - bỏ hẳn pseudo-TTY + marker tự chế. Danh sách model lấy từ `agy models` (tách `id<TAB>Tên hiển thị`, dùng id cho `--model`).
- **Codex chạy headless bằng `codex exec`**: prompt qua stdin, `-o` ghi ra đúng câu trả lời cuối, sandbox read-only trong thư mục tạm.
- **stdin phải đóng khi spawn agy** - để pipe mở thì agy chờ vô hạn tới khi watchdog giết.
- Dialog **Hướng dẫn** cài đặt cho từng CLI (lệnh lấy từ tài liệu chính thức); nút **Làm mới** quét lại provider + hỏi Claude CLI tự khai model, cache qua restart.
- Dropdown model không bao giờ để trống: có danh sách thì chọn sẵn mục đầu và lưu lại, chưa có thì hiện dòng "- Chọn model -".

### Webhook

- Thêm ô **IP** (`WebhookServer.start(host=...)`, mặc định `127.0.0.1`), ô **URL** đầy đủ dạng chỉ-đọc + nút **Sao chép**. URL xem trước theo đúng IP + cổng đang đặt (trước hardcode `127.0.0.1`).
- **Khoá IP + Cổng khi server đang chạy** - trước đây spinbox vẫn xoay được nên URL hiện cổng khác cổng đang lắng nghe.
- **Tick "Tự động khởi động" chạy server ngay** thay vì phải mở lại app.
- **Autostart không còn trượt khi mở ứng dụng**: máy chủ luôn tự khởi động nếu đã bật tuỳ chọn này.

### Sao chép giọng nói (Voice Clone)

- **Khung "Chọn lọc đoạn mẫu" mới**: hiển thị sóng âm của file mẫu, kéo khung chọn trực tiếp đoạn dùng để sao chép giọng (3-30 giây), có nút nghe thử đúng đoạn đang chọn - thay thế hoàn toàn cơ chế cắt tự động cũ.
- **Tự hít vào khoảng lặng**: thả tay kéo mép khung, mép tự khớp vào điểm im lặng gần nhất để không cắt giữa từ.
- **File dài/nặng xử lý êm**: file quá 5 phút hoặc 50 MB tự lấy 30 giây đầu làm mẫu (không từ chối), kèm thông báo rõ ràng.
- **Chống lệch văn bản mẫu**: đổi đoạn chọn hoặc đổi file sẽ tự xóa văn bản mẫu cũ - tránh transcript không khớp âm thanh làm hỏng chất lượng giọng.
- Gọn giao diện: "Cài đặt nâng cao" và "Tinh chỉnh âm thanh" mở luân phiên (mở khung này tự đóng khung kia).

### Giao diện

- **Sidebar dọc mới**: 6 tab chức năng chuyển từ tab bar ngang ra thanh bên trái, tên rút gọn (Sao chép giọng / Đọc văn bản / Hội thoại nhóm / Tách phụ đề / Dịch phụ đề / Quản lý Model), nằm trên mục Webhook. Sidebar 180px, nhãn vừa 1 dòng ở cả 9 ngôn ngữ. Thêm nút **Log Chi Tiết** vào thẳng tab Log trong Cài đặt.
- **Quản lý Model làm lại**: mỗi model 1 hàng (TTS + 5 bản nhận dạng) kèm dung lượng, trạng thái đã tải, nút tải riêng và nhãn "Khuyến nghị" (TTS + Turbo); toàn tab có vùng cuộn - cửa sổ thấp không còn ép vỡ bố cục. Bỏ tên model khỏi nhãn (Turbo / Tiny / Base / Small / Large v3) cho khớp dropdown bên tab Tách phụ đề.
- **Nút Mẫu thẻ biểu cảm** (tab Đọc văn bản + Hội thoại nhóm): bảng tra 13 thẻ ngay trong app thay vì chỉ nằm trong README, mỗi dòng có nút Chèn bỏ thẻ vào đúng vị trí con trỏ (tự thêm dấu cách khi cần, không nhân đôi).
- **Sửa danh sách giọng cao thấp so le**: `QLabel` bật word-wrap khiến chiều cao gợi ý phụ thuộc độ dài mô tả (đo được 34 / 48 / 61px trên cùng một danh sách) - tắt word-wrap và chốt cứng 48px mỗi hàng.
- **Popup combo giữ được icon**: `SearchableComboBox` dựng `QListWidgetItem` mới nên rơi mất icon - cả danh sách model trông giống hệt nhau, không phân biệt được 9Router / Claude CLI / Antigravity / Codex.
- Khung **Xuất file** chuyển xuống dưới **Hàng chờ tạo** cho đúng trình tự làm việc; nút *Phát âm* đổi thành **Chỉnh phát âm**; nút mở rộng ô văn bản dời về sát nhãn; nhãn "Khi nhàn rỗi" đổi thành **"Tự giải phóng bộ nhớ GPU sau: N phút không dùng"**; địa chỉ gateway + API key của 9Router gộp về một hàng hai cột.
- **Dropdown không còn bị cuộn chuột đổi giá trị** khi lăn qua (`NoWheelValueFilter` chuyển sự kiện cho vùng cuộn gần nhất).

### Nhận dạng & Tách phụ đề

- **Chuyển engine sang faster-whisper (CTranslate2)**: nhanh ~4x, VRAM giảm ~nửa (Turbo ~2.5GB), CPU chạy int8. Model CT2 là subfolder `ct2-whisper-*` của repo license, tải on-demand - gói tải đầu giảm ~4.9GB → ~3.3GB.
- **Dựng dòng phụ đề từ word timestamps**: ngắt tại nghỉ hơi thật / hết câu / hết mệnh đề khi gần trần / trần ký tự / trần giây; khử dòng lặp ảo giác; kẹp từ bị kéo dãn. Đo trên ghi âm 41 phút: cơ chế cũ cho dòng tệ nhất 104s/1.299 ký tự, cơ chế mới 0 dòng vượt trần.
- **3 tham số gộp/tách tự chỉnh** (ký tự tối đa / giây tối đa / ngưỡng nghỉ): đổi là bảng dựng lại ngay từ raw đã lưu temp, không cần nhận dạng lại; bảng có chỉnh sửa tay thì hỏi trước khi dựng đè.
- Fix VAD bị kéo lên CUDA sau chu kỳ offload VRAM (streaming mất VAD ngầm); nút AI gợi ý (tab Clone) vào chung mutex + swap VRAM với tab Tách phụ đề.

### Đọc văn bản / Hội thoại nhóm

- **Kiểu tách câu mới "Gộp thông minh (≤N ký tự)"**: tách bằng bộ Tự động rồi gộp câu tới trần N, luôn ngắt tại điểm kết câu; câu đơn quá dài cắt tại dấu mệnh đề/khoảng trắng; tôn trọng ranh giới đoạn văn. Mặc định 500 ký tự ≈ 29s (đo thật: model đọc chính xác 100% tới ~1.800 ký tự; 500 giữ mỗi dòng dưới ngưỡng 30s không bị cross-fade nội bộ).

### Tinh chỉnh âm thanh

- **Fix "Cân đều âm lượng"**: normalize theo RMS loudness (−20 dBFS) thay vì peak −2 dBFS - hết "câu to câu nhỏ" khi bật (peak normalize làm độ to trôi theo crest factor); câu gần im lặng không còn bị khuếch thành tiếng ồn; chốt trần đỉnh −1dB chống clip. Webhook đồng bộ cùng chuẩn.

### Hiệu năng

- **Audio đã tạo + raw nhận dạng lưu temp thay vì RAM**: mỗi câu tạo xong ghi `.npy` ra `voice_studio/temp/rowaudio` (tiết kiệm ~165MB/giờ audio), nghe thử/xuất file load lại đúng lúc cần; temp phiên trước tự dọn khi mở app.
- **Sửa rò VRAM ở đường webhook**: worker xong không được dọn nên model bị giữ tham chiếu - VRAM leo thang qua mỗi chu kỳ unload/reload (đo: 1947 → 3886 → 5825 MB). Sau fix, sàn VRAM đứng yên ở 1947 MB qua 3 chu kỳ. Teardown per-worker (`model = None`, graveyard + `deleteLater`), đánh dấu model-used ở cả lúc tạo worker lẫn lúc worker xong, thêm QTimer 60s phát hiện worker treo > 300s, và `/api/health` trả thêm `vram: {alloc_mb, reserved_mb}`.

### Tài liệu

- README (9 ngôn ngữ): mọi mục **Cách sử dụng** và **Mẹo dùng nâng cao** gói trong khối gập/mở - xem mục nào mở mục đấy. Thêm **Phần 6 - Dịch phụ đề**. Bước tạo lối tắt ra desktop nâng từ ghi chú lên thành bước có số. Bỏ tên model khỏi chữ người dùng đọc.
- `docs/WEBHOOK_INTEGRATION` (vi + en): sửa hai khẳng định đã thành sai - server không còn "chỉ bind 127.0.0.1" (đổi IP được, kèm cảnh báo API key đi qua HTTP trần), và **thứ tự hoàn thành không đảm bảo FIFO** khi có nhiều job cùng lúc → client phải ghép kết quả theo `task_id`.
