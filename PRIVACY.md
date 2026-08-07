# Privacy Policy

**Last updated: 7 August 2026**

Kanban-San is a single HTML file that runs entirely in your browser.

## What is collected

Nothing.

There is no account system, no server, no analytics, no telemetry, no crash reporting, and no error tracking. No code in this project transmits your board, your cards, your notes, or any usage data anywhere.

## Where your data lives

Your board is stored in your browser's `localStorage`, on your own device, under the keys `ksan_cols_v1`, `ksan_cards_v1`, and `ksan_misc_v1`.

Clearing your browser data will delete your board. There is currently no backup — this is a known limitation and export/import is a priority item on the backlog.

## Network requests

The app makes exactly one category of outbound request: **web fonts from Google Fonts** (`fonts.googleapis.com`, `fonts.gstatic.com`). Google may log your IP address when serving these, as it would for any site using their font CDN.

If you would prefer zero outbound requests, delete the two `<link rel="preconnect">` tags and the `<link href="https://fonts.googleapis.com/...">` tag from `index.html`. The app will fall back to system fonts and remain fully functional. Bundling the fonts locally is on the backlog.

## Third parties

None. No advertising, no trackers, no embedded third-party scripts.

## Changes

If this ever changes — for example if an optional sync feature is added — it will be opt-in, documented here, and announced in the release notes.

## Contact

Open an issue on the GitHub repository.
