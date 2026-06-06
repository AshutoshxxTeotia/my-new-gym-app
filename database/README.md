# Database Module

PostgreSQL schemas, migrations, and data management for gym membership system.

## Project Structure

```
database/
├── src/
│   ├── migrations/       # TypeORM/Alembic migrations
│   │   ├── 001_init.sql
│   │   ├── 002_add_indices.sql
│   │   └── ...
│   ├── schemas/          # Schema definitions
│   │   ├── users.sql
│   │   ├── otps.sql
│   │   ├── visits.sql
│   │   ├── subscriptions.sql
│   │   ├── wallets.sql
│   │   ├── transactions.sql
│   │   ├── gyms.sql
│   │   └── notifications.sql
│   ├── seeds/            # Test data
│   │   ├── seed_users.sql
│   │   ├── seed_gyms.sql
│   │   └── seed_subscriptions.sql
│   ├── procedures/       # Stored procedures
│   │   ├── deduct_credits.sql
│   │   ├── validate_subscription.sql
│   │   └── log_visit.sql
│   └── indices/          # Performance indices
│       └── create_indices.sql
├── docs/                 # Module-specific documentation
│   ├── SCHEMA.md         # Complete schema reference
│   ├── MIGRATIONS.md     # Migration guide
│   ├── BACKUP.md         # Backup & restore procedures
│   └── PERFORMANCE.md    # Optimization notes
├── docker-compose.yml    # Local PostgreSQL setup
├── init.sql              # Initial setup script
├── backup/               # Backup files (gitignored)
└── README.md             # This file
```

## Quick Start

### Using Docker:
```bash
docker-compose up -d
```

### Using Local PostgreSQL:
```bash
createdb gym_app
psql gym_app < src/schemas/*.sql
psql gym_app < src/migrations/*.sql
```

## Tech Stack
- PostgreSQL 13+
- TypeORM (from backend)
- Redis for caching
- AWS S3 for backups

## Core Tables

### Users
- id, name, phone (unique), email, passwordHash, role, createdAt, updatedAt

### OTPs
- id, userId (FK), code, expiresAt, used, attemptCount, createdAt

### Visits
- id, userId (FK), gymId (FK), timestamp, creditDeducted, status

### Subscriptions
- id, userId (FK), gymId (FK), planType, startDate, endDate, status

### Wallets
- id, userId (FK), balance, lastRechargeDate, updatedAt

### Transactions
- id, userId (FK), type, amount, description, referenceId, timestamp

### Gyms
- id, name, ownerUserId (FK), location, capacity, createdAt

### Notifications
- id, userId (FK), type, message, read, createdAt

## Key Indices
- `users(phone)` - Login lookup
- `visits(userId, timestamp)` - History queries
- `otps(userId, expiresAt)` - OTP validation
- `subscriptions(userId, status)` - Active subscriptions

## Running Migrations

```bash
npm run migrate:up      # Apply migrations
npm run migrate:down    # Rollback migrations
npm run migrate:create  # Create new migration
```

## Backup & Restore

### Backup:
```bash
pg_dump gym_app > backup_$(date +%Y%m%d).sql
```

### Restore:
```bash
psql gym_app < backup_20240101.sql
```

## Performance Optimization
- Regular VACUUM/ANALYZE
- Connection pooling
- Query optimization
- Index maintenance

## Data Integrity
- Foreign key constraints enabled
- Check constraints on statuses
- Unique constraints on critical fields
- Triggers for audit trails
