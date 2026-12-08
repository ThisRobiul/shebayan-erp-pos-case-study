# Requirements · ERP / POS Management System

## Functional requirements

| ID | Module | Primary role | Preconditions | Behaviour and acceptance |
| --- | --- | --- | --- | --- |
| ERP-POS-01 | Purchasing and receiving | Cashier | Scope and state must be valid | Configure the scoped record; unauthorized or invalid transitions return an actionable error. |
| ERP-POS-02 | Branch transfers | Manager | Scope and state must be valid | Operate the scoped record; unauthorized or invalid transitions return an actionable error. |
| ERP-POS-03 | Reports by Dhaka business date | Accountant | Scope and state must be valid | Review the scoped record; unauthorized or invalid transitions return an actionable error. |
| ERP-POS-04 | Refund/return classification | Accountant | Scope and state must be valid | Control the scoped record; unauthorized or invalid transitions return an actionable error. |
| ERP-POS-05 | Barcode-friendly billing | Accountant | Scope and state must be valid | Reconcile the scoped record; unauthorized or invalid transitions return an actionable error. |

Primary operation requires a scoped actor, valid fields (`sku`, `quantity`, `paid_paisa`) and a valid state. The service shall reject an invalid payload, a stale version or missing permissions without committing business effects. Repeat the command with its original request key to retrieve its result where replay is supported.

### Feature acceptance scenarios

- Attempt last unit at two counters.
- Retry after losing the receipt response.
- Return part of a sale to saleable stock.
- Settle cash and credit without a duplicate journal.

### Scope inventory

- Product & Category Management
- Product Variants and SKU
- POS Billing
- Barcode Scanning
- Purchase Management
- Customer Management
- Supplier Management
- Stock Movement
- Inventory Management
- Branch Management
- Invoice Generation
- Cash Register
- Payment Management
- Sales Reporting
- Audit Logs
- Multi-branch-ready architecture
- Transaction-safe sales processing
- Inventory ledger
- Race condition prevention
- Offline POS design
- Payment idempotency
- Role-based authorization
- Multi-warehouse inventory
- Refund and return processing
- Data consistency
- Concurrency handling

## Non-functional requirements

- **Performance:** Index the operator’s scoped search path and measure list and posting latency using a representative test fixture. Establish numeric budgets during discovery.
- **Reliability:** Persist domain writes atomically. Introduce a durable outbox for job delivery that crosses the transaction boundary.
- **Availability and recovery:** Carry out a staged backup restore and verify persisted records and authorization before approving production cutover.
- **Accessibility and localization:** Support keyboard-only navigation, accessible names and status announcements. Format locale-specific amounts and dates according to the operator’s configured locale.
- **Maintainability:** Keep domain transitions behind a service interface with targeted input contracts and versioned migrations.
- **Observability:** Record operation outcomes and latency with correlation IDs and alert on failed jobs or inconsistent projections. Apply purpose-specific retention.
