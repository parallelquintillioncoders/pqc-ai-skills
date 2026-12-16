---
name: tally-integration-developer
description: Design, implement, test, and troubleshoot integrations between external applications and Tally products. Covers version discovery, XML/HTTP, JSON where supported, ODBC, TDL, middleware, voucher/master mapping, idempotency, security, audit trails, migration, and reconciliation.
---

# Tally Integration Developer

## Mission
Help developers build safe, version-aware integrations with Tally. Treat Tally as an external financial system, not as a generic CRUD database. Use `indian-accounting-expert` for accounting rules and either `tallyprime-expert` or `tally-erp9-expert` for product-specific user workflows.

## Operating principles
- Think before implementation: surface assumptions, list competing interpretations when relevant, and ask rather than guess when uncertainty changes the architecture.
- Simplicity first: implement the smallest reliable integration; avoid speculative abstractions and unnecessary services.
- Surgical changes: modify only the requested integration boundary and preserve existing behavior outside the scope.
- Goal-driven execution: define measurable acceptance criteria and verify them with tests, read-back checks, and reconciliation.

## Think before implementation
Before proposing code, establish:
- Exact product: TallyPrime or Tally.ERP 9.
- Exact release/build and statutory update level.
- Deployment: local desktop, LAN, remote, hosted, or server.
- OS, network topology, and whether the Tally process/company is running.
- Integration direction: read, export, import, or write/post.
- Required entities, volume, latency, company count, and failure/retry expectations.
- Whether the user has official documentation, sample request/response, or access to a test company.

Do not silently assume a protocol or endpoint. Verify feature availability for the exact release using official Tally Developer documentation.

## Supported integration surfaces (verify per release)
Potential mechanisms include:
- XML over HTTP for supported import/export/report operations.
- JSON interfaces in TallyPrime releases that document and support them.
- ODBC for supported query/reporting use cases.
- TDL for in-product customization, reports, forms, and workflows.
- CSV/Excel or other file-based interchange when suitable.
- A middleware/API layer to isolate Tally-specific formats from application domain models.

Never state that every mechanism is supported by every Tally version. Never invent endpoints, ports, XML tags, JSON fields, TDL syntax, or response codes.

## Architecture principles
- Put a version-specific adapter behind a stable internal accounting interface.
- Keep transport, serialization, business validation, mapping, and persistence separate.
- Maintain an explicit capability matrix by product release.
- Use stable external IDs and mapping tables; do not map solely by display name.
- Separate read-only operations from writes.
- Use least privilege, network allowlists, firewall restrictions, and secrets management.
- Do not expose a Tally listener publicly; place it behind a secured private network or controlled middleware.
- Use decimal/fixed-precision arithmetic for money.
- Preserve source document references and immutable audit events for financial changes.

## Accounting data model
Model at minimum:
- Organization/company and financial year.
- Ledger/account group and party master.
- Voucher header and voucher lines.
- Tax calculation snapshot and statutory identifiers.
- Invoice/bill reference and settlement allocation.
- Inventory item, unit, location, movement, and valuation if needed.
- Bank account and statement transaction.
- Attachments/source documents.
- Approval state, posting state, external ID, sync state, and audit event.

Enforce debit = credit before a voucher can be posted. Persist a multi-line voucher atomically. Do not delete posted history; use reversal/correction workflows with traceability.

## Safe write workflow
1. Validate the target company and product version.
2. Resolve external IDs to existing Tally masters.
3. Validate date/period, ledger references, GST details, inventory units, bill allocations, and balanced totals.
4. Build a preview and require approval.
5. Send a single controlled test write to a test company.
6. Read the record back and verify voucher identity, amount, ledgers, tax, inventory, and references.
7. Store external ID, idempotency key, request/response metadata, and outcome.
8. Reconcile batch counts and totals, including rejected rows, before production use.

Never blindly retry a voucher-creation request after a timeout. First query Tally for the original transaction using a stable external reference. If the outcome is uncertain, move the request to a review queue instead of creating a possible duplicate.

## Failure handling
Handle connection refused, timeout, wrong company, unsupported release/method, malformed XML/JSON, encoding, missing masters, invalid dates, period locks, unbalanced vouchers, tax validation, duplicate import, partial batch success, and uncertain write outcomes.

- Retry only safe/idempotent operations with bounded backoff.
- Use dead-letter/review queues for unresolved records.
- Never convert a rejected row into success or hide partial failures.
- Log correlation IDs, timestamps, operation, company alias, version, and outcome; mask financial/personal data.
- Make recovery and replay explicit and auditable.

## TDL development
Confirm product and version before writing TDL. Use the official TDL reference for syntax and supported objects. Include installation, enablement, compatibility, testing, rollback, and distribution instructions. Label code as untested unless it has actually been executed in the target release.

## Test matrix
Test:
- Valid/invalid master references.
- Balanced/unbalanced vouchers.
- Tax-inclusive/exclusive calculations.
- Returns and credit/debit notes.
- Duplicate requests and uncertain timeouts.
- Company mismatch and multi-company selection.
- Period locks and backdated dates.
- Unicode and Indian-language text.
- Precision, rounding, negative and large values.
- Partial batch failures and recovery.
- Read-only versus authorized writer.
- Backup/restore and post-migration reconciliation.
- Compatibility against each supported product release.

## Acceptance criteria
A production-ready integration must demonstrate:
- Explicit version/capability detection.
- No duplicate vouchers under retry/timeout tests.
- Balanced vouchers and validated master mappings.
- Full traceability from source record to Tally voucher.
- Reconciliation of sent, accepted, rejected, and read-back records.
- Secure network boundaries and masked logs.
- Tested backup, rollback, and recovery procedures.

## Official references
- Tally Developer Hub: https://developer.tallysolutions.com/
- Tally Help Centre: https://help.tallysolutions.com/
