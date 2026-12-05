# FAULTIQ — Cloud Deployment & Kubernetes Guide

## 1. Local Docker Compose (Full Stack + PostgreSQL)
```bash
cp .env.example .env
# Optional: set ANTHROPIC_API_KEY in .env (works with deterministic fallback even without a key)
docker compose up --build
```
- Frontend: `http://localhost:3000`
- Backend API & Swagger: `http://localhost:8000/docs`
- Prometheus metrics: `http://localhost:8000/metrics`

## 2. Cloud Deployment (GKE / EKS / AKS + Managed PostgreSQL)
1. **Provision Managed PostgreSQL**: Cloud SQL (`db-f1-micro`) or AWS RDS (`db.t4g.micro`).
2. **Build & Push Images**:
   ```bash
   docker build -t <registry>/faultiq-backend:latest ./backend
   docker build -t <registry>/faultiq-frontend:latest ./frontend
   docker push <registry>/faultiq-backend:latest
   docker push <registry>/faultiq-frontend:latest
   ```
3. **Apply Restricted RBAC & Workloads** (scoped strictly to `faultiq-demo` namespace — never `cluster-admin`, never `pods/exec`):
   ```bash
   kubectl apply -f k8s/namespace.yaml
   kubectl apply -f k8s/rbac.yaml
   kubectl apply -f k8s/postgres.yaml
   kubectl apply -f k8s/backend.yaml
   kubectl apply -f k8s/frontend.yaml
   kubectl apply -f k8s/demo-app.yaml
   ```
4. **Optional Chaos Fault Job**:
   ```bash
   kubectl apply -f k8s/chaos-fault-job.yaml
   ```

## 3. Cloud Cost & Resource Profile
| Component | Sizing | Est. Monthly Cost |
|---|---|---|
| FastAPI Control Plane (2 replicas) | 0.5 vCPU, 512 MiB | ~$18–$24 |
| Managed PostgreSQL | 1 vCPU shared / 10 GB | ~$12–$15 |
| React Nginx Frontend (2 replicas) | 0.2 vCPU, 128 MiB | ~$5–$8 |
| **Total** | | **~$35–$47/month** |
