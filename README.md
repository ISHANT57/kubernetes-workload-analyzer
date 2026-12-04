# Kubernetes Workload Analyzer

![Go](https://img.shields.io/badge/Go-1.27-00ADD8?logo=go&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Kubernetes](https://img.shields.io/badge/Kubernetes-read--only-326CE5?logo=kubernetes&logoColor=white)

A read-only Go service and React dashboard that turns a Kubernetes cluster's Prometheus metrics
into a ranked list of **evidence-based findings** (crashing, OOM-killed, unschedulable and
over-provisioned workloads), each with the numbers, thresholds and PromQL behind it.

```
Kubernetes + Prometheus → Go analyzer → findings (JSON API) → React dashboard
```

> **Status:** a portfolio project, built in phases 0–8 and run end-to-end against real local
> [kind](https://kind.sigs.k8s.io/) clusters. See [PHASES.md](PHASES.md) and the scripted demo in
> [docs/runbook.md](docs/runbook.md).

## Overview

Prometheus and Grafana show raw time series, but they don't tell you which workloads are broken or
wasting their requests, or how sure you can be. This analyzer runs on a timer: it discovers
Deployments, StatefulSets and DaemonSets via the Kubernetes API, pulls CPU, memory, restart and
scheduling evidence from Prometheus, and evaluates a small set of explicit rules. Every finding
says what was measured, over what window, how much data was actually there, and how confident
the result is. Missing data is reported as missing, never as zero.

## Sample output

`GET /api/runs/latest` from the in-cluster analyzer (abridged; captured live in
[docs/runbook.md](docs/runbook.md)):

```json
{
  "id": "run-20260925T204740-d01887b2",
  "cluster_id": "workload-analyzer",
  "status": "complete",
  "workloads_seen": 17,
  "findings_count": 3,
  "query_errors": []
}
```

Each item from `GET /api/findings` carries `rule_id`, `severity`, `category`, `workload`,
`container`, `problem`, `evidence` (value, unit and the PromQL query for each number),
`threshold`, `window`, `data_quality`, `confidence`, `confidence_reason`, `caveats`, and an
optional estimated `cost` (see `backend/internal/model/model.go`).

## Features

**Rules** (`backend/internal/rules`), pure functions over the gathered evidence:

| Rule | Finding | Severity | Fires when |
|---|---|---|---|
| R001 | CPU over-requested | warning | p95 usage < 50% of request and the gap is ≥ 100m. Suppressed if the workload is bursty (p99/p50 > 4) or throttled ≥ 5%. Suggests p95 × 1.2. |
| R001 (HPA) | HPA-coupled CPU request | info | Workload has an HPA with a CPU utilization target. Reports an HPA-neutral request with an `hpa-coupled` caveat instead of a plain resize. |
| R002 | Memory over-requested | warning | Max usage < 50% of request, gap ≥ 64Mi, no recent OOM. Suggests max × 1.15. |
| R003 | Frequent restarts | warning | ≥ 3 restarts in 1h or ≥ 10 in 24h. |
| R004 | OOM killed | critical | Last termination was `OOMKilled` and the container restarted in the last 24h. |
| R005 | Data-quality gate | n/a | Built into the evidence layer: R001/R002 don't fire when history is too short, too sparse (< 80% coverage), stale or the query failed. |
| R006 | Unschedulable | critical | Pod is `Pending` and `kube_pod_status_unschedulable == 1`. |

**Around the rules:**

- **Confidence tiers** (HIGH / MEDIUM / LOW), each with a reason, based on history length and
  measured coverage. Never a bare score.
- **Estimated cost impact** for R001/R002 from unit prices you configure. It's always labelled an
  estimate, and the difference is never called "savings". No built-in default price.
- **Ranking:** health findings first, then resource findings, most severe first. Finding IDs stay
  the same across runs.
- **Degrades cleanly:** if Prometheus or Kubernetes is unreachable, the run is marked `partial` or
  `failed`, the last findings stay visible, and `/readyz` returns 503 until a clean run.
- **Read-only by design:** a ClusterRole with `get/list/watch` only, and no access to pods,
  secrets or configmaps ([deploy/rbac/analyzer.yaml](deploy/rbac/analyzer.yaml)).
- **Self-observability:** the analyzer exposes its own Prometheus metrics on `/metrics`.
- **Dashboard pages:** Overview, Findings (filterable), Finding detail (evidence, cost and a uPlot
  usage-vs-request chart for R001/R002), Workloads, Analytics, and Platform status. Resource
  findings link to the matching Grafana workload dashboard.
- **Multi-cluster switcher:** each analyzer watches one cluster. `PEER_CLUSTERS` lets the
  dashboard link to other instances. The views are not merged into one list.
- **Demo fixtures:** 9 deterministic workloads in [demo/](demo/) with their expected findings in
  [demo/expected-findings.yaml](demo/expected-findings.yaml).

## Why build this if OpenCost / KRR / Grafana already exist?

They exist and are good. This project does not claim to replace them.

| Tool | What it already does | Relevance here |
|---|---|---|
| **kube-prometheus-stack** | Helm chart bundling Prometheus Operator, Prometheus, Alertmanager, Grafana, node-exporter, kube-state-metrics, default dashboards and rules | The data layer this project builds on |
| **Grafana** | Dashboards over Prometheus time series | Kept for raw time-series investigation; weak at "ranked list of what is wrong, and why" |
| **OpenCost** (CNCF) | Cost allocation per namespace/workload from Prometheus data plus cloud or custom pricing | Reference for the cost model (allocation = max(request, usage)) |
| **Robusta KRR** | CLI that recommends CPU/memory requests from Prometheus history | Reference for rightsizing; a side-by-side comparison is planned but not done yet |
| **VPA recommender / Goldilocks** | Usage histograms and request recommendations via VPA objects | Needs VPA objects created in the cluster (write access); this project is read-only |

This project's angle: one ranked list across health, rightsizing and estimated cost, where every
finding explains itself.

## Tech stack

- **Backend:** Go 1.27, client-go (read-only), Prometheus `client_golang`, stdlib `net/http` and `log/slog`
- **Frontend:** React 19, TypeScript, Vite, React Router, uPlot, plain CSS
- **Metrics:** kube-prometheus-stack (Prometheus, kube-state-metrics, node-exporter, Grafana), metrics-server
- **Runtime:** kind (local), multi-stage Docker build on a distroless `nonroot` image, plain Kubernetes manifests

Why each choice was made: [docs/DECISIONS.md](docs/DECISIONS.md).

## How it works

```mermaid
flowchart LR
    K8s[Kubernetes API<br/>read-only] -->|list workloads| Runner
    Prom[Prometheus] -->|PromQL| Evidence
    Runner[runner<br/>analysis loop] --> Evidence[evidence builder<br/>+ R005 gate]
    Evidence --> Rules[rules<br/>R001-R004, R006]
    Rules --> Findings[findings<br/>rank, stable IDs, cost]
    Findings --> Snapshot[(in-memory snapshot)]
    Snapshot --> API[HTTP API]
    API --> UI[React dashboard]
    UI -.links.-> Grafana
```

Each run (default every 5 minutes) lists workloads from Kubernetes. Pods are resolved through
kube-state-metrics owner labels in Prometheus, not the pods API. The run then builds evidence per
container, applies the rules and stores the ranked result in memory. The API serves that
snapshot, so most endpoints don't query Prometheus per request. `/api/timeseries` does, with
fixed, parameterized queries; the browser never sends PromQL. Details and failure behaviour:
[docs/architecture.md](docs/architecture.md).

## Getting started

### Prerequisites

Docker, [kind](https://kind.sigs.k8s.io/) v0.33+, kubectl, Helm v4, Go 1.27 and Node.js (the
Dockerfile builds with Node 24). Tested on Ubuntu 26.04 with kind v0.33.0 / Kubernetes v1.37.0.

### 1. Cluster and monitoring stack

```bash
kind create cluster --name workload-analyzer --wait 180s
kubectl apply -k deploy/metrics-server            # HPA support (kind-only TLS flag)
kubectl create namespace monitoring
kubectl -n monitoring create secret generic grafana-admin \
  --from-literal=admin-user=admin --from-literal=admin-password="$(openssl rand -base64 24)"
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm install kps prometheus-community/kube-prometheus-stack --version 91.5.0 \
  -n monitoring -f deploy/prometheus/values.yaml --wait --timeout 10m

kubectl apply -k demo/                            # optional: demo workloads that trigger each rule
```

### 2a. Run locally (one binary serving API + dashboard)

```bash
kubectl -n monitoring port-forward svc/kps-kube-prometheus-stack-prometheus 9090:9090 &
(cd frontend && npm install && npm run build)
cd backend && CLUSTER_ID=workload-analyzer KUBE_CONTEXT=kind-workload-analyzer \
  CPU_CORE_HOUR_USD=0.0316 MEMORY_GIB_HOUR_USD=0.0042 PRICE_SOURCE="example only" \
  STATIC_DIR=$(pwd)/../frontend/dist go run ./cmd/analyzer
# open http://localhost:8080/
```

The prices above are example values, not a real quote. Leave them unset to turn cost estimates off.

### 2b. Or deploy in-cluster

```bash
docker build -f backend/Dockerfile -t k8s-workload-analyzer:local .   # from the repo root
kind load docker-image k8s-workload-analyzer:local --name workload-analyzer
kubectl apply -f deploy/rbac/analyzer.yaml         # namespace, ServiceAccount, read-only ClusterRole
kubectl apply -f deploy/analyzer/deployment.yaml   # Deployment + Service
kubectl -n analyzer port-forward svc/analyzer 8080:8080
```

### Check it

```bash
curl -s localhost:8080/healthz          # liveness
curl -s localhost:8080/readyz           # 200 only when the last run was fully clean
curl -s localhost:8080/api/findings     # ranked findings
curl -s localhost:8080/api/runs/latest  # latest analysis run
curl -s localhost:8080/api/clusters     # this cluster + configured peers
curl -s 'localhost:8080/api/timeseries?namespace=demo&workload=cpu-over-requested&container=c&metric=cpu&window=24h'
```

### Configuration

All configuration comes from environment variables
([backend/internal/config/config.go](backend/internal/config/config.go),
[backend/internal/cost/cost.go](backend/internal/cost/cost.go)):

| Variable | Default | Purpose |
|---|---|---|
| `CLUSTER_ID` | `kind-workload-analyzer` | Cluster label on every run and finding |
| `PROMETHEUS_URL` | `http://localhost:9090` | Prometheus HTTP API |
| `KUBECONFIG_PATH` | client-go default loading rules | Explicit kubeconfig path |
| `KUBE_CONTEXT` | current context | Kubeconfig context to use |
| `LISTEN_ADDR` | `127.0.0.1:8080` | HTTP bind address (the Docker image sets `0.0.0.0:8080`) |
| `STATIC_DIR` | unset (API only) | Built frontend to serve at `/` |
| `ANALYSIS_INTERVAL` | `5m` | Time between analysis runs |
| `PROMETHEUS_TIMEOUT` / `KUBERNETES_TIMEOUT` | `10s` | Per-call timeouts |
| `ANALYSIS_TIMEOUT` | `2m` | Timeout for one whole findings pass |
| `PEER_CLUSTERS` | unset | `id=url,id=url` links for the dashboard's cluster switcher |
| `CPU_CORE_HOUR_USD` / `MEMORY_GIB_HOUR_USD` | unset | Unit prices; both must be set to enable cost estimates |
| `PRICE_SOURCE` | unset | Where the prices come from, shown with each estimate |

The frontend reads `VITE_GRAFANA_URL` (default `http://localhost:3000`) for Grafana links; see
[frontend/.env.example](frontend/.env.example).

### Tests and tools

```bash
cd backend && go vet ./... && go test ./...   # all tests use fakes; no cluster needed
cd frontend && npm run build                  # type-check + production build

cd backend && go run ./cmd/verify             # print raw evidence for the demo/ fixtures (needs :9090)
go run ./cmd/loadtest -base http://localhost:8080 -concurrency 20 -duration 15s
```

Every command for building, running, multi-cluster setup and teardown is in
[docs/commands.md](docs/commands.md). Frontend hot-reload setup is in
[frontend/README.md](frontend/README.md).

## Project structure

```
backend/
  cmd/analyzer/     service entry point (config -> clients -> runner -> HTTP server)
  cmd/verify/       debug tool: raw evidence for demo fixtures
  cmd/loadtest/     concurrent GET load generator with latency percentiles
  internal/         config, promclient, k8sclient, evidence, rules, cost, findings, runner, httpserver, metrics
  Dockerfile        multi-stage build: frontend + backend -> distroless image
frontend/           React + Vite + TypeScript dashboard
deploy/             Prometheus values, metrics-server, RBAC, analyzer Deployments
demo/               deterministic test workloads + expected findings
learn/              Kubernetes fundamentals lab manifests
docs/               requirements, architecture, ADRs, threat model, runbook, performance, phase reports
```

## Limitations

- Cost figures are **estimates** from configurable unit prices, not a cloud invoice.
- Reducing a pod's request does **not** by itself reduce a cloud bill. Savings happen only if the
  freed capacity lets nodes be removed or avoided. See [docs/requirements.md](docs/requirements.md#4-cost-model).
- One analyzer instance per cluster. Multiple clusters are linked through the switcher, not
  merged into a single findings list.
- Findings are kept in memory only, with no history across restarts.
- No authentication: the API binds to loopback by default and is meant to be reached through
  `kubectl port-forward` ([docs/threat-model.md](docs/threat-model.md)).
- A laptop cluster that sleeps has gaps in history. Findings report data coverage, and R001/R002
  stay silent until coverage recovers.
- The KRR comparison planned in [docs/requirements.md](docs/requirements.md) has not been done yet.

## Documents

- [PHASES.md](PHASES.md): phases and progress log
- [AGENTS.md](AGENTS.md): rules for AI-assisted development
- [docs/requirements.md](docs/requirements.md): MVP, metrics, rules, cost model, demo workloads, findings contract
- [docs/architecture.md](docs/architecture.md): architecture, failure behaviour, dependencies
- [docs/DECISIONS.md](docs/DECISIONS.md): decisions and their status, linking to the [docs/decisions/](docs/decisions/) ADRs
- [docs/threat-model.md](docs/threat-model.md): threats and permissions
- [docs/performance.md](docs/performance.md): measured API latency, load test, resource usage under load
- [docs/kubernetes-fundamentals.md](docs/kubernetes-fundamentals.md): hands-on lab notes (Phase 1)
- [docs/runbook.md](docs/runbook.md): scripted demo, one section per success criterion
- [docs/commands.md](docs/commands.md): every command to build, run, verify and tear down the app
- [backend/README.md](backend/README.md): running and testing the Go backend
- [docs/reports/](docs/reports/): per-phase PDF write-ups
