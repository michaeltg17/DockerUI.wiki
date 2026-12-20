# API

## Apps (`/api/apps`)

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/api/apps` | List all apps (stacks, standalone containers, shortcuts, LAN services) as `AppDto` objects |
| `GET` | `/api/apps/hidden` | List the hidden apps |
| `POST` | `/api/apps/{name}/start` | Start all stopped containers of the app |
| `POST` | `/api/apps/{name}/stop` | Stop all running containers of the app |
| `POST` | `/api/apps/{name}/restart` | Restart all running containers of the app |
| `GET` | `/api/apps/{name}/logs` | Recent stdout/stderr of the app's containers, headed per container; returns `{ logs }` |
| `PUT` | `/api/apps/order` | Set the custom display order — `{ "order": ["a", "b"] }`; an empty list removes it |
| `PUT` | `/api/apps/{name}/visibility` | Show/hide an app or shortcut — `{ "hidden": true \| false }` |
| `PUT` | `/api/apps/{name}/settings` | Set display name, icon, and URL overrides — `{ "displayName", "icon", "url" }`; empty values clear the override |
| `POST` | `/api/apps/{name}/split` | Split services of a compose stack into their own cards — `{ "services": ["..."] }`; persisted in `DockerUI:AppSplits` |
| `POST` | `/api/apps/{name}/join` | Join a split part (`stack-service`) back into its stack |

`AppDto` is `{ name, displayName, icon, state: "running" \| "stopped", url,
services: [{ name, containerId, image, isRunning }], source: "docker" \|
"shortcut" \| "lan", color, splitFrom, splitServices }`, where
`splitFrom` is the stack a split part was split from (null otherwise),
`splitServices` the services split out of a stack card (empty otherwise), and
`color` the card's icon hue (0-359): the `DockerUI:Apps.<name>.Color`
override when the settings carry one, otherwise a hue derived from `source`
and `name`.
Route values are validated (400 on garbage like path separators).

## Shortcuts (`/api/shortcuts`)

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/api/shortcuts` | List shortcuts |
| `POST` | `/api/shortcuts` | Create a shortcut (`{ name, url, icon? }`); 409 on a duplicate name |
| `PUT` | `/api/shortcuts/{name}` | Update a shortcut's URL or icon |
| `DELETE` | `/api/shortcuts/{name}` | Delete a shortcut |

Shortcuts are persisted in `appsettings.json` (`DockerUI:Shortcuts`).

## LAN (`/api/lan`)

| Method | Path | Description |
| --- | --- | --- |
| `POST` | `/api/lan/scan` | Scan the LAN, auto-add new services as `lan` cards, and enrich them; returns `{ found, added }` |
| `POST` | `/api/lan/rescan/{name}` | Re-fetch the title and favicon of a discovered service by its name |

## Settings & self (`/api/settings`, `/api/self`)

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/api/settings` | Current settings plus `self` — the dashboard's own compose project name when it runs in a container, otherwise `null` |
| `PUT` | `/api/settings/name` | Rename the dashboard — `{ "name" }`; persisted as `DockerUI:Name` |
| `GET` | `/api/logs` | The dashboard's own container logs — `{ available, logs }` |
| `GET` | `/api/icons` | The icon paths the dashboard can serve (`/icons/…`), for the shortcut icon picker |
| `GET` | `/api/icons/suggest` | The icon the dashboard would auto-resolve for `?name=` (and optional repeated `image=` params) — `{ "icon": "/icons/…" \| null }`, for the picker's Auto button |
| `POST` | `/api/self/restart` | Restart the dashboard's own container |
| `POST` | `/api/self/stop` | Stop the dashboard's own container |

`/api/self/*` return 400 when the dashboard is not running in a container.

## Health

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/health/live` | Liveness probe |
| `GET` | `/health/ready` | Readiness probe (pings the Docker daemon) |

## Real-time updates

The SignalR hub at `/api/apps/hub` pushes `appsUpdated` (the full app list)
to every connected client whenever the daemon state changes. The payload
shape matches the `GET /api/apps` response (camelCase, enums as strings).

## Errors

Errors are returned as RFC 9457 `application/problem+json` with the human
message in `detail`: `DaemonUnavailableException` → 503,
`NotFoundException` → 404, `ConflictException` → 409, bad request values →
400, anything unexpected (incl. `DockerUIException`) → 500.
