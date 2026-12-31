# Senior Sales & Commercial Communication Expert

A single installable Agent Skill for senior-level B2B sales and commercial writing.

## What it does

Writes and reviews ready-to-send communication for industrial businesses, including:

- WhatsApp messages and customer introductions
- Professional and commercial emails
- Corporate and official correspondence
- Sales pitches and prospect follow-ups
- Quotations, rate discussions, and negotiations
- Payment reminders and collection follow-ups
- PO, order, dispatch, and delivery updates
- Supplier and vendor enquiries
- Customer complaints, quality issues, and escalations
- Relationship, festival, and courtesy messages

It is designed around Indian B2B business communication and can use the Shriparshva Metal Industries / stainless-steel trading context when relevant. It does not invent prices, stock, grades, delivery promises, payment terms, or other commercial facts.

## Install

Install this one skill into the current project for your agent:

```bash
npx skills add parallelquintillioncoders/pqc-ai-skills --skill senior-sales-commercial-expert --agent antigravity
```

Replace `antigravity` with another supported agent ID if needed.

Install globally:

```bash
npx skills add parallelquintillioncoders/pqc-ai-skills --skill senior-sales-commercial-expert --agent antigravity --global
```

## Example prompts

```text
Use senior-sales-commercial-expert.

Write a short first WhatsApp message to a purchase manager at an engineering
company introducing our stainless-steel product range. Do not invent grades,
stock, prices, or claims.
```

```text
Rewrite this payment follow-up as a senior commercial manager.
Keep it polite but firm, and preserve the invoice number and amount exactly:
[Paste details]
```

```text
Draft a commercial email for this quotation. Clearly separate grade,
dimensions, quantity, rate, GST, freight, payment terms, and validity.
Use placeholders for anything I have not supplied.
```

## Update

```bash
npx skills update senior-sales-commercial-expert -p
```

For a global installation:

```bash
npx skills update senior-sales-commercial-expert -g
```
