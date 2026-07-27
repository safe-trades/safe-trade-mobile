# SafeTrade Mobile

Thin vendor companion for SafeTrade — link/QR generation, reputation badge, and "funded → ship" push notifications.

## Tech Stack

- **Framework:** Expo (React Native)
- **Language:** TypeScript

## Getting Started

```bash
npm install
npx expo start
```

Scan the QR code with Expo Go, or press `a` for Android / `i` for iOS.

## Scripts

| Command           | Description       |
| ----------------- | ----------------- |
| `npx expo start`  | Start dev server  |
| `npx expo run:android` | Android build |
| `npx expo run:ios`| iOS build         |

## Project Structure

```
src/
├── screens/     # Screen components
├── components/  # Shared UI components
├── hooks/       # Custom hooks
├── api/         # API client
└── navigation/  # Navigation config
```

## License

MIT — see [LICENSE](./LICENSE).
