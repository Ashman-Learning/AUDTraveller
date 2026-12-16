# FX Lab

FX Lab is a phone-friendly web app for Australian travellers. It answers the question **"What does this price cost me in AUD?"**

## Features
- Type a price in the local currency to see the likely cost in AUD. The app shows a central estimate, a likely range and the mid-market figure.
- Choose how you're paying: **Card** (network rate plus your bank's foreign transaction fee), **Travel card / app**, **ATM cash** (adds a per-withdrawal fee) or **Cash from home** (enter the rate you bought at for an exact figure).
- A rule of thumb for quick mental maths, such as "divide by 102".
- A price cheat sheet scaled to the currency, for example 1–500 USD or 100–50,000 JPY.
- A leftover-cash calculator for selling currency back to AUD.
- Remembers your country and settings. Works offline using the last rates it saved.

## Files
| File | Purpose |
|---|---|
| index.html | The app |
| manifest.json | Lets phones install it as an app |
| sw.js | Offline support (service worker) |
| icon-192.png, icon-512.png, apple-touch-icon.png | App icons |
| README.md | This file |

## Rates
Mid-market rates come from the free ExchangeRate-API open endpoint (https://open.er-api.com), which updates about once a day. Frankfurter (European Central Bank rates) is the backup. ExchangeRate-API requires the credit link in the app's footer, so please leave it in place.

Retail margins and card fees are **editable estimates**, not quotes.

## Publishing on GitHub Pages
1. Create a new public repository (e.g. `fx-lab`).
2. Upload all files to the top level of the repository (not inside a folder).
3. Go to Settings → Pages → Source: *Deploy from a branch* → `main` / `(root)` → Save.
4. After a minute or two the app is live at `https://<your-username>.github.io/fx-lab/`.

## Updating
1. Replace the changed files.
2. In `sw.js`, change `CACHE` (e.g. `fxlab-v1.0.0` → `fxlab-v1.0.1`).
3. In `index.html`, change `APP_VERSION` to match.
4. Phones pick up the new version the next time the app is opened twice.

Saved settings live in the phone's browser storage and survive updates.
