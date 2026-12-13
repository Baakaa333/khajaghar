# Kitchen Order Flow

1. **Order Placement:** Customer or waiter submits an order ticket containing line items, quantities, and notes.
2. **Kitchen Queue:** Active Firestore listeners render incoming tickets instantly on the kitchen tablet/phone view.
3. **Preparation Stages:** Kitchen staff advance tickets (`Pending` -> `Cooking` -> `Ready` -> `Completed`), updating customer order tracking screens live.
