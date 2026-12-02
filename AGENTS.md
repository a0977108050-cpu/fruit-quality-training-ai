# Codex Skills 2.0 project guidance

This repository contains reusable skills under `.agents/skills/`. Use the smallest suitable set for a task.

- Clear implementation request: follow `implement-spec`.
- Complex architecture or migration: use `wizard` first.
- Ask essential unanswered questions only: `to-questionnaire`.
- Material contradictions, permissions, safety or data-loss risks: `wait-what`.
- Meaningful review and skill consolidation: `retro`.

Read `docs/codex-skills/WORKFLOW.md` for routing, `docs/codex-skills/INSTALL.md` for discovery/migration and `docs/codex-skills/EVALS.md` for test scenarios. Preserve existing behavior and unrelated changes. Never claim unrun tests passed. Do not disable or remove legacy skills without an inventory, backup, validation and appropriate approval.

## Project-specific safeguards
- Preserve the existing HTML/CSS/JavaScript training application, quiz behavior, scoring and image references unless the user requests changes. Verify learning and quiz navigation with synthetic data when modifying behavior.
