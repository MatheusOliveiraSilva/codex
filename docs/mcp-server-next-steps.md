# Next Steps Para MCP Servers No Repo

## Objetivo
Depois da camada global estar pronta, o proximo passo aqui dentro do repo deve ser criar MCP servers locais que conectem contexto de task e sinais operacionais ao Codex sem inventar um orquestrador proprio.

## O Que Ja Deve Ficar Global
- `~/.codex/AGENTS.md` com o workflow padrao de planning e checkpoint.
- Skills globais para recon, planejamento, teste, implementacao e verificacao.
- MCPs globais horizontais quando fizer sentido: board, logs, screenshot, HTTP probes, schema diff e docs lookup.

## Escopo Da V1 No Repo
Criar dois MCP servers locais, com responsabilidades separadas:

1. `task-context-mcp`
Responsavel por task metadata, transcriptos, decisoes e retrieval hibrido.

2. `dev-observability-mcp`
Responsavel por probes, screenshots, logs, diffs de schema e checks operacionais.

## Estrutura Sugerida
```text
mcp/
  task-context/
    server/
    adapters/
    storage/
    tests/
  dev-observability/
    server/
    adapters/
    tests/
  shared/
    schemas/
    utils/
```

## Ordem Recomendada
1. Definir o contrato do `task-context-mcp`.
Ferramentas iniciais sugeridas:
- `get_task(task_id)`
- `get_task_goal(task_id)`
- `list_acceptance_criteria(task_id)`
- `retrieve_task_info(query, task_id=None, top_k=8)`
- `get_task_decisions(task_id)`
- `list_open_questions(task_id)`
- `list_related_tasks(task_id)`
- `upsert_transcript(task_id, source)`

2. Definir ingestao e armazenamento local.
Recomendacao pragmatica para v1:
- SQLite para metadata e estado local.
- FTS5 para busca lexical.
- indice vetorial local apenas para transcriptos e comentarios longos.
- ranking hibrido no `retrieve_task_info`.

3. Implementar adapters externos sem acoplar a um board unico.
Comece com interfaces para:
- Jira
- GitHub Issues
- Linear
- anexos e transcriptos locais

4. Criar o `dev-observability-mcp`.
Ferramentas iniciais sugeridas:
- `run_http_probe(target)`
- `capture_screenshot(target)`
- `collect_recent_logs(service, window_minutes)`
- `diff_schema(left, right)`
- `read_healthcheck(target)`
- `list_runtime_warnings(service)`

5. Conectar ao Codex em modo local primeiro.
- Use transporte simples na v1.
- So depois mova o que fizer sentido para config global.
- Se uma tool for util so neste workspace, mantenha em `.codex/config.toml` do repo.

6. Validar com um fluxo real de feature.
Cenario minimo:
- abrir uma task real,
- ingerir transcript,
- gerar checkpoint com `planning-orchestrator`,
- recuperar contexto via MCP,
- desenhar testes,
- implementar e validar.

## O Que Nao Fazer Na V1
- Nao criar scheduler complexo.
- Nao criar multi-agent custom fora do Codex.
- Nao automatizar escrita no board sem guardrails.
- Nao tentar resolver memoria global sofisticada antes do retrieval basico funcionar bem.

## Criterio De Sucesso
A v1 esta boa quando um agente consegue:
- entender uma task usando board + transcript,
- recuperar fatos relevantes sem retrabalho,
- montar plano com tradeoffs,
- sugerir testes coerentes,
- e executar validacoes operacionais simples no mesmo repo.
