---
name: implement-spec
description: Implement a clear coding specification with targeted changes, tests, regression coverage, and an evidence-based completion report.
---

# implement-spec

## Procedure
1. Inspect applicable AGENTS.md, project structure, source, tests, current changes, and existing contracts.
2. Map each acceptance criterion to an edit and a verification step. Prefer minimal cohesive changes over rewrites.
3. Keep unrelated user changes intact. Protect secrets, credentials, and access boundaries. Avoid introducing new dependencies without need.
4. Implement in small, reviewable units. Diagnose the root cause for bug fixes and handle boundary/error cases.
5. Run relevant available lint, type checks, unit/integration tests, builds, and regression tests. Test the primary user flow where tooling permits.
6. Inspect the resulting diff for unrelated changes, accidental credentials, or unintended behavior.
7. Report files changed, requirement coverage, tests run and exact outcomes, untested items, limitations, and rollback options.

## Guardrails
Do not claim tests were run if they were not. Do not deploy, delete data, disable safeguards, or alter unrelated branches without authorization. For cloud repositories, use a feature branch and PR for substantive edits where practical.
