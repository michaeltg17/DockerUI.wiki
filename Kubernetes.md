# Kubernetes backend

The dashboard can watch a Kubernetes cluster instead of a Docker daemon —
for daemonless setups such as [Talos](https://www.siderolabs.com/docs/talos),
k3s, or a plain kind cluster for development. One card per workload or
standalone pod, with the same start / stop / restart / logs actions as the
Docker backend.

## Configuration

Set `DockerUI:Backend` to `kubernetes`; the daemon socket is then ignored:

```json
{
  "DockerUI": {
    "Backend": "kubernetes",
    "PollIntervalSeconds": 5,
    "Kubernetes": {
      "Namespace": "default",
      "KubeConfigPath": "/config/kubeconfig"
    }
  }
}
```

| Key | Default | Description |
| --- | --- | --- |
| `DockerUI:Backend` | `docker` | The runtime backend: `docker` (the daemon socket) or `kubernetes` (a cluster API). Changing it requires a restart |
| `DockerUI:Kubernetes:Namespace` | *(all)* | The namespace to watch; when unset, every namespace is watched except `kube-system`, `kube-public` and `kube-local` |
| `DockerUI:Kubernetes:KubeConfigPath` | *(auto)* | A kubeconfig file for out-of-cluster use (local development, or a cluster other than the one the dashboard runs in). When unset, the standard resolution is used: the in-cluster service account when running in a cluster, otherwise `KUBECONFIG`, then `~/.kube/config`. A missing file or an unresolvable API server fails the boot |

## How apps map to the cluster

- **One card per workload** — each `Deployment`, `StatefulSet` and
  `DaemonSet` in scope is a card; its pods are the card's services.
- **Standalone pods get their own cards** — a pod no workload's selector
  matches is its own card, like a standalone container.
- **The url** comes from a matching service: a NodePort (reachable on the
  dashboard's base host) first, then a LoadBalancer ingress host; a
  ClusterIP-only service yields no link. The url is only shown while a pod
  of the app is running; a per-card `Url` override always wins.
- **Self-app** — when the dashboard runs in the cluster, it finds its own
  pod by hostname and hides its card like the Docker backend hides its own
  container.

## Actions

| Action | Workload | DaemonSet | Standalone pod |
| --- | --- | --- | --- |
| **Stop** | Scaled to 0 (the previous replica count is remembered and restored on start) | Its pod template gets a node selector no node matches (`dockerui.io/stopped`), so the controller evicts all of its pods | The pod is deleted — the card goes away, like a deleted container |
| **Start** | Scaled back to its remembered replica count | The marker is removed; pods are scheduled on every node again | The pod is recreated from the spec snapshot the dashboard took the first time it saw it |
| **Restart** | The `kubectl.kubernetes.io/restartedAt` annotation on the pod template changes, so the controller rolls out fresh pods | Same rollout-restart annotation | The pod is deleted and recreated from its snapshot (a pod has no in-place restart) |
| **Logs** | The newest running pod's logs | Same | The pod's logs (empty while it is not in the cluster) |

A stopped standalone pod is no longer in the cluster, so its card is gone —
but its spec snapshot stays in `appsettings.json` (under the pod's card key,
`Kubernetes:<namespace>:Pod:<name>`), and starting it by that key recreates it.
Two pods with the same name in two namespaces have separate snapshots, so one
can be recreated without reading the other's spec. A workload's stop/start and a
DaemonSet's marker are applied
as merge patches, so they cannot lose a race with the controller's status
updates.

## Problem badges

Pod and container conditions surface on the card as problems: crash loops
(`Crash-looping (last exit code 1)`), image pull failures, OOM kills, pods
stuck pending, and the like — the same `problem` field the Docker backend
uses, so the UI treats both backends identically.

## Running the dashboard in a cluster

`kubernetes/manifest.yaml` is a ready-to-apply example: a namespace, a
ServiceAccount with the RBAC the dashboard needs (list/read pods,
workloads, services and replica sets; create/delete pods for standalone
pod start/restart; read pod logs; patch workloads and their scale
subresources), the deployment, a small volume for its state directory, and
a ClusterIP service. In-cluster, no kubeconfig is needed — the
ServiceAccount token is used automatically:

```bash
kubectl apply -f kubernetes/manifest.yaml
kubectl get svc docker-ui -n docker-ui
# port-forward or expose the service to reach the dashboard
```

## Local development with kind

```bash
kind create cluster --name dockerui
kind export kubeconfig --name dockerui --kubeconfig kind-dockerui.yaml
```

Then point a development settings file at it (the API reads
`appsettings.Development.json` next to the content root):

```json
{
  "DockerUI": {
    "Backend": "kubernetes",
    "PollIntervalSeconds": 5,
    "Kubernetes": { "KubeConfigPath": "/path/to/kind-dockerui.yaml" }
  }
}
```

`kubectl config view` redacts certificate data, so export the kubeconfig
with `--raw` (e.g. `kubectl config view --raw --minify --context
kind-dockerui > kubeconfig.yaml`) when copying it between machines.
