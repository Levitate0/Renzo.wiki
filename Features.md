# Features

A user guide to the Renzo web UI. Renzo Hub (Android, Android TV, Windows)
offers the same server features in a native app; this page describes the
browser UI.

## Signing in

- **First run:** the owner account is created on a setup screen (see
  [Installation](Installation#first-run)).
- **Login** has a "Remember me" option (on by default). Unchecked, the session
  ends when the browser closes.
- **Forgot password:** enter your username. If your account has an email address
  and the server has SMTP configured, you receive a reset link valid for 30
  minutes. At most one email is sent per account every 10 minutes. Resetting
  signs out every existing session. Changing your email or password cancels a
  link that is still pending.
- **Invites:** an invite link (`/invite/<token>`) opens a form to choose a
  username (unless the inviter set one) and password. One link creates exactly
  one account.
- **Wrong passwords:** five from one address lock that address out for 15
  minutes. Someone guessing from many networks is slowed down instead, and the
  networks you have signed in from with your password are not affected. If the
  server is very busy checking passwords, sign-in answers "Server is busy" and
  you can try again a moment later.
- **Staying signed in:** a session stays alive while you use it, but ends 180
  days after you signed in (730 days for a TV), and you sign in again.

## Discover

The home page shows three rows: **Trending**, **Recommended** and **New & this
season**, plus a spotlight banner. Each row can be opened as a full grid. The
search box in the top bar searches AniList and can be narrowed to series or
movies. Results show one card per series: seasons are grouped by AniList's
season relations (never by title), under the English name when any season has
one. On phones search is an icon that opens the field, as in Renzo Shiori.

None of this needs an AniList or MyAnimeList account. While neither is linked,
Discover shows a note (web and Hub, since 1.5.22 / Hub 1.6.48) saying what an
account adds: list import, progress sync and auto-download of your Watching list.
**Link an account** opens Account → Required credentials; the × hides the note for
that account on that device.

If AniList is unavailable, the rows are filled from MyAnimeList instead.
Elsewhere, a rate-limited AniList shows up as "AniList is rate-limiting this
server - try again in about N s" rather than as a server error. AniList allows
30 requests a minute per IP address. Since 1.5.15 search runs from your own
device (browser, or Renzo Hub 1.6.34+): it asks AniList directly on your
device's own quota, and the server only groups the results into series. If
AniList can't be reached from the device, the server searches instead. The
server spreads its own AniList requests out (at most one every 0.4 s), keeps
some for pages you're waiting on, and keeps season chains, title details and
episode thumbnails for 12 hours. After that the saved copy is shown at once
and refreshed in the background. These lookups are also saved in
`anilist-cache.json` in the data folder (entries older than a week dropped), so
a restart does not re-fetch them.

### 18+ filter

A toggle shows or hides adult titles (AniList's adult flag, and the Hentai and
Ecchi genres) in card grids and the Updates/History feeds. The choice is stored
in the browser.

## Title page

Opening a title shows its art, description, airing status, genres and the
episode grid with thumbnails, episode titles and air dates.

From here you can:

- **Play / Continue E<n>** - starts the next unwatched episode.
- **Watchlist**, **Favourite**, **Add to library** - list and library
  membership. These apply to every season of the series at once.
- **Mark watched / Mark unwatched** per episode, and **Mark season watched**.
- **Download** an episode, **Download now** (jump the queue), or download the
  whole season (every aired episode you do not have yet).
- **Delete download** - deletes your downloaded copy of an episode and its
  subtitles from the server (1.5.12+). You can still stream it or download it
  again.
- **Auto** - auto-download this series. Turning it on also queues the full aired
  back catalogue of every season.
- **Library folder** - which of your folders the series lives in. Changing it
  moves the files on disk. You can create a new folder from the picker.
- **Preferred release group** - pin a release group (for example a specific
  subtitle group) for every episode and season of this title, or leave it on
  automatic.
- **Tracking** - status, progress and score on your connected trackers
  (AniList, MyAnimeList, Kitsu).
- **Seasons** - a row of every season and extra (movie, OVA, special) in the
  franchise, with season numbers. See
  [Architecture](Architecture#season-chains-and-franchise-grouping).

Download buttons are hidden for accounts whose downloads were denied by staff.

## Player

- Plays your local copy if you have one, otherwise another household member's
  downloaded copy, otherwise a debrid stream. If a download finishes while you
  are streaming, the next play uses the local file.
- **Subtitles:** tracks extracted from the downloaded release (usually English)
  first, then Jimaku tracks (usually Japanese). Your preferred caption language
  is selected automatically (Account > Defaults).
- **Playback speed** menu.
- **Resume:** your position is saved to the server, so an episode resumes where
  you left it on any device. The episode list shows partly watched episodes,
  and the title's Play button becomes **Resume E3 · 12:04**.
- **Episode counts** come from AniList; when it has no total yet, Renzo shows
  only what is known (aired or scheduled episodes, none before a premiere)
  instead of guessing.
- **Autoplay** (on by default): an 8-second "Up next" countdown at the end of an
  episode. **Skip countdown** starts the next episode immediately. At the end of
  a season, "Up next" can point at the next season or a movie that continues the
  story.
- Finishing an episode marks it watched, updates your trackers and adds it to
  History.
- **Touch** (phones, tablets): double tap the left half of the video to go back
  10 s, the right half to skip ahead 10 s (1.5.13+). **‹ Back** at the top left
  leaves the player.
- Keyboard: `Space` or `k` play/pause, `f` fullscreen, `Left` / `Right` seek
  5 seconds. On-screen buttons skip 10 seconds.

## Library

Your library shows **one card per series**, using the latest season's cover,
with a season count and the next episode to watch. Filter by:

- **Folders** - your own named collections. Each is a real directory in your
  part of the library. Deleting a folder moves its titles back to the default
  folder ("Library").
- **Lists** - Watchlist, Favourites, and any custom list.

Removing a title removes the whole series from your library and from your
lists and auto-download set. Downloaded files are not deleted; use **Delete
download** on an episode for that.

## Updates

New things for titles in your library, one card per series: the next aired
episode you have not watched, unwatched movies, and new seasons that are not in
your library yet (including announced ones). The nav tab shows a count.

## History

Titles you watched recently, newest first, with the last episode and when.

## Downloads

Your download jobs with progress, filterable by All / Downloading / Queued /
Completed / Failed. Queued jobs can be moved to the front ("Download now"),
failed ones retried. Staff see everyone's jobs.

The top of the page shows the auto-downloader: whether it is on, its interval,
how many titles it tracks, when it last ran and how much it queued. Self-check
warnings appear here when auto-download cannot do its job (no debrid key,
downloads denied, scheduler off, titles stalled). The owner also gets a
**Run now** button.

## Offline viewing in the browser

On phones and desktops (not TV), episodes can be saved for offline viewing in
the browser itself, using a service worker and the browser's Cache Storage.
Saved episodes, with their subtitles, play without a network connection. Watch
marks made offline are sent when the connection returns, and only ever move
your progress forward, so a device that was offline can't undo episodes
watched elsewhere in the meantime (1.5.5+). Renzo asks
before clearing offline copies after you reconnect. This is separate from server
downloads: an episode can only be saved offline once a copy of it exists on the
server (your own download, or a household member's). Accounts whose downloads
are turned off can't save episodes offline.

## Account and settings

Open the account menu (your avatar, top right):

- **Account** - email, password, avatar (upload or Gravatar). Changing your
  email asks for your current password.
- **Credentials** - Real-Debrid and/or AllDebrid key, preferred provider, Jimaku
  key, AniList / MyAnimeList connection, Kitsu token. A debrid key is required
  to stream or download anything not already on the server; Renzo prompts for
  one when you try.
- **Defaults** - tracking status, auto-download and folder applied when a title
  first enters your library; auto-update tracking status; preferred caption
  language.
- **Devices** - every signed-in browser and paired TV, with revoke.
- **Appearance** - theme preset and custom colours.
- **Users** (owner and managers) - add users, create and revoke invite links,
  change roles (owner only), deny or allow a user's downloads (they can still
  stream, but can't save episodes offline), delete users (with their downloaded videos, 1.5.12+). Managers only see and
  revoke the invites they made.
- **Settings** (owner) - SMTP for invite and password-reset emails, with a test
  send.

Per-setting details are on [Configuration](Configuration#per-user-settings).

## Guided tour

Each account gets a guided tour on first sign-in. It opens Discover, Library, a title's page, Updates, History, Downloads, Account, Appearance, Users (owners and managers) and Settings (owner) and spotlights each page's buttons with a short explanation.

While it runs, every page shows **placeholder data** (example shows, episodes, posters, downloads and users). Your real library is hidden and nothing you click is saved. Whether an account has seen it is stored on the server (`tourVersion`, `POST /api/account/tour`), so it follows the account across devices. Replay it from the account menu with **Take a tour**.

## Pairing a TV

A TV app (Renzo Hub on Android TV) shows a code and an address ending in
`/tv`. Open that page on a phone or computer where you are signed in, type the
code, check the device name, the address it was requested from and the account
it will be signed into, then **Approve** or **Deny**. The TV is then signed in
as you, for `TV_SESSION_TTL_DAYS` (365 by default), and appears under
**Devices** where you can revoke it.

## Tracker sync

With a tracker connected:

- **Import** brings in your AniList Watching / Rewatching / Planning entries
  (Planning goes on your watchlist) and your MyAnimeList Watching list.
- Watching an episode updates progress on AniList and MyAnimeList. An entry
  already Completed is left alone, and a Rewatching entry keeps that status
  (1.5.12+).
- Finishing a finished series sets it to Completed (can be turned off).
- With the auto-downloader enabled on the server, your AniList Watching list is
  auto-downloaded to your own debrid account.

## Household sharing

Downloads are private per account, but when another account on the same server
has already downloaded an episode, you stream their copy instead of resolving it
through your debrid account. You never see their library, only the episode you
asked for. The link names only the title and episode, never the other account
or its folders.
