# API

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/api/apps` | List all stacks/containers as `AppDto` objects |
| `POST` | `/api/apps/{name}/start` | Start all stopped services of the app |
| `POST` | `/api/apps/{name}/stop` | Stop all running services of the app |
| `POST` | `/api/apps/{name}/restart` | Restart all running services of the app |
| `POST` | `/api/lan/scan` | Scan the LAN, auto-add new services as `lan` cards, and enrich them; returns `{ found, added }` |
| `POST` | `/api/lan/rescan/{name}` | Re-fetch the title and favicon of a discovered service by its name |
| `GET` | `/health/live` | Liveness probe |
| `GET` | `/health/ready` | Readiness probe (pings the Docker daemon) |

The SignalR hub at `/api/apps/hub` pushes `appsUpdated` (the full app list)
to every connected client whenever the daemon state changes.

Errors are returned as RFC 9457 `application/problem+json` with the human
message in `detail`: `DaemonUnavailableException` → 503,
`NotFoundException` → 404, `ConflictException` → 409, bad request values →
400, anything unexpected (incl. `DockerUIException`) → 500.
