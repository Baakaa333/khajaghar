# Troubleshooting

## Stale Metro Bundle Cache
Reset Metro bundler cache when changing `babel.config.js` or `metro.config.js`:
```bash
npx expo start --clear
```

## Firestore Permission Denied
Verify your signed-in test account has the expected role document in Firestore matching `firestore.rules`.
