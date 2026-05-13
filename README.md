# Timestamp Converter

A tiny in-browser tool that takes spreadsheet timestamps with timezone suffixes (`2026-02-01 05:10:12 UTC`, `2026-02-01 14:30:00 -05:00`, etc.) and turns them into native Excel datetimes in the format of your choice — so `=B2-A2` actually returns a duration.

**👉 Live demo: <https://morganjlopes.github.io/converter-timestamp/>**

Nothing is uploaded. Everything happens in your browser.

## Why

Database exports (Postgres, MySQL, BigQuery, Looker, etc.) routinely write timestamps as strings with a timezone suffix appended. Excel treats those cells as plain text, which means:

- You can't subtract one from another to get a duration
- You can't sort chronologically reliably
- Pivot tables and time-bucketing don't work
- Formulas like `=YEAR(A2)` return errors

This tool walks every cell, finds timestamp-shaped strings with a recognizable timezone suffix, shifts them to UTC, and writes them back as real Excel datetimes in the format you choose.

## Features

- **Two modes:**
  - **Normalize to UTC, strip TZ** (default): shifts the time to UTC, then drops the suffix
  - **Strip TZ only:** drops the suffix without shifting the time (useful if your data is already in the zone you want)
- **Pick your output format:** ISO datetime, ISO 8601 with `T`, date only, US datetime (12h or 24h), US date only, or long-form ("February 1, 2026 5:10 AM"). Date-only formats truncate to midnight so filtering and bucketing work.
- **Auto-detected input format** — ISO 8601 with `T` or a space, optional fractional seconds, and any supported timezone suffix
- **Real Excel datetimes** — output cells are numeric with a date format, not strings. `=B2-A2` works directly.
- **Smart cell detection** — only string cells with a recognizable timestamp pattern are touched. Names, IDs, numbers, and unrecognized cells pass through untouched.
- **No backend** — single static HTML page, nothing uploaded, no signup, no install.
- **Multi-sheet** — every worksheet in a workbook is processed.

## Examples

| Input                          | Output (Normalize)     | Output (Strip only)    |
| ------------------------------ | ---------------------- | ---------------------- |
| `2026-02-01 05:10:12 UTC`      | `2026-02-01 05:10:12`  | `2026-02-01 05:10:12`  |
| `2026-02-01 14:30:00 -05:00`   | `2026-02-01 19:30:00`  | `2026-02-01 14:30:00`  |
| `2026-02-01T14:30:00+0200`     | `2026-02-01 12:30:00`  | `2026-02-01 14:30:00`  |
| `2026-02-01 09:15:00 EST`      | `2026-02-01 14:15:00`  | `2026-02-01 09:15:00`  |

## Supported timezone suffixes

- `UTC`, `GMT`, `Z` (all treated as +00:00)
- Numeric offsets: `±HH:MM`, `±HHMM`, `±HH` (e.g. `-05:00`, `+0200`, `-05`)
- Common North American abbreviations: `EST`, `EDT`, `CST`, `CDT`, `MST`, `MDT`, `PST`, `PDT`, `AKST`, `AKDT`, `HST`

If your export uses something else (e.g. `Europe/Berlin`, `BST`), let me know and I'll add it. When in doubt, configure your export to use numeric offsets — they're unambiguous.

## Use it

Visit <https://morganjlopes.github.io/converter-timestamp/>, or open [`index.html`](./index.html) locally in any modern browser. Pick a mode and an output format, drop your file, and the converted copy downloads automatically as `<original> (UTC).xlsx` or `<original> (TZ stripped).xlsx`.

## Run locally

```bash
git clone https://github.com/<your-username>/converter-timestamp.git
cd converter-timestamp
open index.html        # macOS
# or just double-click index.html
```

No build step. No dependencies to install — [SheetJS](https://sheetjs.com/) is loaded from a CDN.

## Deploy to GitHub Pages

```bash
git init
git add .
git commit -m "Initial commit"
gh repo create converter-timestamp --public --source=. --push
gh api -X POST repos/:owner/converter-timestamp/pages \
  -f 'source[branch]=main' -f 'source[path]=/'
```

The site will be live at `https://<your-username>.github.io/converter-timestamp/` within a minute or two.

## Related

- [Hours Converter](https://github.com/morganjlopes/converter-hours) — convert between `H:MM` and decimal hours

## Tech

- Plain HTML / CSS / vanilla JS — single file
- [SheetJS (xlsx)](https://github.com/SheetJS/sheetjs) `0.18.5` via jsDelivr
- [canvas-confetti](https://github.com/catdad/canvas-confetti) `1.9.3` via jsDelivr (because successful conversion deserves a tiny celebration)
- Inline SVG favicon, no external assets

## License

MIT
