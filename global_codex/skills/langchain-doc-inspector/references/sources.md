# LangChain / LangGraph Sources

## Primary Indexes
- LangChain docs index: `https://docs.langchain.com/llms.txt`
- LangGraph docs index: `https://langchain-ai.github.io/langgraph/llms.txt`

## Quick Fetch Commands
```bash
curl -s https://docs.langchain.com/llms.txt > /tmp/langchain.llms.txt
curl -s https://langchain-ai.github.io/langgraph/llms.txt > /tmp/langgraph.llms.txt
```

## Grep Patterns
Use these keywords to find relevant pages quickly:
- `StateGraph`, `add_conditional_edges`, `subgraph`, `tools_condition`
- `structured output`, `Pydantic`, `ToolMessage`, `AIMessage`
- `astream`, `streaming`, `callbacks`
- `memory`, `thread`, `checkpoint`

## Rule
Prefer official LangChain/LangGraph docs over third-party examples when behavior/contract is in doubt.
