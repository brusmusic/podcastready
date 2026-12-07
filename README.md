# Web Apps

This repository is the shared source project for browser applications published on [oyvindblikstad.com](https://oyvindblikstad.com/).

## Apps

- [PodcastReady](apps/podcastready/) — browser-local podcast editing, analysis and WAV / MP3 export.

Each app is kept self-contained. Production files are copied into the corresponding folder in the static website repository when a release is published.

## Local preview

Serve the repository root over HTTP so browser workers and project files work:

```sh
python3 -m http.server 8000
```

Then open `http://localhost:8000/apps/podcastready/`.

## Deployment

The website is currently published from the root of `brusmusic/oyvindblikstad` with GitHub Pages. A release of an app must be copied to a folder at the website root (for example `podcastready/`) and committed there. Keep the app source here as the shared project source of truth.
