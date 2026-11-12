# Development

## Repository layout

```
src/                  server (TypeScript, Express), compiled to dist/
  server.ts           entry point
  config.ts           environment variables
  db.ts, types.ts     JSON store and its data model
  routes/             api.ts, auth.ts, jellyfin.ts
  services/           everything else (see Architecture)
frontend/             web UI: Next.js App Router, static export to frontend/out
  src/app/            pages (/, /library, /title, /watch, /account, ...)
  src/components/     UI components
  src/lib/            API client, offline storage, helpers
  public/             static assets, service worker (sw.js), tvnav.js
public/               legacy plain-JS UI (fallback only) and the Jellyfin plugin manifest
Dockerfile            three-stage image build
docker-compose.yml            build-from-source compose file
docker-compose.published.yml  compose file for the published image
.github/workflows/docker-publish.yml   CI image build / publish
```

See [Architecture](Architecture) for what each service does.

## Prerequisites

- Node.js 20 or newer (the image uses Node 22) and npm.
- `ffmpeg` and `ffprobe` on `PATH` for embedded subtitle extraction and seek-bar
  previews. Without them those features quietly return nothing.
- Docker with Buildx, to build the image.

## Run from source

```bash
git clone https://github.com/Levitate0/Renzo.git
cd Renzo

# server dependencies
npm ci

# web UI (build once; the server serves frontend/out)
(cd frontend && npm ci && npm run build)

# configuration
cp .env.example .env      # edit as needed; see Configuration

# build and start the server
npm run build             # tsc -> dist/
npm start                 # node dist/server.js
```

Open `http://localhost:8787`. Data goes to `./data` and downloads to
`./library` unless `DATA_DIR` / `LIBRARY_DIR` say otherwise.

Run the server **from the repository root**: it looks for `frontend/out` and
`public/` relative to the working directory. If `frontend/out/index.html` is
missing it serves the legacy UI from `public/` instead.

### Scripts

Server (repo root):

| Command | Does |
|---|---|
| `npm run dev` | Runs `src/server.ts` with `tsx watch` (restarts on change) |
| `npm run build` | Compiles to `dist/` |
| `npm start` | Runs `dist/server.js` |
| `npm run typecheck` | `tsc --noEmit` |

Web UI (`frontend/`):

| Command | Does |
|---|---|
| `npm run build` | Static export to `frontend/out` (type errors fail the build) |
| `npm run typecheck` | `tsc --noEmit` |

### Working on the web UI

The UI calls the API on its own origin (`/api/...`) and the Next.js config has
no API proxy, so `next dev` on its own has no backend. The simplest loop is:

1. `cd frontend && npm run build`
2. restart the server (`npm run dev` restarts on server changes only; the
   server reads `frontend/out` and computes its CSP script hashes at startup,
   so a rebuilt UI needs a restart).

The UI is a static export, so pages cannot use dynamic route segments; use query
strings (`/title/?id=123`) and wrap pages that read `useSearchParams` in
`<Suspense>`.

## Tests and checks

There is no automated test suite. Before sending a change:

```bash
npm run typecheck
(cd frontend && npm run typecheck && npm run build)
```

CI builds the Docker image (both architectures) on every push to `main`
without publishing it, so a broken Dockerfile or build fails the commit that
broke it.

## Build the image

```bash
# local single-arch build
docker build -t renzo:local \
  --build-arg VERSION=dev --build-arg REVISION=$(git rev-parse HEAD) .

# or with the bundled compose file (needs a .env next to it)
docker compose build
docker compose up -d
```

Multi-arch, as CI does it:

```bash
docker buildx build --platform linux/amd64,linux/arm64 -t renzo:multi .
```

The Dockerfile has three stages on `node:22-alpine`:

1. **webbuild** - `npm ci` and `npm run build` in `frontend/`.
2. **build** - `npm ci` and `tsc` for the server.
3. **runtime** - production dependencies only, `ffmpeg` from Alpine, `dist/`,
   `public/` and `frontend/out`. Exposes 8787, declares `/data` and `/library`
   volumes, health-checks `/version`.

`VERSION` and `REVISION` build arguments become OCI labels
(`org.opencontainers.image.version` / `.revision`). CI sets them from the git
tag and commit. The version in `package.json` is not used for releases.

## Renzo Hub

Renzo Hub ([Levitate0/Renzo-Hub](https://github.com/Levitate0/Renzo-Hub)) is the
native client and uses the same API. When you change an API response or a
user-facing behaviour here, check whether the Hub needs the same change, and
keep existing response fields backwards compatible: installed Hub versions keep
calling the old shape until users update.
