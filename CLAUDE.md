# Gym App — Claude Code Project Guide

## What This App Does
Credit-based gym membership platform. Members buy credit packs; each gym visit deducts credits via a 6-digit OTP flow (member generates OTP → gym owner validates → credit deducted atomically). No forced monthly reset.

## Module Map
| Module | Path | Stack | Status |
|--------|------|-------|--------|
| Frontend Web | `frontend-web/` | React 18 + TS, MUI, Vite | 🟡 ready-for-review |
| Backend API | `backend/` | Node.js 18 + TS, Express/NestJS, PostgreSQL, Redis | 🔴 pending |
| Mobile | `mobile/` | React Native + TS, React Navigation | 🔴 pending |
| Database | `database/` | PostgreSQL 13+, Redis, TypeORM migrations | 🔴 pending |
| AI Microservice | `ai-microservice/` | FastAPI, PyTorch, scikit-learn, Hugging Face | 🔴 pending |
| DevOps | `devops/` | Docker, Kubernetes, GitHub Actions, Terraform | 🔴 pending |

## Key Docs
- [Architecture & Data Flows](./docs/ARCHITECTURE.md) — OTP check-in flow, AI recommendations, API design, branching strategy
- [Module Status](./docs/MODULE_STATUS.md) — per-module progress
- [Current Sprint](./docs/CURRENT_SPRINT.md) — active tasks
- [Daily Log](./docs/DAILY_LOG.md) — session-by-session work log

## Core Data Flow (OTP Check-in)
```
Member: POST /api/otp/generate → Redis stores 6-digit code (3 min TTL)
Owner:  POST /api/otp/validate → validate → atomic credit deduction → log visit → notify member
```

## Auth
- JWT: access token (1h, LocalStorage) + refresh token (7d, HttpOnly cookie)
- Roles: `member`, `owner`, `admin`
- Auto-refresh via axios interceptor

## Branching Convention
```
feature/<module>-<feature>   e.g. feature/backend-auth, feature/frontend-dashboard
bugfix/<module>-<desc>       e.g. bugfix/backend-otp-validation
```
One module per branch. CI/CD uses path-based triggers — only the changed module rebuilds.

## Working Conventions
- Tracking files live in `docs/` — update them as work progresses
- Date format: `YYYY-MM-DD`
- Module status values: `active` 🟢 | `ready-for-review` 🟡 | `stable` 🔵 | `pending` 🔴 | `blocked` ⚫
- Hooks auto-load `DAILY_LOG.md`, `MODULE_STATUS.md`, and `CURRENT_SPRINT.md` at session start

---
*Last updated: 2026-06-12*
