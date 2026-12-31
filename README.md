# 🥝 milkiwidget

**Your personal HQ in a single HTML file: goals, kanban, link graph, analytics and a focus timer.**

Zero dependencies · zero build step · zero external requests — runs from a USB stick in an air-gapped lab.
Your data lives only in your browser and in the JSON backups you make yourself.

[![docker](https://github.com/makeitsplash/milkiwidget/actions/workflows/docker.yml/badge.svg)](https://github.com/makeitsplash/milkiwidget/actions)
![license](https://img.shields.io/badge/license-MIT-a3e635)
![single file](https://img.shields.io/badge/one-file-22d3ee)

**[→ Try it online](https://makeitsplash.github.io/milkiwidget/)**

![screenshot](docs/screenshot.png)


## Features
- 🎯 **Goals** — break a big goal into tasks, watch progress rings fill up, get a rough ETA, auto-celebration on completion 🏆
- 🗂 **Kanban** — drag & drop, WIP limits, bulk actions, undo, saved views
- 🕸 **Link graph** — goals ↔ tasks ↔ projects/tags, live physics, PNG export
- 📊 **Analytics** — throughput, 12-week heatmap, average cycle time, streaks
- ⏱ **Focus timer** — pomodoro 15/25/50, tied to a task, operation log
- 🌐 **RU / EN interface** — switch in the topbar, travels with your JSON backup
- ☀️ **Light "lab" theme** and ⚙️ settings panel (click your name in the sidebar)
- ⌘K command palette · `/` search · `N` new task · `G` new goal · `1–4` views
- 💾 JSON export/import, CSV export, clean start (`?blank`)

## Quick start

**1. Just a file:** download `index.html` → double-click. That's it.

**2. Local server** (Ruby ships almost everywhere):
```bash
ruby -run -e httpd . -p 8000   # → http://localhost:8000
```

**3. Docker** (non-root, read-only, amd64 + arm64 — NAS / Raspberry Pi friendly):
```bash
docker run -d --name milkiwidget -p 127.0.0.1:8000:8080 \
  --restart unless-stopped ghcr.io/makeitsplash/milkiwidget:latest
```
or `docker compose up -d` with the `compose.yaml` from this repo.

## Your data & privacy
- The server and the container **only serve static files** — they store nothing, no accounts.
- localStorage is origin-bound: data on `localhost:8000` and on GitHub Pages are **separate**. Move it via Export JSON → Import.
- A backup is one JSON file with your whole HQ. Keep it on a USB stick.

## Roadmap
- [ ] Sinatra + SQLite backend: sync across machines
- [x] English UI (i18n)
- [x] Light "lab" theme
- [ ] Weekly report export to Markdown

## License
MIT
