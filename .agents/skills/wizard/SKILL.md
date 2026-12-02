---
name: wizard
description: Design and guide multi-stage coding projects through a concise implementable specification, without unnecessary approval gates.
---

# wizard

## When to use
Use for complex feature development, data integrations, architecture changes, and multi-step migrations. Skip for routine edits.

## Procedure
1. Inspect the repository, existing architecture, tests, relevant AGENTS.md, prior decisions, and constraints.
2. Define outcomes, users, scope, non-goals, inputs/outputs, data flows, interfaces, permissions, constraints, failure handling, and acceptance criteria.
3. Highlight material gaps and invoke to-questionnaire only if a decision cannot responsibly be defaulted.
4. Invoke wait-what for conflicting business rules, data-loss risk, unsafe migrations, or authorization uncertainty.
5. Create a short phased plan with reversible checkpoints and explicit test evidence.
6. Start implementation when authorized and the requirement is clear; do not force repeated approvals.

## Output
Give the minimum viable specification, dependencies, milestones, acceptance checks, and unresolved risks. Delegate coding and verification to implement-spec.
