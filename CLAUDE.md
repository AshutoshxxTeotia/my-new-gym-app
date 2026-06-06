# Gym App Project Documentation

## Project Overview
Main gym app workspace containing multiple modules:
- **frontend-web**: Web application for the gym platform
- **backend**: API and backend services (to be added)
- **mobile**: Mobile app (to be added)
- **database**: Database schemas and migrations (to be added)

## Quick Links
- [Daily Work Log](./docs/DAILY_LOG.md)
- [Module Status](./docs/MODULE_STATUS.md)
- [Current Sprint](./docs/CURRENT_SPRINT.md)
- [Architecture Notes](./docs/ARCHITECTURE.md)

## Project Structure
```
my new gym app/
├── frontend-web/          # Web frontend
├── backend/               # Backend API (TBD)
├── mobile/                # Mobile app (TBD)
├── .claude/               # Claude Code configuration
│   ├── module-tracking/   # Per-module tracking files
│   └── project-status.md  # Overall project status
└── docs/                  # Project documentation
```

## Working with This Project
1. **Before each session**: Claude will read daily tracking files
2. **During work**: Update relevant module tracking files
3. **End of session**: Files auto-updated with completion status
4. **Next session**: Hooks load context automatically

## Conventions
- All tracking files in `/docs/` and `.claude/module-tracking/`
- Date format: YYYY-MM-DD for all logs
- Module files follow pattern: `{MODULE}_tracking.md`
- Status values: `in-progress`, `completed`, `blocked`, `pending`

---
*Last updated: 2026-06-06 via automated setup*
