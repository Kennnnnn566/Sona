<div align="center">

  <img src="assets/banner.png" alt="Sona banner" width="100%" />

  <br />

  <h1>SONA</h1>
  <p><strong>Your Music, Your Way.</strong></p>
  <p>A personal Android music player built for fast playback, flexible discovery, local privacy, and deep customization.</p>

  <p>
    <a href="https://github.com/Kennnnnn566/Sona/releases/latest">
      <img src="https://img.shields.io/badge/Download-Android_APK-9333EA?style=for-the-badge&logo=android&logoColor=white" alt="Download Android APK" />
    </a>
    <img src="https://img.shields.io/badge/Version-v2.9.2-A855F7?style=for-the-badge" alt="Version 2.9.2" />
    <img src="https://img.shields.io/badge/Platform-Android-3B0764?style=for-the-badge&logo=android&logoColor=white" alt="Android" />
  </p>

  <p>
    <a href="#about">About</a> ·
    <a href="#features">Features</a> ·
    <a href="#screenshots">Screenshots</a> ·
    <a href="#download">Download</a> ·
    <a href="#installation">Installation</a> ·
    <a href="#changelog">Changelog</a>
  </p>

</div>

---

## About

**Sona** is an Android music player built around a simple goal: your music experience should be **fast, lightweight, private, and customizable**.

The project takes inspiration from the open-source music player **[Nuclear](https://github.com/nukeop/nuclear)** while developing its own mobile-first interface, audio engine, and visual identity. Sona is an independent project with its own implementation.

Built with Flutter and Media3 ExoPlayer, Sona brings multi-source streaming, word-synced lyrics, SMART playlists, plugins, and custom themes into one focused app.

## Features

- **Fast Playback** — Multi-source streaming with startup pre-warming, low-latency buffering, dual-deck crossfade/gapless, 10-band equalizer, and Verified Streams.
- **Discovery & Insights** — Song, album, and artist search with rich artist profiles, About the Artist in Now Playing, Listening Statistics, and Year in Review.
- **Private & Secure** — On-device library, offline playlist downloads, Android Keystore AES-256-GCM session encryption, automatic WebView cleanup, and secret-free Backup & Restore.
- **Customizable** — Static, animated, photo, and GIF themes, SMART playlists, modular Sona Plugins, and 5 supported languages (`EN`, `ID`, `JA`, `KO`, `ES`).

*Feature availability may vary depending on the selected source, network connection, and source-side changes.*

## Screenshots

<div align="center">
  <table>
    <tr>
      <td align="center">
        <img src="assets/screenshots/home.png" alt="Sona home screen" width="220" />
        <br /><sub><b>Home</b></sub>
      </td>
      <td align="center">
        <img src="assets/screenshots/library.png" alt="Sona library screen" width="220" />
        <br /><sub><b>Library</b></sub>
      </td>
      <td align="center">
        <img src="assets/screenshots/player.png" alt="Sona player screen" width="220" />
        <br /><sub><b>Now Playing</b></sub>
      </td>
    </tr>
  </table>
</div>

## Download

Get the latest available Android build from the **[Releases page](https://github.com/Kennnnnn566/Sona/releases/latest)**.

- **Latest documented version:** `v2.9.2`
- **Package format:** Android APK

## Installation

1. Open the **[Releases page](https://github.com/Kennnnnn566/Sona/releases/latest)**.
2. Download the APK attached to the latest release.
3. Open the downloaded APK on your Android device.
4. If prompted, allow installation from the app used to open the file.
5. Complete the installation and launch **Sona**.

> Install APK files only from sources you trust. Android may display a security warning for apps installed outside an app store.

## Technical Overview

| Item | Details |
| :--- | :--- |
| **Framework** | Flutter |
| **Audio Engine** | Android Media3 ExoPlayer (Dual-Deck + 10-Band DSP) |
| **Bundled Fonts** | Inter, JetBrains Mono |
| **Platform** | Android (API 24+) |
| **Package Format** | APK |
| **Included Architectures** | `arm64-v8a`, `armeabi-v7a`, `x86_64` |

## Changelog

### v2.9.2

#### Fixes
- Fixed playback stopping when pressing the Android Back button to return home.
- Fixed media player UI freezing or becoming unresponsive after app updates.
- Fixed Error Code 7 (`errno = 7` DNS timeout and dead DSP sessions) during long listening sessions.
- Fixed lyrics stuttering on animated and custom GIF themes.
- Fixed LRCLIB falling back to plain text instead of synced lyrics.
- Fixed Mood Shortcuts plugin not following the selected app language.
- Fixed Max Audio Quality plugin not upgrading stream bitrate.
- Fixed App Tour tab alignment and out-of-bounds navigation.

#### Added
- New Sona app icon with Android adaptive icon support.
- Direct Google sign-in that automatically connects your YouTube audio session.
- Welcome notice after login (`Made by Kennnnnn566`).
- Listening activity, listening statistics, and SMART playlists.
- Album search and advanced search filters.
- Profile side menu with avatar/name editing and direct access to Stats, Year in Review, Plugins, and Settings.
- Expanded Sona Plugins catalog (Max Audio Quality, OmniSource, Bandcamp, KHInsider, lrc.red word sync, Mini Lyrics Ticker, ListenBrainz Charts, Deezer Charts, TXT Queue Importer, and custom JSON plugins).
- Dedicated **Verified Streams** menu separated from Audio Source settings.
- **About the Artist** card inside Now Playing (artist photo, verified badge, monthly listeners, and bio).
- Android Auto Backup plus manual JSON **Backup & Restore** to preserve settings across updates and reinstalls.
- Security hardening: Android Keystore AES-256-GCM credential vault excluded from backups, automatic WebView cleanup after login, HTTPS-only guards, and redacted logs.

#### Rework
- Scrollable **Now Playing** screen with **About the Artist** followed directly by inline word-synced **Lyrics** (removed Lyrics toggle button, provider tag, and delay controls).
- Faster playback startup via startup pre-warming, deduplicated chunk pipelining, skipped repeat probes, and low-latency ExoPlayer buffering.
- Redesigned **Year in Review** as a 6-slide story deck with rankings, monthly/24h charts, streak stats, and a shareable summary.
- Redesigned **Artist Profile** with popular tracks, monthly listeners, verified status, albums, and artist bio.
- Rewritten **App Tour** guide with 6 accurate steps matching the current layout.
- Replaced hardcoded `Sona` Home greeting with the user's display name and removed the top-right `YT-AUDIO` badge.
- Renamed Library `Smart` tab to `SMART` and standardized plugin labels to `Sona`.

### v2.8.1

- Added YouTube Music curated playlist import (`RDCLAK5uy` / `WEB_REMIX`).
- Completed localization across download, import, and playback strings.

## Inspiration

Sona's direction was inspired in part by **[Nuclear](https://github.com/nukeop/nuclear)**, an open-source music player project. Sona is a separate project with its own implementation, visual identity, and Android-focused experience.

## Disclaimer

Sona is an independent project. Music availability and playback may depend on external sources and may change without notice. Please respect applicable copyright rules and the terms that govern any sources you use.

---

<div align="center">
  <sub>Made by Kennnnnn566. · <strong>SONA v2.9.2</strong></sub>
</div>
