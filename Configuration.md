# Configuration

Everything lives in `appsettings.json`, under the `DockerUI` section:

| Key | Default | Description |
| --- | --- | --- |
| `DockerUI:Backend` | `docker` | The runtime backend: `docker` (the daemon socket) or `kubernetes` (a cluster API, see [Kubernetes](Kubernetes)) |
| `DockerUI:DockerSocketPath` | `/var/run/docker.sock` | Path to the Docker socket (or a Windows named pipe such as `\\.\pipe\docker_engine`); required in docker mode |
| `DockerUI:PollIntervalSeconds` | `5` | How often the daemon (or cluster) is polled for state changes |
| `DockerUI:Kubernetes` | *(none)* | Kubernetes backend settings - `Namespace` (the namespace to watch; all except the system ones when unset) and `KubeConfigPath` (a kubeconfig file for out-of-cluster use) - used only when `Backend` is `kubernetes` |
| `DockerUI:BaseUrl` | *(none)* | Base URL (scheme + host) used for the auto-detected app web URLs. When omitted, the host the dashboard is being browsed from is used |
| `DockerUI:Icons` | *(none)* | Image-to-icon mappings that extend or override the built-in catalog (see [App icons](#app-icons)) |
| `DockerUI:Apps` | *(none)* | Per-card overrides for any card — a **list** whose entries each name the card by its **card key** in a `Key` member (see [Card keys](#card-keys)), plus `Name`, `Url`, `Icon`, `Hidden`, `Color` (the icon hue you chose for that card, 0-359 — set in the card's dialog or by hand; a hue the dashboard derives for itself is never written there, see [A card's color](#a-cards-color)). A shortcut or a discovered service is hidden and named here like a container is |
| `DockerUI:Shortcuts` | *(none)* | The shortcut cards **you** made — a **list** of `Name`, `Url`, `Icon` entries (managed from the UI). Hiding or renaming one is a per-card setting like any other card's (`DockerUI:Apps`, keyed `Shortcut:<name>`); what a LAN scan discovered is not here, it is observed state (see [LAN discovery](#lan-discovery)) |
| `DockerUI:Order` | *(none)* | Card keys listed here come first, in this order; everything else follows alphabetically (persisted by drag-and-drop) |
| `DockerUI:AppSplits` | *(none)* | Services split out of compose stacks — a list naming each stack by its card key: `{ "Key": "Docker:<project>", "Services": [<service names>] }` (see [Split & join](#split--join)) |
| `DockerUI:Lan` | *(none)* | On-demand LAN service discovery settings (see [LAN discovery](#lan-discovery)) |
| `DockerUI:Auth` | *(none — the packaged settings use `Mode: "Open"`)* | Whether the dashboard asks for a password, and where the credential comes from — never the credential itself (see [Authentication](#authentication)) |
| `DockerUI:Auth:Mode` | `Password` | `Password`: a sign-in is required and the boot needs a credential; `Open`: no sign-in, and no credential may be named. A section that is missing or half-written is therefore **not** an open door — the image ships `"Mode": "Open"` explicitly |
| `DockerUI:Auth:PasswordHashFile` | *(none)* | The credential: a file the deployment supplies, holding the password's Argon2id hash (a PHC string). Read at boot, never written, mount it read-only. The image writes one for you — see [Authentication](#authentication) |
| `DockerUI:Auth:SessionLifetimeDays` | `7` | How long a signed-in browser stays signed in (1-365, sliding) |
| `DockerUI:Auth:MaxLoginAttemptsPerWindow` | `20` | Sign-in attempts one client may make per window before the login route answers 429 |
| `DockerUI:Auth:LoginRateLimitWindowMinutes` | `5` | The window those attempts are counted in |
| `DockerUI:DataPath` | *(the application's own directory)* | The directory the dashboard writes its own files to — the session key ring, the credential-fingerprint key, the scratch a settings save uses (see [Files the dashboard writes](#files-the-dashboard-writes)). The settings file itself does not move. The settings file's key or `DockerUI__DataPath`, never both |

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
    "Apps": [
      { "Key": "Docker:my-stack", "Name": "My Stack", "Url": "http://192.168.1.46:3000", "Icon": "custom.png" }
    ],
    "Shortcuts": [
      { "Name": "Home Assistant", "Url": "http://192.168.1.46:8123", "Icon": "home-assistant.svg" },
      { "Name": "Start OBS stream", "Url": "obs://startstream", "Icon": "obs.svg" }
    ],
    "Order": ["Docker:my-stack"],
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

The dashboard also **writes** this file: card display names, icons, URLs,
hidden state, shortcuts, the custom order, and service
splits are persisted here — each card as an entry naming itself by its card key
(see [Card keys](#card-keys)). What it *observed* is not: the spec snapshot of
each standalone pod (so a stopped pod can be recreated), the pre-stop replica
count of each scaled workload, the list of cards it has already seen (which is
what makes a later one look **New**), and what a LAN scan found at each endpoint
all go in `appstate.json`, in the state directory (see
[Files the dashboard writes](#files-the-dashboard-writes)).
The line is deliberate: this file is the one you keep in git and read, so what
lands in it is what you chose. Each write is immediately reloaded, so no restart
is needed. A card's color is written there only when **you** chose one: the hue a
card derives for itself never lands in the file, so an untouched grid stays free
of it (see [A card's color](#a-cards-color)). The
dashboard's **password** is the one thing this file may never hold, in either
direction: the settings only say whether a sign-in is needed and which file holds
the credential, and that file is mounted in read-only and never rewritten (see
[Authentication](#authentication)).

| What | Where | Why there |
| --- | --- | --- |
| your choices — the order, hidden cards, names, icons and urls, splits, your shortcuts, the auth mode and which file holds the credential, the state path | `appsettings.json`, wherever you mounted it | it is yours: git-tracked, hand-editable, and a `git diff` of it is a change you made on purpose |
| what the dashboard observed — the cards it has seen (the baseline behind **New**), a pod's spec snapshot, a workload's pre-stop replica count, what each LAN endpoint served | `appstate.json`, in the state directory | it is the program's, not yours: deleting it costs observations and nothing else |
| the credential — the password's Argon2id hash | the read-only file `Auth:PasswordHashFile` names | a secret, so it stays out of the file you commit; the app never writes it, and it never holds the password itself |
| what the app regenerates — `auth.key`, the session key ring, the settings-save scratch | the state directory (`DockerUI:DataPath`) | machine-local and replaceable; keeping the key ring is what survives a restart |

The container runs as a non-root user (`dockerui`, uid 1000). The uid
matches the standard first-user uid on Linux hosts, so an
`appsettings.json` created by your normal user is owned correctly out of
the box; if your host user has a different uid, run
`chown 1000:1000 appsettings.json`, otherwise settings saves will fail.

## Card keys

Every card — a compose stack, a container, a Kubernetes workload, a shortcut, a
discovered LAN service — has a **card key**: its source, then what makes it
unique inside that source.

| Key | Card |
| --- | --- |
| `Docker:<project>` | a compose stack |
| `Docker:<project>:<service>` | one service split out of that stack |
| `Docker:Container:<container>` | a container with no compose project |
| `Kubernetes:<namespace>:<kind>:<name>` | a workload or standalone pod |
| `Shortcut:<name>` | a shortcut you added |
| `Lan:<host>:<port>` | a discovered service, keyed by the endpoint it opens |

A key is what the settings, the API and the browser all address a card by. The
name a card shows is a separate thing and is never used to look anything up,
because a name is not unique: a shortcut can be called the same thing as a stack,
the same workload name can exist in two namespaces, and two projects can have a
service with the same name. When two cards do share a title, the grid prints each
one's key under the title so it is still obvious which is which.

### Keys are values, never property names

A card key contains a `:` — and `:` is the separator .NET's configuration system
uses to walk this file, which is the same file read through it. A key written as a
JSON **property name** is therefore cut in two on the way in (`"Docker:my-stack"`
arrives as an entry called `Docker` containing `my-stack`), so it could not be read
back as a card even in principle. The two per-card sections are accordingly
**lists**, and every entry names its card in a `Key` **value**:

```json
"Apps": [ { "Key": "Docker:my-stack", "Hidden": true } ],
"AppSplits": [ { "Key": "Docker:my-stack", "Services": [ "db" ] } ]
```

`Order`, and the state file's `KnownApps`, hold keys as plain values in a list, which
needs no such treatment: a value is never split. The per-card lists in either file (the
settings' `Apps` and `AppSplits`, the state's `Apps` and `LanCards`) all use the same
`Key` shape, so there is one rule to learn, not one per file.

An entry that is not a key — a bare `my-stack`, or a section written as a map
keyed by card name, which is what older versions wrote — fails the boot with a
message naming the section, the entries it found, and the grammar they should have
been written in. Nothing is silently ignored: quietly dropping an entry would lose
a hidden card, a pinned order or a color without a word. This build makes no
attempt to read the old name-keyed settings; re-create them (or let the UI set
them again).

## Authentication

There is one admin account and one password, and the dashboard never holds that
password. The settings choose *whether* a sign-in is required and *where* the
credential lives; the credential itself always arrives as a file the deployment
supplies.

**`Open`** — the dashboard is open to anyone who can reach it: no login page, no
credential. The packaged `appsettings.json` sets `"Mode": "Open"`, which is why
`docker compose up` needs no password. `Open` with a credential named next to it
is a settings error: two knobs that disagree are treated as the unfinished edit
they almost always are.

**`Password`** — a sign-in is required, *and* the boot demands a credential. A
password mode with no credential is a boot failure that names the key it wants, on
purpose: `Password` is also `Mode`'s default, so a missing or
half-written `Auth` section never turns into an open door.

There is one credential setting: `Auth:PasswordHashFile`. It names a file the
deployment supplies, holding the password's Argon2id hash (a PHC string) rather than
the password. It is read once at boot and the dashboard never writes it, so mounting
it read-only is the point.

```yaml
volumes:
  - ./dashboard-hash.txt:/run/secrets/dashboard-hash:ro
```

```json
"Auth": { "Mode": "Password", "PasswordHashFile": "/run/secrets/dashboard-hash" }
```

A verifier rather than a password is what makes the credential safe to put anywhere:
a gitops repo, a ConfigMap or a CI variable carries an inert value that reveals
nothing on its own, and the sign-in still costs the memory-hard work the file's own
parameters say. That is also the trade it makes: if your secret store held the
password, it now holds the hash instead, so the password is no longer something you
can read out of it. The image mints the hash for you ([Generating a
hash](#generating-a-hash)), and reading the password there keeps it out of your shell
history — which is where the plain-text file usually ended up anyway.

A settings file that still names the credential setting earlier builds offered
(`Auth:PasswordFile`) is not translated: that key is not read, so the boot fails as
if no credential were supplied, and the message names the key to write.

Nothing in the dashboard can change that credential: no in-app change-password flow,
and no credential in the settings file — that is the one file this wiki tells you to
commit to git, and a credential that survives every clone of your repo is not a
secret. The dashboard says what it decided at every boot:

```
Authentication: open, no password is asked for.
Authentication: a password is required, verified against the hash in '/run/secrets/dashboard-hash' (argon2id m=19456,t=2,p=1); changing it needs a restart.
```

### Generating a hash

The image can produce and check a hash instead of starting the dashboard. The
password is read from **stdin**, never from an argument, so it stays out of your
shell history and out of `docker inspect`:

```bash
printf '%s' 'the password' | docker run --rm -i ghcr.io/michaeltg17/docker-ui --hash-password > dashboard-hash.txt
printf '%s' 'the password' | docker run --rm -i ghcr.io/michaeltg17/docker-ui \
  --verify-password "$(cat dashboard-hash.txt)"; echo $?
```

`--hash-password` prints a PHC string with the default work factor:

```
$argon2id$v=19$m=19456,t=2,p=1$<salt>$<hash>
```

`--verify-password` exits `0` when the password matches, `1` when it does not
(script-testable), `2` when the command itself was incomplete.

`printf '%s'` above is the careful form, and it is not required: the trailing line
ending a shell or a pipe adds (`\n`, or `\r\n` from a Windows one) and a leading
byte-order mark are trimmed before the password is hashed or checked, so
`echo 'the password' | …` produces a verifier that the same password matches. Every
other character is part of the password, leading and trailing spaces included — so a
verifier that works when generated and fails when typed usually has an invisible
character on one side, and `--verify-password` is how you tell which.

The format is the standard one, not a Docker UI one: a hash from `argon2`,
`mkpasswd -m argon2`, libsodium or PHP's `password_hash` is read the same way.
What this build *accepts* is argon2id at PHC version 19, with a work factor at or
above `m=19456,t=2,p=1` and at most `m=1048576,t=1000,p=64`. Anything weaker, any
other algorithm (`argon2i`, `argon2d`) and the old `PBKDF2-SHA256` blob are refused at
boot, each with a message that says what is wrong and what to write instead — the
work factor is the defence, so a hash a laptop can brute-force in a minute is not a
credential.

### Rotating the password

Write a new hash into the file (the command above makes one) and restart the
container. Sign-ins made
with the old credential stop counting: every session carries a fingerprint of the
credential that issued it, so a rotated credential sends old browsers back to the
login page. Nothing else has to be cleaned up.

Sign-in attempts are rate limited per client — `Auth:MaxLoginAttemptsPerWindow`
per `Auth:LoginRateLimitWindowMinutes` (default 20 per 5 minutes). Past the limit
the login route answers 429 without spending another Argon2id verification on the
attempt; it refuses the right password too, because what it counts is attempts.

### Files the dashboard writes

Four things are created in the directory the dashboard keeps its state in — its own
directory unless `DockerUI:DataPath` names another one. None of them is published and
none of them is a credential:

- `auth.key` — the key credential fingerprints are computed with. Generated at
  first boot, mode `0600`, kept. A plain digest of a low-entropy password would be
  guessable offline; an HMAC under a key only this deployment has is not.
- `data-protection/` — the ASP.NET Core key ring that signs the session cookie.
  Keeping it is what leaves you signed in across a restart; deleting it ends every
  session. Every key is written *inside* this directory, never staged through the
  system's temporary directory: a `read_only` root with a perfectly writable state
  volume would otherwise create the ring, store nothing in it, and say so only in the
  log. A ring directory that cannot hold a key is a **boot error naming that
  directory**, which is a different message from an unwritable state directory —
  the mount to fix is the one inside it.
- `appstate.json` — what the dashboard **observed**, as opposed to what you chose: the
  cards it has seen (`KnownApps`, which is what makes a later one look **New**), per
  card what it measured about it - a kubernetes workload's replica count before its
  last stop, a standalone pod's spec snapshot - and one `LanCards` record for each
  discovered card, keyed by the endpoint you chose to make a card (its url, page
  title, favicon). Nothing prunes `KnownApps`, and that is on purpose: a card that was
  seen once stays in the baseline even when its stack has long been gone, because a
  trimmed baseline would badge a redeployed stack as **New** again - the baseline is
  allowed to be larger than the grid. What a LAN scan merely *reached* is not
  stored anywhere: that list lives in memory and ends with the process. Like the two
  above it is the
  program's own file: it is not meant to be edited or committed, deleting it costs the
  observations and nothing else (a scan is only ever one click away, and the first
  observation after that is a baseline rather than a change), and a file it cannot read
  is reported and treated as empty instead of refusing to start. Its per-card lists are
  the same shape as the settings file's — entries carrying a `Key` value, because a card
  key can never be a JSON property name.
- `appsettings.save.tmp` — the scratch a settings save writes its new content into
  before copying it onto `appsettings.json` in place. A rename cannot cross the bind
  mount the settings file usually is, and writing the scratch beside the settings
  file would need that mount's *directory* writable; the state directory is why a
  read-only settings mount stays a possible deployment. It is deleted afterwards.

`DockerUI:DataPath` is what decides where those live, and it is worth setting to a
path you mount — the image creates and owns `/var/lib/dockerui` for exactly that:

```json
"DataPath": "/var/lib/dockerui"
```

Unset, the state stays inside the container, so an update signs everyone out. A named
volume works at that path only because the image creates it first: a volume mounted
at a path the image never had comes up root-owned, and the dashboard runs as
`1000`. An unwritable state directory is a **boot error naming the path** — a
dashboard that quietly cannot write its state is a dashboard that signs everyone out
on every restart and nobody notices. It exits non-zero (`139`) rather than starting
degraded, so under a restart policy the symptom is a crash loop: `read_only: true`
without a writable `DataPath` is the usual way to hit it.

Set it in the settings file **or** as `DockerUI__DataPath`, never both: the setting
decides which mount the state lands in, and the mount is not visible in the file, so
the boot refuses the pair rather than picking a winner. It is read at boot only —
changing it means restarting the container. The settings file itself does not move
with it: it stays where you mounted it, because that mount is how you keep it under
version control.

The cookie itself is `dockerui.auth`: HttpOnly, `SameSite=Strict`, secure whenever
the request was https. `/health/live` and `/health/ready` never ask for a session,
so a monitor can probe a dashboard that is otherwise locked.

## A read-only root

`read_only: true` is a reasonable setting for a dashboard: it reads its image and its
configuration and needs nothing else from its filesystem. What it needs is three
writable paths, and the boot checks them in a fixed order, so the error you get is the
first thing the mount is missing, not necessarily the one you were thinking about:
**the state directory, then the settings file, then the session key ring.**

This is a configuration that works, measured end to end — the card grid loads, a
shortcut added through the UI lands in the file, and the ring holds its key:

```yaml
services:
  docker-ui:
    image: ghcr.io/michaeltg17/docker-ui
    read_only: true
    environment:
      DockerUI__DataPath: /var/lib/dockerui
    volumes:
      - ./appsettings.json:/app/appsettings.json      # read-write, owned by uid 1000
      - dockerui-state:/var/lib/dockerui              # the state directory
    group_add:
      - "0"                                           # the daemon socket's group
```

Two things are deliberately *not* in that recipe. There is no `tmpfs` at `/tmp`: the
dashboard writes nothing through the system's temporary directory, and a
`read_only` root needs no scratch space. And there is no `init:` or
`HEALTHCHECK` — the API is a single process, and the image already carries a health
check.

**1. The state directory is checked first,** before the settings file, because the
boot resolves it before it probes anything else. With a read-only root and no
`DockerUI:DataPath` the state directory *is* `/app`, which is why that configuration
refuses the state directory rather than the settings file: with the setting unset the
two are the same path.

```
System.InvalidOperationException: The state directory '/app' ('DockerUI:DataPath') is
not writable, and the session keys and the app state are written there: mount it
read-write for uid 1000, or remove the setting to keep the state next to the application.
 ---> System.IO.IOException: Read-only file system : '/app/.write-probe'
```

**2. The settings file** is refused when its bind is mounted `:ro`, or when the file
belongs to a user the container does not run as. It must be writable *as a file* —
a read-only settings *directory* is fine, because a settings save writes its scratch
into the state directory and rewrites the settings file in place, never by renaming a
sibling onto it.

```
System.InvalidOperationException: The settings file '/app/appsettings.json' is not
writable; mount it read-write so settings can be persisted.
 ---> System.IO.IOException: Read-only file system : '/app/appsettings.json'
```

**3. The key ring** is the one that used to be missed. It is a directory inside the
state directory, and pointing it there was not enough: data protection used to write
every key through `$TMPDIR` and copy it in, so a read-only root with a perfectly
writable state volume started, created `data-protection/`, stored nothing in it and
said so only in the log — `An error occurred while reading the key ring. … Read-only
file system : '/tmp/'`, and every session ended at the next restart. Every key is now
written inside the ring's own directory, so a ring that cannot hold a key is a startup
failure like the other two, and it names *the ring*, not the state directory beside it,
because the state directory is fine and the mount to fix is the one inside it:

```
System.InvalidOperationException: The session key ring directory
'/var/lib/dockerui/data-protection' is not writable: Read-only file system :
'/var/lib/dockerui/data-protection/.write-probe'. The keys that sign a session cookie
are stored in it, so the directory the dashboard is allowed to write to must be writable
for uid 1000.
```

You reach that one through a `subPath` mount, or by giving the state directory a
`data-protection/` that belongs to another user — a named volume whose contents were
created by a root process, for instance. Deleting the ring's directory is always safe:
it comes back with a fresh key and everyone signs in again.

**The two lines that are easy to leave out.** The settings bind is rewritten *in place*,
so on a Linux host the file itself must belong to uid 1000, not merely be mounted
read-write — the state volume needs nothing like that, because the image creates
`/var/lib/dockerui` and owns it, and a volume mounted at a path the image created keeps
that ownership. And `group_add` is not about read-only at all: the image grants no
supplementary groups, so a container that cannot reach the daemon socket answers 503
for `/api/apps` while everything else looks healthy. Pass the socket's group — `0` on
Docker Desktop, where the socket is `root:root`, and the `docker` group's gid on a host
that has one.

All three refusals exit `139` rather than starting degraded, which under a restart
policy looks like a crash loop. That is deliberate: a dashboard that quietly cannot
write its state signs everyone out on every restart, and a dashboard that quietly
cannot write its settings loses whatever you saved.

## Hot reload

`PollIntervalSeconds`, `Name`, `BaseUrl`, `Icons`, `Apps`, `Shortcuts`,
`Order`, `AppSplits`, `Lan` and `Kubernetes:Namespace` are picked up live -
the dashboard detects settings-file changes on every poll and applies them
from the next cycle; changing `Backend`, `DockerSocketPath` or
`Kubernetes:KubeConfigPath` requires a restart (the clients are built at
boot). `Auth:Mode` and `Auth:PasswordHashFile`
likewise require a restart - the credential is read once at boot, and a
restart is how a password is rotated - while
`Auth:SessionLifetimeDays`, `Auth:MaxLoginAttemptsPerWindow` and
`Auth:LoginRateLimitWindowMinutes` apply to the next sign-in without one.
Standard .NET config precedence still applies - `DockerUI__*`
environment variables override the file (e.g.
`DockerUI__PollIntervalSeconds=10`).

One caveat about *how the file is edited*, because it looks like the reload is
broken: a single-file bind mount (`- ./appsettings.json:/app/appsettings.json`)
stays attached to the inode it was given when the container started, and tools
that replace a file rather than write it - `git pull`, `git checkout`, an
atomic-saving editor, `sed -i` - leave a new inode behind. The container then
keeps serving the old content while your host path shows the new one. Recreate
the container to adopt such an edit (`docker compose up -d --force-recreate`).
The dashboard's own saves never hit this: they write a scratch file into the
state directory and copy over the settings file in place, so an edit made in the
UI is applied on the next poll with no restart. Compare the two copies when in
doubt: `md5sum appsettings.json` and `docker exec <container> md5sum /app/appsettings.json`.

## App web URLs

Each card links to the app's web UI when one can be determined:

1. **The `Url` of the card's `DockerUI:Apps` entry** (the entry whose `Key` is the card's key)
   in appsettings.json, or set via **Edit** in the UI, if configured. Leaving the URL
   field empty in **Edit** removes that member, so the card links to the port rule
   below again.
2. **Auto-detected**: when one of the stack's running containers publishes a
   TCP port, the link uses the first published port from the common web
   ports (80, 8080, 3000, 8000, 5000, 8888, 9000, 9090, 5173, 4200, 443,
   8443) or the smallest one otherwise. The **host** is the one the
   dashboard itself is served under (the host of the most recent client
   request, or `DockerUI:BaseUrl`), so the link works for whoever is
   browsing — port 80 becomes `http://host`, 443/8443 become `https://…`.
   The scheme follows the published port because that is what answers on it
   — a container published on 80 or a high port has no certificate
   anything verifies, and a guessed `https://` would be a link that does not
   open. A workload that does speak TLS says so through the card's own
   **Url** above, which is the override this default is written to yield to.
3. **No link**: when nothing is published, the card is not clickable.

## Split & join

A compose stack's services can be split out into their own cards: right-click
the stack card, pick **Split**, then the service. The service becomes its own
card titled with the service name (e.g. `nginx`) whose key is
`Docker:<stack>:<service>`, and it acts on its own containers (start/stop,
logs), while the stack card keeps the remaining services. Right-click a part
card and pick **Join** to merge it back.
Splitting the last remaining service hides the stack card; joining brings it
back.

Splits are persisted in `DockerUI:AppSplits`, one entry per stack naming it by its
card key and listing plain service names, and cleared as services are joined back:

```json
"AppSplits": [
  { "Key": "Docker:my-stack", "Services": [ "nginx" ] }
]
```

A listed service that the stack no longer has (removed from the compose file) is
dropped from the entry once the dashboard has built its cards twice with that
service absent — the first absence is only noticed, never acted on, so a stack that
is mid-recreate does not lose a split. An entry left with nothing in it goes, exactly
as joining its last part removes it. What is *not* touched is the entry of a stack
that is not deployed at all: that entry is not wrong, it says how the stack is laid
out when it comes back, which is the same answer the file gives that stack's colour,
name or hidden state. Nothing about the running cards changes either way — the stale
name was already ignored — and a live service in the same entry keeps its entry and
its card.

## App icons

Icons are resolved in this order (first match wins):

1. **The `Icon` of the card's `DockerUI:Apps` entry** (the entry whose `Key` is the
   card's key) in appsettings.json, or set via **Edit** in the UI. That member has
   three states, and they are three settings: a path is that icon; an empty value
   (`"Icon": ""`) is your own "no icon", which hides what the rules below would
   resolve; and no `Icon` member at all is no decision, so the rules below decide —
   which is what **Auto** in the icon picker puts you back to.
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
4. **The card name against the icon catalog**: the card's name is matched
   against the icon file names in `ui/public/icons/` — exactly first
   (`wavelog` → `wavelog.svg`), then fuzzily, so names that are not exact
   still resolve: boundary prefix or suffix (`my-wavelog` → `wavelog.svg`,
   `adguard` → `adguard-home.svg`), reordered words, and small typos
   (similarity of 0.8 or higher). A card that is not a whole stack —
   a service split into its own card, or a shortcut you typed — is matched by
   its own name.
5. **The built-in icon catalog**: each container's image (e.g.
   `linuxserver/jellyfin:10.9`) is matched against a mapping of images to
   icons that is synced from the
   [Umbrel app store](https://github.com/getumbrel/umbrel-apps-gallery)
   (`ui/public/icons/`, served at `/icons/`).

   When more than one container of a stack matches — a stack running `nginx`
   and `redis`, both in the catalog — the winner is the image of the
   alphabetically first **service** name in that stack, not whichever container
   the daemon listed first. Compose creates containers in parallel, so that
   order changes on every recreate; the service names in your compose file do
   not. Rules 2 and 3 choose between a stack's containers the same way.
6. **The initials fallback**: the app's initials on a colored background.
   The hue is derived from the card's identity (its source — `docker`,
   `kubernetes`, `shortcut` or `lan` — plus its card key), so the same card
   always gets the same color and nothing is stored to keep it stable:
   re-titling a stack keeps its color (its key is unchanged), and so does
   deleting the stack and deploying it again, or starting the dashboard with an
   empty settings file. A read-only settings file changes nothing either. A
   shortcut's key is its name, so renaming a shortcut does move its card and
   gives it a new derived hue — a color *you* chose moves with the card instead
   (see [A card's color](#a-cards-color)).

### A card's color

A card wears the hue its identity derives until **you** choose one. Both dialogs —
a shortcut's, and a card's Edit — carry a row of colors; picking one writes
`Color` (a hue, 0-359) on that card's `DockerUI:Apps` entry, which is the same
setting as naming the hue by hand, and every card has that dialog, so this covers
docker, kubernetes, shortcut and LAN cards alike. **Auto** is the way back: it
*removes the member* rather than writing the derived number, which is what keeps
the file able to tell a color you chose from a color the dashboard derives.
Nothing derived is ever written, so a grid nobody touched still comes back in the
same colors in a fresh process with an empty settings file. A hand-written `Color`
outside 0-359 is a boot error, like any other contradiction in that file.

Two details worth knowing:

- **A new shortcut starts in a color nothing else on the grid wears.** The dialog
  opens with the hue furthest around the wheel from every card already shown, and
  the tile above its fields shows exactly that — what the preview shows is what
  the card is created wearing. That is deliberate: a new card that looks like its
  neighbours is a card nobody finds.
- **A color belongs to the card, not to the key it was first filed under.**
  Renaming a shortcut moves its color, its hidden state and its other settings to
  the new key. Choosing Auto *while* renaming does move the color once, because
  the derived hue follows the new key — that part only ever happens when you ask
  for Auto.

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

The dashboard can discover the services on your LAN on demand: pick **LAN
Scanner** from the dashboard menu, say what to look at (a subnet, or nothing —
which means the most common home range — and a port range, or nothing, which
means every port), and **Start scan** runs it as a job the dashboard owns. It
first asks which addresses are there at all, then sweeps the ports of the ones
that answered, and says what it has reached while it works. A scan that is still
running can be stopped where it stands, and it keeps its list until the dashboard
restarts: closing the dialog stops nothing, and reopening it shows the same list.

**Nothing a scan found becomes a card until you choose it.** Its list has a
section for the web services it found, one for the endpoints that speak no HTTP
(SSH, SMB, a database — named by the port they usually mean), and one for the
addresses that already have a card, which says what covers them. Select rows —
click, or ctrl/shift for several — and **Add** makes those cards, or **Hide**
records that you saw the endpoint and do not want it on the grid. An address a
deployed app or a saved shortcut already opens is not offered again; **Add
anyway** on such a row is how you name one address twice on purpose. One service
is one card: a host
answering on two probed ports gives two cards, keyed by the endpoint
each one opens (`Lan:192.168.1.20:80` and `Lan:192.168.1.20:8090`) - the bare
address as the display name's base for an ordinary web port (80, 443) and `address:port` for any
other, so two services on one host are never collapsed into one card that lost the
second. The list tells you what already has a card — a container's published port, or a shortcut you
saved that opens it — matched by the endpoint, not by a title, which is why re-scanning does not
offer the same endpoint twice - and why it does not hide a second service just
because it lives on a host that already has a card.

What a scan *reached* is a list, held in memory until the dashboard restarts; what you *made* of one
of its rows is recorded in `appstate.json` (one `LanCards` entry per endpoint that became a card: its
url, the page title, its favicon), not in `appsettings.json`: the scan is the dashboard
looking at your network, and that file is only ever what you wrote. What you *choose*
about a discovered card is an ordinary per-card setting - hide it, rename it, give it an
icon or a url, place it in the order (`DockerUI:Apps` keyed by that `Lan:` key, plus
`DockerUI:Order`) - and it survives the next scan, because a scan rewrites the record and
never touches your choice. A discovered card has no Delete action for the same reason
there is no record of it to delete: hide it, or it comes back with the endpoint. A card's
**Rescan** action re-fetches what that one endpoint shows.

Discovery is configured under `DockerUI:Lan` — only what is true of your network.
What one scan looks at (its subnet and its ports) belongs to that scan and is
typed into the dialog; neither is written back, so the subnet you saved stays the
subnet the dialog starts from.

| Key | Default | Description |
| --- | --- | --- |
| `DockerUI:Lan:Subnet` | *(none)* | The CIDR the scanner's dialog starts with (e.g. `192.168.1.0/24`). With no subnet typed, a scan uses `192.168.1.0/24` |
| `DockerUI:Lan:ProbeTimeoutMs` | `400` | Per-probe connect timeout in milliseconds |
| `DockerUI:Lan:Mdns` | `true` | Also browse for mDNS-advertised `_http._tcp` / `_https._tcp` services |
| `DockerUI:Lan:Excludes` | *(none)* | CIDRs to skip (e.g. `192.168.1.1/32` for the router) |

The dashboard's own addresses are always skipped, and a subnet larger than
`/8` is not scanned.

**`Ports` decides what can ever be found.** A service that answers on a port this
list does not name is never probed, so the honest answer to "why is X missing from
the scan" is usually here. The list **replaces** the built-in defaults rather than
adding to them, and that is deliberate: .NET configuration binds an array index-wise
onto whatever instance the setting was constructed with, so a default list living on
the property would survive underneath a shorter configured one - a settings file that
named one port would still probe the tail of the built-in list, and deleting a port
from the file would change nothing. The built-in ports are a constant that is applied
only when `Ports` is unset, so what the file says is exactly what gets probed.
