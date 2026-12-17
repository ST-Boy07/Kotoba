# Kotoba — Japanese learning app

A small installable PWA prototype for Russian-speaking beginners.

## Run locally

Serve this folder over HTTP (service workers require localhost or HTTPS):

```bash
python3 -m http.server 8000
```

Open http://localhost:8000.

## Current implementation
- Guided course path with 12 sequential lessons across two units.
- Multiple-choice vocabulary, listening (browser Japanese speech synthesis), kana recognition, and word-order exercises.
- Immediate feedback and unlimited retries/skips; no hearts or energy.
- Local progress persistence, XP, streak, lesson completion, mastery tracking, review queue, statistics, JSON export/import.
- Kana reference grid and compact grammar explanations.
- Responsive layout and basic PWA manifest/service worker.

## Scope notes
This is a functional first vertical slice, not the full multi-year curriculum. The current course data is intentionally a small seed set. Browser speech synthesis depends on the device's installed Japanese voice. Progress is stored locally in this browser; cross-device sync and accounts are not included. Kana writing stroke recognition, full kanji curriculum, audio assets, and advanced speech scoring remain future development work.
