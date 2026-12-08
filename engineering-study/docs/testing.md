# Testing · ERP / POS Management System

## Proposed acceptance matrix

| Layer | Scenario | Expected outcome |
| --- | --- | --- |
| Unit | Apply domain rule at valid, minimum and invalid values | Branch manager observes the same receipt in the sale report, customer balance and stock movement list. |
| Integration | Cashier requests the same sale twice | Denied. No protected state changes. |
| API | branch_id + request_key unique; stock rows locked by warehouse and SKU; quantity > 0; journal lines balance | Cashier opens unassigned branch |
| UI | Navigate the primary flow at 390px with keyboard and visible feedback | Controls remain reachable and outcomes are announced. |
| E2E | A cashier scans the SKU → The server validates branch, price, quantity and tender → Commit receipt, payment, movements and journal → Print receipt from committed state | Receipt persists once across two retries |
| Concurrency | Retry after losing the receipt response | The domain constraint remains true and the rejected operation leaves no partial state. |
| Recovery | Stop the worker after commit and replay after restart | Effects are retried without duplicate records. |
| UAT | Operator reviews final record and history | Business owner signs off against acceptance statement. |

### Domain checks

- Attempt last unit at two counters.
- Retry after losing the receipt response.
- Return part of a sale to saleable stock.
- Settle cash and credit without a duplicate journal.

### Evidence

The live demo entrance and linked public README were inspected. The README documents Python WSGI, SQLite, role-specific sample workspaces and posting/report regression coverage. The proposed extensions below are separate from the demonstrated release. The portfolio audit covers documentation and the portfolio website. The matrix above is a plan for product acceptance.
