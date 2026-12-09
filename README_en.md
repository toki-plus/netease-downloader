# Netease Downloader

[简体中文](./README.md) | [English](./README_en.md)

Netease Downloader is a Python and PyQt5 desktop app demonstrating NetEase Cloud Music search, playlist handling, download queues, and ID3 metadata tagging.

The project combines search, QR-code login, track and playlist parsing, download queues, and ID3 metadata in one interface. Its focus is the complete desktop-product workflow and responsive background processing.

> This project is provided for personal study and technical research only. Follow service terms and copyright laws, and do not download or distribute content without appropriate rights.

## Context

A complete media-download application involves more than retrieving a file. It must manage identity state, search results, task queues, errors, file naming, cover art, and metadata. This project implements these concerns as an end-to-end desktop workflow, aiming to make "search — parse — download — file away" one coherent interaction rather than a patchwork of scripts.

## Capabilities

- **Multi-dimensional parsing engine**: keyword search (title/artist) with tabulated results; precise single-track parsing by ID or URL; one-click batch parsing of every track in a playlist or album by ID/URL.
- **Multi-quality downloads**: quality options from Standard and Extra High up to Lossless and Hi-Res (available qualities depend on account permissions); downloads run in background worker threads with real-time progress while the UI stays responsive.
- **Smart file naming**: filenames are generated in the "Artist - Title" format with special characters sanitized for cross-platform compatibility.
- **Automated metadata tagging**: after download, ID3 tags (title, artist, album, track number) are written automatically, high-resolution cover art is fetched and embedded, and lyrics are saved; supports MP3, FLAC, and M4A.
- **QR-code login**: log in by scanning a QR code with the Netease Cloud Music app; cookie lifecycle is managed locally, with no manual credential extraction.
- **Integrated UI**: four functional areas — search, track parsing, playlist/album parsing, and downloads — with instant preview of cover art, track details, and lyrics after parsing.
- **Centralized error handling**: network errors, parse failures, and interrupted downloads are captured and reported through one channel without freezing the UI thread.

## 📸 Screenshots

<p align="center">
  <img src="./images/cover_software.png" alt="Main application UI" width="800"/>
  <br>
  <em>Main UI: search, parsing, and downloads in one interface</em>
</p>

<p align="center">
  <img src="./images/cover_demo.png" alt="Feature demo" width="800"/>
  <br>
  <em>Feature demo</em>
</p>

## Technical Design

- `music_api.py`: HTTP session, encrypted request-parameter construction (signing and crypto flow), search, parsing, and login flows
- `music_downloader.py`: download-task scheduling, file-format handling, and metadata writing
- `cookie_manager.py`: authentication state — cookie capture, persistence, and expiry handling
- `workers.py`: QThread-based background jobs and UI signal communication, keeping the main thread responsive
- `main_window.py`: desktop interaction, the four functional areas, and task status presentation

Core technologies: Python, PyQt5, Requests, Cryptography, Mutagen, and QR Code.

## Quick Start

### Requirements

- Windows, macOS, or Linux (primarily validated on Windows)
- Python 3.8+

```bash
git clone https://github.com/toki-plus/netease-downloader.git
cd netease-downloader
python -m venv venv
```

After activating the virtual environment:

```bash
pip install -r requirements.txt
python main.py
```

On first use, log in via `Login -> QR Code Login`; once the status bar shows you are logged in, higher qualities become available according to your account permissions. Double-clicking a search result switches to track parsing and previews cover art and lyrics.

## Limitations and Responsible Use

- This project is for personal study and technical research only; confirm you hold lawful rights to any content before downloading it.
- Third-party API or authentication changes may affect functionality.
- Users are responsible for account permissions, content rights, and local regulations.
- Cookies are sensitive and must not be committed or shared.
- The current version does not include comprehensive automated tests or CI.

## What This Project Demonstrates

The project demonstrates API adaptation (including encrypted parameter construction), identity-state management, asynchronous jobs, error handling, and media metadata management in a desktop application rather than a single download script. From QR-login state maintenance to normalized ID3 tagging, every stage handles edge cases to the standard of a complete product.

## 📂 More Projects

- [video-mover](https://github.com/toki-plus/video-mover) — Automated multi-platform content distribution pipeline: media processing, metadata generation, scheduling, platform adapters
- [ai-highlight-clip](https://github.com/toki-plus/ai-highlight-clip) — Long-video smart triage: Whisper transcription + LLM scoring + human review
- [ai-ttv-workflow](https://github.com/toki-plus/ai-ttv-workflow) — Desktop text-to-video workflow with human-in-the-loop checkpoints
- [ai-video-workflow](https://github.com/toki-plus/ai-video-workflow) — Multi-model AIGC video pipeline orchestrating image, video and music services
- [ai-mixed-cut](https://github.com/toki-plus/ai-mixed-cut) — Video re-creation workflow via structured asset library and script reassembly
- [ai-trader-for-mt4](https://github.com/toki-plus/ai-trader-for-mt4) — LLM×MT4 controlled-execution framework: constrained tools, risk rules, state management
- [ai-trader-for-mt5](https://github.com/toki-plus/ai-trader-for-mt5) — AI trading assistant and EA engineering framework for MetaTrader 5
- [auto-usps-tracker](https://github.com/toki-plus/auto-usps-tracker) — Batch shipment tracking and Excel reporting for cross-border e-commerce
- [AB-Video-Deduplicator](https://github.com/toki-plus/AB-Video-Deduplicator) — Experimental video re-creation tool based on high-frame-rate blending

## License

See [LICENSE](./LICENSE).


## Finance and Quantitative Projects

If you’re interested in financial markets, quantitative trading, or trading tools, explore my work at [TokiQuantLab](https://github.com/TokiQuantLab).

- [Toki Finance Daily](https://github.com/TokiQuantLab/toki-finance-daily) — A daily market brief with financial news, economic events, and technical data.
- [TokiQuantLab EA](https://github.com/TokiQuantLab/toki-mt5-trading-assistant) — An MT5 workspace for charting, batch orders, and position management, with a demo-account edition.
