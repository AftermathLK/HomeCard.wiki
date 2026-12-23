# Troubleshooting & Verification

## Common Issues & Fixes

| Symptom | Cause & Fix |
|---|---|
| Container exits: `APP_ENCRYPTION_KEY is not set` / `too short` | Set a 32+ char key in `.env`: `openssl rand -base64 48` |
| Forgot admin password | Another admin can reset it under **Users**. Otherwise run the CLI recovery command below. |
| `"Too many failed sign-in attempts"` | Wait for the displayed cooldown, have an admin unlock the user under **Settings → Users**, or run `unlock-all` via CLI. |
| Behind a reverse proxy, everyone locks out together | Set `TRUST_PROXY` (`1`, `true`, or proxy IP/CIDR) so HomeCard sees real client IPs from `X-Forwarded-For`. |
| **Settings → System** reports renderer unavailable | Ensure `--shm-size=1g` is set (included in `docker-compose.yml` and `docker/unraid.sh`). |
| Immich: connection refused / timeout | Use the URL reachable **from inside the container** (LAN IP or shared Docker network name — not `localhost`). |
| Immich key refused: *"This key can change your photo library"* | Working as intended. Create a key with only the read-only scopes listed in [Immich Integration](Immich-Integration). |
| *"Your saved key can't be read any more"* | `APP_ENCRYPTION_KEY` changed. Restore the original key or re-enter your Immich / stock API keys. |
| Photo folder is empty in picker | Place photos inside `photos/shared/` (everyone) or `photos/users/<username>/` (that user only). |
| Stock image search is greyed out | Admin enables Openverse or saves a Pixabay / Unsplash key under **Settings → Server**. |
| New fonts, packs, or photos don't appear | Click **Rescan** under **Settings → Fonts / Style packs**; on SMB/NFS mounts set `WATCH_POLLING=true`. |
| Permission denied writing `/data/...` | Match `PUID` and `PGID` to the owner of your host data directories. |
| Export is slow or runs out of memory | Set `RENDER_CONCURRENCY=1` or allocate more RAM to the container. |

---

## CLI Recovery Commands

When no admin can sign in, run these with shell access to the Docker host. Always pass **`-u <PUID>:<PGID>`** (never run as root, which would create root-owned SQLite journal files):

```sh
# Replace 99:100 with your PUID:PGID if different
docker exec -it -u 99:100 homecard node apps/server/dist/cli.js list-users
docker exec -it -u 99:100 homecard node apps/server/dist/cli.js reset-password <username>
docker exec -it -u 99:100 homecard node apps/server/dist/cli.js enable <username>
docker exec -it -u 99:100 homecard node apps/server/dist/cli.js unlock-all
```

Every CLI action is written to the **Security log**.

---

## Health Checks & Manual Update Check

* **Unauthenticated health probe:** `GET http://<server>:8787/health` → `{"status":"ok"}`
* **In-app diagnostics:** **Your name → Fonts, styles & printing → System** shows Chromium renderer status, Ghostscript version, HEIC converter status, and (for admins) `/data` paths.
* **Manual update check *(v0.15.0+)*:** Admins can check for newer HomeCard releases on demand from **Settings** (nothing phones home automatically).

---

## Post-Install Verification Checklist

Run through these checks after installing or upgrading:

### 1. Core Health
- [ ] `docker compose ps` (or `bash docker/unraid.sh status`) shows **healthy**
- [ ] First visit shows **Set up HomeCard**; subsequent visits redirect to `/login`
- [ ] **Settings → System** reports Chromium ✓, Ghostscript ✓, HEIC ✓
- [ ] **Settings → Fonts** lists **21** bundled families
- [ ] **Settings → Style packs** shows **21** bundled packs with zero red errors

### 2. Immich Connectivity *(if used)*
- [ ] Admin saved Immich URL; user tested & saved read-only key
- [ ] Test key with `all` permissions is **refused** with `dangerous_scopes`
- [ ] Browser Network tab shows requests only to `/api/immich/…` and `/api/media/…` (never directly to Immich, never containing `x-api-key`)
- [ ] Exported card's **Photo resolution** table reports `original file` (full camera width, not preview)

### 3. True 300 DPI & Print Fidelity
- [ ] 5×7 flat card PDF/PNG/JPEG with 0.125″ bleed exports at **`1575 × 2175 px @ 300 DPI`**
- [ ] Optional CLI checks:
  ```sh
  exiftool -ImageSize -XResolution -YResolution -ProfileDescription card.png
  exiftool -YCbCrSubSampling -ImageSize -XResolution card.jpg   # expect 4:4:4 (1 1)
  pdfinfo -box card.pdf                                          # expect TrimBox & BleedBox
  pdffonts card.pdf                                              # expect emb = yes
  ```
- [ ] Folded card spread prints *Back | Front* (or *Back upside-down 180°* above *Front* for landscape tent cards) with dashed fold mark
- [ ] CMYK PDF (`Settings` / Export option) reports four ink channels via:
  ```sh
  docker exec homecard gs -q -o - -sDEVICE=inkcov /data/exports/<path>/card_CMYK.pdf
  ```

### 4. Editor Sanity Check
- [ ] Changes autosave within ~1 second and survive reload
- [ ] `Ctrl/Cmd+Z` and `Ctrl/Cmd+Shift+Z` step cleanly through undo history
- [ ] Switching templates keeps photos, crops, and words intact
- [ ] **Polish → Auto-Enhance** renders identically in preview and export

For the extended checklist, see [`docs/VERIFICATION.md`](https://github.com/AftermathLK/HomeCard/blob/main/docs/VERIFICATION.md).
