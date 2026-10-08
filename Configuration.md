# Configuration

Everything lives in `appsettings.json`, under the `DockerUI` section:

| Key | Default | Description |
| --- | --- | --- |
| `DockerUI:DockerSocketPath` | `/var/run/docker.sock` | Path to the Docker socket (or a Windows named pipe such as `\\.\pipe\docker_engine`) |
| `DockerUI:PollIntervalSeconds` | `5` | How often the daemon is polled for state changes |
| `DockerUI:BaseUrl` | *(none)* | Base URL (scheme + host) used for the auto-detected app web URLs. When omitted, the host the dashboard is being browsed from is used |
| `DockerUI:Icons` | *(none)* | Image-to-icon mappings that extend or override the built-in catalog (see [App icons](#app-icons)) |
| `DockerUI:Apps` | *(none)* | Per-app overrides, keyed by stack name: `Url`, `Icon`, `Hidden` |
| `DockerUI:Order` | *(none)* | Apps listed here come first, in this order; everything else follows alphabetically |
| `DockerUI:Lan` | *(none)* | On-demand LAN service discovery settings (see [LAN discovery](#lan-discovery)) |

The container ships with working defaults (`/var/run/docker.sock`, 5 s
poll). To customize, copy `appsettings.example.json` to `appsettings.json`
next to `docker-compose.yml`, edit it, and uncomment the `appsettings.json`
volume mount in `docker-compose.yml`:

```json
{
  "AllowedHosts": "*",
  "DockerUI": {
    "DockerSocketPath": "/var/run/docker.sock",
    "PollIntervalSeconds": 5,
    "BaseUrl": "http://192.168.1.46:5000",
    "Icons": [
      { "Image": "myregistry/whatever", "Icon": "jellyfin.png" }
    ],
    "Apps": {
      "my-stack": { "Url": "http://192.168.1.46:3000", "Icon": "custom.png" },
      "DockerUI": { "Hidden": true }
    },
    "Order": ["my-stack"]
  }
}
```

Only `DockerSocketPath` is required (plus `PollIntervalSeconds ≥ 1`); every
other key is optional. A mounted `appsettings.json` **replaces** the packaged
one, so keep the socket path in it.

## Hot reload

`PollIntervalSeconds`, `BaseUrl`, `Icons`, `Apps` and `Order` are picked up
live — the dashboard detects settings-file changes on every poll and applies
them from the next cycle; changing `DockerSocketPath` requires a container
restart. Standard .NET config precedence still applies — `DockerUI__*`
environment variables override the file (e.g.
`DockerUI__PollIntervalSeconds=10`).

## App web URLs

Each card links to the app's web UI when one can be determined:

1. **`DockerUI:Apps.<name>.Url`** in appsettings.json, if configured.
2. **Auto-detected**: when one of the stack's running containers publishes a
   TCP port, the link uses the first published port from the common web
   ports (80, 8080, 3000, 8000, 5000, 8888, 9000, 9090, 5173, 4200, 443,
   8443) or the smallest one otherwise. The **host** is the one the
   dashboard itself is served under (the host of the current request, or
   `DockerUI:BaseUrl`), so the link works for whoever is browsing — port 80
   becomes `http://host`, 443/8443 become `https://…`.
3. **No link**: when nothing is published, the card is not clickable.

## App icons

Icons are resolved in this order (first match wins):

1. **`DockerUI:Apps.<name>.Icon`** in appsettings.json (see above).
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
the Umbrel store, run `yarn --cwd ui icons:sync` and commit the generated
files.

## LAN discovery

The dashboard can discover web services on your LAN on demand: pick **Scan
LAN** from the dashboard menu and it probes the subnet for open ports, adds
each found service as a card (a shortcut tagged `lan`), and enriches the card
with the service's page title and favicon. Scanned cards persist like any
other shortcut, so they survive a reload; each also offers a **Rescan** action
to re-fetch its title and favicon.

Discovery is configured under `DockerUI:Lan`:

| Key | Default | Description |
| --- | --- | --- |
| `DockerUI:Lan:Subnet` | *(auto)* | CIDR to probe (e.g. `192.168.1.0/24`); when omitted, the dashboard's own interface subnet is used |
| `DockerUI:Lan:Ports` | common web ports | TCP ports to probe on each host; the first open port wins |
| `DockerUI:Lan:ProbeTimeoutMs` | `400` | Per-probe connect timeout in milliseconds |
| `DockerUI:Lan:Mdns` | `true` | Also browse for mDNS-advertised `_http._tcp` / `_https._tcp` services |
| `DockerUI:Lan:Excludes` | *(none)* | CIDRs to skip (e.g. `192.168.1.1/32` for the router) |

The dashboard's own addresses are always skipped, and a subnet larger than
`/8` is not scanned.
