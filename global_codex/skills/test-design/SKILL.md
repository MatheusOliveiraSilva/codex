---
name: test-design
description: Use this skill after recon and architecture planning to define the smallest complete test strategy, identify missing seams, and optionally create high-value tests before or alongside implementation.
---

# Test Design

## Purpose
Translate the approved plan into a concrete validation strategy with the right mix of unit, integration, contract, and smoke coverage.

## When To Use
- After `task-recon` and architecture planning are complete.
- Before implementing a non-trivial feature or refactor.
- When the user asks which tests should exist or what should fail first.
- When testability gaps need to be identified before code changes.

## Workflow
1. Read `01-recon.md`, `02-architecture-plan.md`, and `03-tradeoffs.md` first.
2. Convert acceptance criteria and known risks into explicit test cases.
3. Classify each case into the lightest useful layer:
   - unit,
   - integration,
   - contract,
   - smoke,
   - manual validation when automation is not practical yet.
4. Identify missing seams, fixtures, mocks, factories, or test data.
5. Prioritize high-risk and high-regression paths first.
6. If the user asks to create tests, start with the smallest high-value set that protects the plan.
7. Update `04-test-design.md` and `05-implementation-checklist.md`.

## Guardrails
- Do not recommend broad end-to-end suites when unit or integration coverage is enough.
- Every proposed test should tie back to a behavior, contract, or failure mode.
- Call out what will remain untested and why.
- Use smoke tests as fast sanity checks, not as proof of full correctness.

## Output Contract
Produce a test strategy that includes:
- prioritized test cases,
- expected layer for each case,
- setup needs such as mocks or fixtures,
- known gaps or manual checks,
- a clear link back to the architecture plan.

## Next Skills
- Trigger `implement-from-plan` when the plan and test strategy are ready for execution.
- Trigger `verify-and-harden` directly if the user only needs validation guidance for existing code.
