# Configuration

Renzo has three layers of configuration:

1. **Environment variables** - server-wide, read once at startup. Listed below.
2. **Server settings in the web UI** - SMTP, stored in the database (owner only).
3. **Per-user settings in the web UI** - debrid keys, subtitles, trackers,
   defaults, appearance. Each account has its own.

All server-side state lives in `DATA_DIR/db.json`.

When running from source, variables are also read from a `.env` file in the
working directory (via `dotenv`). The repo's
[`.env.example`](https://github.com/Levitate0/Renzo/blob/main/.env.example) is a
starting point. Source of truth for every default:
[`src/config.ts`](https://github.com/Levitate0/Renzo/blob/main/src/config.ts).

Boolean variables accept `1`, `true`, `yes` or `on` (case-insensitive); anything
else is false. Integer variables fall back to their default when they don't
parse.

## Environment variables

### Server and storage

| Variable | Default | Meaning |
|---|---|---|
| `PORT` | `8787` | TCP port for the web UI, API and media. |
| `PUBLIC_URL` | `http://localhost:<PORT>` | The external base URL. Used to build invite links, password-reset links and the "Renzo URL" shown next to a user's API key. For TV pairing, a loopback or unparseable value is treated as unset and the address is taken from the request's `Host` header instead. |
| `TRUST_PROXY` | `loopback` | Which upstream hops may tell Renzo the client's address (`CF-Connecting-IP` / `X-Forwarded-For`) and protocol. A comma-separated list of `loopback`, `linklocal`, `uniquelocal`, IP addresses and IPv4 CIDRs (`/1` to `/32`), or `none` (also `false`, `off`, `0`, `no`) when nothing is in front. `true`/`yes`/`on`/`1`/`local`/`localhost` are read as `loopback` with a warning. Any other value stops the server at boot with an explanation. See [Installation](Installation#behind-a-reverse-proxy). |
| `DATA_DIR` | `./data` | Database (`db.json`) and caches (seek-bar preview frames under `previews/`). The image sets `/data`. |
| `LIBRARY_DIR` | `./library` | Downloaded media. Each user gets `u/<userId>/` inside it. The image sets `/library`. |
| `LEGACY_UI` | unset | `1`/`true`/`yes`/`on` serves the old plain-JS UI from `public/` instead of the Next.js UI. Emergency fallback only. The legacy UI is also served automatically when `frontend/out/index.html` does not exist (for example a source checkout where the frontend was never built). |
| `DEBUG` | off | Enables debug-level log lines. `true`, `1`, `yes` or `on` turn it on; anything else (including `false` and empty) leaves it off. |

### Accounts and sessions

| Variable | Default | Meaning |
|---|---|---|
| `SESSION_TTL_DAYS` | `30` (min 1) | Lifetime of a browser session. A remembered session that keeps being used is extended every time its token rotates (daily), but never past twice this value after sign-in, and at least 180 days (180 days with the default). |
| `TV_SESSION_TTL_DAYS` | `365` (min 1) | Lifetime of a session created by TV pairing. The same cap applies: 730 days after pairing with the default. |
| `AUTH_DISABLED` | `false` | Skips login completely: every request runs as a built-in owner account named `local`. Only for a fully trusted LAN. Never enable it on anything reachable from the internet. Even so, Renzo then only answers requests from this host or its LAN that use a local host name (`localhost`, a LAN IP, a single-label name, `.local`, `.lan`, `.home.arpa`, `.internal`, or the host of `PUBLIC_URL`). Requests from public addresses, through a Cloudflare tunnel, or naming another host get 403. This blocks DNS rebinding. |

### Debrid and release search

| Variable | Default | Meaning |
|---|---|---|
| `REALDEBRID_TOKEN` | empty | Only seeds the Real-Debrid token of the **first** account (the owner) when it is created. It is not a shared token; every user sets their own in the UI. |
| `PREFERRED_RESOLUTION` | `1080` | Resolution that release ranking favours (`2160`, `1080`, `720`, `480`). Closer resolutions score higher than distant ones. |
| `MIN_SEEDERS` | `1` | Releases below this seeder count are dropped from ranking. Releases reporting **0** seeders are always kept, because the debrid service may still have them cached. |
| `DOWNLOAD_CONCURRENCY` | `1` (min 1) | How many background download jobs run at once, server-wide. The default is serial on purpose: bursts of magnet adds can trigger debrid-side rate limiting. |

### Auto-downloader

| Variable | Default | Meaning |
|---|---|---|
| `AUTO_DOWNLOAD` | `false` | Turns the scheduled auto-downloader on. Without it, titles flagged "Auto" are only back-filled when the flag is switched on, and the Downloads page shows a warning that the scheduler is off. |
| `AUTO_DOWNLOAD_INTERVAL_MIN` | `60` | Minutes between passes, clamped to 5 minutes .. 1 week. The first pass runs about 20 seconds after startup. |
| `AUTO_DOWNLOAD_MAX_PER_TICK` | `6` (min 1) | Most episodes queued **per user** per pass. Large backlogs drain over several passes. |

How a pass works is described on [Architecture](Architecture#auto-downloader).

### Subtitles

| Variable | Default | Meaning |
|---|---|---|
| `JIMAKU_API_KEY` | empty | Shared fallback Jimaku key, used for users who have not saved their own. |
| `SUBTITLE_LANGS` | empty (all) | Comma-separated language codes to keep, for example `en` or `en,ja`. Applies to embedded tracks extracted from downloads and to Jimaku results. Empty keeps every language. |

### Jellyfin

| Variable | Default | Meaning |
|---|---|---|
| `JELLYFIN_URL` | empty | Base URL of a Jellyfin server. With `JELLYFIN_API_KEY`, Renzo calls Jellyfin's library refresh after every finished download. |
| `JELLYFIN_API_KEY` | empty | Jellyfin API key for the refresh call. |
| `RENZO_PLUGIN_KEY` | empty | Legacy shared key for the Renzo Jellyfin plugin. A request presenting it runs as the owner account, but only on the plugin's read-only routes, and the server logs a warning when it is used. Leave it unset: use each user's personal API key with plugin 1.0.4 instead. See [Installation → Jellyfin](Installation#optional-jellyfin). |
| `RENZO_PLUGIN_MANIFEST_URL` | the manifest in this repo on GitHub | Plugin repository URL shown to users under **Account > API key**. |

### Trackers

Tracker tokens are normally per user (connected in the UI). These variables are
server-wide fallbacks:

| Variable | Default | Meaning |
|---|---|---|
| `ANILIST_TOKEN` | empty | AniList access token for the **instance owner** (the earliest account with the owner role), used when the owner hasn't connected their own. Other users never use it. It is also copied onto the owner account at creation. |
| `MAL_TOKEN` | empty | Same, for MyAnimeList. |
| `KITSU_TOKEN` | empty | Same, for Kitsu (not copied onto the owner). |
| `AUTHSITE_URL` | maintainer-specific | Base URL of an external tracker token service used server-to-server. |
| `AUTHSITE_PUBLIC_URL` | maintainer-specific | The same service's public base URL, used by the browser for the "Connect" popup. |
| `AUTHSITE_SERVICE_KEY` | empty | Key for that service. **Empty disables the integration**: the "Connect AniList / MyAnimeList" buttons are hidden behind an "Auth site not configured" message and users paste tokens instead. |

Token resolution for each tracker, highest priority first: the user's own
token; then, **for the instance owner only**, the matching environment variable
and then the external token service (when `AUTHSITE_SERVICE_KEY` is set). Those
two are one tracker account each, so other users don't scrobble until they
connect their own tracker. The `AUTHSITE_*` defaults point at
the maintainer's own deployment. If you do not run a compatible token service,
leave `AUTHSITE_SERVICE_KEY` empty.

## Server settings in the web UI

**Settings > Email (SMTP)** - owner only. Host, port, implicit TLS on/off
(`secure`: on for port 465, off for STARTTLS), username, password and From
address. A **Send test** button mails a test message. Saving with an empty host
clears SMTP. Leaving the password blank keeps the stored one. SMTP is needed for
emailed invites and for password reset.

## Per-user settings

Stored on the user's record in `db.json` and edited from the account menu.

| Where | Setting |
|---|---|
| Account > Account | Email address (used for password reset; changing it asks for your current password), password change (signs out every other session), avatar (PNG/JPEG/WebP up to 256 KB, or fetched from Gravatar). Changing the email or password cancels any pending reset link. Five wrong current passwords lock both changes for 15 minutes. |
| Account > Credentials | Real-Debrid token, AllDebrid key, preferred provider when both are set, Jimaku key, AniList / MyAnimeList connection (popup or pasted token), Kitsu token (pasted only). Keys are saved even if the live validation check is inconclusive; a Jimaku key is rejected only on a definite 401. |
| Account > Defaults | What happens when a title first enters your library: a tracking status to set, auto-download on/off, and a folder. Also "auto-update tracking status" (default on) and preferred caption language (default `en`, or `off`). |
| Account > API key | Your personal `rk_...` key for the Jellyfin plugin and other external clients, with a rotate button, plus the Renzo URL and plugin repository URL. Treat the key like a password. |
| Account > Devices | Every signed-in session (browsers and paired TVs) with last-seen time; revoke any of them. |
| Appearance | Theme preset (Renzo, AMOLED, Midnight, Sakura, Matcha, Ember, Ocean) and optional custom accent / background colours. |

A few preferences live only in the browser (localStorage), not on the server:
the 18+ content filter, player Autoplay and Skip countdown, and the card size.

## Roles

| Role | Can |
|---|---|
| `owner` | Everything. Exactly one, created at first-run setup. Manages SMTP, changes roles, runs the auto-downloader on demand. Cannot be deleted, demoted or download-denied. |
| `manager` | Staff: list users, create plain users and invites, delete or download-deny plain users, see all download jobs and server-wide self-check warnings. A manager only sees and revokes the invites they created. |
| `user` | Their own library, lists, downloads and settings. |

The owner can create managers (directly or by invite); managers can only create
plain users.

## Per-user limits

To keep one account from growing the database or the server's load without
bound, each user is capped at 100 folders, 50 lists, 2000 resume points (the
oldest are dropped) and 20,000 episode records. Episode numbers must be in range
for the title. Invited users each get their own share of the AniList allowance,
so one user's searching can't use up everyone's; the owner is exempt. See
[Security](Security).
