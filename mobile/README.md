# Mobile Module

React Native + TypeScript application for iOS and Android.

## Project Structure

```
mobile/
├── src/
│   ├── screens/          # Screen components
│   │   ├── auth/
│   │   │   ├── LoginScreen.tsx
│   │   │   └── SignupScreen.tsx
│   │   ├── member/
│   │   │   ├── DashboardScreen.tsx
│   │   │   ├── WalletScreen.tsx
│   │   │   ├── VisitsScreen.tsx
│   │   │   └── ProfileScreen.tsx
│   │   └── owner/
│   │       ├── DashboardScreen.tsx
│   │       ├── MemberSearchScreen.tsx
│   │       └── LedgerScreen.tsx
│   ├── components/       # Reusable components
│   │   ├── common/
│   │   ├── auth/
│   │   └── navigation/
│   ├── navigation/       # React Navigation setup
│   │   ├── RootNavigator.tsx
│   │   ├── AuthNavigator.tsx
│   │   └── AppNavigator.tsx
│   ├── context/          # React Context for state
│   │   ├── AuthContext.tsx
│   │   └── UserContext.tsx
│   ├── services/         # API calls (Axios)
│   │   ├── authService.ts
│   │   ├── walletService.ts
│   │   ├── otpService.ts
│   │   └── visitsService.ts
│   ├── hooks/            # Custom hooks
│   │   └── useAuth.ts
│   ├── types/            # TypeScript interfaces
│   ├── utils/
│   │   ├── storage.ts    # AsyncStorage helpers
│   │   └── validators.ts
│   ├── styles/           # Theme and global styles
│   ├── App.tsx
│   └── index.ts
├── docs/                 # Module-specific documentation
│   ├── SETUP.md          # Installation & setup
│   ├── NAVIGATION.md     # Navigation structure
│   └── OFFLINE.md        # Offline-first strategy
├── .env.example
├── package.json
├── tsconfig.json
├── app.json              # Expo configuration (if using Expo)
└── README.md             # This file
```

## Quick Start

### Using Expo:
```bash
npm install
npm start
```

### Using React Native CLI:
```bash
npm install
npm run android      # or npm run ios
```

## Tech Stack
- React Native
- TypeScript
- React Navigation
- NativeBase or React Native Paper
- Axios
- AsyncStorage

## Key Screens
- **Auth** - Login/Signup
- **Member Dashboard** - Credits, OTP, subscriptions
- **Owner Dashboard** - Member validation, ledger
- **Wallet** - Balance and recharge
- **Visits** - Check-in history
- **Profile** - User settings

## Code Reuse
- Shared API service layer with web frontend
- Same TypeScript types/interfaces
- Same authentication logic

## Offline-First Features
- Cache critical data with AsyncStorage
- Queue OTP generations when offline
- Sync when connection restored
- Local transaction logging

## Development Notes
- Biometric auth (fingerprint) support
- Push notifications integration
- Same backend APIs as web
- Platform-specific code minimized using conditional imports

## Running Tests
```bash
npm test
```

## Building for Production
```bash
npm run build:ios      # or npm run build:android
```
