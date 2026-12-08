# ERP / POS Management System

**Demo · sample data** · Shebayan technology

A cashier can sell the final unit just as another counter scans the same SKU. **Post the whole sale together.**

[Live sample-data demo](https://pos.shebayantechnology.com/) · [Portfolio hub](https://thisrobiul.github.io/shebayantechnology-software-portfolio/)

![ERP / POS Management System cover showing pos counter and sale receipt.](assets/cover.png)

## Product and scope

For retail stores and multi-branch distributors. The live demo entrance and linked public README were inspected. The README documents Python WSGI, SQLite, role-specific sample workspaces and posting/report regression coverage. The proposed extensions below are separate from the demonstrated release.

শাখার বিক্রয়, স্টক, পেমেন্ট ও হিসাব একই লেনদেনে কীভাবে মিলে যায়, এই কেস স্টাডিতে তা দেখানো হয়েছে।



## Engineering decisions

- **Architecture:** Retail gateway → Sale posting service → Stock and accounting ledger. SQLite on one writer for the documented demo; PostgreSQL is a candidate for higher concurrent write workloads.
- **Consistency:** A posting is atomic across receipt, tender, stock movements and journal. Branch isolation belongs in each server-side read and write. Same-key/same-payload replay returns the receipt; same-key/different-payload gets 409.
- **Trade-off:** Transactions over a shared store simplify consistency; offline finalization at multiple counters requires explicit stock allocations or a separately approved sync policy.

![Reference architecture for ERP / POS Management System](assets/diagrams/architecture.png)

## Follow the workflow

1. A cashier scans the SKU.
2. The server validates branch, price, quantity and tender.
3. Commit receipt, payment, movements and journal.
4. Print receipt from committed state.

Intended outcome: Branch manager observes the same receipt in the sale report, customer balance and stock movement list.

## Features and operating roles

- Purchasing and receiving
- Branch transfers
- Reports by Dhaka business date
- Refund/return classification
- Barcode-friendly billing

Cashier records a sale at an assigned branch. Manager approves returns. Accountant reconciles posted journals. Admin assigns branch access.

## Data, API and security

The core model covers `sale` and related records. The reference write route is `POST /v1/sales` with a scoped cashier. Protect stock through serialized writes in the currently documented SQLite demo. Keep inventory movement, tender, invoice and balanced posting in one transaction. Attempt the final unit from two counters and expect one sale. Identical request keys return the same receipt. Conflicting payloads return a conflict.

## UI, test strategy and deployment

[Workflow preview](docs/ui-ux-design.md) · [Proposed acceptance matrix](docs/testing.md) · [Deployment boundary](docs/deployment.md)

## Roadmap and limitations

The live demo entrance and linked public README were inspected. The README documents Python WSGI, SQLite, role-specific sample workspaces and posting/report regression coverage. The proposed extensions below are separate from the demonstrated release. Review prerequisites and next scope in the [roadmap](docs/roadmap.md).

## Technical documentation

[Overview](docs/overview.md) · [Problem Statement](docs/problem-statement.md) · [Requirements](docs/requirements.md) · [System Architecture](docs/system-architecture.md) · [Database Design](docs/database-design.md) · [Api Design](docs/api-design.md) · [Ui Ux Design](docs/ui-ux-design.md) · [User Roles](docs/user-roles.md) · [Workflows](docs/workflows.md) · [Security](docs/security.md) · [Testing](docs/testing.md) · [Deployment](docs/deployment.md) · [Technical Decisions](docs/technical-decisions.md) · [Roadmap](docs/roadmap.md) · [Limitations](docs/limitations.md)

## Portfolio and examples

[Examples](examples/sample-workflow.md) · [Reference OpenAPI](examples/openapi.json) · [Interview walkthrough](portfolio/interview-explanation.md) · [Architecture presentation](portfolio/project-presentation.md) · [LinkedIn post](portfolio/linkedin-post.md)

[Shebayan technology](https://shebayantechnology.com/) · [Robiul Islam](https://github.com/ThisRobiul)
