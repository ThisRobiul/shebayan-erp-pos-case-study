# Limitations · ERP / POS Management System

## Status and open decisions

The live demo entrance and linked public README were inspected. The README documents Python WSGI, SQLite, role-specific sample workspaces and posting/report regression coverage. The proposed extensions below are separate from the demonstrated release.

Expected engineering challenges include Duplicate sale, incomplete ledger posting, stock race, offline queue collision. Confirm business rules and authorization with prospective operators. Benchmark the chosen persistence stack with a representative workload. Review deployment, integration and lifecycle requirements before committing to production.
