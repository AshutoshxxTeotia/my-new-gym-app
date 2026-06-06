# System Architecture - Gym Membership App

**Last Updated**: 2026-06-06

## Project Overview

Credit-based gym membership system with flexible usage (no forced monthly reset). Multi-module architecture enabling independent development and deployment of frontend, backend, AI, and mobile services.

## System Architecture Diagram

```
┌─────────────────────────────────────────────────────┐
│                   USER INTERFACES                    │
├──────────────────┬──────────────────┬───────────────┤
│  Web (React)     │  Mobile (RN)     │  Admin Portal │
│  frontend-web/   │  mobile/         │  (Future)     │
└────────┬─────────┴──────────┬───────┴───────────────┘
         │                    │
         └────────┬───────────┘
                  │ Axios + JWT
         ┌────────▼─────────┐
         │  Backend API     │
         │  (Node.js +TS)   │
         │  backend/        │
         └────┬───────┬─────┘
              │       │
         ┌────▼────┐  │  ┌─────────────────┐
         │PostgreSQL  │  │ Redis Cache     │
         │database/  │  │ (Sessions, OTP) │
         └──────────┘  └─────────────────┘
         
    ┌─────────────────────────────┐
    │ AI Microservice (FastAPI)   │
    │ ai-microservice/            │
    │ - Recommendations           │
    │ - Predictions               │
    │ - Chatbot                   │
    └─────────────────────────────┘

┌─────────────────────────────────────────────────────┐
│         DevOps & Infrastructure (devops/)           │
│  Docker | Kubernetes | GitHub Actions | Terraform  │
└─────────────────────────────────────────────────────┘
```

## Technology Stack (Finalized)

### Frontend Web
- **Framework**: React 18+ with TypeScript
- **UI Library**: Material UI (MUI)
- **Routing**: React Router v6
- **HTTP Client**: Axios
- **State**: React Context + LocalStorage
- **Build**: Vite

### Backend API
- **Runtime**: Node.js 18+ with TypeScript
- **Framework**: Express or NestJS
- **Database**: PostgreSQL 13+
- **Cache**: Redis
- **ORM**: TypeORM or Prisma
- **Auth**: JWT (access + refresh tokens)
- **Testing**: Jest

### AI Microservice
- **Framework**: FastAPI (Python 3.9+)
- **ML**: PyTorch, scikit-learn, Pandas
- **NLP**: Hugging Face Transformers
- **Server**: Uvicorn
- **Testing**: Pytest

### Mobile
- **Framework**: React Native with TypeScript
- **Navigation**: React Navigation
- **UI**: NativeBase or React Native Paper
- **Storage**: AsyncStorage
- **Testing**: Jest + React Native Testing Library

### Database
- **Primary**: PostgreSQL 13+
- **Cache**: Redis
- **Storage**: AWS S3
- **Migrations**: TypeORM/Alembic

### DevOps
- **Containerization**: Docker + Docker Compose
- **Orchestration**: Kubernetes (EKS/GKE)
- **CI/CD**: GitHub Actions
- **IaC**: Terraform
- **Monitoring**: Prometheus + Grafana
- **Cloud**: AWS or GCP

## Module Structure

### 1. Frontend Web (`frontend-web/`)
**Responsibility**: Web UI for members and gym owners

**Key Pages**:
- Login/Signup authentication
- Member Dashboard (credits, subscription, OTP generation)
- Gym Owner Dashboard (member list, OTP validation, ledger)
- Wallet (balance and recharge)
- Visits (check-in history)
- Profile settings

**Integration**: 
- REST API calls to Backend via Axios
- JWT token stored in LocalStorage
- Real-time notifications (polling/WebSocket)

### 2. Backend API (`backend/`)
**Responsibility**: Core business logic and API server

**Endpoints**:
- `/api/auth/*` - Authentication (signup, login, refresh)
- `/api/users/*` - User management
- `/api/wallet/*` - Credit balance and recharge
- `/api/otp/*` - OTP generation and validation
- `/api/visits/*` - Check-in history and logging
- `/api/subscriptions/*` - Subscription management
- `/api/notifications/*` - Alerts and notifications

**Key Features**:
- OTP check-in flow with 2-3 minute expiry
- Credit deduction on valid check-in
- Subscription validation
- Notification system
- Transaction ledger

### 3. AI Microservice (`ai-microservice/`)
**Responsibility**: Machine learning and intelligent features

**Endpoints**:
- `/api/ai/recommendations` - Personalized suggestions
- `/api/ai/predictions/churn` - Churn probability
- `/api/ai/predictions/visits` - Visit forecasting
- `/api/ai/chatbot` - Chat support
- `/api/ai/analytics/*` - Analytics and insights

**Features**:
- Member behavior analysis
- Workout time recommendations
- Churn risk predictions
- FAQ chatbot
- Gym capacity optimization

### 4. Mobile (`mobile/`)
**Responsibility**: Native iOS/Android experience

**Screens**:
- Authentication (login/signup)
- Member/Owner dashboards
- Wallet management
- Visit history
- Profile settings
- Offline support

**Code Reuse**: Shares API services and types with web frontend

### 5. Database (`database/`)
**Responsibility**: Schema definitions and migrations

**Core Tables**:
- `users` - Member and gym owner profiles
- `otps` - One-time passwords for check-in
- `visits` - Visit logs with timestamps
- `subscriptions` - Subscription tracking
- `wallets` - Credit balances
- `transactions` - Transaction history
- `gyms` - Gym information
- `notifications` - User alerts

**Caching Strategy**:
- User sessions in Redis (24h TTL)
- Active OTPs in Redis (3-5 min TTL)
- User credits cached after deduction
- Gym member lists cached hourly

### 6. DevOps & Infrastructure (`devops/`)
**Responsibility**: Deployment, CI/CD, monitoring

**Components**:
- Docker files for all services
- Kubernetes manifests (deployments, services, ingress)
- GitHub Actions workflows (CI/CD)
- Terraform infrastructure code
- Monitoring and alerting setup

**Environments**:
- Development: Docker Compose local
- Staging: Single-node Kubernetes cluster
- Production: Multi-node Kubernetes cluster with HA

## Data Flow - OTP Check-in

```
1. Member clicks "Generate OTP" in app
   ├─ Frontend sends POST /api/otp/generate
   ├─ Backend generates 6-digit code + random token
   ├─ Store in Redis (3 min expiry, one-time use)
   └─ Return OTP and token to member

2. Gym owner enters OTP
   ├─ Frontend sends POST /api/otp/validate with OTP + memberPhone
   ├─ Backend validates OTP exists and not expired
   ├─ Check member has sufficient credits
   ├─ Deduct credit from wallet (atomic transaction)
   ├─ Log visit to database with timestamp
   ├─ Mark OTP as used in Redis
   ├─ Update Redis cache for member credits
   └─ Return success response

3. Member notified
   ├─ Backend sends notification via webhook/polling
   ├─ Frontend displays check-in confirmation
   └─ Wallet balance updated in real-time
```

## Data Flow - AI Recommendations

```
1. Scheduled job (hourly/daily)
   ├─ AI service fetches visit history from Backend
   ├─ Analyzes member patterns (frequency, time, duration)
   ├─ Trains/updates ML models
   └─ Caches predictions

2. Member views dashboard
   ├─ Frontend requests GET /api/recommendations
   ├─ Backend calls AI service
   ├─ AI service returns cached or fresh predictions
   ├─ Backend returns personalized recommendations
   └─ Frontend displays suggestions

3. Recommendations include
   ├─ Optimal workout times
   ├─ Equipment suggestions
   ├─ Fitness goals guidance
   └─ Predicted visit frequency
```

## API Design

### Request Format
```json
{
  "method": "POST",
  "url": "/api/users/123/wallet/recharge",
  "headers": {
    "Authorization": "Bearer <JWT_TOKEN>",
    "Content-Type": "application/json"
  },
  "body": {
    "amount": 1000,
    "paymentMethodId": "pm_123"
  }
}
```

### Response Format
```json
{
  "success": true,
  "data": {
    "walletId": "w_123",
    "balance": 5000,
    "lastUpdated": "2024-01-01T12:00:00Z"
  },
  "timestamp": "2024-01-01T12:00:00Z"
}
```

### Error Response
```json
{
  "success": false,
  "error": {
    "code": "INSUFFICIENT_CREDITS",
    "message": "Member has insufficient credits for check-in",
    "details": { "required": 50, "available": 30 }
  },
  "timestamp": "2024-01-01T12:00:00Z"
}
```

## Authentication & Authorization

### JWT Token Structure
```
Header: { "alg": "HS256", "typ": "JWT" }
Payload: {
  "userId": "u_123",
  "role": "member" | "owner" | "admin",
  "iat": 1640000000,
  "exp": 1640003600,  // 1 hour
  "sub": "user_auth"
}
Signature: HMAC-SHA256
```

### Token Management
- **Access Token**: 1 hour expiry (stored in LocalStorage)
- **Refresh Token**: 7 days expiry (stored in HttpOnly cookie)
- **Refresh Flow**: Automatic via axios interceptor
- **Logout**: Clear tokens and Redis session

### Role-Based Access Control
- **Member**: Can generate OTP, view own wallet/visits
- **Gym Owner**: Can validate OTPs, view member ledger
- **Admin**: Full system access

## Performance SLAs

| Metric | Target |
|--------|--------|
| API Response (p99) | < 1 second |
| Database Query (p99) | < 100ms |
| OTP Generation | < 500ms |
| Credit Deduction | < 100ms (atomic) |
| Page Load (web) | < 2 seconds |
| AI Prediction | < 5 seconds |
| System Uptime | 99.9% |

## Repository & Deployment Strategy

### Monorepo Structure (Current)
This project uses a **monorepo structure** with all modules (frontend-web, backend, mobile, database, ai-microservice, devops) in a single Git repository.

**Key Decision (2026-06-06)**: 
- ✅ Keep monorepo structure for development simplicity and code sharing
- ✅ Containerize each module independently (separate Dockerfiles)
- ✅ Deploy modules as **independent services** using Docker + Docker Compose or Kubernetes
- ✅ Each module can be built, tested, and deployed independently despite single repo
- **Future Option**: Can migrate to separate repos if team/scaling demands require (not mandatory)

**Benefits of Current Approach**:
- Single source of truth for the entire system
- Easier cross-module refactoring and shared utilities
- Atomic commits for coordinated changes
- Simpler initial setup and CI/CD configuration
- Can transition to microservices architecture without restructuring GitHub

**Deployment Independence**:
Each module has:
- Own `Dockerfile` in its directory
- Own build/test scripts
- Own CI/CD triggers (path-based in GitHub Actions)
- Can deploy separately without affecting other services

## Deployment Pipeline

```
Feature Branch → PR → Tests Pass → Merge to Main
                                      ↓
                  Detect Changed Modules (git diff)
                                      ↓
              Build Docker Images (only changed services)
                                      ↓
                  Push to Container Registry (ECR)
                                      ↓
                  Update Kubernetes Manifests
                                      ↓
                    Deploy Changed Services
                                      ↓
                   Smoke Tests + Health Checks
```

**Path-Based CI/CD**:
- Changes in `frontend-web/` → Build & deploy frontend only
- Changes in `backend/` → Build & deploy backend only
- Changes in `ai-microservice/` → Build & deploy AI only
- Changes in `database/` → Run migrations before other deployments
- Changes in `devops/` → Update infrastructure

**Result**: Each module deploys independently; failures in one don't block others

## Monitoring & Observability

### Key Metrics
- API response time distribution
- Error rate by endpoint
- Database connection pool usage
- Cache hit rates
- Memory/CPU per container
- Request rate by endpoint

### Alerts
- Error rate > 1%
- Latency p99 > 1 second
- Database pool exhaustion
- Low disk space
- Service down/crashing

### Dashboards
- System health overview
- API performance by endpoint
- Database performance
- Container resource usage
- Real-time error tracking

## Security & Compliance

- [ ] Password hashing with bcrypt
- [ ] Input validation on all endpoints
- [ ] HTTPS/TLS for all communications
- [ ] CORS properly configured
- [ ] Rate limiting on auth endpoints
- [ ] SQL injection prevention (parameterized queries)
- [ ] XSS protection in frontend
- [ ] CSRF protection for state-changing operations
- [ ] Audit logging of critical actions
- [ ] Data encryption at rest

---

**Next Review**: 2026-07-06 (after Phase 1 completion)

## Branching Strategy (Per-Module Branches)

### Branch Naming Convention
Create separate branches for each module to keep changes isolated:

```
main                              # Stable, production-ready
├── feature/frontend-nav          # Frontend changes only
├── feature/backend-auth          # Backend changes only
├── feature/mobile-ui             # Mobile changes only
├── feature/ai-recommendations    # AI service changes only
├── bugfix/database-migration     # Database fixes
└── devops/k8s-config            # Infrastructure changes
```

### Naming Pattern
```
<type>/<module>-<feature>

Examples:
- feature/frontend-login-page
- feature/backend-wallet-api
- feature/mobile-navigation
- feature/ai-churn-model
- bugfix/backend-otp-validation
- devops/docker-optimization
- ci/github-actions-setup
```

### Workflow
1. Create branch for **one module** at a time
   ```bash
   git checkout -b feature/frontend-dashboard
   ```

2. Make all changes in that module's directory only
   ```
   frontend-web/src/pages/Dashboard.tsx  ✅
   frontend-web/src/components/...       ✅
   backend/...                           ❌ Don't mix!
   ```

3. Commit with module context
   ```bash
   git commit -m "feat(frontend): add dashboard with credit display"
   ```

4. Push and create PR
   ```bash
   git push origin feature/frontend-dashboard
   ```

5. **Path-based CI/CD automatically detects changes**:
   - Only builds `frontend-web/` Docker image
   - Other modules untouched
   - Faster builds and deployments

### Advantages of This Approach
- ✅ **Clear scope**: One branch = one module's changes
- ✅ **Easy review**: Reviewers see only relevant code
- ✅ **Independent deployments**: PR for frontend doesn't block backend
- ✅ **Easier rollback**: Revert one module without affecting others
- ✅ **Parallel work**: Multiple developers on different modules simultaneously
- ✅ **Better CI/CD**: Only changed modules run tests and rebuild

### Multi-Module Changes (When Necessary)
If a change requires updates across multiple modules (e.g., API contract change):
1. Still keep ONE branch per PR
2. Update all affected modules in that branch
3. Document in PR why multi-module change is needed
4. Request reviews from multiple module teams

**Example**: 
```
feature/api-v2-migration
├── backend/src/api/v2/...      # New API endpoints
├── frontend-web/src/api/...    # Updated API client
├── mobile/src/api/...          # Updated API client
└── ai-microservice/client.py   # Updated AI service client
```

### Protection Rules
In GitHub repository settings:
- Require at least 1 approval before merge
- Require CI status checks to pass
- Dismiss stale reviews when new commits pushed
- Require branches to be up to date with `main` before merging

---
**Branching Strategy Updated**: 2026-06-06
