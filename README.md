# Online Bookstore — Kubernetes Deployment & Monitoring Solution (SSED AI316B Set A)

## Application & Registry URLs

| Component | URL / Reference |
|---|---|
| Backend Docker Image | `docker.io/techishashank/bookstore-backend:1.0.0` ([Docker Hub](https://hub.docker.com/r/techishashank/bookstore-backend)) |
| Frontend Docker Image | `docker.io/techishashank/bookstore-frontend:1.0.0` ([Docker Hub](https://hub.docker.com/r/techishashank/bookstore-frontend)) |
| Bookstore Frontend (Port-Forward) | `http://localhost:18080` (NodePort `30081` on cluster nodes) |
| Backend Health & Metrics (via Nginx / ClusterIP) | `http://backend.bookstore.svc.cluster.local:3000/health` & `/metrics` (`http://localhost:18080/metrics` via frontend proxy) |
| Prometheus UI | `http://localhost:19090` (`http://prometheus.monitoring.svc.cluster.local:9090`) |
| Grafana UI | `http://localhost:13000` (default credentials: `admin` / `admin`) |
| Grafana Dashboard | **Online Bookstore Monitoring** (`/d/online-bookstore-monitoring/online-bookstore-monitoring`) |

---

## Project Structure

- [backend/Dockerfile](backend/Dockerfile) — Optimized Node.js 20 Alpine production image (`npm install --omit=dev`).
- [backend/src/server.js](backend/src/server.js) — Express API (`/api/books`, `/api/orders`, `/health`, `/metrics`) with `prom-client` metrics and DB startup retry.
- [frontend/Dockerfile](frontend/Dockerfile) — Multi-stage build (`node:20-alpine` Vite build -> `nginx:1.27-alpine`).
- [frontend/nginx.conf](frontend/nginx.conf) — Serves React SPA and reverse-proxies `/api/` and `/metrics` to `http://backend:3000`.
- [docker-compose.yml](docker-compose.yml) — Local multi-container stack (`db`, `backend`, `frontend`).
- [k8s/](k8s/) — Kubernetes manifests (`00-namespace.yaml` through `08-hpa.yaml`) deploying into namespace `bookstore`.
- [prometheus/prometheus.yml](prometheus/prometheus.yml) — Prometheus scrape configuration for `bookstore-backend`, `kube-state-metrics`, `kubernetes-cadvisor`, and `prometheus`.
- [monitoring/k8s-monitoring.yaml](monitoring/k8s-monitoring.yaml) — Kubernetes manifests for Prometheus, `kube-state-metrics`, and Grafana in namespace `monitoring`.
- [monitoring/grafana-dashboard.json](monitoring/grafana-dashboard.json) — Exported JSON for the **Online Bookstore Monitoring** dashboard.
- [monitoring/grafana-alert-rule.yaml](monitoring/grafana-alert-rule.yaml) — Grafana Unified Alerting rule (`High HTTP 5xx Error Rate (>5%)`).
- [screenshots/](screenshots/) & [evidence/verification-output.txt](evidence/verification-output.txt) — Captured deployment and monitoring evidence.

---

## Q1 Setup & Verification Steps (Containerization & Kubernetes)

### 1. Build and Push Docker Images

```bash
docker build -t techishashank/bookstore-backend:1.0.0 -t techishashank/bookstore-backend:latest ./backend
docker build -t techishashank/bookstore-frontend:1.0.0 -t techishashank/bookstore-frontend:latest ./frontend
docker push techishashank/bookstore-backend:1.0.0
docker push techishashank/bookstore-frontend:1.0.0
```

### 2. Deploy to Kubernetes (`bookstore` namespace)

```bash
# If using Kind, optionally preload images:
kind load docker-image techishashank/bookstore-backend:1.0.0 --name ssed-cluster
kind load docker-image techishashank/bookstore-frontend:1.0.0 --name ssed-cluster

kubectl apply -f k8s/
kubectl rollout status deployment/postgres -n bookstore
kubectl rollout status deployment/backend -n bookstore
kubectl rollout status deployment/frontend -n bookstore
```

### 3. Verify Resources & Connectivity

```bash
kubectl get pods,svc,pvc,ingress,hpa -n bookstore
kubectl port-forward -n bookstore svc/frontend 18080:80
```

Test APIs through the frontend reverse proxy:

```bash
curl http://localhost:18080/api/books
curl -X POST -H "Content-Type: application/json" -d '{"bookIds":[1]}' http://localhost:18080/api/orders
```

![Campus Bookstore Frontend](screenshots/01_bookstore_frontend.png)

---

## Q2 Setup & Verification Steps (Prometheus, Grafana & Alerting)

### 1. Deploy Monitoring Stack (`monitoring` namespace)

```bash
kubectl create namespace monitoring --dry-run=client -o yaml | kubectl apply -f -
kubectl create configmap prometheus-config --from-file=prometheus.yml=prometheus/prometheus.yml -n monitoring --dry-run=client -o yaml | kubectl apply -f -
kubectl create configmap grafana-dashboard-bookstore --from-file=online-bookstore-monitoring.json=monitoring/grafana-dashboard.json -n monitoring --dry-run=client -o yaml | kubectl apply -f -
kubectl create configmap grafana-alerting --from-file=alerts.yaml=monitoring/grafana-alert-rule.yaml -n monitoring --dry-run=client -o yaml | kubectl apply -f -
kubectl apply -f monitoring/k8s-monitoring.yaml
```

Port-forward Prometheus and Grafana:

```bash
kubectl port-forward -n monitoring svc/prometheus 19090:9090
kubectl port-forward -n monitoring svc/grafana 13000:3000
```

### 2. Prometheus Targets & Metrics Verification

Backend `/metrics` exposes `http_requests_total{method, route, status_code}` along with Node.js process metrics via `prom-client`. All scrape targets (`bookstore-backend`, `kube-state-metrics`, `kubernetes-cadvisor`, and `prometheus`) report **`UP`**:

![Prometheus Targets](screenshots/02_prometheus_targets.png)

### 3. PromQL Queries & Explanations

1. **HTTP request rate:**
   ```promql
   sum(rate(http_requests_total[5m]))
   ```
   Computes the per-second rate of HTTP requests averaged over a 5-minute window across all methods, routes, and status codes.
   ![PromQL Query 1](screenshots/03_promql_q1_request_rate.png)

2. **HTTP requests grouped by status code:**
   ```promql
   sum by (status_code) (http_requests_total)
   ```
   Aggregates total cumulative HTTP requests partitioned by `status_code` (`200`, `201`, `500`), enabling immediate visibility into successful vs. failing responses.
   ![PromQL Query 2](screenshots/04_promql_q2_status_code.png)

3. **Container CPU usage in the `bookstore` namespace:**
   ```promql
   sum(rate(container_cpu_usage_seconds_total{namespace="bookstore", container!="", container!="POD"}[5m]))
   ```
   Computes total CPU core usage rate (cores/sec) across active application containers (`backend`, `frontend`, `postgres`) in the `bookstore` namespace while excluding pause (`POD`) containers.
   ![PromQL Query 3](screenshots/05_promql_q3_container_cpu.png)

### 4. Grafana Dashboard — *Online Bookstore Monitoring*

Provisioned from [monitoring/grafana-dashboard.json](monitoring/grafana-dashboard.json) with 4 panels:
1. **HTTP Request Rate Over Time** (`sum(rate(http_requests_total[5m]))`)
2. **HTTP Requests Grouped by Status Code** (`sum by (status_code) (http_requests_total)`)
3. **Backend & Namespace Container CPU Usage** (`sum(rate(container_cpu_usage_seconds_total{namespace="bookstore", container!="", container!="POD"}[5m])) by (container)`)
4. **Backend Pod Availability / Readiness** (`sum(kube_pod_status_ready{namespace="bookstore", condition="true", pod=~"backend-.*"})`)

![Grafana Dashboard](screenshots/06_grafana_dashboard.png)

### 5. Grafana Alert Rule — *High HTTP 5xx Error Rate (>5%)*

Configured in [monitoring/grafana-alert-rule.yaml](monitoring/grafana-alert-rule.yaml):
- **Error Rate Query (`A`):** `(sum(rate(http_requests_total{status_code=~"5.."}[5m])) or vector(0)) / clamp_min(sum(rate(http_requests_total[5m])), 0.001) * 100`
- **Minimum-Traffic Guard (`B`):** `sum(rate(http_requests_total[5m])) or vector(0)`
- **Condition (`E`):** `$C > 5 && $D >= 0.05` (triggers only when 5xx error rate exceeds 5% **and** total traffic is at least `0.05 req/s`, preventing false alerts during idle/zero-traffic periods).
- **Evaluation Interval:** `30s` | **Pending Period (`for`):** `2m` (2 consecutive minutes).

Controlled test verification (sending invalid `POST /api/books` payloads alongside normal `GET /api/books` traffic for >2 minutes) transitioned the rule from `Normal` -> `Pending` -> `Firing`:

![Grafana Alert Rule Firing](screenshots/07_grafana_alert_rule.png)
![Grafana Alert List](screenshots/08_grafana_alert_list.png)

---
