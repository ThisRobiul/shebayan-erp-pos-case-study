# System Architecture · ERP / POS Management System

## Component boundary


```mermaid
flowchart LR
    A["Retail gateway"] --> B["Sale posting service"]
    B --> C["Stock and accounting ledger"]
    B --> D["Receipt projection"]
```

| Component | Ownership |
| --- | --- |
| Retail gateway | Collects role-scoped inputs and presents the result. |
| Sale posting service | Authorizes the operation, validates state and coordinates the write. |
| Stock and accounting ledger | Owns transactions and canonical records for this case study. |
| Receipt projection | Receives scoped work or reads committed records, with independent retries when necessary. |

**Technology decision:** SQLite on one writer for the documented demo; PostgreSQL is a candidate for higher concurrent write workloads.

**Write path:** Protect stock through serialized writes in the currently documented SQLite demo. Keep inventory movement, tender, invoice and balanced posting in one transaction. Attempt the final unit from two counters and expect one sale. Identical request keys return the same receipt. Conflicting payloads return a conflict.

**Scale:** Keep the authoritative domain store in one transaction boundary. Optimize read-heavy reporting with a scoped projection and add background capacity for external work when measured load warrants it.
