# Security & Privacy

HomeCard is built to be **private by default** and safe on a home network or behind a reverse proxy you control.

![Server settings showing security status and stock-image provider configuration](images/server-settings.png)

---

## Core Guarantees

1. **Authentication everywhere.** Every page, API endpoint, photo, thumbnail, export, and Immich proxy call requires a valid session. Only `/login`, first-run `/setup` (closes permanently after the first admin exists), optional `/register` (only if `ALLOW_REGISTRATION=true`), and `/health` (`{"status":"ok"}`) are public.
2. **Strict multi-user isolation.** Every database query, file path, SSE stream, and upload/export directory is scoped to the authenticated user's ID (`/<volume>/<userId>/`). Requesting another user's card, export, or address entry returns `404` — identical to a missing resource.
3. **Read-only Immich (enforced twice).** Code-level endpoint allowlist + API-key scope verification. See [Immich Integration](Immich-Integration).
4. **Metadata-scrubbed exports.** Every exported PNG, JPEG, and PDF is stripped of EXIF, GPS, camera serial, XMP, IPTC, comments, and PDF generator/date metadata — then re-read and verified.
5. **No telemetry or cloud accounts.** HomeCard only contacts the internet for stock-image searches you enable (or manual update checks you click).

---

## Authentication, Sessions & Headers

| Control | Implementation |
|---|---|
| **Password hashing** | **Argon2id** (Node built-in `crypto.argon2`: 64 MiB memory, 3 passes); minimum 10 chars; common passwords & username-containing passwords refused |
| **Session cookies** | 256-bit random token in `HttpOnly`, `SameSite=Lax` cookie (`__Host-hc_session` over HTTPS); only its **HMAC-SHA256 digest** is stored in SQLite |
| **Session rotation & revocation** | New session ID on login/password change; password changes, resets, or disabling a user revoke all other sessions and SSE streams |
| **Brute-force protection** | 5 failures in 15 min per IP **and** per username trigger a 15-min lockout (doubles each lockout, up to 24 h). Unknown usernames are timing-equalized. |
| **CSRF protection** | `X-CSRF-Token` required on all state-changing requests (double-submit with `hc_csrf` before login) + `Origin`/`Referer` cross-site rejection |
| **Security headers** | Strict CSP (`default-src 'self'`, no inline scripts, `frame-ancestors 'none'`), `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: same-origin`, COOP/CORP same-origin, restrictive `Permissions-Policy` |
| **Browser cache hygiene** | API responses use `Cache-Control: no-store`; media/exports use `private` + `Vary: Cookie` |

*(The only external image origin allowed in CSP is `images.unsplash.com`, strictly while an Unsplash key is configured, as required by Unsplash's API terms.)*

---

## Encryption at Rest

All secrets in `/data/config/homecard.db` are encrypted with **AES-256-GCM** using keys derived from `APP_ENCRYPTION_KEY` via HKDF, with context-bound Associated Data (AAD):

| Secret | AAD Binding | Notes |
|---|---|---|
| Per-user Immich API key | `userId` | Only last 4 chars ever returned to the UI |
| Stock API keys (Pixabay / Unsplash) | provider name | Admin-only; verified before saving |
| Address book entries | `ownerId` + `entryId` | Rows copied to another user fail to decrypt |
| Return address & print settings | `userId` | Never exposed to other users or audit logs |

---

## File, SVG & Network Safety

* **Path canonicalisation:** every read/write goes through `path.resolve` + root-prefix + `realpath` validation (blocks `..` traversal and symlink escapes).
* **Zip-slip protection:** imported style-pack `.zip` files validate every path and enforce extension allowlists and size caps (150 MB upload / 300 MB unpacked).
* **SVG sanitisation:** uploaded and pack SVGs are rebuilt from an element/attribute allowlist (`<script>`, event handlers, `<foreignObject>`, external `href`/`url()`, `@import`, and CSS tricks stripped) and served with `default-src 'none'` CSP.
* **SSRF protection:** stock-background requests allow HTTPS only, host allowlists per provider, public IP verification after DNS resolution (blocking LAN/loopback/link-local/metadata IPs), redirect re-checking, and strict size/time limits.
* **Ephemeral Immich originals:** downloaded into `/tmp/homecard-ephemeral` (tmpfs RAM in Docker Compose / Unraid) only during rendering, then overwritten and deleted in a `finally` block (also purged at server startup).
* **Isolated print renderer:** headless Chromium receives a short-lived, read-only `x-homecard-render` grant scoped solely to the job owner. Envelope/label PDFs run with **no grant** and **all network requests blocked**.
* **Audit log:** kept for 1 year in `audit_log` (visible to admins under **Settings → Security log**). Tracks sign-ins, failures, lockouts, key changes, user actions, exports, CLI recovery, and address-book counts (never names, addresses, or API keys).

---

## Container Hardening

* Runs as non-root `PUID:PGID` (default `99:100`; entrypoint refuses `PUID=0`)
* `--read-only` root filesystem with `/tmp` mounted as `tmpfs`
* `--cap-drop ALL` (retaining only `CHOWN`, `DAC_OVERRIDE`, `SETUID`, `SETGID` for entrypoint setup before dropping privileges via `setpriv`)
* `--security-opt no-new-privileges:true`
* Read-only `/data/photos` mount and `UMASK=027`
* Minimal `/health` endpoint reveals nothing sensitive

---

## Self-Verification Commands

Run these after deploying (`HC=http://<server>:8787`):

```sh
# 1. Auth wall
curl -s  $HC/health                                        # {"status":"ok"}
curl -si $HC/api/projects | head -1                        # 401
curl -si $HC/api/immich/albums | head -1                   # 401
curl -si $HC/ | grep -i '^location'                        # Location: /login

# 2. Security headers
curl -si $HC/login | grep -iE 'content-security-policy|x-frame-options|x-content-type-options'

# 3. Verify zero metadata in exported files (ExifTool)
exiftool -a -G1 card.jpg card.png card.pdf | grep -iE 'gps|serial|make|model|software|date|xmp'
# (expect empty output)

# 4. Verify no leftover Immich originals
docker exec homecard ls -la /tmp/homecard-ephemeral

# 5. Verify container hardening & non-root user
docker exec homecard ps -o user,pid,comm
docker inspect homecard --format '{{.HostConfig.CapDrop}} {{.HostConfig.ReadonlyRootfs}} {{.State.Health.Status}}'
```

For full verification tests (lockout, CSRF, IDOR isolation, Immich Layer 1/2 tests), see [`docs/SECURITY.md`](https://github.com/AftermathLK/HomeCard/blob/main/docs/SECURITY.md).
