# Architecture presentation

1. Introduce retail stores and multi-branch distributors and the workflow issue. A cashier can sell the final unit just as another counter scans the same SKU.
2. Show the workflow: A cashier scans the SKU → The server validates branch, price, quantity and tender → Commit receipt, payment, movements and journal → Print receipt from committed state.
3. Walk through [the component boundary](../docs/system-architecture.md) and [the data model](../docs/database-design.md).
4. Discuss the main trade-off. Transactions over a shared store simplify consistency; offline finalization at multiple counters requires explicit stock allocations or a separately approved sync policy.
5. Demonstrate a failure scenario: Cashier requests the same sale twice.
6. Close with the current status and [roadmap](../docs/roadmap.md).
