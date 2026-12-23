# Getting Started & Editor

![HomeCard home screen showing sample holiday and Mother's Day cards](images/home.png)

## First Steps

1. **Create the admin account.** The very first time you open HomeCard, you are guided through **Set up HomeCard**. Once the first admin exists, `/setup` closes permanently.
2. **Add household members.** Click your name (top right) → **Users** to add accounts. Each person receives a temporary password they must replace at first sign-in. You can grant the admin role to a second person if you wish.
3. **Optional — Connect Immich.** An admin enters the server address under **Settings → Server**, then each person links their own read-only key under **Profile → Immich connection**. See [Immich Integration](Immich-Integration).
4. **Optional — Stock backgrounds.** Openverse (public domain / CC0) works out of the box with no API key. Paste free Pixabay or Unsplash keys under **Settings → Server** for extra illustration and photography options.
5. **Create your first card.** Click **+ New card**, pick an occasion, choose a greeting style and card size, add photos, check the Print Guardian, and export.

![HomeCard occasion picker showing 29 holiday and milestone occasions](images/new-card.png)

---

## Home Dashboard & Upcoming Holidays

The home screen shows your cards alongside an **Upcoming holidays** banner (for example, *"Thanksgiving is in 3 days"* with suggested print timing).

* **See pictures from this time** scans your own Immich library for photos from the same weeks in prior years, recent favourites, matching albums, and matching tags (if `tag.read` is enabled). Pick up to six photos to start a card immediately with them already placed.
* Hide holidays you don't celebrate under **Settings → Holidays**.
* **Hand off a card:** open **⋯ → Share copy with another user** to give another household member their own editable copy. HomeCard flattens the placed photos into their uploads folder so they never get access to your Immich library or private folders.

---

## Two Editing Modes

Switch freely between **Guided** and **Studio** mode in the top toolbar at any time without losing your work:

```mermaid
flowchart LR
  subgraph G["Guided Mode (4 Steps)"]
    G1["1. Occasion"] --> G2["2. Photos\n(photos · layout · polish)"]
    G2 --> G3["3. Words & Style\n(words · colours · fonts · backgrounds · finish)"]
    G3 --> G4["4. Check & Print\n(Print Guardian · Export)"]
  end
  subgraph S["Studio Mode (Free-Form)"]
    S1["Templates · Photos · Text · Style\nPolish · Decor · QR · Layers · Inspector"]
  end
  G <--> S
```

### Guided Mode
Four focused steps with sensible defaults:
1. **Occasion** — pick the holiday, greeting style, and year.
2. **Photos** — add photos, switch templates, adjust crops, and apply polish.
3. **Words & style** — edit text, colours, fonts, Pattern Studio / stock backgrounds, and foil finish.
4. **Check & print** — review Print Guardian checks and export.

### Studio Mode
Full free-form control with a tabbed left sidebar (`card`, `templates`, `photos`, `text`, `style`, `polish`, `decor`, `layers`, `check`) and a right-hand **Inspector**:
* Move, resize, and rotate any element with snap guides
* Arrow-key nudging (hold `Shift` for larger steps)
* Drag-to-reorder layers, hide/lock layers, and double-click to rename
* Zoom controls (`-`, `Fit`, `+`, `1:1`) and bleed/trim/safe-zone guide toggle
* Undo/redo (`Ctrl/Cmd+Z`, `Ctrl/Cmd+Shift+Z`) — rapid typing or slider drags coalesce into a single undo step
* Automatic autosave (within ~1 second) plus rolling and manual **Versions** snapshots (restoring a snapshot always saves a *"Before restore"* checkpoint first)

![Guided editor showing photo tray on the left and a 5x7 Christmas card on the canvas with bleed and safe zone guides](images/editor.jpg)

---

## Working with Photos

### Photo Sources
* **Immich:** browse Albums (searchable, sortable, star favourites to pin at the top), People, Years/Timeline, Favorites, and Smart Search (CLIP).
* **Photo folders:** read-only server mounts under `photos/shared/` (everyone) and `photos/users/<username>/` (only you).
* **Upload:** drag and drop from your computer or phone (up to `MAX_UPLOAD_MB`, default 200 MB). Uploads stay private to your account.
* **Past cards *(v0.15.7)*:** reuse any previous card page rendered cleanly at 300 DPI in three modes:
  * **Full page** — entire designed side (photos, text, artwork, background)
  * **Background + photos** (`no-decor`) — strips text, ornaments, stickers, shapes, scrims, QR codes, and empty frames
  * **Photos only** — tightly cropped bounding box around the filled photo frame(s)

### Face-Aware Smart Crop & Framing
* HomeCard automatically centers faces clear of the fold, trim line, and text overlays using **Immich face boxes** (preferred) or bundled offline **in-browser face detection** (`@vladmandic/face-api` — nothing is uploaded).
* Double-click a placed photo to pan/zoom its crop, nudge with arrow keys, **turn / mirror / flip / straighten** (free rotation handle or slider), reset framing, or **reshape the frame** to match the photo's natural aspect ratio.

### Photo Polish
* **Auto-Enhance** one-click balance
* **6 film-style filters**
* **11 adjustment sliders** (with hold-to-**Compare** original preview)
* **Exact print parity:** Polish runs as pure pixel math in `shared/adjustments.ts` — in a Web Worker on your preview and on the **full-resolution original** during export — never as soft CSS filters.

---

## Card Controls & Smart Features

* **Card size shortcut & Saved sizes:** switch card size right from the editor, work in **inches or millimetres**, star favourite sizes, and save custom card-stock dimensions (2″–14″ / 51–355 mm, up to 30 saved sizes).
* **Per-page colours:** override theme colours on individual card sides (for example, a dark navy front with a cream inside and back).
* **Blank folded inside pages:** leave `inside-left` and `inside-right` completely blank white for handwritten notes — or restore inside templates later with one click.
* **Color Harmony:** samples dominant colours from your placed photos and builds WCAG contrast-checked card palettes automatically.
* **QR Codes:** place crisp, single-path vector QR codes directly on any card side (HTTP/HTTPS URLs up to 400 chars, ISO/IEC 18004 Versions 1–14, ECC levels `L`/`M`/`Q`/`H`). Print Guardian warns if a QR code is smaller than 0.75″ or modules drop below 0.015″.
* **Dynamic text tokens:** keep templates reusable year after year:

| Token | Replaced with |
|---|---|
| `{{family}}` | Your card's family / sender name |
| `{{year}}` | Smart occasion year (e.g., New Year cards made in autumn default to next year) |
| `{{nextYear}}` / `{{lastYear}}` | Card year ± 1 |
| `{{initial}}` | First letter of the family name (ignoring leading "The ") for monograms |
| `{{salutation}}` | Mail-merge greeting name from the address book (e.g. `Maria and Tom`) |
| `{{recipient_name}}` | Mail-merge envelope name (e.g. `The Rivera Family`) |

Duplicating last year's card automatically bumps `{{year}}` to the upcoming season.

---

## Print Guardian

![Print Guardian panel showing traffic light warnings and check list](images/checks.jpg)

The traffic light in the top bar (and Step 4 **Check & print**) continuously checks every card side before export:

| Check | Warning (Amber) | Problem (Red) |
|---|---|---|
| **Photo resolution** | Effective DPI below **250** | Effective DPI below **180** |
| **Background resolution** | Low-DPI stock cover/tile image | — |
| **Safe zone** | Text or QR code near/outside safe margin | Clipped at trim |
| **Faces** | Face box near trim/fold/frame edge | Face cropped by frame or fold |
| **Readability / contrast** | Below WCAG AA against real background (including photos & patterns) | Severe contrast failure |
| **Text fit** | Word breaks between letters even after auto-fit | Overflowing text box |
| **Placeholders** | Unedited text like `The Smith Family`, `[brackets]`, or `Lorem ipsum` | — |
| **Missing assets & fonts** | Missing ornament/pack image | Uninstalled font or empty photo frame |
| **QR scannability** | Below `0.75″` printed size or `< 0.015″` module size | Invalid URL |

Most warnings include a **one-click fix** (such as *Zoom out*, *Replace photo*, *Re-frame faces*, or *Change font*).

---

## Mockup Preview

Switch **Editor ↔ Preview** in the top bar to view your card on a **Desk**, **With envelope**, or in a **Studio** backdrop. Flip flat cards over to inspect the back, or click folded cards to open and inspect the inside spread in 3D.
