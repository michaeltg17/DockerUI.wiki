# Development

Two terminals:

```bash
# 1. API on http://localhost:5000 (uses DockerUI:DockerSocketPath from appsettings.Development.json)
dotnet run --project api/Api.csproj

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
  dotnet ../api/bin/Release/net11.0/Api.dll 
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

- `basic` (5010) — stack/shortcut lifecycle, states, actions, logs
- `settings` (5011) — appsettings overrides, hot reload, per-app settings
- `error` (5012) — problem-details error responses
- `lan` (5013) — LAN scan discovery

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
`lighthouse-audit` artifact. It publishes the `ghcr.io/…/docker-ui:latest`
image on merges to `main` and creates a GitHub release from the merge PR's
title and body.

## Repository layout

```
├── api/                       # .NET solution + build/SDK config
│   ├── DockerUI.slnx
│   ├── Directory.Build.props  # net11.0, central package management, analysis
│   ├── Directory.Packages.props
│   ├── global.json
│   ├── Api.csproj
│   ├── Domain/                # AppDto, Shortcut
│   ├── Features/              # Apps, Shortcuts, Settings, Lan, Self, Logging, Health
│   ├── Settings/              # DockerUISettings + validator, sub-settings
│   ├── Exceptions/, Setup/, Extensions/
│   └── Program.cs             # DI (AddDependencies) + Configure
├── ui/                        # Vite + React SPA (served by the API in prod)
│   └── src/
│       ├── app/               # shell: providers, router
│       ├── features/apps/     # api/, hooks/, components/
│       ├── components/ui/     # shared UI kit
│       ├── lib/, hooks/, utils/
│       └── index.css          # Tailwind + shadcn-style theme tokens
├── e2e/                       # xunit v3 + Playwright scenarios (run in CI)
│   ├── DockerUIE2E.slnx
│   ├── E2E.csproj
│   └── scenarios/             # basic, settings, error, lan
├── lighthouse/                # Lighthouse CI scenario (port 5015)
├── Dockerfile                 # Multi-stage: UI build → API publish → runtime
├── Dockerfile.ci              # CI image (dotnet + node + chrome + docker CLI)
└── docker-compose.yml
```

## Workflow

Commits land on `dev`; the `dev` → `main` PR is updated as work lands. CI
must be green before merge; `main` triggers the image publish and release.
