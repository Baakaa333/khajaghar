# EAS Build & Release Guide

Build standalone Android APKs/AABs and iOS binaries using Expo Application Services (`eas.json`):

```bash
# Install EAS CLI
npm install -g eas-cli

# Internal preview APK
eas build --platform android --profile preview

# Production store bundle
eas build --platform all --profile production
```
