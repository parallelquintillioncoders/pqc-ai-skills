# Indian Accounting Expert

A single, unified Agent Skill for Indian accounting, bookkeeping, TallyPrime, GST, financial reporting, reconciliation, and accounting-software development.

## Coverage

- Double-entry bookkeeping, ledgers, vouchers, financial statements, and accounting policies.
- Trading, retail/POS, manufacturing, service, project, transport, and e-commerce workflows.
- GST return reconciliation, ITC exceptions, TDS/TCS, payroll, and statutory controls.
- Inventory, job costing, fixed assets, depreciation, period close, and year-end close.
- Bank, UPI, card, payment gateway, marketplace, and cash settlement reconciliation.
- Budgets, MIS, cash forecasts, receivable/payable ageing, and profitability.
- TallyPrime workflows, TDL, XML/JSON/ODBC integration, migration, failure recovery, and test strategy.
- Document extraction, audit evidence, anomaly detection, and approval controls.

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

### Accounting transaction

~~~text
Use indian-accounting-expert.

Explain the accounting treatment for this transaction. Show the voucher,
ledger mapping, debit/credit entry, narration, tax implications, evidence,
assumptions, and validation checks. Do not invent missing details.
~~~

### GST reconciliation

~~~text
Use indian-accounting-expert.

Reconcile my sales register, purchase register, GSTR-1, GSTR-2B and
GSTR-3B for the selected tax period. Create separate exception lists
for missing, duplicate, mismatched, and potentially ineligible items.
Do not file anything or assume ITC eligibility.
~~~

### Tally integration development

~~~text
Use indian-accounting-expert.

Design a TallyPrime integration for my application. Establish the target
Tally version and deployment first. Cover read/write flows, master mapping,
voucher validation, idempotency, uncertain timeouts, audit logs, security,
migration, test cases, and reconciliation. Verify version-specific
details against official Tally documentation.
~~~

### Period close

~~~text
Use indian-accounting-expert.

Prepare a month-end close checklist for this business. Include bank,
gateway, GST, TDS, payroll, inventory, fixed assets, receivables, payables,
accruals, suspense accounts, trial balance and approval evidence.
~~~

## Accuracy and safety

- Verify current statutory rules, rates, thresholds, forms, and due dates against official Indian sources for the relevant financial year.
- Treat portal auto-population as a starting point for review, not as final approval or proof of filing.
- Never invent accounting, tax, Tally menu paths, API behavior, or ledger data.
- Use a test company and backup before Tally data changes, bulk imports, or migration.
- Never blindly retry a voucher write after a timeout; first verify whether it succeeded.
- Require human approval for real voucher posting, statutory filings, payments, and period close.
- Treat this skill as accounting and software assistance, not a substitute for a qualified CA's review.

## Official references

- [Tally Developer Hub](https://developer.tallysolutions.com/)
- [TallyPrime features](https://help.tallysolutions.com/tallyprime-get-started/)
- [TallyPrime GST setup](https://help.tallysolutions.com/setting-up-gst-in-tallyprime/)
- [TallyPrime inventory and job work](https://help.tallysolutions.com/inventory-tally/)
- [GST Portal GSTR-2B guide](https://tutorial.gst.gov.in/userguide/returns/Manual_gstr2b.htm)
- [GST Portal GSTR-3B guide](https://tutorial.gst.gov.in/userguide/returns/GSTR3B.htm)

## Update

~~~bash
npx skills update indian-accounting-expert -p
npx skills update indian-accounting-expert -g
~~~

Updates apply to skills tracked by the Skills CLI. If the skill was copied manually, refresh the folder manually.
