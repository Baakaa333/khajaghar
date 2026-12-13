# KhajaGhar Mobile Architecture

## Layers
1. **Navigation (`app/`):** File-based routing powered by Expo Router for customer, staff, and kitchen tabs.
2. **Presentation (`components/`, `constants/`):** Shared cards, order tickets, and theme tokens.
3. **Reactive State (`hooks/`, `src/`):** Real-time Cloud Firestore snapshot subscriptions keeping order tickets synchronized across kitchen and counter devices.
