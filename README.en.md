<p align="center">
  <img src="icon/icon.png" width="120" alt="bili-podcast-notes icon">
</p>

<h1 align="center">bili-podcast-notes</h1>

<p align="center">
  <a href="README.md">中文</a> | <strong>English</strong>
</p>

<p align="center">
  Turn long Bilibili podcasts and in-depth interviews into timestamped, skimmable notes and a personal knowledge base.<br>
  Send a link to <strong>Antigravity</strong> (or Claude Code) to fetch subtitles or transcribe locally with MLX Whisper, fact-check claims, align timestamps, and publish a local web reader, OneNote copy, and search console.
</p>

<p align="center">
  <a href="https://github.com/ljjjjj-dev/bili-podcast-notes/actions/workflows/ci.yml"><img src="https://github.com/ljjjjj-dev/bili-podcast-notes/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/macOS-Apple%20Silicon-black?logo=apple" alt="Apple Silicon macOS">
  <img src="https://img.shields.io/badge/Whisper-MLX%20Local-orange" alt="MLX Whisper">
  <img src="https://img.shields.io/badge/Web%20Console-Node.js-339933?logo=nodedotjs&logoColor=white" alt="Node.js">
</p>

<p align="center">
  <a href="#features">Features</a> •
  <a href="#install">Install</a> •
  <a href="#usage">Usage</a> •
  <a href="#local-web-console">Web Console</a> •
  <a href="#how-it-works">How It Works</a>
</p>

---

## Features

Built for multi-hour interviews you don't have time to watch end-to-end. Send a Bilibili link to Antigravity and it handles the full pipeline:

1. **Subtitle-first + local MLX Whisper fallback**: Uses creator subtitles first, then Bilibili AI subtitles; if neither exists, downloads audio and transcribes locally on Apple Silicon using `mlx-whisper` (100% offline, no audio uploaded).
2. **Dense, chaptered summaries**: Breaks down every 1–3 minutes into clear takeaways so you can skip straight to the parts that matter.
3. **Exact timestamp alignment**: Matches anchor sentences against the raw transcript so clicking any bullet jumps directly to that second on Bilibili.
4. **Web fact-checking**: Verifies named acquisitions, numbers, and events mentioned by guests, tagging each as Verified / Partially Verified / Inaccurate / Unverifiable with links.
5. **Dual output**: Generates a local interactive HTML note and copies a OneNote-ready rich-text version directly to your macOS clipboard.
6. **Knowledge base & creator discovery**: Aggregates all episodes for cross-episode search, compares different guests' views on the same company, tracks predictions, and scans subscribed channels for new long-form episodes.

## Requirements

- **Apple Silicon Mac** (M-series) for local MLX Whisper transcription.
- **Antigravity** (or Claude Code) with the `bili-podcast-notes` skill.
- A browser signed into Bilibili (Chrome / Edge / Safari / Firefox) for local cookie access.
- **Node.js 18+** (optional, for the local Web Console).
- ~**3 GB** disk space for the isolated Python runtime, ffmpeg, and Whisper model.

## Install

```bash
git clone https://github.com/ljjjjj-dev/bili-podcast-notes.git
cd bili-podcast-notes
./setup.sh
```

`setup.sh` installs an isolated Python 3.13 runtime, `yt-dlp`, `mlx-whisper`, `imageio-ffmpeg`, and `mlx-community/whisper-large-v3-turbo` inside `tools/` (pass `--no-model` to skip the 1.5 GB model if you only need subtitles), and initializes templates under `local/` (gitignored).

Edit `local/settings.json` (output folder & browser), `local/profile.md` (your background and topics of interest), and optionally `local/channels.json` (subscribed creators).

## Usage

1. Open **Antigravity** in any workspace.
2. Send a Bilibili URL or BV ID (e.g., `Summarize BV1xxxxxxx`).
3. Open the generated HTML note or paste (`Cmd + V`) directly into OneNote.

## Local Web Console

```bash
node web/server.mjs
```

Visit `http://127.0.0.1:3457` (or set `PORT=xxxx`) to browse all notes, search views across episodes, scan subscribed channels for new podcasts, and switch Light/Dark themes.

## How It Works

```mermaid
flowchart LR
    A[Bilibili Link / Channel Scan] --> B[fetch.py<br/>Subtitles or Local MLX Whisper]
    B --> C[Antigravity / Claude<br/>Read · Fact-Check · episode.json]
    C --> D[validate.py<br/>Schema & Coverage Check]
    D --> E[align.py<br/>Anchor Timestamp Alignment]
    E --> F[build.py<br/>HTML Note + OneNote + Glossary]
    F --> G[home.py / web/server.mjs<br/>Knowledge Base & Console]
    F --> H[clip.py<br/>macOS Rich-Text Clipboard]
```

## Disclaimer & License

- For **personal study and research only**; not affiliated with Bilibili. All video/audio/subtitle rights belong to their original creators and platforms.
- AI-generated notes and fact-checks may contain errors and do not constitute investment advice.
- Licensed under [MIT](LICENSE).
