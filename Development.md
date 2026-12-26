# Development

Two terminals:

```bash
# 1. API on http://localhost:5000 (uses DockerUI:DockerSocketPath from appsettings.Development.json)
dotnet run --project api/DockerUI.Api.csproj

# 2. UI on http://localhost:3000 (proxies /api to the API, including the SignalR web socket)
cd ui && npm install && npm run dev
```

## Checks

```bash
# UI (type check, lint, build)
cd ui
npm run check-types
npm run lint
npm run build
```

Both .NET solutions build warning-free
(`AnalysisMode=AllEnabledByDefault` + `TreatWarningsAsErrors`); the UI is
strict TypeScript, kebab-case files, LF endings, and the `@/` alias points
at `ui/src`.

## The kubernetes backend

The API runs against a cluster the same way it runs against the daemon
socket: point `DockerUI:Backend` at `kubernetes` and give it a kubeconfig
(a kind cluster is the usual local stand-in). The API reads
`appsettings.Development.json` from its content root, so a scratch folder
works well:

```bash
# one-time: a local cluster and a kubeconfig for it
kind create cluster --name dockerui
kubectl config view --raw --minify --context kind-dockerui > kind-dockerui.yaml

# a scratch content root with the backend switched over
mkdir kubesmoke && cd kubesmoke
cat > appsettings.json <<'EOF'
{
  "DockerUI": {
    "Backend": "kubernetes",
    "PollIntervalSeconds": 5,
    "Kubernetes": { "KubeConfigPath": "/abs/path/to/kind-dockerui.yaml" }
  }
}
EOF

# the API, from the content root
ASPNETCORE_ENVIRONMENT=Development ASPNETCORE_URLS=http://127.0.0.1:5099 \
  dotnet ../api/bin/Release/net11.0/DockerUI.Api.dll 
```

`kubectl config view` redacts certificate data, so export the kubeconfig
with `--raw` (or use `kind export kubeconfig`). See the
[Kubernetes](Kubernetes) page for the full mapping of apps, actions and
RBAC.

## E2E

The only tests in the repo are the e2e scenarios
(`e2e/DockerUIE2E.slnx`, xunit v3 + Playwright). Docker Desktop must be
running:

```bash
dotnet build e2e/DockerUIE2E.slnx
dotnet e2e/bin/Debug/net11.0/E2E.dll
```

Each scenario under `e2e/scenarios` is its own DockerUI instance (own port,
own `appsettings.json`) plus demo stacks:

- `basic` (5010) — stack/shortcut lifecycle, states, actions, logs, cards that
  share a title (one is a stack, one a shortcut named like it)
- `settings` (5011) — appsettings overrides, hot reload, per-app settings
- `error` (5012) — problem-details error responses
- `lan` (5013) — LAN scan discovery
- `readonly-settings` (5014) — a settings file the runtime cannot write is
  refused at boot, naming the path
- `kubernetes` (5016) — the kubernetes backend against a `kind` cluster; needs
  `kind` + `kubectl` in PATH, so it fails locally without them (CI has both)
- `auth-hash-file` (5018) - the credential this build reads: sign-in, the session
  cookie, a credential rotated on disk ending the sessions it issued, the status
  endpoint's answer, and the image's own `--hash-password` / `--verify-password`
  verbs. It is the only dashboard in the suite with a credential, so it also carries
  the closed-surface and login-page assertions
- `auth-open-with-credential` (5019), `auth-without-credential` (5020),
  `auth-weak-hash` (5021) — settings the boot must refuse. Those fixtures assert
  that the dashboard **never becomes ready** and that its log names the setting
  and says what to write instead
- `auth-rate-limited` (5022) — the sign-in attempt limit (429 as a problem
  document, and the right password refused too while the window is full)
- `legacy-card-names` (5023) — a settings file written by an older build, whose
  cards were named instead of keyed: the boot refuses it and names the section,
  the entries and the key grammar
- `broken-card-settings` (5024) — the same sections in the current shape but with
  bad entries (no key, a bare app name, one card twice, a hue out of range, an
  empty service name): the boot refuses the file and every message names the entry
  it means and what to write instead
- `state-path` (5025) — `DataPath` points at a volume the image pre-creates: the
  state is written under that path and not next to the application, the key ring
  holds a key *this boot wrote* rather than only its directory, and a settings save
  still works with its temporary file in the state directory. That dashboard also
  runs with an unwritable `$TMPDIR` (`APP_TMPDIR` in its compose file, honoured for
  the app process alone by `e2e/coverage/collect.entrypoint.sh` — the collector
  needs a writable `/tmp` for itself). Nothing the app writes may go through the
  system temporary directory, and without that mount the suite cannot tell a ring
  that holds keys from one that never holds any: the same test on an image built
  before that change answers `Expected ring! {empty} to have an item matching
  name.StartsWith("key-")`
- `state-path-unwritable` (5026) — the state directory cannot be written by the
  dashboard's user: the boot refuses and names the path and the setting
- `state-path-conflict` (5027) — the state directory set in the settings file *and*
  as `DockerUI__DataPath`: the boot refuses the pair
- `state-path-ring-unwritable` (5028) — the state directory is writable and the key
  ring's own directory inside it is mounted read-only: the boot refuses and names
  that directory, because a key data protection cannot store is a log line and an
  empty ring only shows up as nobody staying signed in

A scenario's **named volumes are not removed** by its teardown (`compose down` without
`-v`), and for the state-directory scenarios that is the point: the question is whether
the files outlive the container. So a file inside one is a fixture nobody wrote — a key
ring from a run days earlier satisfies "the ring holds a key" while this boot stored
nothing. A test that asks what *this* boot wrote clears the directory first
(`ScenarioEnvironment.ClearDashboardDirectoryAsync`) and restarts the dashboard.

The scenarios bind-mount their `appsettings.json`, and the dashboard rewrites it
while they run, so a finished run leaves those fixtures modified. `git checkout
-- e2e/scenarios/<name>/appsettings.json` before the next run: a leftover icon
override or pinned order reads as a failing test, and the fixture it fails on is
not the one under review. Check the direction of that diff before you run it — a
baseline you edited for the feature under review is not run output, and reverting
it ships a fixture the current build refuses to boot.

The `lighthouse/` scenario at the repo root (5015) is the same kind of
standalone instance (own `appsettings.json`, own demo stacks), but the e2e
suite never touches it: CI brings it up for the Lighthouse audit.

The suite builds the DockerUI image once, brings the scenarios up, and tears
them all down afterwards. The dashboard lists every compose project on the
machine, so the scenarios assert on their own apps, not the full card list.

## CI

GitHub CI (`Dockerfile.ci` → `ci.sh`) runs the same checks as above — API
Release build, UI lint/type check/build — plus the full e2e suite against
the runner's Docker daemon, and validates that the production image builds.
After the e2e scenarios it runs the Lighthouse CI audit (`lighthouserc.cjs`)
against the lighthouse scenario, asserting the category score thresholds and
core metric budgets (LCP ≤ 2500 ms, TBT ≤ 200 ms, CLS ≤ 0.1, throttled mobile
profile), and uploads the reports (JSON, HTML and a score summary) as the
`lighthouse-audit` artifact. A push to `main` also publishes the image
(`ghcr.io/…/docker-ui:latest`, plus the version tag of a release) and creates the
GitHub release — see below.

The workflows are checked too, by their own workflow:
`.github/workflows/workflows-lint.yml` runs
[zizmor](https://zizmor.sh/) over `.github/` — both workflow files, the shared
release-notes action and `.github/dependabot.yml` — and uploads the result as code
scanning, so a step that is wrong or risky is an annotation on the diff instead of a
release job that fails on `main`, after the decision it implements has already been
made. It runs when `.github/**` changes, since nothing else can change its answer, and it
is not a required check: these findings are advice about style and risk, and a blocker
would turn every one of them into a merge failure. Its audits of the `@<sha> # vN` pins —
does that sha hold the release the comment claims, is that action archived, is it known to
be vulnerable — need the job's token, so it does not run offline.

Nothing here is frozen on purpose: `.github/dependabot.yml` opens the update pull
requests for the kinds this repository actually has — the pinned workflow actions, the
base images of the three Dockerfiles, both npm manifests, and both .NET solutions'
centrally pinned packages — weekly, and each one waits seven days after a release before
it proposes it. That wait is deliberate: an action release that broke something is usually
reverted or replaced by then, and a full CI run here is the expensive kind of second
opinion.

## Releases and beta builds

The version is `<Version>` in `api/DockerUI.Api.csproj`, and that line is the only place
a version is written. The image carries it (it is what `GET /api/settings`
reports and what the dashboard menu shows), and the release job reads the same
line to decide what to publish.

**A release is a merge that bumps the version.** Merging to `main` publishes
`ghcr.io/michaeltg17/docker-ui:<version>` plus `:latest`, and creates the GitHub
Release `v<version>` — whose notes are the `## Changes` section of the merged PR,
copied verbatim. A merge that does not bump the version moves `:latest` and
creates **no** release. So the version is bumped in the PR that should ship, and
in no other PR.

**There are no sha tags.** Before the version existed, every merge was published
as `:d426518`; what ships now is `:<version>`, `:<version>-beta.N` and `:latest`.
A build you cannot name is a build you cannot decide about. The commit is still
identified exactly: every release page carries the **digest**-pinned reference
(`docker pull ghcr.io/…@sha256:…`), which is what an operator keeps when "the same
bytes next month" matters. There are no release *assets* either — the artifact is
the OCI image in GHCR, and GHCR is not the release's asset list (a terminal app
like keepassxc-mcp attaches its binaries here; this app has none). That is why the
release page carries the tag and the digest as text instead.

**A beta is a version for a commit you have not merged.**

```bash
git push origin dev:beta            # works from any branch, and before beta.yml is on main
gh workflow run beta.yml --ref dev  # once beta.yml exists on the default branch
```

The beta workflow refuses unless CI is green on that exact commit — the `build`
job succeeded *and* no check on it is red, because a red secret-scanner or
quality-gate check is somebody saying something is wrong, and the answer is to fix
it or mark it a false positive at the source, not to skip it here. It then
*reserves the tag* `v<version>-beta.N` before anything builds — creating the git
ref is the authoritative free-name probe, because GitHub reserves the tag names of
deleted releases forever — and publishes `docker-ui:<version>-beta.N`, built with
exactly that version through the Dockerfile's `VERSION` build arg, together with a
GitHub *prerelease* carrying the same notes. `latest` and the version tags are
untouched, so a deployment opts into a beta by pinning that one tag; the dashboard
menu then confirms which build is actually serving.

Two facts the flow leans on, so a tag never gets lost:

- `beta` is a real branch: `git push origin dev:beta` publishes dev's tip as a beta.
- A failed beta run keeps its reserved tag, and deleting a tag burns its name
  forever — never delete a beta tag of the current or next version.

`.github/actions/release-notes` is the shared step that turns a pull request
description into release notes: the `## Changes` section up to the next heading,
or the whole description with a workflow warning when that heading is missing.
The PR template asks for `## Changes` first for exactly this reason.

## Repository layout

```
├── global.json                # the SDK floor + the test runner: the SDK reads this file by walking up
│                              # from the current directory, so it sits where the build is invoked
├── Directory.Build.props      # net11.0, central package management, analysis: MSBuild finds it the
│                              # same way, one stance for both projects
├── api/                       # .NET solution
│   ├── DockerUI.slnx
│   ├── Directory.Packages.props
│   ├── DockerUI.Api.csproj
│   ├── Domain/                # AppDto, Shortcut
│   ├── Features/              # Apps, Shortcuts, Settings, Lan, Self, Logging, Health, Auth
│   ├── Settings/              # DockerUISettings + validator, sub-settings
│   ├── Exceptions/, Setup/, Extensions/
│   └── Program.cs             # DI (AddDependencies) + Configure
├── ui/                        # Vite + React SPA (served by the API in prod)
│   └── src/
│       ├── app/               # shell: providers, router
│       ├── features/apps/     # api/, hooks/, components/
│       ├── components/ui/     # shared UI kit
│       ├── lib/, hooks/, utils/
│       └── index.css          # Tailwind v4 import + the theme (@theme, the colour
│                              #  tokens) — there is no tailwind.config.*
├── e2e/                       # xunit v3 + Playwright scenarios (run in CI)
│   ├── DockerUIE2E.slnx
│   ├── E2E.csproj
│   ├── Directory.Packages.props   # the suite's own package versions
│   └── scenarios/             # basic, settings, error, lan, readonly-settings,
│                              # kubernetes, auth-* (see E2E above)
├── lighthouse/                # Lighthouse CI scenario (port 5015)
├── Dockerfile                 # Multi-stage: UI build → API publish → runtime
├── Dockerfile.ci              # CI image (dotnet + node + chrome + docker CLI)
└── docker-compose.yml
```

## Workflow

Commits land on `dev`; the `dev` → `main` PR is updated as work lands. CI
must be green before merge; `main` triggers the image publish, and only a merge
that bumps `<Version>` also publishes a release
([Releases and beta builds](#releases-and-beta-builds)).
