---
name: architecture-analyzer
description: Use this skill when a new feature, integration, or cross-module change requires architecture analysis, dependency mapping, and an implementation plan with minimal refactor scope.
---

# Architecture Analyzer

## Purpose
Produce a practical architecture analysis and implementation path before coding complex changes.

## When To Use
Trigger this skill when work includes at least one of the following:
- new feature crossing module boundaries,
- integration contract changes,
- event/stream workflow changes,
- persistence model evolution,
- extensibility concerns that suggest design patterns.

## Analysis Workflow
1. Map current architecture:
   - entrypoints,
   - service boundaries,
   - data contracts,
   - side effects.
2. Identify feature impact:
   - what must change,
   - what can remain stable,
   - what risks regressions.
3. Evaluate pattern opportunities only when they reduce complexity:
   - Strategy,
   - Enum-driven flow,
   - Factory,
   - Observer,
   - Chain of Responsibility.
4. Produce a minimal-change implementation plan:
   - ordered steps,
   - affected files/modules,
   - invariants to preserve,
   - testing and validation checkpoints.

## Anti-Overengineering Guardrails
- Do not propose broad rewrites by default.
- Avoid introducing abstractions without clear payoff.
- Keep existing stable interfaces unless change is required.

## Required Deliverable
Return a concise architecture brief containing:
- current-state map,
- proposed-state map,
- delta list (what changes and why),
- risk list and mitigations,
- acceptance checklist.

## Communication Style
Assume the reader has low repository context:
- use concrete examples,
- explain terminology briefly,
- tie each proposed change to a direct benefit.

## Next Skills
- Trigger `test-design` after the architecture brief is stable.
- Trigger `implement-from-plan` only after the plan and test strategy are approved.
