# Backend Module

Node.js + TypeScript API server for gym membership system.

## Project Structure

```
backend/
├── src/
│   ├── controllers/      # Route handlers
│   │   ├── authController.ts
│   │   ├── walletController.ts
│   │   ├── otpController.ts
│   │   ├── visitsController.ts
│   │   └── subscriptionController.ts
│   ├── services/         # Business logic
│   │   ├── authService.ts
│   │   ├── walletService.ts
│   │   ├── otpService.ts
│   │   ├── visitsService.ts
│   │   └── subscriptionService.ts
│   ├── models/           # Database entities (TypeORM/Prisma)
│   │   ├── User.ts
│   │   ├── OTP.ts
│   │   ├── Visit.ts
│   │   ├── Subscription.ts
│   │   ├── Wallet.ts
│   │   └── Gym.ts
│   ├── routes/           # Express routes
│   │   ├── authRoutes.ts
│   │   ├── walletRoutes.ts
│   │   ├── otpRoutes.ts
│   │   ├── visitsRoutes.ts
│   │   └── subscriptionRoutes.ts
│   ├── middleware/       # Express middleware
│   │   ├── authMiddleware.ts
│   │   ├── errorHandler.ts
│   │   └── validation.ts
│   ├── config/
│   │   ├── database.ts
│   │   └── env.ts
│   ├── utils/
│   │   ├── jwt.ts
│   │   └── validators.ts
│   ├── app.ts            # Express app setup
│   └── server.ts         # Server entry point
├── tests/                # Jest tests
├── docs/                 # Module-specific documentation
│   ├── API.md            # API endpoint documentation
│   ├── DATABASE.md       # Database schema reference
│   ├── AUTH_FLOW.md      # Authentication workflow
│   └── OTP_FLOW.md       # OTP check-in workflow
├── .env.example
├── package.json
├── tsconfig.json
├── jest.config.js
└── README.md             # This file
```

## Quick Start

```bash
npm install
cp .env.example .env
npm run dev
```

## Tech Stack
- Node.js 18+
- TypeScript
- Express.js (or NestJS)
- PostgreSQL + TypeORM
- Redis (caching)
- JWT authentication

## Core Endpoints

### Auth
- `POST /api/auth/signup` - Create user account
- `POST /api/auth/login` - Login user
- `POST /api/auth/refresh` - Refresh JWT token

### Wallet
- `GET /api/wallet` - Get user wallet balance
- `POST /api/wallet/recharge` - Recharge credits

### OTP
- `POST /api/otp/generate` - Generate OTP
- `POST /api/otp/validate` - Validate OTP & deduct credits

### Visits
- `GET /api/visits` - Get user visit history
- `POST /api/visits` - Log a new visit

### Subscriptions
- `GET /api/subscriptions` - Get user subscriptions
- `POST /api/subscriptions` - Create new subscription

## Database
PostgreSQL with TypeORM migrations. See `docs/DATABASE.md` for schema details.

## Running Tests
```bash
npm test
```

## Development Notes
- Use environment variables for all config
- Implement proper error handling and logging
- Add input validation on all endpoints
- Use middleware for auth protection
