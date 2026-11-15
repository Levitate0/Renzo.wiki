# Architecture

Renzo is a single Node.js (Express, TypeScript) process. It serves the web UI,
the JSON API and the media files, and runs its background work (download queue,
auto-downloader, self-check) in the same process.

## Components

| Path | Role |
|---|---|
| [`src/server.ts`](https://github.com/Levitate0/Renzo/blob/main/src/server.ts) | Boot, security headers, CSRF guard, route mounting, `/files`, `/sharedfiles`, `/version`, serving the web UI |
| [`src/config.ts`](https://github.com/Levitate0/Renzo/blob/main/src/config.ts) | Environment variables and their defaults |
| [`src/db.ts`](https://github.com/Levitate0/Renzo/blob/main/src/db.ts) | The JSON store (`db.json`) |
| [`src/routes/api.ts`](https://github.com/Levitate0/Renzo/blob/main/src/routes/api.ts) | Catalogue, library, playback, downloads, progress, tracking |
| [`src/routes/auth.ts`](https://github.com/Levitate0/Renzo/blob/main/src/routes/auth.ts) | Setup, login, sessions, TV pairing, invites, password reset, account, users, SMTP |
| [`src/routes/jellyfin.ts`](https://github.com/Levitate0/Renzo/blob/main/src/routes/jellyfin.ts) | API for the Renzo Jellyfin plugin |
| `src/services/anilist.ts` | AniList GraphQL client: search, browse rows, details, season chains, rate limiting |
| `src/services/mal.ts` | Jikan (MyAnimeList) fallback for browse rows; MAL episode air dates |
| `src/services/torrents.ts` | Release search (AnimeTosho + Nyaa), name parsing, ranking |
| `src/services/realdebrid.ts`, `alldebrid.ts`, `debrid.ts` | Debrid providers behind one interface |
| `src/services/downloader.ts` | Stream resolution, background download queue, season grab |
| `src/services/library.ts` | On-disk layout, streaming downloads to disk, artwork |
| `src/services/captions.ts` | Jimaku lookup, embedded subtitle extraction, SRT/ASS to WebVTT |
| `src/services/previews.ts` | Seek-bar preview frames with ffmpeg |
| `src/services/airdates.ts` | Per-episode air dates |
| `src/services/tracker.ts` | AniList / MyAnimeList / Kitsu import, scrobble and tracking |
| `src/services/autodl.ts`, `selfcheck.ts` | Scheduled auto-downloader and its health checks |
| `src/services/auth.ts`, `tvpairing.ts`, `netip.ts`, `apikeys.ts` | Passwords, sessions, rate limits, TV pairing, client-address resolution, API keys |
| `src/services/jellyfin.ts`, `mailer.ts`, `watch.ts` | Jellyfin rescan, SMTP mail, per-series watch links |
| [`frontend/`](https://github.com/Levitate0/Renzo/tree/main/frontend) | The web UI: Next.js (App Router) built as a static export into `frontend/out` |
| `public/` | The legacy plain-JS UI, kept only as a fallback (`LEGACY_UI=1`) |

### Web UI serving

At startup the server checks for `frontend/out/index.html`. If present (the
normal case, and always in the image) it serves the static export: HTML is sent
`no-store`, hashed `_next/` assets are cached for a year, and any unknown path
falls back to `index.html` so client-side routes work. Next.js bootstraps with
inline `<script>` blocks; their SHA-256 hashes are collected at boot and added
to the Content-Security-Policy, so the CSP never needs `'unsafe-inline'` for
scripts.

Because it is a static export there are no dynamic URL segments. Pages use
query strings, for example `/title/?id=<anilistId>` and
`/watch/?id=<watchId>&ep=<n>`.

### Request pipeline

1. Security headers on every response: `X-Content-Type-Options`,
   `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer`, a strict CSP,
   `Cross-Origin-Opener-Policy: same-origin-allow-popups` (so the tracker
   connect popup can message back), and HSTS on HTTPS requests.
2. A CSRF guard on `/api`: requests whose `Sec-Fetch-Site` is `cross-site` or
   `same-site` are rejected with 403. Together with `SameSite=Lax` cookies this
   stops other sites from riding a session. Non-browser clients do not send the
   header and are unaffected.
3. JSON body limit of 64 KB (512 KB for the avatar upload). Malformed or
   oversized bodies get a JSON 400. Compressed bodies are never inflated; they
   get 415.
4. Authentication (see [Security model](#security-model)).
5. Any unmatched `/api` path answers a JSON 404, never the HTML shell.

## Data store

All persistent state is one file, `DATA_DIR/db.json`:

| Key | Holds |
|---|---|
| `titles` | Shared AniList metadata for every title anyone has opened: names, type, format, episode count, airing status, next airing episode, art, MAL id, cached Kitsu id, series key, air dates |
| `users` | Accounts. Each record also carries that user's private state: library membership, lists, folders, per-episode download state (`eps`), watch progress, resume positions, history, debrid and tracker credentials, preferences, API key |
| `sessions` | Login sessions (token, previous token during rotation, expiry, device name, TV flag) |
| `invites` | Pending invite links |
| `jobs` | Download job rows |
| `settings` | SMTP settings, the secret used to sign download tokens, this install's tracker-OAuth instance key |
| `watch` | Per-series watch-link ids |

Writes are atomic (write `db.json.tmp`, then rename) and serialized; concurrent
saves are coalesced into one write. If `db.json` exists but cannot be parsed the
server refuses to start rather than overwriting it. A missing file means a fresh
install.

`db.json` contains debrid keys, tracker tokens and SMTP credentials in plain
form. Protect the `/data` volume and its backups accordingly.

Some state is deliberately in memory only and is lost on restart: resolved
stream links (8-minute cache), AniList response caches, TV pairing requests,
login and pairing rate limiters, and the auto-downloader status.

## Metadata: AniList

Everything is keyed by **AniList id**. Metadata comes from the AniList GraphQL
API, which allows about 30 requests per minute per IP, shared by the whole
server. Renzo protects that budget:

- a token bucket in front of every request (capacity 30, one slot per 2.2 s);
- on a 429 it believes `Retry-After` and refuses further requests until the
  window reopens; the API then answers **503 with `Retry-After`** instead of
  hanging;
- identical concurrent queries share one request;
- caches: search results 10 minutes, browse rows 30 minutes, title details
  6 hours for airing shows (ending one hour after the next episode airs, never
  sooner than 15 minutes) and 7 days for finished ones, season chains 1 hour.

When AniList fails, the Discover rows fall back to MyAnimeList data through
Jikan. Those cards carry a MAL id; the server fills in the AniList id from its
local MAL-to-AniList map where it already knows it, and otherwise the client
resolves it on click with `GET /api/titles/resolve?mal=<id>`.

## Search, ranking, debrid

This is what happens when someone presses play on an episode that is not on
disk, or when a download job runs.

### 1. Release search

[`torrents.ts`](https://github.com/Levitate0/Renzo/blob/main/src/services/torrents.ts)
queries two public indexes in parallel for each search term:

- the AnimeTosho JSON feed (which aggregates Nyaa and others);
- the Nyaa RSS feed, category "Anime - English-translated", sorted by seeders.

Terms use up to two names (English and romaji):

| Looking for | Queries, in order |
|---|---|
| a series episode | `<name> 05` for each name, then the bare names |
| a movie | `<name> <year>`, then the bare names |
| a batch (fallback when no single-episode release is found) | `<name> batch`, `<name> complete`, then the bare names |

Searching stops once 60 unique releases (by info hash) are collected. Each
release name is parsed for resolution, episode number (`S01E05`, ` - 05`,
`E05`, ...), release group (`[Group] ...` or `...-GROUP`) and whether it is a
batch (`batch`, `complete`, an ascending range such as `01-12`, `Vol. 1`, or a
season marker with no episode number).

### 2. Ranking

- Releases below `MIN_SEEDERS` are dropped, except those reporting 0 seeders
  (the debrid service may still have them cached).
- A single-episode release that is clearly numbered for a **different** episode
  is never a candidate. No release is better than the wrong episode: the attempt
  fails and the auto-downloader tries again later.
- The rest are scored: +5000 for the user's chosen release group for that title;
  +1000 for exactly `PREFERRED_RESOLUTION`, slightly less the further away;
  +3 per seeder up to 200; +600 for the exact episode, +150 for a batch that
  contains it; +400 for a batch when a batch is wanted.

The user's chosen release group comes from the title page's "Preferred release
group" picker, which lists the groups found for that title
(`GET /api/titles/:id/providers`).

### 3. Debrid preparation

[`debrid.ts`](https://github.com/Levitate0/Renzo/blob/main/src/services/debrid.ts)
picks the provider: the user's preferred one if its key is set, otherwise
Real-Debrid if set, otherwise AllDebrid. With neither, the request fails with
`402 realdebrid_required` (the code name is historical and also covers
AllDebrid).

Up to 10 ranked candidates are tried in order. For each one Renzo adds the
magnet to the user's debrid account, selects files and waits for the service to
report it ready:

- **Real-Debrid:** add magnet, select video files (only the wanted episode for
  playback; every still-wanted episode for a download job), poll until
  `downloaded`, then unrestrict the matching link.
- **AllDebrid:** upload magnet, poll status until Ready, read the file tree,
  unlock the matching file's link.

The wait is 45 seconds for interactive playback and 8 minutes for a download
job. A candidate that is not ready in time is deleted from the debrid account
and the next one is tried. Inside a multi-file torrent the file is matched by
parsed episode number; if the episode is not there, the candidate is skipped
rather than serving another episode.

**Batch sharing.** When a download job prepares a batch torrent, every other
episode in it is pointed at the same debrid torrent, so the remaining jobs of a
season grab skip the search and reuse it. Download jobs for the same user and
title are serialized so they do not add duplicate torrents.

## Playback

`GET /api/titles/:id/play/:ep` resolves a playable source in this order:

1. **The user's own downloaded file**, if it still exists on disk. URL:
   `/files/<path>`.
2. **Another account's downloaded copy** of the same episode on this server
   (household sharing). URL: `/sharedfiles/ep/<titleId>/<ep>/<name>`. The URL
   names only the episode; the server looks the copy up again on each request,
   so no account id or folder name reaches the client. Only files recorded on
   that account's downloaded episodes are served; it is not a browsable
   directory. The old `/sharedfiles/<ownerId>/<path>` form is still answered for
   offline copies saved before 1.5.2. This also lets accounts without a debrid
   key play anything the household has already downloaded.
3. **A debrid link**, prepared as above. The URL is the debrid service's direct
   HTTPS link, so the browser streams from the debrid host, not through Renzo.

The response also lists subtitle tracks and, if a download of that episode is
in progress, its status. Resolved links are cached per user and episode for 8
minutes (so the player can pre-resolve the next episode), and concurrent
resolves of the same episode share one attempt. A cached debrid link is dropped
as soon as the episode exists locally.

`/files` and `/sharedfiles` support HTTP range requests and are sent with
`Cache-Control: private, no-store`, because the same `/files/...` path means a
different file for each user. A missing file is a JSON 404. Only video,
subtitles and artwork are served inline; anything else goes out as an
`application/octet-stream` attachment, so a stray HTML file can never run on
Renzo's origin.

Related player features:

- **Resume positions** (`/api/titles/:id/resume`): saved per user and episode,
  last write wins. Positions under 15 s, or within 60 s of the end, are treated
  as "not worth resuming" and delete the entry.
- **Watched** (`POST /api/titles/:id/watched/:ep`): raises the watched-through
  mark, clears that episode's resume point, records history (latest 100
  titles), scrobbles to trackers and, when the last episode of a finished show
  (or a movie) is watched, sets the tracker status to `completed`.
- **Seek-bar preview frames** (`GET /api/titles/:id/preview/:ep?at=<s>`): a
  320 px JPEG per 10-second bucket, extracted with ffmpeg from a local file and
  cached under `DATA_DIR/previews/`. Debrid-only episodes return 404. At most 2
  ffmpeg run at once and 16 wait, at most 4 per user, and each is killed after
  20 seconds. When full, the route answers 503 and the player keeps the static
  thumbnail.
- **Batch resolve** (`POST /api/titles/:id/play`): resolves up to 24 episodes,
  three at a time, answering within 55 seconds. Episodes that did not finish are
  reported as retriable and keep resolving into the stream cache.
- **Download tokens**: `GET /api/titles/:id/offline/:ep` returns the local file
  and subtitle URLs with a `dtoken` query parameter: an HMAC-signed token valid
  for 2 hours and bound to that exact path, so a native downloader can fetch the
  file without the session cookie. Accounts whose downloads are denied get 403
  here.

## Background downloads

`POST /api/titles/:id/download/:ep` (or a season grab, or the auto-downloader)
creates a job. The queue runs `DOWNLOAD_CONCURRENCY` jobs at once (default 1).

| Status | Meaning |
|---|---|
| `queued` | Waiting for a free slot |
| `searching` | Finding a release and preparing it on the debrid service |
| `downloading` | Copying the file from the debrid host to the library |
| `downloaded` | Done |
| `failed` | See the job message; can be retried |

The file is streamed to `<target>.part` and renamed when complete. After that:
`poster.jpg` / `banner.jpg` are saved in the title folder, Jimaku subtitles are
saved as `<video>.<lang>.vtt` (one per language), embedded subtitle tracks are
extracted, and Jellyfin is asked to rescan (if configured).

Limits and recovery:

- at most 100 active jobs per user;
- only video files are ever saved from a torrent. Other files in it (`.html`,
  `.exe` and so on) are skipped;
- "Download now" moves a queued job to the front;
- at startup, interrupted jobs are re-queued, episodes stuck in an active state
  with no job are reset, finished job rows older than a week are pruned, and
  only the newest failed row per episode is kept.

A **season grab** (`POST /api/titles/:id/download-season`) refreshes the
episode count for airing shows, then queues every aired episode the user does
not already have and is not already downloading.

### On-disk layout

Each user's downloads are isolated under their own root:

```
LIBRARY_DIR/
  u/<userId>/
    <Folder>/                       default folder: "Library"
      series/<Title (Year)>/
        poster.jpg  banner.jpg
        Season 01/
          <Title> - S01E05.mkv
          <Title> - S01E05.en.vtt               (Jimaku / saved captions)
          <Title> - S01E05.en.embedded.vtt      (extracted from the release)
      movies/<Title (Year)>/
        <Title (Year)>.mkv
```

Every AniList entry is its own title, so each season of a show gets its own
`<Title (Year)>` folder with episodes numbered from 1 under `Season 01`.
Moving a series to another folder in the UI renames its directories on disk.

## Subtitles

Tracks come from two sources, listed in this order:

1. **Embedded tracks** from a downloaded file. `ffprobe` lists the subtitle
   streams; text formats (SubRip, ASS/SSA, WebVTT, mov_text) are converted to
   WebVTT with `ffmpeg`. Bitmap subtitles (PGS, VobSub) cannot be converted and
   are skipped. Exactly one track per language is kept: the one with the most
   cues, so a sparse "signs & songs" track loses to the dialogue track. This
   runs after each download, and lazily on first play for older downloads.
2. **Jimaku** ([jimaku.cc](https://jimaku.cc)), looked up by AniList id with the
   user's own Jimaku key (or `JIMAKU_API_KEY`). Up to three matching entries
   are read, and files for other episodes are filtered out. Jimaku is a
   Japanese archive, so a file with no recognisable language tag is labelled
   Japanese.

`SUBTITLE_LANGS` restricts both sources. Remote tracks are fetched through
`/api/captions/<id>.vtt`, which converts SRT and ASS to WebVTT (ASS styling is
stripped). That proxy only fetches HTTPS URLs on `jimaku.cc`,
`opensubtitles.com` or `opensubtitles.org` and re-checks every redirect hop, so
it cannot be used to make the server fetch arbitrary URLs.

## Episode air dates

The title page shows each episode's air date (`YYYY-MM-DD`, the Japanese
broadcast date). Renzo reads MyAnimeList's episode list page for the title, and
fills gaps (usually the newest and upcoming episodes) from AniList's airing
schedule. Dates are stored on the title and refreshed every 6 hours for airing
shows and weekly for finished ones; a failed fetch is retried after 30 minutes.
The first fetch for a title is waited on for up to 2.5 seconds.

## Season chains and franchise grouping

AniList models every season, movie, OVA and special as a separate entry linked
by relations. Renzo walks those relations to treat a franchise as one series.

- The walk follows `PREQUEL` and `SEQUEL` edges between TV, TV short, ONA,
  movie, OVA and special entries, so movies that bridge two TV seasons keep the
  chain connected. `SIDE_STORY` and `PARENT` are followed only to attach a
  movie/OVA/special to its parent show, never between two full shows, so a TV
  spin-off stays a separate series.
- Entries are ordered by year, then id. TV, TV short and ONA entries are
  numbered **seasons**. The number in the title ("Season 4", "3rd Season") wins
  over position, so split-cour parts do not shift numbering, and "Part 2" /
  "Cour 2" is shown as a part. Movies, OVAs and specials are **extras**: shown
  in the season row and placed after the season they follow, never numbered.
- "Up next" points to the next released entry in the chain, whatever its
  format (season 1, then the movie that continues it, then season 2).
- Every title gets a **series key**: the lowest AniList id in its chain. It is
  stored on the title only when the walk completed (a rate-limited hop never
  locks in a wrong grouping), together with a chain-rules version so keys are
  recomputed when the rules change.

What is shared across all entries of a series, per user: library membership,
auto-download, folder, and list membership (watchlist, favourites, custom
lists). Opening a title heals any older state into line. What stays per entry:
watch progress and tracker entries (AniList and MAL track each season
separately).

The library and the Updates feed show **one card per series**, represented by
the latest numbered season with the "Season N" suffix stripped from its name.

## Trackers

[`tracker.ts`](https://github.com/Levitate0/Renzo/blob/main/src/services/tracker.ts)
supports AniList, MyAnimeList and Kitsu. Token resolution is described on
[Configuration](Configuration#trackers).

- **Import** (`POST /api/trackers/import`): from AniList, entries that are
  Watching, Rewatching or Planning are imported; Planning entries are added to
  the user's watchlist. From MyAnimeList, up to 60 Watching entries are matched
  to AniList by title search.
- **Scrobble** on watched: AniList progress plus status Watching; MyAnimeList
  watched-episode count plus status watching.
- **Tracking** per title (`GET/POST /api/titles/:id/tracking`): status,
  progress and score (0-10) read from and written to every connected tracker.
  The status vocabulary is lowercase: `watching`, `completed`, `planning`,
  `paused`, `dropped`, `rewatching`.
- With "auto-update tracking status" on (the default), finishing the last
  episode of a finished series sets `completed`.

## Auto-downloader

When `AUTO_DOWNLOAD=true`, a pass runs every `AUTO_DOWNLOAD_INTERVAL_MIN`
minutes ([`autodl.ts`](https://github.com/Levitate0/Renzo/blob/main/src/services/autodl.ts)).
Everything is per user, on that user's own debrid account:

1. For every user with an AniList connection, the AniList list is imported;
   their Watching entries become auto-download targets.
2. For each user who is not download-denied and has a debrid key, the targets
   are the Watching entries plus the titles they flagged **Auto**. Each target
   is added to their library. Airing titles (or titles with an unknown episode
   count) get their metadata refreshed.
3. Aired episodes that are not downloaded or in progress are planned. A failed
   episode is retried after 24 hours, except the newest episode of an airing
   show, which is retried after 2 hours (it most often failed because no release
   was out yet).
4. Episodes are queued round-robin, one per title per round, up to
   `AUTO_DOWNLOAD_MAX_PER_TICK` per user, so one large backlog cannot starve a
   newly aired episode.

Switching **Auto** on for a title also queues its whole aired back catalogue
(every season) immediately, independent of the schedule. The owner can trigger
a pass with `POST /api/autodl/run`.

### Self-check

After every pass (and at boot) a read-only self-check looks for work that is
being silently dropped and shows warnings on the Downloads page:

| Code | Condition |
|---|---|
| `auto_without_debrid` | A user has Auto titles but no debrid key |
| `auto_while_denied` | A user has Auto titles but downloads are denied |
| `stalled_titles` | Auto titles with aired episodes missing, nothing queued, and no progress since the previous pass |
| `no_title_record` | Auto titles with no metadata record |
| `scheduler_off` | Users have Auto titles but `AUTO_DOWNLOAD` is off |
| `scheduler_stale` | No completed pass in 2.5 intervals |

Users see their own and server-wide warnings; staff also see other users'.

## Updates feed and release heads

`GET /api/updates` lists, one card per series: the next unwatched aired episode
of each library series, unwatched library movies, and sequels that are not in
the library yet (released, airing or announced). Sequels are looked up for the
first 20 titles of the library only, to protect the AniList request budget.

`GET /api/library/release-heads` returns each library title's aired-episode
count. Renzo Hub polls it for new-episode notifications. Each call also
refreshes airing metadata for the caller's titles that can still change, within
a 6-second budget.

## Security model

- **Passwords:** scrypt with a per-user random salt, constant-time comparison.
  Login for an unknown username still runs a dummy hash so timing does not
  reveal which usernames exist. At most 2 hashes run at once with 32 waiting,
  plus a separate priority lane for networks the account already signs in from.
  When the queue is full, sign-in answers 503 `Server is busy` instead of
  hanging.
- **Sessions:** an opaque random token in the `fsa_session` cookie (`HttpOnly`,
  `SameSite=Lax`, `Secure` on HTTPS requests). The token rotates every 24 hours;
  the previous token keeps working for 24 hours and is answered with the current
  one, so a client that missed a rotation is not signed out. Logout, password
  change and password reset revoke sessions immediately. "Remember me"
  unchecked gives a browser-session cookie. Use slides a session forward, but
  it ends twice its lifetime after sign-in (at least 180 days: 180 for a
  browser and 730 for a TV with the defaults).
- **Rate limits:** wrong passwords are counted before the password is checked,
  so parallel guesses can't skip the limit. 5 failures within 15 minutes from
  one address (IPv6: one /64), or for one name from one address, lock that
  address out for 15 minutes; 50 from one IPv6 /48 lock the /48. Across all
  networks, an account with 10 failures in an hour is slowed down, each try
  waiting twice as long as the last up to 5 minutes, except from networks where
  it has signed in with its password. Those networks are kept as keyed hashes,
  not addresses. The client address is resolved through `TRUST_PROXY`. Full
  table: [API Reference → Sign-in limits](API-Reference#sign-in-limits).
- **Password reset** asks for the username and always answers the same way,
  after the same short delay. A link (valid 30 minutes) is sent only if the
  account exists, has an email and SMTP is configured, and at most once per
  account every 10 minutes. Requests are limited per address (3 per 15
  minutes), per IPv6 /48 (10) and server-wide (60).
- **Account changes:** changing the email or password needs the current
  password, with 5 wrong tries per account per 15 minutes. Either change
  cancels a pending reset link.
- **Invites** are claimed before the password is hashed, so one link makes one
  account. A manager only sees and revokes their own invites.
- **`AUTH_DISABLED`** answers only local or LAN requests that name a local host,
  which blocks DNS rebinding and anything coming through a tunnel.
- **TV pairing** follows the OAuth device-authorisation shape: the TV gets a
  public 8-character code and a secret device code, a signed-in user approves
  the code at `/tv`, and the TV collects a session by polling. Codes expire after
  10 minutes and are single use. A code locks after 5 wrong attempts from at
  least two different addresses, and creation and failed attempts are
  rate-limited per address.
- **Isolation:** each user's files are served only from their own library root;
  household sharing serves only exact recorded paths; jobs, lists, progress and
  credentials are per user.
- **API keys** (`rk_...`) authenticate only the Jellyfin plugin API, as the
  key's owner. The key is read from the `X-Renzo-Key` header first, and the
  server never puts it into a URL. Playback uses a link from
  `/jellyfin/api/streamurl`, signed and bound to one episode for 6 hours. The
  legacy `RENZO_PLUGIN_KEY` only reaches the plugin's read-only routes.
- **Per-user limits:** 100 folders, 50 lists, 2000 resume points and 20,000
  episode records; episode numbers must be in range. Invited users each have
  their own AniList allowance, and share a guest allowance on top, so they
  can't use up the owner's. The search cache keeps at most 500 entries.
