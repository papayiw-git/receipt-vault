# Warranty Safe (internal idea key: Receipt Photo OCR - Purchase Date + Store, #4)

Photograph a receipt. The app reads the purchase date and store, calculates the warranty
expiry date, reminds you before it runs out, and keeps every receipt photo in one place -
so a broken appliance is never blocked by a lost receipt.

Brand name shown in the UI: **Warranty Safe** / Thai: **ตู้เซฟประกัน**.
The internal idea key ("Receipt photo OCR - purchase date + store, #4") is kept here for
handoff traceability only; it is never shown as a heading inside the product.

## Files

- `ReceiptVaultApp.dc.html` - the real, single-flow working app. Open it directly in a
  browser. Log in, browse items grouped by warranty urgency, tap an item for full detail,
  scan a new receipt end to end (capture or pick from library, OCR result review, save),
  check notifications, and change settings. State is kept in `localStorage`, so items you
  add or delete, and your language choice, persist across reloads.
- `ReceiptVaultOverview.dc.html` - a static screens gallery. All 10 required screens are
  laid out side by side (onboarding, log in, sign up, home, detail, add/edit item,
  notifications, settings, empty state, error state) so every screen's elements can be
  reviewed at a glance without navigating the app. A few controls (language toggle,
  notification tabs, settings toggles) remain interactive for spot-checking.
- `assets/receipt-*.png` - seven generated receipt photographs (including one
  intentionally blurry/low-light shot) used as the "real photo" content throughout both
  files. These are synthetic images rendered with HTML canvas for this project, not
  stock photography.
- `README.md` (this file) and `README.th.md` - English and Thai handoff notes.

## How to open / run

Both `.dc.html` files are self-contained static pages. Double-click to open in any
modern browser, or serve the project folder with any static file server. No build step,
package manager, or server-side code is required for the front-end prototype itself.

## Core flow (single-flow app)

1. Onboarding -> Log in / Sign up (mock auth, no real backend).
2. Home: items grouped by urgency - Needs review, Expiring soon, Active, Expired. Each
   card shows the real receipt photo, store, and days remaining.
3. Tap an item -> Detail: record ID, purchase date, warranty period and end date, OCR
   confidence, source (camera/gallery/manual), and an audit line ("added on ...").
   Edit, export (mock PDF), or delete (with inline confirmation) from here.
4. Scan a new receipt: capture or choose from a mock photo library (one photo is flagged
   low-light and deliberately fails OCR, to demonstrate the retry/manual-entry fallback).
   On success, review the OCR-filled store + date (with confidence badges), type the item
   name, pick a warranty length, and save. The new item appears at the top of Home
   immediately.
5. Notifications: auto-generated from items that are expiring, expired, or need review.
6. Settings: reminder lead time (30/60 days), auto-backup toggle, language switch, log out.
7. A desktop companion view (1440px, sidebar + grid + master-detail panel) is available
   from the "Desktop view" button, per the brief's requirement to support a wider
   dashboard/settings breakpoint alongside the 390px mobile-first design.

## Features

- Bilingual TH/EN: every label, validation state, empty/error/success message, and all
  sample data has both languages. The toggle lives in the header and in Settings, and the
  choice persists in `localStorage`.
- Realistic sample data: six pre-loaded items covering every status (active, expiring
  soon, expired, needs review) plus a seventh you add yourself through the scan flow.
- Visual proof elements throughout: record IDs, timestamps, OCR confidence percentages,
  capture source (camera/gallery/manual), and an audit trail line on every item.
- No emoji anywhere in the UI. All icons are custom inline SVG line icons.

## Naming rationale

The idea's internal data key is long and implementation-oriented. "Warranty Safe" /
"ตู้เซฟประกัน" was chosen as the product-facing name because it is short, plain-language,
and matches the requested mood directly ("like a digital safe/vault" for your warranties)
without relying on jargon.

## Limitations

- OCR, authentication, notifications, and PDF export are simulated (setTimeout-based
  mocks) - there is no real backend, camera capture, or push notification integration.
  This matches the brief: front-end prototype with mock API / localStorage state.
- Receipt photos are synthetically generated for this demo, not real photographs.
- The desktop companion view is fully built for Home, Notifications, and Settings (the
  screens the brief calls out); other flows (onboarding/auth/scan) are mobile-first only,
  consistent with "mobile first" platform guidance.

## Screenshots

| Home | Add item | Settings |
| --- | --- | --- |
| ![Warranty Safe home](screenshots/receipt-vault-home.png) | ![Warranty Safe add item](screenshots/receipt-vault-add-edit.png) | ![Warranty Safe settings](screenshots/receipt-vault-settings.png) |

## Repository

https://github.com/papayiw-git/receipt-vault
