# Immich Integration

HomeCard connects to your **Immich** server **per person** with strictly enforced **read-only** access. Nobody else in your household — not even an admin — can browse your Immich library through HomeCard.

---

## Architecture: How Photos Flow Safely

```mermaid
sequenceDiagram
  actor U as Household User
  participant B as Browser
  participant H as HomeCard Server
  participant I as Immich Server

  Note over H,I: Layer 1: ReadOnlyImmichClient hard allowlist<br/>Layer 2: Key scopes verified via /api/api-keys/me
  U->>B: Paste read-only API key
  B->>H: POST /api/me/immich
  H->>I: GET /api/api-keys/me
  I-->>H: permissions list
  H->>H: Reject any write/delete/admin/all scope<br/>Encrypt key with AES-256-GCM (AAD = userId)
  H-->>B: Linked (only last 4 chars shown)

  Note over B,I: Browsing (no EXIF, cached per user)
  B->>H: GET /api/immich/albums & /api/media/thumb
  H->>I: GET (proxied with user's decrypted key)
  I-->>H: Thumbnail / preview
  H->>H: Re-encode without EXIF/GPS
  H-->>B: Clean preview

  Note over H,I: 300 DPI Export (ephemeral original)
  H->>I: GET /api/assets/:id/original
  I-->>H: Full-res HEIC / RAW / JPEG / WebP
  H->>H: Decode & bake polish into /tmp/homecard-ephemeral
  H->>H: Overwrite & DELETE original in finally{}
```

The browser **never** talks to Immich directly and **never** receives an Immich API key.

---

## Step 1: Set the Immich Server URL (Admin, Once)

Go to **Settings → Server → Immich server address** (or set `IMMICH_URL` in `.env`).

Use the URL the **HomeCard container** can reach — without `/api`:

* LAN IP example: `http://192.168.1.20:2283`
* Shared Docker network example: `http://immich_server:2283`
* Do **not** use `localhost` (inside Docker, that points to the HomeCard container itself).

---

## Step 2: Create a Read-Only API Key (Each Person)

In **Immich**, open **Account Settings → API Keys → New API Key**, leave **all** checkboxes unticked, then tick only these scopes:

| Scope | Required? | Purpose |
|---|---|---|
| `album.read` | **Yes** | List and browse your albums |
| `asset.read` | **Yes** | Browse timeline, favorites, and search photos |
| `asset.view` | **Yes** | Display thumbnails and editor previews |
| `asset.download` | **Yes** | Fetch full-resolution originals for 300 DPI exports |
| `person.read` | **Yes** | Browse by person and use Immich face boxes |
| `apiKey.read` | **Yes** | Allows HomeCard to verify your key is strictly read-only |
| `memory.read` | Optional | Enables "On this day" memories for upcoming holidays |
| `tag.read` | Optional | Matches your tags (e.g. `Christmas`, `Holidays/Easter`) to upcoming holidays |

Then in **HomeCard**, open **your name (top right) → Immich connection**:

1. Paste the key.
2. Click **Check key** — HomeCard confirms it is accepted and read-only.
3. Click **Save read-only key**.

Only the last 4 characters (`••••abcd`) are ever displayed again.

---

## Dual-Layer Read-Only Enforcement

HomeCard guarantees it can **never** alter or delete your Immich library through two independent layers:

### Layer 1 — Outbound Code Allowlist
`ReadOnlyImmichClient` (`apps/server/src/immich/readonly.ts`) is the **only** module permitted to talk to Immich (enforced by automated unit tests). Before `fetch()` is ever called, `checkImmichRequest()` verifies:

* `DELETE`, `PUT`, and `PATCH` are **fatal errors** (blocked and audited as `immich.blocked_request`).
* Only these exact `GET` endpoints are allowed (`:id` must be a valid UUID):
  * `/api/server/ping`, `/api/users/me`, `/api/api-keys/me`
  * `/api/albums`, `/api/albums/:id`
  * `/api/assets/:id`, `/api/assets/:id/thumbnail`, `/api/assets/:id/original`
  * `/api/people`, `/api/people/:id`, `/api/people/:id/thumbnail`, `/api/faces`
  * `/api/memories`
  * `/api/tags`, `/api/tags/:id`
* Only these exact read-only search `POST` endpoints are allowed (no query strings):
  * `/api/search/metadata`, `/api/search/smart`, `/api/search/random`
* Path traversal (`..`), encoded slashes, fragments, and redirects are rejected.

### Layer 2 — API Key Scope Verification
When checking or saving a key, HomeCard calls `GET /api/api-keys/me` and inspects every granted permission:

* Refused immediately: `all`, any `*.create`, `*.update`, `*.delete`, `*.write`, `admin*`, `asset.upload`, or any action not in the pure-read set (for tags, `tag.create`, `tag.update`, `tag.delete`, and `tag.asset` are all blocked).
* If a saved key later gains write permissions in Immich, re-checking deletes it from HomeCard automatically.
* If an older Immich server does not report permissions, users must acknowledge scopes manually (a warning banner stays visible) while Layer 1 continues to block all writes.

---

## Features in the Photo Picker

* **Tabs:** Albums, People, Years/Timeline, Favorites, and Smart Search (CLIP)
* **Album management:** search albums by title, sort by title or date, and **star** favourite albums to pin them at the top
* **Original format support:** HEIC/HEIF (`heic-convert`), WebP, TIFF, and RAW (uses Immich `fullsize`, falling back to `preview` with a DPI warning if needed)
* **Ephemeral cleanup:** full-resolution originals are written to `/tmp/homecard-ephemeral` (RAM tmpfs in Compose/Unraid) only during rendering and **overwritten and deleted** in a `finally` block as soon as the export finishes
