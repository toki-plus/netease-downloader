# Netease Downloader · A NetEase Cloud Music desktop app

[简体中文](./README.md)

A Python desktop app for searching NetEase Cloud Music, reading track and playlist details, and saving audio you are authorized to obtain. It also demonstrates login state, download progress, cover art, and metadata in a desktop app.

Public Python source. Available quality and tracks depend on account permissions and the service’s current behavior.

Save only content you are authorized to obtain and follow the service terms.

[Background](#context) · [Screenshots](#screenshots-and-demo) · [Workflow](#using-the-interface-and-workflow) · [Quick start](#quick-start) · [Contact](#contact)

## Context

A complete media-download application involves more than retrieving a file. It must manage identity state, search results, task queues, errors, file naming, cover art, and metadata. This project implements these concerns as an end-to-end desktop workflow, aiming to make "search — parse — download — file away" one coherent interaction rather than a patchwork of scripts.

## Who it is for

Users and developers interested in how a desktop music app organizes search, playlists, download progress, and tags.

## Example workflow

Find a track by title or artist, or provide a track, playlist, or album link. Review the result and available quality before saving, so the files are easier to organize by title, artist, and album.

## Screenshots and demo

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

## Capabilities

- **Multi-dimensional parsing engine**: keyword search (title/artist) with tabulated results; precise single-track parsing by ID or URL; one-click batch parsing of every track in a playlist or album by ID/URL.
- **Multi-quality downloads**: quality options from Standard and Extra High up to Lossless and Hi-Res (available qualities depend on account permissions); downloads run in background worker threads with real-time progress while the UI stays responsive.
- **Smart file naming**: filenames are generated in the "Artist - Title" format with special characters sanitized for cross-platform compatibility.
- **Automated metadata tagging**: after download, ID3 tags (title, artist, album, track number) are written automatically, high-resolution cover art is fetched and embedded, and lyrics are saved; supports MP3, FLAC, and M4A.
- **QR-code login**: log in by scanning a QR code with the Netease Cloud Music app; cookie lifecycle is managed locally, with no manual credential extraction.
- **Integrated UI**: four functional areas — search, track parsing, playlist/album parsing, and downloads — with instant preview of cover art, track details, and lyrics after parsing.
- **Centralized error handling**: network errors, parse failures, and interrupted downloads are captured and reported through one channel without freezing the UI thread.

## Using the interface and workflow

### Search and resolve links

Use search if you only know a title or artist. A track link can be resolved directly. Playlist and album links have a separate page for viewing multiple tracks together.

### Account state and audio quality

Tracks and quality options depend on what your account can access. If a session expires or an option disappears, check whether it is available in the official client and inspect the app’s error message.

### Save and organize

Choose an item you are authorized to save, then check the quality and download folder. Work runs in the background while the interface shows progress. Open the folder to verify names, cover art, and tags.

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

## Technical Design

- `music_api.py`: HTTP session, encrypted request-parameter construction (signing and crypto flow), search, parsing, and login flows
- `music_downloader.py`: download-task scheduling, file-format handling, and metadata writing
- `cookie_manager.py`: authentication state — cookie capture, persistence, and expiry handling
- `workers.py`: QThread-based background jobs and UI signal communication, keeping the main thread responsive
- `main_window.py`: desktop interaction, the four functional areas, and task status presentation

Core technologies: Python, PyQt5, Requests, Cryptography, Mutagen, and QR Code.

## Limitations and Responsible Use

- This project is for personal study and technical research only; confirm you hold lawful rights to any content before downloading it.
- Third-party API or authentication changes may affect functionality.
- Users are responsible for account permissions, content rights, and local regulations.
- Cookies are sensitive and must not be committed or shared.
- The current version does not include comprehensive automated tests or CI.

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

## Contact

If you’re interested in this project, consider giving it a star. Your support encourages me to keep improving it.

If you’d like to learn more, share feedback, or discuss a collaboration, you can reach me through [my GitHub profile](https://github.com/toki-plus).

## License

See [LICENSE](./LICENSE).
