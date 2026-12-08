# Database Design · ERP / POS Management System

## Reference relational model


```mermaid
erDiagram
    SALE ||--o{ SALE_LINE : relates_to
    SALE ||--o{ STOCK_MOVEMENT : relates_to
    SALE ||--o{ JOURNAL_ENTRY : relates_to
    SALE {
        uuid id PK
        string branch_id
        string status
        string request_key
    }
    SALE_LINE {
        uuid id PK
        string sale_id
        string sku
        int quantity
        int unit_paisa
    }
    STOCK_MOVEMENT {
        uuid id PK
        string sale_id
        string warehouse_id
        string sku
        int delta
    }
    JOURNAL_ENTRY {
        uuid id PK
        string sale_id
        string posting_date
        string reference
    }
```

| Table | Primary key | Domain fields |
| --- | --- | --- |
| `sale` | `id` | branch_id, status, request_key |
| `sale_line` | `id` | sale_id, sku, quantity, unit_paisa |
| `stock_movement` | `id` | sale_id, warehouse_id, sku, delta |
| `journal_entry` | `id` | sale_id, posting_date, reference |

**Constraints and indexes:** branch_id + request_key unique; stock rows locked by warehouse and SKU; quantity > 0; journal lines balance. A posting is atomic across receipt, tender, stock movements and journal. Branch isolation belongs in each server-side read and write. Same-key/same-payload replay returns the receipt; same-key/different-payload gets 409.

Use a stable primary key for each row and foreign keys for the modeled parent relationships. Materialize foreign key columns from the child reference fields where the business association is direct. Canonical rule, period, device and deployment metadata may be independently owned in a full model. Prevent cross-tenant foreign references with scope-aware keys or equivalent constraints. Use staged additive migrations, backfill fixtures, validate constraints and deploy readers before removing any legacy fields.
