# 🥝 milkiwidget

**Молочно-кивийный штаб: канбан, граф связей, аналитика и фокус-таймер — в одном HTML-файле.**

Ноль зависимостей · ноль сборки · ноль внешних запросов — работает даже с флешки в офлайн-лабе.
Данные живут только в твоём браузере и в JSON-бэкапах, которые ты делаешь сам.

![docker](https://github.com/makeitpop/milkiwidget/actions/workflows/docker.yml/badge.svg)
![license](https://img.shields.io/badge/license-MIT-a3e635)

![screenshot](docs/screenshot.png)

## Что внутри
- 🗂 **Канбан** — drag&drop, WIP-лимит, массовые операции, undo, сохранённые виды
- 🕸 **Граф связей** — проекты ↔ задачи ↔ теги, живая физика, экспорт PNG
- 📊 **Аналитика** — throughput, heatmap за 12 недель, средний цикл задачи, серии
- ⏱ **Фокус-таймер** — pomodoro 15/25/50, привязка к задаче, журнал операций
- ⌘K палитра команд · `/` поиск · `N` новая задача · `1–4` разделы
- 💾 Экспорт/импорт JSON, экспорт CSV, чистый старт (`?blank`)

## Запуск — три способа

**1. Просто файл:** скачай `index.html` → двойной клик. Всё.

**2. Локальный сервер** (Ruby есть почти везде):
```bash
ruby -run -e httpd . -p 8000   # → http://localhost:8000
```

**3. Docker** (non-root, read-only, для NAS/Pi):
```bash
docker run -d --name milkiwidget -p 127.0.0.1:8000:8080 \
  --restart unless-stopped ghcr.io/mlkiss/milkiwidget:latest
```
или `docker compose up -d` с `compose.yaml` из репы (amd64 + arm64).

## Данные и приватность
- Сервер и контейнер **только раздают статику** — ничего не хранят, аккаунтов нет.
- localStorage привязан к origin: данные на `localhost:8000` и на GitHub Pages — **раздельные**. Перенос: Экспорт JSON → Импорт.
- Бэкап — кнопка «Экспорт»: один JSON-файл со всем штабом.

## Roadmap
- [ ] Sinatra + SQLite бэкенд: синхронизация между машинами
- [ ] Импорт событий из milkhunt: детект сработал → задача на доске → узел в графе
- [ ] Светлая «лабораторная» тема
- [ ] Экспорт отчёта недели в Markdown

## License
MIT
