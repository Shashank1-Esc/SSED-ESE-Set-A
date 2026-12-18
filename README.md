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

# SET A — ESE Question Paper SSED (AI316B)

## Task: Deployment of Fullstack Applications in Kubernetes

| Particular | Details |
|---|---|
| Task | Deployment and Monitoring of an Online Bookstore |
| Duration | 3 Hours |
| Maximum Marks | 100 |
| Questions | 2 (50 marks each) |

## General Instructions

1. Attempt both questions. Both questions are based on the **same Online Bookstore application** supplied in the Set A starter project.
2. Use Minikube, Kind, or any available Kubernetes cluster.
3. Build and push application images to Docker Hub or another accessible container registry.
4. Use standard Kubernetes resources and YAML manifests. Do not use cloud-provider-specific services.
5. Use Ingress where available; otherwise use NodePort or `kubectl port-forward`.
6. Use the supplied React frontend, Node.js/Express backend, and PostgreSQL database as the application baseline.
7. You may modify the supplied source code and configuration to complete the tasks.
8. Submit source code, Dockerfiles, Kubernetes manifests, Prometheus configuration, Grafana dashboard export, screenshots, and a README containing URLs.
9. **Fork the Repository:** Before cloning the starter project, students must fork the official Set A repository into their own GitHub account.

10. **Clone Your Fork:** Clone the forked repository to your local system. Do not directly clone the instructor's original repository.

11. **Work on Your Fork:** Complete all tasks, including Dockerfiles, Kubernetes manifests, Prometheus configuration, Grafana dashboard exports, and documentation, within your forked repository.

12. **Commit and Push:** Commit your changes regularly with meaningful commit messages and push them to your forked GitHub repository.

13. **Create a Pull Request:** Once all tasks are completed, create a Pull Request (PR) from your forked repository to the original instructor repository.

14. **PR Documentation:** Include your name, university roll number, deployment details, application URL, and a summary of completed tasks in the Pull Request description.

15. **Final Submission:** Submit the following on Moodle:
    - GitHub repository URL (forked repository).
    - Pull Request URL.
    - Completed project source code and configuration files.
    - Screenshots and evidence of successful deployment and monitoring.
    - README.md containing setup instructions, application URLs, and verification steps.

**Important:** Submission through a GitHub Pull Request is mandatory. Submissions without a valid Pull Request will be considered incomplete.

---

# Q1. Containerization and Kubernetes Deployment of the Online Bookstore (50 Marks)

## Scenario

A university wants to deploy an Online Bookstore where students can browse books, view book details, and place demo orders.

The supplied starter application contains:

- **Frontend:** React with Vite.
- **Backend:** Node.js/Express REST API.
- **Database:** PostgreSQL.
- **API endpoints:** `/api/books`, `/api/orders`, `/health`, and `/metrics`.

Your task is to containerize the application and deploy it on Kubernetes.

### Part A — Docker Containerization (10 Marks)

1. Review the supplied frontend and backend source code.
2. Create or optimize Dockerfiles for the React frontend and Node.js backend.
3. Use a multi-stage build for the frontend and an appropriately optimized backend image.
4. Build and tag both images.
5. Push both images to Docker Hub or another accessible registry.
6. Ensure the backend receives its PostgreSQL connection string through environment variables.

### Part B — Kubernetes Deployment (30 Marks)

Create and apply Kubernetes manifests to deploy the application.

1. Create a Namespace named `bookstore`.
2. Create Deployments for frontend, backend, and PostgreSQL.
3. Create ClusterIP Services for backend and PostgreSQL.
4. Expose the frontend using Ingress or NodePort.
5. Create a ConfigMap for non-sensitive configuration such as database host, database name, and application port.
6. Create a Secret for PostgreSQL username and password.
7. Create a PVC for PostgreSQL data persistence.
8. Configure CPU and memory requests and limits for frontend and backend.
9. Configure liveness and readiness probes for the backend using `/health`.
10. Configure the application to use Kubernetes Service DNS for backend-to-database communication.
11. Verify that the frontend can retrieve the book catalogue and submit a demo order through the backend.

### Verification

- `kubectl get pods -n bookstore` shows the application Pods Running/Ready.
- `kubectl get svc -n bookstore` shows the expected Services.
- `kubectl get pvc -n bookstore` shows the database PVC Bound, where dynamic provisioning is available.
- The frontend is accessible through the configured URL or port-forward.
- The book catalogue loads and a demo order request returns a successful response.

### Q1 Deliverables

- Frontend and backend Dockerfiles.
- Docker image names and registry links.
- Namespace, Deployment, Service, ConfigMap, Secret, PVC, and Ingress/NodePort manifests.
- Screenshots or command output showing successful deployment.
- Application URL and test evidence for listing books and placing a demo order.

### Q1 Marking Scheme

| Component | Marks |
|---|---:|
| Frontend and backend Dockerfiles/builds | 6 |
| Image tagging and registry push | 4 |
| Namespace, Deployments and Services | 10 |
| ConfigMap and Secret | 4 |
| PostgreSQL PVC and persistence configuration | 4 |
| Ingress/NodePort and application connectivity | 4 |
| Resource requests/limits and health probes | 4 |
| Demonstration and deployment evidence | 4 |
| Documentation and submission quality | 4 |
| **Total** | **50** |

---

# Q2. Monitoring, Dashboarding and Alerting for the Online Bookstore (50 Marks)

## Scenario

The Online Bookstore has been deployed successfully. The university now wants to monitor application traffic, HTTP errors, and backend resource usage so that operational problems can be identified quickly.

Continue working with the **same Online Bookstore deployment from Q1**. Do not create a different application.

### Part A — Application Metrics and Prometheus (20 Marks)

1. Verify that the backend exposes Prometheus-compatible metrics at `/metrics`.
2. If required, instrument the backend using a Prometheus client library.
3. Ensure that the metrics include HTTP request counts and process/container metrics where available.
4. Configure Prometheus to scrape the backend Service in the `bookstore` Namespace.
5. Verify that the backend scrape target is `UP`.
6. Execute and explain these PromQL queries. Adjust label names only when your instrumentation uses different names.

**Query 1 — HTTP request rate**
```promql
sum(rate(http_requests_total[5m]))
```

**Query 2 — HTTP requests grouped by status code**
```promql
sum by (status_code) (http_requests_total)
```

**Query 3 — CPU usage for containers in the bookstore namespace**
```promql
sum(rate(container_cpu_usage_seconds_total{namespace="bookstore", container!="", container!="POD"}[5m]))
```

### Part B — Grafana Dashboard (15 Marks)

Connect Grafana to Prometheus and create a dashboard named **Online Bookstore Monitoring**.

Include the following panels:

1. HTTP request rate over time.
2. HTTP requests grouped by status code.
3. Backend CPU usage.
4. Backend Pod availability or readiness, if kube-state-metrics is available.

For each panel, provide a meaningful title, correct query, and suitable visualization.

### Part C — Alerting (10 Marks)

Create one Grafana alert rule:

- Alert condition: HTTP 5xx error rate exceeds 5% for 2 consecutive minutes.
- Use a minimum-traffic condition or explain how you avoid false alerts when no requests are being served.
- Configure an alert evaluation interval and a meaningful rule name.
- Demonstrate the alert rule using a controlled test condition or simulated metric if necessary. External email delivery is not required.

An example error-rate expression, if the relevant metric labels are available:

```promql
(
  sum(rate(http_requests_total{status_code=~"5.."}[5m]))
  /
  clamp_min(sum(rate(http_requests_total[5m])), 0.001)
) * 100
```

### Part D — Verification and Documentation (5 Marks)

1. Demonstrate the Prometheus target status.
2. Demonstrate all dashboard panels with collected data.
3. Show the configured alert rule and its evaluation status.
4. Submit the Prometheus configuration, Grafana dashboard JSON export, screenshots, and PromQL queries.

### Q2 Deliverables

- Backend metrics endpoint evidence.
- Prometheus scrape configuration.
- Three PromQL queries and their output screenshots.
- Grafana dashboard JSON export.
- Dashboard screenshots showing the required panels.
- Alert rule configuration and screenshot.
- Short README explaining how to reproduce the monitoring setup.

**Expected Outcome:** The deployed Online Bookstore is monitored through Prometheus, visualized in Grafana, and protected by an alert rule for elevated HTTP 5xx errors.

### Q2 Marking Scheme

| Component | Marks |
|---|---:|
| Backend metrics endpoint and instrumentation | 6 |
| Prometheus scrape configuration and target verification | 6 |
| Three PromQL queries and interpretation | 8 |
| Grafana data source and dashboard panels | 15 |
| Alert rule configuration and demonstration | 10 |
| Documentation and evidence | 5 |
| **Total** | **50** |

---

Best of Luck
