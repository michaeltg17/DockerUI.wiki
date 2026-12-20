# Configuration

Everything lives in `appsettings.json`, under the `DockerUI` section:

| Key | Default | Description |
| --- | --- | --- |
| `DockerUI:Backend` | `docker` | The runtime backend: `docker` (the daemon socket) or `kubernetes` (a cluster API, see [Kubernetes](Kubernetes)) |
| `DockerUI:DockerSocketPath` | `/var/run/docker.sock` | Path to the Docker socket (or a Windows named pipe such as `\\.\pipe\docker_engine`); required in docker mode |
| `DockerUI:PollIntervalSeconds` | `5` | How often the daemon (or cluster) is polled for state changes |
| `DockerUI:Kubernetes` | *(none)* | Kubernetes backend settings — `Namespace` (the namespace to watch; all except the system ones when unset) and `KubeConfigPath` (a kubeconfig file for out-of-cluster use) — used only when `Backend` is `kubernetes` |
| `DockerUI:Name` | `Docker UI` | Dashboard name shown as the page title; also editable from the UI (**Rename**) |
| `DockerUI:BaseUrl` | *(none)* | Base URL (scheme + host) used for the auto-detected app web URLs. When omitted, the host the dashboard is being browsed from is used |
| `DockerUI:Icons` | *(none)* | Image-to-icon mappings that extend or override the built-in catalog (see [App icons](#app-icons)) |
| `DockerUI:Apps` | *(none)* | Per-app overrides, keyed by stack name: `Name`, `Url`, `Icon`, `Hidden`, `Color` (an optional icon-hue override, 0-359 — the app never writes this key, see [App icons](#app-icons)) |
| `DockerUI:Shortcuts` | *(none)* | User-defined shortcut cards: `Name`, `Url`, `Icon`, `Hidden`, `Source`, `DisplayName` (managed from the UI) |
| `DockerUI:Order` | *(none)* | Apps listed here come first, in this order; everything else follows alphabetically (persisted by drag-and-drop) |
| `DockerUI:AppSplits` | *(none)* | Services split out of compose stacks, keyed by stack name (see [Split & join](#split--join)) |
| `DockerUI:Lan` | *(none)* | On-demand LAN service discovery settings (see [LAN discovery](#lan-discovery)) |

The container ships with working defaults (`/var/run/docker.sock`, 5 s
poll). To customize, copy `appsettings.example.json` to `appsettings.json`
next to `docker-compose.yml`, edit it, and uncomment the `appsettings.json`
volume mount in `docker-compose.yml`:

```json
{
  "AllowedHosts": "*",
  "DockerUI": {
    "Backend": "docker",
    "DockerSocketPath": "/var/run/docker.sock",
    "PollIntervalSeconds": 5,
    "Name": "Home Server",
    "BaseUrl": "http://192.168.1.46:5000",
    "Icons": [
      { "Image": "myregistry/whatever", "Icon": "jellyfin.png" }
    ],
    "Apps": {
      "my-stack": { "Name": "My Stack", "Url": "http://192.168.1.46:3000", "Icon": "custom.png" }
    },
    "Shortcuts": [
      { "Name": "Home Assistant", "Url": "http://192.168.1.46:8123", "Icon": "home-assistant.svg" },
      { "Name": "Start OBS stream", "Url": "obs://startstream", "Icon": "obs.svg" }
    ],
    "Order": ["my-stack"],
    "Lan": {
      "Subnet": "192.168.1.0/24",
      "Ports": [80, 443, 8123, 8080],
      "ProbeTimeoutMs": 400,
      "Mdns": true,
      "Excludes": ["192.168.1.1/32"]
    }
  }
}
```

In docker mode, `DockerSocketPath` is required; in kubernetes mode the
socket is ignored and the cluster is reached through the service account
or a kubeconfig. Either way `PollIntervalSeconds ≥ 1` is required, and
every other key is optional. A mounted `appsettings.json` **replaces** the
packaged one, so keep the socket path in it (docker mode).

The dashboard also **writes** this file: app display names, icons, URLs,
hidden state, shortcuts, the custom order, the dashboard name, and service
splits are persisted here. In kubernetes mode it additionally persists the
spec snapshot of each standalone pod (so a stopped pod can be recreated) and
the pre-stop replica count of each scaled workload (restored on start). Each
write is immediately reloaded, so no restart is needed. Icon hues are *not*
written: a card's default hue is derived from its identity (see
[App icons](#app-icons)), so the file stays free of them.

The container runs as a non-root user (`dockerui`, uid 1000). The uid
matches the standard first-user uid on Linux hosts, so an
`appsettings.json` created by your normal user is owned correctly out of
the box; if your host user has a different uid, run
`chown 1000:1000 appsettings.json`, otherwise settings saves will fail.

## Hot reload

`PollIntervalSeconds`, `Name`, `BaseUrl`, `Icons`, `Apps`, `Shortcuts`,
`Order`, `AppSplits`, `Lan` and `Kubernetes:Namespace` are picked up live —
the dashboard detects settings-file changes on every poll and applies them
from the next cycle; changing `Backend`, `DockerSocketPath` or
`Kubernetes:KubeConfigPath` requires a restart (the clients are built at
boot). Standard .NET config precedence still applies — `DockerUI__*`
environment variables override the file (e.g.
`DockerUI__PollIntervalSeconds=10`).

## App web URLs

Each card links to the app's web UI when one can be determined:

1. **`DockerUI:Apps.<name>.Url`** in appsettings.json (or set via **Edit** in
   the UI), if configured.
2. **Auto-detected**: when one of the stack's running containers publishes a
   TCP port, the link uses the first published port from the common web
   ports (80, 8080, 3000, 8000, 5000, 8888, 9000, 9090, 5173, 4200, 443,
   8443) or the smallest one otherwise. The **host** is the one the
   dashboard itself is served under (the host of the most recent client
   request, or `DockerUI:BaseUrl`), so the link works for whoever is
   browsing — port 80 becomes `http://host`, 443/8443 become `https://…`.
3. **No link**: when nothing is published, the card is not clickable.

## Split & join

A compose stack's services can be split out into their own cards: right-click
the stack card, pick **Split**, then the service. The service becomes its own
card named `stack-service` (e.g. `my-stack-nginx`) that acts on its own
containers (start/stop, logs), while the stack card keeps the remaining
services. Right-click a part card and pick **Join** to merge it back.
Splitting the last remaining service hides the stack card; joining brings it
back.

Splits are persisted under `DockerUI:AppSplits`, keyed by stack name, and
cleared as services are joined back:

```json
"AppSplits": {
  "my-stack": ["nginx"]
}
```

A listed service that no longer exists in the stack (removed from the compose
file) is ignored until it is joined.

## App icons

Icons are resolved in this order (first match wins):

1. **`DockerUI:Apps.<name>.Icon`** in appsettings.json (or set via **Edit**
   in the UI).
2. **The `dockerui.icon` label** on any container of the stack — any URL or
   data URI:

   ```yaml
   services:
     my-service:
       image: ...
       labels:
         dockerui.icon: "https://example.com/icon.png"
   ```

3. **`DockerUI:Icons` mappings** from appsettings.json: each container's
   image (e.g. `linuxserver/jellyfin:10.9`) is matched against a
   user-provided image → icon mapping.
4. **The stack name against the icon catalog**: the stack's name is matched
   against the icon file names in `ui/public/icons/` — exactly first
   (`wavelog` → `wavelog.svg`), then fuzzily, so names that are not exact
   still resolve: boundary prefix or suffix (`my-wavelog` → `wavelog.svg`,
   `adguard` → `adguard-home.svg`), reordered words, and small typos
   (similarity of 0.8 or higher).
5. **The built-in icon catalog**: each container's image (e.g.
   `linuxserver/jellyfin:10.9`) is matched against a mapping of images to
   icons that is synced from the
   [Umbrel app store](https://github.com/getumbrel/umbrel-apps-gallery)
   (`ui/public/icons/`, served at `/icons/`).
6. **The initials fallback**: the app's initials on a colored background.
   The hue is derived from the card's identity (its source — `docker`,
   `kubernetes`, `shortcut` or `lan` — plus its name), so the same card
   always gets the same color and nothing is stored to keep it stable:
   editing or renaming the app keeps its color, and so does deleting the
   stack and deploying it again, or starting the dashboard with an empty
   settings file. A read-only settings file changes nothing either.

To pin one of these hues, set `Color` (a hue, 0-359) on the app's
`DockerUI:Apps` entry — the dashboard never writes that key itself. The
`Apps` section is keyed by stack name, so this override covers docker and
kubernetes cards; shortcut and LAN cards always use the derived hue.

To remap images to different icons, add entries to `DockerUI:Icons` in
appsettings.json:

```json
"Icons": [
  { "Image": "myregistry/whatever", "Icon": "jellyfin.png" },
  { "Image": "postgres", "Icon": "pi-hole.png" }
]
```

`Image` is matched against the normalized image name (tags and digests are
ignored), falling back to the last path segment; `Icon` must be a file that
exists in `ui/public/icons/`. To refresh the catalog after new apps land in
the Umbrel store, run `npm --prefix ui run icons:sync` and commit the
generated files.

## LAN discovery

The dashboard can discover web services on your LAN on demand: pick **Scan
LAN** from the dashboard menu and it probes the subnet for open ports, adds
each found service as a card (a shortcut tagged `lan`), and enriches the card
with the service's page title and favicon. Scanned cards persist like any
other shortcut, so they survive a reload; each also offers a **Rescan**
action to re-fetch its title and favicon.

Discovery is configured under `DockerUI:Lan`:

| Key | Default | Description |
| --- | --- | --- |
| `DockerUI:Lan:Subnet` | *(auto)* | CIDR to probe (e.g. `192.168.1.0/24`); when omitted, the dashboard's own interface subnet is used |
| `DockerUI:Lan:Ports` | common web ports (80, 443, 3000, 5000, 8000, 8080, 8123, 8443, 8888, 9000, 9090, 5173, 4200, 32400, 8096, 1337) | TCP ports to probe on each host; the first open port wins |
| `DockerUI:Lan:ProbeTimeoutMs` | `400` | Per-probe connect timeout in milliseconds |
| `DockerUI:Lan:Mdns` | `true` | Also browse for mDNS-advertised `_http._tcp` / `_https._tcp` services |
| `DockerUI:Lan:Excludes` | *(none)* | CIDRs to skip (e.g. `192.168.1.1/32` for the router) |

The dashboard's own addresses are always skipped, and a subnet larger than
`/8` is not scanned.
