# Indicon Expense Report (template v6.2.0)

A web app for filling in the Indicon **v6.2.0** expense sheet. The page *is* the expense sheet: click or tap a cell and type.
You can attach and stamp receipts, then export one combined PDF (plus the filled Excel file).

- **One-file app:** everything (code, styles, fonts, logo, Excel template) is inside `index.html`.
- **Private:** it runs entirely in the browser, with no server and no database. Reports and receipt photos stay on each person's own device and are never uploaded.
- **Works on phones:** it can be installed to the home screen and works offline (`sw.js` + `manifest.webmanifest`).
- **File names** follow the company format: `26-11-22_26-11-29 Solomon Indicon Expense Report_v6.2.0.pdf` (one week: `26-11-29 Solomon Indicon Expense Report_v6.2.0.pdf`).

## Features
- **Sheet:** one sheet per week, identical to the Excel template. New reports start with **no date**: pick the **Week ending (Sunday)** next to the week tabs (it's highlighted until you do). If a date isn't a Sunday, the app explains the rule and offers the correct Sunday. Amounts can be `45.20`, `=10+15+30` or `1250 MXN` / `24.99 CAD`, converted with the sheet's *Currency Exchange Rate* box. Mileage is entered in miles at $0.50/mi. Undo/redo. Rates that look like typos are flagged.
- **Job numbers:** any day with an amount in Travel, Misc or Entertainment needs that section's **JOB COST/OVHD/JOB NUMBER** for the day. Missing ones turn red, and the app won't move on to Receipts or Export until they're filled. After the first job number on a week, the app offers to copy it to the other job number cells (all of them, or only days with amounts).
- **Receipts:** photos (JPG/PNG/HEIC) or PDFs, attached straight from a cell (📎). CAD/MXN receipts get a stamp like `67.78 CAD = 48.80 USD @0.72` placed on a blank part of the receipt. The editor opens with the **Stamp** tool: click anywhere to place the stamp. Text notes (bold, size), pen and rotate are also available.
- **Crop:** tap **Crop** to get a box with handles; drag the box to move it, drag a corner or edge to resize, then **✓ Apply crop** (or just press Done). Tap Crop again to leave crop mode; **Reset crop** brings back the full receipt.
- **Export:** one PDF with the weekly sheets first, then the receipts with captions. The filled Excel has one tab per week. All totals were verified against Excel to the cent.
- **History:** every report is saved automatically in the browser. You can reopen a report or copy it for a new week. Back up / restore lets you move reports between devices.

## Deploy
- **GitHub Pages:** Settings → Pages → *Deploy from a branch* → `main` / `(root)` → Save. The site goes live at `https://<user>.github.io/<repo>/`.

## Files
| File | What it is |
|---|---|
| `index.html` | the whole app |
| `sw.js` | offline support: always loads the newest version when online |
| `manifest.webmanifest` | lets phones install it as an app |
| `README.md` | this file |

---
© Brian Vanderpryt
Arnab Joy
