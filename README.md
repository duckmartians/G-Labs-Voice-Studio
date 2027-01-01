<h1 align="center">G-Labs Voice Studio: Local AI voice cloning and text to speech</h1>

<p align="center"><b>Voice cloning, text to speech, multi-voice dialogue and subtitle transcription with AI running on your own computer - your audio never goes to a server.</b></p>

<p align="center">
  <b>English</b> ·
  <a href="README.vi.md">Tiếng Việt</a>
</p>

<p align="center">
  <a href="https://glab.duckmartians.info/download/voice/win"><img alt="G-Labs Voice Studio: Download Windows" src="https://img.shields.io/badge/Download-Windows-0078D6?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI%2BPHBhdGggZD0iTTAgMGgxMS40djExLjRIMHpNMTIuNiAwSDI0djExLjRIMTIuNnpNMCAxMi42aDExLjRWMjRIMHpNMTIuNiAxMi42SDI0VjI0SDEyLjZ6Ii8%2BPC9zdmc%2B&logoColor=white"></a>
  <a href="https://apps.microsoft.com/detail/XPFMB54DHFL7QS"><img alt="G-Labs Voice Studio: Download Microsoft Store" src="https://img.shields.io/badge/Download-Microsoft%20Store-0067B8?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI%2BPHBhdGggZD0iTTAgMGgxMS40djExLjRIMHpNMTIuNiAwSDI0djExLjRIMTIuNnpNMCAxMi42aDExLjRWMjRIMHpNMTIuNiAxMi42SDI0VjI0SDEyLjZ6Ii8%2BPC9zdmc%2B&logoColor=white"></a>
  <a href="https://glab.duckmartians.info/download/voice/mac-arm64"><img alt="G-Labs Voice Studio: Download Mac Apple Silicon" src="https://img.shields.io/badge/Download-Mac%20Apple%20Silicon-111111?style=for-the-badge&logo=apple&logoColor=white"></a>
  <a href="https://duckspace.net/en/voice-studio/"><img alt="Website" src="https://img.shields.io/badge/Website-duckspace.net-E8590C?style=for-the-badge"></a>
</p>

<p align="center"><a href="https://duckspace.net/en/voice-studio/"><img alt="G-Labs Voice Studio - Local AI voice cloning and text to speech" src="docs/screenshots/en/cover.webp" width="860"></a></p>

AI voice app that runs on your computer: clone a voice from a 5-10 second sample, multilingual speech, multi-voice dialogue, transcribe and translate subtitles, MCP &amp; REST API for AI agents.

**Full guide, screenshots and videos: [duckspace.net/en/voice-studio](https://duckspace.net/en/voice-studio/)**

---

## Get started

### Download

Get the latest version from [duckspace.net](https://duckspace.net/en/voice-studio/) or with the links below:

| Your computer | Download | Note |
|---|---|---|
| 🪟 **Windows 10/11 (64-bit)** | [Windows](https://glab.duckmartians.info/download/voice/win) · [Microsoft Store](https://apps.microsoft.com/detail/XPFMB54DHFL7QS) | Signed installer, no administrator rights needed |
| 🍎 **Mac with Apple chip (M1/M2/M3/M4…)** | [macOS Apple Silicon](https://glab.duckmartians.info/download/voice/mac-arm64) | A `.dmg`, requires macOS 12 or later |

> **Intel Macs are not supported** - there is only an Apple Silicon build. Not sure which chip your Mac has? Click the  menu → **About This Mac**: a **Chip** line reading "Apple M…" works; a **Processor** line reading "Intel…" does not.

### Install

<details open>
<summary><b>🪟 On Windows</b></summary>

1. Open the downloaded **`G-Labs-Voice-Studio-setup.exe`** and follow the installer to the end. It installs for your Windows account only, so it needs no administrator rights. The drive needs at least 10 GB free (the AI models downloaded later take several GB).
2. The installer is digitally signed by **DUCKMARTIANS**. If **"Windows protected your PC"** (SmartScreen) still appears for a brand-new version, check that the publisher shows DUCKMARTIANS, then click **More info** → **Run anyway**.
3. Open the app from the **Start Menu**. If you also want a Desktop shortcut, tick that option in the installer.

> ⏳ **The first launch can take 30-60 seconds** (the splash screen sits still) while Windows security-scans the app and the graphics libraries. Wait, don't close it - later launches are faster.

> 📦 **Using an older zip version?** Just run the installer: your settings, voices and downloaded models are kept. Move any audio you need out of the `output` folder inside the old extracted folder, then you can delete that folder.

</details>

<details open>
<summary><b>🍎 On macOS</b></summary>

1. Open the downloaded **`.dmg`**, then **drag the G-Labs Voice Studio icon onto the Applications folder**.
2. In **Applications**, **right-click** (or Control-click) **G-Labs Voice Studio** → **Open** → click **Open** again in the confirmation dialog. *(The app isn't notarized by Apple, so you open it this way the **first time**; afterwards it opens normally.)*
3. If macOS says the app **"is damaged / can't be opened"** or there is no Open button, open **Terminal**, paste this and press Enter:
   ```bash
   xattr -dr com.apple.quarantine "/Applications/G-Labs Voice Studio.app"
   ```
   Then open the app again. Alternatively: **System Settings → Privacy & Security**, scroll to the bottom and click **Open Anyway** next to the message about G-Labs Voice Studio being blocked.

> ⏳ **The first launch can take 30-60 seconds** while macOS security-checks the whole app. Later launches are faster.

</details>

> 🔄 **Updates:** from version 2.0.7 the app downloads new versions in the background and tells you when one is ready. Click **Close and open the new version**: on Windows the app closes, updates and opens again by itself; on macOS the new `.dmg` opens and you drag the app into Applications to replace the old one. The Microsoft Store version is updated by the Store.

### First steps

1. **Sign in &amp; download the model** - Sign in with Google to check your license, then download the voice model once on the Model Manager page; speech recognition is built in for 18 languages.
2. **Paste text or a script** - Pick the Voice Clone, Read Text or Group Dialogue tab; paste text or import a .txt / .srt file, then choose a voice and language.
3. **Preview &amp; export** - Listen line by line, adjust the speed, download single lines or export one merged file with an .srt subtitle file.

[Watch the video tutorial](https://www.youtube.com/watch?v=QRePw0wIGKI)

---

## Features

### Voice Clone

Load a voice sample (5-10 seconds is enough), then drag to select a 3-30 second region right on the waveform; the edges snap to silence. **AI suggest** transcribes the sample so you don't have to type it.

<img alt="G-Labs Voice Studio: Voice Clone" src="docs/screenshots/en/clone.webp" width="760">

### Read Text &amp; voice design

Pick a voice from the library or design a new one by gender, age and pitch (plus an accent for English). Speech is multilingual, and long text is split into sentences the way you choose.

<img alt="G-Labs Voice Studio: Read Text &amp; voice design" src="docs/screenshots/en/tts.webp" width="760">

### Group Dialogue

Write a script as `&lt;Name&gt;: line`, give each character its own voice and speed, and generate the whole conversation in one pass - great for podcasts and audio drama.

<img alt="G-Labs Voice Studio: Group Dialogue" src="docs/screenshots/en/dialogue.webp" width="760">

### Voice changer &amp; dubbing

Load a video, recognize the speech (or bring subtitles from Translate) and give every line a new voice that stays inside its original time slot. Export audio or a video with the voice replaced, keeping the original music (separated with Demucs).

<img alt="G-Labs Voice Studio: Voice changer &amp; dubbing" src="docs/screenshots/en/voicechange.webp" width="760">

### Extract Subtitles

Transcribe MP3, WAV, M4A, FLAC, MP4, MOV…; subtitle lines are built from word timestamps and break at natural pauses. The default is an ultra-light model that runs on the CPU and is built in for 18 languages; Whisper, from Tiny to Large v3, is there when you need it. Export TXT or SRT.

<img alt="G-Labs Voice Studio: Extract Subtitles" src="docs/screenshots/en/asr.webp" width="760">

### AI subtitle translation

Translate or proofread .srt, .vtt, .ass, .sbv, .txt with the LLM of your choice (9Router, Claude CLI, Antigravity, Codex); timings and line count stay untouched. A **consistency table** locks names and forms of address across the file. Claude CLI, Antigravity CLI, Codex CLI and 9Router install with one button (paid plan).

<img alt="G-Labs Voice Studio: AI subtitle translation" src="docs/screenshots/en/srt.webp" width="760">

### Model Manager

One row per model with its size and status: the AI voice model plus 5 Whisper recognition model sizes (Tiny, Base, Small, Turbo, Large v3). The ultra-light recognition model is built in, nothing to download. Download each one separately and choose where models are stored.

<img alt="G-Labs Voice Studio: Model Manager" src="docs/screenshots/en/model.webp" width="760">

### MCP &amp; REST API

Claude Code, Codex, Cursor and Claude Desktop can run the app over MCP; paste one sentence to set it up. A local REST API (default `127.0.0.1:8766`, with an API key) covers n8n, Make, Zapier and scripts (paid plan).

<img alt="G-Labs Voice Studio: MCP &amp; REST API" src="docs/screenshots/en/webhook.webp" width="760">

### Voice library

30 built-in voices (male and female, many timbres), save your own and pin ⭐ favorites; back up to a `.vcp` file and restore it to move voices to another machine.

<img alt="G-Labs Voice Studio: Voice library" src="docs/screenshots/en/library.webp" width="760">

### Audio fine-tuning

13 expression tags such as `[laughter]` and `[sigh]` inserted right into the text; 6 audio modes (Broadcast, Cinematic, Podcast, Warm, Bright, Raw); a pronunciation dictionary that remembers how to read things like `25°C` or `m²`.

<img alt="G-Labs Voice Studio: Audio fine-tuning" src="docs/screenshots/en/tune.webp" width="760">

### Render queue

Queue several jobs, each with its own script, voice, settings and output folder; the app runs them one by one and saves the files, and the queue survives an app restart (paid plan).

<img alt="G-Labs Voice Studio: Render queue" src="docs/screenshots/en/queue.webp" width="760">

---

## Plans

Try it on your computer first, then buy a plan when you need volume. Licenses are time-based and never auto-renew. Prices are shown inside the app, and you pay there too.

| Plan | What you get |
|---|---|
| **Trial** | Limited rows per generation (1 by default) · Try the voice tabs and Extract Subtitles · Same installer as the paid plan |
| **Paid plan** | Unlimited rows per generation · Render queue for multiple scripts · LLM subtitle translation · MCP &amp; REST API for automation |

---

## Requirements and details

| | |
|---|---|
| **Operating system** | Windows 10/11 64-bit · macOS 12+ on Apple Silicon (Intel Macs not supported) |
| **RAM &amp; disk** | At least 8 GB RAM on Windows, 16 GB on Mac · 16 GB RAM or more and 20 GB free SSD space recommended |
| **GPU** | Windows: an NVIDIA card with CUDA, RTX 2060 or newer (driver with CUDA 12.8); an RTX 3060 with 12 GB VRAM or better is recommended for stable runs. Mac: Apple Silicon M1 or newer with 16 GB RAM, using Metal. Older cards such as the GTX 10 series fall back to the CPU - roughly 5-10× slower, fine only for trying the app. |
| **AI models** | A few GB to download on first launch; after that, voice generation and transcription run on your computer |
| **Network &amp; account** | Internet and Google sign-in are required for license checks. The Translate tab also needs an LLM provider (9Router, Claude CLI, Antigravity or Codex). |
| **Interface languages** | 9: Tiếng Việt, English, Português, Türkçe, 简体中文, हिन्दी, বাংলা, اردو, Русский |
| **Distribution** | Windows: a digitally signed .exe installer · macOS: a .dmg. New versions download in the background and install when you close the app. |
| **Installing** | On Windows the app is digitally signed by DUCKMARTIANS (if SmartScreen still appears for a new version, click *More info → Run anyway*); on macOS right-click → *Open* the first time. |

---

## System requirements

|   | Minimum | Recommended |
|---|---|---|
| **Operating system** | Windows 10 (64-bit), macOS 12 on Apple Silicon | Windows 11, macOS 13 or later |
| **Windows** | NVIDIA GPU with CUDA, **RTX 2060** or better; 8 GB RAM | **RTX 3060 with 12 GB VRAM** or higher; 16 GB RAM |
| **Mac** | Apple Silicon **M1** or newer with **16 GB RAM** | M2 / M3 / M4, more RAM |
| **Disk** | 10 GB free (models + cache) | 20 GB or more, SSD |
| **Network** | Internet for sign-in/license checks and model downloads | |

- **Windows:** needs an NVIDIA card with CUDA, **RTX 2060** or newer (compute capability ≥ 7.0), with a driver supporting CUDA 12.8; for smooth, stable runs use an **RTX 3060 with 12 GB VRAM** or higher. Older cards such as the GTX 10-series are detected and fall back to CPU - roughly 5-10× slower, fine only for trying the app.
- **macOS:** **Apple Silicon M1 or newer with 16 GB RAM or more**, accelerated with Metal.

---

## Where your data lives

| What | Windows | macOS |
|---|---|---|
| Exported audio (default) | `Documents\G-Labs Voice Studio\output` | `~/Documents/G-Labs Voice Studio/output` |
| Settings, sign-in session | `%APPDATA%\G-Labs Voice Studio` | `~/Library/Application Support/G-Labs Voice Studio` |
| Your voice library | `%APPDATA%\G-Labs Voice Studio\voice_studio\voices` | `~/Library/Application Support/G-Labs Voice Studio/voice_studio/voices` |
| AI models | `%APPDATA%\G-Labs Voice Studio\voice_studio\model` (or the folder you choose) | `~/Library/Application Support/G-Labs Voice Studio/voice_studio/model` (or the folder you choose) |
| Render queue | `%APPDATA%\G-Labs Voice Studio\voice_studio\queue` | `~/Library/Application Support/G-Labs Voice Studio/voice_studio/queue` |

To move your voice library to another computer, use **backup/restore `.vcp`** in the voice library panel.

---

## Troubleshooting

**The first launch is very slow, the splash screen doesn't move** - Windows/macOS is running its first security scan; wait 30-60 seconds, don't close it. Later launches are faster.

**Windows shows "Windows protected your PC"** - the app is digitally signed by DUCKMARTIANS, but SmartScreen can still warn about a version that was just released. Check that the publisher is DUCKMARTIANS, then click **More info → Run anyway**.

**macOS says the app is damaged / can't be opened** - it isn't notarized by Apple. Right-click → **Open** the first time, or run `xattr -dr com.apple.quarantine "/Applications/G-Labs Voice Studio.app"`.

**"Switched to CPU" notice** - your graphics card isn't compatible (e.g. GTX 10-series). Everything still works, just slower; for speed you need an NVIDIA RTX 20-series or newer, or an Apple Silicon Mac.

**Only 1 row is generated at a time** - you're on the trial. Buy the paid plan for unlimited rows.

**Signed out with a message that the account logged in on another device** - one account runs on one computer at a time; sign in again on the computer you want to use.

**The cloned voice says the wrong words / drifts** - the *Sample text* must match the words in the sample exactly; pick a clear sample with little noise.

**Special characters are read wrong (`100%`, `25°C`…)** - add how to read them under **Pronunciation**.

**Drive C is filling up with models** - change the model folder in **Model Manager**, then copy the old model folder across or let the app download again.

**No models to choose in the Translate tab** - in **Model Manager → Subtitle LLM**, install and sign in to a command-line tool (Claude CLI, Antigravity CLI, Codex CLI), set up 9Router or enter an API key, then click **Refresh list**.

**Need detailed error information** - open **Settings → Support → Logs → Open**.

---

📖 [Product page](https://duckspace.net/en/voice-studio/) · [Changelog](CHANGELOG.md) · [Discord](https://discord.gg/munMZEBMw5)

© 2026 Duck Martians AI Labs. All rights reserved.

---

## FAQ

**Can I use it for free?**<br>
Yes - the trial needs a Google sign-in and limits rows per generation (1 by default), enough to check that your machine runs it well before buying. The paid plan removes the limit and unlocks Translate and the MCP &amp; REST API.

**Does it work without an NVIDIA card?**<br>
Yes - the app detects an incompatible GPU and runs on the multi-core CPU instead, roughly 5-10× slower than on a GPU. On Mac only Apple Silicon (M1/M2/M3/M4…) is supported.

**Is my audio sent to a server?**<br>
No. Once the models are downloaded, voice generation and transcription run on your computer. Only the Translate tab sends subtitle text to the LLM provider you choose. The license server only receives account info and a device ID - see the [Privacy Policy](https://duckspace.net/privacy.html#en).

**How many computers per account?**<br>
One at a time - signing in on another device ends the session on the old one.

**Do I need G-Labs Studio Plus/Max?**<br>
No. Voice Studio has its own plan, bought and renewed separately on the same Google account.

**Where are results saved?**<br>
In your Documents folder: `Documents/G-Labs Voice Studio`, on both Windows and macOS; you can change it in Settings. Settings and the voice library live in the OS application-data folder.

**Why is the first launch slow?**<br>
On first launch Windows/macOS run a security scan, which can take 30-60 seconds; later launches are faster.

**macOS says the app is "damaged"?**<br>
The app isn't signed with Apple. Right-click → *Open*, or run `xattr -cr "/Applications/G-Labs Voice Studio.app"`.

**Can I connect n8n/Zapier?**<br>
Yes, through the paid plan's REST API (default port 8766). By default only this computer can call it; if you open it to your LAN, the API key travels over unencrypted HTTP.

**Where do I see prices and pay?**<br>
See prices and buy inside the app (Settings → Account and plan). The plan is activated on the Google account you sign in with.

**Can I get a refund?**<br>
Yes, within the first 24 hours after payment - use the trial to test your machine first. Details in the [Refund Policy](https://duckspace.net/refunds.html#en).

---

## Documentation

- [Detailed guide](docs/GUIDE.md): every page, option and tip
- [Changelog](CHANGELOG.md)
- [MCP and REST API reference](WEBHOOK_INTEGRATION.en.md)

---

## More tools

- [G-Labs Voiceover](https://duckspace.net/en/voiceover/)
- [G-Labs Story Machine](https://duckspace.net/en/story-machine/)
- [G-Labs Studio](https://duckspace.net/en/g-labs-studio/)
- [G-Labs Music Forge](https://duckspace.net/en/music-forge/)
- [See every app](https://duckspace.net/en/apps/)

---

<p align="center"><a href="https://duckspace.net/en/">duckspace.net</a> · <a href="https://www.youtube.com/@duckmartians">YouTube</a> · <a href="https://t.me/+eXFkN4vi1Tg3Zjg9">Telegram</a></p>

<sub>G-Labs Voice Studio is independent software, not affiliated with or endorsed by NVIDIA, Apple, Google, Anthropic, OpenAI, n8n, Zapier or Make. Product names are trademarks of their respective owners. You are responsible for having the rights to any voice you clone.</sub>
