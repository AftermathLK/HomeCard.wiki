# Installation & Deployment

HomeCard runs as a **single hardened Docker container** containing the Node.js server, React web UI, headless Chromium renderer, and Ghostscript (for CMYK PDFs and proofs).

## Requirements

* Docker with Compose v2 (or standalone Docker / Unraid)
* **~2 GB** disk space for the container image
* **1–2 GB** free RAM while rendering 300 DPI exports (each concurrent render uses ~300–600 MB)
* A random 32+ character `APP_ENCRYPTION_KEY`

> **Important: Back up `APP_ENCRYPTION_KEY` safely.**  
> It encrypts every user's Immich API key, stock-image API keys, address book entries, and return address (AES-256-GCM). Without it, a restored database backup cannot decrypt those secrets. Store it in your password manager alongside your backups.

---

## Option 1: Docker Compose (Recommended)

```sh
git clone https://github.com/AftermathLK/HomeCard.git homecard
cd homecard
cp .env.example .env
openssl rand -base64 48   # paste the output into APP_ENCRYPTION_KEY= in .env
docker compose up -d --build
```

Open **`http://<your-server>:8787`** and follow [First Steps](Getting-Started-and-Editor#first-steps).

The first build downloads headless Chromium and takes a few minutes. Subsequent starts take only a few seconds.

To connect an existing photo folder on your server, set `PHOTOS_PATH` in `.env`. HomeCard mounts it **read-only** at `/data/photos`:

* `PHOTOS_PATH/shared/` — visible to every user
* `PHOTOS_PATH/users/<username>/` — visible only to that user
* Any other files or folders inside `PHOTOS_PATH` are ignored

---

## Option 2: Plain `docker run`

```sh
docker build -t homecard .
docker run -d --name homecard -p 8787:8787 --shm-size=1g \
  --read-only --tmpfs /tmp:size=2g,mode=1777 \
  --cap-drop ALL --cap-add CHOWN --cap-add DAC_OVERRIDE --cap-add SETUID --cap-add SETGID \
  --security-opt no-new-privileges:true \
  -e PUID=1000 -e PGID=1000 \
  -e APP_ENCRYPTION_KEY="<output of: openssl rand -base64 48>" \
  -v /srv/homecard/config:/data/config \
  -v /srv/homecard/projects:/data/projects \
  -v /srv/homecard/uploads:/data/uploads \
  -v /srv/homecard/exports:/data/exports \
  -v /srv/homecard/fonts:/data/fonts \
  -v /srv/homecard/styles:/data/styles \
  -v /srv/homecard/cache:/data/cache \
  -v /path/to/your/photos:/data/photos:ro \
  --restart unless-stopped \
  homecard
```

Keep `--shm-size=1g` — headless Chromium requires shared memory to render cards reliably. Always pass the same `APP_ENCRYPTION_KEY` when recreating the container.

---

## Option 3: Unraid

HomeCard ships with `docker/unraid.sh` — no plugin required. Open the Unraid terminal (`>_` in the web UI):

```sh
# 1. Get the source
git clone https://github.com/AftermathLK/HomeCard.git /mnt/user/appdata/homecard-src

# 2. Build and start
cd /mnt/user/appdata/homecard-src && bash docker/unraid.sh update
```

If `git` is not installed, download the repository ZIP from GitHub, extract it to `/mnt/user/appdata/homecard-src`, and run step 2.

On the first run, the script generates `.env` with a fresh `APP_ENCRYPTION_KEY`. Save that key in your password manager (`grep APP_ENCRYPTION_KEY .env`). The container appears in the Unraid **Docker** tab with a WebUI link and starts with the array.

### Unraid Defaults

| Setting | Default | `.env` override |
|---|---|---|
| Data root | `/mnt/user/appdata/homecard` | `HOMECARD_DATA` |
| Photos (read-only) | `/mnt/user/appdata/homecard/photos` | `PHOTOS_PATH` (e.g. `/mnt/user/photos`) |
| Web UI port | `8787` | `HOMECARD_PORT` |
| Container user | `99:100` (`nobody:users`) | `PUID`, `PGID` |

### `docker/unraid.sh` Commands

Run from `/mnt/user/appdata/homecard-src`:

| Command | Action |
|---|---|
| `bash docker/unraid.sh update` | Syncs source from `HOMECARD_SOURCE` (if set), rebuilds image, replaces container, waits for health check, prunes old image |
| `bash docker/unraid.sh rebuild` | Rebuilds and restarts without the `HOMECARD_SOURCE` copy step |
| `bash docker/unraid.sh restart` | Recreates container from the existing image (use after editing `.env`) |
| `bash docker/unraid.sh stop` | Stops the container |
| `bash docker/unraid.sh logs` | Streams container logs |
| `bash docker/unraid.sh status` | Checks container state and health endpoint |

> **Synced source folder tip:** If you keep the repository in Nextcloud, Syncthing, or an SMB share, set `HOMECARD_SOURCE=/mnt/user/<share>/path/to/HomeCard` in `.env` once. Running `update` copies the latest code in before building (preserving `.env` and `homecard-data/`).

---

## Reverse Proxy & HTTPS

HomeCard is designed for a home network or behind a reverse proxy you control (Nginx Proxy Manager, SWAG, Traefik, Caddy, etc.).

When running behind a proxy:

1. Set `TRUST_PROXY` in `.env` to `1` (single hop), `true`, or your proxy's IP/CIDR (e.g., `172.18.0.0/16`).
2. Set `HTTPS=true` if HomeCard is **only** accessed over HTTPS. This forces `Secure` cookies (`__Host-hc_session`) and sends HSTS headers.
3. Ensure your proxy forwards standard headers (`X-Forwarded-For`, `X-Forwarded-Proto`, `Host`). Without `TRUST_PROXY`, all users appear to share the proxy's IP address for sign-in lockouts.

---

## Data Folders & Backups

| Volume / Folder | Contents | Back up? |
|---|---|---|
| `config` | `homecard.db` (accounts, encrypted keys, encrypted address books, settings, audit log) and `icc/` (custom CMYK profiles) | **Yes (critical)** |
| `projects` | Card projects, rolling version history, and thumbnails (isolated per user) | **Yes** |
| `uploads` | Browser/phone uploads (isolated per user) | **Yes** |
| `exports` | Finished print exports and manifests (isolated per user) | Recommended |
| `fonts` | Shared custom font files (`.ttf`, `.otf`, `.woff`, `.woff2`) | Recommended |
| `styles` | Shared style packs and downloaded stock backgrounds (`stock-cache/`) | Recommended |
| `cache` | Derived thumbnails, previews, and converted originals | No (auto-rebuilds) |
| `photos` | Your mounted photo library (read-only) | Via your own backup |

* **Trash retention:** Deleted cards and deleted users' data move to a `.trash` folder inside each volume and are purged automatically after **30 days**.
* **Key reminder:** Always back up `APP_ENCRYPTION_KEY` alongside `config/homecard.db`.

---

## Updating

1. Pull the latest code (`git pull`) or replace with the newest release ZIP.
2. Rebuild and restart:
   * **Docker Compose:** `docker compose up -d --build`
   * **Unraid:** `bash docker/unraid.sh update`

All user accounts, cards, exports, custom fonts, and style packs live in mounted data volumes and are preserved across updates. Built-in style packs use version-aware upgrades so newer bundled assets refresh cleanly without overwriting your custom packs.

Admins can check for new releases manually under **Settings → Server** (no background telemetry is sent).
