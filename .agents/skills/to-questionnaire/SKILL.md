---
name: to-questionnaire
description: Ask essential questions only when unresolved requirements materially change the solution. Do not use for straightforward requests.
---

# to-questionnaire

## When to use
Use when multiple independent missing decisions substantially affect scope, data, permissions, safety, or acceptance. Prefer a single conversational question if only one fact is missing.

## Procedure
1. Read the current request, applicable AGENTS.md, prior project decisions, and available source files before asking.
2. Separate known facts, assumptions, and actual blockers. Never re-ask an answered question.
3. Ask the smallest number of questions that can change implementation, grouping only necessary independent decisions.
4. For each question, provide a recommended default and explain material tradeoffs briefly. Accept partial answers.
5. Record decisions, defaults, remaining blockers, and objective acceptance criteria.

## Handoff
Pass an agreed decision summary to wizard or implement-spec. Do not make implementation or external mutations under this skill alone.

## Guardrails
Avoid forms and lengthy interviews where a reversible default is safe. Never use questioning to postpone feasible work.
