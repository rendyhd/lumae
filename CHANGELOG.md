# What's new in Lumae

What changed in each Lumae build and update, and in each Lumae Radio release. Newest first. An update reaches the build it names by itself; a new build comes through the App Store on iPhone and Google Play or GitHub on Android ([how to get Lumae](https://lumaemusic.app/download/)).

This list follows the changes that went into each build and update. A new build reaches you only after the App Store's or Google Play's review, so some changes listed here may not be on your phone yet.

Each build and update is listed from late October 2026. Before that, each month has a short summary of what came into Lumae, back to its first build in April 2026.

## Lumae Music

### December 30, 2026 {#music-2026-12-30}

> Lumae 1.2.1 · Android 1.2.1 (55) on Google Play and GitHub, iPhone 1.2.1 (44) on the App Store and TestFlight

#### New

- **Smart Fade** (by AudioMuse-AI), beside SmoothFade. In Settings → Sound → Fade between songs, pick SmoothFade (songs play whole, Anti-Shuffle order) or Smart Fade (DJ-style beat and key mixes, AudioMuse-AI's order), compare them side by side under What's the difference?, and hear both back to back with **Try it live**. Switch anytime from Now Playing's ⋯ menu → Between songs. SmoothFade stays the default, and albums stay gapless with both. Smart Fade needs AudioMuse-AI 3.8.2 or newer with Neural Fingerprint turned on (and, behind a reverse proxy, its two Smart Fade addresses let through). Party mode is retired in favor of Smart Fade.
- **SmoothFade on speakers**, on Android. Songs fade into each other on Sonos, Marantz (HEOS) and UPnP/DLNA speakers as they do on this phone, on by default. Lumae mixes each fade on this phone and sends it to the speaker; turn it off or retry a speaker that pauses between songs in Settings → Car & speakers → Speakers.
- **Recommend me**, in Library → You. Turn your listening into one of four shareable pictures (Albums first, Six lines, Three sides or Where I'm heading) in Portrait or Wide, change the wording yourself or let AI write it from what is on the picture, and share it when asking for music recommendations.
- **Cover maker and drawn mix covers.** Make custom covers for vibes, collections and playlists from 64 designs with color sliders, shapes, colors from the list's albums and text — or generate an AI picture on request with Gemini or OpenAI. In Settings → Appearance → Home → Mix covers, turn on Automatic covers (off by default) to give Comfort mixes and Suggested vibes matching drawn covers across Home, Instant Play and the car.
- **ListenBrainz.** Scrobble plays to ListenBrainz with your user token (Settings → Servers & accounts → Scrobbling), and turn on **ListenBrainz suggestions** as a third source for Albums to discover with no account or key (Settings → Taste & discovery → Discovery sources).
- **Mistral** is an AI service you can connect, next to OpenAI, Anthropic, Gemini and self-hosted servers.
- **Keep screen on.** Choose Off, While lyrics are shown, While music plays (including while casting, never during Undertone) or Always. Settings → Playback → Keep screen on.
- **Date added rule** in smart playlists: match songs from albums added in the last set of days, or before or after a chosen date.

#### Better

- **Matching Lumae Radio screens**, built for Lumae Radio 0.8.0. The remote shows the station's cover, Less and Favor beside Play, one-tap station switching with Undo, stations described in plain sentences with a draggable daily energy line, and settings that save themselves. Settings → Appearance → Home can hide or move Lumae Radio's line on Home, and Home's remote button opens the remote you used last.
- **Deep Listen** shows the playing song's stars under the progress bar and the album's queue at the foot, at the same size as Now Playing.
- **Play on**, tidied up: discovered speakers, Chromecast, favorites that stay put while scanning and This phone, one line per speaker, pulled down from anywhere to close.
- **Faster on very large libraries.** Edge profiles are verified in native code, similarity search runs on a memory-mapped native vector store, and Android's background sync tracks the daily data-sync allowance so long syncs pause cleanly instead of being stopped by the system.
- **Artist pages** open on Your top tracks when your music server has no popular tracks for an artist.
- **Demo Mode works in Android Auto and CarPlay**, so anyone trying Lumae without a server can browse and play in the car too.
- **Keep playing when Lumae Analysis is away.** An already-synced phone verifies a sample of tracks directly against your music server so playback, plays and ratings keep working while Lumae Analysis is unreachable or blocked by a proxy.
- **Sync now** checks the server again right away when tapped a second time, and when Navidrome is updated, Lumae explains that its version check is running and retries on its own.

#### Fixed

- **Beyond your shelf** leaves out deluxe, remastered and other alternate editions of albums already on your shelf.
- On iPhone, Tailscale HTTP addresses work without being blocked by App Transport Security, and blocked plain-HTTP addresses explain why they couldn't connect.
- On Android, cover image logs no longer write server sign-in parameters to system logs, and the lock screen and notification keep showing covers while casting to Sonos, Marantz (HEOS) and UPnP/DLNA speakers.
- Updating to Navidrome 0.66.0 no longer treats AAC and WMA tracks whose reported bit depth changed to 0 as changed files, and songs previously held back by that check recover on sync.
- Denying Android's notification permission no longer repeats the prompt on every sync or interrupts the server check.
- Home's greeting stays whole on one line, and vibe and mix names read genre tags from Lumae Analysis too.
- Demo Mode's bundled songs play reliably through SmoothFade on Android Auto and on this phone.

### December 24, 2026 {#music-2026-12-24}

> Updates on December 20 and 24 for Android 1.1.0 (52) and 1.0.0 (50) and iPhone 1.1.0 (41) and 1.0.0 (40)

#### Fixed

- The Discover tab always gets back to the Discover page, and phones stuck on Albums to discover recover at the next launch.
- Returning playback from a speaker to this phone waits for the music server check, falls back to downloads when offline, and no longer leaves a stuck loading spinner or paused handoff.

### December 20, 2026 {#music-2026-12-20}

> Lumae 1.1.0 · iPhone 1.1.0 (41) on the App Store and TestFlight, Android 1.1.0 (52) on GitHub (and an update for 1.0.0 builds)

#### New

- **You, a new page in Library.** See your week, month, year or all time at a glance: listening time, plays, albums start to finish, top artists and albums, and an hourly sound grid. Open **Play history** for the whole searchable log grouped into sessions (with ListenBrainz JSON export and import), **Rhythm** for your calendar and listening hours, **Your sound** for how your taste shifted through the year, and **Recaps** for monthly and yearly stories you can share — plus **On this day** in Memory Lane and **Your history with this** on album pages and song menus. The Listener Card now lives at the top of You → All time.
- **A second server address**, for home and away. Give your music server and AudioMuse-AI a second address beside the main one, and Lumae picks whichever answers. Settings → Servers & accounts → Second address.
- **Home changes through the day.** Keep one layout all day or choose different sections for morning, afternoon, evening and night, including an Undertone preset per part of the day. Settings → Appearance → Home.
- **Artists in collections.** Add whole artists to a collection alongside albums, songs and playlists; artist items sync through Lumae Analysis.
- **On-device AI.** On supported Android phones (Gemini Nano) and iPhones on iOS 26 or newer (Apple Foundation Models), small tasks such as The Pulse's headline, Home mix titles, Mood Compass and You's listening summaries can run right on this phone without sending anything out. Settings → Taste & discovery → AI Discovery. Needs Android 52 or iPhone 41.
- **Cast Undertone sessions** to Sonos, Chromecast, Marantz (HEOS) and UPnP/DLNA speakers, still off the record.

#### Better

- **Smart playlists, rebuilt.** Build playlists from rules in plain words with live matching, Start from an idea, play count and played-lately rules, and sorting by play count, rating, last played, year, tempo, energy and more. Track weights and rating weighting moved to Sonic Extend, where they work for regular playlists, smart playlists and collections too.
- **Library, redesigned.** Filter and sort Albums, Artists and Ratings from one Filter sheet, swipe sideways between Library pages, choose which pages show and in what order in Settings → Appearance → Library pages, and tap the Library tab again to jump back to the top. The top-right gear opens Settings directly, Undertone becomes a page of Library (with drag-to-arrange categories and presets, rule filters and a shorter setup), and Artists adds Surprise me.
- **Now Playing.** Tap a synced lyric line to jump straight to it, tap the cover to open lyrics, and tap credited artist or album names to open their pages (including in Deep Listen). Header buttons are larger.
- **Navidrome sees what Lumae plays** live through OpenSubsonic playback reporting while Send plays to my music server is on (off during Stealth).
- **Larger libraries run lighter and faster.** Libraries over 50,000 tracks switch SmoothFade edge profiles to an on-demand cache, setup checks free storage first, and background sync pauses competing work so syncs finish cleanly.
- **Two-star songs** rank lower in vibes, Obsession and Mood Compass too, and Undertone leaves out one-star songs.
- **Sync status** explains background server work and skipped tracks more clearly, and adds **Clear artwork cache**. **About & help** links to lumaemusic.app and What's new.

#### Fixed

- Scrubbing the progress bar no longer snaps back to the old position when you let go.
- Songs in formats this phone's player can't decode directly fall back to MP3 320 instead of failing the queue.
- On iPhone, repaired Jellyfin MP3 header timing and pause/resume clock recovery, and downloads now survive an update restart without closing Lumae (needs build 41).
- On Android, tapping a Chromecast notification opens Lumae's player, background lyrics fetching no longer stalls Android Auto, and switching between network speakers no longer hits a foreground-service crash.
- Play next puts songs right after the playing track while casting to a speaker, instead of at the end of the queue.
- Quick starts in Vibe no longer stall or skip through tracks on a cold open, and collection and playlist shuffle follow Instant Play's anti-shuffle ordering.
- Navidrome placeholder covers and artist portraits are no longer saved into the artwork cache, and Comfort mixes keep their own provenance separate from other accounts.

### December 8, 2026 {#music-2026-12-08}

> Updates for Android 1.0.0 (47) and (50) and iPhone 1.0.0 (40)

#### Better

- **On iPhone, swipe down to close Now Playing.** The player follows your finger and shows the screen you came from underneath.

#### Fixed

- A second account on the same music server no longer gets Comfort mixes, taste and automatic picks built on the first account's stars. Lumae forgets the ratings AudioMuse-AI once passed on from the account it signs in with; your own ratings stay.

### December 4, 2026 {#music-2026-12-04}

> Updates on December 3 and 4 for Android 1.0.0 (47) and (50) and iPhone 1.0.0 (40)

#### New

- **Queues in Play history.** Next to Tracks, a Queues tab keeps the last 50 queues you played. Pick one up where you left off or from any song in it, play it from the start, save it as a playlist, or remove it. Home's Recently played shows five songs, with Play history a tap away.

#### Better

- **The progress bar waits for the music.** When a song is loading or its clock stops, the bar no longer runs ahead of what you hear. Its unplayed part takes the color of the theme.

#### Fixed

- Now Playing's sharp cover fades in over the small one without a flash.
- On iPhone, Restart now waits while downloads run, and Lumae says it will restart when they finish. Restarting in the middle of a download batch could close Lumae.
- On iPhone and Android 47, the Sonos fixes from Android 50 below.

### December 2, 2026 {#music-2026-12-02}

> Android 1.0.0 (50) on Google Play

**Lumae 1.0.0 is out of beta.** Android 1.0.0 (50) became the first build on Lumae's public page on Google Play, and iPhone 1.0.0 (40), from November 29 below, the first on the App Store ([get Lumae](https://lumaemusic.app/download/)).

#### Fixed

- On Sonos, a queue of one song no longer skips at the start, and a song you search for while casting starts sooner.
- On Android, the heart on the lock screen and in the notification shows the playing song's rating while you play to a speaker on your network.

### November 29, 2026 {#music-2026-11-29}

> Android 1.0.0 (47) on Google Play, iPhone 1.0.0 (40) on TestFlight

This build also brings the November 26 updates below.

#### New

- **Fade length.** A slider in Settings → Sound, under SmoothFade, makes every fade shorter or longer. The middle is the fade Lumae chooses, as before. Party mode keeps its own lengths.
- **Save queue as playlist**, in Now Playing's ⋯ menu: the whole queue in order, as a new playlist or at the end of one you have.
- **On iPhone, Lumae follows the phone's dark or light mode.** Settings → Appearance → Theme offers System, and alerts, the keyboard and pickers match the theme. A theme you chose is kept.

#### Better

- **Fewer loud endings into a quiet start.** Every queue Lumae orders, from a song you start to a vibe, a shuffle or the song after an album, steers away from following a song that ends at full level with one that opens far quieter. Lumae measures your library in the background once, then each week.
- **Lumae's mark** is the icon of Android's notifications and widgets, and stands in for a missing cover on the player.
- **Now Playing's cover sharpens** to full resolution once it loads, and Now Playing rises gently on Android.
- **Speakers.** Favorite UPnP/DLNA speakers are found as Lumae opens, and one that moved to a new address connects when you tap it.
- **AI services.** Gemini says why it refused a key, and a pasted key is cleaned of spaces and quotes. Show the key to check it.
- **On Android, Lumae follows the phone's dark or light mode** until you choose a theme.

#### Fixed

- Chromecast keeps playing past the end of its queue, also with the phone locked.
- Changing what's up next while casting no longer interrupts the song that plays.
- Resuming a queue while a speaker is connected plays it on the speaker.
- An AI DJ set with no end keeps going, and a set that lands hands over to Keep playing without losing its first songs.
- An Undertone session no longer shows up under Pick up where you left off.
- The queue reaches the bottom of the screen.

### November 26, 2026 {#music-2026-11-26}

> Updates on November 25 and 26 for Android 1.0.0 (46) and iPhone 1.0.0 (39)

#### Fixed

- Importing a long Koito listening history no longer ends Lumae. If an import ever does, setup finishes without it and says how to import from Settings.
- The Lumae Radio remote no longer shows a song that has ended as playing: it says "Checking what's playing…" until the radio answers. A radio job that waits says which job it waits for.

### November 23, 2026 {#music-2026-11-23}

> Android 1.0.0 (46) on Google Play, iPhone 1.0.0 (39) on TestFlight

#### New

- **Exclude from Keep playing.** A list of songs Lumae never picks on its own: not for The Pulse, vibes, mixes or Keep playing. They still play when you choose them. Build the list with the rules of a smart playlist, with a preview of what it excludes, or use Exclude from Keep playing in a song's menu. Syncs between phones with Lumae Analysis. Settings → Libraries → Exclude from Keep playing.

#### Better

- **Vibes leave out one-star songs**, as Keep playing already did.
- **Smart downloads leave out excluded songs.** One already on this phone stays.

#### Fixed

- A song's stars no longer stay on the next song, where a tap could change the wrong song's rating.
- In CarPlay, the heart shows the playing song's own rating. It could stay filled for every song that followed, and a tap then saved the opposite.
- An Undertone session keeps adding tracks with the screen off. It could end when its queue ran out.
- On Android 16 and later, a backup of the phone no longer ends Lumae while it plays. It did about every fourth night, which stopped sleep sounds.
- On Android, pressing Play on a headset or in a car with nothing to resume no longer crashes Lumae in the background.

### November 20, 2026 {#music-2026-11-20}

> Android 1.0.0 (45) on Google Play, iPhone 1.0.0 (37) and (38) on TestFlight

iPhone 38 followed the same day: the same app, built with Apple's newer developer tools.

#### Better

- **The Pulse changes from day to day.** It draws its 20 songs from the 600 that fit best, at most two per artist. Before, it took the nearest 20, which were nearly the same every day.
- **A Pulse song rests after you hear it.** Played or skipped, it stays off the card for 14 days and comes back gradually over about a month. A small library, or only your downloads while offline, shortens the rest.
- **The Pulse takes turns between the sides of your taste**, so one side no longer leads every card.

#### Fixed

- Home tiles and the offline Pulse keep their covers.
- Setup's history step says that Navidrome 0.64 or later tells Lumae when each play happened.

### November 19, 2026 {#music-2026-11-19}

> Android 1.0.0 (44) on Google Play, iPhone 1.0.0 (35) on TestFlight

On iPhone, this build also brings everything in Android's November 15 build below.

#### New

- **Side-by-side layout on foldables.** On Android, an unfolded screen shows Now Playing docked beside the app, and pop-ups stay on the side they were opened from. A short window, such as a flip phone's cover screen, puts the cover beside the song's details.
- **Gemini** is an AI service you can connect, next to Anthropic and OpenAI.

#### Better

- **Offline is a mark on the player**, not a banner over every screen. With no network, Lumae says once that only downloads will play. An unreachable music server keeps its banner, which you can now close.
- **Home.** Search is a field, and Quick Vibe is a row with three slots for the songs you pick.
- **One version of a song.** A queue Lumae builds plays a song once across its studio and live versions, and counts a band once across its credits.
- **Auto quality follows the connection.** When a Wi-Fi network can't carry the original, Auto streams Opus 192 (MP3 192 on iPhone) for 30 minutes. Lossless, downloads and speakers are left alone.

#### Fixed

- Scrubbing in a transcoded song goes where you drop it. It could play the song from its beginning while the clock showed the new position.
- On iPhone, a streamed song no longer drops to near silence with a crawling clock.
- On Android, a song on a slow connection stops to load and plays on. It used to stop for good after about 20 seconds.
- On Android, a batch of downloads shows one notification, not a row of blank ones.
- Music you start from your library replaces an Undertone session; it no longer plays inside Undertone's player.

### November 15, 2026 {#music-2026-11-15}

> Android 1.0.0 (43) on Google Play

On Android, this build also brings everything in the iPhone's November 14 build below. iPhone got the changes here with 1.0.0 (35).

#### New

- **Artists in a Palette.** Add an artist to a Palette and it brings every song the artist is credited on. The Add an item sheet searches as Search does.
- **Save a Wander as a playlist.** Wander gains Save as playlist beside Play, matching Sonic Bridge.
- **Play at 44.1 kHz**, on Android. For music players such as the HiBy R4 that go silent for a moment before every song change. Settings → Sound → Compatibility.

#### Better

- **The Vibe player shows its queue**: how many tracks it holds and how many are to go, their real playing time, and the next four songs.
- **Play from any track.** In a Vibe builder's list, tap a track to play from there, or touch and hold it for its menu.
- **Builders remember for 15 minutes.** Leave Mood Compass, DNA Vibe, Palette Builder, the Sonic Fingerprint, Vibe Alchemy, Wander, Sonic Bridge or Memory Lane and come back to what you were building, songs included. The Vibe builders, Wander and Sonic Bridge have Reset.
- **One track count and time on every list**, from the songs' real lengths.
- **Palette items show their covers and names.**
- **An Undertone preset's editor shows what it plays**, with Keep offline near the top.

#### Fixed

- Moving a slider in the Vibe player keeps every song of the vibe. It could leave 4 of 20.
- A queue that came up short says so and offers Try again.
- On Android, Settings pages lift above the keyboard.
- On Android 15 and older, music downloaded to an SD card keeps its files, and files lost before download again.
- On Android, Parametric EQ keeps its filters and preamp when the sound moves to another output.

### November 14, 2026 {#music-2026-11-14}

> iPhone 1.0.0 (33) on TestFlight

Android got these with 1.0.0 (43).

#### New

- **Navidrome play history, with dates.** With Navidrome 0.64 or later, Lumae reads when each play happened, at setup and on every sync, so plays from other apps show in Play history. Settings → Servers & accounts → Scrobbling → Keep syncing plays from my music server.

#### Better

- **A Comfort mix plays one version of a song**, not the studio take and the live one in a row.
- **An Undertone session comes back.** If the phone ended Lumae while a session played, the session plays again when you open Lumae, if it was playing within the last 6 hours and its timer hasn't run out.
- **Lumae uses less memory** with the screen off.

#### Fixed

- Pause during a stalled stream stays paused.
- A failed answer from your music server is never taken for an empty one: libraries, ratings and play history stay as they were.
- Chromecast plays are counted with the phone locked.
- Downloads left over from a closed Lumae no longer hold up new ones.

### November 11, 2026 {#music-2026-11-11}

> Android 1.0.0 (39) on Google Play, and updates on November 11 and 12 for Android 1.0.0 (38) and (39) and iPhone 1.0.0 (32)

#### New

- **Keep offline in Undertone.** Albums, groups and presets have Keep offline. Downloaded tracks play from this phone when you're online too, so a night of sleep sounds doesn't stream for hours.

#### Better

- **Setup is shorter.** Listening history is one choice, the AI step connects one service, and setup ends on one screen that shows the first sync. The tour is optional.
- **Downloads and the mirror pick up again** after the connection drops for a moment, in the background too.
- **Anthropic starts with Claude Haiku 5.5** when you choose it as your AI service. A model you already chose is kept.

#### Fixed

- On Android, Undertone no longer stops overnight when Android clears Lumae from the recent apps by itself. Needs build 39.
- With no AI service set up, the AI DJ points to Settings → Taste & discovery → AI Discovery.

### November 10, 2026 {#music-2026-11-10}

> Update for Android 1.0.0 (38) and iPhone 1.0.0 (32)

#### New

- **AI DJ.** In Discuss with AI, switch from Quick picks to AI DJ and talk about the moment: who's there, how it should feel, what to leave out. The DJ asks a question or two, proposes a mix from your library, and plays it as a live set you can keep steering from the queue. Needs your own AI service.

#### Better

- **Undertone plays as one session.** One player for a session, with its loop, details and stars. Stars sync with Undertone's music server, track rows show the album and tags, and the library is a tap away.
- **A song you start stays in charge.** The songs queued after a song you start stay closer to it.
- **Undertone's filter** hides choices that would find nothing, and categories with the same name fold into one.
- **A repeating track keeps playing** in Undertone, and a preset you tap after its session ended starts again.

#### Fixed

- In the car, a song your music server won't stream plays from downloads when it's kept offline.
- Moving Undertone's library never deletes the details you added.

### November 7, 2026 {#music-2026-11-07}

> Android 1.0.0 (38) on Google Play, iPhone 1.0.0 (32) on TestFlight

On Android, this build also brings everything in the iPhone's October 27 build and the November 3 updates below, plus choosing how far the volume buttons move a speaker in Settings → Car & speakers → Speakers.

#### New

- **Undertone.** Focus, study and sleep music, kept apart from your library: pick an album, folder or track and it plays on repeat, with presets in categories, a timer and an alarm. The alarm needs Android's alarm permission, or iOS 26 or later on iPhone. Undertone is always off the record.
- **Home-screen widgets.** The Lumae Radio widget on Android and iPhone (iOS 17 or later), and a Now playing widget for Lumae itself on Android.
- **Search the words.** Find a track by a line you remember, and start it at that line when its lyrics are synced. When AudioMuse-AI has analyzed lyrics, Search also finds songs about what you type, and Mood Compass and Discuss with AI use it too.
- **UPnP/DLNA speakers** on Android, next to Sonos and Marantz: TVs, streamers, receivers, Kodi. Mark speakers as favorites or hide them.
- **Ease loud starts.** When a quiet ending runs into a much louder opening, the next song comes in lower and rises to its level after the fade. Settings → Sound.

#### Better

- **Wander (formerly Drift in Discover), reworked.** Renamed from Drift in Discover (Vibe Drift keeps its name), with Range and length choices, one song per artist, a reason per step, continuing outward from the last song, and Wander from here in a song's menu.
- **Sonic Bridge, reworked.** Choose its length, route shape and stops, swap or pin a stop, follow the energy skyline, open Bridge from here in a song's menu, and save the path as a playlist or a journey.
- **Rabbit Hole, reworked.** Deals six choices as covers in lanes for direction, mood and era, and lets you go back to an earlier track.
- **Playlists sync by themselves** whenever Lumae syncs, sets up or opens.
- **Sound words in Mood Compass and Discuss with AI.** Ask for instruments or vocal styles when AudioMuse-AI has sound analysis.
- **Offline means downloaded.** With Offline mode on, lists, search, suggestions and the Vibe tools show only songs on this phone.
- **Downloads** stop before this phone's storage fills, every downloaded album keeps its cover, and changing mirror quality swaps files without a gap.
- **Home has a speaker button**, so you can choose a speaker before choosing music.
- **Sonic DNA and the Sonic Fingerprint** draw a radar and a chart that follow the sliders.
- **Quick Vibe** opens as a sheet, and every sheet closes with a swipe down.
- **On Android**, tapping the media notification opens the player.

#### Fixed

- Coming back to Lumae re-checks the connection instead of staying stuck offline after being in the background.
- A resumed queue keeps getting songs, for whatever it was playing.
- A Back by accident keeps what you were building: tool pages, radio stations and Undertone presets.
- A cover changed on your music server replaces the one Lumae saved.
- While casting to a UPnP/DLNA speaker, Next moves one track and the screen stays lit.
- The radio remote's clock no longer jumps back.
- Android Auto no longer shows an error when a second tap replaces the first.

### November 3, 2026 {#music-2026-11-03}

> Updates on October 28, October 29 and November 3 for iPhone 1.0.0 (30)

Android got these with 1.0.0 (38).

#### Better

- **Jellyfin sees what Lumae plays.** Live playback progress and stops reach Jellyfin while Send plays to my music server is on (off during Stealth), so its dashboard, activity log and scrobbling plugins follow along.

#### Fixed

- Jellyfin analysis coverage no longer gets stuck when a song's length differs by a millisecond, and setup downloads loudness with the other streams.
- Typing in Quick Vibe's search keeps every letter, and Parametric EQ and output gain keep numbers as you type them.
- The Vibe tab always gets back to the Vibe hub.
- Removed the light line between an Album Shelf cover and its reflection in the light theme.

### October 27, 2026 {#music-2026-10-27}

> iPhone 1.0.0 (30) on TestFlight, and an update the same day

Android got these with 1.0.0 (38).

#### New

- **Journeys.** Put albums in an order and play them chapter by chapter. Grow a journey with new releases, keep the next chapter offline, and pick it up with Continue journey in the car. Journeys sync between phones with Lumae Analysis 1.9.0 or newer.
- **Play lists and tune sound on Lumae Radio.** Play an album, playlist or collection on the radio from its sheet, and tune the radio's Parametric EQ and Room tuning from the remote.

#### Better

- **Lyrics on Now Playing, redesigned.** Lyrics take the body of the player, with the cover shrunk into a header row.
- **Volume leveling, rebuilt.** Choose Quiet, Normal or Loud in Settings → Sound, with album gain over whole albums. Lumae reads loudness from Lumae Analysis, ReplayGain tags or Jellyfin. Casting says it isn't leveled.
- **Fades avoid two singers at once** when lyrics are synced.
- **Comfort and Momentum mixes** order songs by tempo and key.
- **Every replay sounds different.** A single, album or vibe continues differently each time, and songs heard in the last four hours rank lower everywhere.
- **Stop casting from the speaker notification**, and an idle cast ends itself.
- **Sync status** opens with the health of your servers and the last sync.

#### Fixed

- Plays heard with the screen locked reach your music server.
- A song whose clock freezes while playing recovers by itself on iPhone.
- AirPlay plays the music, never a video of it.
- The Album Shelf and Artist Shelf open with their art drawn.

### October 2026 {#music-2026-10}

> Summary of October 1 to 26. The public beta opened this month, on TestFlight and Google Play.

- **The public beta.** Anyone can join from [lumaemusic.app/beta](https://lumaemusic.app/beta/), and lumaemusic.app went live.
- **Jellyfin.** Lumae plays from Jellyfin 12.0 or later, as well as Navidrome. Needs Lumae Analysis 1.6.0.
- **Visual refresh, light theme and redesigned Settings.** A light theme beside the dark one, updated typography across every screen, and Settings reorganized into quick tiles and eight pages. Settings → Appearance.
- **Lumae Radio from the phone.** Find a radio on your network, claim it, and control it from the remote.
- **Search by Recording.** Record a short clip of a song playing nearby to find it in your library.
- **Synced vibes and custom covers.** Saved Vibes sync between phones, and vibes, playlists and collections can wear a chosen cover or a photo of your own, which also sync.
- **Two-way rating sync with Navidrome**, keeping hearts and star ratings in step across phones and your server.
- **Lumae picks up where you left off.** The last queue comes back after Lumae closes, and Play on a car or headset resumes it.
- **Instant Play** (originally Quick Launch) for what you play most, and a **Home layout** you choose in Settings → Appearance.
- **Featherweight**, a lighter Album Shelf, and **Beyond your shelf**: albums you own but haven't put on your shelf, eight at a time.
- **Buffer ahead** downloads the next songs whole, so a weak connection doesn't stop the music.
- **Party mode** (Settings → Sound): songs follow each other like a DJ set, the next one rising under the end of the last.
- **Faster library switching**, filtering the loaded library in place without discarding downloads or rebuilding caches.
- **In the car**: search answers in groups in Android Auto, CarPlay's Library jumps from A to Z, and both cars have a queue button.

### September 2026 {#music-2026-09}

> Summary of the month, before the public beta.

- **The Album Shelf and Artist Shelf.** Library opens on your albums as a cover flow, with their stars, year and type.
- **CarPlay**, with the same Home, Library and vibes as Android Auto.
- **A player pill** in the tab bar replaces the mini-player, and album pages were redesigned.
- **Comfort mixes**, grouped by how you listen, alongside **Suggested vibes** and **Albums to discover**.
- **Rabbit Hole, rebuilt** as a playlist builder: walk from song to song and build a playlist as you go.
- **Foldables.** Now Playing fits a folded or unfolded screen.
- **Fades shaped by each song's own ending and intro**, measured by Lumae Analysis, and Android plays CD rips and hi-res files at their own sample rate instead of 48 kHz.
- **Downloads keep going in the background** on Android, behind a progress notification.
- **Self-hosted AI**: connect a model you run yourself through an OpenAI-compatible server.
- **Every play is kept**, no longer only the last 90 days, and older plays come back from Koito.

### August 2026 {#music-2026-08}

> Summary of the month, before the public beta.

- **Parametric EQ** on Android: shape the sound for your headphones or speakers.
- **Your data stays put when Navidrome renumbers songs.** Ratings, plays and downloads follow a song to its new ID.
- **Keep playing is more dependable**: it adds songs in time, and no longer adds them to a queue you have since replaced.
- **Faster after a sync**, with a large library too.

### July 2026 {#music-2026-07}

> Summary of the month, before the public beta.

- **Lumae's own player.** Crossfades moved into a player built for Lumae on Android and iPhone, for downloads and streams alike.
- **Lumae Analysis**, Lumae's plugin for AudioMuse-AI. It measures how each song starts and ends, so fades fit the music, and setup shows its status.
- **ReplayGain tags** are read for volume leveling.
- **Collections**: your own groups of albums, songs and playlists.
- **Smart playlists**, built from rules.
- **Ratings** get their own page in Library.
- **Artist pages** list albums, singles and live releases apart, and Now Playing opens a live song's setlist.
- **Updates arrive by themselves**: smaller changes reach the app without a new build.
- **Sonic DNA** is built from what you actually play.

### June 2026 {#music-2026-06}

> Summary of the month, before the public beta.

- **Downloads and offline, rebuilt**: a download queue that survives restarts, smart downloads, Full Library Mirror, SD card storage on Android and a Downloads page.
- **Speakers**: Sonos and Marantz/Denon (HEOS) next to Chromecast, and AirPlay on iPhone.
- **Discuss with AI**: describe a mood and Lumae makes a vibe from your library. Needs your own AI service.
- **Memory Lane** brings back music you loved in other years.
- **Home and Search redesigned.** With an AI service, The Pulse gets a headline written for the day, and search matches across artist, album and title.
- **Quick Vibe** and **DNA Vibe**, vibe codes to share a vibe, and **Demo Mode** to look around without a server.
- **Stealth**: listen off the record, with no plays recorded or scrobbled.
- **Koito** for listening history.
- **Ratings sync** with Navidrome, and crossfades took the name **SmoothFade**.
- **Artist pages show where an artist appears** on other artists' albums, plus **Similar artists** and **Similar albums**.
- **Never the same artist twice in a row** in a queue Lumae orders.

### May 2026 {#music-2026-05}

> Summary of the month, before the public beta.

- **Chromecast.**
- **The Vibe tab, rebuilt**: Mood Compass starts from words, Palette Builder weighs its songs, and Saved Vibes have their own library.
- **Keep playing for everything.** An album, a search, a vibe or The Pulse each continues in its own way when the queue ends.
- **One-star songs** stay out of Keep playing.
- **Navidrome playlists**, and **libraries** you can switch off.
- **Offline mode** and keeping vibes offline.
- **Sonic Bridge** (a path of songs from one to another) and **Drift** in Discover (walking outward from one song; later renamed **Wander**).
- **Discover redesigned.**
- **Volume leveling** per song, a new app icon and a first-run tour.
- **Sign in to AudioMuse-AI** with a username and password.

### April 2026 {#music-2026-04}

> Lumae's first month.

- **The first build**: your Navidrome library, Now Playing, search and setup.
- **Anti-Shuffle**: queues ordered by how songs sound, instead of at random.
- **Sonic analysis from AudioMuse-AI**, synced to this phone.
- **Palettes, Mood Compass, The Pulse and the Obsession Loop.**
- **Album and song ratings**, and **Want List**.
- **Rabbit Hole, Vibe Drift, Sonic Fingerprint, Vibe Alchemy and Deep Listen.**
- **Queue steering** to nudge what plays next without replacing the session.
- **Lyrics.**
- **Android Auto**, and **downloads** to play offline.
- **Crossfades** planned for each pair of songs.
- **The iPhone version** began.

## Lumae Radio

Radios on 0.8.0 or later update themselves within a day; an older one needs one upgrade by hand first. The [Lumae Radio guide](https://lumaemusic.app/radio/docs/#upgrade) shows how to upgrade by hand.

### 0.8.2 {#radio-0-8-2}

> January 2, 2027 · [Files on GitHub](https://github.com/rendyhd/lumae/releases/tag/radio-v0.8.2)

A radio on 0.8.0 updates itself. **A radio on 0.7.0 or older can't take this release by itself: upgrade it by hand once**, with the [guide's upgrade command](https://lumaemusic.app/radio/docs/#upgrade). Your stations, history and settings stay.

- **Changing station is quick on a Raspberry Pi too.** In 0.8.0 the radio often stopped the old station first and then needed 14 seconds or more. The station you're listening to now plays on until the next one has its first song ready.
- **Skip, Stop and the volume work right away while a station loads.** After you switched a library on or off, they could wait for as long as 20 seconds.
- **A library sync writes far less to the memory card.** The radio now writes the songs that changed, not the whole library every time.
- **Party mode is hidden for now.** If it was on, the radio fades as it does without it.

### 0.8.0 {#radio-0-8-0}

> December 29, 2026 · [Files on GitHub](https://github.com/rendyhd/lumae/releases/tag/radio-v0.8.0)

- **The music plays on while the memory card is busy.** A library sync could keep the card busy for so long that the radio stopped in the middle of a song. It now keeps playing for up to 30 seconds without the card, and a sync writes more gently. The automatic sync waits until the radio has been off for two minutes, or a day at most; Sync now starts right away.
- **A new station starts sooner.** The station you're listening to plays on until the next one has its first song ready, and every station keeps a few opening songs on the radio. While it starts, the radio says what it is doing.
- **A new web page.** Listen, Stations, Schedule and Settings, in dark and light. One tap on a station plays it, with Undo. Each station has its own covers and says in a sentence what it sounds like.
- **Stations in plain words.** A station opens as short sentences: what it sounds like, how it moves through the day, when it starts and how often songs repeat. The energy of the day is a line you drag.
- **The week at a glance.** Schedule shows when the radio plays as seven lines of 24 hours.
- **Settings save themselves.** Each one is saved as you change it, and you can change the sound output without stopping the station first: it stops, switches and plays on there.
- **Name your radio.** The name shows on its web page and in its browser tab.
- **It tells you when the music stopped.** Settings → This radio → Radio health says how often the music stopped by itself in the last 30 days, and when and why the last time.
- **Easier to read and to use without a mouse.** Stronger contrast, and the whole page works with a keyboard and a screen reader.

Matching radio screens arrive in [Lumae Music 1.2.1](https://lumaemusic.app/changelog/#music-2026-12-30); earlier app builds keep controlling the radio with the previous remote.

### 0.7.0 {#radio-0-7-0}

> December 11, 2026 · [Files on GitHub](https://github.com/rendyhd/lumae/releases/tag/radio-v0.7.0)

- **Offline clock holdover.** After about nine hours without reaching a time server, Linux stops marking the Pi's clock as network-synced. Before, that paused new songs and skipped daily schedules even when the radio still had hours of cached music and a steady clock. Once synchronized, the radio now trusts its clock across an outage for up to seven days unless the clock jumps.
- **Wi-Fi watch recovers a dropped connection.** When the Pi's Wi-Fi disconnects or loses its address or default route for two minutes, the Wi-Fi watch asks NetworkManager (or `wpa_supplicant`) to bring the connection back, backing off to 30 minutes between retries. Wired Ethernet and radio-disabled devices are left alone.

### 0.6.18 {#radio-0-6-18}

> November 28, 2026 · [Files on GitHub](https://github.com/rendyhd/lumae/releases/tag/radio-v0.6.18)

- **Fewer loud endings into a quiet start.** A station's next song and a shuffled album or playlist now steer away from following a song that ends at full level with one that opens far quieter. The radio reads how each song starts and ends from AudioMuse-AI, a share of the library with each sync, so the first few syncs take a little longer.
- **Fade length.** Settings → Preferences has a slider that makes every SmoothFade shorter or longer. The middle is the fade the radio chooses, as before.
- **Exclude from Keep playing.** Songs you exclude in the Lumae app stay out of every station, while an album or playlist you start still plays them. The list comes from Lumae Analysis 1.12.0 or newer.

### 0.6.17 {#radio-0-6-17}

> November 25, 2026 · [Files on GitHub](https://github.com/rendyhd/lumae/releases/tag/radio-v0.6.17)

- **A sync, a ban or a new station no longer waits behind saving music.** While the radio saved songs to play without the server, everything else waited, sometimes for half an hour. Saving music now steps aside for any other job, and a job that hasn't started says what it is waiting for.
- **Play starts sooner.** The radio keeps its play history between plans and loads a station ahead of time: after a sync, a ban or a preparation, after you switch libraries, after a restart and two minutes before a scheduled start. If the first song takes more than 6 seconds to download, it starts with a song it already has.
- **The remote no longer shows a finished song as playing.** While the radio fetches the next song, its status names the song on air.
- **More SmoothFades on a slow network.** The radio asks AudioMuse-AI about a song as soon as it chooses it and keeps a late answer for the next fade. A fade without one now says "AudioMuse-AI answered too late", not that it can't be reached.
- **The Wi-Fi watch fixes a slow link.** When the radio's Wi-Fi receives under 15 Mbit/s with a good signal through 10 minutes of traffic, it reconnects.

### 0.6.16 {#radio-0-6-16}

> November 24, 2026 · [Files on GitHub](https://github.com/rendyhd/lumae/releases/tag/radio-v0.6.16)

- **Library sync works when AudioMuse-AI skips one of your libraries.** If your music server account can open a library that AudioMuse-AI doesn't analyze, such as one you keep for Undertone, every sync stopped with "The radio couldn't prove it reaches the same music library as your phone." The radio now leaves that library out and syncs the rest.
- **The sync card keeps its numbers after a failed sync.** The track count and the time of the last sync that worked stay on the radio's page and in the app.

### 0.6.15 {#radio-0-6-15}

> November 22, 2026 · [Files on GitHub](https://github.com/rendyhd/lumae/releases/tag/radio-v0.6.15)

- **The radio stays reachable on Wi-Fi.** After days on one connection, a Raspberry Pi's Wi-Fi can stop hearing the network: the radio plays on, but phones can't find it. The radio now keeps Wi-Fi power saving off and reconnects when that happens. It needs the `iw` package: `sudo apt install iw`.
- **Fewer stops in the middle of a song.** The music could go quiet for 5 to 20 seconds while the radio began downloading songs ahead. That work is now small and paced, and a song that was cut off plays on after about 5 seconds.

### 0.6.14 {#radio-0-6-14}

> November 15, 2026 · [Files on GitHub](https://github.com/rendyhd/lumae/releases/tag/radio-v0.6.14)

- **A Palette's artists play on the radio.** A station that follows a Vibe with an artist in its Palette plays that artist's songs. The station's notes count the artists that aren't in the radio's library.

### 0.6.13 {#radio-0-6-13}

> November 13, 2026 · [Files on GitHub](https://github.com/rendyhd/lumae/releases/tag/radio-v0.6.13)

- **Stop, Pause, Skip and Volume answer at once.** While the radio downloaded songs ahead, a press could wait up to half a minute. Playback now goes first.
- **A slow clock check no longer pauses the music.** The radio keeps playing when it can't read the time for a moment.
- **A list moves on from a song that won't play.** After three tries the radio passes over the song, and it downloads a damaged file again.
- **A library that shrinks by more than half is held.** The radio keeps the music it has and says so. Press Sync now again to accept the smaller library; the automatic sync never accepts it.

### 0.6.12 {#radio-0-6-12}

> November 7, 2026 · [Files on GitHub](https://github.com/rendyhd/lumae/releases/tag/radio-v0.6.12)

- **The remote's clock stays put.** While the radio filled its queue or prepared a station, the phone's timeline could jump back. The radio now says where the song is right now.

### 0.6.11 {#radio-0-6-11}

> November 6, 2026 · [Files on GitHub](https://github.com/rendyhd/lumae/releases/tag/radio-v0.6.11)

- **One song, however many copies.** A song you own on several albums counts as one song, even when the tags spell it differently. Once it plays, every copy rests.
- **Songs on many albums still come round more often**, so the songs you own most stay on the air.
- **Ban and Rest follow the song** to every copy on that station. Favor and Less still apply to the one track.

### 0.6.10 {#radio-0-6-10}

> November 4, 2026 · [Files on GitHub](https://github.com/rendyhd/lumae/releases/tag/radio-v0.6.10)

- **Check a station's songs.** The station editor deals 10 songs with clips. Answer Keep, Ban or Skip, and the radio shows what it guessed and why it asked.
- **Loud starts come in gently**: up to 6 dB lower, rising over 8 seconds after the fade. Preferences → SmoothFade → Ease loud starts. Party mode leaves it off.
- **Songs between two regions play again.** A song in two of a station's regions counts by whichever is most due.
- **Shuffle weighs sound**, not only how well two songs fade.
- **The radio says why a Vibe or collection has no music**, and names each music server.
- **The album year** reaches the remote and the home-screen widget.

### 0.6.8 {#radio-0-6-8}

> October 27, 2026 · [Files on GitHub](https://github.com/rendyhd/lumae/releases/tag/radio-v0.6.8)

- **Smoother song changes.** Among the songs a station would play next anyway, it picks the one that fades best from the song before.
- **Calm hours stay calm, not silent.** A station's energy margin follows its own range of songs.
- **No more near-silent starts.** A station passes over a song whose first 30 seconds are near silence. Lists still play every song.
- **Cache fills leave room on the Wi-Fi**, so the remote stays quick while they run.

### 0.6.7 {#radio-0-6-7}

> October 25, 2026 · [Files on GitHub](https://github.com/rendyhd/lumae/releases/tag/radio-v0.6.7)

- **Parametric EQ.** Shape the radio's sound for your speakers and room: presets of up to 10 filters, a response graph, and Compare. Import AutoEq, Equalizer APO or REW files. The EQ never makes the radio louder.
- **Room tuning.** With a USB measurement microphone on the radio, Room tuning measures your speakers at your seat and makes a preset that cuts the room's bass peaks. The radio keeps no recording.
- **Signing in again.** When a session ends, the radio's page asks you to sign in, and the app's remote signs in again by itself.

### October 2026 {#radio-2026-10}

> Summary of 0.5.0 to 0.6.4, October 13 to 22. Their files are no longer on GitHub; 0.6.7 and later carry everything in them.

- **The first public release**, 0.5.0, for a Raspberry Pi or a Linux PC, with a page to set it up and stations that follow your vibes.
- **The radio updates itself** from 0.5.1, at night or when nothing plays, and goes back to the version before if an update fails.
- **Albums, playlists and collections** play on the radio, and its songs are leveled like the phone's: Quiet, Normal or Loud.
- **The phone finds and claims a radio** on your network, and its remote plays, skips and bans.
- **Home Assistant** shows the radio and controls it.
- **A station keeps to its energy all day**, and fades never put two singers on top of each other.
- **A library that grew** syncs again, and an account that sees only some libraries plays only those.
