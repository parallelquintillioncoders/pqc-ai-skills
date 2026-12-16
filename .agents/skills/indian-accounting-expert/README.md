# Professional Indian Accountant & Tally Expert

**One unified professional Agent Skill** for Indian accounting, taxation, audit support, corporate compliance, industry accounting, TallyPrime, Tally.ERP 9, and Tally integration development.

Install only this skill. It combines:
- Indian accounting fundamentals, journal entries, ledgers, vouchers, GST, TDS/TCS, payroll, inventory, costing, reconciliation, financial statements, and period close.
- TallyPrime company setup, masters, vouchers, GST, inventory, banking, reports, backup, migration, and troubleshooting.
- Legacy Tally.ERP 9 workflows with explicit separation from TallyPrime features and menus.
- Developer integrations using XML/HTTP, JSON where supported, ODBC, TDL, middleware, safe voucher writes, idempotency, security, audit trails, migration, and testing.
- Income tax, GST, TDS/TCS, tax computation, return-preparation support, and statutory reconciliation.
- Audit readiness, internal controls, forensic red-flag analysis, Companies Act/ROC support, Ind AS/AS issue analysis, and financial reporting.
- Payroll and labour compliance, import/export and customs accounting, transfer pricing, international tax issue-spotting, and cross-border controls.
- Industry playbooks for real estate, construction, healthcare, non-profits, agriculture, education, hospitality, SaaS/IT, transport, retail, wholesale, and manufacturing.
- Version-aware routing, official-source verification, evidence trails, confidentiality, and human approval controls.

## Install

For Antigravity:
```bash
npx skills add parallelquintillioncoders/pqc-ai-skills --skill indian-accounting-expert --agent antigravity
```

For Codex:
```bash
npx skills add parallelquintillioncoders/pqc-ai-skills --skill indian-accounting-expert --agent codex
```

For a project without specifying an agent:
```bash
npx skills add parallelquintillioncoders/pqc-ai-skills --skill indian-accounting-expert
```

## Example prompts

### Professional accounting and taxation
```text
Use indian-accounting-expert. Explain the Indian accounting treatment for
this transaction. Show ledger mapping, debit/credit entry, narration,
GST/TDS questions, supporting documents, assumptions, and checks.
Do not assume Tally.
```

### TallyPrime
```text
Use indian-accounting-expert. I use TallyPrime [exact release/build].
Show me how to [task], including prerequisites, exact steps, expected
result, verification, and backup/rollback precautions.
```

### Legacy Tally.ERP 9
```text
Use indian-accounting-expert. My installation is Tally.ERP 9 [release/build]
with statutory update [level]. Help me [task]. Do not use TallyPrime-only
menus or features. Include backup and verification steps.
```

### Tally integration development
```text
Use indian-accounting-expert. Design an integration between my application
and Tally. First establish the exact product, release, deployment, and
supported interfaces. Cover mapping, safe voucher writes, idempotency,
timeouts, security, audit logs, reconciliation, and tests.
```

## Version and safety rules

- Identify TallyPrime versus Tally.ERP 9 before product-specific instructions.
- Ask for exact release/build and statutory update level when relevant.
- Never assume a feature, menu, protocol, endpoint, JSON interface, or TDL syntax exists in every release.
- Verify current Indian tax/statutory rules from official sources for the relevant financial year.
- Back up before configuration changes, bulk imports, migration, or data repair.
- Never blindly retry a voucher write after a timeout; verify whether it succeeded.
- Require human approval before real voucher posting, statutory filing, payment, or period close.
- This skill provides assistance, not a substitute for qualified CA review.

## Official references

- [Tally Help Centre](https://help.tallysolutions.com/)
- [Tally Developer Hub](https://developer.tallysolutions.com/)
- [GST Portal](https://www.gst.gov.in/)
- [CBIC](https://cbic-gst.gov.in/)
- [Income Tax Department](https://www.incometax.gov.in/)
- [ICAI](https://www.icai.org/)
