# Interview walkthrough

Open with the user handoff: cashier → manager → accountant. Explain the consequence of failure using this scenario: A cashier can sell the final unit just as another counter scans the same SKU.

Describe how the service and datastore protect the primary write. Protect stock through serialized writes in the currently documented SQLite demo. Keep inventory movement, tender, invoice and balanced posting in one transaction. Attempt the final unit from two counters and expect one sale. Identical request keys return the same receipt. Conflicting payloads return a conflict.

Explain the trade-off. Transactions over a shared store simplify consistency; offline finalization at multiple counters requires explicit stock allocations or a separately approved sync policy.

Close with the acceptance criteria and the evidence boundary. Branch manager observes the same receipt in the sale report, customer balance and stock movement list. The live demo entrance and linked public README were inspected. The README documents Python WSGI, SQLite, role-specific sample workspaces and posting/report regression coverage. The proposed extensions below are separate from the demonstrated release.
