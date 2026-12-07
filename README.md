# Website Apps

Shared source repository for browser apps published on [oyvindblikstad.com](https://oyvindblikstad.com/).

## Apps

- [PodcastReady](apps/podcastready/) — browser-local podcast editing, audio analysis and WAV export.

Each app is self-contained under `apps/`. Production files are published to the matching folder in `brusmusic/oyvindblikstad`.

## Local preview

Run `python3 -m http.server 8000` from the repository root, then open `http://localhost:8000/apps/podcastready/`.

## Deployment

The site is served from the root of `brusmusic/oyvindblikstad` using GitHub Pages. Copy an app's contents to its matching root folder (for example `podcastready/`) for a release. This repository remains the source of truth.
