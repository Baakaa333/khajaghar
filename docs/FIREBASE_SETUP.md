# Firebase Configuration Guide

## Native Configuration Files
- Android: `google-services.json` referenced by `app.config.js` / `app.json`
- iOS: `GoogleService-Info.plist` referenced by `app.config.js` / `app.json`

## Services Enabled
- **Firebase Authentication:** Role-based staff, kitchen, and customer sessions
- **Cloud Firestore:** Real-time menus, categories, orders, and kitchen tickets (`firestore.rules`)
- **Cloud Storage:** Menu dish images and profile assets (`storage.rules`)
