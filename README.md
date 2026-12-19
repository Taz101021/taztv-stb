# TazTv STB

An IPTV player for **Amazon Fire TV** for **Stalker / MAG portals** (portal URL + MAC address), designed for the
Fire TV remote: a TV guide, Video Club with series and Continue Watching, search with an on-screen keyboard,
offline voice search with the remote's mic button,
favourites, parental PIN and more. No colour keys, number keys or phone needed.

> TazTv STB does not provide any channels or content. You need your own subscription from an IPTV provider that
> uses a Stalker / MAG portal.

## Install on a Fire TV
1. On the Fire TV: **Settings → My Fire TV → Developer options**, turn on **Install unknown apps** for the
   **Downloader** app (install Downloader from the Amazon Appstore first).
   If Developer options is hidden: Settings → My Fire TV → About, then press Select on the device name 7 times.
2. Open **Downloader** and enter this short link (always the latest version):

   ```
   tinyurl.com/taztvstb
   ```
   Full link: `https://github.com/Taz101021/taztv-stb/releases/latest/download/TazTv-STB.apk`
   Or download it from the [Releases](https://github.com/Taz101021/taztv-stb/releases/latest) page.
3. Install, then open **TazTv STB** from Your Apps & Channels. To add it to the favourites row, highlight it,
   press ☰ and choose **Move to front**.

Also works on Android TV / Google TV boxes (Android 7.1 or later), including remotes without ☰, ▶❚❚ or ◀◀ ▶▶
(see below).

## Updating
From 1.0.1 on: **Settings → Updates & tutorial → Check for updates** (called Help & updates in 1.0.8) downloads and installs the new version over the old one; your portal,
favourites and settings stay. The first time, Fire TV asks you to allow TazTv to install apps: turn it on, press Back,
then Install. TazTv also checks once a day and shows a note on Home when an update is out.
On 1.0.0, install 1.0.1 once with the Downloader link above (no need to uninstall first).

## First-time setup
TazTv STB opens on **Portal settings**:
1. Enter your **portal URL** (from your provider).
2. **New box:** press **Generate a new MAC**, then give that MAC address to your provider so they can register it.
   **Moving from STBEmu:** copy the MAC (and, if your provider needs them, the STB model, serial number and
   device IDs) from your STBEmu profile.
3. Press **Save**, then press Back to Home and choose **Settings → Restart app**. Each MAC works on one device at a time.

Later, Portal settings is in **Settings → Portal & account**.

## Using it
| Key | Does |
|---|---|
| D-pad / Select | Move / open, watch |
| Hold Select | Add to favourites (guide), save to Watch Later (Video Club and its search), remove from Continue Watching or Watch Later |
| ☰ Menu | Quick Actions: favourites, audio, subtitles, aspect ratio, sleep timer (replaces the MAG colour keys) |
| ▶❚❚ | Search, resume, pause |
| Hold 🎤 (in Search) | Voice search: speak a channel or title, let go. Recognised on the TV, nothing is sent anywhere. Off in Settings → Remote & voice |
| ◀◀ ▶▶ | Change page / day in lists; seek in movies |
| Back | Close / go back |

**Google TV and other remotes** without ☰, ▶❚❚ or ◀◀ ▶▶ are detected automatically (or choose in
Settings → Remote & voice → Remote control):

| Where | Fire TV remote | Google / other remote |
|---|---|---|
| Movies | ▶❚❚ pause · ◀◀ ▶▶ seek · ☰ Quick Actions | Select pause · ◀ ▶ seek · ▼ Quick Actions |
| Live TV | ▲▼ channel · ☰ Quick Actions | ▲▼ channel · ◀ ▶ Quick Actions |
| Guide | ☰ actions · ▶❚❚ search · ◀◀ ▶▶ ±2 h | Hold Select: actions bar with search and ±2 h |

Parental PIN: **0000** until you change it in Settings → Channels & movies → Parental PIN.

## Weather and clocks on Home
Above the tiles, Home shows a big clock (with the date, sunrise and sunset, the moon and an optional second clock for
any city) and the weather: now, today's high and low, wind, rain or snow, air quality and UV, and the next 5 days. Weather is from
[Open-Meteo](https://open-meteo.com) (free, no account or key). If you haven't picked a city, TazTv asks
[freeipapi.com](https://freeipapi.com) once for the city of your internet connection and uses it only if it's in
your TV's time zone; otherwise it uses the city your TV's time zone is named after. Nothing about you or your portal
is sent. **Settings → Home screen:** turn it on or off, pick the weather city, °C or °F, and the second clock.

## My Sports
Your sports on Home, off until you turn on **Sports today** in **Settings → My Sports**. Scores are powered by
[SportScore](https://sportscore.com) (NBA, soccer, cricket, tennis), the NHL's and MLB's public score feeds and ESPN
(NFL scores, UFC and F1 schedules); team logos come from ESPN. No account or key is needed, and nothing about you or
your portal is sent.
- **Home cards:** your favourite teams' games that day, and UFC and F1 from 3 days before, with team logos. Red LIVE
  with the score, blue start time, green FINAL, and each league in its own colour.
- **My Sports tab** (the My Sports tile on Home): ● Live now, ★ My teams and a page for each league you follow.
  Select on a game lists the channels showing it.
- **Settings → My Sports:** leagues to follow and favourite teams. **Video tutorial** there shows how it all works.

## Changes
See [CHANGELOG.md](CHANGELOG.md).

## Disclaimer
TazTv STB is a media player only. It does not include, host, sell or link to any channels, streams or other
content, and it is not affiliated with any IPTV provider. You are solely responsible for the portals and
content you use with it, and for making sure you have the right to view them. Use TazTv STB only with
services and content you are legally entitled to access, in compliance with copyright and all other laws
that apply where you live. The developer does not endorse piracy or copyright infringement and accepts no
responsibility or liability for how the app is used. The software is provided "as is", without warranty of
any kind.
