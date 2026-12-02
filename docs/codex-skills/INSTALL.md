# Installation and migration

## Cloud / Codex Web
1. Store the five SKILL.md folders under `.agents/skills/` in this GitHub repository.
2. In Codex Web, connect GitHub and select this repository as a working project when available. Follow the project/environment's documented skill discovery rules.
3. For another repository, copy or synchronize the relevant skill folders into that project's `.agents/skills/`, or use another documented supported shared skills location. Merely linking this repository does not globally activate the skills.
4. Reload the environment or open a fresh Codex session if discovery does not update immediately.

## Existing installations and retirement
1. Inventory currently active project/user skills and instructions, including AGENTS.md. Do not assume cloud inventory includes locally installed skills.
2. Compare descriptions, triggering rules and behaviors with the five candidates.
3. Back up affected existing skill folders outside discovery paths, with a version identifier.
4. Preserve unique behavior. Migrate only needed rules into the replacements.
5. Validate discovery, triggering, coding, and regression checks described in the adjacent EVALS.md.
6. Retire only a verified duplicate after approval; prefer reversible disablement over deletion.
7. Record which skills were retained, merged, or disabled, plus rollback steps.

## Important
Do not overwrite an existing AGENTS.md without reading and merging it. Do not delete user files, alter other repositories, or claim Codex tests succeeded without actual execution.
