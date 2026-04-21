# PantryFork

A pantry tracker mobile app built with Expo (React Native). Runs on web, iOS, and Android.

## Features
- **Pantry Tracker** — add items with name, quantity, unit, category, expiry date
- **Expiry Alerts** — visual indicators for items expiring soon or already expired
- **Recipe Log** — save recipes, link ingredients to pantry items
- **Onboarding** — animated 3-step intro shown only on first launch
- **Data Persistence** — all data saved locally via AsyncStorage
- **Animations** — fade-ins, spring bounces, animated buttons throughout

## Getting Started

```bash
npm install
npx expo start
```

Then:
- Press `w` for web
- Press `i` for iOS simulator (requires Xcode)
- Scan QR code with Expo Go app for physical device

## Publish to GitHub

```bash
git init
git add .
git commit -m "Initial commit"
gh repo create pantryfork --public --push --source=.
```

## Build for iOS App Store

```bash
npx eas build --platform ios
```

(Requires an Apple Developer account and EAS CLI: `npm install -g eas-cli`)
