<h1 align="center">G-Labs Voice Studio: 本地运行的 AI 声音克隆与文字转语音</h1>

<p align="center"><b>在你自己电脑上运行的 AI 语音桌面应用--用几秒音频克隆声音、以多种语言朗读文本、制作多角色对话、把音视频转写成字幕，并用 AI 翻译字幕。</b></p>

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.vi.md">Tiếng Việt</a> ·
  <a href="README.pt-BR.md">Português</a> ·
  <a href="README.tr.md">Türkçe</a> ·
  <b>简体中文</b> ·
  <a href="README.hi.md">हिन्दी</a> ·
  <a href="README.bn.md">বাংলা</a> ·
  <a href="README.ur.md">اردو</a> ·
  <a href="README.ru.md">Русский</a>
</p>

<p align="center">
  <a href="https://glab.duckmartians.info/download/voice/win"><img alt="下载 Windows 版" src="https://img.shields.io/badge/%E4%B8%8B%E8%BD%BD-Windows-0078D6?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI%2BPHBhdGggZD0iTTAgMGgxMS40djExLjRIMHpNMTIuNiAwSDI0djExLjRIMTIuNnpNMCAxMi42aDExLjRWMjRIMHpNMTIuNiAxMi42SDI0VjI0SDEyLjZ6Ii8%2BPC9zdmc%2B&logoColor=white"></a>&nbsp;
  <a href="https://apps.microsoft.com/detail/XPFMB54DHFL7QS"><img alt="Microsoft Store" src="https://img.shields.io/badge/%E4%B8%8B%E8%BD%BD-Microsoft%20Store-0067B8?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI%2BPHBhdGggZD0iTTAgMGgxMS40djExLjRIMHpNMTIuNiAwSDI0djExLjRIMTIuNnpNMCAxMi42aDExLjRWMjRIMHpNMTIuNiAxMi42SDI0VjI0SDEyLjZ6Ii8%2BPC9zdmc%2B&logoColor=white"></a>
  <a href="https://glab.duckmartians.info/download/voice/mac-arm64"><img alt="下载 macOS 版（Apple Silicon）" src="https://img.shields.io/badge/%E4%B8%8B%E8%BD%BD-macOS%20Apple%20Silicon-000000?style=for-the-badge&logo=apple&logoColor=white"></a>
  <a href="https://duckspace.net/en/voice-studio/"><img alt="网站" src="https://img.shields.io/badge/%E7%BD%91%E7%AB%99-duckspace.net-E8590C?style=for-the-badge"></a>
</p>

<p align="center"><a href="https://duckspace.net/en/voice-studio/"><img alt="G-Labs Voice Studio - Local AI voice cloning and text to speech" src="docs/screenshots/en/cover.webp" width="860"></a></p>

在你的电脑上运行的 AI 语音应用：用 5-10 秒的样本克隆声音，多语言语音，多角色对话，转写并翻译字幕，以及面向 AI 智能体的 MCP &amp; REST API。

**完整指南、截图和视频: [duckspace.net/en/voice-studio](https://duckspace.net/en/voice-studio/)**

---

## 快速开始

### 下载

请从 [duckspace.net](https://duckspace.net/en/voice-studio/) 或下方链接下载最新版本：

| 你的电脑 | 下载 | 说明 |
|---|---|---|
| 🪟 **Windows 10/11（64 位）** | [Windows](https://glab.duckmartians.info/download/voice/win) · [Microsoft Store](https://apps.microsoft.com/detail/XPFMB54DHFL7QS) | 已签名的安装程序，无需管理员权限 |
| 🍎 **Apple 芯片 Mac（M1/M2/M3/M4…）** | [macOS Apple Silicon](https://glab.duckmartians.info/download/voice/mac-arm64) | `.dmg`，需要 macOS 12 或更高版本 |

> **不支持 Intel 芯片的 Mac**--只有 Apple Silicon 版本。不确定你的 Mac 是什么芯片？点击  菜单 →**关于本机**：**芯片**一栏显示 "Apple M…" 即可使用；**处理器**一栏显示 "Intel…" 则无法使用。

### 安装

<details open>
<summary><b>🪟 Windows</b></summary>

1. 打开下载好的 **`G-Labs-Voice-Studio-setup.exe`**，按照安装程序完成安装。它只为你的 Windows 账户安装，因此无需管理员权限。磁盘至少需要 10 GB 可用空间（之后下载的 AI 模型会占用数 GB）。
2. 安装程序已由 **DUCKMARTIANS** 进行数字签名。如果刚发布的版本仍出现 **"Windows 已保护你的电脑"**（SmartScreen），请确认发布者为 DUCKMARTIANS，然后点击 **更多信息** → **仍要运行**。
3. 从 **开始菜单** 打开应用。如果还想要桌面快捷方式，请在安装程序中勾选该选项。

> ⏳ **首次启动可能需要 30-60 秒**（启动画面会停住一段时间），因为 Windows 正在对应用和显卡库进行安全扫描。请耐心等待，不要关闭--之后的启动会更快。

> 📦 **正在使用旧的 zip 版本？** 直接运行安装程序即可：设置、声音和已下载的模型都会保留。把旧解压文件夹内 `output` 文件夹里需要的音频移走后，就可以删除旧文件夹。

</details>

<details open>
<summary><b>🍎 macOS</b></summary>

1. 打开下载的 **`.dmg`**，然后**把 G-Labs Voice Studio 图标拖到"应用程序"文件夹**。
2. 在 **应用程序** 中**右键**（或按住 Control 点按）**G-Labs Voice Studio** → **打开** → 在确认对话框中再次点击 **打开**。*（应用未经 Apple 公证，所以**第一次**需要这样打开；之后可正常打开。）*
3. 如果 macOS 提示应用**"已损坏 / 无法打开"**，或者没有"打开"按钮，请打开 **终端**，粘贴以下命令并回车：
   ```bash
   xattr -dr com.apple.quarantine "/Applications/G-Labs Voice Studio.app"
   ```
   然后重新打开应用。另一种方法：**系统设置 → 隐私与安全性**，滚动到底部，在提示 G-Labs Voice Studio 被阻止的那一行旁点击 **仍要打开**。

> ⏳ **首次启动可能需要 30-60 秒**，因为 macOS 会对整个应用进行安全检查。之后的启动会更快。

</details>

> 🔄 **更新：** 从 2.0.7 版起，应用会在后台下载新版本，准备好后通知你。点击 **关闭并打开新版本**：在 Windows 上，应用会自动关闭、更新并重新打开；在 macOS 上，会打开新的 `.dmg`，你把应用拖入 Applications 替换旧版本即可。Microsoft Store 版本由 Store 更新。

### 入门步骤

1. **打开应用，在欢迎界面选择界面语言**（之后可在设置中更改）。
2. **用 Google 登录**--**设置** → **账户与套餐** → **用 Google 登录**。
3. **下载语音模型**--打开 **模型管理** 选项卡（或按应用提示操作），下载 AI 语音模型（数 GB，只需一次）。语音识别模型会在你第一次使用时单独下载。
4. **打开 文字转语音 选项卡**，选择**朗读语言**，并从声音库中挑选一个声音（内置 30 个声音）。
5. 粘贴文本 → **添加到表格** → **生成**。逐行试听，然后点击 **导出** 保存文件（默认附带 `.srt` 字幕）。

[观看视频教程](https://www.youtube.com/watch?v=QRePw0wIGKI)

---

## 功能

- **在你的电脑上运行**--模型下载后，语音生成和转写都在本地运行（NVIDIA GPU、Apple Metal 或 CPU）；你的音频和文本不会发送到服务器。只有翻译选项卡会把字幕文本发送给你选择的 AI 服务商。
- **声音克隆**--用一段 5-10 秒的样本，以完全相同的声音朗读任何文本。
- **随机声音**--按性别、年龄和音高（英语还可选口音）描述一个新声音；无需样本文件，喜欢的声音可保存到声音库。
- **多语言输出**--越南语、英语、中文、日语、韩语、法语、德语、西班牙语等。
- **多角色对话**--`<名字>: 台词` 格式的剧本，每个角色有自己的声音和语速。
- **换声与配音**--载入视频，识别语音或导入已翻译的字幕，在原来的时间段内给每一行重新配音；可导出音频或替换了声音的视频，并保留原有音乐。
- **字幕提取**--转写 MP3、WAV、M4A、FLAC、MP4、MOV…；导出带逐词时间轴的 SRT、VTT 或 TXT。
- **AI 字幕翻译** *（付费套餐）*--翻译或校对 `.srt`、`.vtt`、`.ass`、`.sbv`、`.txt`；时间轴和行数完全不变。
- **声音库**--独立页面：30 个内置声音，可保存自己的声音，输入一句话即可试听任意声音，⭐ 置顶收藏，备份/恢复为 `.vcp` 文件。
- **音频微调**--6 种处理模式、音量均衡、13 个表情标签，以及能记住 `100%`、`25°C`、`m²` 等读法的发音词典。
- **灵活导出**--WAV 或 MP3，合并为一个文件或每句一个文件，附带 `.srt`；用 ⬇ 按钮单独下载某一行。
- **渲染队列** *（付费套餐）*--把多个剧本排入队列；应用逐个运行并保存文件。
- **MCP & REST API** *（付费套餐）*--只需粘贴一句话即可连接 AI 智能体（Claude Code、Codex、Cursor、Claude Desktop…），也可以用 cURL、Python、n8n 或 Make 调用本地 REST API。
- **自动适配硬件**--显卡不兼容时自动切换到 CPU 并明确提示；空闲时自动释放 GPU 显存。
- **9 种界面语言**--Tiếng Việt、English、Português、Türkçe、简体中文、हिन्दी、বাংলা、اردو、Русский。界面跟随系统的浅色或深色主题。

页面位于左侧边栏：文字转语音、多人对话、换声、提取字幕、翻译字幕、声音克隆、声音库、模型管理、MCP & REST API 和队列，设置位于底部。语音页面的流程相同：在工具栏选择**朗读语言** → 把文本粘贴到 **原文**，或点击 **导入 .txt / .srt**→ **添加到表格**（应用按你选择的方式拆分句子，默认 **智能合并**）→ **生成** → 试听并修改单独的行 → **导出**。

### 🔊 声音克隆

<img alt="G-Labs Voice Studio: 声音克隆" src="docs/screenshots/en/clone.webp" width="760">

点击 **选择...** 载入样本音频，然后在波形上拖动高亮框选出 3-30 秒的片段（松开后边缘会吸附到静音处），或点击 **自动选最佳片段**。

- **样本决定质量：**克隆不仅复制声音，也会复制样本里的噪音、回声和音乐。请使用最干净的 5-15 秒；如果人声后面有音乐，先点击 **去除背景音乐**。
- **文本必须与样本逐字一致**（包括标点和拼写）。**AI 建议** 可帮你转写，但请边听边对照，改正错误：文本错了，声音也会错。

输入一句测试文本，点击 **开始运行**，试听；然后在右侧面板给声音起名并点击 **保存到声音库**。

### 🎛️ 文字转语音

<img alt="G-Labs Voice Studio: 文字转语音" src="docs/screenshots/en/tts.webp" width="760">

在右侧的 **声音** 选项卡中，从声音库选择一个 **已有声音**，或选择 **随机声音**，按*性别、年龄和音调*创建新声音（英语口音在 **设置 → 常规设置** 中）。单独重新生成某一行时会保持同一个声音；喜欢的声音点击 **保存** 存入声音库。

点击某一行可以修改文本、在它前面添加停顿（**句前停顿**），或只重新生成这一行（**重新生成**）；下方的时间线会播放整段内容，拖动播放头即可跳转。**发音词典** 教应用如何读 `25°C` 或 `100%` 这类内容（对之后所有剧本都生效）；**表情标签** 会把 `[laughter]`、`[sigh]`… 插入文本。朗读速度和 6 种声音风格在 **设置** 选项卡中。

<img alt="G-Labs Voice Studio: 文字转语音" src="docs/screenshots/en/tune.webp" width="760">

### 💬 多人对话

<img alt="G-Labs Voice Studio: 多人对话" src="docs/screenshots/en/dialogue.webp" width="760">

编写多角色剧本--适合播客、有声剧和访谈：

```
<主持人>: 欢迎各位。
<Mai>: 你好，很高兴来到节目。
<Minh>: 我也是--今天我们聊什么？
```

把角色名放在行首的 `< >` 中（`:` 可省略，名字不区分大小写）。点击 **示例对话** 查看示例，然后点击 **解析对话**--右侧的 **声音** 选项卡会为每个角色显示一张卡片，可从声音库指定声音并设置独立的 **语速**（0.5× → 2×）。时间线上每个声音占一行；把某句拖到另一行即可更换朗读它的角色。

### 🔁 换声

<img alt="G-Labs Voice Studio: 换声" src="docs/screenshots/en/voicechange.webp" width="760">

载入视频或音频文件并点击 **识别语音**，或用 **送到换声** 按钮从提取字幕 / 翻译字幕页面接收字幕（源视频会一起带过来）。每条字幕都会变成一行，固定在原来的时间位置；选好新声音和朗读语言后点击 **生成**--**对齐字幕** 会让每一行保持在自己的时间段内。

监听区可对比 **原声 / 新配音 / 新配音 + 背景**（背景音乐通过 Demucs 从旧人声中分离，首次约需下载 80 MB）。共有 6 种导出方式：仅新配音、新配音 + 原音乐、新配音 + 轻声原声--可导出为音频，或直接写入视频。

> **把视频配音成另一种语言：**提取字幕 → **送到翻译字幕** → 翻译 → **送到换声** → 选择声音 + 朗读语言 → 生成 → 导出视频。

### 📝 提取字幕

<img alt="G-Labs Voice Studio: 提取字幕" src="docs/screenshots/en/asr.webp" width="760">

选择音视频文件（MP3、WAV、M4A、FLAC、MP4、MOV…）、说话语言和识别模型（默认模型超轻量，使用 CPU 运行，已内置 18 种语言；也可选 Whisper Tiny → Large v3，每个都标明所需显存），然后点击 **识别语音**。字幕行根据逐词时间戳构建，并在真实停顿 / 句末 / 字符上限处断开；修改**每句最多**、**每句最长**、**停顿时断句** 后表格立即更新，无需重新转写。可直接在表格中编辑，并导出 `.srt`、`.vtt` 或 `.txt`。

### 🌐 翻译字幕 *（付费套餐）*

<img alt="G-Labs Voice Studio: 翻译字幕 （付费套餐）" src="docs/screenshots/en/srt.webp" width="760">

把字幕翻译成其他语言，或校对拼写和断行--**只改文字，时间轴和行数保持不变**。

1. 在 **模型管理 → 字幕 LLM** 中一次性设置，三种方式任选其一：**命令行工具**（Claude CLI、Antigravity CLI 或 Codex CLI：点击 **自动安装**，再点击 **登录**）、**9Router**（运行在你电脑上的网关，需要 Node.js 20 或更高版本：点击 **自动安装**、**启动**，再通过 **打开控制台** 连接模型来源），或使用你自己密钥的 **直连 API**（DeepSeek、Gemini、OpenRouter、Groq、Qwen、Kimi、Mistral：**指南** 按钮会说明如何获取密钥）。如果新模型没有出现，请点击 **刷新列表**。
2. 用 **打开文件** 打开 `.srt`、`.vtt`、`.ass`、`.sbv`、`.txt`--或使用 **从提取字幕导入**。`.txt` 没有时间轴，应用会分配临时时间并提示你。
3. 建议：**翻译前整理句子** 会把在句中被切断的片段重新拼接（常见于视频剪辑软件导出的字幕），应用前会显示类似 *"120 行 → 68 行"* 的预览。
4. 选择 **翻译**、**润色** 或 **翻译 + 润色**，选择目标语言和模型，然后点击运行按钮（例如 **翻译 · 120 句**）。
5. **一致性** 表 为整个文件统一人名、术语和称谓，并随每一段一起发送；你可以编辑它，也可以选择在翻译前暂停审阅。
6. 检查结果列（AI 遗漏的行会标记 ⚠ 并保留原文），选择 **SRT / VTT / TXT** 并点击 **导出**。

### 🗂️ 声音库

<img alt="G-Labs Voice Studio: 声音库" src="docs/screenshots/en/library.webp" width="760">

你的所有声音集中在一处：按名称 / 描述 / 标签搜索，用 **全部 / 我的 / 内置 / 收藏** 筛选，点击 ⭐ 置顶。选中一个声音可查看详情、播放原始样本（内置声音），或输入一句话后点击 **生成并播放** 试听；**在文本转语音中使用** 会跳转到文字转语音页面并选中该声音。导出 / 导入 `.vcp` 文件即可备份声音或转移到另一台电脑。

### 📚 模型管理

<img alt="G-Labs Voice Studio: 模型管理" src="docs/screenshots/en/model.webp" width="760">

分为三个部分：**AI 模型**、**字幕 LLM** 和 **硬件**（选择 GPU / CPU，空闲时释放显存）。在 AI 模型下，每个模型一行，显示大小和状态：AI 语音模型以及各识别模型（Tiny、Base、Small、Turbo、Large v3）。只下载你需要的，并可更改**模型文件夹**（例如移到 D 盘以节省 C 盘空间--把旧模型文件夹复制过去，或让应用重新下载）。翻译用的 **LLM** 服务商和 **闲置多久后释放显存** 计时器也在这里设置。

### 🗒 渲染队列 *（付费套餐）*

不必生成一个剧本再手动导出--点击 **添加到队列**，把当前剧本 + 声音 + 设置保存为一个任务，**拥有独立名称和输出文件夹**。点击 **运行队列**，应用会逐个处理并保存文件。每个任务显示 `X/N 句`，让你看出哪个任务因出错缺句；**重新加载** 可把任务载回其选项卡进行修改（失败的行标记 ❌）。关闭并重新打开应用后队列依然保留。

<img alt="G-Labs Voice Studio: 渲染队列" src="docs/screenshots/en/queue.webp" width="760">

### 🔗 MCP &amp; REST API *（付费套餐）*

<img alt="G-Labs Voice Studio: MCP &amp; REST API （付费套餐）" src="docs/screenshots/en/webhook.webp" width="760">

只需粘贴一句话，即可通过 **MCP** 连接 AI 智能体（Claude Code、Codex、Cursor、Claude Desktop…），也可以调用 REST API。

- **MCP：** 选择智能体，点击 **复制**，把这句话粘贴给它。智能体会自行完成连接，之后就能列出你的声音并为你生成语音。这句话包含你的 API 密钥，请只粘贴给你自己的智能体。
- **REST API：** 提供 **cURL**、**Python** 和 **n8n / Make** 的现成示例，还有一句话可让 AI 智能体替你写代码。
- **服务器：** 默认运行在 `127.0.0.1:8766`（仅本机），带 API 密钥、自动启动选项和请求日志。如果服务器未启动，点击 MCP 或 REST API 区块中的 **复制** 会自动启动它。把 IP 改为 `0.0.0.0` / 局域网 IP 可让其他设备调用--此时 API 密钥通过未加密的 HTTP 传输。

完整接口说明：[`docs/WEBHOOK_INTEGRATION.en.md`](docs/WEBHOOK_INTEGRATION.en.md)。

### 使用技巧

<details>
<summary><b>音频母带处理--6 种处理模式</b></summary>

在三个语音选项卡的 **音频调整** 区域（在一个选项卡中修改，其他选项卡会同步）：

- 📻 **广播** *（默认）*--广播/播客标准，温暖、压缩紧凑。
- 🎬 **电影**--宽广混响，轻度压缩。
- 🎙️ **播客**--近距离麦克风，强压缩，无混响。
- ☀️ **温暖**--增强中低频，温暖感。
- ✨ **明亮**--高频清晰，通透。
- 🔇 **原始**--保留模型原始输出。

**统一各句音量** 按人耳感知响度（RMS）均衡，不再忽大忽小。若想要模型未处理的输出，请选择 **原始** 并取消勾选此项。

</details>

<details>
<summary><b>表情标签</b></summary>

在文本中输入标签（保留方括号；可单独放置或放在句中，例如 `太好笑了 [laughter] 我忍不住了。`）--声音会发出对应的声音，而不是把单词读出来。不必背：**表情标签** 按钮可查阅并插入。

| 标签 | 声音 |
|---|---|
| `[laughter]` | 笑声 |
| `[sigh]` | 叹气 |
| `[confirmation-en]` | 赞同--"mm-hmm" |
| `[question-en]` · `[question-ah]` · `[question-oh]` · `[question-ei]` · `[question-yi]` | 疑问语调 |
| `[surprise-ah]` · `[surprise-oh]` · `[surprise-wa]` · `[surprise-yo]` | 惊讶 |
| `[dissatisfaction-hnn]` | 不满--"hnn" |

表现强度因语言和声音而异--建议先在一句短句上试试。

</details>

<details>
<summary><b>发音词典</b></summary>

文本中有 `%`、`$`、`°C`、`m²`、品牌名…？随时可以打开工具栏中的 **发音词典** 查看词典，并用 **+ 添加词** 添加词语。生成前遇到新的符号或词语时，应用也会询问读法：你只需输入一次（例如 `%` → `百分之`），应用会按输出语言记住。

</details>

<details>
<summary><b>导出时的语速与字幕</b></summary>

- **朗读速度** 位于右侧 **设置** 选项卡的 *高级设置* 中；在多人对话中，每个声音有各自的速度。导出的文件保持该速度且不改变音高。
- **同时导出字幕** 会在音频旁写入同名 `.srt`，时间轴取自调整语速后每句的实际时长。
- **语音适配字幕时间轴**：当剧本来自 `.srt` 时，每行会加速（最多 1.8×）以适配其字幕时段--绝不放慢。

</details>

<details>
<summary><b>自动释放内存</b></summary>

应用空闲一段时间（默认 5 分钟）后，AI 模型会从显存/内存中卸载以减轻电脑负担；下次操作时自动重新加载。可在 **模型管理 → 硬件 → 闲置多久后释放显存** 中修改时间或关闭。

</details>

---

## 套餐

**你需要用 Google 登录**（**设置** → **账户与套餐** → **用 Google 登录**），以便应用验证你的许可。一个账号**同一时间只能在一台电脑上**运行--在其他设备登录会结束旧设备上的会话。

| 套餐 | 包含 |
|---|---|
| **试用**（免费） | 每次生成的行数有限（默认 1 行）--足以在购买前确认你的电脑运行流畅 |
| **付费套餐** | 不限行数、**渲染队列**、**翻译字幕** 页面、**MCP & REST API** |

- 价格在应用内显示并在应用内付款：**设置** → **账户与套餐** → **购买套餐**。套餐按时长计费，不会自动续费，并在你登录的 Google 账号上激活。
- 付费套餐仅属于 Voice Studio，与 G-Labs Studio 的 Plus/Max **相互独立**。
- 付款后 **24 小时**内可申请退款--见 [退款政策](https://duckspace.net/refunds.html#en)。请先运行免费试用，确认你的电脑能流畅运行。

---

## 系统要求与详细信息

| | |
|---|---|
| **操作系统** | Windows 10/11 64 位 · Apple Silicon 上的 macOS 12 及以上（不支持 Intel Mac） |
| **内存与磁盘** | Windows 至少 8 GB 内存，Mac 至少 16 GB · 推荐 16 GB 或以上内存和 20 GB 可用 SSD 空间 |
| **GPU** | Windows：支持 CUDA 的 NVIDIA 显卡，RTX 2060 或更新（驱动需支持 CUDA 12.8）；要稳定运行，推荐 12 GB 显存的 RTX 3060 或更高。Mac：Apple Silicon M1 或更新，16 GB 内存，使用 Metal。GTX 10 系列等较旧显卡会改用 CPU 运行，大约慢 5-10 倍，仅适合试用。 |
| **AI 模型** | 首次启动时需下载数 GB；之后语音生成和转写都在你的电脑上运行 |
| **网络与账号** | 验证许可需要联网并用 Google 登录。翻译字幕选项卡还需要一个 LLM 服务商（9Router、Claude CLI、Antigravity 或 Codex）。 |
| **界面语言** | 9 种：Tiếng Việt、English、Português、Türkçe、简体中文、हिन्दी、বাংলা、اردو、Русский |
| **分发方式** | Windows：经过数字签名的 .exe 安装程序 · macOS：.dmg。新版本会在后台下载，并在你关闭应用时安装。 |
| **安装** | 在 Windows 上，应用已由 DUCKMARTIANS 数字签名（如果新版本仍出现 SmartScreen 提示，请点击 *更多信息 → 仍要运行*）；在 macOS 上，首次打开请右键 → *打开*。 |

---

## 系统要求

|   | 最低 | 推荐 |
|---|---|---|
| **操作系统** | Windows 10（64 位）、Apple Silicon 上的 macOS 12 | Windows 11、macOS 13 或更高 |
| **Windows** | 支持 CUDA 的 NVIDIA 显卡，**RTX 2060** 或更高；8 GB 内存 | **RTX 3060（12 GB 显存）** 或更高；16 GB 内存 |
| **Mac** | Apple Silicon **M1** 或更新，**16 GB 内存** | M2 / M3 / M4，更大内存 |
| **磁盘** | 10 GB 可用空间（模型 + 缓存） | 20 GB 或以上，SSD |
| **网络** | 登录/许可验证和下载模型需要联网 | |

- **Windows：**需要支持 CUDA 的 NVIDIA 显卡，**RTX 2060** 或更新（compute capability ≥ 7.0），并安装支持 CUDA 12.8 的驱动；要流畅稳定地运行，请使用 **12 GB 显存的 RTX 3060** 或更高。GTX 10 系列等较旧显卡会被检测到并改用 CPU 运行--大约慢 5-10 倍，仅适合试用。
- **macOS：**需要 **Apple Silicon M1 或更新、16 GB 内存或以上**，使用 Metal 加速。

---

## 数据存放位置

| 内容 | Windows | macOS |
|---|---|---|
| 导出的音频（默认） | `Documents\G-Labs Voice Studio\output` | `~/Documents/G-Labs Voice Studio/output` |
| 设置、登录会话 | `%APPDATA%\G-Labs Voice Studio` | `~/Library/Application Support/G-Labs Voice Studio` |
| 你的声音库 | `%APPDATA%\G-Labs Voice Studio\voice_studio\voices` | `~/Library/Application Support/G-Labs Voice Studio/voice_studio/voices` |
| AI 模型 | `%APPDATA%\G-Labs Voice Studio\voice_studio\model`（或你选择的文件夹） | `~/Library/Application Support/G-Labs Voice Studio/voice_studio/model`（或你选择的文件夹） |
| 渲染队列 | `%APPDATA%\G-Labs Voice Studio\voice_studio\queue` | `~/Library/Application Support/G-Labs Voice Studio/voice_studio/queue` |

要把声音库迁移到另一台电脑，请使用声音库面板中的 **`.vcp` 备份/恢复**。

---

## 故障排除

**首次启动非常慢，启动画面不动**--Windows/macOS 正在进行首次安全扫描；请等待 30-60 秒，不要关闭。之后的启动会更快。

**Windows 显示"Windows 已保护你的电脑"** - 应用已由 DUCKMARTIANS 数字签名，但刚发布的版本仍可能被 SmartScreen 提示。请确认发布者为 DUCKMARTIANS，然后点击 **更多信息 → 仍要运行**。

**macOS 提示应用已损坏 / 无法打开**--应用未经 Apple 公证。第一次请右键 → **打开**，或运行 `xattr -dr com.apple.quarantine "/Applications/G-Labs Voice Studio.app"`。

**提示已切换到 CPU 运行**--你的显卡不兼容（例如 GTX 10 系列）。所有功能照常可用，只是较慢；想要速度需要 NVIDIA RTX 20 系列或更新显卡，或 Apple Silicon Mac。

**每次只生成 1 行**--你正在使用试用版。购买付费套餐即可不限行数。

**被登出，提示账号已在其他设备登录**--一个账号同一时间只能在一台电脑上运行；请在你要使用的电脑上重新登录。

**克隆的声音读错字 / 声音跑偏**--*样本文本* 必须与样本中的话完全一致；请选择清晰、噪音少的样本。

**特殊字符读错（`100%`、`25°C`…）**--在 **发音词典** 中添加读法。

**C 盘被模型占满**--在 **模型管理** 中更改模型文件夹，然后复制旧模型文件夹过去或让应用重新下载。

**翻译字幕 选项卡中没有可选模型**--在 **模型管理 → 字幕 LLM** 中安装并登录一个命令行工具（Claude CLI、Antigravity CLI、Codex CLI），设置 9Router 或填写 API 密钥，然后点击 **刷新列表**。

**需要查看详细错误信息**--打开 **设置 → 支持 → 日志 → 打开**。

---

📖 [产品页面](https://duckspace.net/en/voice-studio/) · [更新日志](CHANGELOG.md) · [Discord](https://discord.gg/munMZEBMw5)

© 2026 Duck Martians AI Labs. 保留所有权利。

---

## 常见问题

**可以免费使用吗？**<br>
可以。试用需要用 Google 登录，并限制每次生成的行数（默认 1 行），足以在购买前确认你的电脑运行流畅。付费套餐会取消限制，并解锁翻译字幕和 MCP &amp; REST API。

**没有 NVIDIA 显卡能用吗？**<br>
可以。应用会检测到不兼容的 GPU，并改用多核 CPU 运行，大约比 GPU 慢 5-10 倍。Mac 仅支持 Apple Silicon（M1/M2/M3/M4…）。

**我的音频会发送到服务器吗？**<br>
不会。模型下载后，语音生成和转写都在你的电脑上运行。只有翻译字幕选项卡会把字幕文本发送给你选择的 LLM 服务商。许可证服务器只会收到账号信息和设备 ID，请参阅[隐私政策](https://duckspace.net/privacy.html#en)。

**一个账号可以在几台电脑上使用？**<br>
同一时间只能一台，在其他设备登录会结束旧设备上的会话。

**需要 G-Labs Studio Plus/Max 吗？**<br>
不需要。Voice Studio 有自己的套餐，在同一个 Google 账号上单独购买和续费。

**结果保存在哪里？**<br>
保存在你的“文档”文件夹中：`Documents/G-Labs Voice Studio`，Windows 和 macOS 都一样；可在设置中更改。设置和声音库存放在操作系统的应用数据文件夹中。

**为什么首次启动很慢？**<br>
首次启动时，Windows/macOS 会进行安全扫描，可能需要 30-60 秒；之后的启动会更快。

**macOS 提示应用“已损坏”？**<br>
应用未经 Apple 签名。请右键 → *打开*，或运行 `xattr -cr "/Applications/G-Labs Voice Studio.app"`。

**可以连接 n8n/Zapier 吗？**<br>
可以，通过付费套餐的 REST API（默认端口 8766）。默认只有这台电脑可以调用；如果向局域网开放，API 密钥会通过未加密的 HTTP 传输。

**在哪里查看价格和付款？**<br>
在应用内查看价格并购买（设置 → 账户与套餐）。套餐会在你登录的 Google 账号上激活。

**可以退款吗？**<br>
可以，付款后 24 小时内可以退款。请先用试用版测试你的电脑。详情请参阅[退款政策](https://duckspace.net/refunds.html#en)。

---

## 文档

- [详细指南（英文）](docs/GUIDE.md)
- [更新日志（越南文）](CHANGELOG.md)
- [MCP 与 REST API 参考（英文）](WEBHOOK_INTEGRATION.en.md)

---

## 更多工具

- [G-Labs Voiceover](https://duckspace.net/en/voiceover/)
- [G-Labs Story Machine](https://duckspace.net/en/story-machine/)
- [G-Labs Studio](https://duckspace.net/en/g-labs-studio/)
- [G-Labs Music Forge](https://duckspace.net/en/music-forge/)
- [查看所有应用](https://duckspace.net/en/apps/)

---

<p align="center"><a href="https://duckspace.net/en/">duckspace.net</a> · <a href="https://www.youtube.com/@duckmartians">YouTube</a> · <a href="https://t.me/+eXFkN4vi1Tg3Zjg9">Telegram</a></p>

<sub>G-Labs Voice Studio 是独立软件，与 NVIDIA、Apple、Google、Anthropic、OpenAI、n8n、Zapier 或 Make 没有关联，也未获得其认可。产品名称是其各自所有者的商标。你有责任确保对所克隆的任何声音拥有相应权利。</sub>
