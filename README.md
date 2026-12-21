<p align="center">
  <img src="assets/brand/png/app-icon-256.png" width="120" alt="Prism">
</p>

<h1 align="center">Prism</h1>

<p align="center">
  <b>One beam. Many rays.</b><br>
  The fast, beautiful, open-source download manager for Windows, macOS and Linux.
</p>

<p align="center">
  <img src="docs/media/teaser.gif" width="860" alt="Prism in motion: one beam splits into many connections">
</p>

---

Prism splits every download into up to **32 parallel connections**, keeps them all busy until
the last byte, and survives crashes, sleep and pulled cables. Click a link in your browser and
Prism takes over; hover a video and grab it as **MP4 in the quality you want — or just the MP3**.
All of it in a calm, liquid-glass interface with dark and light themes.

Free, open source, no ads, no accounts, no telemetry.

## ✨ Why Prism

| | |
|---|---|
| ⚡ **Up to 15× faster** | On servers that throttle each connection, Prism's multi-connection engine is up to 15× faster than a normal browser download (benchmarks). |
| 🔁 **Never start over** | Pause, close the laptop, lose power — Prism resumes exactly where it stopped and checks that the file on the server hasn't changed. |
| 🌐 **Lives in your browser** | Chrome, Edge, Brave, Opera, Vivaldi and Firefox. Downloads jump into Prism in about a quarter of a second. |
| 🎬 **Video & music** | YouTube and [1,800+ sites](https://github.com/yt-dlp/yt-dlp/blob/master/supportedsites.md): MP4 up to 8K/HDR or MP3 only, with subtitles, chapters and SponsorBlock. |
| 🧲 **Every protocol** | HTTP(S), FTP/FTPS, HLS and DASH streams, BitTorrent and magnet links. |
| 📲 **Prism Send** (beta) | Send files, folders and text to phones and computers on the same Wi‑Fi, and receive them. Straight between the devices, no cloud and no account; phones use the free [LocalSend](https://localsend.org/) app. |
| 🦾 **For AI agents** | An MCP server and a command line: Claude, Cursor, VS Code and other agents (or your scripts) can download files, videos and magnet links with Prism, follow them and wait until they finish. Off until you turn it on. |
| 🤖 **AI models** | Download models from [Hugging Face](https://huggingface.co) by name, link or search. Prism picks the files you need (one GGUF version, the weights in one format), downloads them over many connections and checks each against its SHA-256. Gated models, mirrors like hf-mirror.com and LM Studio's folder work too. |
| 🗂 **Organised** | Categories, queues with schedules and speed limits, "shut down when done", site grabber, batch downloads, clipboard monitor. |
| 🌍 **Your language** | English, Bengali (বাংলা), Czech, German, Greek, Spanish, French, Armenian (Հայերեն), Italian, Indonesian, Japanese, Brazilian Portuguese, Turkish, Vietnamese, Simplified Chinese, Arabic and Persian. Prism follows your system's language, or pick one in Settings. |
| 🎨 **Gorgeous** | Liquid-glass design, dark & light themes, six accent colours, a mini window — and fast with thousands of downloads. |

<p align="center">
  <img src="docs/screenshots/details-window.png" width="820" alt="Prism download details: 16 live connections, file map and speed graph">
</p>

## Install

[View all releases](../../releases)

| Platform | Download | Run |
|----------|----------|-----|
| **Windows x64** | [Prism-x64.7z](../../releases) | Run installer → launch Prism |
| **macOS Apple Silicon** | [Prism-aarch64.dmg](../../releases) | Open DMG → drag to Applications |
| **Linux x64** | [Prism-Linux-x64.run](../../releases) | `chmod +x` → run installer |

> **First start:** the installers are not code-signed (certificates cost money).
> Windows: *More info → Run anyway*. macOS: run `xattr -dr com.apple.quarantine /Applications/Prism.app`
> once (or *System Settings → Privacy & Security → Open Anyway*).

## 📸 Screenshots

| | |
|---|---|
| ![Download File dialog](docs/screenshots/download-file-dialog.png) | ![Video: MP4 or MP3](docs/screenshots/video-dialog.png) |
| **Click a link** — Prism asks where to save it | **Grab a video** — MP4 + quality, or MP3 only |
| ![Scheduler](docs/screenshots/scheduler.png) | ![Browser integration](docs/screenshots/settings-browser-integration.png) |
| **Queues & scheduler** — download at night, then sleep | **Browser integration** — status and one-click repair |
| ![Download complete](docs/screenshots/complete-dialog.png) | ![Mini window](docs/screenshots/mini-window.png) |
| **Done** — open, show in folder, verify | **Mini window** — stays out of your way |

## 📊 Benchmarks

Same files, same machine, every result verified by SHA-256:

| Scenario | curl (1 connection) | aria2c | **Prism** |
|---|---|---|---|
| 1 GiB from a server that throttles each connection | 4.0 MiB/s | 61.0 MiB/s | **60.9 MiB/s** |
| 2 GiB, no network limit | 672 MiB/s | 324 MiB/s | **1029 MiB/s** |
| Server allows only 4 connections | 2.0 MiB/s | 8.0 MiB/s | **8.0 MiB/s** (max) |
| Server that randomly drops connections | — | ✘ gave up | **37.7 MiB/s** ✔ |
| Real internet, ≈ 200 Mbit/s line | 25.9 MiB/s | 25.2 MiB/s | **25.1 MiB/s** (line speed) |

## 🧠 How it works

<p align="center">
  <img src="docs/media/banner.jpg" width="860" alt="One beam, many rays">
</p>

* **Dynamic segmentation.** When a connection finishes its part, it takes over half of the
  largest part still remaining — so every connection stays busy until the very end and the
  slow tail gets split down instead of waiting on one slow socket.
* **Server-aware.** Prism notices when a server refuses extra connections, settles on what it
  allows and remembers it per host.
* **Straight to disk.** Data is written directly into the final file (sparse on NTFS,
  pre-allocated on Linux) — no slow "assembling" step at the end.
* **Crash-safe.** Progress is checkpointed only after data is flushed to disk; on resume Prism
  validates size, ETag and Last-Modified with `If-Range`.
* **Rust + Tauri.** A Rust engine (tokio, rustls), a React UI in a native Tauri 2 shell — small,
  fast and memory-friendly.

## ❓ FAQ

<details><summary><b>Is it really free?</b></summary>

Yes. MIT-licensed, no ads, no trial, no account, no telemetry. The extension talks only to
the app on your own computer.
</details>

<details><summary><b>Windows / macOS says the app is unsafe.</b></summary>

The installers aren't signed with a paid certificate. The code is all here and every release
is built by GitHub Actions from this repository, with `SHA256SUMS.txt` to verify your file.
</details>

<details><summary><b>Can I use it together with IDM or another download manager?</b></summary>

Yes, but disable their browser extension — two extensions fighting over the same download
means neither works reliably.
</details>

<details><summary><b>Which sites can it download video from?</b></summary>

Every site supported by [yt-dlp](https://github.com/yt-dlp/yt-dlp), which Prism installs and
keeps up to date for you (together with ffmpeg). Please download only content you have the
right to download.
</details>

<details><summary><b>How do I download a model from Hugging Face?</b></summary>

Click the model button in the toolbar (or paste a model's name like `Qwen/Qwen3-8B`, or its link,
into *Add URL*). Pick a version if the model has several, and click *Download*: the files go into
the *Hugging Face* queue. For gated or private models, add an access token in Settings › AI models
(Prism also uses the one `hf auth login` saved). The token is sent only to Hugging Face, never to
the servers the files come from.
</details>

<details><summary><b>Does it work on Linux Flatpak/Snap browsers?</b></summary>

Flatpak browsers can't talk to desktop apps (a sandbox limitation). Use the deb/rpm version of
your browser for full integration.
</details>

## License

MIT for Prism's own code. Bundled and downloaded components keep their own licenses — see THIRD_PARTY.md.

<sub>Prism is an independent project. It is not affiliated with, endorsed by or derived from
Internet Download Manager or Tonec Inc.; all names are trademarks of their respective owners.</sub>
