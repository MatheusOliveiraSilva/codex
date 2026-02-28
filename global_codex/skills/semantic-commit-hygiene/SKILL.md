---
name: semantic-commit-hygiene
description: Use this skill when the user asks to create commits, organize commit groups, or prepare git history. It builds semantic commit groups by change type (feat/fix/refactor/docs/chore/test) and by file-set boundaries (added/modified/deleted) with clear commit messages.
---

# Semantic Commit Hygiene

## Purpose
Create clean, semantic commits that are easy to review and revert.

## When To Use
Use this skill when the user asks to:
- commit current changes,
- split changes into multiple commits,
- improve commit history quality,
- group changes by intent.

## Commit Grouping Rules
Always group commits by both:
1. **Intent/type**: `feat`, `fix`, `refactor`, `docs`, `chore`, `test`, `build`, `ci`, `perf`, `revert`.
2. **File-set coherence**: files in the same commit should represent one logical outcome.

Do not mix unrelated intents in one commit.

## File Change Classification
Before staging:
- list added files,
- list modified files,
- list deleted files,
- map each file to the dominant intent.

If a file contains mixed intent, either:
- split hunks into separate commits, or
- place it in the commit whose behavior impact is primary and explain the tradeoff.

## Commit Construction Workflow
1. Inspect workspace changes (`git status`, `git diff`, and if needed `git diff --staged`).
2. Propose semantic commit groups with a short rationale per group.
3. Stage per group only.
4. Create Conventional Commit messages:
   - `<type>(<scope>): <summary>`
   - include body when context/risk is non-obvious.
5. Validate the final history with `git log --oneline -n <count>`.

## Message Quality Rules
- Summary line: imperative and specific.
- Prefer repository domain scope (`agent`, `front`, `helix`, `ingestion`, etc.) when applicable.
- Mention behavioral impact in body for `feat`, `fix`, `refactor`.
- Avoid vague messages like "update files" or "changes".

## Safety Rules
- Never stage unrelated local changes silently.
- Never rewrite user history unless explicitly requested.
- If uncertain about grouping, present 2-3 grouping options and choose the safest default.

## Output Format
When done, provide:
- grouped commit list,
- message used for each commit,
- one-line reason each group is semantically isolated.
