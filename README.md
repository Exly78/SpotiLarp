<div align="center">

<img src="Icon.png" width="128" alt="SpotiLarp logo">

<h1>SpotiLarp</h1>

<p><strong>A lightweight, open-source Spotify desktop client for Windows, built with Rust and Tauri.</strong><br>
Synced lyrics, listening stats, Last.fm scrobbling, Discord Rich Presence, Spicetify themes, local files and listen-along with friends, in a fraction of the RAM.</p>

[![Latest release](https://img.shields.io/github/v/release/Exly78/SpotiLarp?label=version)](https://github.com/Exly78/SpotiLarp/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Exly78/SpotiLarp/total)](https://github.com/Exly78/SpotiLarp/releases)
[![Last commit](https://img.shields.io/github/last-commit/Exly78/SpotiLarp)](https://github.com/Exly78/SpotiLarp/commits)
![Platform](https://img.shields.io/badge/platform-Windows-0078D6)
![Status](https://img.shields.io/badge/status-early%20WIP-orange)
[![License](https://img.shields.io/github/license/Exly78/SpotiLarp)](LICENSE)
![Built with](https://img.shields.io/badge/built%20with-Rust%20%2B%20Tauri%20%2B%20SvelteKit-informational)

[**Download for Windows**](https://github.com/Exly78/SpotiLarp/releases/latest) ·
[Features](#features) ·
[Screenshots](#screenshots) ·
[Setup](#one-time-spotify-setup) ·
[FAQ](#faq) ·
[Command line](#controlling-it-from-the-command-line)

</div>

<p align="center">
  <img src="docs/images/main.jpg" alt="SpotiLarp, a lightweight Spotify desktop client, showing Mili's artist page and the Now Playing panel" width="900">
</p>

SpotiLarp is an unofficial Spotify client and a low-memory alternative to the official Spotify
desktop app. It's built with Rust + Tauri, has a SvelteKit frontend, and uses
[librespot](https://github.com/librespot-org/librespot) for playback. In our tests it uses about
100 MB of RAM with the window open and about 20 MB when minimized to the tray.

> [!IMPORTANT]
> I'm new to Rust and learning as I go, so bugs are to be expected. This is a really early,
> work-in-progress version. Use at your own risk and expect rough edges.

> [!WARNING]
> A **Spotify Premium** account is required for SpotiLarp's own player. Spotify's playback
> API does not support free/ad-supported accounts. Without Premium, SpotiLarp can still play
> through Spotify's desktop app on the same computer (see [Without Premium](#without-premium)),
> and your own [local files](#local-files) play without any Spotify account at all.

## Features

- **Low RAM usage.** About 20 MB in the background, about 100 MB with the window open.
- **Synced lyrics** from Spotify, with [LRCLIB](https://lrclib.net) as a fallback, plus romanized
  lyrics (romaji for Japanese, Korean, pinyin and more).
- **Listening stats** from the last 7 days to all time: time listened, top songs, artists and
  albums, streaks, skips, and charts of when you listen. Import Spotify's data download to bring
  in years of past listening.
- **Last.fm scrobbling**, with what you're playing shown on your profile and scrobbles made
  offline sent later.
- **Jam and listen along.** Listen together with friends, peer-to-peer, with no server to run.
- **Discord Rich Presence** with a "Listen along on SpotiLarp" button on your status.
- **Spotify Connect, both ways.** Play SpotiLarp's queue on your phone or a speaker, or play on
  SpotiLarp from Spotify's other apps.
- **Works without Premium** by playing through Spotify's desktop app with a small
  [Spicetify](https://spicetify.app) extension.
- **Spicetify themes.** Use your installed Spicetify color schemes and `user.css`, or make your own.
- **Local files.** Play MP3, FLAC, M4A, OGG and WAV from your own folders, no Spotify setup needed.
- **Podcasts**, with your progress in each episode saved locally.
- **Now Playing panel** with the artist's bio and monthly listeners, song credits, upcoming
  concerts, what's next in the queue, and Spotify's looping Canvas videos.
- **Smart shuffle** that spreads out each artist's songs and saves recently played ones for the end.
- **Command-line control** for hotkey tools, launchers and Stream Deck-style buttons.
- **Keyboard shortcuts** for everything (press `?` in the app).
- **Automatic updates**, with a short "What's new" tour after each one.

## Screenshots

<p align="center">
  <img src="docs/images/lyrics.gif" alt="SpotiLarp synced lyrics view scrolling along with City Blue by Mili" width="900">
  <br><em>Synced lyrics, line by line</em>
</p>

<p align="center">
  <img src="docs/images/album-queue.png" alt="SpotiLarp album page for Miracle Milk by Mili with the play queue open" width="900">
  <br><em>Album page with the queue</em>
</p>

## Getting started

### Option 1: Download the installer (easiest, for Windows)

Grab the latest installer (`.exe` or `.msi`) from the
[Releases](https://github.com/Exly78/SpotiLarp/releases/latest) page, run it, and launch
SpotiLarp like any other app. No Node.js or Rust required. Just do the
[one-time Spotify setup](#one-time-spotify-setup) below on first launch, or skip it if you only
want to play your own music files.

### Option 2: Build from source (for developers)

Prerequisites:

- [Node.js](https://nodejs.org/) (LTS)
- [Rust](https://www.rust-lang.org/tools/install)
- The [Tauri prerequisites](https://v2.tauri.app/start/prerequisites/) for your OS
- On Linux, GStreamer's plugins, for the Now Playing panel's Canvas videos:
  `gst-plugins-good gst-libav` (Arch), `gstreamer1.0-plugins-good gstreamer1.0-libav`
  (Debian/Ubuntu) or `gstreamer1-plugins-good gstreamer1-plugin-openh264` (Fedora). Without
  them the panel shows the cover instead.

```bash
npm install
npm run tauri dev
```

This launches the desktop app with the Rust/Tauri backend, which is required for playback,
auth, and all Spotify features.

> [!WARNING]
> `npm run dev` alone only starts the SvelteKit frontend in a browser (via Vite) without the
> Tauri backend, so Spotify features won't work there. It's mainly useful for quick UI/CSS
> iteration.

## One-time Spotify setup

SpotiLarp talks to Spotify using your own free developer app, since it doesn't ship a
shared API key:

1. Go to the [Spotify Developer Dashboard](https://developer.spotify.com/dashboard) and log in.
2. Click **Create app** (any name/description works).
3. In the app's **Settings**, add this exact Redirect URI:
   ```
   http://127.0.0.1:8898/callback
   ```
4. Copy the app's **Client ID**. You'll paste it into SpotiLarp the first time you run it.

> [!NOTE]
> This is a one-time setup per computer. Your Client ID is stored locally, not shared with anyone.
> Spotify limits how often each app can ask it things; if it holds yours back for hours, make
> another app and switch to its Client ID in Settings → Spotify app.

Only want to play your own music? Pick **Skip, just play my own files** on the setup screen.
SpotiLarp remembers it and opens on Local Files; you can set Spotify up later.

## Features in detail

### Playback

Browsing your library uses your own Client ID, but playback goes through librespot, which logs
in as Spotify's official desktop app (that's the second browser login, "Connect playback"). This
isn't an official Spotify API, so a change on Spotify's side can break playback until librespot
catches up.

### Spotify Connect

Spotify Connect works both ways. SpotiLarp shows up in your other Spotify apps' device lists
(your phone, Spotify's desktop app...) as "SpotiLarp" (rename it under Settings → Spotify
Connect; turning it off there turns off both directions), and they can play on it. While one
does, the player bar says so and its buttons control that app's queue; playing something in
SpotiLarp takes over again.

The devices button next to the queue does the opposite, playing SpotiLarp's music on another
device: SpotiLarp's queue (smart shuffle, autoplay, a Jam) still decides what plays and sends
each song as it comes, so there can be a short gap between songs, and the volume slider sets
that device's volume. Local files only play on this computer, and starting something else on
that device from a Spotify app makes SpotiLarp let go of it. Like playback, this goes through
the playback login (as commands from SpotiLarp's own Connect device, the way Spotify's apps
send them), not your Client ID.

### Play through the Spotify app

Turn on Settings → Spotify desktop app → Play through the Spotify app, and whenever Spotify's
own app is open on the same computer, SpotiLarp's music plays in it and SpotiLarp just controls
it (picking "This computer" in the devices menu keeps it in SpotiLarp until it restarts). That
includes Jams and Discord's **Listen along on SpotiLarp**: a friend who'd rather listen in
Spotify installs SpotiLarp, turns this on, and clicks Listen along, and SpotiLarp keeps their
Spotify in time with you from the background. Everyone still needs SpotiLarp: Spotify has no
public way for its own Jams and SpotiLarp's to meet.

### Without Premium

Without Premium, Spotify won't take orders from other apps, so SpotiLarp reaches the Spotify
desktop app through a small extension for [Spicetify](https://spicetify.app) instead. Install
Spicetify, then Settings → Spotify desktop app → Set up writes SpotiLarp's extension into it and
restarts Spotify; with "Play through the Spotify app" on, SpotiLarp (a Jam, listening along) then
plays through it on a free account. Spotify's ads still play: SpotiLarp shows the song paused
while one's on and carries on after it. The extension only talks to SpotiLarp on the same
computer, with a key the two share.

### Local files

Add music folders under Settings → Local files (MP3, FLAC, M4A, OGG and WAV). Title, artist,
album and cover art come from each file's tags, or a `cover.jpg`/`folder.jpg` next to it. Local
songs play through SpotiLarp's own player, not librespot, so they work at any sample rate and
don't need Premium, or a Spotify account at all if you skip the Spotify setup. Hit Rescan after
adding new files.

### Lyrics

Lyrics come from Spotify, or [LRCLIB](https://lrclib.net). While the lyrics view is open,
SpotiLarp first asks Spotify (through the playback login) for the song's own lyrics. If Spotify
has none, or it's a local file, the song's title, artist, album and length are sent to
lrclib.net instead. Answers are cached on disk for 30 days. Nothing is sent while lyrics are
closed.

### Listening stats and history

SpotiLarp keeps its own listening history on your computer: songs played in SpotiLarp (a song
counts after 30 seconds, or half of a shorter one), what Spotify's other apps played, and any
history you import. Your stats are worked out from all of it, for the last 7 days up to all
time: time listened, skips, streaks and songs new to you, your top songs, artists and albums
next to Spotify's own ranking of you, and charts of your listening over time and the days and
hours you listen most. Open them from **Your stats** in the library.

Stats start when SpotiLarp started counting. To go back to when you joined Spotify, ask for your
data (Spotify account → Privacy → Download your data → **Extended streaming history**; it takes
a few days to arrive), unzip it, and import the folder under Settings → Listening history →
Import. Recent plays also show next to Spotify's history under Queue → Recent. Clear your
history in Settings → Storage.

### Last.fm scrobbling

Connect Last.fm in Settings and the songs you play in SpotiLarp go to your Last.fm profile once
you've heard half of them (or 4 minutes), and your profile shows what you're playing. Like the
Spotify Client ID, Last.fm wants an API account of your own: make one at
[last.fm/api/account/create](https://www.last.fm/api/account/create) (any name, leave the
callback URL empty), then paste its API key and shared secret into SpotiLarp and approve it in
your browser. The key, secret and login stay in your OS keychain.

Scrobbles that can't be sent (offline, Last.fm down) wait on your computer and go with the next
ones. Podcasts, local files and other people's Jams aren't scrobbled, and you can pause
scrobbling without disconnecting. Spotify's own apps scrobble by themselves if you've connected
Last.fm in Spotify.

### Podcasts

Follow shows, browse their episodes (newest or oldest first) and find them in search. Spotify
doesn't hear about listening in SpotiLarp, so your place in each episode and which ones you
finished are kept on this computer (clear them in Settings → Storage); progress from your phone
doesn't show up here. Home lists episodes you're partway through and new ones from the podcasts
you follow (asked for once every 15 minutes at most). Some podcasts that Spotify streams from
the publisher's own site, and video-only episodes, may not play.

### Smart shuffle

Click shuffle twice, or run `spotilarp shuffle smart`. It keeps one artist's songs apart and
saves the songs you played in the last day or week (in SpotiLarp or Spotify's other apps) for
the end. Podcast episodes always play in order.

### Jam: listen together

Open Jam (the people button next to the queue, or `J`), start one and send friends the code;
they paste it into their SpotiLarp under Jam → Join. Everyone hears the same songs at the same
place on their own computer, so each person needs SpotiLarp and Spotify Premium (or the
[Spotify app setup](#play-through-the-spotify-app) above).

Listeners can add songs (playing or queueing anything adds it to the Jam), and the host decides
whether they can, whether songs wait for the host to accept them, and whether listeners can
pause and skip for everyone; the host can also remove people and end the Jam. Anyone can save
what played as a playlist.

With Discord Rich Presence on, your status gets a **Listen along on SpotiLarp** button (and a
**Get SpotiLarp** one): friends who click it hear what you're playing straight away but can't
add songs, and you get a popup to make it a Jam with them (or keep them just listening, or
remove them). The button opens a small page (`docs/listen`, served by GitHub Pages) that passes
the code to SpotiLarp as a `spotilarp://` link.

The apps connect straight to each other using [iroh](https://www.iroh.computer); when a router
won't allow that, the (encrypted) traffic goes through iroh's free public relays, which is also
how a code finds its Jam. Nobody has to run a server. Windows may ask once whether SpotiLarp can
use the network. Songs from Local Files aren't shared: listeners pause until the host plays a
Spotify song again.

### Discord Rich Presence

The Discord menu in the top bar turns on "Listening to SpotiLarp" on your Discord profile,
nothing to set up.

**Connect Discord** (in the same menu) links your Discord account through Discord's own sign-in
page, for Discord features to come. SpotiLarp only asks to know who you are (name, @username,
picture). The login is kept in your OS keychain, and Disconnect tells Discord to drop
SpotiLarp's access too.

### Low memory in the background

About 30 seconds after the window is minimized or sent to the tray, SpotiLarp lets go of its
interface and asks WebView2 to trim itself (in our tests about 20 MB instead of about 100 MB
with the window open). Music, the queue and your history carry on; everything comes back when
the window does.

### Themes (Spicetify compatible)

Themes work like Spicetify's. Pick one under Settings → Appearance: a few built-in color
schemes, themes you add, and any you installed for Spicetify (they're found in Spicetify's
Themes folder). A theme is a folder with a `color.ini` of color schemes and, optionally, a
`user.css`. Color schemes work as they do in Spotify.

A Spicetify theme's `user.css` was written for Spotify's own window, so only part of it (fonts,
scrollbars, general rules) carries over, and it's off until you turn it on. SpotiLarp's own
variables (`--text`, `--accent`, `--main-bg`, `--sidebar-bg`, `--player-bg` and the rest) can be
set from a `user.css` too. If a theme ever leaves the window unusable, `spotilarp reset-theme`
puts the default back.

### Logins

Logins are stored in your OS keychain (Windows Credential Manager, macOS Keychain, Secret
Service on Linux). Logging out removes both the library and the playback login.

Linux setups with no Secret Service running (no gnome-keyring, KWallet or KeePassXC, as on many
OpenRC systems) keep them in `~/.config/SpotiLarp/logins.json` instead, readable only by you,
and move into a Secret Service the next time they're saved with one running.

## Controlling it from the command line

Running SpotiLarp's program again with a command controls the copy that's already open,
handy for launchers, hotkey tools and Stream Deck-style buttons. On Windows the program is
`spotilarp.exe` in SpotiLarp's install folder.

```
spotilarp play-pause          spotilarp volume 40
spotilarp play | pause        spotilarp volume-up [step] | volume-down [step]
spotilarp next | previous     spotilarp mute
spotilarp seek 15             spotilarp shuffle [on|smart|off]
spotilarp seek -- -15         spotilarp repeat [off|all|one]
spotilarp seek-to 90          spotilarp like
spotilarp search <words>      spotilarp <spotify: URI or open.spotify.com link>
spotilarp reset-theme
```

`shuffle` and `repeat` cycle without an argument. A link plays the song, album,
playlist or artist. Pasting a link into the search box and pressing Enter opens it too. Press
`?` in the app for every keyboard shortcut.

## FAQ

### Does SpotiLarp work with Spotify Free?

Yes, through Spotify's desktop app. SpotiLarp's own player needs Premium, but on a free account
it can play through the Spotify app with a small Spicetify extension (Spotify's ads still play).
See [Without Premium](#without-premium). [Local files](#local-files) play without any Spotify
account.

### How much RAM does SpotiLarp use?

In our tests, about 100 MB with the window open and about 20 MB once it's minimized or in the
tray. See [Low memory in the background](#low-memory-in-the-background).

### Can I see my Spotify listening stats?

Yes. SpotiLarp keeps your listening history on your computer and shows stats from the last 7
days up to all time: top songs, artists and albums, time listened, streaks and when you listen.
Import Spotify's data download to include years of past listening. See
[Listening stats and history](#listening-stats-and-history).

### Does SpotiLarp scrobble to Last.fm?

Yes. Connect Last.fm in Settings with your own Last.fm API account. See
[Last.fm scrobbling](#lastfm-scrobbling).

### Can I use my Spicetify themes?

Yes. SpotiLarp finds themes in Spicetify's Themes folder and applies their `color.ini` color
schemes. Part of a theme's `user.css` carries over too. See
[Themes](#themes-spicetify-compatible).

### Does it work on macOS or Linux?

Only Windows installers are published for now. On Linux and macOS you can
[build it from source](#option-2-build-from-source-for-developers) (Linux needs a few GStreamer
plugins for Canvas videos).

### Why do I need my own Spotify Client ID?

SpotiLarp doesn't ship a shared API key, so each person makes a free Spotify developer app and
uses its Client ID. It takes a couple of minutes: see the
[one-time Spotify setup](#one-time-spotify-setup). If you only play your own files, you can skip
it.

### Is SpotiLarp made by Spotify?

No. It's an independent, open-source project. See the [disclaimer](#disclaimer).

## Building an installer

```bash
npm run tauri build
```

Produces a release binary and installer(s) for your platform under
`src-tauri/target/release/bundle/` (e.g. `msi/` on Windows).

Before a release, add what's new in it to `RELEASES` in `src/lib/tourSteps.js`, under the
version in `package.json`: each entry is a title, a sentence or two, and the control it
points at. Everyone updating from an older version gets a short "What's new" tour of
those steps once (and every release they skipped), and Settings → Tour shows the latest
one again. New installs get the regular feature tour instead.

## Project structure

- `src/`: SvelteKit frontend (UI, components, API client)
- `src-tauri/`: Rust backend (Tauri commands, Spotify auth/API, librespot playback, Discord RPC,
  Last.fm)
- `docs/`: pages served by GitHub Pages (the listen-along link page) and the README's images

## Credits

- [librespot](https://github.com/librespot-org/librespot) for Spotify playback
- [LRCLIB](https://lrclib.net) for lyrics
- [iroh](https://www.iroh.computer) for peer-to-peer Jam connections
- Some features (radio, listening history, playlist folders, the command line, taskbar buttons,
  lyrics matching) are adapted from [Spotifast](https://github.com/crmne/spotifast) (MIT).

## Disclaimer

SpotiLarp is not affiliated with, endorsed by, or connected to Spotify AB. Spotify is a
trademark of Spotify AB. Last.fm is a trademark of Last.fm Ltd. You need your own Spotify
account to play music from Spotify.

## License

[MIT](LICENSE)
