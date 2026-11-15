# Security

How Renzo protects a server and its accounts, as of 1.5.2. Details live on the
pages linked from each section.

## Before you expose a server

- **Keep sign-in on.** Never set `AUTH_DISABLED` on a server reachable from
  outside your LAN. Even when it is set, Renzo refuses requests from public
  addresses, through a tunnel, or naming a host that isn't local.
- **Put it behind HTTPS** and set `PUBLIC_URL`. See
  [Installation → Behind a reverse proxy](Installation#behind-a-reverse-proxy).
- **Set `TRUST_PROXY` correctly.** Sign-in limits key on the client address. A
  wrong value either lumps everyone together or lets clients pick their own
  address.
- **Limit the container.** See
  [Installation → Limiting the container](Installation#limiting-the-container).
- **Back up `/data`.** It holds every account, session and credential.

## Accounts and roles

There are three roles: `owner`, `manager` and `user`. See
[Configuration → Roles](Configuration#roles).

- Managers only see and revoke the invites they made.
- One invite link creates exactly one account, even with parallel clicks.
- Each user's library, lists, downloads and credentials are their own.

## Sign-in

- Wrong passwords are counted **before** the password is checked, per address
  and per name and address. Parallel guesses can't skip the lockout, and nobody
  elsewhere can lock you out.
- Someone guessing your password from many networks is slowed down per
  account. Networks where you have signed in with your password skip this.
- IPv6 clients are grouped by /64, and by /48 for a wider limit.
- Password hashing is capped (2 running, 32 waiting) with a priority lane for
  known networks. When it is full, sign-in answers "Server is busy" (503)
  instead of hanging.
- Password reset requests are limited per network, per IPv6 site and
  server-wide, always answer in the same time, and send at most one email per
  account every 10 minutes.

The exact numbers are in [API Reference → Sign-in limits](API-Reference#sign-in-limits).

## Your account

- Changing your email asks for your current password (web, and Renzo Hub
  1.6.16 or later). Five wrong tries lock email and password changes for 15
  minutes.
- Changing your email or password cancels any pending reset link.
- Sessions slide forward while used, but end 180 days after sign-in (730 for
  a TV). **Account > Devices** lists every session; revoke any you don't
  recognise.

## The Jellyfin plugin and API keys

- Your `rk_...` API key acts as you. Treat it like a password, and rotate it
  under **Account > API key** if it may have leaked.
- The plugin sends the key in the `X-Renzo-Key` header. `?key=` still works for
  plugin 1.0.3.
- The server never puts the key into a URL it hands out. Playback uses a signed
  link for one episode from `/jellyfin/api/streamurl` (plugin 1.0.4).
- The legacy shared `RENZO_PLUGIN_KEY` only works on the plugin's read-only
  routes, and the log warns when it is used. Remove it.

To move an existing install over, see
[Installation → Moving the plugin to a per-user key](Installation#moving-the-plugin-to-a-per-user-key-renzo-152).

## Files and sharing

- Household shared copies are served by title and episode. No account ids or
  folder names appear in the URL. Old URLs keep working.
- Accounts with downloads turned off can't fetch offline copies.
- Only video files from a torrent are ever saved. Anything served that isn't
  video, subtitles or artwork is sent as a download, never shown inline.

## Limits

- Seek-bar previews: 2 ffmpeg at once, 16 waiting, 4 per user, each killed after
  20 seconds.
- Per user: 2000 resume points, 100 folders, 50 lists and 20,000 episode
  records. Episode numbers must be in range.
- Each invited user has their own AniList allowance. The search cache keeps at
  most 500 entries.
- Compressed JSON request bodies are refused (415).

## Reporting a problem

When you report a problem, leave session cookies, API keys, debrid tokens and
passwords out of anything you share.
