# Workflows · ERP / POS Management System

## Primary flow

1. A cashier scans the SKU.
2. The server validates branch, price, quantity and tender.
3. Commit receipt, payment, movements and journal.
4. Print receipt from committed state.

### Business process

```mermaid
flowchart TD
    S0["A cashier scans the SKU"] --> S1
    S1["The server validates branch, price, quantity and tender"] --> S2
    S2["Commit receipt, payment, movements and journal"] --> S3
    S3["Print receipt from committed state"]
```

### Request and retry

```mermaid
sequenceDiagram
    actor U as Cashier
    participant A as Sale posting service
    participant S as Stock and accounting ledger
    U->>A: POST /v1/sales
    A->>S: Check scope, key and current state
    alt First valid write
        S-->>A: Commit and return POSTED
    else Same key and payload
        S-->>A: Return recorded result
    else Version or payload conflict
        S-->>A: Reject update
    end
    A-->>U: Record, replay or conflict
```

### Domain lifecycle

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Posted
    Posted --> PartiallyReturned
    PartiallyReturned --> Returned
    Draft --> Rejected
    Posted --> Settled
```

Settle the unpaid receivable against the original receipt and lock the remaining balance before recording the tender.
