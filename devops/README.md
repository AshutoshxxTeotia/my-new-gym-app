# DevOps & Infrastructure Module

Docker, Kubernetes, CI/CD, and cloud deployment infrastructure for gym membership system.

## Project Structure

```
devops/
├── src/
│   ├── docker/
│   │   ├── Dockerfile.frontend
│   │   ├── Dockerfile.backend
│   │   ├── Dockerfile.ai
│   │   ├── docker-compose.yml        # Local development
│   │   └── docker-compose.prod.yml   # Production setup
│   ├── kubernetes/
│   │   ├── deployments/
│   │   │   ├── frontend.yaml
│   │   │   ├── backend.yaml
│   │   │   ├── ai-microservice.yaml
│   │   │   └── database.yaml
│   │   ├── services/
│   │   │   ├── frontend-service.yaml
│   │   │   ├── backend-service.yaml
│   │   │   └── ai-service.yaml
│   │   ├── configmaps/
│   │   │   └── app-config.yaml
│   │   ├── secrets/
│   │   │   └── app-secrets.yaml
│   │   ├── ingress/
│   │   │   └── ingress.yaml
│   │   └── kustomization.yaml
│   ├── terraform/        # Infrastructure as Code
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   ├── vpc.tf
│   │   ├── eks.tf        # or gke.tf
│   │   └── rds.tf
│   ├── monitoring/
│   │   ├── prometheus.yml
│   │   ├── grafana-dashboard.json
│   │   └── alerting-rules.yml
│   ├── scripts/
│   │   ├── deploy.sh
│   │   ├── rollback.sh
│   │   ├── backup.sh
│   │   └── health-check.sh
│   └── github-actions/
│       ├── ci.yml
│       ├── build-push.yml
│       ├── deploy-staging.yml
│       └── deploy-prod.yml
├── docs/                 # Module-specific documentation
│   ├── SETUP.md          # Local development setup
│   ├── DEPLOYMENT.md     # Deployment procedures
│   ├── CI_CD.md          # GitHub Actions workflows
│   ├── MONITORING.md     # Monitoring setup
│   └── TROUBLESHOOTING.md # Common issues
└── README.md             # This file
```

## Quick Start

### Local Development with Docker Compose:
```bash
cd src/docker
docker-compose up -d
# Services available at localhost:3000, localhost:8000, etc.
```

### Deploy to Kubernetes:
```bash
cd src/kubernetes
kubectl apply -f configmaps/
kubectl apply -f secrets/
kubectl apply -f deployments/
kubectl apply -f services/
kubectl apply -f ingress/
```

## Tech Stack
- **Containerization**: Docker
- **Orchestration**: Kubernetes (EKS/GKE)
- **CI/CD**: GitHub Actions
- **Infrastructure**: Terraform
- **Monitoring**: Prometheus + Grafana
- **Logging**: ELK or Cloud Logging
- **Cloud**: AWS/GCP

## Docker Images

### Frontend
- Base: Node.js 18
- Multi-stage build for optimization
- Nginx serving in production

### Backend
- Base: Node.js 18
- Health checks enabled
- Environment-based configuration

### AI Microservice
- Base: Python 3.9
- GPU support optional
- Model loading on startup

## Kubernetes Architecture

### Deployments
- `frontend` (2-3 replicas, auto-scaling)
- `backend` (2-3 replicas, auto-scaling)
- `ai-microservice` (1-2 replicas)
- `postgresql` (StatefulSet with PVC)
- `redis` (StatefulSet with PVC)

### Services
- Frontend: ClusterIP + Ingress
- Backend: ClusterIP
- AI: ClusterIP (backend access only)
- Database: ClusterIP (internal only)

## CI/CD Workflows

### On Push to Main
1. Lint & format check
2. Run tests
3. Build Docker images
4. Push to registry (ECR/Artifact Registry)

### On PR
1. Lint check
2. Tests (block merge if fail)
3. Code coverage report

### Deployment
- **Dev**: Auto-deploy on push to develop branch
- **Staging**: Manual trigger
- **Production**: Requires PR approval + manual trigger

## Environment Configuration

### ConfigMaps
```yaml
database_host: postgresql
redis_host: redis
backend_url: http://backend:8000
```

### Secrets (managed separately)
- Database credentials
- JWT secret
- API keys
- Third-party integrations

## Monitoring & Alerts

### Metrics Tracked
- API response times
- Error rates
- Database performance
- Container resource usage

### Dashboards
- System health (Grafana)
- API performance
- Database queries
- Container logs

## Deployment Checklist
- [ ] All tests passing
- [ ] Docker images built
- [ ] Kubernetes manifests updated
- [ ] Secrets configured
- [ ] Database migrations ready
- [ ] Backup taken
- [ ] Health checks passing
- [ ] Monitoring alerts configured

## Rollback Procedure
```bash
./scripts/rollback.sh <previous-version>
```

## Troubleshooting
See `TROUBLESHOOTING.md` for common issues and solutions.
