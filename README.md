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
• Added: Listen Together rooms: several phones play the same song in step, with emoji reactions and votes for the next song.  
• Added: Shared playlists by link or QR code. Invited friends can add and remove songs, and the playlist shows who added what.  
• Added: Blend: one playlist built from what you and your friends play most.  
• Added: Discord Rich Presence with the current song and cover.  
• Added: Google Cast: play on a TV or speaker on the same Wi-Fi.  
• Added: Karaoke mode that removes the vocals on the phone itself.  
• Added: Music alarms: a song or a playlist, on chosen days, with their own volume, slow rise, snooze, and screen background. They can be set to stop only after a sum or a shake.  
• Added: Latin-letter readings for Japanese and Korean lyrics, and translated lyrics.  
• Added: Landscape player, visualizer, and a double tap on the cover to jump 10 seconds.  
• Added: Ambient sounds under the music: rain, waves, fire, and café.  
• Added: Crossfeed for headphones, a headphone volume limit, and a reminder to rest your ears.  
• Added: Saved profile per headphone or speaker, with equalizer, volume, and optional play at every connection.  
• Added: Sona pauses when a headset is lost, and plays on when one is back within ten minutes or when another app is done.  
• Added: Bookmarks inside songs, saved queues, shuffle rules by artist and playlist, and song credits.  
• Added: Sleep timer that fades out, stop after the current song, and shake for the next song.  
• Added: Playlist folders, merging, an archive, and an undo for deleted songs, playlists, and queues.  
• Added: Multi-select to add, move, queue, download, or remove several songs at once.  
• Added: Search by a line of lyrics or by voice, with tolerance for typos.  
• Added: Time capsules: playlists that stay closed until a date you pick.  
• Added: Fingerprint or screen lock for single playlists.  
• Added: CSV export for playlists.  
• Added: Blocked artists, kept out of autoplay, Smart Shuffle, and recommendations.  
• Added: Tour dates per artist, with reminders and calendar entries, and notifications for new releases.  
• Added: Offline mode, download rules, a storage page with a size limit, and a Data Saver switch.  
• Added: Private session: nothing you play or search is remembered.  
• Added: Move to another phone over Wi-Fi with a QR code.  
• Added: Home screen widgets for the player and for playlists, with their own look.  
• Added: Quick Settings button that starts a playlist.  
• Added: Android Auto support.  
• Added: App icon in six colors. The logo in the notification follows it.  
• Added: The logo turns in the color of the app icon when Sona opens. It is skipped when animations are turned off on the phone.  
• Added: A Google login keeps its own playlists, stats, and settings, apart from guest mode. The login asks for the Google Drive permission, and from then on Sona saves every change there by itself, so they come back on a new phone.  
• Added: Swipe a song to the right to put it in the queue, on playlist, album, and artist pages. Every change to the queue can be undone.  
• Added: Search in Settings. It finds single settings and plugins, and opens the page at the right place.  
• Added: Share a single song from its menu, with a link that opens it in Sona.  
• Added: A handle to drag through long playlists, and a sort order that each playlist remembers.  
• Added: Updates inside the app: Sona finds a new version, shows what changed, checks the download, and opens Android's installer.  
• Added: 20 new plugins, among them No Altered Versions, Originals Only, Clean Mode, Skip Non-Music, Learns From Skips, Playlist Schedule, Night Mode, Battery Guard, Nightly Sleep Timer, Quality per Network, and Weak Signal Mode.

**Rework:**  
• Changed: Redesigned **Home**, **Search**, **Library**, and playlist pages. Swipe left or right to move between the three tabs.  
• Changed: The queue opens at the playing song and shows how many songs and how much time are left.  
• Changed: One Google login connects YouTube and Google Drive. The separate YouTube session and the field for cookies are gone.  
• Changed: In Settings the whole row is the switch, with larger text and larger targets.  
• Changed: A second tap on the open tab goes back to the top. In Search it opens the keyboard.  
• Changed: With TalkBack every button has a name, and the seek bar can be moved.  
• Changed: Redesigned **artist pages**: Play, Follow, Artist Radio, and Block show clearly when they are on.  
• Changed: Reworked every built-in theme with calmer colors and readable contrast, and added six drawn anime scenes, each moving or still.  
• Changed: Playlist imports from a link or a file now run in the background, with progress in a notification and a cancel button.  
• Changed: Rewrote the **App Guide** as nine steps that point at the real controls.  
• Changed: Songs are matched against title, artist, length, and version before they play, and the artist's own upload comes first.  
• Changed: A new audio quality applies to the current song at once. Data Saver locks the quality while it is on.  
• Changed: The playing song is loaded ahead into memory, so playback continues through short connection drops.  
• Changed: Lyrics and themes redraw only when something changes, and large images are decoded at the size they are shown.  
• Changed: Renamed the `SMART` tab to `Smart`.  
• Changed: Removed the ListenBrainz Charts plugin.

**Fixed:**  
• Fixed: A song liked while data from another phone came in could get lost, and music that played made the Google Drive save start over  
• Fixed: Seeking in some streams restarted the song from the beginning.  
• Fixed: The wrong version of a song played, such as a solo release instead of the collaboration.  
• Fixed: Covers went missing after importing a playlist.  
• Fixed: Lyrics ran ahead of or behind the audio.  
• Fixed: Repeat One stopped when Sona was in the background without a connection.  
• Fixed: Playback did not recover after the network came back.  
• Fixed: Songs stopped without a connection when another app had played for more than ten minutes before, or when music started by itself in the background.  
• Fixed: The notification showed no usable Play button while another app paused Sona.  
• Fixed: On Android 12 and older the player in the notification panel had no buttons at all.  
• Fixed: The playlist widget showed the Sona logo for playlists that came from a file, a link, or another phone.  
• Fixed: The Sona logo was missing from the notification.  
• Fixed: On Android 15, music that a headset started in the background kept playing over videos and games.  
• Fixed: A video that started, or a headset that went away, just when one song ended did not stop the next song.  
• Fixed: After the last song the phone stayed awake, and the notification still said that music plays.  
• Fixed: On Android 7 the music did not go on after a video, and a headset that connected started it over the video.  
• Fixed: FLAC songs played without sound on phones with Android 8.0 or older that cannot decode FLAC. A song that the phone cannot decode is now skipped with a message.  
• Fixed: The QR scanner for moving to a new phone never opened, and Sona blamed Google Play for it.  
• Fixed: A headset that was already unplugged again could still start the music or set its volume on the phone speaker.  
• Fixed: A pause right after play was forgotten when Android was slow to hand over the sound.  
• Fixed: At the largest text size the player, the sound sheet, and the bottom bar ran out of the screen.  
• Fixed: A song stored on the phone waited for the internet after an interruption.  
• Fixed: On Android 17, music that a headset started in the background played over other apps and ignored the volume of the headphone profile.  
• Fixed: "Play at every connection" did nothing with a Bluetooth headset once Android had frozen or closed Sona.  
• Fixed: Choosing another app icon closed Sona and stopped the music.  
• Fixed: The player widget, the Quick Settings button, and alarms did nothing for a while after Sona was swiped away.  
• Fixed: After Android Auto, a media button, or Bluetooth had started Sona in the background, music played but the screen still showed it as paused.  
• Fixed: A very busy phone could leave a song silent for good while it looked like it was playing.  
• Fixed: Imports from Apple Music lost artists, covers, and letters such as é.  
• Fixed: The TV connected but played nothing.  
• Fixed: Play and Pause buttons of earbuds and cars did the opposite of what they say.  
• Fixed: Bandcamp search and live lyrics from `lrc.red` found nothing.  
• Fixed: Songs from the phone showed an invented bitrate.  
• Fixed: Notification, equalizer, plugin, and Android Auto texts stayed English in other languages.  
• Fixed: Repeat All did nothing with a single song.  
• Fixed: A playlist import stopped when Sona was swiped away.  
• Fixed: Settings backups left out the order of playlists and the lyrics translation setting.  
• Fixed: Downloads were cut off on the last song, or stayed on "downloading".  
• Fixed: Turning shuffle off after a restart did not bring back the original order.  
• Fixed: Fresh installs skipped the login screen when Android restored a backup.  
• Fixed: Text was unreadable on light themes and on selected buttons.  
• Fixed: Swiping Sona away from the recent apps left the player running.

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
