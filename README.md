# Deadline Radar

A single-file, dark-theme deadline tracker for students. It tracks hackathons, swag opportunities, and course milestones with live countdowns, filters, local persistence, calendar export, and a shareable plain-text summary.

## Run it

Open `index.html` in any modern browser. No install, server, account, or external dependency is required. For local development, a static server also works, for example `python3 -m http.server` and then visit the shown local address.

All entered date-times are interpreted as India Standard Time (`Asia/Kolkata`). Data stays in the browser's `localStorage` under `deadline-radar-v1`.

## Features

- Live countdowns and automatic soonest-first order
- Visual urgency states: red under 24 hours, amber under 7 days, green otherwise, and grey after a deadline passes
- Add, edit, and delete deadlines
- Filter by hackathons, swag, or courses
- Copy upcoming deadlines as plain text
- Export upcoming deadlines to an `.ics` calendar file
- Preloaded with Kiroween, Innodata, PromptWars, and SWOC dates

## Built with Codex

Codex was used to design and implement the entire self-contained interface, including the responsive dark UI, IST-safe deadline parsing and formatting, `localStorage` persistence, clipboard fallback, and standards-based calendar-file generation. The result intentionally uses only vanilla HTML, CSS, and JavaScript so it can be opened directly as one portable file.
