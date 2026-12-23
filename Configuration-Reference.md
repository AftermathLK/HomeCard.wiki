# Configuration Reference

Only **`APP_ENCRYPTION_KEY`** is required. Everything else has sensible defaults and can be configured via `.env` (or in the app for Immich and stock backgrounds).

> **Precedence rule:** If an environment variable is set for Immich or a stock-background provider (`IMMICH_URL`, `PIXABAY_API_KEY`, `UNSPLASH_API_KEY`, `OPENVERSE_ENABLED`), it **overrides and locks** the corresponding setting inside **Settings → Server**.

See [`.env.example`](https://github.com/AftermathLK/HomeCard/blob/main/.env.example) for the commented template.

---

## Host-Side Variables

Used by `docker-compose.yml` and `docker/unraid.sh` (not passed directly into the container):

| Variable | Default | Description |
|---|---|---|
| `HOMECARD_PORT` | `8787` | Host port mapped to the web UI |
| `HOMECARD_DATA` | `./homecard-data` (Compose)<br>`/mnt/user/appdata/homecard` (Unraid) | Root directory on the host for HomeCard data volumes |
| `PHOTOS_PATH` | `$HOMECARD_DATA/photos` | Host photo folder mounted read-only at `/data/photos` |
| `HOMECARD_SOURCE` | *(unset)* | Unraid script only: source directory copied before building (e.g., Nextcloud/Syncthing path) |

---

## Security & Authentication

| Variable | Default | Description |
|---|---|---|
| `APP_ENCRYPTION_KEY` | **Required** | 32+ random characters (`openssl rand -base64 48`). Encrypts Immich keys, stock keys, address books, and return addresses with AES-256-GCM (HKDF-derived keys). **Back this up!** |
| `SESSION_SECRET` | *(derived from key)* | Optional 32+ char separate HMAC key for session digests. Changing it signs out all users. |
| `ALLOW_REGISTRATION` | `false` | When `false`, accounts are invite-only (created by admins). When `true`, anyone who can reach HomeCard can register. |
| `TRUST_PROXY` | *(off)* | Reverse proxy trust for `X-Forwarded-For` / `X-Forwarded-Proto`: `true`, a hop count (`1`), or comma-separated IPs/CIDRs (`172.18.0.0/16`). |
| `HTTPS` | `false` | Forces `Secure` cookies (`__Host-hc_session`) and HSTS headers. Set to `true` when HomeCard is only reached over HTTPS. |
| `SESSION_IDLE_DAYS` | `14` | Sign-ins expire after this many days of inactivity |
| `SESSION_MAX_DAYS` | `60` | Absolute maximum lifetime of a session regardless of activity |

---

## Immich & Stock Backgrounds

All optional. Leaving these blank lets admins configure them through **Settings → Server** (where keys are tested against the provider and encrypted in SQLite).

| Variable | Default | Description |
|---|---|---|
| `IMMICH_URL` | *(empty)* | Base URL of your Immich server **as reachable from inside the HomeCard container**, without `/api` (e.g. `http://192.168.1.20:2283` or `http://immich_server:2283`). Do not use `localhost`. |
| `PIXABAY_API_KEY` | *(empty)* | Free Pixabay API key from [pixabay.com/api/docs](https://pixabay.com/api/docs/) |
| `UNSPLASH_API_KEY` | *(empty)* | Free Unsplash **Access Key** (not Secret Key) from [unsplash.com/developers](https://unsplash.com/developers) |
| `OPENVERSE_ENABLED` | *(empty = enabled)* | Set to `false` for a fully air-gapped / offline server |

---

## Container & Tuning

| Variable | Default | Description |
|---|---|---|
| `PUID` / `PGID` | `99` / `100` | UID/GID the Node server runs as (never root; `PUID=0` is refused). Unraid uses `99:100`. |
| `UMASK` | `027` | File creation mask (new files readable by owner and group only) |
| `TZ` | `Etc/UTC` | Time zone used for export folder timestamps and logs |
| `RENDER_CONCURRENCY` | `2` | Maximum parallel Chromium renders. Each 300 DPI render needs ~300–600 MB RAM. Lower to `1` on tight memory hosts. |
| `CACHE_MAX_MB` | `4096` | Disk limit for derived thumbnails, previews, and converted images in `/data/cache` |
| `MAX_UPLOAD_MB` | `200` | Maximum browser upload size per photo |
| `WATCH` | `true` | Watch `/data/fonts`, `/data/styles`, and `/data/photos` for live reload via SSE |
| `WATCH_POLLING` | `false` | Use polling instead of inotify — enable on SMB/NFS/FUSE mounts |
| `LOG_LEVEL` | `info` | Server log verbosity (`fatal`, `error`, `warn`, `info`, `debug`, `trace`) |
| `PORT` / `HOST` | `8787` / `0.0.0.0` | Listen address inside the container |

---

## Advanced Paths & Binaries

| Variable | Default | Description |
|---|---|---|
| `DATA_DIR` | `/data` | Root of all data folders (`./.devdata` outside Docker) |
| `PROJECTS_DIR` | `$DATA_DIR/projects` | Override card project storage path |
| `UPLOADS_DIR` | `$DATA_DIR/uploads` | Override browser upload storage path |
| `PHOTOS_DIR` | `$DATA_DIR/photos` | Override mounted photo library path |
| `FONTS_DIR` | `$DATA_DIR/fonts` | Override custom fonts path |
| `STYLES_DIR` | `$DATA_DIR/styles` | Override style packs & stock cache path |
| `EXPORTS_DIR` | `$DATA_DIR/exports` | Override finished export storage path |
| `CONFIG_DIR` | `$DATA_DIR/config` | Override SQLite database & `icc/` directory |
| `CACHE_DIR` | `$DATA_DIR/cache` | Override derived cache path |
| `EPHEMERAL_DIR` | `/tmp/homecard-ephemeral` | Scratch directory for full-resolution Immich originals during export (wiped after every render and at startup) |
| `CHROMIUM_PATH` | *(Playwright's Chromium)* | Path to an alternate Chrome/Chromium executable |
| `GHOSTSCRIPT_PATH` | *(`gs` on PATH)* | Path to Ghostscript binary (used for CMYK PDF conversion and PDF proofs) |
| `RENDER_ORIGIN` | *(this server)* | Internal origin headless Chromium loads `/render.html` from |

---

## Removed Legacy Variables (v1.1+)

* `IMMICH_API_KEY` (single shared key) — removed; every user links their own read-only key in **Profile → Immich connection**.
* `AUTH_USERNAME` / `AUTH_PASSWORD` — removed; replaced by proper multi-user accounts created via `/setup` and **Settings → Users**.
