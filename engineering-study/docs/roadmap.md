# Roadmap · ERP / POS Management System

## Milestones

| Phase | Work | Exit condition |
| --- | --- | --- |
| Discovery | Confirm roles, exception boundaries and the current handoff | Walk through a cashier scans the sku → the server validates branch, price, quantity and tender → commit receipt, payment, movements and journal → print receipt from committed state with representative operators |
| Design | Prototype pos counter and sale receipt | Review on small and large screens with keyboard-only navigation |
| MVP | Purchasing and receiving; Branch transfers; Reports by Dhaka business date | Primary acceptance criteria pass with synthetic records |
| Release readiness | Replay, concurrent writes, permissions and backup restore | Confirm the source-of-truth record after each exception |
| Expansion | Refund/return classification; Barcode-friendly billing | Approve scope and integration ownership before implementation |
| Maintenance | Monitor errors and verify recovery routinely | Document incident and change ownership |

The live demo entrance and linked public README were inspected. The README documents Python WSGI, SQLite, role-specific sample workspaces and posting/report regression coverage. The proposed extensions below are separate from the demonstrated release.
