# Plan And Subagent Policy

## Plan Mode Handoff
Suggest a `Plan mode` handoff after checkpoint preparation when at least one of these is true:
- the task is new and non-trivial,
- the task spans multiple modules or repositories,
- framework constraints may materially change the design,
- architecture or rollout options are still open,
- the testing strategy is incomplete,
- contracts or integration boundaries may change.

Skip the handoff when the change is clearly local, low risk, and already well understood.

## Default Subagent Set
Use these roles when multi-agent is enabled:
- `recon`
- `framework_docs`
- `architecture`
- `testing`
- `observability`
- `contracts` when multiple repos or services are involved

## Spawn Rules
- New task: spawn the full default set immediately after context collection.
- Resumed task with checkpoint: spawn only the roles needed to refresh stale, missing, or high-risk sections.
- Complex planning step inside an existing task: spawn all relevant read-heavy roles again if the main agent would otherwise serialize deep analysis.
- Small local task: do not spawn by default.

## Main Agent Responsibilities
- own the checkpoint directory,
- reconcile conflicting findings,
- decide whether to suggest `Plan mode`,
- keep final planning artifacts coherent,
- keep implementation and final writes centralized unless the user requests otherwise.
