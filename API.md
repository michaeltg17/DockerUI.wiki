# API

Every route here — including [the document](#the-document-itself-apiopenapijson) —
needs a signed-in session when the dashboard is configured with
`DockerUI:Auth:Mode: "Password"`. [Authentication](#authentication-apiauth) and
[Health](#health) are the exceptions: they answer without one, which is how the
SPA decides whether to show a login page and how a monitor probes a locked
dashboard.

## The document itself (`/api/openapi.json`)

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/api/openapi.json` | This API as an OpenAPI 3.2 document, generated from the endpoints that are mapped |

The document is built from the routes themselves, so it cannot describe one this
build does not have. It carries the response schemas (`AppDto`, `SettingsResponse`,
`AppLogsDto`, …), the RFC 9457 problem responses each verb can answer, the `app`
query parameter every card verb takes, and a short explanation of the three rules a
url does not tell a caller: the card-key grammar, the problem+json error shape, and
the JSON merge-patch reading of a card's settings verb. `<info.version>` is the
version of the running build — the same string `GET /api/settings` reports and the
dashboard menu shows — so a client and a person agree about what they are talking to.

It is served under `/api`, which is what puts it behind the same session rule as the
routes it maps: on a dashboard with a password it answers 401 like any other call,
because it is a map of what a caller may change (start, stop, restart the whole
fleet), not free metadata. Each operation carries the session requirement, except
`POST /api/auth/login` and `GET /api/auth/me` — the two calls a client must be able
to make to find out whether it has to sign in at all.

The two [health probes](#health) are the rest of the anonymous surface, and they are
outside the document on purpose: a probe is not a resource a script calls, and its
caller is the image's own `HEALTHCHECK` or an orchestrator, which cannot sign in.
That list — the probes, the sign-in call, the auth status — is the same one the
document states in its `info.description`, because both describe the same endpoints.

## Authentication (`/api/auth`)

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/api/auth/me` | The dashboard's auth status — `{ mode: "password" \| "open", credential: { path, algorithm, memorySizeKiB, iterations, parallelism } \| null }`; 401 while a password is required and no valid session exists, which is how the SPA tells the two modes apart |
| `POST` | `/api/auth/login` | `{ "password" }` — sets the `dockerui.auth` session cookie and returns the same status; 401 (`"Incorrect password."`) when it does not match, 429 past `Auth:MaxLoginAttemptsPerWindow` |

There is no credential in either answer: the verifier is input the deployment
supplies, so the most a client can be told is that one exists, where it
was read from, and what work factor verifying it costs. There is no
change-password endpoint and no sign-out endpoint — a session ends when it expires
or when the credential is rotated (each one carries a fingerprint of the credential
that issued it). See [Authentication](Configuration#authentication) in the wiki.

One trap when driving sign-in from a script: **the API route is `/api/auth/login`, not
`/login`**. `/login` is the SPA's own route, and anything posted to it falls through to
the fallback page — a `200` with HTML, which reads as a successful sign-in while no
cookie was ever issued. Check for the `Set-Cookie` header, or for the JSON body.

## Apps (`/api/apps`)

A card is addressed by its **card key**, never by a name: two cards can share a
title (a shortcut named like a stack, the same workload in two namespaces), so a
name cannot say which card is meant. Keys travel as the `app` **query parameter**
— a name may contain a slash or a colon, which a path segment handles badly.

| Key | Card |
| --- | --- |
| `Docker:<project>` | a compose stack |
| `Docker:<project>:<service>` | one service split out of that stack |
| `Docker:Container:<container>` | a container with no compose project |
| `Kubernetes:<namespace>:<kind>:<name>` | a workload or standalone pod (`kind` as the API spells it: `Deployment`, `StatefulSet`, `DaemonSet`, `Pod`) |
| `Shortcut:<name>` | a shortcut the user made or a service a LAN scan saved |
| `Lan:<host>:<port>` | a discovered service, keyed by the endpoint it opens |

An `app` value that is not one of these — a bare `my-stack` from an older
settings file, say — is answered with 400 and the grammar, never by guessing a
card.

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/api/apps` | List all apps (stacks, standalone containers, shortcuts, LAN services) as `AppDto` objects |
| `GET` | `/api/apps/hidden` | List the hidden apps |
| `POST` | `/api/apps/start?app=<key>` | Start all stopped containers of the app |
| `POST` | `/api/apps/stop?app=<key>` | Stop all running containers of the app |
| `POST` | `/api/apps/restart?app=<key>` | Restart all running containers of the app |
| `GET` | `/api/apps/logs?app=<key>` | Recent stdout/stderr of the app's containers, headed per container; returns `{ logs }` |
| `PUT` | `/api/apps/order` | Set the custom display order — `{ "order": ["<key>", "…"] }`; an empty list removes it |
| `PUT` | `/api/apps/visibility?app=<key>` | Show/hide an app or shortcut — `{ "hidden": true \| false }` |
| `PUT` | `/api/apps/settings?app=<key>` | Set the display name, icon, color and URL overrides of a card - `{ "displayName", "icon", "url", "color" }`, read as a JSON merge patch (RFC 7386): a member the body leaves out is left as it is, a value writes that override, and `null` removes it, so the card goes back to what its runtime resolves. An empty name or URL asks for the same removal; an empty icon does not - it is the operator's own "no icon", a setting of its own. A `url` that is not an absolute URL, and is not empty, is 400 with the same sentence a shortcut's url gets: the dashboard's own dialog prefixes what a person types with https, so that guard is for the client that has no dialog. `color` is a hue (0-359) or `null`, which is the dialog's **Auto**: it removes the member, so the card goes back to the hue the dashboard derives - the only way the file can tell a color that was chosen from one that was not |
| `POST` | `/api/apps/split?app=<key>` | Split services of a compose stack into their own cards — `{ "services": ["…"] }`; persisted in `DockerUI:AppSplits` |
| `POST` | `/api/apps/join?app=<key>` | Join a split part back into its stack |

`AppDto` is `{ key, name, displayName, icon, state: "running" \| "transitioning" \| "stopped",
url, services: [{ name, containerId, image, isRunning }], source: "docker" \|
"kubernetes" \| "shortcut" \| "lan", color, isNew, splitFrom, splitServices,
iconOverride, urlOverride, colorOverride }`. `key` is the card's
identity above and the only member that is unique; `name` is what the runtime or
the user calls the card, `displayName` what the grid titles it — neither is ever
used to look anything up. `state` is the roll-up of the units in *this* reading:
nothing is remembered between two readings and no member records a verb someone
asked for. `transitioning` is only what the runtime marks by itself — the daemon's
`(health: starting)` for a container inside its health-check start period, a pod
that is `Pending` or being drained — never a guess from an in-flight request, which
is why a graceful stop is not one: a container inside its stop grace keeps
reporting `running` with no marker of any kind, so a stopping app is
indistinguishable from a running one to any client that did not ask. `splitFrom`
is the stack a split part was split from (null otherwise), `splitServices` the
services split out of a stack card (empty otherwise), and `color` the card's icon
hue (0-359): the `Color` member of the
card's `DockerUI:Apps` entry when the settings carry one, otherwise a hue
derived from `source` and `key`. `isNew` is whether the card appeared after the
dashboard's first look and has not been interacted with since (the baseline it is
measured against is in the state file, see
[Configuration](Configuration.md#files-the-dashboard-writes)). `icon`, `url` and
`color` are what the card **shows** — resolved from its settings and its runtime;
`iconOverride`, `urlOverride` and `colorOverride` are what the card's operator
**set** (null when nothing did, `""` for an explicit "no icon"). The dialogs
prefill from the overrides: a form prefilled from the resolved values would turn
an ordinary save into an override nobody chose, and could not say what **Auto**
would give back.

## Shortcuts (`/api/shortcuts`)

Shortcuts are records named by the user, so these routes keep the **name** — the
name is the record's key inside `DockerUI:Shortcuts`, and it also forms the card
key (`Shortcut:<name>`) the app routes above use.

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/api/shortcuts` | List shortcuts |
| `POST` | `/api/shortcuts` | Create a shortcut (`{ name, url, icon?, color? }`); 409 on a duplicate name. `color` is the hue chosen in the add dialog: it is written to the new card's `DockerUI:Apps` entry, not to the shortcut record — it travels here only because the card-settings verb needs a card key, and a shortcut that does not exist yet has none |
| `PUT` | `/api/shortcuts?name=<name>` | Update a shortcut's name, URL or icon. Renaming re-keys that card's settings entry (`DockerUI:Apps`) with it, so its color, hidden state and other choices follow the card |
| `DELETE` | `/api/shortcuts?name=<name>` | Delete a shortcut |

Shortcuts are persisted in `appsettings.json` (`DockerUI:Shortcuts`). A `url` here is held to the
same rule as a card's url override above: it must already be an absolute URL, or the request is 400
with the shape it wanted - a stored string that cannot be opened is a card that opens nothing. (The
guard runs on the verbs, not when the settings file is read: a hand-written `url` in
`DockerUI:Shortcuts` is used as it stands.)

## LAN (`/api/lan`)

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/api/lan/scan` | The scan this process is running, or the last one it finished: `stage` (`idle`/`running`/`completed`/`cancelled`/`failed`), the `options` it was given, its `progress` counts and its `rows` |
| `POST` | `/api/lan/scan` | Start a scan. Body: `{ subnet?, ports?: { from, to } }` - an absent subnet is `192.168.1.0/24`, an absent range is every port. Answers the snapshot; `409` while a scan runs |
| `POST` | `/api/lan/scan/cancel` | Stop the running scan where it stands; what it already reached stays in its list |
| `POST` | `/api/lan/scan/add` | Make cards of the selected rows. Body: `{ keys: ["Lan:<host>:<port>", …], hidden }`. Writes the `LanCards` record and, when `hidden`, the card's `Hidden` setting; answers `{ keys, hidden }` |
| `POST` | `/api/lan/rescan?app=<key>` | Re-fetch the title and favicon of one discovered card, by its card key |

A scan is a job, not a request that answers with cards: it runs in the background,
pushes `lanScanUpdated` over the hub with the same snapshot `GET /api/lan/scan`
returns, and holds its rows in memory until the dashboard restarts. Nothing
becomes a card until a row is passed to `/api/lan/scan/add`. A row carries the
key of the card it would become, what its page said (`name`, `title`, `icon`),
whether it speaks HTTP (`kind`: `web` or `other`) and, when the address already
has a card, why (`coverage`: `coveredByRuntime`, `existingShortcut`,
`existingCard`, with `coveredBy` naming the card).

One service on one host is one row and one card: a host answering on two ports gives
two cards (`Lan:192.168.1.20:80` and `Lan:192.168.1.20:8090`). A card is titled by
what it serves - the page title the enrichment finds, and its endpoint
(`192.168.1.20` for port 80/443, `192.168.1.20:8090` for any other port) as the
name it is saved under, so two services on one host never arrive as one card that
lost the second. That title is only ever a name: a page whose words are its status,
its server's default page or the address itself answers with `"title": null`, and the
endpoint is what the card shows. Endpoints are matched by `(host, port)`, never by a
title.

## Settings & self (`/api/settings`, `/api/self`)

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/api/settings` | Current settings plus `version`, the version this build was compiled with. The settings are serialized in exactly the shape the file has, so `Apps` and `AppSplits` are lists whose entries carry their `Key` (see [Configuration](Configuration.md#keys-are-values-never-property-names)); the UI reads `version` and the scan's `lan` defaults from this response |
| `GET` | `/api/logs` | The dashboard's own container logs - `{ available, logs }` |
| `GET` | `/api/icons` | The icon paths the dashboard can serve (`/icons/…`), for the shortcut icon picker |
| `GET` | `/api/icons/suggest` | The icon the dashboard would auto-resolve for `?cardName=` (and optional repeated `containerImage=` params) — the two names say which of the two the caller holds: a card's title, or a container image reference a runtime publishes — `{ "icon": "/icons/…" \| null }`, for the picker's Auto button |
| `POST` | `/api/self/restart` | Restart the dashboard's own container. Names no card and asks for no `?app=`: the dashboard's own card is in neither app list, so this verb resolves its key itself |
| `POST` | `/api/self/stop` | Stop the dashboard's own container. There is no matching start - a stopped dashboard has no API left to ask, so bringing it back is the deployment's doing |

`version` is the one response field that is not configuration: it was baked in at
build time (`0.1.0` for a release build, `0.1.0-beta.N` for a
[beta](Development.md#releases-and-beta-builds)) and no settings file can set it.

`/api/self/*` answers 500 - a problem document like any other failure - when this
process is not running in a container, so it has no card of its own to act on.

## Health

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/health/live` | Liveness probe |
| `GET` | `/health/ready` | Readiness probe (pings the Docker daemon) |

Both are answered **without a session**, even when the dashboard requires a password: their callers
are the image's own `HEALTHCHECK` and an orchestrator's probes, and neither can sign in. A locked
dashboard that answered 401 here would report itself unhealthy - on Kubernetes its Service stops
routing and its liveness probe restarts it forever.

## Real-time updates

The SignalR hub at `/api/apps/hub` pushes `appsUpdated` (the full app list)
to every connected client whenever the daemon state changes, and
`lanScanUpdated` (the same snapshot as `GET /api/lan/scan`) while the LAN scan
works and when it stops. Both payloads
match the shape of the matching `GET` (camelCase, enums as strings), so a client
has nothing to merge.

## Errors

Errors are returned as RFC 9457 `application/problem+json` with the human
message in `detail`: `DaemonUnavailableException` → 503,
`NotFoundException` → 404, `ConflictException` → 409, bad request values →
400, anything unexpected (incl. `DockerUIException`) → 500.

A path under `/api` that no endpoint owns is one of those errors, not a page: it answers 404 with
`detail` `"The API route '<path>' was not found."`. (It used to answer the SPA document with a 200,
which a browser never notices and a script reads as a successful answer.) A path outside `/api` is
still the SPA document - that is how a deep link survives a refresh. Because the SPA fallback matches
every path, a route asked with the wrong verb is answered the same way, as a route that is not there.

Auth failures use the same shape: 401 with `detail` `"Not signed in."` (no
session, or one that a rotated credential ended) and `"Incorrect password."` for a
sign-in that did not match; a rate-limited sign-in is 429,
`"Too many sign-in attempts; try again later."`. A refused session is never a
redirect: an API caller gets the problem document, not a `302` it would follow
into the SPA's HTML.

An unmatched `/api/...` path is **not** a 404 — the SPA fallback answers it with
the dashboard document (200, `text/html`). A client calling a route this build
removed (e.g. `POST /api/auth/change-password`) sees that, not a 404.
