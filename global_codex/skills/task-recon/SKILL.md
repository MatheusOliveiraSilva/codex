---
name: task-recon
description: Use this skill for first-pass task discovery in a repo or workspace. It maps impacted modules, contracts, entrypoints, dependencies, existing tests, and unknowns before architecture decisions or code changes.
---

# Task Recon

## Purpose
Build a reliable understanding of the task and the affected code before proposing design or implementation changes.

## When To Use
- First contact with a task, branch, or repository.
- A repo that has unclear architecture or multiple integration points.
- A workspace with multiple repos that communicate through contracts.
- Any time the current plan lacks a concrete map of impacted code.

## Workflow
1. Read the task facts first: ticket, acceptance criteria, transcript, notes, and linked artifacts when available.
2. Read the nearest `AGENTS.md` files and the main architecture docs before scanning code.
3. Identify entrypoints, service boundaries, side effects, data contracts, and ownership hints.
4. Map the modules and files most likely to change.
5. Inspect the current tests around those areas: unit, integration, contract, smoke, or manual scripts.
6. Record unknowns, conflicting facts, and blockers separately from confirmed observations.
7. Update `00-task-context.md` and `01-recon.md` in the active checkpoint directory.

## Output Contract
Return a recon summary with:
- the task in plain language,
- impacted modules and why they matter,
- contract surfaces and integration points,
- existing tests and coverage gaps,
- open questions and missing facts,
- a clear handoff for architecture planning.

## Guardrails
- Do not implement code in this phase.
- Do not propose sweeping refactors without evidence from the codebase.
- Prefer direct file and contract references over vague summaries.
- Use sub-agents for large read-heavy exploration when the workspace is broad.

## Next Skills
- Trigger `framework-doc-inspector` if the impacted area depends on non-trivial framework behavior.
- Trigger `architecture-analyzer` once the affected modules and constraints are mapped.
