# Test Micro-Finance Ledger

A single-file micro-finance bank ledger application (HTML + CSS + vanilla JavaScript, no build step) that generates monthly account statements for a defined reporting period and reconciles them between an opening balance and a target closing balance.

## Features

- **Monthly ledger sheets** styled like a printed bank statement (A4 portrait, 210 × 297 mm)
- **20 seeded month tabs**: May 2026 → December 2027, with a configurable start/end range and entries-per-month
- **Inline cell editing**: click any cell to edit; running balances, month totals and the Balance C/F recalculate instantly
- **Generate Ledger**: builds a balanced demo ledger that closes exactly on the target, with unique `FT26…` transaction references
- **Balance to target**: adjusts the entry that can absorb the remaining variance
- **Seed pools** for Particulars, Narrative and Sender/Receiver, editable inline and applicable to any month
- **Upload Image**: attach a letterhead/logo image that appears on every monthly sheet, on screen and in the PDF
- **Template customization**: institution name, statement title, currency, account type, balance tinting, branch display
- **PDF Export View**: printable preview dialog with per-month A4 pages, continuation pages for long months, and a working Download PDF
- **Excel export**: real formula-driven `.xlsx` workbook (per-month sheets + Summary) via SheetJS
- **Import**: CSV, XLSX, or a photo of a statement (photo OCR requires the Claude browser capability; outside it, the photo is inserted as a sheet image instead)
- **Persistence**: full state saved to `localStorage` (key `meridian-ledger-v2`)

## Running the app

Open `index.html` in any modern browser — no server or build required.

> `index.html` is the complete application; it is byte-identical to the original deliverable file `Test Micro-Finance Ledger.html`.

External libraries load from CDNs (Tailwind CSS, Google Fonts, SheetJS, jsPDF, html2canvas, html-to-image), so an internet connection is needed for full styling and export functionality.

## Data model notes

- All amounts are integer **cents** internally, so totals never drift
- Balances chain month-to-month: each month opens with the previous month's close
- The reconciliation target pill shows whether the final close matches the target
