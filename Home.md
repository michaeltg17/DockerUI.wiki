# Docker UI

A lightweight user interface for your Docker stacks and more. It shows
every Docker Compose stack (and standalone container) on your machine as an
icon + name card with a live state badge — or, in kubernetes mode, every
workload and standalone pod in a cluster — plus user-defined **shortcuts**
and **LAN-discovered services**, and lets you **start**, **stop**, and
**restart** any of them from the browser.

State changes made anywhere (other terminals, other UIs, cron jobs, …) are
picked up automatically and pushed to the browser in real time.

## Features at a glance

- One card per compose stack, standalone container, shortcut, and LAN service,
  with live state and progress feedback while actions run
- Start / stop / restart any app from its card menu
- Real-time updates over a SignalR hub — the browser never polls
- Search, drag-and-drop card ordering (persisted), hide/show apps
- Rename any app's display name, icon, and URL from the UI
- Shortcuts with a searchable icon picker; on-demand LAN discovery
- Per-app and dashboard log viewers
- One optional password in front of the whole dashboard — the credential is a
  read-only file your deployment supplies, so the settings file stays committable
- Four themes, a renameable dashboard, and restart/stop of the dashboard itself

## Quick start

```bash
docker compose up -d
```

Then open http://localhost:5000.

The `docker-compose.yml` pulls the image from GHCR
(`ghcr.io/michaeltg17/docker-ui:latest`), which CI publishes on every push to
`main`. Each release is tagged with its version (`:0.1.0`), and unreleased work
can be published on demand as `-beta.N`, so a deployment can pin one build and the
dashboard menu then says which build it is running. Tags, releases and
the beta channel: [Development → Releases and beta builds](Development.md#releases-and-beta-builds).

To build from source instead, run `docker build -t docker-ui:latest .`
and set `image: docker-ui:latest` in `docker-compose.yml`.

The Docker socket is mounted read-only into the container. To serve on a
different host port, change the `"5000:8080"` mapping in `docker-compose.yml`.

## Pages

- [Features](Features) — what the dashboard can do, feature by feature
- [Configuration](Configuration) — appsettings.json, hot reload, URLs, icons
- [Kubernetes](Kubernetes) — the kubernetes backend: mapping, actions, RBAC
- [API](API) — HTTP endpoints and the SignalR hub
- [Architecture](Architecture) — how the pieces fit together
- [Development](Development) — running the project locally, tests, layout
