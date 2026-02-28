---
name: implement-from-plan
description: Use this skill to implement an already approved plan without scope creep. It reads the active checkpoint, follows the agreed test strategy, and updates the checklist as code changes land.
---

# Implement From Plan

## Purpose
Execute the approved plan with minimal scope, explicit checklist updates, and tight alignment to the planned tests.

## When To Use
- The architecture plan and test design are already approved.
- The task is ready to move from planning into code.
- Work must stay aligned to an existing checkpoint instead of being redesigned mid-flight.

## Workflow
1. Read `02-architecture-plan.md`, `03-tradeoffs.md`, `04-test-design.md`, and `05-implementation-checklist.md`.
2. Confirm whether the assumptions are still true in the current branch.
3. Prefer creating or updating the highest-value tests first when feasible.
4. Implement in the smallest meaningful slices.
5. Update the checklist and note any deviations from plan with reasons.
6. Hand off to `verify-and-harden` when code changes are complete.

## Guardrails
- Do not silently expand scope beyond the approved plan.
- Do not change external contracts without updating tests, docs, and the plan.
- If new evidence invalidates the plan, stop and return to planning instead of improvising.
- Keep refactors local unless they are required to support the approved change.

## Output Contract
Leave the checkpoint with:
- completed checklist items,
- deviations called out explicitly,
- code changes tied back to the planned behavior,
- a ready handoff for final verification.

## Next Skills
- Trigger `verify-and-harden` after implementation is complete.
- If implementation reveals invalid assumptions, return to `planning-orchestrator` or `architecture-analyzer` instead of continuing blindly.
