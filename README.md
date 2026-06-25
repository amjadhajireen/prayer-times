# Prayer Times 🕌

A minimal, installable **PWA** showing the five daily prayer times (plus sunrise) for **Sri Lanka**. Built to live on the iPhone Home Screen — fullscreen, offline-capable, no app store needed.

### 👉 Live app: **https://amjadhajireen.github.io/prayer-times/**

Open the link in **Safari** on iPhone → Share (□↑) → **Add to Home Screen**. You get a crescent icon that launches fullscreen with no browser chrome.

## Features

- **Five prayers + sunrise** — Fajr, Sunrise, Dhuhr, Asr, Maghrib, Isha, with Arabic names.
- **Next-prayer card** with a live countdown (`in 1h 08m 41s`).
- **Gregorian + Hijri dates.**
- **Location** — defaults to Colombo; tap the 📍 chip to use your device GPS instead.
- **Offline** — caches the last fetched times via a service worker; still shows them with no connection.
- **Auto-updates** daily by date and location.

## Times & source

Prayer times are computed by the [Aladhan API](https://aladhan.com) using:

| Setting | Value |
| --- | --- |
| Method | University of Islamic Sciences, **Karachi** (`method=1`) |
| Asr (madhab) | **Shafi'i / Standard** (`school=0`) — the madhab ACJU follows in Sri Lanka. Use `school=1` for the later Hanafi Asr. |
| Default location | Colombo `6.9271, 79.8612` |
| Timezone | `Asia/Colombo` |

> ⚠️ Computed times may differ from the official **ACJU** (All Ceylon Jamiyyathul Ulama) Colombo timetable by a minute or two. Always verify against your local ACJU schedule for precision.

## Project structure

```
prayer-times/
├── index.html              # the whole app — UI + logic in one file
├── manifest.webmanifest    # PWA manifest (name, icons, standalone display)
├── sw.js                   # service worker — offline app shell + API cache
└── icons/                  # home-screen icon (crescent + star)
```

No build step, no dependencies, no API key. Just static files.

## Run locally

```bash
cd prayer-times
python3 -m http.server 4175
# open http://localhost:4175
```

The service worker and "Add to Home Screen" require HTTPS (or `localhost`), which is why production is served via GitHub Pages.

## Deploy

Hosted with **GitHub Pages** from `main` (root). Edit the files, `git push`, and Pages redeploys in ~30 seconds.

## License

MIT — do whatever you like.
