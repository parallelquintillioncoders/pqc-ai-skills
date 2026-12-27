# Senior Engineering Review

A language- and framework-independent Agent Skill that reviews software like a senior/principal engineer. It checks product behavior, architecture, engineering principles, UI, data flow, integrations, and runtime quality—not just test cases.

## What it does

- Understands requirements, business rules, roles, and end-to-end user flows.
- Traces real execution paths from trigger and input through method calls, processing, persistence/integrations, and observable output.
- Applies **Sequential Engineering Verification (SEV)**: validate input, invocation, processing, intermediate results, and output; trace failures backward to the earliest point of divergence.
- Reviews **SOLID, DRY, KISS, YAGNI, Separation of Concerns**, dependency direction, cohesion, and maintainability without overengineering.
- Reviews UI/UX, functionality, API/database behavior, security, reliability, performance, and operational risks where evidence is available.
- Derives risk-based test cases with preconditions, data, expected intermediate results, expected output, and execution status.
- Reports evidence, severity, root cause, recommended fix, regression checks, and release risks.

SEV is the name used by this skill for its verification workflow; it is not presented as an established industry standard.

## Install

Project-local:

~~~bash
npx skills add parallelquintillioncoders/pqc-ai-skills --skill senior-engineering-review
~~~

For a specific agent:

~~~bash
npx skills add parallelquintillioncoders/pqc-ai-skills --skill senior-engineering-review --agent <agent-id>
~~~

Global install: add `--global`.

## Example prompts

~~~text
Use senior-engineering-review.
Review this feature end-to-end. Understand the requirements, trace the actual
execution flow, inspect applicable engineering principles, and report evidence-
based findings. Do not change code.
~~~

~~~text
Use senior-engineering-review.
Investigate why the invoice total is wrong. Trace input values, method calls,
arguments, calculations, intermediate results, persistence, and UI output.
Find the earliest point of divergence and propose a minimal fix.
~~~

~~~text
Use senior-engineering-review.
Implement this feature and verify it from UI event through business logic,
repository/API/database, and back to the final UI state. Include relevant
positive, negative, boundary, and regression tests.
~~~

## Verification philosophy

`Understand → Map flow → Verify principles → Trace input/process/output → Test → Diagnose → Report`

The skill does not claim a test passed unless it was actually executed. If runtime, browser, device, or environment access is unavailable, it reports the limitation and distinguishes static analysis from executed verification.

## Update

~~~bash
npx skills update senior-engineering-review -p
npx skills update senior-engineering-review -g
~~~

The update commands apply to skills tracked by the Skills CLI. Manually copied folders must be refreshed manually.
