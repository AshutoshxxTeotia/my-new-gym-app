# Module Status

**Last Updated**: 2026-06-12

## Frontend Web
**Status**: 🟡 `ready-for-review`
**Path**: `./frontend-web/`
**Stack**: React 18 + TypeScript, MUI, React Router v6, Axios, Vite
**Owner**: Ashu

**Progress**:
- [x] Folder & README created
- [ ] `package.json` + `tsconfig.json` initialized
- [ ] Pages scaffolded (Login, MemberDashboard, OwnerDashboard, Wallet, Visits, Profile)
- [ ] Auth service (JWT + axios interceptor)
- [ ] API service layer

**Blockers**: None
**Next Steps**: Initialize Vite project, scaffold pages

---

## Backend
**Status**: 🔴 `pending`
**Path**: `./backend/`
**Stack**: Node.js 18 + TypeScript, Express/NestJS, PostgreSQL 13+, Redis, TypeORM/Prisma, JWT
**Owner**: Ashu

**Progress**:
- [x] Folder & README created
- [ ] Project initialized (package.json, tsconfig)
- [ ] Auth module (signup, login, refresh)
- [ ] Wallet module (balance, recharge)
- [ ] OTP module (generate, validate, atomic deduction)
- [ ] Visits module
- [ ] Subscriptions module

**Blockers**: Database schema must come first
**Next Steps**: Initialize NestJS project, set up DB connection

---

## Mobile
**Status**: 🔴 `pending`
**Path**: `./mobile/`
**Stack**: React Native + TypeScript, React Navigation, NativeBase/Paper, AsyncStorage
**Owner**: Ashu

**Progress**:
- [x] Folder & README created
- [ ] React Native project initialized
- [ ] Navigation structure
- [ ] Screens scaffolded

**Blockers**: Blocked on backend API availability
**Next Steps**: Start after backend auth is done

---

## Database
**Status**: 🔴 `pending`
**Path**: `./database/`
**Stack**: PostgreSQL 13+, Redis, TypeORM migrations, AWS S3 backups
**Owner**: Ashu

**Core Tables**: users, otps, visits, subscriptions, wallets, transactions, gyms, notifications

**Progress**:
- [x] Folder & README created
- [ ] Schema SQL files
- [ ] Migration scripts
- [ ] Seed data
- [ ] Index definitions

**Blockers**: None
**Next Steps**: Write initial schema DDL, set up migrations

---

## AI Microservice
**Status**: 🔴 `pending`
**Path**: `./ai-microservice/`
**Stack**: FastAPI (Python 3.9+), PyTorch, scikit-learn, Pandas, Hugging Face, Uvicorn
**Owner**: Ashu

**Endpoints planned**: `/api/ai/recommendations`, `/api/ai/predictions/churn`, `/api/ai/predictions/visits`, `/api/ai/chatbot`

**Progress**:
- [x] README created
- [ ] FastAPI project initialized
- [ ] Recommendation endpoint
- [ ] Churn prediction model
- [ ] Chatbot endpoint

**Blockers**: Blocked on visit history data from backend
**Next Steps**: Start after backend visits API is stable

---

## DevOps
**Status**: 🔴 `pending`
**Path**: `./devops/`
**Stack**: Docker, Kubernetes (EKS/GKE), GitHub Actions, Terraform, Prometheus + Grafana
**Owner**: Ashu

**Progress**:
- [x] Folder & README created
- [ ] Dockerfiles for each service
- [ ] Docker Compose for local dev
- [ ] GitHub Actions CI/CD workflows (path-based)
- [ ] Kubernetes manifests
- [ ] Terraform IaC

**Blockers**: None (can start Dockerfiles once backend scaffolded)
**Next Steps**: Write Dockerfiles for backend + frontend

---

## Legend
- 🟢 `active` — Currently being developed
- 🟡 `ready-for-review` — Ready, awaiting review
- 🔵 `stable` — Completed and stable
- 🔴 `pending` — Not started
- ⚫ `blocked` — Blocked by dependency
