# Problem Statement · ERP / POS Management System

## Workflow constraint

A cashier can sell the final unit just as another counter scans the same SKU.

The key handoff is **cashier → manager → accountant**. The system must preserve enough context after each transition for the next operator to validate what happened.

## Where failure matters

Duplicate sale, incomplete ledger posting, stock race, offline queue collision can affect authoritative records or operator trust. In a role play, ask users to perform a recovery scenario before approving the interaction design.

## Acceptance outcome

Branch manager observes the same receipt in the sale report, customer balance and stock movement list.
