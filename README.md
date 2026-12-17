# Sheet-powered hours and events page (DEMO)

A one-file page for a small shop. The owner edits a Google Sheet on their phone; the page reads it and shows opening hours and upcoming events (sorted, past events hidden). Free stack: GitHub Pages plus Google Sheets. No libraries, no server.

"Demo Bookshop" is a made-up shop with sample rows in `sample-data.csv`. Sample event dates are written as "+N" (days from today) so the demo never looks stale; the "-12" row is a past event that the page hides on purpose. Real sheets use YYYY-MM-DD.

## Run it locally
`python3 -m http.server 8123` in this folder, then open http://localhost:8123/ (fetch needs http, not file://).

## Sheet columns
`type, date, title, note`
- `hours` rows: `date` = day (Mon, Tue...), `title` = the hours text (write "Closed" for a closed day), `note` optional.
- `event` rows: `date` = YYYY-MM-DD (format the column as plain text), `title`, `note` optional. Events dated before today are hidden; the rest are sorted by date.

## Swap in a real Google Sheet (one line)
1. In the Sheet: File, Share, Publish to web, pick the tab and "Comma-separated values (.csv)", Publish. Copy the link.
2. In `index.html`, change the one line
   `const SHEET_CSV_URL = "sample-data.csv";`
   to
   `const SHEET_CSV_URL = "https://docs.google.com/spreadsheets/d/e/.../pub?output=csv";`
3. Edits in the Sheet show on the page after Google refreshes the published copy (a few minutes).

Published sheets are public, so keep only what belongs on the website in them.

## Not in the demo
Real shop name, branding, map or contact block: set per client. `checks/` holds review screenshots and is not published.
