# Technical Decisions · ERP / POS Management System

## Decision record

**Workflow:** Post the whole sale together.

Protect stock through serialized writes in the currently documented SQLite demo. Keep inventory movement, tender, invoice and balanced posting in one transaction. Attempt the final unit from two counters and expect one sale. Identical request keys return the same receipt. Conflicting payloads return a conflict.

**Trade-off:** Transactions over a shared store simplify consistency; offline finalization at multiple counters requires explicit stock allocations or a separately approved sync policy.

**Technology:** SQLite on one writer for the documented demo; PostgreSQL is a candidate for higher concurrent write workloads.

**Revisit trigger:** Reconsider the design when acceptance shows that it cannot balance inventory and receivables after posting, or when measured throughput or regulatory requirements justify a different model.
