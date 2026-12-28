<div align="center">

  <img src="assets/banner.png" alt="Sona Banner" width="100%" />

  <h1>SONA</h1>
  <p>A proprietary Android music player built with Flutter and Media3 ExoPlayer.</p>

  <p>
    <a href="https://github.com/Kennnnnn566/Sona/releases/latest">
      <img src="https://img.shields.io/badge/Release-v2.9.2-9333EA?style=for-the-badge&logo=android&logoColor=white" alt="Latest Release v2.9.2" />
    </a>
    <img src="https://img.shields.io/badge/Android-7.0%2B%20(API%2024)-3B0764?style=for-the-badge&logo=android&logoColor=white" alt="Android 7.0+" />
    <img src="https://img.shields.io/badge/License-Proprietary%20(Closed%20Source)-1E1B4B?style=for-the-badge" alt="Proprietary Closed Source" />
  </p>

  <p>
    <a href="#overview">Overview</a> ·
    <a href="#features">Features</a> ·
    <a href="#screenshots">Screenshots</a> ·
    <a href="#installation">Installation</a> ·
    <a href="#specifications">Specifications</a> ·
    <a href="#changelog">Changelog</a> ·
    <a href="#license">License</a>
  </p>

</div>

> [!NOTE]
> **Closed-Source Distribution:** Sona is proprietary software. Its source code is private and not publicly licensed. This repository serves strictly as the official distribution channel for signed Android APK releases, documentation, and changelogs.

---

## Overview

**Sona** is an independent, closed-source Android music player inspired by **[Nuclear](https://github.com/nukeop/nuclear)**, engineered from the ground up with its own mobile-first architecture, visual identity, and dual-deck Media3 ExoPlayer audio pipeline. It brings multi-source streaming, real-time word-synced lyrics, modular plugins, and hardware-backed credential storage into a single native package.

## Features

- **Audio Engine & Playback:** Multi-source audio streaming with startup pre-warming, low-latency buffering, dual-deck crossfade and gapless transitions, a 10-band DSP equalizer, and a dedicated Verified Streams directory.
- **Metadata & Analytics:** Search across tracks, albums, and artists with granular filtering, integrated artist profiles (verified status, monthly listeners, biography), local listening statistics, and a 6-slide Year in Review summary.
- **Extensibility & Interface:** Modular Sona Plugins architecture (including support for custom JSON plugins), rule-based SMART playlists, static/animated/image/GIF theming, and interface localization in 5 languages (`EN`, `ID`, `JA`, `KO`, `ES`).
- **Privacy & Security:** On-device library storage, offline playlist caching, Android Keystore (`AES-256-GCM`) session encryption excluded from cloud backups, automatic post-login WebView cleanup, HTTPS-only enforcement, and secret-free JSON Backup & Restore.

*Availability of streaming sources, audio bitrates, and third-party metadata depends on network conditions and upstream provider policies.*

## Screenshots

<div align="center">
  <table>
    <tr>
      <td align="center">
        <img src="assets/screenshots/home.png" alt="Sona Home Screen" width="220" />
        <br /><sub><b>Home</b></sub>
      </td>
      <td align="center">
        <img src="assets/screenshots/library.png" alt="Sona Library Screen" width="220" />
        <br /><sub><b>Library</b></sub>
      </td>
      <td align="center">
        <img src="assets/screenshots/player.png" alt="Sona Now Playing Screen" width="220" />
        <br /><sub><b>Now Playing</b></sub>
      </td>
    </tr>
  </table>
</div>

## Installation

Official builds are distributed exclusively via the **[GitHub Releases](https://github.com/Kennnnnn566/Sona/releases/latest)** page.

1. Navigate to the **[latest release](https://github.com/Kennnnnn566/Sona/releases/latest)** (`v2.9.2`) and download the attached `.apk` package.
2. Open the downloaded APK file on your Android device.
3. Grant permission to install packages from your browser or file manager if prompted by Android.
4. Complete the installation and launch **Sona**.

> [!WARNING]
> Only install APK packages obtained directly from this repository. Android displays a standard system notice when installing applications distributed outside the Google Play Store.

## Specifications

| Component | Specification |
| :--- | :--- |
| **Framework** | Flutter |
| **Audio Pipeline** | Android Media3 ExoPlayer (Dual-Deck + 10-Band DSP) |
| **Minimum OS** | Android 7.0 (API Level 24) |
| **Supported ABIs** | `arm64-v8a`, `armeabi-v7a`, `x86_64` |
| **Bundled Typography** | Inter, JetBrains Mono |
| **Distribution Format** | Android APK |
| **License Model** | Proprietary / Closed Source (Freeware) |

## Changelog

### v2.9.2

#### Added
- Adaptive Android application icon.
- Direct Google authentication with automatic YouTube audio session binding.
- Post-authentication welcome notice (`Made by Kennnnnn566`).
- Listening activity logs, aggregate listening statistics, and SMART playlists.
- Album search and advanced search filtering.
- Profile navigation drawer with display name/avatar editing and quick access to Stats, Year in Review, Plugins, and Settings.
- Expanded Sona Plugins catalog: Max Audio Quality, OmniSource, Bandcamp, KHInsider, `lrc.red` word sync, Mini Lyrics Ticker, ListenBrainz Charts, Deezer Charts, TXT Queue Importer, and custom JSON plugin support.
- Dedicated **Verified Streams** menu decoupled from Audio Source configuration.
- **About the Artist** panel inside Now Playing (artist image, verification badge, monthly listener count, and biography).
- Android Auto Backup support alongside manual JSON **Backup & Restore** for preserving preferences across reinstalls.
- Security hardening: Android Keystore `AES-256-GCM` credential vault excluded from backups, automatic post-login WebView cleanup, HTTPS-only guards, and log redaction.

#### Changed
- Rebuilt **Now Playing** into a continuous scrollable view displaying **About the Artist** followed directly by inline word-synced **Lyrics** (removed manual lyrics toggle, provider tag, and sync delay controls).
- Reduced playback startup latency via startup pre-warming, deduplicated chunk pipelining, skipped repeat probes, and tuned ExoPlayer buffer thresholds.
- Redesigned **Year in Review** as a 6-slide presentation featuring rankings, monthly and 24-hour listening charts, streak metrics, and an exportable summary.
- Redesigned **Artist Profile** views with top tracks, monthly listeners, verification badges, discography, and biographies.
- Updated the 6-step **App Tour** to reflect the current navigation layout.
- Replaced the static `Sona` Home header with the authenticated user's display name and removed the top-right `YT-AUDIO` indicator.
- Standardized Library `SMART` tab casing and unified plugin branding under `Sona`.

#### Fixed
- Playback terminating unexpectedly when navigating home via the Android Back button.
- Media player interface freezing or becoming unresponsive following in-place application updates.
- Error Code 7 (`errno = 7` DNS timeout and invalidated DSP sessions) occurring during extended playback sessions.
- Lyrics frame drops when running animated or custom GIF themes.
- LRCLIB client falling back to unsynced plain text instead of time-synced lyrics.
- Mood Shortcuts plugin failing to respect the active application locale.
- Max Audio Quality plugin not upgrading stream bitrate as configured.
- App Tour tab
