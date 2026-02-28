# Framework Resource Index

Use this file as the router for framework documentation sources. Keep entries small here and place framework-specific details in separate files under `references/frameworks/`.

## Selection Rules
- Prefer the framework file whose runtime and language match the task.
- Prefer official MCP docs access when available.
- Otherwise prefer official `llms.txt`.
- Otherwise fall back to official docs pages.
- Add new frameworks as new files instead of bloating this index.

## Available Framework References
- [frameworks/fastmcp.md](frameworks/fastmcp.md) for Python MCP server and client work with FastMCP.
- [frameworks/langchain-langgraph.md](frameworks/langchain-langgraph.md) for LangChain and LangGraph Python or TypeScript work.

## Extension Pattern
When adding a new framework reference, keep the file focused on:
- official sources,
- preferred access order,
- common trigger areas,
- notes that affect implementation choices.
