---
name: framework-doc-inspector
description: Use this skill before changing non-trivial framework-driven code. It inspects current official docs through llms.txt, MCP-accessible docs, or primary documentation based on a modular framework-to-resource map.
---

# Framework Doc Inspector

## Purpose
Reduce framework-specific guesswork by grounding implementation decisions in current official documentation.

## Read First
- [references/framework-resource-index.md](references/framework-resource-index.md)

Load only the framework reference files relevant to the task.

## When To Use
- The task depends on non-trivial framework behavior, lifecycle rules, or version-sensitive APIs.
- The code change touches framework contracts in Python, TypeScript, Rust, Go, or similar ecosystems.
- The implementation relies on tool decorators, runtime hooks, middleware, graph/state contracts, transport layers, or framework-specific testing patterns.

## Workflow
1. Identify which framework or library is driving the behavior change.
2. Check the framework resource index and load the matching reference file.
3. Prefer resources in this order:
   - official documentation exposed through MCP,
   - official `llms.txt` or `llms-full.txt`,
   - official primary docs pages.
4. Open only the exact docs needed for the task and extract the concrete constraints.
5. Translate the constraints into implementation and testing decisions.
6. Record the links or resources used so later planning steps can audit the decisions.

## Guardrails
- Do not rely on memory when framework contracts are involved.
- Do not inspect third-party summaries when primary docs are available.
- If the framework is missing from the map, say so and either add a new reference entry or fall back to official docs directly.
- Distinguish clearly between official docs, MCP-provided docs, and inference.

## Output Contract
Return a short "Framework Inspection Notes" block containing:
- `framework`,
- `which resources were used`,
- `which constraints matter for this task`,
- `which assumptions remain open`.

## Next Skills
- After framework inspection during planning, continue with `architecture-analyzer`.
- If planning is already stable and the task is purely validation-oriented, continue with `test-design`.
