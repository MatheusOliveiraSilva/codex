# Codex Global Operating System

This repository documents and versions a global Codex setup for local development on Mac, with a focus on:

- consistent behavior across repositories,
- checkpointable planning,
- skills as reusable playbooks,
- subagents for parallel analysis,
- optional `Plan mode` at the right moment,
- preparation for global MCPs and repo-level MCPs.

The goal is not to replace Codex with a custom orchestrator. The goal is to improve the environment so the agent can operate better.

## What Is Being Versioned

The [`global_codex/`](./global_codex) folder mirrors the portable and intentional part of the current `~/.codex` setup:

- `AGENTS.md`
- `config.toml`
- `agents/`
- `skills/` that are custom or relevant to the workflow

It does not include:

- `auth.json`
- caches
- local SQLite state
- shell snapshots
- app-generated global state
- vendor imports and built-in system content that are not part of your authored setup

This was designed so you can:

1. version the behavior and playbooks of your environment,
2. transfer the setup to another machine,
3. evolve the system explicitly and auditably.

## Setup Philosophy

The design has five principles:

1. Global `AGENTS.md` should be short and index-like.
It defines macro rules and entrypoints. It should not become an encyclopedia.

2. Skills carry workflow, not `AGENTS.md`.
Each skill has a clear role, specific references, and suggested next skills.

3. A checkpoint is an artifact, not magic memory.
Working state should live in versionable files such as `docs/exec-plans/active/<branch>/`.

4. `Plan mode` should enter only when there is a real decision to make.
It should not be used to discover the repository from scratch. First the agent prepares, then the planner consolidates.

5. Subagents do heavy reading in parallel.
They exist to accelerate recon, docs, tradeoffs, testing, and observability. Final writing stays centralized in the main agent.

## Global Rules And Why They Exist

The main rules currently live in [`global_codex/AGENTS.md`](./global_codex/AGENTS.md).

### Macro Rules

- `Start non-trivial work with planning, not implementation.`
Reason: reduces rework and impulsive patching on architectural or cross-boundary tasks.

- `Prefer minimal, targeted changes over broad rewrites.`
Reason: preserves stability and avoids overengineering.

- `Preserve existing behavior unless the requested change requires otherwise.`
Reason: protects against silent regressions.

- `Validate contracts and invariants when touching integrations.`
Reason: most expensive failures appear at boundaries between modules, repos, and services.

- `Evaluate Strategy, enum-driven flow, Factory, Observer, and Chain of Responsibility only when they reduce complexity.`
Reason: patterns are complexity-reduction tools, not goals by themselves.

- `Separate verified facts from inference.`
Reason: checkpoints, plans, and implementation become more auditable and less prone to hallucination.

### Workflow Index

- `planning-orchestrator`
The main entrypoint for new or resumed work. It prepares context, checkpoints, subagents, and decides whether it should suggest `Plan mode`.

- `task-recon`
Used when the codebase still lacks a real impact map.

- `framework-doc-inspector`
Used when a non-trivial framework or library may dictate the solution. It generalizes the case that was previously specific to LangChain.

- `architecture-analyzer`
Used to turn context into a minimal, defensible plan.

- `test-design`
Used to define the smallest complete test set.

- `implement-from-plan`
Used to execute with scope discipline.

- `verify-and-harden`
Used to close the task with real validation evidence.

- `semantic-commit-hygiene`
Used only when commit organization becomes part of the task.

### Checkpoint Index

It forces the agent to look for a checkpoint before creating a new plan.

Reason:

- avoids rework across threads,
- allows work to resume after a pause,
- makes feature state readable for both humans and agents.

Expected files:

- `00-task-context.md`
- `01-recon.md`
- `02-architecture-plan.md`
- `03-tradeoffs.md`
- `04-test-design.md`
- `05-implementation-checklist.md`
- `06-validation.md`

### Plan Mode Index

It tells the agent when it should suggest `Plan mode`.

Reason:

- leverage the native Codex tool,
- avoid duplicating a planner inside skills,
- use the planner only when real ambiguity exists.

Today the handoff is recommended when at least one of these signals is true:

- the task is new and non-trivial,
- multiple modules or repositories are involved,
- the framework is version-sensitive,
- more than one architecture is plausible,
- there is contract risk,
- rollout or testing is still open.

### Multi-Agent Index

It tells the agent when subagents should enter the flow.

Reason:

- new tasks benefit from fast breadth-first analysis,
- complex steps benefit from parallel reading,
- simple tasks do not need the overhead.

Current policy:

- new task: full spawn by default,
- resumed task: selective spawn,
- complex step: respawn relevant roles,
- small/local change: skip subagents unless a specific risk justifies them.

## Skills And How They Complement Each Other

### `planning-orchestrator`

Role:

- detect the branch,
- hydrate or create the checkpoint,
- spawn subagents,
- trigger recon and framework inspection,
- consolidate material,
- suggest `Plan mode` when appropriate.

What we want to achieve:

- strong context from the start of a new task,
- resumed work without rework,
- a single workflow entrypoint.

### `task-recon`

Role:

- map affected modules,
- identify entrypoints, contracts, side effects, and existing tests.

What we want to achieve:

- a real understanding of the codebase before proposing design.

### `framework-doc-inspector`

Role:

- consult official framework docs through MCP, `llms.txt`, or primary docs,
- extract the constraints that truly affect implementation and testing.

What we want to achieve:

- remove reliance on agent memory for fast-moving frameworks,
- make the workflow modular by framework.

### `architecture-analyzer`

Role:

- turn context into a minimal architecture proposal,
- show delta, risks, mitigations, and checklist.

What we want to achieve:

- a defensible solution without unnecessary refactoring.

### `test-design`

Role:

- derive the right tests from the approved plan,
- choose the cheapest layer that still protects behavior.

What we want to achieve:

- quality without defaulting to too much end-to-end testing.

### `implement-from-plan`

Role:

- implement without scope creep,
- keep the checklist aligned with the agreed plan.

What we want to achieve:

- disciplined execution without risky improvisation.

### `verify-and-harden`

Role:

- run real validation,
- record what was executed,
- point out residual risks.

What we want to achieve:

- closure based on evidence, not assumption.

### `langchain-doc-inspector`

Role:

- specialized legacy/compatibility skill for LangChain and LangGraph.

What we want to achieve:

- keep a specialized variant while the generic framework-based approach matures.

## Subagents And How They Complement Each Other

The subagents live in [`global_codex/agents/`](./global_codex/agents) and are registered in [`global_codex/config.toml`](./global_codex/config.toml).

### `recon`

Goal:

- breadth-first scan of the repo,
- find modules, contracts, tests, side effects, and gaps.

Why it exists:

- recon is usually read-heavy and parallelizable.

### `framework_docs`

Goal:

- find official framework constraints.

Why it exists:

- official docs and `llms.txt` require specialized reading that is worth isolating.

### `architecture`

Goal:

- build design options, tradeoffs, and risks.

Why it exists:

- helps the main agent avoid serializing the entire architectural reasoning process.

### `testing`

Goal:

- propose the test matrix, mocks, fixtures, and gaps.

Why it exists:

- test strategy is its own reasoning track.

### `observability`

Goal:

- think about smoke checks, probes, logs, screenshots, health checks, and operational risk.

Why it exists:

- operational validation is often forgotten when the focus stays only on code.

### `contracts`

Goal:

- check API, schema, payload, event, and boundary compatibility across repos.

Why it exists:

- contract problems are expensive and are good candidates for specialized analysis.

## How Skills And Subagents Work Together

- Skills define the workflow.
- Subagents accelerate specific parts of that workflow.
- The main agent remains the owner of the checkpoint and the final output.

In other words:

- skill = playbook
- subagent = parallel specialist
- `AGENTS.md` = index and macro rules
- checkpoint = auditable operational memory

## How `Plan mode` Fits In

The setup does not try to replace the native Codex planner.

The idea is:

1. the agent gathers context, consults MCPs, reads docs, runs subagents, and prepares the checkpoint,
2. if it detects a meaningful decision, it suggests `Plan mode`,
3. the user voluntarily enters `Plan mode`,
4. the workflow then returns to implementation and validation.

This avoids two bad extremes:

- entering `Plan mode` too early, without context,
- never using `Plan mode`, even on architecturally ambiguous tasks.

## Mermaid: Main Flow

```mermaid
flowchart LR
    A["Default mode: preparation"] --> B["Checkpoint hydrate/create"]
    B --> C["Task + repo + MCP context"]
    C --> D{"New task?"}
    D -- "Yes" --> E["Full subagent spawn"]
    D -- "No" --> F["Selective spawn or none"]
    E --> G["Consolidate findings"]
    F --> G
    G --> H{"Criteria for Plan mode?"}
    H -- "Yes" --> I["Suggest Plan mode"]
    H -- "No" --> J["Continue in default mode"]
    I --> K["Plan finalized by the planner"]
    J --> L["Implementation and validation"]
    K --> L
```

## Mermaid: New Task With No Existing Checkpoint

```mermaid
flowchart TD
    A["New task"] --> B["planning-orchestrator"]
    B --> C["Create checkpoint"]
    C --> D["Spawn: recon + framework_docs + architecture + testing + observability"]
    D --> E["task-recon"]
    E --> F{"Non-trivial framework?"}
    F -- "Yes" --> G["framework-doc-inspector"]
    F -- "No" --> H["architecture-analyzer"]
    G --> H
    H --> I["test-design"]
    I --> J{"Suggest Plan mode?"}
    J -- "Yes" --> K["Stop at checkpoint and hand off"]
    J -- "No" --> L["implement-from-plan"]
    L --> M["verify-and-harden"]
```

## Mermaid: Resumed Task With Checkpoint

```mermaid
flowchart TD
    A["New thread on an existing branch"] --> B["planning-orchestrator"]
    B --> C["Read 00-06 from the checkpoint"]
    C --> D{"Are there stale or incomplete sections?"}
    D -- "Yes" --> E["Selective subagent spawn"]
    D -- "No" --> F["Use checkpoint as the base"]
    E --> G["Update recon, tradeoffs, tests, validation"]
    G --> H{"Is ambiguity still present?"}
    F --> H
    H -- "Yes" --> I["Suggest Plan mode"]
    H -- "No" --> J["Continue to implementation or validation"]
```

## Mermaid: Task With LangGraph + FastMCP

```mermaid
flowchart TD
    A["Task with LangGraph and FastMCP"] --> B["planning-orchestrator"]
    B --> C["Full subagent spawn"]
    C --> D["framework_docs loads the right refs"]
    D --> E["Official LangGraph docs"]
    D --> F["Official FastMCP docs"]
    E --> G["Graph/state/tool constraints"]
    F --> H["Transport/resource/tool constraints"]
    G --> I["architecture-analyzer"]
    H --> I
    I --> J["test-design"]
    J --> K["Plan mode to close interfaces and tradeoffs"]
    K --> L["implement-from-plan"]
    L --> M["verify-and-harden with smoke/probes"]
```

## Versioned Structure

```text
global_codex/
  AGENTS.md
  config.toml
  agents/
    architecture.md
    contracts.md
    framework-docs.md
    observability.md
    recon.md
    testing.md
  skills/
    architecture-analyzer/
    framework-doc-inspector/
    implement-from-plan/
    langchain-doc-inspector/
    planning-orchestrator/
    semantic-commit-hygiene/
    task-recon/
    test-design/
    verify-and-harden/
```

## How To Install This On Another Mac

### Prerequisites

- Codex Desktop or Codex CLI installed
- an existing `~/.codex/` directory or permission to create it

### Step By Step

1. Copy the `global_codex/` folder from this repository to the other machine.

2. Back up the existing setup on the other Mac:

```bash
mv ~/.codex ~/.codex.backup.$(date +%Y%m%d-%H%M%S)
mkdir -p ~/.codex
```

3. Copy the versioned files:

```bash
cp global_codex/AGENTS.md ~/.codex/AGENTS.md
cp global_codex/config.toml ~/.codex/config.toml
mkdir -p ~/.codex/agents ~/.codex/skills
cp -R global_codex/agents/. ~/.codex/agents/
cp -R global_codex/skills/. ~/.codex/skills/
```

4. Open Codex again.

5. Verify that the setup loaded:

- check `~/.codex/config.toml`,
- check `~/.codex/AGENTS.md`,
- check that `~/.codex/skills/planning-orchestrator/` exists,
- check that `~/.codex/agents/` contains the subagents.

### What You Will Likely Adjust On The Other Machine

- global MCPs and credentials
- machine-specific local paths
- additional frameworks in `framework-resource-index`

### What Should Not Be Copied Blindly

- `auth.json`
- caches
- sqlite
- app state
- any local secret

## What We Expect The Agent To Do

On a new task:

1. prepare context,
2. create the checkpoint,
3. spawn subagents,
4. consolidate facts,
5. inspect frameworks when needed,
6. produce a minimal plan,
7. suggest `Plan mode` when there is a meaningful decision,
8. implement only after the plan,
9. validate with real evidence.

On a resumed task:

1. read the checkpoint,
2. avoid rework,
3. update only what became stale,
4. suggest `Plan mode` only if the checkpoint is no longer sufficient,
5. continue to implementation or validation.

## What Is Still Out Of Scope

This repository still does not implement:

- real MCP servers,
- an automatic setup installer,
- automatic sync between machines,
- automatic handoff into `Plan mode`,
- per-machine credential policy.

These items are out of scope because the goal here is to first consolidate the agent operating model.

## Repository References

- [`global_codex/`](./global_codex): portable snapshot of the global setup
- [`docs/mcp-server-next-steps.md`](./docs/mcp-server-next-steps.md): next step for repo-local MCPs
