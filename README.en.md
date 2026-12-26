<h1 align="center">G-Labs Voice Studio</h1>

<p align="center"><b>A desktop AI voice app that runs on your own computer - clone a voice from a few seconds of audio, read text aloud in multiple languages, create multi-voice dialogue, transcribe audio/video to subtitles and translate subtitles with AI.</b></p>

<p align="center">
  <a href="README.md">Tiếng Việt</a> ·
  <b>English</b> ·
  <a href="README.pt-BR.md">Português</a> ·
  <a href="README.tr.md">Türkçe</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.hi.md">हिन्दी</a> ·
  <a href="README.bn.md">বাংলা</a> ·
  <a href="README.ur.md">اردو</a> ·
  <a href="README.ru.md">Русский</a>
</p>

<p align="center">
  <a href="https://drive.google.com/drive/u/0/folders/1BOH-3lF_rGu8QU4b07pt203a-WdOAb-G"><img alt="Download for Windows" src="https://img.shields.io/badge/Download-Windows-0078D6?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI%2BPHBhdGggZD0iTTAgMGgxMS40djExLjRIMHpNMTIuNiAwSDI0djExLjRIMTIuNnpNMCAxMi42aDExLjRWMjRIMHpNMTIuNiAxMi42SDI0VjI0SDEyLjZ6Ii8%2BPC9zdmc%2B&logoColor=white"></a>&nbsp;
  <a href="https://apps.microsoft.com/detail/XPFMB54DHFL7QS"><img alt="Download from Microsoft Store" src="https://img.shields.io/badge/Download-Microsoft%20Store-0067B8?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI%2BPHBhdGggZD0iTTAgMGgxMS40djExLjRIMHpNMTIuNiAwSDI0djExLjRIMTIuNnpNMCAxMi42aDExLjRWMjRIMHpNMTIuNiAxMi42SDI0VjI0SDEyLjZ6Ii8%2BPC9zdmc%2B&logoColor=white"></a><br>
  <a href="https://drive.google.com/drive/u/0/folders/1iEAUo5XOcr_3VmDoqIaiuq-zG8BLnxta"><img alt="Download for macOS (Apple Silicon)" src="https://img.shields.io/badge/Download-macOS%20Apple%20Silicon-000000?style=for-the-badge&logo=apple&logoColor=white"></a><br>
  <a href="https://www.youtube.com/watch?v=3J8GdUEfFlI"><img alt="Tutorial video on YouTube" src="https://img.shields.io/badge/YouTube-Tutorial%20video-FF0000?style=for-the-badge&logo=youtube&logoColor=white"></a>
</p>

---

## Install

### Step 1 - Choose the right build for your computer

Builds are distributed through the official Google Drive folders:

| Your computer | Google Drive | Note |
|---|---|---|
| 🪟 **Windows 10/11 (64-bit)** | [Windows](https://drive.google.com/drive/u/0/folders/1BOH-3lF_rGu8QU4b07pt203a-WdOAb-G) | A `.zip` - extract and run, no installer |
| 🍎 **Mac with Apple chip (M1/M2/M3/M4…)** | [macOS Apple Silicon](https://drive.google.com/drive/u/0/folders/1iEAUo5XOcr_3VmDoqIaiuq-zG8BLnxta) | A `.dmg`, requires macOS 12 or later |

> **Intel Macs are not supported** - there is only an Apple Silicon build. Not sure which chip your Mac has? Click the  menu → **About This Mac**: a **Chip** line reading "Apple M…" works; a **Processor** line reading "Intel…" does not.

### Step 2 - Install

<details open>
<summary><b>🪟 On Windows</b></summary>

1. Download the Windows `.zip` (for example `G-Labs-Voice-Studio-v2.0.3-win.zip`) and **extract** it to any folder - the drive needs at least 10 GB free (the AI models downloaded later take several GB).
2. Open the extracted folder and run **`G-Labs-Voice-Studio.exe`** (the exe sits next to the files it needs in this folder - don't move or delete them).
3. `G-Labs-Voice-Studio.exe` is digitally signed by **DUCKMARTIANS**. If **"Windows protected your PC"** (SmartScreen) still appears for a brand-new version, check that the publisher shows DUCKMARTIANS, then click **More info** → **Run anyway**.
4. **Create a shortcut:** right-click `G-Labs-Voice-Studio.exe` → **Send to** → **Desktop (create shortcut)** so you can open it quickly next time.

> ⏳ **The first launch can take 30-60 seconds** (the splash screen sits still) while Windows security-scans the app and the graphics libraries. Wait, don't close it - later launches are faster.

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

### Step 3 - Sign in & choose a plan

**You need to sign in with Google** (Settings ⚙️ → **License Accounts** tab → **Login with Google**) so the app can check your license. One account runs on **one computer at a time** - signing in on another device ends the session on the old one.

| Plan | Price | Includes |
|---|---|---|
| **Trial** | Free | Limited rows per generation (1 by default) - enough to check your machine runs well before buying |
| **Studio plan** | 1 month $5 · 6 months $25 · 1 year $50 (100,000đ / 500,000đ / 1,000,000đ by VietQR) | Unlimited rows, **Render queue**, **Translate** tab, **Webhook API** |

- Buy inside the app (Settings → **License Accounts**) by **VietQR bank transfer**, **PayPal** (international card) or **USDT**. Plans are time-based, don't auto-renew, and are activated on the Google account you sign in with.
- The Studio plan belongs to Voice Studio only and is **separate** from G-Labs Studio Plus/Max.
- Refunds are available within the first **24 hours** after payment - see the [Refund policy](https://duckspace.net/refunds.html#en). Run the free trial first to make sure your machine handles it smoothly.

---

## First run

1. **Open the app and pick an interface language** on the welcome screen (change it later in Settings).
2. **Sign in with Google** - Settings ⚙️ → **License Accounts** → **Login with Google**.
3. **Download the voice model** - open the **Model Manager** tab (or follow the app's prompt) and download the AI voice model (several GB, one time only). Speech-recognition models download separately the first time you use them.
4. **Open the Read Text tab**, choose the **output language** and pick a voice from the library (30 built-in voices).
5. Paste your text → **Add to Table** → **Start**. Preview each line, then click **Export Audio** to save the file (with an `.srt` subtitle by default).

---

## Features

<p align="center">
  <img alt="G-Labs Voice Studio interface" width="900" src="docs/screenshots/en/voicechange.webp" />
</p>

- **Runs on your computer** - once the models are downloaded, voice generation and transcription run locally (NVIDIA GPU, Apple Metal or CPU); your audio and text are not sent to a server. Only the Translate tab sends subtitle text to the AI provider you choose.
- **Voice cloning** - from a 5-10 second sample, read any text in exactly that voice.
- **Random voice** - describe a new voice by gender, age and pitch (plus an accent for English); no sample file needed, save the ones you like to the library.
- **Multilingual output** - Vietnamese, English, Chinese, Japanese, Korean, French, German, Spanish and many more.
- **Multi-voice dialogue** - `<Name>: line` scripts, each character with its own voice and speed.
- **Voice changer & dubbing** - load a video, recognise the speech or bring translated subtitles, and re-voice every line inside its original time slot; export audio or a video with the voice replaced, keeping the original music.
- **Subtitle extraction** - transcribe MP3, WAV, M4A, FLAC, MP4, MOV…; export TXT or SRT with word-level timing.
- **AI subtitle translation** *(Studio plan)* - translate or proofread `.srt`, `.vtt`, `.ass`, `.sbv`, `.txt`; timings and line count stay exactly the same.
- **Voice library** - its own page: 30 built-in voices, save your own, preview any voice with a line you type, pin ⭐ favourites, back up / restore as `.vcp` files.
- **Audio fine-tuning** - 6 processing modes, volume levelling, 13 expression tags, a pronunciation dictionary that remembers how to read `100%`, `25°C`, `m²`.
- **Flexible export** - WAV or MP3, one merged file or one file per sentence, with `.srt`; download a single line with its ⬇ button.
- **Render queue** *(Studio plan)* - queue several scripts; the app runs them one by one and saves the files.
- **Webhook API** *(Studio plan)* - a local REST server for n8n, Make, Zapier, Python/cURL or AI agents.
- **Handles your hardware** - an incompatible graphics card falls back to CPU with a clear notice; GPU memory is released automatically when idle.
- **9 interface languages** - Tiếng Việt, English, Português, Türkçe, 简体中文, हिन्दी, বাংলা, اردو, Русский.

---

## Pages

Pages sit in the left sidebar, grouped as **Create audio** (Read Text, Group Dialogue, Voice changer) · **Subtitles** (Extract, Translate) · **Voices** (Voice Clone, Voice library) · **System** (Model Manager, Webhook API, Queue). The voice pages share one rhythm: pick the **Reading language** in the toolbar → paste text into **Source text** or **Import** a `.txt` / `.srt` → **Add to Table** (the app splits sentences the way you choose, **Smart merge** by default) → **Generate** → preview and fix single lines → **Export**.

### 🔊 Voice Clone

![Voice Clone](docs/screenshots/en/clone.webp)

Click **Select...** to load a sample audio file, then drag the highlighted box on the waveform to pick a 3-30 second region (on release the edges snap to silence) or press **Pick best part**.

- **The sample decides the quality:** the clone copies the voice and also any noise, echo and music in the sample. Use the cleanest 5-15 seconds; if there is music behind the voice, press **Remove music** first.
- **The transcript must match the sample word for word** (punctuation and spelling included). **AI suggest** transcribes it for you, but listen and read along and fix any mistakes: a wrong transcript gives you a wrong voice.

Type a test sentence, press **Start**, listen, then name the voice and **Save to library** in the right panel.

### 🎛️ Read Text

![Read Text](docs/screenshots/en/tts.webp)

In the **Voice** tab on the right, pick a **Saved voice** from the library, or **Random voice** to design a new one by *Gender, Age and Pitch* (the English accent sits in **Settings → General**). Regenerating a single line keeps the same voice; **Save** the ones you like to the library.

Click a line to edit its text, add a **pause** before it, or **regenerate** just that line; the timeline below plays the whole piece, drag the playhead to jump around. **Pronunciation** teaches the app how to read things like `25°C` or `100%` (saved for every future script); **Expression tags** insert `[laughter]`, `[sigh]`… into the text. Reading speed and the 6 sound styles live in the **Settings** tab.

### 💬 Group Dialogue

![Group Dialogue](docs/screenshots/en/dialogue.webp)

Write a multi-character script - great for podcasts, audio drama and interviews:

```
<Host>: Welcome, everyone.
<Mai>: Hi, I'm really glad to be on the show.
<Minh>: Same here - what are we talking about today?
```

Put the character name in `< >` at the start of the line (the `:` is optional, names are case-insensitive). Click **Sample dialogue** for an example, then **Parse dialogue** - the **Voice** tab on the right shows one card per character to pick a library voice and its own **Speed** (0.5× → 2×). The timeline shows one row per voice; drag a line to another row to change who reads it.

### 🔁 Voice changer

![Voice changer](docs/screenshots/en/voicechange.webp)

Load a video or audio file and press **Recognize speech** - or receive subtitles from Extract Subtitles / Translate with the **To Voice changer** button (the source video comes along). Every subtitle becomes a row pinned to its original timing; pick the new voice and reading language, then **Generate** - **Fit subtitles** keeps each line inside its time slot.

The monitor lets you compare **Original / New voice / New voice + bed** (the music is separated from the old voice with Demucs, an ~80 MB download the first time). Export in 6 ways: new voice only, new voice + original music, new voice + quiet original - as audio or written straight into the video.

> **Dub a video into another language:** Extract Subtitles → **To Translate** → translate → **To Voice changer** → pick a voice + reading language → Generate → export the video.

### 📝 Extract Subtitles

![Extract Subtitles](docs/screenshots/en/asr.webp)

Choose an audio/video file (MP3, WAV, M4A, FLAC, MP4, MOV…), the spoken language and a recognition model (Tiny → Large v3, each showing the VRAM it needs), then run it. Subtitle lines are built from word timestamps and break at real pauses / sentence ends / a character cap; change the *max characters, max seconds, pause threshold* boxes and the table updates instantly, no re-transcription needed. Edit right in the table and export `.txt` or `.srt`.

### 🌐 Translate *(Studio plan)*

![Translate](docs/screenshots/en/srt.webp)

Translate subtitles into another language or proofread spelling and line breaks - **only the text changes; timings and line count stay the same**.

1. One-time setup in **Model Manager → LLM**: choose **9Router** (a gateway running on your machine - enter its address + API key), **Claude CLI**, **Antigravity** (`agy`) or **Codex CLI** (install and sign in). Each row has a **Guide** button with the install command; after installing, click **Refresh list** and the app detects it and lists its models.
2. **Import** `.srt`, `.vtt`, `.ass`, `.sbv`, `.txt` - or **From Extract Subtitles**. A `.txt` file has no timings, so the app assigns provisional ones and tells you.
3. Recommended: **Clean up text** joins fragments split mid-sentence (common in subtitles exported from video editors), with a preview such as *"120 lines → 68 lines"* before you **Apply**.
4. Choose **Translate**, **Edit** or **Translate + Edit**, pick the target language and model, then **Start**.
5. A **consistency table** locks names, terms and forms of address for the whole file and is sent with every chunk; you can edit it, and optionally stop to review it before translating.
6. Check the **Result** column (lines the AI missed are marked ⚠ and keep the original text), choose **SRT / VTT / TXT** and **Export**.

### 🗂️ Voice library

![Voice library](docs/screenshots/en/library.webp)

All your voices in one place: search by name / description / tags, filter **All / Mine / Built-in / Favorites**, click ⭐ to pin. Select a voice to see its details, play the original sample (built-in voices) or type a line to **hear it**; **Use in Text to speech** jumps to Read Text with that voice selected. Export / import `.vcp` files to back up voices or move them to another computer.

### 📚 Model Manager

![Model Manager](docs/screenshots/en/model.webp)

Three sections: **AI models**, **Subtitle LLM** and **Hardware** (GPU / CPU choice, free VRAM when idle). Under AI models, one row per model with its size and status: the AI voice model and the recognition sizes (Tiny, Base, Small, Turbo, Large v3). Download only what you need and change the **model folder** (for example to drive D to spare drive C - copy the old model folder across, or let the app download again). This is also where you set up the **LLM** provider for Translate and the **Auto-unload VRAM** timer.

### 🗒 Render queue *(Studio plan)*

Instead of generating one script and exporting by hand, click **Add to queue** to save the current script + voice + settings as a job with **its own name and output folder**. **Run queue** and the app works through them one by one, saving the files. Each job shows `X/N sentences` so you can see which one is missing lines due to errors; **Reload** brings a job back into its tab for fixing (failed lines are marked ❌). The queue survives closing and reopening the app.

### 🔗 Webhook API *(Studio plan)*

![Webhook API](docs/screenshots/en/webhook.webp)

A local REST server so n8n, Make, Zapier, Python/cURL or AI agents can generate voice automatically. Defaults to `127.0.0.1:8766` (this computer only), with an API key, a full **URL** box with a **Copy** button, an auto-start option and a live request log. Change the IP to `0.0.0.0` / a LAN IP to let other devices call it - the API key then travels over unencrypted HTTP. Full schema: [`docs/WEBHOOK_INTEGRATION.en.md`](docs/WEBHOOK_INTEGRATION.en.md).

---

## Tips

<details>
<summary><b>Audio mastering - 6 processing modes</b></summary>

In the **Audio mastering** section of the three voice tabs (change it in one tab and the others follow):

- 📻 **Broadcast** *(default)* - radio/podcast standard, warm, compressed.
- 🎬 **Cinematic** - spacious reverb, gentle compression.
- 🎙️ **Podcast** - close-mic, heavy compression, no reverb.
- ☀️ **Warm** - boosted low-mids, cozy.
- ✨ **Bright** - crisp highs, airy.
- 🔇 **Raw** - the model's output as-is.

**Even out volume between rows** levels by perceived loudness (RMS), so no more loud and quiet lines. For the model's untouched output, pick **Raw** and untick this box.

</details>

<details>
<summary><b>Expression tags</b></summary>

Type a tag into the text (keep the square brackets; on its own or mid-sentence, e.g. `That's so funny [laughter] I can't stop.`) - the voice makes the sound instead of reading the word. No need to memorise them: the **Expression tags** button lets you look them up and insert them.

| Tag | Sound |
|---|---|
| `[laughter]` | Laughter |
| `[sigh]` | Sigh |
| `[confirmation-en]` | Agreement - "mm-hmm" |
| `[question-en]` · `[question-ah]` · `[question-oh]` · `[question-ei]` · `[question-yi]` | Questioning intonation |
| `[surprise-ah]` · `[surprise-oh]` · `[surprise-wa]` · `[surprise-yo]` | Surprise |
| `[dissatisfaction-hnn]` | Annoyance - "hnn" |

How strongly they come through varies by language and voice - try a short sentence first.

</details>

<details>
<summary><b>Pronunciation dictionary</b></summary>

Text with `%`, `$`, `°C`, `m²`, brand names…? Click **Fix pronunciation** before generating: the app asks how to read each symbol/word, you type the spelling once (e.g. `%` → `percent`) and it remembers it per output language.

</details>

<details>
<summary><b>Speed & subtitles on export</b></summary>

- **Reading Speed** is in *Advanced Settings*; the **Speed** control on the player previews faster/slower playback, and the exported file keeps that exact speed without pitch distortion.
- **Also export subtitles (.srt)** writes a matching `.srt` next to the audio, with timings from each sentence's real length after the speed adjustment.
- **Fit speech to subtitle timing**: when the script came from an `.srt`, each line is sped up (max 1.8×) to fit its cue - never slowed down.

</details>

<details>
<summary><b>Automatic memory release</b></summary>

Leave the app idle for a while (5 minutes by default) and the AI model is unloaded from VRAM/RAM to lighten your machine; it reloads on your next action. Change the time or turn it off in **Model Manager → Auto-unload VRAM**.

</details>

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
| Exported audio (default) | `output\` inside the folder you extracted the app to | `~/Documents/G-Labs Voice Studio/output` |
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

**Only 1 row is generated at a time** - you're on the trial. Buy the Studio plan for unlimited rows.

**Signed out with a message that the account logged in on another device** - one account runs on one computer at a time; sign in again on the computer you want to use.

**The cloned voice says the wrong words / drifts** - the *Sample text* must match the words in the sample exactly; pick a clear sample with little noise.

**Special characters are read wrong (`100%`, `25°C`…)** - add how to read them under **Fix pronunciation**.

**Drive C is filling up with models** - change the model folder in **Model Manager**, then copy the old model folder across or let the app download again.

**No models to choose in the Translate tab** - install and sign in to an LLM provider (9Router, Claude CLI, Antigravity, Codex) following its **Guide** button, then click **Refresh list**.

**Need detailed error information** - click **Detailed Logs** in the sidebar.

---

📖 [Product page](https://duckspace.net/en/voice-studio/) · [Guide](https://duckmartians.info/voice/guide/en/) · [Changelog](CHANGELOG.md) · [Discord](https://discord.gg/munMZEBMw5)

© 2026 Duck Martians AI Labs. All rights reserved.
