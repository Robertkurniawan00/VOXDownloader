<div align="center">

<img src="assets/logo_256.png" alt="VOXDownloader Logo" width="108" />

# VOXDownloader v3.0

**High-Speed Multi-Segment Download Manager, BitTorrent Client & HLS Media Grabber for Windows**

[![Release v3.0.0](https://img.shields.io/github/v/release/Robertkurniawan00/VOXDownloader?style=for-the-badge&color=14b8a6)](https://github.com/Robertkurniawan00/VOXDownloader/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(x64)-0ea5e9?style=for-the-badge)](#download--installation)
[![License Model](https://img.shields.io/badge/Edition-30--Day%20Full%20Trial%20%E2%86%92%20Pro%20%2F%20Master-8b5cf6?style=for-the-badge)](#editions--pricing)
[![Downloads](https://img.shields.io/github/downloads/Robertkurniawan00/VOXDownloader/total?style=for-the-badge&color=10b981)](https://github.com/Robertkurniawan00/VOXDownloader/releases/latest)

[Download Setup Installer](https://github.com/Robertkurniawan00/VOXDownloader/releases/latest/download/VOXDownloader_v3.0_Setup.exe) · [Download Portable ZIP](https://github.com/Robertkurniawan00/VOXDownloader/releases/latest/download/VOXDownloader_v3.0_Portable.zip) · [Product Website](https://robertkurniawan00.github.io/VOXDownloader/) · [Changelog](CHANGELOG.md)

</div>

---

## Why VOXDownloader v3.0?

VOXDownloader combines native segmented HTTP/HTTPS acceleration, multi-engine BitTorrent downloading & seeding, HLS/DASH stream capture, and `yt-dlp` social media extraction inside a modern hardware-synchronized desktop UI (36 built-in themes + full English interface).

### Key Capabilities
- **Multi-Segment Turbo Accelerator**: Split large files into up to **32 simultaneous HTTP range segments** (up to **64 segments** in Advance Master Mode) with dynamic byte-range rebalancing and pause/resume persistence.
- **Built-in BitTorrent & Magnet Swarm Engine**: Real peer seeding & swarm monitor, multi-indexer live torrent search, magnet resolver, and dedicated piece/tracker controls.
- **YouTube, Social Media & HLS/MPD Stream Capture**: Extract video, playlists, audio tracks, and subtitles via integrated `yt-dlp` & FFmpeg, including live AES-128 HLS and DASH stream recording.
- **Browser Extension & Clipboard Watcher**: Instant one-click download handoff from Chrome/Edge/Brave plus automatic clipboard link inspection.
- **Power Productivity Tools**: Full Website Site Grabber, Queue Scheduler, Batch URL Importer, Speed Limiter, Automatic Archive Unpacking, and Live Link Inspector.
- **Cryptographic License Integrity**: Signed `VOX3-...` online challenge-response activation backed by X25519 ECDH + Ed25519 certificates.

---

## Editions & Pricing

Start immediately with a **full-featured 30-day free trial** — no credit card required.

| Feature | Limited Mode (After 30-Day Trial) | Pro Full Version | Advance Master Mode |
| :--- | :---: | :---: | :---: |
| Simultaneous Segments per File | Up to 4 | **Up to 32** | **Up to 64 (Overdrive)** |
| Concurrent Active Downloads | Up to 2 | **Up to 32** | **Up to 64** |
| BitTorrent / Magnet + Seeding | Basic | Full Swarm + Multi-Indexer | Full Swarm + Priority |
| Site Grabber & Queue Scheduler | Locked | Unlocked | Unlocked |
| Batch Sniffer & Stream Grabber | Locked | Unlocked | Unlocked |
| Activated Devices (HWID Slots) | — | 2 Devices | 5 Devices |
| Support & Updates | Community | Lifetime v3.x Updates | Priority + Lifetime v3.x |

👉 **[Compare Plans & Purchase a License Key](https://robertkurniawan00.github.io/VOXDownloader/#pricing)**

---

## Download & Installation

1. Go to the **[Latest Release](https://github.com/Robertkurniawan00/VOXDownloader/releases/latest)**.
2. Choose either package:
   - **`VOXDownloader_v3.0_Setup.exe`** — Standard Windows installer with Start Menu shortcuts and browser integration registration.
   - **`VOXDownloader_v3.0_Portable.zip`** — Extract anywhere and run directly without modifying system directories.
3. *(Optional)* Verify file integrity against **`SHA256SUMS.txt`** in PowerShell:
   ```powershell
   Get-FileHash .\VOXDownloader_v3.0_Setup.exe -Algorithm SHA256
   Get-FileHash .\VOXDownloader_v3.0_Portable.zip -Algorithm SHA256
   ```

---

## Activating Your License

1. Launch **VOXDownloader v3.0**.
2. Click **License / Activate** in the header bar (or **Help → License Registration**).
3. Enter your **First Name**, **Last Name**, **Email Address**, and **`VOX3-...` Serial Key** from your purchase confirmation.
4. Click **Activate Now** to complete online verification.

---

## Support & Bug Reports

- **Issues / Feature Requests**: Open a ticket in **[GitHub Issues](https://github.com/Robertkurniawan00/VOXDownloader/issues)**.
- **Security Disclosures**: See [SECURITY.md](SECURITY.md).
