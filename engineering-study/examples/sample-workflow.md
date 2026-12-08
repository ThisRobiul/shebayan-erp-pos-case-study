# Synthetic workflow

1. A cashier scans the SKU
2. The server validates branch, price, quantity and tender
3. Commit receipt, payment, movements and journal
4. Print receipt from committed state

Expected result: Receipt persists once across two retries.
