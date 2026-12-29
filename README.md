<p align="center">
  <img src="https://raw.githubusercontent.com/ThanojKumarPantangi/MelodifyDesktop/main/resources/icon.png" alt="Melodify Desktop" width="112" />
</p>

<h1 align="center">Melodify Desktop v1.0.1</h1>

<p align="center">
  <strong>Native desktop client for Melodify</strong> — built in Go with hardware-accelerated rendering and zero Electron overhead for macOS, Windows, and Linux.
</p>

<p align="center">
  <img alt="Version" src="https://img.shields.io/badge/version-1.0.1-e53935?style=for-the-badge" />
  <img alt="Platform" src="https://img.shields.io/badge/platform-macOS%20%7C%20Windows%20%7C%20Linux-24292e?style=for-the-badge" />
  <img alt="Built with Go" src="https://img.shields.io/badge/Go-1.27%2B-00ADD8?style=for-the-badge&logo=go&logoColor=white" />
  <img alt="License" src="https://img.shields.io/badge/license-GPL--3.0-blue?style=for-the-badge" />
</p>

---

## Screenshots

<!-- Drag and drop your desktop screenshots into GitHub's release editor to replace these placeholders -->

| Home & Player | Full-Screen Canvas & Lyrics | Listening Stats & Top Songs |
| :---: | :---: | :---: |
| *Drop screenshot here* | *Drop screenshot here* | *Drop screenshot here* |

---

## What's New in v1.0.1

### Security & Offline Storage
- **Encrypted Local Storage**: Added encryption for locally cached audio streams, offline downloads, and canvas media (`internal/cache/core/cipher.go`), keeping stored media protected on disk.
- **Lazy Range-Aware Audio Cache**: Improved cache proxy and span store performance for faster seeking, smoother playback, and exact cache size limits.

### Playback Sync & Remote Control
- **Real-Time WebSocket Playback Sync**: Added a stdlib RFC 6455 WebSocket client for single-session playback sync across devices.
- **Remote Control & Handoff**: Control playback remotely and seamlessly transfer your active session with Melodify Connect.
- **Player UX Polish**: Replaced the three-dots menu with a direct playback speed icon, added a canvas switcher in full-screen mode, and normalized loudness automatically.

### Recap, Listening Stats & Top Songs
- **Recap Story Experience**: Mobile-matched Recap UI with story decks, radial clock visuals, count-up animations, and low-bitrate previews.
- **Listening Stats & Highlights**: New daily stats, highlights views, listening stats theme, clock, and tracker.
- **Your Top Songs Overlay**: Interactive full-screen rainbow arch overlay for your top tracks, displayed alongside Recap and Listening Stats in a horizontal row on Explore.

### Desktop Experience & Reliability
- **Announcements & Notifications**: Added in-app announcements integration and a dedicated notifications view.
- **Auth Gate & Maintenance Mode**: Redesigned desktop auth gate screens to match mobile, wired auth gating before initial navigation, and added a maintenance mode overlay.
- **Settings & Library Improvements**: Refreshed the **System & Updates** layout with a 2×2 grid and header action, added content language filtering on Home, matched mobile search history saving, and updated the library quota bar immediately on playlist create/delete.
- **System Integration**: MacBook notch & menu bar / system tray mini player, 10-band EQ (`31 Hz – 16 kHz`), Discord Rich Presence, Last.fm scrobbling with offline outbox, and local MCP server support.

---

## Downloads

| Platform | Architecture | Artifact | Size |
| :--- | :--- | :--- | ---: |
| **Windows** | `x86_64` | `Melodify.exe` | 27.0 MB |
| **Linux (Debian / Ubuntu)** | `amd64` | `Melodifyamd64.deb` | 11.1 MB |
| **Linux (Fedora / RHEL)** | `x86_64` | `melodify-1.0.1-1.x86_64.rpm` | 11.1 MB |
| **Linux (Portable Archive)** | `amd64` | `melodify-1.0.1-linux-amd64.tar.gz` | 11.1 MB |
| **macOS** | `arm64` (Apple Silicon) | `Melodify.app` *(zip before uploading)* | 24.7 MB |

---

## Installation

### Windows
Download `Melodify.exe` and run it directly — no Electron runtime required.

### Linux
- **Debian / Ubuntu:**
  ```bash
  sudo dpkg -i Melodifyamd64.deb
  ```
- **Fedora / RHEL / openSUSE:**
  ```bash
  sudo rpm -i melodify-1.0.1-1.x86_64.rpm
  ```
- **Tarball / Portable:**
  ```bash
  tar -xzf melodify-1.0.1-linux-amd64.tar.gz
  ./install.sh
  ```

### macOS (Apple Silicon)
Extract `Melodify.app` and move it to `/Applications`. If macOS shows an unsigned app warning, right-click the app and choose **Open**.

---

## Keyboard Shortcuts

| Action | Shortcut |
| :--- | :--- |
| Search songs, albums, artists, podcasts | `Ctrl+K` / `⌘K` |
| Home / Explore / Library | `Ctrl+1` / `Ctrl+2` / `Ctrl+3` (`⌘1` / `⌘2` / `⌘3`) |
| Open Settings | `Ctrl+,` / `⌘,` |
| Refresh view | `Ctrl+R` / `⌘R` |
| Close player panel / Full screen | `Esc` |
| Zoom in / out / reset | `Ctrl+=` / `Ctrl+-` / `Ctrl+0` |

---

<p align="center">
  Licensed under <strong>GPL-3.0</strong> · Built by the Melodify Team
</p>
