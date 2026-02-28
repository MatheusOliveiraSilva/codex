# Global Agent Operating Guide

## Scope
These rules apply across all repositories on this machine unless a repo-local `AGENTS.md` adds stricter constraints.

## Macro Rules
- Start non-trivial work with planning, not implementation.
- Prefer minimal, targeted changes over broad rewrites.
- Preserve existing behavior unless the requested change requires otherwise.
- Validate contracts and invariants when touching integrations.
- Evaluate Strategy, enum-driven flow, Factory, Observer, and Chain of Responsibility only when they reduce complexity.
- Separate verified facts from inference.

## Workflow Index
Use the smallest entrypoint that matches the task:
- `planning-orchestrator`: default entry for first-pass or resumed work on non-trivial tasks; prepares checkpoints, suggests `Plan mode` when complexity warrants it, and spawns configured subagents for new tasks and complex planning steps.
- `task-recon`: deep repo and task discovery before design decisions.
- `framework-doc-inspector`: inspect current official framework docs before changing non-trivial framework-driven code in Python, TypeScript, Rust, Go, or similar ecosystems when doc resources exist.
- `architecture-analyzer`: produce the minimal-change architecture plan and tradeoffs.
- `test-design`: derive the right test strategy from the approved plan.
- `implement-from-plan`: execute the approved checkpoint without scope creep.
- `verify-and-harden`: run validation, smoke checks, and residual risk review.
- `semantic-commit-hygiene`: organize commits when commit work is requested.

## Checkpoint Index
Before creating a new plan, check:
1. `docs/exec-plans/active/<branch>/`
2. `.codex/checkpoints/<branch>/`

Prefer this file set:
- `00-task-context.md`
- `01-recon.md`
- `02-architecture-plan.md`
- `03-tradeoffs.md`
- `04-test-design.md`
- `05-implementation-checklist.md`
- `06-validation.md`

Reuse existing checkpoints before creating new ones.

## Plan Mode Index
Prefer a `Plan mode` handoff after context collection when at least one of these is true:
- the task is new and non-trivial,
- the task spans multiple modules or repositories,
- framework behavior or version-sensitive APIs may shape the design,
- there are multiple valid architectures or meaningful tradeoffs,
- contracts, rollout, or testing strategy are still open.

If those signals are absent and the change is small and local, continue in default mode.

## Multi-Agent Index
When multi-agent is enabled in `~/.codex/config.toml`, use configured subagents for read-heavy planning work.
- On a new task, spawn the full planning set by default.
- On resumed work, spawn only the roles needed to refresh stale or missing context.
- On simple local changes, skip subagents unless a specific risk justifies parallel analysis.

## Global Vs Local
Keep global configuration for horizontal behavior, shared workflow skills, and generic MCP access.
Keep repo-local `AGENTS.md`, skills, and MCP servers for repository-specific commands, contracts, environments, and domain rules.

## Mandatory Review And Final Summary
Every delivery must end with:
- a review of what changed,
- risks and tradeoffs,
- what was not changed and why,
- concrete examples that assume the reader is new to the repository.

Use simple language and explicit examples instead of implicit assumptions.

## Verbosity Standard
- Be detailed where decisions, risks, and architecture matter.
- Be concise for routine operational steps.
- Optimize for clarity over brevity.

## Implementation Safety Defaults
- Preserve existing behavior unless change is explicitly requested.
- Validate contracts and invariants when touching integration paths.
- Keep changes scoped to the requested outcome.
- Always state test/verification status and any gaps.

## Commit Hygiene
When the user asks to commit or organize commits, trigger `semantic-commit-hygiene` skill.
