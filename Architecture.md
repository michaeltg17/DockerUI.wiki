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
ASP.NET Core (DockerUI.Api) ─── SignalR hub ──┘
   │  IAppRuntime (chosen at boot from 'DockerUI:Backend')
   ├── DockerAppRuntime ── Docker.DotNet ── unix:///var/run/docker.sock (ro) ── Docker daemon
   └── KubernetesAppRuntime ── k8s client ── kubeconfig / in-cluster ── Kubernetes API
```

## api (DockerUI.Api project)

- **Domain/** — shared model types: `AppDto` / `AppState` / `AppSource` /
  `AppServiceDto` and `Shortcut` (the link a person typed: name, url, icon —
  nothing a LAN scan observed belongs in it).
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
  - `Icons/` — `AppIconCatalog` resolves container image references to icons (full
    image reference, then last path segment) and a card name to an icon (exact match
    against the normalized catalog app ids, then fuzzy: boundary
    prefix/suffix, token subset, Levenshtein similarity ≥ 0.8 via
    FuzzySharp). `IconMappingLoader` loads the built-in image → icon catalog
    (`app-icons.json`) embedded in the assembly. Its two reads are endpoints of their
    own, one file each under `Icons/Endpoints/`: `GetIconsEndpoint` (`GET /api/icons`,
    every path the picker may offer) and `GetSuggestedIconEndpoint`
    (`GET /api/icons/suggest?cardName=&containerImage=`, the icon the catalogs would
    resolve for that form state — the two query names say which of the two the caller
    is holding). The url is the catalog's — a side-effect-free read whose input is
    the card name and container images a dialog is typing, not an app — so it is not under
    `/api/apps/{key}`, which would reserve a literal segment from user-chosen names;
    the folder is the Apps feature's ownership, where the catalogs live.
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
- **Features/Shortcuts** — the link cards **a person typed**. `Endpoints/` holds one
  class per endpoint (GET/POST `/api/shortcuts`, PUT/DELETE
  `/api/shortcuts/{name}`); `ShortcutService` keeps the shared code (input
  validation, persistence, post-change broadcast); `ShortcutStore` persists
  the list in the `DockerUI:Shortcuts` section of appsettings.json — name, url
  and icon only. Hiding, renaming, re-iconing or ordering such a card is the same
  per-card setting any other card's has (`DockerUI:Apps`, keyed `Shortcut:<name>`),
  and `AppService.BuildShortcutApps` merges that intent in when it builds the cards.
  What a LAN scan observed is not a shortcut: it is a record in `appstate.json`.
  The icon reads the picker uses are not here either: they belong to the Apps
  feature (`Features/Apps/Icons/Endpoints`), because they read its catalogs.
- **Features/Settings** - `GET /api/settings` (current settings and this
  build's version).
  `SettingsStore` is the single writer of `appsettings.json`: per-card
  overrides, hidden state and the custom order, each
  write serialized and followed by an `IConfigurationRoot.Reload()`. Every
  per-card section is keyed by card key, and `DockerUISettingsValidator` rejects
  a file that carries a bare app name in `Apps`, `AppSplits` or
  `Order`, naming the section and the entry: reading such an entry silently
  would drop a hidden card, a pinned order or a color without a word.
- **Settings/** also owns the second file. `AppStateStore` (with the
  `ObservedState` / `ObservedCard` / `ObservedLanCard` model) is the single
  owner of `appstate.json`: `KnownApps` (the baseline for the **New** badge,
  advanced when a snapshot is listed — of every card kind, because a baseline is
  a set of card keys, so a shortcut someone just added and a discovered card
  someone just made are tagged exactly as a stack that was just deployed), the kubernetes
  spec snapshots and pre-stop replica counts, and one `LanCards` record for each
  discovered card — for each endpoint a person turned into a card, never for
  every endpoint a scan happened to reach. It keeps the file in memory and re-reads it when it changes on disk —
  a kubernetes API write, or another process restoring a backup. `CardEntries` is
  the traversal both files' per-card lists share: they are lists whose entries
  carry a `Key` value, never objects named by a key, because the configuration
  system splits JSON property names on ':'.
- **Features/Lan** — `LanScanner` runs a scan in two passes and browses mDNS
  (`_http._tcp` / `_https._tcp`), yielding one finding per *open endpoint*: a
  host answering on two probed ports is two findings, not one. The first pass asks
  which addresses answer at all (an ICMP echo over a `SOCK_DGRAM` socket —
  `System.Net.NetworkInformation.Ping` shells out to a `ping` program the runtime
  image does not have; where such a socket is refused the pass is abandoned and
  every address goes on to the port sweep, since a scan that reached nobody would
  hide every machine rather than report none), the second sweeps the ports of the
  ones that answered, popular and plumbing ports first. A port that speaks no
  HTTP is reported, not dropped: `kind` says which is which.
  `LanEnricher`
  fetches a service's page title and favicon — it reads the page as bytes and
  decodes them itself (the declared charset when the runtime knows that name,
  UTF-8 otherwise), so a `Content-Type` that names a charset it does not know
  cannot cost a card its name; it decides whether what the page offered is a name
  at all — a status, a server's default-page text, or the address itself are not —
  and takes none of them, which leaves the card named by that address; it also says
  whether the endpoint answered HTTP at all, which is the only thing that separates
  a service from a socket.
  `LanService` owns the job: one scan at a time (a second start is a 409), stoppable
  mid-flight, its rows held in memory for the process and pushed over the hub as
  its counts move. An endpoint another card already opens is marked with the reason
  (`coveredByRuntime` / `existingShortcut` / `existingCard`), not hidden — matching is
  by the endpoint, never by a title. Only the rows a person selects write anything:
  one `LanCards` record per card in `appstate.json` plus that card's `Hidden`
  setting. Endpoints: `GET`/`POST /api/lan/scan`,
  `POST /api/lan/scan/cancel`, `POST /api/lan/scan/add`, `POST /api/lan/rescan?app=`.
- **Features/Self** - `POST /api/self/restart` and `POST /api/self/stop`
  restart or stop the dashboard's own app: its container in docker mode
  (located by `OwnContainer` among the running containers), its pod in
  kubernetes mode (located by hostname among the cluster's pods, resolved
  through the owner chain to the workload). No page calls them: the dashboard's
  own card is in neither app list, so no card verb can answer for it, and these
  two resolve its key themselves. They are what a client calls when a settings
  change needs the container itself.
- **Features/Logging** - `GET /api/logs` returns the dashboard's own
  container (or pod) logs.
- **`Features/ContainerLogs.cs`, `Features/LogTail.cs`** - what bounds a log read.
  Both runtimes bound a tail by *lines* (`tail=500`, `tailLines`) and a line has no
  size: a container that redraws one status line makes that one line of megabytes (#241).
  `ContainerLogs` reads the daemon's multiplexed frames into a rolling window of the newest
  bytes - `MultiplexedStream.ReadOutputAsync`, not `ReadOutputToEndAsync`, which buffers the
  whole log first; the kubernetes read passes the API's `limitBytes` for the same reason - and
  `LogTail.KeepLatest` keeps the newest bytes of one unit's output (cut at a character
  boundary, a partial leading escape run dropped with the bytes before it) and reports
  `Truncated`, which both log DTOs carry and the dialog states.
- **Features/Health** — `/health/live` (no checks) and `/health/ready`
  (pings the active runtime backend via a `RuntimeHealthCheck`). Both are
  `AllowAnonymous`, so a monitor can probe a dashboard that asks for a password.
- **Features/Auth**
  - `CredentialProvider` — reads the credential **once at boot** from the file
    the deployment mounted (`Auth:PasswordHashFile` → parsed and used exactly as
    written) and holds it for the process. One setting, one shape: the file is a
    verifier, never a password, so the per-attempt memory-hard cost is whatever
    the file's own parameters say it is. It also owns the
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
  hold the mode and the *paths* of the credential, never the credential: that
  file is meant to be committed, and a credential in it survives every clone.
  The validator also resolves the contradictions (an `Open` mode next to a
  credential, `DataPath` set in the file and in
  the environment at once) and the closed default (password mode with no
  credential is a boot failure). A key this build stopped reading is not an
  error: it is inert.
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
  `data-protection/` directory in the state directory, and at boot creates that
  directory and proves a key can be written into it — without it every restart
  would end every session, and a session could never outlive the process that
  issued it. The keys are stored by `KeyRingStore`, which writes each one inside
  the ring's own directory (a temporary file and a rename, so a key's name is never
  seen half-written): data protection's own repository stages every key through the
  system temporary directory, so on a read-only root it would store nothing in the
  ring and report that only in the log;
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

## Names and card keys (the domain model)

Everything that refers to a card — the api routes, the SignalR messages, the
settings, the state file and the ui — uses the same names. Those names come from
the backend, so it is worth being exact about which of them a restart keeps.

**Docker.** A *stack* is the compose project: the `com.docker.compose.project`
label the daemon stores, which is the directory name of the compose file unless a
`name:` in that file or `-p` on the command line says otherwise. A *service* is
what you wrote under `services:` in `compose.yaml`; its name comes from the
`com.docker.compose.service` label. One container per service is one card
(`Docker:<project>:<service>`); a stack with no service label on its containers,
or whose containers have no name, is a single card (`Docker:<project>`). A
*container's own name* is not a card identity — that is what
`Docker:Container:<name>` is for, and the dashboard uses it only when no stack or
service name is available.

| Name | Changes when… |
|---|---|
| stack (project) name | you rename the compose file's directory, add or change a `name:`, or deploy with a different `-p` |
| service name | you edit `compose.yaml` |
| container name | the service is scaled (`-2`, `-3`…) or you set a `container_name:` |
| container id | **every** recreate — `docker compose up -d`, `docker pull`, a restart. It is never part of a key |
| image name | you update the image — and two services can share one image, so it identifies nothing on its own |

So the pair that survives is (project, service): it is what your compose file
says, and it is what the card is keyed by.

**Kubernetes.** A card is a *workload*: the namespace and the kind and name of
the controller the pod belongs to (`Kubernetes:<namespace>:<Kind>:<name>`) — the
deployment you wrote, not a pod the ReplicaSet created. The kinds the dashboard
recognises are `Deployment`, `StatefulSet`, `DaemonSet`, `Job`, `CronJob` and a
bare `Pod`; anything else is reported by its actual kind, or falls back to the
pod itself, because a pod is not a typo for some owner you forgot to look up.

| Name | Changes when… |
|---|---|
| namespace | you move the workload |
| kind | you change what you deploy — a Deployment and a StatefulSet are different cards |
| workload name | you edit the manifest |
| pod name | **almost always**: a Deployment's pods are `<name>-<random>` and a new ReplicaSet brings new ones. A StatefulSet's are `<name>-0`, `-1`… and do come back with the same names |
| pod uid | every recreate, like a container id. Never part of a key |

That difference is why the state file exists: a standalone pod's card can be
gone while you are looking away, so its spec is snapshotted when it is first
seen and used to recreate it, and a scaled workload's replica count is remembered
before a stop so the next start can restore it.

**A shortcut and a discovered service.** A shortcut is a link you typed, so its
name is the only thing it has: `Shortcut:<name>` — which is why renaming a
shortcut changes its key and its settings. A service a LAN scan reached is
identified by the endpoint it answers on — `Lan:<host>:<port>` — because two
services on one machine are two services, and no name it publishes is stable
enough to key on.

**Why the prefix and the separator.** A bare name is not unique: `ui` may be a
compose service, a namespace in a cluster, and something you typed yourself. A key
says which of those it is, so the same word can appear three times without one
setting landing on the wrong card. `:` is the separator because no part of a
Docker or Kubernetes name contains it, and a shortcut name may: an entry whose key
holds a separator is stored as a list item carrying a `Key` value, never as a
property named by the key.

**What this is not for.** These names are the dashboard's, not yours to keep —
they are read from the backend, they are what the settings and state files store,
and they are what the API and the hub speak. `AppDto` separates what a name was
used for: `Key` (the identity, the only unique one), `Name` (what the runtime or
you call it) and `DisplayName` (what the card is titled).

## App icons

`AppCatalog` resolves each app's icon in this order (first match wins); when
nothing matches, the UI's `AppIcon` renders the app's initials on a colored
background.

1. **The `Icon` of the card's `DockerUI:Apps` entry** (the entry whose `Key` is the card's
   key) in appsettings.json, or set via **Edit** in the UI: that card gets this icon,
   whatever runs in it. Any URL or data URI. That member is tri-state, and the three
   answers are different settings: a path is that icon, an **empty** value is the
   operator's own "no icon" (it suppresses the inference below), and **no member at
   all** is no decision — which is what the picker's **Auto** restores, and what lets
   2–5 decide again tomorrow when the stack's images change.
2. **The `dockerui.icon` container label** — the same per-stack override, but
   declared on a container in the stack's own `docker-compose.yml`, so it
   travels with the stack. First non-empty label across the stack's
   containers wins; any URL or data URI.
3. **`DockerUI:Icons`** — image → icon mappings in appsettings.json. A rule
   that applies to any app running a matching *image*, whatever the stack is
   named. Images are matched normalized (tags and digests stripped), falling
   back to the last path segment.
4. **The card name against the icon catalog** — the name the card shows (its own, not
   the stack's: a split-out part and a shortcut are matched by what they are called) is
   matched against the catalog app ids, which are the icon file names in
   `ui/public/icons/`, exactly first
   (`wavelog` → `wavelog.svg`), then fuzzily (see `Icons/AppIconCatalog`
   for the scoring rules).
5. **The built-in image catalog** — the Umbrel-synced `app-icons.json`
   embedded in the assembly: container image → icon file served at
   `/icons/`. Same image matching as 3.
6. **Initials fallback** — no icon from any source; the background hue is
   `AppCatalog.IconHue(source, key)`: a hash of the card's source and card key,
   so the same card always gets the same color without storing anything (see
   [Configuration](Configuration.md#a-cards-color)). The one hue that may be
   stored is a `Color` member on the card's `DockerUI:Apps` entry, and only a
   person puts it there — by hand or in a card's dialog, whose **Auto** removes
   it again instead of writing the derived number. That is the whole difference
   between a decided color and a derived one, and why a card nobody touched
   still reproduces its color in a fresh process with an empty settings file.
   `AppUserSettings.MaxIconHue` is the single bound: the settings validator
   refuses a hand-written hue outside it at boot, and the verb that saves one
   refuses it in a request.

Rules 2, 3 and 5 can match more than one of a stack's containers, so the order
they are walked in is part of the contract: `AppCatalog.BuildApp` walks the
stack's containers in **service-name order** — the order the card lists its
services in — never in the order the daemon happens to answer a container list,
which changes when compose recreates a stack (it creates containers in
parallel). A stack that keeps its services keeps its icon; the icon picker's
**Auto** suggestion walks the same order, so it offers the icon the card shows.

1–2 (and 3, which the user also configures) are explicit choices, so they
beat the inference in 4–5: a wrong guess is just an odd icon, but overriding
a deliberate choice would not be. Within the automatic sources, the user's
own image mappings (3) win over the auto-generated catalog (5), and a
stack name the user chose (4) is a stronger signal than which container
image happens to be recognized first (5).

## ui/

- `src/app` - shell: providers (React Query, error boundary, notifications)
  and a single-route router (`/` → `AppsPage`). The document title is the product
  name, written once in `index.html`; nothing in the app changes it.
- `src/features/apps`
  - `types.ts` — the `App` shape as the API sends it: `key` (the card's
    identity), `name` (what the runtime or the user calls it) and
    `displayName` (the title shown). Only `key` is used to look a card up.
  - `card-key.ts` — `duplicateTitleKeys(apps)` (which titles appear on more
    than one card) and `describeCardKey(key)` (the readable form printed as that
    card's subtitle). Nothing is hidden when two cards share a title; they are
    labelled instead.
  - `log-lines.ts` - the lines of a logs dialog as its search filters them. It
    parses the `=== <unit> ===` heading the API writes between the units of a
    multi-unit card (a single-container card's lines carry no heading), so a search
    keeps every line containing the term *and the heading of the unit it came
    from* - the container an answer belongs to is part of the answer. The term is
    never sent to the API: a search filters the text the read already returned, so
    typing costs nothing and the read stays what it was. Its answer is text again
    (`sectionsToText`), which is what the terminal is given.
  - `api/` — thin typed wrappers, one module per endpoint (apps, actions,
    order, visibility, settings, shortcuts, LAN, logs, icons). A card is
    passed as `?app=<key>`; a shortcut record as `?name=<name>`.
  - `hooks/` — `use-apps` (query + start/stop/restart mutations, keyed by card
    key),
    `use-apps-hub` (SignalR connection that writes `appsUpdated` payloads
    straight into the React Query cache and invalidates after reconnects),
    `use-shortcuts`, `use-lan`, `use-logs`, `use-settings`.
  - `components/` — `apps-grid` (drag-and-drop ordering by card key, with a drop
    indicator), `app-card` (state badge, progress bar, per-card context
    menu, and the key subtitle when its title is duplicated), `app-icon`,
    `dashboard-menu` (the dashboard-level context menu),
    and the dialogs: `shortcut-dialog`, `edit-app-dialog`,
    `logs-dialog`, `hidden-apps-dialog`, `icon-picker-dialog`.
  - `components/log-terminal.tsx` — the log view: **xterm** (`@xterm/xterm`,
    `@xterm/addon-fit`) with the built-in DOM renderer, so the text stays in the DOM and
    the e2e suite can read it (no canvas/WebGL addon — those make a log untestable). The
    bytes of a log read go to it unmodified — `\r`, `ESC[2K` and all — because a terminal
    is what interprets them, which is how a container that redraws one status line shows
    one line instead of thousands of dead frames (#241). It is loaded by `import()` only
    while a dialog is open and disposed on close, so the dashboard's own bundle and the
    Lighthouse budget for the dashboard route are untouched; `addon-fit` follows the dialog
    through a ResizeObserver, the buffer's scrollback is bounded, and its colours come from
    the `index.css` tokens (HSL triplets, resolved to hex by the browser), so the log view
    wears the theme the page wears.
- `src/features/auth` - the session gate. `use-auth` is a zustand store with
  three states (`checking` / `signed-out` / `signed-in`): the session is checked
  on boot, the `api-client`'s 401 hook ends it on any refused request, and the
  login page re-enters it. What the gate decides is who owns the panel **below**
  the top bar - the app list, or the login page - not whether the page renders at
  all: a refresh while the check is open keeps the top bar on screen and leaves the
  panel in its own single loading state, because taking the bar away for the length
  of one round-trip was the reported blink (#260). `auth-api.ts` types the two auth
  endpoints (the status answer is mode + the credential's path and work factor,
  never the credential).
  `login-page.tsx` is the whole screen while `signed-out`, including
  `password-source-dialog.tsx` — where the password comes from, and why this
  dashboard cannot change it. `auth-status-dialog.tsx` is the same answer from
  the dashboard menu (**Authentication**). There is no password form anywhere:
  the credential is the deployment's file.
- `src/components/ui` - the shared UI kit: `app-menu` (context menu - its trigger zone
  is what its wrapper renders *in the DOM*, never what it nests in the component tree:
  a card's dialogs are children of the card's component, which sits inside the dashboard
  menu's wrapper, while the dialog's own DOM is portalled to `document.body`, and React
  bubbles a portal's events up the component tree - so `handleContextMenu` ignores a
  right-click whose target is outside `currentTarget`, or the dashboard's menu would open
  behind a card's logs),
  `button`, `confirm-dialog`, `dialog` (portal, focus trap, escape,
  backdrop, stacked dialogs), `notifications` (top-right toasts + persistent
  spinner notifications), `spinner`.
- `src/lib` — `api-client` (axios instance with a `response.data`-unwrapping
  interceptor; errors raise a toast and reject), `react-query`, `theme`
  (theme list + `localStorage` persistence), `url` (URL normalization).
- Styling: Tailwind CSS v4, configured in CSS — `index.css` imports the framework and
  declares the theme (`@theme` for the `xs` breakpoint, the radius scale and the two
  animations, `@theme inline` for the shadcn-style tokens)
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
`Kubernetes:KubeConfigPath`, and `Auth:Mode` / `Auth:PasswordHashFile`).
The image holds no password of its own — the packaged settings are
`Auth:Mode: "Open"` — and the credential that closes it is a separate file
mounted read-only, so the settings file stays committable (see
[Authentication](Configuration#authentication)). The two files the dashboard
does write for sessions (`auth.key`, `data-protection/`) live in its state
directory; losing them ends sessions and nothing else.
