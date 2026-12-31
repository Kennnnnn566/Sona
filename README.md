<div align="center">

  <img src="assets/banner.png" alt="Sona Banner" width="100%" />

  <h1>SONA</h1>
  <p>A proprietary Android music player built with Flutter and Media3 ExoPlayer.</p>

  <p>
    <a href="https://github.com/Kennnnnn566/Sona/releases/latest">
      <img src="https://img.shields.io/badge/Release-v3.0.0-9333EA?style=for-the-badge&logo=android&logoColor=white" alt="Latest Release v3.0.0" />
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

**Sona** is an independent, closed-source Android music player inspired by **[Nuclear](https://github.com/nukeop/nuclear)**. It has its own interface and its own audio pipeline: two Media3 ExoPlayer decks that hand over to each other for crossfade and gapless playback. It plays music from several sources, shows lyrics word by word, works offline, and lets you listen in step with friends.

## Features

- **Playback:** Several audio sources with song matching, crossfade, gapless playback, a 10-band equalizer, crossfeed, karaoke with on-device vocal removal, ambient sounds, and Google Cast.
- **Lyrics:** Word-by-word lyrics inside the player, Latin-letter readings for Japanese and Korean, and translations.
- **Library:** Folders, Smart playlists, multi-select with undo, search by lyrics or voice, and import from Spotify, Deezer, Apple Music, YouTube Music, CSV, or M3U in the background.
- **With friends:** Listen Together rooms with reactions and votes, shared playlists that several people can edit, Blend, and Discord Rich Presence.
- **Every day:** Music alarms, sleep timer, home screen widgets, a Quick Settings button, Android Auto, concert dates, and new release notifications.
- **Statistics:** Listening statistics on the phone and a Year in Review you can share.
- **Look:** Static, animated, anime, photo, and GIF themes, six app icon colors, and five languages (`EN`, `ID`, `JA`, `KO`, `ES`).
- **Plugins:** 33 built-in Sona Plugins, plus your own as JSON files.
- **Privacy and security:** Library, history, and statistics stay on the phone. Sessions are encrypted with the Android Keystore (`AES-256-GCM`) and left out of backups. Online services are reached over HTTPS only. Private session, playlist lock, and Backup & Restore without secrets are built in.

*Sources, audio quality, lyrics, and third-party data depend on your connection and on the providers. Listen Together, shared playlists, and Blend send songs and your display name to the Sona share server. Discord Rich Presence shows the current song on your Discord profile.*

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

1. Navigate to the **[latest release](https://github.com/Kennnnnn566/Sona/releases/latest)** (`v3.0.0`) and download the attached `.apk` package.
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

Full list: [CHANGELOG.md](CHANGELOG.md)

### v3.0.0

**Added:**  
• Added: Listen Together rooms, Blend, and shared playlists that several people can edit  
• Added: Discord Rich Presence and Google Cast  
• Added: Karaoke, music alarms, crossfeed, and ambient sounds  
• Added: Lyric readings and translations  
• Added: Playlist folders, multi-select with undo, and playlist lock  
• Added: Search by lyrics or voice  
• Added: Offline mode, Data Saver, and private session  
• Added: Move to another phone with a QR code  
• Added: Home screen widgets, Quick Settings button, and Android Auto  
• Added: Six app icon colors and 20 new plugins

**Rework:**  
• Changed: New Home, Search, Library, playlist, and artist pages  
• Changed: Calmer themes and six anime scenes  
• Changed: New App Guide that points at the real controls  
• Changed: Playlist imports run in the background  
• Changed: Removed the ListenBrainz Charts plugin

**Fixed:**  
• Fixed: Seeking restarted some songs  
• Fixed: Wrong song versions and missing covers  
• Fixed: Lyrics out of time with the audio  
• Fixed: Playback did not recover after a connection drop  
• Fixed: Unreadable text on light themes

### v2.9.2

**Added:**  
• Added: Google sign-in, SMART playlists, and listening statistics  
• Added: Album search, more plugins, and About the Artist  
• Added: Backup & Restore

**Rework:**  
• Changed: Scrollable Now Playing with inline lyrics  
• Changed: Faster playback start  
• Changed: New Year in Review and artist pages

**Fixed:**  
• Fixed: Playback stopped on the Back button  
• Fixed: Player froze after updates  
• Fixed: Error Code 7 in long sessions  
• Fixed: Lyrics stutter on animated themes

## License

Sona is proprietary freeware. You may install and use the official builds. The source code is not public, and no license to copy, change, or redistribute it is granted.

Sona is not affiliated with the services it connects to. Please respect copyright and the terms of the sources you use.

---

<div align="center">
  <sub>Made by Kennnnnn566 · <strong>SONA v3.0.0</strong></sub>
</div>
