# Architecture

## Overview

One container, two runtimes: an ASP.NET Core 10 minimal API that owns the
container-runtime integration and serves a static React SPA. No database —
the runtime (the Docker daemon, or a Kubernetes API server in kubernetes
mode) is the source of truth, polled every few seconds, and
`appsettings.json` holds everything user-configurable (shortcuts, per-card
overrides in lists whose entries carry their card key, order, name, LAN
settings) and is both read and
written at
runtime.

```
Browser (React SPA)
   │  GET/POST/PUT /api/apps...   ▲ appsUpdated (AppDto[])
   ▼                              │
ASP.NET Core (Api) ─── SignalR hub ──┘
   │  IAppRuntime (chosen at boot from 'DockerUI:Backend')
   ├── DockerAppRuntime ── Docker.DotNet ── unix:///var/run/docker.sock (ro) ── Docker daemon
   └── KubernetesAppRuntime ── k8s client ── kubeconfig / in-cluster ── Kubernetes API
```

## api (Api project)

- **Domain/** — shared model types: `AppDto` / `AppState` / `AppSource` /
  `AppServiceDto` and `Shortcut` (with its `Source` well-known values).
  `AppKey` is the card-key grammar: the source-prefixed identity every route,
  setting and hub message addresses a card by (`Docker:<project>`,
  `Docker:<project>:<service>`, `Docker:Container:<name>`,
  `Kubernetes:<ns>:<Kind>:<name>`, `Shortcut:<name>`, `Lan:<host>:<port>`),
  plus the parse/build helpers the runtimes and the settings validator use.
  `AppDto` separates the three things a name was used for: `Key` (the identity,
  the only unique one), `Name` (what the runtime or the user calls it) and
  `DisplayName` (what the card is titled).
- **Features/Apps**
  - `Endpoints/` — one class per endpoint: `GET /` (list), `GET /hidden`,
    `POST /start|/stop|/restart`, `GET /logs`, `PUT /order`,
    `PUT /visibility`, `PUT /settings`, `POST /split`, `POST /join` — a card is
    addressed by its key in the `app` **query parameter** (names may contain
    `/`, `#` or `:`, so nothing about a card travels as a path segment). The
    query value is checked by `AppKeyValidator`: an empty value, a traversal
    marker or a bare app name is a 400 that names the grammar.
    `AppsEndpointsBroadcast`
    is the shared "rebuild the list and re-broadcast over the hub" step.
  - `AppService` — the shared app operations: building the full app list
    (runtime apps plus shortcuts) and resolving an app (stack, container,
    workload, pod, or shortcut) to its runtime units. Runtime problems are
    wrapped in `DaemonUnavailableException` / `KubernetesUnavailableException`
    (→ 503) so they surface as a clean problem-details response.
  - `Runtime/` — the backend seam: `IAppRuntime` (build apps, resolve an app
    to its units, start/stop/restart, logs, self-app, ping) with two
    implementations, `DockerAppRuntime` (compose stacks and standalone
    containers through Docker.DotNet) and `KubernetesAppRuntime` (workloads
    and standalone pods through the k8s client; see
    [Kubernetes](Kubernetes) for the mapping, actions and RBAC).
    `KubeClientProvider` builds the k8s client from the settings.
  - `AppCatalog` — pure function: container/workload snapshots → `AppDto[]`.
    Groups docker containers by the `com.docker.compose.project` label
    (kubernetes apps are one card per workload or standalone pod), resolves
    each app's icon (see App icons below), and computes the aggregate state
    (`Running` / `Stopped`). Unit tested in isolation.
  - `AppBaseUrlTracker` — remembers the host of the most recent client
    request, the fallback for resolving auto-detected app URLs.
  - `Icons/` — `AppIconCatalog` resolves container images to icons (full
    image name, then last path segment) and app names to icons (exact match
    against the normalized icon file names, then fuzzy: boundary
    prefix/suffix, token subset, Levenshtein similarity ≥ 0.8 via
    FuzzySharp). `IconMappingLoader` loads the built-in image → icon catalog
    (`app-icons.json`) embedded in the assembly.
  - `Background/AppStateMonitor` — `BackgroundService` that polls
    `AppService.GetAppsAsync`, serializes the result, and broadcasts over
    SignalR only when the JSON changed. Also implements `IAppStateMonitor`
    so endpoints can force a re-broadcast right after a state change. On
    every cycle it checks the settings files' last write times and calls
    `IConfigurationRoot.Reload()` on change, so edited settings apply from
    the next poll even when file-change events don't propagate through the
    bind mount (e.g. Docker Desktop).
  - `Hubs/AppsHub` — the `AppAppsHub` SignalR hub mapped at
    `/api/apps/hub`; server → client only (`appsUpdated`).
- **Features/Shortcuts** — user-defined link cards. `Endpoints/` holds one
  class per endpoint (GET/POST `/api/shortcuts`, PUT/DELETE
  `/api/shortcuts/{name}`); `ShortcutService` keeps the shared code (input
  validation, persistence, post-change broadcast); `ShortcutStore` persists
  the list in the `DockerUI:Shortcuts` section of appsettings.json.
  `IconsEndpoint` (`GET /api/icons`, `GET /api/icons/suggest`) lists the
  icons available to the icon picker and suggests the one the catalogs
  resolve for a name/images.
- **Features/Settings** — `GET /api/settings` (current settings + the
  dashboard's own project name) and `PUT /api/settings/name`.
  `SettingsStore` is the single writer of `appsettings.json`: per-card
  overrides, hidden state, the custom order, and the dashboard name, each
  write serialized and followed by an `IConfigurationRoot.Reload()`. Every
  per-card section is keyed by card key, and `DockerUISettingsValidator` rejects
  a file that carries a bare app name in `Apps`, `AppSplits`, `Order` or
  `KnownApps`, naming the section and the entry: reading such an entry silently
  would drop a hidden card, a pinned order or a color without a word.
- **Features/Lan** — `LanScanner` probes a subnet over TCP and browses mDNS
  (`_http._tcp` / `_https._tcp`), yielding one finding per *open endpoint*: a
  host answering on two probed ports is two services, not one; `LanEnricher`
  fetches a service's page
  title and favicon; `LanService` orchestrates a scan (dedupe by the endpoint a
  card would open rather than by a title, persist as
  `lan` shortcuts, broadcast). Endpoints: `POST /api/lan/scan`,
  `POST /api/lan/rescan?name=`.
- **Features/Self** — `POST /api/self/restart` and `POST /api/self/stop`
  restart or stop the dashboard's own app: its container in docker mode
  (located by `OwnContainer` among the running containers), its pod in
  kubernetes mode (located by hostname among the cluster's pods, resolved
  through the owner chain to the workload).
- **Features/Logging** — `GET /api/logs` returns the dashboard's own
  container (or pod) logs.
- **Features/Health** — `/health/live` (no checks) and `/health/ready`
  (pings the active runtime backend via a `RuntimeHealthCheck`). Both are
  `AllowAnonymous`, so a monitor can probe a dashboard that asks for a password.
- **Features/Auth**
  - `CredentialProvider` — reads the credential **once at boot** from the file
    the deployment mounted (`Auth:PasswordFile` → hashed into an in-memory
    verifier; `Auth:AdminPasswordHashFile` → parsed and used as it stands) and
    holds it for the process. Two input shapes, one Argon2id verification path,
    so the per-attempt memory-hard cost is the same either way. It also owns the
    credential **fingerprint** (`dockerui:credential` claim): an HMAC-SHA256 of
    the credential under a generated `auth.key` in the state directory, issued in
    every session and compared on each request — that is what ends old sessions
    when a credential is rotated. Paths and work factors are reportable; the
    password and the digest never are.
  - `PhcString` — the PHC string grammar only (sections, parameter names, the
    base64 padding PHC omits). Knows nothing about what a *good* hash is.
  - `PasswordHash` — the policy: creates and parses argon2id at `v=19`, accepts
    `m,t,p` in that order within a floor (19456 KiB / 2 / 1) and a ceiling, and
    rejects anything else — other algorithms, other Argon2 versions, the
    `PBKDF2-SHA256` format this replaced — each with a message naming what is
    wrong. Verification is serialized through one gate so concurrent sign-ins
    cannot stack the memory-hard cost.
  - `AuthService` + `PasswordRequiredRequirement` / `PasswordRequiredHandler` —
    the cookie session (claim issuance, `SessionIsCurrent`), and the fallback
    authorization policy every route inherits (open mode passes; password mode
    needs a current session). `UnauthorizedResponse` / `UnauthorizedProblemConfigurator`
    give a refused request the same problem document as any other failure
    instead of the cookie handler's redirect, which a fetch client would follow
    into the SPA's HTML.
  - `Endpoints/` — `POST /api/auth/login`, `GET /api/auth/me`;
    `LoginRateLimiterPolicy` caps sign-in attempts per client from the live
    settings (429 as a problem document) and re-keys its limiter when they change.
- **Settings/** — `DockerUISettings` (the whole `DockerUI` section as one
  record, bound via `IOptionsMonitor`), its startup
  `DockerUISettingsValidator`, plus `AppUserSettings`, `AppIconMapping`,
  `LanSettings`, `KubernetesSettings`, and `AuthSettings` / `AuthMode` — which
  hold the mode and the *paths* of the credential, never the credential: an
  `Auth:AdminPasswordHash` value in the settings file is rejected by name,
  because that file is meant to be committed. The validator also resolves the
  contradictions (an `Open` mode next to a credential, both credential keys at
  once) and the closed default (password mode with no credential is a boot
  failure).
- **Exceptions/** — `DockerUIException` (base, → 500),
  `DaemonUnavailableException` and `KubernetesUnavailableException` (→ 503),
  `NotFoundException` (→ 404), `ConflictException` (→ 409),
  `NotRunningInContainerException`.
- **Setup/** — `EndpointsMapper` maps every route group (`/api/apps`,
  `/api/shortcuts`, `/api/lan`, `/api/self`, settings, icons, auth, health, hub);
  `ExceptionHandlerConfigurator` maps exceptions to RFC 9457 problem
  details (`BadHttpRequestException` → 400, else 500); `PasswordCommands` runs
  `--hash-password` / `--verify-password` instead of the dashboard (the password
  always comes from stdin, so it stays out of shell history and `docker inspect`;
  exit 0 match / 1 mismatch / 2 incomplete command);
  `DataProtectionConfigurator` points the session cookie's signing keys at a
  `data-protection/` directory in the state directory and creates it at boot —
  without it every restart would end every session, and a session could never
  outlive the process that issued it;
  `ProductVersion` reads the version this assembly was built with (the csproj's
  `<Version>`, or the beta workflow's build-arg override). It is the only way the
  running process can name its own build, and it has exactly one reader: the
  settings response, which the dashboard menu shows.
- **Extensions/** — small pure helpers (e.g. `string.JoinNonEmpty`,
  `Type.GetNameWithoutGenericArity`).
- **Program** — composes DI (`AddDependencies`: settings, the runtime
  backend chosen once at boot from `DockerUI:Backend`
  (`AddRuntimeDependencies`: the Docker daemon client, or the k8s client),
  apps, LAN, auth (`AddAuthDependencies`: the credential from the settings
  section plus the writable state directory — the credential is loaded there, not
  from the bound options, because a file is not a setting), health, SignalR with
  camelCase string-enum payloads) and
  `Configure()` adds the exception handler, static files, endpoint mapping,
  and the SPA fallback (which is also the fallback *authorization* policy, so a
  path nobody maps still asks for a session before it answers with the SPA
  document).

## App icons

`AppCatalog` resolves each app's icon in this order (first match wins); when
nothing matches, the UI's `AppIcon` renders the app's initials on a colored
background.

1. **The `Icon` of the card's `DockerUI:Apps` entry** (the entry whose `Key` is the card's
   key) in appsettings.json, or set via **Edit** in the UI: that card gets this icon,
   whatever runs in it. Any URL or data URI.
2. **The `dockerui.icon` container label** — the same per-stack override, but
   declared on a container in the stack's own `docker-compose.yml`, so it
   travels with the stack. First non-empty label across the stack's
   containers wins; any URL or data URI.
3. **`DockerUI:Icons`** — image → icon mappings in appsettings.json. A rule
   that applies to any app running a matching *image*, whatever the stack is
   named. Images are matched normalized (tags and digests stripped), falling
   back to the last path segment.
4. **The stack name against the icon catalog** — the app's name is matched
   against the icon file names in `ui/public/icons/`, exactly first
   (`wavelog` → `wavelog.svg`), then fuzzily (see `Icons/AppIconCatalog`
   for the scoring rules).
5. **The built-in image catalog** — the Umbrel-synced `app-icons.json`
   embedded in the assembly: container image → icon file served at
   `/icons/`. Same image matching as 3.
6. **Initials fallback** — no icon from any source; the background hue is
   `AppCatalog.IconHue(source, key)`: a hash of the card's source and card key,
   so the same card always gets the same color without storing anything (see
   [Configuration](Configuration.md#app-icons)).

1–2 (and 3, which the user also configures) are explicit choices, so they
beat the inference in 4–5: a wrong guess is just an odd icon, but overriding
a deliberate choice would not be. Within the automatic sources, the user's
own image mappings (3) win over the auto-generated catalog (5), and a
stack name the user chose (4) is a stronger signal than which container
image happens to be recognized first (5).

## ui/

- `src/app` — shell: providers (React Query, error boundary, notifications,
  document title) and a single-route router (`/` → `AppsPage`).
- `src/features/apps`
  - `types.ts` — the `App` shape as the API sends it: `key` (the card's
    identity), `name` (what the runtime or the user calls it) and
    `displayName` (the title shown). Only `key` is used to look a card up.
  - `card-key.ts` — `duplicateTitleKeys(apps)` (which titles appear on more
    than one card) and `describeCardKey(key)` (the readable form printed as that
    card's subtitle). Nothing is hidden when two cards share a title; they are
    labelled instead.
  - `api/` — thin typed wrappers, one module per endpoint (apps, actions,
    order, visibility, settings, shortcuts, LAN, self, logs, icons). A card is
    passed as `?app=<key>`; a shortcut record as `?name=<name>`.
  - `hooks/` — `use-apps` (query + start/stop/restart mutations, keyed by card
    key),
    `use-apps-hub` (SignalR connection that writes `appsUpdated` payloads
    straight into the React Query cache and invalidates after reconnects),
    `use-shortcuts`, `use-lan`, `use-logs`, `use-settings`,
    `use-rename-dashboard`.
  - `components/` — `apps-grid` (drag-and-drop ordering by card key, with a drop
    indicator), `app-card` (state badge, progress bar, per-card context
    menu, and the key subtitle when its title is duplicated), `app-icon`,
    `dashboard-menu` (the dashboard-level context menu),
    and the dialogs: `shortcut-dialog`, `edit-app-dialog`, `rename-dialog`,
    `logs-dialog`, `hidden-apps-dialog`, `icon-picker-dialog`.
- `src/features/auth` - the session gate. `use-auth` is a zustand store with
  three states (`checking` / `signed-out` / `signed-in`): the session is checked
  on boot, the `api-client`'s 401 hook ends it on any refused request, and the
  login page re-enters it. `auth-api.ts` types the two auth endpoints (the
  status answer is mode + source + work factor, never the credential).
  `login-page.tsx` is the whole screen while `signed-out`, including
  `password-source-dialog.tsx` — where the password comes from, and why this
  dashboard cannot change it. `auth-status-dialog.tsx` is the same answer from
  the dashboard menu (**Authentication**). There is no password form anywhere:
  the credential is the deployment's file.
- `src/components/ui` - the shared UI kit: `app-menu` (context menu),
  `button`, `confirm-dialog`, `dialog` (portal, focus trap, escape,
  backdrop, stacked dialogs), `notifications` (top-right toasts + persistent
  spinner notifications), `spinner`.
- `src/lib` — `api-client` (axios instance with a `response.data`-unwrapping
  interceptor; errors raise a toast and reject), `react-query`, `theme`
  (theme list + `localStorage` persistence), `url` (URL normalization).
- Styling: Tailwind CSS with shadcn-style theme tokens in `index.css`
  (`data-theme` variants: light, dark, docker, docker-v2).

## Deployment

`Dockerfile` is multi-stage: `node:24-alpine` builds `ui/dist`,
`dotnet/sdk:10.0` publishes the API, `dotnet/aspnet:10.0` runs it with the
UI in `wwwroot`. `docker-compose.yml` mounts the host Docker socket
read-only and exposes `5000:8080`. In kubernetes mode,
`kubernetes/manifest.yaml` deploys the same image in-cluster (a
ServiceAccount with the backend's RBAC, no socket needed). All
configuration lives in `appsettings.json` under the `DockerUI` section (see
[Configuration](Configuration)); an optionally mounted `appsettings.json`
replaces the packaged defaults and is hot-reloaded for everything except
the boot-time settings (`Backend`, `DockerSocketPath`,
`Kubernetes:KubeConfigPath`, and `Auth:Mode` / the two credential-file keys).
The image holds no password of its own — the packaged settings are
`Auth:Mode: "Open"` — and the credential that closes it is a separate file
mounted read-only, so the settings file stays committable (see
[Authentication](Configuration#authentication)). The two files the dashboard
does write for sessions (`auth.key`, `data-protection/`) live in its state
directory; losing them ends sessions and nothing else.
