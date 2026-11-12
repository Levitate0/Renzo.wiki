# Troubleshooting

Start with the logs (`docker compose logs -f renzo`). Every line looks like
`2026-01-01 12:00:00.000 [WARN] (downloader) ...`, where the part in brackets is
the component (`server`, `api`, `downloader`, `torrents`, `realdebrid`,
`alldebrid`, `anilist`, `autodl`, `selfcheck`, `captions`, `auth`, ...). Set
`DEBUG=1` for extra detail.

For per-user state, `GET /api/health` (signed in) reports each debrid
account's status (`premium`, `not-premium`, `connected`, `not-connected`),
whether Jellyfin answers and which trackers are connected. The Downloads page
shows the auto-downloader's self-check warnings.

## The server will not start

**`db.json exists but could not be read; refusing to start rather than overwrite it`**
The database file is corrupt or truncated. Restore `DATA_DIR/db.json` from a
backup. Do not just delete it: with no accounts, the first person to open the
web UI gets to create the owner account.

**`fatal: TRUST_PROXY: unrecognised value ...`**
`TRUST_PROXY` must be a comma-separated list of `none`, `loopback`, `linklocal`,
`uniquelocal`, IP addresses or IPv4 CIDRs (`/1`-`/32`). Fix the value or unset
it.

**Compose says an env file is missing.** `docker-compose.yml` and
`docker-compose.published.yml` read `.env` through `env_file:`. Compose refuses
to start when that file does not exist. Create it (`cp .env.example .env`) or
move the settings into `environment:`.

## Streaming and downloads

**402 / "connect a debrid service".** The account has no Real-Debrid token or
AllDebrid key. Each user adds their own under Account > Credentials. (The
error code is `realdebrid_required` for both providers.)

**Downloads fail with `RD POST /torrents/addMagnet -> 403 ... permission_denied` (error_code 9).**
The Real-Debrid account is not premium. Read-only calls work on free accounts,
so the token looks valid while every add is refused. `GET /api/health` shows
`not-premium`. Renew the subscription or switch to AllDebrid.

**"Could not get an instant stream (nothing cached on your debrid service yet)".**
Renzo tried up to 10 releases and none was ready on the debrid service within
45 seconds. Queue a **download** instead: download jobs wait up to 8 minutes per
release for the debrid service to fetch it. Choosing a popular release group
under "Preferred release group" also helps.

**"No torrents found for this title/episode".**
Neither AnimeTosho nor Nyaa returned a usable release. Common reasons: the
episode aired very recently and no release exists yet; the only releases are
numbered for other episodes (those are deliberately never used); or the title's
English and romaji names do not match how releases are named. For airing shows
the auto-downloader retries the newest episode every 2 hours.

**"torrent holds episode N, not M" / "episode M not present in torrent files".**
A release turned out to contain a different episode. Renzo moves on to the next
release rather than saving the wrong one. If every candidate fails this way the
job fails and can be retried later.

**Debrid returns 451 (`infringing_file`).** The release was taken down on the
debrid side. Renzo skips to the next candidate automatically.

**"Downloads are disabled for your account".** Staff denied downloads for this
user (Users page). Streaming still works.

**"Too many active downloads (max 100)".** Each user can have at most 100
queued or running jobs. Wait for some to finish.

**Downloads are slow to start.** By default jobs run one at a time server-wide
(`DOWNLOAD_CONCURRENCY=1`). Raise it if your debrid account tolerates parallel
adds.

**Moving a series to another folder did not move the files.** The rename
happens inside your user's library directory; look for `move failed` in the
`library` log. Usually a permissions problem on the `/library` volume.

## Auto-download does nothing

Check the warnings at the top of the Downloads page; they come from the
self-check and name the cause:

| Warning | Fix |
|---|---|
| Auto-downloader is off | Set `AUTO_DOWNLOAD=true` and restart |
| No debrid service connected | Add a debrid key for that account |
| Downloads are disabled for this account | Staff must re-allow downloads |
| Titles have aired episodes missing with nothing queued | Look for failed jobs on the Downloads page and their messages |
| No metadata yet | AniList could not be reached for those titles; it heals on a later pass |
| Has not completed a pass | The pass is stuck or crashing; check the `autodl` log |

Remember that each pass queues at most `AUTO_DOWNLOAD_MAX_PER_TICK` episodes per
user, so a large back catalogue takes several passes, and that only users with
an AniList connection get their Watching list imported.

## AniList rate limiting

**"AniList is rate-limiting this server - try again in about N s" (HTTP 503).**
AniList allows about 30 requests per minute per IP, and that budget is shared by
everything the server does: browse rows, search, title pages, season-chain
walks, the Updates feed, the auto-downloader and tracker calls. It is most
likely right after a restart (caches are empty) and with large libraries. It
clears by itself; the server stops calling AniList until the window reopens.
The Discover rows fall back to MyAnimeList data in the meantime.

**Seasons appear as separate cards, or season numbers look wrong.**
A season-chain walk that hit the rate limit is incomplete. Incomplete chains are
not stored and are retried after about 2 minutes, so the grouping heals once
AniList answers again.

## Sign-in and proxies

**Everyone gets "Too many failed attempts" at once, or every log line shows the
same client address.**
Renzo cannot see real client addresses, so all visitors share one rate-limit
bucket. Your reverse proxy is connecting from an address that is not in
`TRUST_PROXY`. Check the `trust proxy: ...` line at startup and the
`login ok: <user> from <address>` lines, then set `TRUST_PROXY` to the address
the proxy connects from (with Docker bridge networking that is often the bridge
gateway, not `127.0.0.1`). See [Installation](Installation#behind-a-reverse-proxy).

**Cookies are not marked `Secure` / no HSTS behind an HTTPS proxy.**
Same cause: `X-Forwarded-Proto` is only believed from a trusted proxy.

**A TV shows a `localhost` address for pairing.**
`PUBLIC_URL` is unset or a loopback address, so Renzo used the `Host` header of
the TV's own request. Set `PUBLIC_URL` to the address other devices use.

**Invite or password-reset links point to the wrong host.** They are built from
`PUBLIC_URL`.

**"Forgot password" never sends anything.** The account needs an email address
and the owner must configure SMTP (Settings). The endpoint always answers the
same way on purpose, so it cannot be used to discover accounts.

**A client keeps getting signed out.** Session tokens rotate daily and the new
token arrives in a `Set-Cookie` header on an ordinary response. A client that
ignores it keeps working for 24 hours on the old token and is then signed out.
Store every `Set-Cookie` you receive.

## Subtitles

**The caption menu is empty.**
- For streamed (not downloaded) episodes the only source is Jimaku. The user
  needs a Jimaku key (Account > Credentials), or the server needs
  `JIMAKU_API_KEY`.
- Jimaku is mostly Japanese. English usually comes from the release itself and
  is only available once the episode is downloaded.
- Embedded extraction needs `ffmpeg` / `ffprobe` (included in the image).
  Picture-based subtitles (PGS, VobSub) cannot be converted and are skipped.
- `SUBTITLE_LANGS` may be filtering the language out.

**Subtitles lose their styling.** ASS subtitles are converted to plain WebVTT;
positioning and styling are dropped.

## Other

**Jellyfin does not pick up new downloads.** Set both `JELLYFIN_URL` and
`JELLYFIN_API_KEY`, and make sure the Jellyfin library points at the same files
(downloads live under `LIBRARY_DIR/u/<userId>/<Folder>/{series,movies}/`).
`GET /api/health` shows `"jellyfin": false` when Jellyfin does not answer.

**"Auth site not configured" when connecting AniList or MyAnimeList.**
The one-click connect needs an external token service
(`AUTHSITE_SERVICE_KEY`). Without one, paste an access token into the AniList,
MyAnimeList or Kitsu field instead.

**No seek-bar preview thumbnails.** Previews are made from a local file. Debrid
streams have none.

**No episode air dates.** Dates come from MyAnimeList's episode page and
AniList's airing schedule. Older shows that AniList never tracked live, and
titles without a MyAnimeList id, may have none. A failed lookup is retried after
30 minutes.

**A rebuilt web UI does not show up (running from source).** The server reads
`frontend/out` at startup. Restart it after `npm run build` in `frontend/`.
