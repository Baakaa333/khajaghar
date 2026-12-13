# Cloud Firestore Security Rules

`firestore.rules` enforces collection-level access boundaries:

- **Menu Items & Categories:** Readable by authenticated app clients; write access restricted to authorized admin/manager accounts.
- **Orders & Kitchen Tickets:** Customers can create orders and view their own order status; kitchen and staff roles can update preparation status fields.
- **Validation:** Deploy updated rules via `firebase deploy --only firestore:rules` after testing locally.
