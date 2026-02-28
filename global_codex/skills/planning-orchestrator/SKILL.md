---
name: planning-orchestrator
description: Use this skill when starting or resuming a non-trivial task that needs checkpointed planning, repo recon, architecture decisions, tradeoffs, and a test-first execution path across one or more repositories.
---

# Planning Orchestrator

## Purpose
Coordinate the planning phase for non-trivial work and keep branch-level checkpoints reusable across threads.

## Read First
- [references/plan-and-subagent-policy.md](references/plan-and-subagent-policy.md)

## When To Use
- First time working on a task or branch.
- Resuming work after a pause or a new thread.
- Cross-module or cross-repo changes.
- Any request that asks to understand, plan, compare tradeoffs, or avoid overengineering before coding.

## Checkpoint Workflow
1. Detect the current branch with `git rev-parse --abbrev-ref HEAD`.
2. Look for an existing checkpoint directory in this order:
   - `docs/exec-plans/active/<branch>/`
   - `.codex/checkpoints/<branch>/`
3. If the directory exists, read the numbered files before making new claims.
4. Reuse and update the existing artifacts instead of creating parallel plans.
5. If no checkpoint exists, create one and keep the file set stable.

Use this default file set:
- `00-task-context.md`
- `01-recon.md`
- `02-architecture-plan.md`
- `03-tradeoffs.md`
- `04-test-design.md`
- `05-implementation-checklist.md`
- `06-validation.md`

## Orchestration Workflow
1. Gather task facts from MCP, issue trackers, transcripts, or user input.
2. Determine whether the task is new, resumed, simple, or complex.
3. If the task is new and multi-agent is enabled, spawn the full planning subagent set in parallel:
   - recon,
   - framework docs,
   - architecture,
   - testing,
   - observability,
   - contracts when multiple repos or services are involved.
4. If the task is resumed, spawn only the subagents needed to refresh stale or missing context.
5. Run `task-recon` to map impacted modules, contracts, and unknowns.
6. If the task depends on non-trivial framework behavior, run `framework-doc-inspector` before locking implementation decisions.
7. Run `architecture-analyzer` to build the minimal-change solution path.
8. Run `test-design` to define the smallest complete validation set.
9. Consolidate the results into the checkpoint files.
10. If the task matches the `Plan mode` criteria in the policy reference, suggest a `Plan mode` handoff and stop after the checkpoint is ready unless the user explicitly asks to continue in default mode.
11. If the task is small and local, continue without a `Plan mode` handoff.

## Output Contract
Produce or update a checkpoint directory that contains:
- a fact-based task summary,
- a repo recon report,
- the proposed architecture plan,
- explicit tradeoffs and rejected alternatives,
- the test strategy,
- an implementation checklist,
- validation expectations.

## Guardrails
- Do not implement code during the planning phase unless the user explicitly asks for it.
- Separate verified facts from inference.
- Do not recreate a plan when a reusable checkpoint already exists.
- Keep the plan minimal, concrete, and ordered.
- Prefer repository docs and code as the system of record; do not turn `AGENTS.md` into a knowledge dump.
- Treat subagents as read-heavy specialists. Keep writing and final decisions in the main agent unless the user explicitly wants otherwise.

## Next Skills
- Trigger `task-recon` first when task and repo shape are still unclear.
- Trigger `framework-doc-inspector` when framework contracts may drive the design.
- Trigger `architecture-analyzer` once the task facts are grounded.
- Trigger `test-design` after the plan and tradeoffs are stable.
- Suggest `Plan mode` before implementation when the checkpoint reveals unresolved tradeoffs, contract risk, cross-repo impact, or framework-driven ambiguity.
