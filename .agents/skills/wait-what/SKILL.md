---
name: wait-what
description: Examine consequential contradictions, risky assumptions, permissions, and incompatible requirements before code changes.
---

# wait-what

## Procedure
1. Compare the user's current request, prior confirmed decisions, live code, tests, data contracts, and applicable instructions.
2. Record each issue as evidence, severity (blocker/warning), impact, and smallest corrective action.
3. Detect contradictory pricing/status rules, unsafe data migrations, leakage of secrets, authorization gaps, incompatible platform assumptions, and tests contradicting requested behavior.
4. Resolve low-impact, reversible uncertainties using clear documented assumptions.
5. Stop for user input only if a consequential, irreversible, unsafe, or unauthorized decision cannot be safely defaulted.
6. Re-check the corrected plan and transfer actionable changes to implement-spec.

Do not escalate minor discrepancies into blockers or silently override explicit requirements. Do not run destructive operations.
