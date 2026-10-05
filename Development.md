# Development

Two terminals:

```bash
# 1. API on http://localhost:5000 (uses DockerUI:DockerSocketPath from appsettings.Development.json)
dotnet run --project api/Api.csproj

# 2. UI on http://localhost:3000 (proxies /api to the API, including the SignalR web socket)
cd ui && yarn && yarn dev
```

## Tests

```bash
# UI (type check, lint, build)
cd ui
yarn check-types
yarn lint
yarn build

# E2E (Docker Desktop must be running)
dotnet build e2e/DockerUIE2E.slnx
dotnet e2e/bin/Debug/net10.0/E2E.dll
```

## Repository layout

```
├── api/                       # .NET solution + build/SDK config
│   ├── DockerUI.slnx
│   ├── Directory.Build.props  # net10.0, central package management, analysis
│   ├── Directory.Packages.props
│   ├── global.json
│   ├── Api.csproj
│   └── ...                    # Minimal API: features, endpoints, settings, hub, DI, Program, shared helpers
├── ui/                        # Vite + React SPA (served by the API in prod)
├── e2e/                       # xunit v3 + Playwright scenarios (run in CI)
│   ├── DockerUIE2E.slnx
│   ├── E2E.csproj
│   └── scenarios/             # demo stacks, one DockerUI instance per scenario
├── Dockerfile                 # Multi-stage: UI build → API publish → runtime
└── docker-compose.yml
```
