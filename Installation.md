# Installation

The supported way to run Renzo is the published container image,
`ghcr.io/levitate0/renzo`. It is built for `linux/amd64` and `linux/arm64` and
includes `ffmpeg`/`ffprobe` (used for subtitle extraction and seek-bar
previews). To build it yourself, see [Development](Development).

## Requirements

- Docker with the Compose plugin (or any OCI runtime).
- A **premium** Real-Debrid or AllDebrid account for each person who will
  stream or download. Each user enters their own key in the web UI; nothing
  debrid-related goes into the server config.
- Optional: a [Jimaku](https://jimaku.cc) API key for Japanese subtitles,
  a Jellyfin server to rescan after downloads, an SMTP account for password
  reset and invite emails.

## Docker Compose

```yaml
services:
  renzo:
    image: ghcr.io/levitate0/renzo:1.5.2   # pin a version; :latest moves on every release
    container_name: renzo
    restart: unless-stopped
    ports:
      - "8787:8787"
    environment:
      DATA_DIR: /data
      LIBRARY_DIR: /library
      PORT: "8787"
      # The URL people actually use to reach Renzo. Invite links, password-reset
      # links and the TV pairing address are built from it.
      PUBLIC_URL: "https://renzo.example.com"
      # Who may tell Renzo a client's real address. See "Behind a reverse proxy".
      # TRUST_PROXY: "loopback"
      # Pick up newly aired episodes of titles flagged "Auto" on a schedule.
      AUTO_DOWNLOAD: "true"
      AUTO_DOWNLOAD_INTERVAL_MIN: "60"
      # Optional integrations:
      # JIMAKU_API_KEY: "<shared-fallback-jimaku-key>"
      # JELLYFIN_URL: "http://jellyfin.example.lan:8096"
      # JELLYFIN_API_KEY: "<jellyfin-api-key>"
    volumes:
      - ./data:/data          # db.json + caches. Back this up: it IS your install.
      - ./library:/library    # downloaded video + subtitle sidecars
```

```bash
docker compose up -d
docker compose logs -f renzo
```

Then open `http://<host>:8787`.

Every variable is described on [Configuration](Configuration). If you prefer an
env file, the repo ships
[`.env.example`](https://github.com/Levitate0/Renzo/blob/main/.env.example) and
[`docker-compose.published.yml`](https://github.com/Levitate0/Renzo/blob/main/docker-compose.published.yml),
which reads `.env` through `env_file:`. Note that Compose refuses to start at
all when a file named in `env_file:` is missing, so create it first
(`cp .env.example .env`).

### Image tags

A release tag `vX.Y.Z` publishes `:X.Y.Z`, `:X.Y`, `:X`, `:latest` and
`:sha-<commit>`. Pin an exact version in anything you care about.

Build provenance is attested, so a digest can be traced back to the workflow
that built it:

```bash
gh attestation verify oci://ghcr.io/levitate0/renzo:1.5.2 --repo Levitate0/Renzo
```

### Health check

The image has a built-in `HEALTHCHECK` that calls `GET /version`. That route is
unauthenticated and talks to no external service, so it reports whether the
process is up regardless of debrid or AniList state.

### Running as root

The image currently runs as root. `/data` and `/library` are bind mounts that
are root-owned on existing installs, and switching to an unprivileged user
would make the first write after an upgrade fail with `EACCES`. If you want to
run it unprivileged yourself, `chown` both directories to the UID you choose
and set `user:` in Compose.

### Limiting the container

Renzo has its own limits on expensive work (see [Security](Security)), but a
container limit is a good backstop. Suggested settings for the `renzo` service:

```yaml
    mem_limit: 2g            # example; size it to your use
    pids_limit: 256          # example
    cap_drop: [ALL]
    security_opt:
      - no-new-privileges:true
    read_only: true
    tmpfs:
      - /tmp
```

With `read_only`, Renzo can still write to `/data`, `/library` and `/tmp`.
Check the log after the first start with these settings.

## First run

1. Open the web UI. With no accounts in the database you get a two-step
   **setup** screen:
   - step 1 creates the **owner** account (username 2-32 characters of
     letters, digits, `.`, `_`, `-`; password 8-128 characters);
   - step 2 asks for the owner's Real-Debrid token (it can be skipped and added
     later under **Account > Credentials**).
2. As the owner, add other people under **Users**: either create an account
   directly or create an **invite link** (valid 7 days, single use). With SMTP
   configured, the invite can be emailed.
3. Each user adds their own debrid key (and optionally a Jimaku key and tracker
   connection) under **Account > Credentials**.

Only the first account can become the owner. The setup endpoint is locked as
soon as one account exists.

## Behind a reverse proxy

Renzo serves plain HTTP. For access from outside your network, put it behind a
TLS reverse proxy (Caddy, nginx, Traefik) or a tunnel such as Cloudflare
Tunnel.

- Set `PUBLIC_URL` to the external `https://` address.
- Session cookies get the `Secure` flag, and HSTS is sent, only when the
  request is recognised as HTTPS. That recognition depends on `TRUST_PROXY`
  (the `X-Forwarded-Proto` header is only believed from a trusted proxy).
- Set `TRUST_PROXY` to the address the proxy connects **from**, as Renzo sees
  it. The default, `loopback`, is right when the proxy runs on the same host
  and reaches Renzo over `127.0.0.1` (for example with host networking). With
  Docker's default bridge network, a proxy on the host usually arrives from the
  bridge gateway (often `172.17.0.1`), and a proxy in another container arrives
  from that container's address. Name that address or its IPv4 CIDR.
- Never use `true`. It is accepted but read as `loopback`, because Express's
  literal `true` would let any client name its own address.

Renzo logs the active trust list at startup (`trust proxy: ...`). The login
lockout, TV pairing limits and log lines all key on the resolved client
address, so getting this wrong either lumps every visitor into one address
(everyone gets locked out together) or lets clients forge their address. See
[Troubleshooting](Troubleshooting).

## Optional: Jellyfin

Renzo can work with Jellyfin in two independent ways:

- **Library rescan.** Set `JELLYFIN_URL` and `JELLYFIN_API_KEY` and Renzo asks
  Jellyfin to refresh its libraries after each finished download. Point a
  Jellyfin library at the relevant part of `/library` (layout described on
  [Architecture](Architecture#on-disk-layout)). Downloads are written with
  `poster.jpg` / `banner.jpg` artwork and `.vtt` subtitle sidecars.
- **Renzo Jellyfin plugin.** A Jellyfin channel plugin can browse and stream the
  Renzo catalogue through a user's own Renzo account. Each user finds their
  personal API key and the plugin repository URL under **Account > API key**.
  The plugin talks to the `/jellyfin/api/*` routes described on
  [API Reference](API-Reference#jellyfin-plugin-api).

### Moving the plugin to a per-user key (Renzo 1.5.2)

Older plugins put the key into stream URLs, which Jellyfin stores in its
database. Plugin 1.0.4 sends the key in the `X-Renzo-Key` header and plays
through short-lived signed links instead. To switch:

1. Update the plugin to **1.0.4** from Jellyfin's plugin catalogue, using the
   repository URL shown under **Account > API key**.
2. In the plugin settings, enter your per-user `rk_...` key from **Account >
   API key**, not the shared `RENZO_PLUGIN_KEY`.
3. Remove `RENZO_PLUGIN_KEY` from the container's environment and recreate it.
   While it is set, it only works on the plugin's read-only routes, and the log
   warns `legacy RENZO_PLUGIN_KEY in use`.
4. **Rotate** your per-user key under **Account > API key**, then enter the new
   key in the plugin. Any key that was ever in a URL may be stored in
   Jellyfin's database or in logs.

Plugin 1.0.3 keeps working with `?key=` until you update it.

## Upgrading

Change the image tag and run `docker compose up -d`. The database is migrated in
place at startup where needed. Back up `/data/db.json` before upgrading.
