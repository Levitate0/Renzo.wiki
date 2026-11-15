# Renzo

Renzo is a self-hosted anime server with its own web UI. It is a one-service
"arr" for anime: you search the catalogue, press play, and Renzo finds a
release, prepares it on your debrid account (Real-Debrid or AllDebrid) and
streams it straight away. It can also download episodes into a per-user
library on the server, keep subtitles next to them, track what you watch on
AniList / MyAnimeList / Kitsu, and pick up newly aired episodes on a schedule.

There is no Sonarr, Radarr, rclone or FUSE mount involved. It is one Node.js
process with a JSON database, served as one container image:
`ghcr.io/levitate0/renzo` (linux/amd64 and linux/arm64).

## Where Renzo fits

Renzo is one part of a small ecosystem:

| Project | What it is |
|---|---|
| **Renzo** (this repo) | Anime server + web UI |
| **Renzo Shiori** | Manga server + web UI |
| **Renzo Hub** | The native client for both servers: Android, Android TV and Windows |

Renzo Hub is the only native client. It talks to the same HTTP API the web UI
uses (see [API Reference](API-Reference)). Older standalone Renzo apps (an
Electron desktop shell, a Capacitor app and a separate Android TV app) have been
retired; use the web UI or Renzo Hub.

## Pages

- [Installation](Installation) - run the published image with Docker, first-run setup, reverse proxy
- [Configuration](Configuration) - every environment variable and per-user setting
- [Features](Features) - user guide to everything the web UI does
- [Architecture](Architecture) - how search, ranking, debrid, downloads, streaming, subtitles and season grouping work
- [API Reference](API-Reference) - every HTTP route, grouped, with auth and parameters
- [Development](Development) - build from source, run locally, build the image
- [Releasing](Releasing) - tag a version, CI publishes the multi-arch image, write the release page
- [Troubleshooting](Troubleshooting) - real failure modes and what to check first
- [Security](Security) - sign-in limits, sessions, the Jellyfin plugin key, sharing and resource limits

## Quick facts

- One listening port: **8787** (web UI, API and media).
- Two volumes: **`/data`** (the database and caches; back this up) and
  **`/library`** (downloaded video and subtitles).
- Accounts are per user. Each user brings their **own** debrid account, and
  their library, lists and downloads are isolated from everyone else's.
- A debrid account (Real-Debrid or AllDebrid) is required to stream or
  download anything that is not already on disk. Renzo never downloads
  torrents from your own IP.
- Metadata and artwork come from AniList (with a MyAnimeList/Jikan fallback for
  the browse rows when AniList is rate-limiting).
