# Netease Downloader

A desktop application for studying music-service API integration, download-task management, and audio metadata handling.

The project combines search, QR-code login, track and playlist parsing, download queues, and ID3 metadata in one interface. Its focus is the complete desktop-product workflow and responsive background processing.

> This project is provided for technical research and lawful personal use. Follow service terms and copyright laws, and do not download or distribute content without appropriate rights.

## Context

A complete media-download application involves more than retrieving a file. It must manage identity state, search results, task queues, errors, file naming, cover art, and metadata. This project implements these concerns as an end-to-end desktop workflow.

## Capabilities

- Keyword search and result presentation
- QR-code login and local cookie management
- Track, playlist, and album metadata parsing
- Multiple quality options and download progress
- Cover art, lyrics, and ID3 metadata writing
- Background workers that keep the interface responsive
- Centralized network, parsing, and download error handling

## Technical Design

- `music_api.py`: HTTP, request encryption, search, parsing, and login flows
- `music_downloader.py`: download tasks, formats, and metadata
- `cookie_manager.py`: authentication state and cookie lifecycle
- `workers.py`: background jobs and UI signals
- `main_window.py`: desktop interaction and task presentation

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

## Limitations and Responsible Use

- Third-party API or authentication changes may affect functionality.
- Users are responsible for account permissions, content rights, and local regulations.
- Cookies are sensitive and must not be committed or shared.
- The current version does not include comprehensive automated tests or CI.

## What This Project Demonstrates

The project demonstrates API adaptation, identity state, asynchronous jobs, error handling, and media metadata management in a desktop application rather than a single download script.

## License

See [LICENSE](./LICENSE).
