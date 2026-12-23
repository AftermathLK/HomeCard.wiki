# Address Book, Envelopes & Mail Merge

Keep your mailing list right inside HomeCard — private, encrypted on the server, and ready for personalized cards, printed envelopes, and Avery address labels.

---

## Personal & Household Address Books

* Store recipients with: **Name on envelope**, **Greeting name** (`salutation`), **Street lines 1 & 2**, **City**, **State / Province / County**, **Postal code**, **Country**, **Groups** (e.g., *Family*, *Work*, *Christmas list*), and **Notes**.
* Supports both **personal** and **household** scopes (`scope: 'personal' | 'household'`).
* **Encrypted at rest:** Every recipient row and your sender/return address are encrypted with **AES-256-GCM** in SQLite using the owner ID and entry ID as associated data (AAD). A row copied to another user cannot decrypt.
* **Privacy in logs:** Audit logs record imports, exports, deletes, and envelope/label print jobs as **counts only** — never names or street addresses.

### CSV Import & Export
* Import CSVs directly from **Google Contacts**, **Outlook**, or any spreadsheet.
* Files are parsed right in your browser (supports RFC 4180 quotes, UTF-8 BOM, comma, semicolon, and tab delimiters).
* HomeCard automatically matches columns, shows a live preview, cleans whitespace, and skips duplicates already in your list.
* Export your list back to CSV at any time (protected with formula-injection guards for safe opening in Excel/Sheets).

---

## Mail Merge (Personalized Cards)

Use recipient tokens anywhere in a card's text elements to personalize cards automatically:

| Token | Example output | Fallback (when previewing) |
|---|---|---|
| `{{salutation}}` | `Maria and Tom` | `Friends` |
| `{{recipient_name}}` | `The Rivera Family` | `The Rivera Family` |
| `{{recipient}}` | Alias for `{{recipient_name}}` | `The Rivera Family` |

When HomeCard detects a mail-merge token on a visible text element, the Export dialog lets you generate personalized card copies for everyone, a selected group, or specific recipients from your address book.

---

## Envelopes & Address Labels

HomeCard formats addresses the way each country expects and lets you print **envelopes**, **address labels**, or **return-address labels** straight to PDF.

> **Zero retention:** Envelope and label PDFs are rendered **in memory**, streamed straight back to your browser (`Cache-Control: no-store`), and **never written** to the exports folder or disk. The headless Chromium instance runs with no render grant and all network requests blocked.

### Features
* **Automatic envelope matching:** picks the smallest matching envelope (at least 3 mm / ⅛″ clearance each way) in your card's measuring system.
* **Styling:** choose a built-in typography style **or match the exact fonts and colours** of any card in your library.
* **Part-used label sheets:** specify how many labels to **skip** on the first sheet so you never waste stickers.
* **Alignment & test prints:**
  * Printer **X / Y offset** (up to ±0.5″) if your paper tray drifts
  * **Outlines toggle** to print label borders on plain paper and hold against your sheet up to the light
  * **Turn mode** (`none`, `down`, `up`) for printers that feed envelopes short-edge first
  * Sort by **Name** or **Postal code**
  * Set sender **Return address** in the top-left corner of envelopes

### 14 Built-in Envelope Sizes

| Envelope | Size | Fits |
|---|---|---|
| **A7** | 7.25 × 5.25 in | 5 × 7" cards |
| **A2** | 5.75 × 4.375 in | A2 note cards |
| **A6 (US)** | 6.5 × 4.75 in | 4 × 6" cards |
| **A9** | 8.75 × 5.75 in | 5½ × 8½" cards |
| **4 Bar** | 5.125 × 3.625 in | 3½ × 5" cards |
| **#10** | 9.5 × 4.125 in | 4 × 8" cards & tri-fold letters |
| **5½" square** | 5.5 × 5.5 in | 5 × 5" cards |
| **6½" square** | 6.5 × 6.5 in | 6 × 6" cards |
| **C6** *(ISO)* | 162 × 114 mm | A6 cards |
| **DL** *(ISO)* | 220 × 110 mm | DL cards & tri-fold A4 |
| **C5** *(ISO)* | 229 × 162 mm | A5 cards |
| **C4** *(ISO)* | 324 × 229 mm | A4 cards |
| **155 mm square** *(ISO)* | 155 × 155 mm | 150 mm square cards |
| **160 mm square** *(ISO)* | 160 × 160 mm | 150 mm square cards |
| **Custom** | 3–14 × 2.5–10.5 in | Any envelope stock |

### 12 Built-in Label Sheets (Avery Compatible)

| Sheet | Compatible Codes | Label Size | Paper | Grid | Type |
|---|---|---|---|---|---|
| **Avery 5160** | 8160, 5260, 18160 | 1 × 2⅝" | US Letter | 3 × 10 (30) | Address |
| **Avery 5161** | 8161 | 1 × 4" | US Letter | 2 × 10 (20) | Address |
| **Avery 5162** | 8162 | 1⅓ × 4" | US Letter | 2 × 7 (14) | Address |
| **Avery 5163** | 8163 | 2 × 4" | US Letter | 2 × 5 (10) | Address |
| **Avery 5167** | 8167 | ½ × 1¾" | US Letter | 4 × 20 (80) | Return |
| **Avery 5195** | 8195 | ⅔ × 1¾" | US Letter | 4 × 15 (60) | Return |
| **Avery L7160** | J8160 | 63.5 × 38.1 mm | A4 | 3 × 7 (21) | Address |
| **Avery L7161** | J8161 | 63.5 × 46.6 mm | A4 | 3 × 6 (18) | Address |
| **Avery L7162** | J8162 | 99.1 × 33.9 mm | A4 | 2 × 8 (16) | Address |
| **Avery L7163** | J8163 | 99.1 × 38.1 mm | A4 | 2 × 7 (14) | Address |
| **Avery L7165** | J8165 | 99.1 × 67.7 mm | A4 | 2 × 4 (8) | Address |
| **Avery L7651** | J8651 | 38.1 × 21.2 mm | A4 | 5 × 13 (65) | Return |
