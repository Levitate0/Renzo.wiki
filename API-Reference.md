# API Reference

Every HTTP route the server exposes, grouped by area. The web UI and Renzo Hub
both use this API. The source is in
[`src/routes/`](https://github.com/Levitate0/Renzo/tree/main/src/routes) and
[`src/server.ts`](https://github.com/Levitate0/Renzo/blob/main/src/server.ts).

## Conventions

- Bodies are JSON (`Content-Type: application/json`), at most 64 KB (512 KB for
  `POST /api/account/avatar`). Responses are JSON unless noted.
- Path ids are **AniList ids** (`:id`) and episode numbers (`:ep`, 1 for a
  movie). Endpoints that take a title id fetch the title from AniList the first
  time it is seen.
- Errors are `{ "error": "<message>" }` with a meaningful status.

### Authentication

| Label | Meaning |
|---|---|
| Public | No session needed |
| Session | A valid `fsa_session` cookie |
| Staff | Session with role `owner` or `manager` |
| Owner | Session with role `owner` |
| Session or dtoken | Session cookie, or a `?dtoken=` download token minted for that exact path |
| API key | A personal API key in `?key=` or the `X-Renzo-Key` header |

A session is created by `POST /api/auth/login` (or setup, invite accept,
password reset, TV pairing) and returned as a `Set-Cookie` header:
`fsa_session=<token>; Path=/; HttpOnly; SameSite=Lax` (+ `Max-Age` when
remembered, + `Secure` over HTTPS). Non-browser clients must store the cookie
and send it back.

The token **rotates** about once a day: any authenticated response may carry a
new `Set-Cookie`, and clients must replace their stored token when it does. The
previous token is still accepted for 24 hours, and a request made with it is
answered with the current token.

With `AUTH_DISABLED=true` every request is treated as a built-in owner account.

### Common status codes

| Status | Meaning |
|---|---|
| 401 | No valid session. Body `{"error":"setup_required"}` when no account exists yet, otherwise `{"error":"unauthorized"}` |
| 402 | `{"error":"realdebrid_required"}`: the user has no debrid service (Real-Debrid or AllDebrid) connected |
| 403 | Wrong role, downloads denied for this account (`"Downloads are disabled for your account"`), or a cross-site browser request blocked by the CSRF guard (`"cross-origin request blocked"`) |
| 503 | AniList is rate-limiting the server. Has a `Retry-After` header (seconds) |

The CSRF guard rejects any `/api` request whose `Sec-Fetch-Site` header is
`cross-site` or `same-site`.

## Server

| Method | Path | Auth | Purpose |
|---|---|---|---|
| GET | `/version` | Public | `{ "build": "<id>" }`. The id changes on every server start. Sent with `Cache-Control: no-store` and `Access-Control-Allow-Origin: *`. Used by the container health check |
| GET | `/api/health` | Session | Status for the current user: `realdebrid` and `alldebrid` (`not-connected`, `connected`, `premium` or `not-premium`), active `debrid` provider, `jellyfin` (`true`, `false` or `not-configured`), `trackers` `{anilist, mal, kitsu}` booleans, `authsite` `{enabled, url}` |

## Auth (`/api/auth`)

| Method | Path | Auth | Purpose |
|---|---|---|---|
| GET | `/api/auth/me` | Public | `{ user }` for a valid session (and renews/rotates its cookie), `{ setupRequired: true }` when no account exists, `{ user, authDisabled: true }` in auth-disabled mode, otherwise 401 |
| POST | `/api/auth/setup` | Public | First-run only. Body `{ username, password }`. Creates the owner and signs in. 403 once any account exists |
| POST | `/api/auth/login` | Public | Body `{ username, password, remember? }` (`remember` defaults to true). 401 on bad credentials, 429 after 5 failures in 15 minutes from one address |
| POST | `/api/auth/logout` | Public | Deletes the session and clears the cookie |
| GET | `/api/auth/invite/:token` | Public | Checks an invite: `{ valid, role, username, presetUsername }` or 404 |
| POST | `/api/auth/invite/accept` | Public | Body `{ token, username?, password }`. Creates the account and signs in |
| POST | `/api/auth/forgot` | Public | Body `{ username }`. Always `{ ok: true }`; emails a 30-minute reset link when possible. 429 after 3 requests in 15 minutes |
| GET | `/api/auth/reset/:token` | Public | Checks a reset token: `{ valid, username }` or 404 |
| POST | `/api/auth/reset` | Public | Body `{ token, password }`. Sets the password, revokes all sessions, signs in |

### TV pairing

| Method | Path | Auth | Purpose |
|---|---|---|---|
| POST | `/api/auth/tv/code` | Public | TV side. Body `{ deviceName? }`. Returns `{ userCode, deviceCode, verificationUrl, expiresIn: 600, interval: 5 }`. 429 when this address asks too often, 503 when too many pairings are pending server-wide |
| POST | `/api/auth/tv/poll` | Public | TV side. Body `{ deviceCode }`. Returns `{ status }`: `pending`, `denied` or `expired` (unknown codes also read as `expired`); once approved, `{ status: "approved", user }` with a TV session cookie. A device code is single use |
| POST | `/api/auth/tv/lookup` | Session | Approver side. Body `{ userCode }`. Shows what would be approved (device name, requesting address, account) |
| POST | `/api/auth/tv/approve` | Session | Body `{ userCode }`. Approves the pairing as the caller |
| POST | `/api/auth/tv/deny` | Session | Body `{ userCode }` |

Lookup/approve/deny errors: 404 unknown code, 410 expired, 409 already used,
429 locked or throttled.

## Account (`/api/account`, Session)

Most of these return the updated public user object (`id`, `username`, `role`,
`email`, which credentials are connected, `theme`, `addDefaults`, `autoStatus`,
`ccLang`, avatar). Secrets are never returned.

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/account/password` | Body `{ currentPassword, newPassword }`. Revokes every other session and re-issues this one |
| GET | `/api/account/sessions` | Your devices: `[{ id, deviceName, tv, createdAt, expiresAt, lastSeenAt, current }]`. `id` is an opaque handle, not the token |
| DELETE | `/api/account/sessions/:id` | Revoke one device. Revoking the current one also clears the cookie |
| POST | `/api/account/avatar` | Body `{ avatarBase64, contentType }` (PNG, JPEG or WebP, up to 256 KB). Empty `avatarBase64` removes it |
| POST | `/api/account/avatar/gravatar` | Body `{ email }`. Returns the Gravatar image as base64 without saving it |
| POST | `/api/account/theme` | Body `{ preset, accent?, bg? }` (colours as `#rrggbb`) |
| POST | `/api/account/email` | Body `{ email }` (empty clears it) |
| GET | `/api/account/apikey` | `{ apiKey, renzoUrl, manifestUrl }`. Creates the key if missing |
| POST | `/api/account/apikey/rotate` | New key; the old one stops working |
| POST | `/api/account/add-defaults` | Body `{ track?, autoDownload?, folder?, autoStatus?, ccLang? }`. `track` is a tracking status, `ccLang` a 2-3 letter code or `off` |
| POST | `/api/account/realdebrid` | Body `{ token }` (empty removes it). Saved first, then checked; response adds `premium` |
| POST | `/api/account/alldebrid` | Body `{ key }` (empty removes it). Response adds `premium` |
| POST | `/api/account/debrid` | Body `{ provider }`: `realdebrid`, `alldebrid`, or anything else for automatic |
| POST | `/api/account/jimaku` | Body `{ key }`. 400 if Jimaku rejects it as invalid |
| POST | `/api/account/trackers` | Body with any of `{ anilistToken, malToken, kitsuToken }` (empty removes) |
| POST | `/api/account/oauth/:provider/start` | `provider` is `anilist` or `mal`. Starts a connect flow through the external token service; returns `{ authUrl, state }`. 502 if the service fails |
| POST | `/api/account/oauth/:provider/poll` | Body `{ state }`. `{ pending: true }` until the user finishes, then `{ connected: true, user }` |

## Users, invites, SMTP

| Method | Path | Auth | Purpose |
|---|---|---|---|
| GET | `/api/users` | Staff | All accounts (public fields) |
| POST | `/api/users` | Staff | Body `{ username, password, role?, email? }`. Only the owner can create a `manager` |
| POST | `/api/users/:id/role` | Owner | Body `{ role }`: `manager` or `user` |
| POST | `/api/users/:id/downloads` | Staff | Body `{ denied }`. Managers can only change plain users |
| DELETE | `/api/users/:id` | Staff | Delete an account (not the owner, not yourself; managers only plain users) |
| GET | `/api/invites` | Staff | Open invites with their URLs |
| POST | `/api/invites` | Staff | Body `{ email?, username?, role? }`. Returns `{ token, role, url, emailed }`. Valid 7 days |
| DELETE | `/api/invites/:token` | Staff | Revoke an invite |
| GET | `/api/smtp` | Owner | SMTP settings without the password (`hasPassword` instead), or `null` |
| POST | `/api/smtp` | Owner | Body `{ host, port, secure, user, pass, from }`. Empty `host` clears SMTP; empty `pass` keeps the stored one |
| POST | `/api/smtp/test` | Owner | Body `{ to }`. Sends a test email |

## Discover

All Session.

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/discover/trending` | Browse row (falls back to MyAnimeList data when AniList fails) |
| GET | `/api/discover/recommended` | Browse row |
| GET | `/api/discover/new-season` | Browse row |
| GET | `/api/discover/search?q=&type=` | AniList search. `type` is `series` or `movie` (optional) |
| GET | `/api/titles/resolve?mal=<malId>` | Map a MyAnimeList id to `{ id }` (AniList), for MAL-sourced cards |

Cards are `{ id, type, title, year, poster, genres, content }`, where `content`
lists adult categories (`hentai`, `ecchi`, `erotica`) for client-side
filtering. MAL fallback cards carry `malId` and `source: "mal"`.

## Library, folders, lists

All Session. Library, folder and list changes apply to every season of a
series.

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/library?list=&folder=` | Your library, one card per series. Optional filter by list name or folder name. Cards add `inLibrary`, `lists`, `folder`, `downloaded`, `upNext`, `seasonCount` |
| POST | `/api/library` | Body `{ anilistId }`. Adds the series (all seasons), applying your add-defaults |
| DELETE | `/api/library/:id` | Removes the whole series from your library, lists and auto-download set. Files stay on disk |
| GET | `/api/library/release-heads` | `{ now, titles: [{ id, type, title, poster, aired, status, content }] }`. Aired-episode counts for new-episode notifications |
| GET | `/api/folders` | `[{ name, count, default }]` |
| POST | `/api/folders` | Body `{ name }` (letters, digits, space, `_`, `-`; up to 48 characters). 409 if it exists |
| DELETE | `/api/folders/:name` | Delete a folder; its titles move (with their files) to the default folder |
| POST | `/api/titles/:id/folder` | Body `{ folder }`. Moves the series and its files; creates the folder if new |
| GET | `/api/lists` | `{ "<list>": <count> }` |
| POST | `/api/titles/:id/lists` | Body `{ list, on }`. List names are lower-cased, `a-z 0-9 space _ -`, up to 40 characters. Built-in names used by the UI: `watchlist`, `favorites` |

## Titles and tracking

All Session.

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/titles/:id` | Full detail: metadata, `episodeList` (`number`, `status`, `hasFile`, `progress`, `aired`, `thumbnail`, `epTitle`, `airDate`), `seasons`, `seasonNum`, `seasonPart`, `seasonKind`, `seasonFormat`, `nextUp`, `duration`, `watchedThrough`, `lists`, `inLibrary`, `folder`, `folders`, `provider`, `autoDownload`, `seriesKey` |
| GET | `/api/titles/:id/providers` | Release groups found for the title: `[{ group, count, maxSeeders, resolutions }]` |
| POST | `/api/titles/:id/provider` | Body `{ group }`. Pin a release group for this title; empty for automatic |
| GET | `/api/titles/:id/tracking` | `{ anilist?, mal?, kitsu? }`, each `{ status, progress, score, total }` or `null` on failure; absent when not connected |
| POST | `/api/titles/:id/tracking` | Body `{ status?, progress?, score? }`. Pushes to every connected tracker; returns the fresh state |
| POST | `/api/trackers/import` | Import from connected trackers: `{ anilist, mal }` counts |
| POST | `/api/titles/:id/watch` | Creates or returns a watch-link id: `{ watchId, titleId }` |
| GET | `/api/watch/:watchId` | `{ titleId, resumeEp, temp }` for your own watch link |

## Playback, progress, history

All Session.

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/titles/:id/play/:ep` | Resolve a stream: `{ source, url, filename, subtitles: [{ id, label, lang }], downloading? }`. `source` is `local`, `realdebrid` or `alldebrid`. Can take up to about 45 seconds for an uncached debrid resolve |
| POST | `/api/titles/:id/play` | Batch resolve. Body `{ episodes: [n, ...] }` (24 per call). Returns `{ results: [{ ep, ok, stream?, error?, retriable? }] }` within about 55 seconds; 402 if no debrid is connected |
| GET | `/api/titles/:id/offline/:ep` | For a locally available episode: `{ source: "local", url, subtitles: [{ label, lang, src }] }` with path-bound `dtoken` parameters (valid 2 hours). 409 if not on the server |
| GET | `/api/titles/:id/preview/:ep?at=<seconds>` | JPEG seek-bar frame from a local file (10-second buckets). 404 when not local |
| GET | `/api/captions/:id.vtt` | A subtitle track from a play response, as WebVTT (`text/vtt`). 404 if a local track is gone |
| GET | `/api/titles/:id/resume` | `{ "<ep>": { positionMs, durationMs, updatedAt } }` |
| POST | `/api/titles/:id/resume/:ep` | Body `{ positionMs, durationMs }`. Positions under 15 s or within 60 s of the end delete the entry instead (`saved: null`) |
| DELETE | `/api/titles/:id/resume/:ep` | Clear one resume point |
| POST | `/api/titles/:id/watched/:ep` | Mark watched (only ever raises progress), add to history, scrobble. Returns `{ ok, upNext }` |
| POST | `/api/titles/:id/progress` | Body `{ ep }`. Set watched-through exactly (0 clears; can go down). Returns `{ id, watchedThrough, upNext }` |
| GET | `/api/history` | Up to 60 recent titles as cards with `ep` and `at` |
| GET | `/api/updates` | Updates feed: `[{ kind: "episode" or "movie" or "season", id, type, title, poster, ep?, latest?, releasing?, upcoming?, year?, season, seasonPart, content }]` |

## Downloads

All Session unless noted.

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/titles/:id/download/:ep` | Queue one episode. Returns the job. 402 without debrid, 403 if downloads are denied |
| POST | `/api/titles/:id/download-season` | Queue every aired episode you do not have. Returns `{ queued, episodes }` |
| POST | `/api/titles/:id/retry/:ep` | Clear the failed job and search again from scratch |
| POST | `/api/titles/:id/auto` | Body `{ enabled }`. Auto-download for the whole series; enabling also queues the aired back catalogue |
| GET | `/api/jobs` | Active and failed jobs, plus jobs finished in the last minute: `[{ id, titleId, episode, status, progress, message, title, mine }]`. Plain users see only their own. `progress` is a 0-1 fraction |
| POST | `/api/jobs/:id/prioritize` | Move a queued job to the front. `{ ok }` is false if it is already running |
| GET | `/api/autodl/status` | Auto-downloader state: `enabled`, `intervalMin`, `maxPerTick`, `running`, `lastRun`, `lastQueued`, `trackedTitles`, `scope` (`server` for staff, `you` otherwise), `canRun`, `checks` (self-check warnings) |
| POST | `/api/autodl/run` | **Owner.** Run a pass now; returns `{ queued }` |

## Media files

| Method | Path | Auth | Purpose |
|---|---|---|---|
| GET | `/files/<path>` | Session or dtoken | A file from your own library root, with HTTP range support. `Cache-Control: private, no-store`. JSON 404 if missing |
| GET | `/sharedfiles/<ownerId>/<path>` | Session or dtoken | Another account's downloaded episode, only for exact paths recorded on that account's downloaded episodes |
| GET | `/dl/captions/:id.vtt` | Session or dtoken | Same as `/api/captions/:id.vtt`, for cookie-less native downloaders |

## Jellyfin plugin API

Used by the Renzo Jellyfin channel plugin. Every route needs a personal API key
(`?key=` or `X-Renzo-Key`), and runs as the key's owner, on their debrid account
and their library. The legacy `RENZO_PLUGIN_KEY` maps to the owner.

| Method | Path | Purpose |
|---|---|---|
| GET | `/jellyfin/api/groups` | `{ folders, lists }` (non-empty lists only) |
| GET | `/jellyfin/api/library?folder=&list=` | Library items (whole library when neither is given) |
| GET | `/jellyfin/api/catalog?cat=&q=` | `cat` is `trending` (default), `season` or `recommended`; `q` searches instead |
| GET | `/jellyfin/api/episodes?id=` | Aired episodes with titles and thumbnails |
| GET | `/jellyfin/api/stream?id=&ep=` | 302 redirect to a playable URL: your local file (via `/jellyfin/api/file`) or a debrid link. 409 when only another account's copy exists, 402 without debrid |
| GET | `/jellyfin/api/file?p=` | Ranged streaming of a file from your library |
