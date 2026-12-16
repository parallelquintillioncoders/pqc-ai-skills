# Indian Accounting Expert

A single, unified Agent Skill for Indian accounting, bookkeeping, TallyPrime, GST, financial reporting, reconciliation, and accounting-software development.

## What it covers

- Double-entry bookkeeping, journals, ledgers, trial balance, and chart of accounts.
- TallyPrime company setup, vouchers, inventory, reports, backups, and workflows.
- Indian GST concepts, ITC, return reconciliation, TDS/TCS, and compliance-aware checks.
- Bank reconciliation, receivables, payables, cash management, and ageing.
- P&L, balance sheet, cash-flow interpretation, and financial analysis.
- Tally XML/JSON/ODBC/TDL integration concepts and accounting application architecture.
- Validation, anomaly detection, audit trails, security, and human approval controls.

## Install

From the root of your project:

~~~bash
npx skills add parallelquintillioncoders/pqc-ai-skills --skill indian-accounting-expert
~~~

Install for a specific AI agent:

~~~bash
npx skills add parallelquintillioncoders/pqc-ai-skills --skill indian-accounting-expert --agent <agent-id>
~~~

Install globally:

~~~bash
npx skills add parallelquintillioncoders/pqc-ai-skills --skill indian-accounting-expert --global
~~~

Install for multiple agents:

~~~bash
npx skills add parallelquintillioncoders/pqc-ai-skills --skill indian-accounting-expert --agent claude-code codex cursor antigravity
~~~

## Example prompts

~~~text
Use indian-accounting-expert.

Explain the correct accounting treatment for this transaction.
Show the voucher type, ledger mapping, debit/credit entry, narration,
GST implications, assumptions, and validation checks.
~~~ 

~~~text
Use indian-accounting-expert.

I am building an accounting module that integrates with TallyPrime.
Review the data model, voucher posting flow, idempotency, audit trail,
GST calculations, and test strategy. Verify version-specific Tally
integration details against official documentation.
~~~

~~~text
Use indian-accounting-expert.

Help me reconcile this bank statement with the ledger. Match only when
the evidence is sufficient and list ambiguous/unmatched transactions
separately. Do not post adjustments.
~~~

## Safety and accuracy

- Verify current statutory rules, rates, thresholds, and due dates against official Indian sources for the relevant financial year.
- Never invent accounting or tax facts.
- Use a test company and backup before Tally data changes or bulk imports.
- Require human approval for real voucher posting, statutory filings, and payments.
- Treat this skill as accounting and software assistance, not a substitute for a qualified CA's review.

## Update

~~~bash
npx skills update indian-accounting-expert -p
npx skills update indian-accounting-expert -g
~~~

Updates apply to skills tracked by the Skills CLI. If the skill was copied manually, refresh the folder manually.
