# Docker UI

A lightweight, Umbrel-style dashboard for your Docker stacks. It shows every
Docker Compose stack (and standalone container) on your machine as an icon +
name card with a live state badge, and lets you **start**, **stop**, and
**restart** any of them from the browser.

State changes made anywhere (other terminals, other UIs, cron jobs, …) are
picked up automatically and pushed to the browser in real time.

## Quick start

```bash
docker compose up -d
```

Then open http://localhost:5000.

The `docker-compose.yml` pulls the image from GHCR
(`ghcr.io/michaeltg17/docker-ui:latest`), which CI publishes on every push to
`main`. To build from source instead, run `docker build -t docker-ui:latest .`
and set `image: docker-ui:latest` in `docker-compose.yml`.

The Docker socket is mounted read-only into the container. To serve on a
different host port, change the `"5000:8080"` mapping in `docker-compose.yml`.

## Pages

- [Configuration](Configuration) — appsettings, hot reload, app web URLs, icons
- [API](API) — HTTP endpoints and the SignalR hub
- [Development](Development) — running the project locally, tests, layout
- [Architecture](Architecture) — how the pieces fit together
