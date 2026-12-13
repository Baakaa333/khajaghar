# Cloud Storage Rules

`storage.rules` governs media uploads for KhajaGhar:

- Restricts uploaded dish photos to valid `image/*` content types and bounded file sizes.
- Separates public menu imagery from user-scoped uploads.
- Deploy changes with `firebase deploy --only storage`.
