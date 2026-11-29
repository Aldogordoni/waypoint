# Waypoint

A personal audiobook player that runs as an installable web app.

**Open:** https://aldogordoni.github.io/waypoint/. On iPhone, open it in Safari, then tap Share → Add to Home Screen.

## Features
- Import MP3 / M4A / M4B files. Several files can become one book with parts.
- Reads embedded cover art, title, author, and chapters (ID3 `CHAP`, MP4 `chpl`).
- Resumes exactly where you stopped, with smart rewind after breaks.
- Waypoints (bookmarks) with names and notes, shown as flags on the scrubber.
- Collections, search, filters (in progress, not started, finished) and sorting.
- Sleep timer: presets, custom length, end of chapter or part, +10 min.
- Speed from 0.5× to 3×, globally or per book. Skip intervals are configurable.
- Lock-screen controls through the Media Session API.
- Drive mode: full-screen giant controls (play, back and forward 30 s, one-tap mark) with the screen kept awake.
- Listening stats: today, last 7 days, streak, all time.
- Backup and restore of progress, waypoints and details as JSON.

Audio is stored only on your device (IndexedDB). Nothing is uploaded.
