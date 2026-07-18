# 老师 Chinese Teacher

Bailey's personal Mandarin study app (PWA). Daily lessons, spaced review, and tests built from weekly class vocabulary.

- **Progress is private**: everything (scores, streak, time, XP) is stored on the device in the browser's localStorage — nothing is ever sent to this repo or any server.
- **Install on phone**: open the site, then "Add to Home Screen" (Chrome: ⋮ menu; Safari: Share button). It runs standalone with the 中 icon.
- **Weekly updates**: new class words are added to the `VOCAB` array in `index.html` and pushed here; the service worker fetches the newest version on next open.

Built with Claude Code. Vocabulary sourced from weekly Preply class notes.
