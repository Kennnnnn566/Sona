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
