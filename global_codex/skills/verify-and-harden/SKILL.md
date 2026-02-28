---
name: verify-and-harden
description: Use this skill after implementation to run the right validation set, record what passed or was skipped, and summarize residual risks, smoke checks, and operational hardening needs.
---

# Verify And Harden

## Purpose
Validate the change, record the exact evidence collected, and capture the remaining operational risks before the task is considered complete.

## When To Use
- After `implement-from-plan`.
- When the user asks for final validation, smoke checks, or hardening.
- Before preparing a PR summary or handoff.

## Workflow
1. Read `04-test-design.md`, `05-implementation-checklist.md`, and `06-validation.md` if it already exists.
2. Run the narrowest reliable validation set available in the repo:
   - lint,
   - typecheck,
   - targeted tests,
   - integration or contract tests,
   - smoke tests,
   - schema diff, HTTP probes, log checks, or screenshots when the environment supports them.
3. Record which commands ran, which checks passed, which failed, and which were skipped.
4. Summarize residual risks, observability notes, rollout concerns, and follow-up work.
5. Update `06-validation.md`.

## Guardrails
- Do not claim a check passed if it was not run.
- Separate measured results from inferred confidence.
- Prefer fast smoke checks for operational sanity before expensive suites when sequencing matters.
- If validation is blocked by environment or credentials, say so explicitly.

## Output Contract
Produce a validation summary that includes:
- commands and checks executed,
- pass or fail status,
- skipped checks with reasons,
- residual risks and monitoring notes,
- remaining follow-up items if any.

## Next Skills
- If validation exposes plan drift or missing coverage, return to `test-design` or `architecture-analyzer`.
- If the work is complete and commit organization is requested, trigger `semantic-commit-hygiene`.
