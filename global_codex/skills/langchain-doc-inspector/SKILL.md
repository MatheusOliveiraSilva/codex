---
name: langchain-doc-inspector
description: Use this skill when changing LangChain/LangGraph code (graphs, nodes, prompts, tools, structured outputs, streaming callbacks, state contracts, or memory flow). It validates decisions against current official docs via llms.txt indexes before implementation.
---

# LangChain Doc Inspector

## Purpose
Validate LangChain/LangGraph implementation choices against current official documentation before coding.

## Sources
Read these references first:
- [references/sources.md](references/sources.md)

## Workflow
1. Fetch the latest doc indexes:
```bash
curl -s https://docs.langchain.com/llms.txt > /tmp/langchain.llms.txt
curl -s https://langchain-ai.github.io/langgraph/llms.txt > /tmp/langgraph.llms.txt
```
2. Locate the relevant sections/pages in those indexes for the task at hand.
3. Open the exact primary doc pages and extract concrete constraints (API contracts, lifecycle rules, deprecations).
4. Translate constraints into implementation decisions before editing code.
5. Include doc links in the change summary so decisions are auditable.

## Guardrails
- Do not rely on memory for LangChain/LangGraph behavior when code contracts are involved.
- Do not proceed with ambiguous API assumptions; inspect docs first.
- Prefer explicit contracts over fallback-heavy runtime behavior.
- Flag deprecations and version-sensitive behavior in the final summary.

## Output Contract
Report a short "Doc Inspection Notes" block containing:
- `what changed`,
- `which doc links were used`,
- `which constraints drove the implementation`,
- `which assumptions remain open`.
