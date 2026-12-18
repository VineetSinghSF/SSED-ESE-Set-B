# SSED (AI316B) ESE - Set B: Online Food Ordering System

Campus Eats (Angular + Spring Boot + MySQL) deployed on Docker Desktop Kubernetes (kind, v1.36.1) with Prometheus and Grafana.

- Forked Repository: https://github.com/VineetSinghSF/SSED-ESE-Set-B
- Backend Image: vineetsingh7457/food-ordering-backend:1.0.0 (sha256:cf42caec1303cdc06b6d4f5072524efabd915a2782587f13c29e658fce62982d)
- Frontend Image: vineetsingh7457/food-ordering-frontend:1.0.0 (sha256:f5af8b0329768b71771325eacf8c46e60490423d00f3655236f27330a4015c15)

## Q1: Containerization & Kubernetes (food-ordering namespace)
Multi-stage Dockerfiles: backend/Dockerfile (Spring Boot 3.3.5, env-var DB config) and frontend/Dockerfile (Angular + Nginx).
Manifests: k8s/00-namespace.yaml through k8s/06-frontend.yaml (ConfigMap food-ordering-config, Secret mysql-secret, PVC mysql-pvc 1Gi hostpath, ClusterIP mysql:3306 & backend:8080 with /health probes + requests/limits, NodePort frontend 80:30080). k8s/07-ingress.yaml is unused (NodePort + port-forward used).

    kubectl apply -f k8s\00-namespace.yaml -f k8s\01-configmap.yaml -f k8s\02-secret.yaml -f k8s\03-database-pvc.yaml -f k8s\04-database.yaml -f k8s\05-backend.yaml -f k8s\06-frontend.yaml
    kubectl get all,pvc,cm,secret -n food-ordering
    kubectl port-forward svc/frontend 8080:80 -n food-ordering

URLs & Endpoints:
- UI: http://localhost:8080 (NodePort 30080)
- GET /api/menu, GET /api/health, POST /api/orders, GET /actuator/prometheus

## Q2: Monitoring, Dashboarding & Alerting (monitoring namespace)
See monitoring/README.md for full reproduction steps.
- Prometheus: http://localhost:9090 (scrapes http://backend.food-ordering.svc.cluster.local:8080/actuator/prometheus, UP)
- Grafana: http://localhost:3000 (admin / admin)
- Dashboard JSON: monitoring/food-ordering-dashboard.json (Food Ordering Application Performance; Panel 4 uses up{job="food-ordering-spring"} as kube-state-metrics is absent)
- Alert rule: High P95 HTTP Response Latency (IS ABOVE 1 s, For 2m, min traffic > 0.05 req/s, No Data OK/Normal)

PromQL Queries:
1. sum(rate(http_server_requests_seconds_count[5m])) - total HTTP requests/sec (5m window)
2. histogram_quantile(0.95, sum by (le) (rate(http_server_requests_seconds_bucket[5m]))) - 95th percentile HTTP latency in seconds (5m)
3. sum(rate(http_server_requests_seconds_count{status=~"5.."}[5m])) - HTTP 5xx error rate/sec (empty when zero errors; Panel 3 appends "or vector(0)" to show 0 req/s)

## Screenshots (screenshots/)
fig01_docker_images.png through fig12_grafana_alert.png
