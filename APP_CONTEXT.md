# Rent Tracker PWA — App Context

This file is the single source of truth for any AI agent or developer working on this app.

---

## Tech Stack

| Layer       | Technology |
|-------------|-----------|
| Frontend    | Vanilla HTML + CSS + JavaScript (single `index.html`, no build step) |
| Database    | Firebase Firestore (Web SDK v10.7.1, compat mode) |
| Charts      | Chart.js v4.4.0 via CDN |
| Hosting     | Vercel (`vercel.json` present) |
| PWA         | `manifest.json` + `service-worker.js` |
| Fonts       | Google Fonts — Inter |

---

## File Structure

```
/
├── index.html          ← Entire SPA (CSS + HTML + JS)
├── manifest.json       ← PWA manifest (theme: #16a34a green)
├── service-worker.js   ← PWA offline caching
├── vercel.json         ← Vercel deploy config
└── APP_CONTEXT.md      ← This file
```

---

## Architecture

Single-page application entirely in `index.html`. Tab-based navigation (Properties / History / Reports).

### State Variables (global JS)

| Variable       | Type     | Purpose |
|----------------|----------|---------|
| `properties`   | Array    | All property objects from Firestore |
| `payments`     | Array    | All payment objects from Firestore |
| `currentMonth` | Date     | Active month in "Month" view mode |
| `viewMode`     | string   | `'month'` or `'range'` |
| `rStart`       | Date     | Range start (Range mode) |
| `rEnd`         | Date     | Range end (Range mode) |
| `histFilter`   | string   | Active history filter (`'all'` or propertyId) |

---

## Firebase Schema

### `properties` collection

```js
{
  name:         string,    // Tenant name
  propertyType: string,    // 'residential' | 'commercial'
  unit:         string,    // e.g. "Unit 101"
  rent:         number,    // Monthly rent (₹)
  dueDate:      number,    // Day of month (1–31)
  contact:      string,    // Phone / email (optional)
  addedDate:    Timestamp
}
```

### `payments` collection

```js
{
  propertyId:   string,           // Firestore doc ID of property
  months:       string[],         // Array of 'YYYY-MM' strings, e.g. ["2026-01","2026-02"]
  amount:       number,           // Total amount paid (can cover multiple months)
  date:         string,           // Payment date 'YYYY-MM-DD'
  method:       string,           // 'cash' | 'bank_transfer' | 'upi' | 'check'
  notes:        string,           // Optional free-text
  recordedDate: Timestamp
}
```

> **Legacy note:** Old payments may have a single `month` string instead of a `months` array.
> `payStatus()` handles both formats.

---

## Key Functions

| Function | Location | Description |
|----------|----------|-------------|
| `loadData()` | `<script>` | Fetches both Firestore collections, calls `renderAll()` |
| `renderAll()` | `<script>` | Top-level render — calls stats, properties, history |
| `payStatus(propId, monthKey)` | `<script>` | Returns `{status, payment}` — `'paid'`, `'pending'`, or `'overdue'` |
| `calcStats(monthKeys[])` | `<script>` | Aggregates expected/collected/pending/rate for given months |
| `renderProperties(monthKeys[])` | `<script>` | Renders property cards; in range mode shows month pills per card |
| `openPayModal(propId, preMonth?)` | `<script>` | Opens payment modal, pre-selects the given month |
| `recalcAmount(rent)` | `<script>` | Re-calculates total based on checked months |
| `markPayment(event)` | `<script>` | Saves payment to Firestore |
| `renderHistory(filter)` | `<script>` | Renders payment history list |
| `renderReports()` | `<script>` | Renders Chart.js bar + doughnut charts |
| `addProperty(event)` | `<script>` | Adds a new property to Firestore |
| `deleteProp(id)` | `<script>` | Deletes a property from Firestore |
| `setViewMode(mode)` | `<script>` | Switches between `'month'` and `'range'` view |
| `navMonth(dir)` | `<script>` | Navigates current month ±1 |
| `activeMonths()` | `<script>` | Returns `string[]` of active YYYY-MM keys for the current view |

---

## View Modes

### Month Mode (default)
- Navigator shows `← March 2026 →`
- Stats reflect a single month
- Each property card shows a single status badge (Paid / Pending / Overdue)
- "Mark Paid" button visible if not yet paid

### Range Mode
- Two dropdown selectors: `[Start Month] → [End Month]`
- Stats aggregate across all months in range
- Each property card shows a row of **month pills** (e.g. Jan Feb Mar), each colored by status
- Clicking a month pill opens the payment modal pre-selecting that month
- "Mark Paid" button always visible

---

## Payment Modal (multi-month)

- Shows up to 8 months as clickable tiles (range mode: all range months ±1; month mode: -3 to +2)
- Each tile shows: month name, year, and a status dot (green=paid, red=overdue, grey=pending)
- Auto-calculates: `N months × ₹rent = ₹total`
- Amount field is editable (user can override for partial/custom payments)
- Requires: at least one month selected + payment method

---

## Design System (CSS Variables)

```css
--primary:    #16a34a   /* green-600 */
--primary-lt: #22c55e   /* green-500 */
--primary-dk: #15803d   /* green-700 */
--bg:         #f0fdf4   /* very light green tint */
--card:       #ffffff
--text:       #0f172a   /* slate-900 */
--text-2:     #475569   /* slate-600 */
--text-3:     #94a3b8   /* slate-400 */
--border:     #e2e8f0   /* slate-200 */
```

Status colors: `--green-*` (paid), `--amber-*` (pending), `--red-*` (overdue), `--blue-*` (commercial badges).

---

## 50/50 Owner Split

The app is built for **two co-owners** splitting rent equally. Every property card shows:
- Full rent: `₹12,000`
- Owner's share: `Your: ₹6,000`

This `× 0.5` logic is baked into `renderProperties()`. Do not remove it.

---

## Development Guidelines

1. **No build step** — edit `index.html` and refresh the browser. No npm, no Vite.
2. **CSS variables** — always use the `:root` variables, never hard-code colors.
3. **Firebase config** is embedded in `index.html`. It's a client-side config (not a secret).
4. **Multi-month payments** — always save `months: string[]`, never a single `month` string.
5. **Mobile-first** — test at 390px wide. Bottom-sheet modals on mobile, centered on desktop (≥600px).
6. **No auth** — data is publicly accessible. This is an internal tool; add Firestore rules if needed.
