# Features

## Dashboard

- One card per Docker Compose stack, plus standalone containers (no compose
  labels), user-defined shortcuts, and LAN-discovered services. In
  kubernetes mode the cards are the cluster's workloads and standalone pods
  instead (see [Kubernetes](Kubernetes)).
- Each card shows the app's icon, name, and a state badge. Cards with a
  resolvable web URL are clickable - left- or middle-click opens the app in a
  new tab (a wheel click on the card never triggers the browser's autoscroll,
  even when the dashboard is long enough to scroll).
- The dashboard's own container is detected automatically and hidden by
  default (it never appears as a card).
- Two cards can legitimately have the same title - a shortcut named after a
  stack, the same workload name in two namespaces, the same service name in two
  projects. Both are shown, and both print what distinguishes them (their card
  key) under the title, so nothing is merged or silently dropped. See
  [Card keys](Configuration#card-keys).
- A card that appeared after the dashboard's first look is marked **New** until
  you interact with it - a menu action or opening it clears the mark. That covers
  every kind of card: a stack that was just deployed, a shortcut that was just
  added, and a service a scan just found. The mark is only ever a badge: nothing
  is hidden or reordered by it, and it is stored in the state file, not in
  `appsettings.json`.

## Live state

- The API polls the Docker daemon (default every 5 s) and pushes the full app
  list over the SignalR hub (`appsUpdated`) whenever the serialized state
  changes, so the browser never polls on its own.
- Actions started from the UI trigger an immediate broadcast on top of the
  polling cycle.
- While an action is in flight the card shows a spinner and a progress bar
  (green for start/restart, red for stop), and the menu items stay disabled
  until the state settles.
- A card is also **in between** on its own, with nothing asked of it, when the
  runtime says so about one of its units: a container the health check has not
  accepted yet (the daemon's `(health: starting)`, which lasts the whole of its
  start period), or a pod that is Pending or being drained. That card shows the
  same progress bar in the dashboard's own accent colour rather than green or red —
  the dashboard cannot tell a card being brought up from one being taken down, so
  it claims no direction — and its icon stays bright, because a card with something
  moving on it is not a card with nothing on it. Nothing about this is remembered:
  it is what the current reading says, so a second dashboard, or a page opened
  hours later, sees the same thing.
- A graceful stop is **not** one of those. A container inside its stop grace keeps
  answering `running` to the daemon with no marker at all, so no reading can tell a
  stopping app from a running one; the only client that knows is the one that asked,
  which is what the red bar above is for. A card in either kind of transition still
  offers **Stop** and never **Start** — it is not down.

## Start / stop / restart

Right-click a card for its menu: **Start** starts all stopped containers of
the stack, **Stop** stops all running ones, **Restart** restarts them. They
are disabled when they would be a no-op.

## Split & join

A compose stack's services can be split out into their own cards: **Split**
in the stack card's menu, then pick the service. The service becomes its own
card, titled with its service name (`nginx`) and identified as
`Docker:my-stack:nginx`, with its own start/stop and logs, while the stack
card keeps the remaining services (already split ones are listed checked in the
Split submenu). **Join** on a part card merges it back into the stack.
Splitting the last remaining service hides the stack
card; joining brings it back. The split is persisted in `appsettings.json`
(`DockerUI:AppSplits`), so it survives restarts.

## Search

The search box in the header filters the visible cards as you type - by title,
by the name the runtime reports, or by the card key (typing `nginx` finds the
split part, typing `Kubernetes:logging` narrows to one namespace). A
clear (×) button appears while a query is present.

## Card order

Cards can be reordered by dragging (a drop indicator shows the landing spot).
The order is persisted in `appsettings.json` (`DockerUI:Order`, as card keys)
and survives restarts; cards not in the list follow alphabetically.

## App menu (per card)

- **Edit** — change the app's display name, icon (via the icon picker), color
  (via the color row) and URL. The form starts from what the card's *settings*
  say, never from what the card happens to show, so saving a form you did not
  change changes nothing: an empty name or URL removes that override and the card
  goes back to the name and address its runtime gives it, and **Auto** in the
  color row removes that one and puts the card back on the color its identity
  derives. Persisted as that card's entry in the `DockerUI:Apps` list (the entry
  whose `Key` is the card's key).
- **Start / Stop / Restart** — see above (stacks and containers only).
- **Split** (stacks with more than one service) / **Join** (split parts) —
  see [Split & join](#split--join).
- **View logs** - the recent stdout/stderr of the app's containers in a
  dialog, per-container, opened at the newest lines. The view is a
  **terminal**, so a container that redraws one status line (a progress bar, a
  throbber, a spinner) shows that line the way `docker logs` on a real terminal
  shows it - the frame that survived the redraws - instead of thousands of dead
  frames of it. A read is bounded by **bytes** as well as by lines, because a
  line has no size: "the last 500 lines" of such a container is one line of
  megabytes. When older output was dropped the dialog says so rather than
  looking like the whole log. The dialog has a
  **search** field: as you type, only the lines containing the term (case
  insensitive) stay, each still under the heading that names its container -
  a stack's units are headed, a single-container card has one unnamed set of
  lines - and the field says how many lines of the read it kept. A container
  whose lines contain nothing of the term leaves the view entirely: which
  container an answer came from is part of the answer. A term no line contains
  says so instead of showing an empty panel, and clearing the field shows the
  whole read again. The term is never sent to the API; it filters what the read
  already returned, so **Refresh** while searching re-reads and re-filters. (The
  same field is in [Dashboard logs](#dashboard-logs).)
- **Hide** — removes the card from the dashboard; restore it from the
  **View hidden apps** dialog.

Shortcut cards instead offer **Edit**, **Hide**, **Delete** (with a
confirmation dialog), and — for LAN-discovered cards — **Rescan**, which
re-fetches the service's page title and favicon.

A card's menu answers a right-click on that card; the dashboard menu answers one on
the apps area (its empty space and gaps included). A dialog belongs to neither surface:
right-clicking inside a card's logs, an edit form or the icon picker opens no app menu
behind it — the double right-click of selecting a word included — and the browser's own
menu is free to answer there.

## Shortcuts

- **Add shortcut** (dashboard menu, right-click empty space) opens a dialog
  with name, URL, an icon picker and a color row. The URL accepts bare domains -
  `example.com` is normalized to `https://example.com` - and any explicit URL
  scheme, so protocol-handler links like `vscode://`, `obs://startstream` or
  `magnet:?xt=...` work as app launchers: clicking the card hands the URL to
  the browser, which hands it to the registered handler. (Apps without a
  protocol can get one on Windows via a small
  `HKCU\Software\Classes\<scheme>` registry entry pointing at the exe; for
  unregistered schemes the browser simply launches nothing.)
- A new shortcut opens on a color no other card on the grid wears - the hue
  furthest around the wheel from every card that is already shown - and its
  preview tile shows exactly that, so what you see is what the card is created
  wearing. Pick another from the row if you like: the chosen color is saved with
  the shortcut. See [A card's color](Configuration#a-cards-color).
- Shortcuts are stored in `appsettings.json` (`DockerUI:Shortcuts`) and show
  up as cards; they can be edited, hidden, and deleted from their card menu.
- The icon picker lists every icon the dashboard can serve, with fuzzy
  name-based search and a "None" option. An **Auto** button picks the icon
  the dashboard itself resolves for the name (and the app's container
  images), using the same catalogs that give app cards their icons.
- A card's icon has three answers and the picker marks the one it holds: a
  chosen icon is marked in the grid, **None** is marked when the card was told
  to have no icon, and **Auto** is marked while the card has no icon setting at
  all. For an app card Auto *removes* the choice, so the card follows its
  runtime again - the same image and labels that gave it an icon today give it
  one after the next deploy. A shortcut has no runtime to follow, so there Auto
  pins the icon it suggests.

## LAN discovery

- **LAN Scanner** (dashboard menu) opens a dialog that runs a scan of the network
  as a job the dashboard owns: type a subnet (empty means the most common home
  range) and a port range (empty means every port), and it first asks which
  addresses answer at all, then sweeps the ports of the ones that did, and
  reports what it has reached while it works. A scan can be stopped where it
  stands, keeps its list while the dashboard runs, and closing the dialog stops
  nothing — reopening it shows the same list, including one still running. Only
  one scan runs at a time.
- **Nothing is added by a scan.** Its list has a section for the web services it
  reached, a collapsed section for the endpoints that speak no HTTP (SSH, SMB, a
  database — named by the port they usually mean), and a collapsed section for
  addresses that already have a card, which says what covers them. Select rows
  with a click, ctrl-click or shift-range, and **Add** makes those cards, or
  **Hide** records that you saw the endpoint and do not want it. A host serving
  two ports gives two rows, and a host that already has a card is not skipped —
  the list compares endpoints, not titles, so a second service on a known host
  still appears. An address a deployed app or one of your shortcuts already opens
  is not offered again; **Add anyway** on such a row is how you name one address
  twice on purpose.
- A discovered card is named by what the service serves: its page title, then
  its social meta titles, its application name, its first heading, then its
  site name — and only where those words name the service. A page that calls
  itself by the status it answered with (`404 Not Found`), by the placeholder
  text a freshly installed server puts at its root (`Welcome to nginx!`), or by
  its own address has named nothing, and that card is named by that address
  instead — it is the name every endpoint has. The page is read as bytes and
  decoded here, so a service that declares a charset this runtime does not know
  (`charset=utf8`, which some real services send) still gives up its title and
  its icon. A service with no page to read is named by its address, and
  **Rescan** on its card reads the page again.
- A discovered card persists like a shortcut, and taking it back is hiding it
  like any other card: there is no separate list of discovered services to
  undo, because the scan's list is only what it saw. **Rescan** on a card
  re-fetches its title and favicon.

## Hidden apps

Apps and shortcuts hidden from the dashboard are restored from the
**View hidden apps** dialog (dashboard menu). It lists them in dashboard
style with a search box; hovering a card reveals an eye action that shows it
again.

## Themes

**Theme** in the dashboard menu switches between **Light**, **Dark**,
**Dark blue**, and **Docker**. The choice is stored in `localStorage` and
applied immediately; it is per-browser, not per-user setting.

## Dashboard logs

**View logs** (dashboard menu) shows the dashboard's own container logs, with the
same search field as a card's logs. Those are one container's lines, so there are no
per-container headings - the term simply leaves the matching lines, or says that none
match. The same terminal renders them, and the same byte bound may have trimmed their
oldest part; a dashboard that has been running for months is asked for its newest
lines, and the dialog says when it is showing fewer than the container ever wrote.

## Version

The last line of the dashboard menu names the build: `Version 0.1.0`, or
`Version 0.1.0-beta.3` for a pre-release image. It is not a setting — it is read
from the running process, so it answers the one question that matters when a
deployment is pinned to a tag: is this the build I meant to pull? Which tags
exist, how a release is cut and how to publish a beta to test before merging:
[Development → Releases and beta builds](Development.md#releases-and-beta-builds).

## Signing in

With `DockerUI:Auth:Mode: "Password"` (see
[Configuration → Authentication](Configuration#authentication)) the dashboard asks
for one password before it shows anything: the login page checks it, then the
cards appear. With `"Open"` — what the image ships — there is no login page at
all.

**Authentication** (dashboard menu) shows what protects the dashboard: whether a
password is required, which file the credential was read from, and the work
factor a sign-in is checked with. It never shows the password, and it offers no
way to change it — the credential belongs to the deployment that mounted the
file, so changing it means making a new hash with the image's own
`--hash-password` command, putting it in that file and restarting the container.
In the open case the same dialog says so instead ("This dashboard is open to anyone
who can reach it") and lists the steps that would close it, including the command
that writes the hash.

Re-signing is only needed after the password changes. Sessions survive a restart
of the container, but a session issued for an older credential stops counting, and
that browser lands back on the login page.

## Restart the dashboard

The page offers no item for restarting the dashboard itself. Its own card is in
neither app list — it is hidden with no way to show it — so there is nothing in
the grid to act on, and a menu item for it would be a second way to reach a
container the deployment already controls: `docker restart`, `compose up`. An API
client has one verb of its own, `POST /api/self/restart` (and
`POST /api/self/stop`), which names no card because it resolves the dashboard's
own — see [API](API.md).

## Notifications

Toasts appear top right for errors and state feedback; long-running actions
show a persistent notification with a running spinner until they complete. A
scan is not one of them: its progress belongs to the dialog that started it,
which is where the counts are shown.
