# Frontend Web Module

React + TypeScript web application for gym membership system.

## Project Structure

```
frontend-web/
├── src/
│   ├── components/       # Reusable React components
│   │   ├── auth/         # Login/signup components
│   │   ├── dashboard/    # Member/owner dashboards
│   │   ├── wallet/       # Wallet/credits components
│   │   └── common/       # Shared UI components
│   ├── pages/            # Page-level components
│   │   ├── LoginPage.tsx
│   │   ├── SignupPage.tsx
│   │   ├── MemberDashboard.tsx
│   │   ├── OwnerDashboard.tsx
│   │   ├── WalletPage.tsx
│   │   ├── VisitsPage.tsx
│   │   └── ProfilePage.tsx
│   ├── context/          # React Context for state
│   │   ├── AuthContext.tsx
│   │   └── UserContext.tsx
│   ├── services/         # API calls (Axios)
│   │   ├── authService.ts
│   │   ├── walletService.ts
│   │   ├── otpService.ts
│   │   └── visitsService.ts
│   ├── hooks/            # Custom React hooks
│   ├── types/            # TypeScript interfaces/types
│   ├── utils/            # Utility functions
│   ├── styles/           # Global styles
│   ├── App.tsx
│   └── main.tsx
├── docs/                 # Module-specific documentation
│   ├── SETUP.md          # Installation & setup guide
│   ├── ARCHITECTURE.md   # Component structure
│   └── API_INTEGRATION.md # Backend API integration details
├── .env.example          # Environment variables template
├── package.json
├── tsconfig.json
├── vite.config.ts        # or webpack.config.js
└── README.md             # This file
```

## Quick Start

```bash
npm install
npm run dev
```

## Tech Stack
- React 18+
- TypeScript
- Material UI (MUI)
- React Router v6
- Axios
- Vite (build tool)

## Key Pages
- **Login/Signup** - Authentication
- **Member Dashboard** - Credits, OTP generation
- **Owner Dashboard** - Member management, OTP validation
- **Wallet** - Balance and recharge
- **Visits** - Check-in history

## Integration with Backend
All API calls go through `/src/services/`. Backend base URL configured via `.env`.

## Development Notes
- Auth state stored in React Context + LocalStorage
- JWT token refresh handled in axios interceptor
- Responsive design using MUI breakpoints
