# POC 2 — Coordenador e subagentes em paralelo com o Claude Agent SDK

Estudo de caso para a certificação Anthropic sobre **orquestração multiagente**, no padrão coordenador → subagentes.

A POC usa o [Claude Agent SDK](https://code.claude.com/docs/en/agent-sdk) para montar um **coordenador** que divide uma pesquisa em três partes e dispara **três subagentes em paralelo**, cada um com o próprio contexto. Depois, o coordenador junta os resultados em uma comparação final.

O exemplo é pequeno de propósito (três arquivos locais) para que cada peça do padrão apareça na tela: a delegação, o paralelismo, o isolamento de contexto e a agregação.

---

## O cenário

O usuário pede: *"Compare the RAG benchmark numbers for pgvector, qdrant, and weaviate at 10M-vector scale..."*

Cada banco vetorial tem um relatório em `benchmarks/<banco>_benchmark.md`. O trabalho é dividido assim:

| Etapa | Quem faz | O que entra no contexto de quem faz |
| ----- | -------- | ----------------------------------- |
| 1. Decompor a pesquisa | Coordenador | Pedido do usuário + system prompt do coordenador + descrição do subagente `researcher` |
| 2. Ler e extrair as métricas | 3 instâncias do `researcher`, **em paralelo** | Só o prompt que o coordenador escreveu para aquele banco + o arquivo que ele leu |
| 3. Agregar e recomendar | Coordenador | As **três linhas de JSON** devolvidas pelos subagentes, e não os três arquivos inteiros |

> **Lição central:** um subagente começa com o **contexto vazio**. Ele não vê a conversa do coordenador, só o prompt da chamada `Agent`, e devolve **apenas a mensagem final**. Assim, o trabalho pesado (ler e filtrar documentos) fica fora do contexto do coordenador, que recebe apenas o resumo estruturado. O paralelismo vem de o coordenador emitir **várias chamadas `Agent` no mesmo turno**.

---

## Estrutura

| Arquivo                                | Papel |
| -------------------------------------- | ----- |
| `coordinator_demo.py`                  | Define o subagente `researcher`, configura o coordenador, executa a consulta com `query()` e imprime cada mensagem, destacando o momento do disparo em paralelo. |
| `benchmarks/pgvector_benchmark.md`     | Relatório de benchmark do pgvector (dados de exemplo da demo). |
| `benchmarks/qdrant_benchmark.md`       | Relatório de benchmark do Qdrant (dados de exemplo da demo). |
| `benchmarks/weaviate_benchmark.md`     | Relatório de benchmark do Weaviate (dados de exemplo da demo). |

> Os relatórios são **material de apoio para a demo**. Não use os números como referência real sem conferir as fontes.

---

## Como o fluxo funciona

```mermaid
flowchart TD
    U[Pedido do usuário] --> C[Coordenador<br/>model=sonnet]
    C -- "1 turno, 3 chamadas Agent" --> R1[researcher #1<br/>pgvector]
    C --> R2[researcher #2<br/>qdrant]
    C --> R3[researcher #3<br/>weaviate]
    R1 -- Read --> F1[(pgvector_benchmark.md)]
    R2 -- Read --> F2[(qdrant_benchmark.md)]
    R3 -- Read --> F3[(weaviate_benchmark.md)]
    R1 -- "JSON (1 linha)" --> A[Coordenador agrega]
    R2 -- "JSON (1 linha)" --> A
    R3 -- "JSON (1 linha)" --> A
    A --> T[Tabela comparativa + recomendação]
```

Pontos que valem para qualquer sistema multiagente:

- **Para o coordenador, um subagente é só uma ferramenta.** Ele chama a ferramenta `Agent` e recebe a resposta do subagente como um `tool_result`. Na saída do script, essa resposta aparece como `[SUBAGENT RESULT]`.
- **Paralelismo depende do turno.** Três chamadas `Agent` na **mesma** mensagem do assistente rodam em paralelo. Uma chamada por turno, em três turnos seguidos, vira execução sequencial.
- **A descrição comanda a delegação.** O coordenador escolhe quando e como usar o `researcher` lendo a `description` dele, como faria com a descrição de qualquer ferramenta.
- **O subagente só sabe o que o prompt da chamada diz.** Ele não herda o histórico, então tudo o que precisa (qual banco, onde está o arquivo) tem que estar no prompt da chamada ou no system prompt dele.
- **`max_turns=10` é o disjuntor (circuit breaker)**, como o `MAX_ITERATIONS` da POC 1. Ele limita o loop, mas não é o que garante que o loop termine bem.

---

## Peça 1 — O subagente `researcher`

```python
researcher = AgentDefinition(
    description=(
        "Reads ONE vector-database benchmark file from the local "
        "benchmarks/ folder and returns extracted metrics as JSON. "
        "Use this once per database you need to research."
    ),
    prompt=RESEARCHER_PROMPT,
    tools=["Read"],      # menor privilégio: só leitura
    model="sonnet",
)
```

| Campo         | Para que serve |
| ------------- | -------------- |
| `description` | O que o coordenador lê para decidir quando delegar. O trecho *"Use this once per database"* induz uma chamada por banco. |
| `prompt`      | O system prompt do subagente: onde está o arquivo, quais campos extrair e o formato de saída. |
| `tools`       | **As ferramentas que o subagente tem disponíveis.** Aqui é só `Read`, e ele não consegue editar arquivos nem executar comandos. |
| `model`       | Modelo do subagente. Pode ser diferente do coordenador, por exemplo um modelo menor para uma tarefa simples de extração. |

O `RESEARCHER_PROMPT` exige **uma única linha de JSON, sem prosa**:

```json
{"database": "<name>", "p50_ms": <number>, "p99_ms": <number>,
 "recall_at_10": <number>, "storage_cost": "<string>",
 "scale": "<string>", "source": "<url>"}
```

É a mesma ideia da POC 1: **a saída de um componente é a entrada de outro**, então precisa seguir um contrato. Com três respostas no mesmo formato, o coordenador consegue montar a tabela de forma confiável.

---

## Peça 2 — O coordenador

```python
options = ClaudeAgentOptions(
    system_prompt=COORDINATOR_SYSTEM_PROMPT,
    allowed_tools=["Agent", "Read"],   # aprovadas automaticamente
    agents={"researcher": researcher}, # subagentes disponíveis
    max_turns=10,
    model="sonnet",
    cwd=str(PROJECT_DIR),              # caminhos relativos partem da pasta da POC
)
```

O system prompt do coordenador define três regras:

1. Disparar **um `researcher` por banco, todos em paralelo**, com as três chamadas `Agent` no **mesmo turno**.
2. Quando os três JSON voltarem, montar **uma tabela lado a lado** (p50, p99, recall@10, custo de armazenamento e fonte).
3. Terminar com **uma frase de recomendação** para RAG sensível à latência.

> **Atenção — `allowed_tools` não é a lista de ferramentas disponíveis.** No Agent SDK, `allowed_tools` lista as ferramentas **aprovadas automaticamente**, sem pedido de permissão. Quem limita o que o agente tem disponível é a opção `tools` (no `ClaudeAgentOptions`) ou o campo `tools` (no `AgentDefinition`). No coordenador desta POC, as outras ferramentas nativas continuam visíveis ao modelo, mas dependem de aprovação. Já no subagente, `tools=["Read"]` restringe de fato o que ele pode usar. Veja o experimento 2.

---

## Peça 3 — A saída do script (`print_message`)

O `query()` devolve um fluxo assíncrono de mensagens, e o script imprime cada tipo com um marcador:

| Tipo de mensagem                    | Marcador impresso | Quando aparece |
| ----------------------------------- | ----------------- | -------------- |
| `AssistantMessage` com mais de um `ToolUseBlock` de nome `Agent` | `[PARALLEL SPAWN]` | O coordenador disparou vários subagentes **no mesmo turno** |
| `ToolUseBlock` de nome `Agent`      | `-> Agent(subagent_type=...)` | Cada chamada de subagente, com o início do prompt que o coordenador escreveu |
| `UserMessage` com `ToolResultBlock` | `[SUBAGENT RESULT]` | A resposta final de um subagente, que chega ao coordenador como `tool_result` |
| `TextBlock` do assistente           | `[COORDINATOR]` | Texto do coordenador (a tabela final, por exemplo) |
| `ResultMessage` sem erro            | `[DONE] turns=... cost=$...` | Fim da execução, com número de turnos e custo |
| `ResultMessage` com `is_error`      | `[FAILED] ... api_status=...` | A execução falhou. O motivo vem na linha seguinte |

Formato esperado de uma execução bem-sucedida. O exemplo é **ilustrativo**: os textos do modelo e o custo mudam a cada execução.

```
[STARTING] cwd=...\poc2.coordinator_subagents_parallel

[PARALLEL SPAWN] coordinator emitted 3 Agent calls in ONE turn
  -> Agent(subagent_type='researcher'): <prompt do coordenador para o pgvector>...
  -> Agent(subagent_type='researcher'): <prompt do coordenador para o qdrant>...
  -> Agent(subagent_type='researcher'): <prompt do coordenador para o weaviate>...

[SUBAGENT RESULT] {"database": "pgvector", "p50_ms": 14, "p99_ms": 52, ...}
[SUBAGENT RESULT] {"database": "qdrant", "p50_ms": 8, "p99_ms": 29, ...}
[SUBAGENT RESULT] {"database": "weaviate", "p50_ms": 11, "p99_ms": 38, ...}

[COORDINATOR] <tabela comparativa + frase de recomendação>

[DONE] turns=<n>  cost=$<valor>
```

### Gabarito para conferir a resposta

Números extraídos dos arquivos em `benchmarks`, todos a 10M de vetores, 768 dimensões e HNSW:

| Banco    | p50   | p99   | Recall@10 | Armazenamento     |
| -------- | ----- | ----- | --------- | ----------------- |
| pgvector | 14 ms | 52 ms | 0.94      | $0.020 / GB-mês   |
| qdrant   | 8 ms  | 29 ms | 0.96      | $0.014 / GB-mês   |
| weaviate | 11 ms | 38 ms | 0.95      | $0.022 / GB-mês   |

Pelos dados, o **Qdrant** lidera em latência, recall e custo, então essa é a recomendação esperada. Se a tabela do coordenador trouxer números diferentes desses, algum subagente leu ou extraiu errado. Compare com o `[SUBAGENT RESULT]` correspondente.

---

## Como executar

Pré-requisitos: ambiente virtual e dependências instalados conforme o [README da raiz](../../README.md). O `../../requirements.txt` inclui o `claude-agent-sdk`, que já traz o CLI do Claude Code embutido, então não é preciso instalá-lo à parte.

De dentro da pasta da POC:

```bash
python coordinator_demo.py
```

Ou a partir da raiz do repositório:

```bash
python poc2.coordinator_subagents_parallel/coordinator_demo.py
```

> Diferente da POC 1, **esta POC não tem cliente mock**: toda execução chama o modelo de verdade e consome uso (o custo aparece em `[DONE]`).

### Autenticação

O SDK executa o CLI do Claude Code como subprocesso, e o subprocesso herda as variáveis de ambiente do script. O script carrega o `../../.env` da raiz **pelo caminho explícito** (`PROJECT_DIR.parent / ".env"`), então funciona de qualquer pasta e de qualquer IDE.

| Variável            | Valores                   | Efeito |
| ------------------- | ------------------------- | ------ |
| `ANTHROPIC_API_KEY` | sua chave                 | Usada por padrão. O uso conta nos créditos da API. Se faltar, o script para com `ANTHROPIC_API_KEY not found`. |
| `USE_CLAUDE_LOGIN`  | `false` (padrão), `true`  | `true` retira a chave do ambiente, e o CLI autentica com o seu **login do Claude Code** (plano claude.ai). O uso passa a contar na cota do plano. |
| `ANTHROPIC_MODEL`   | —                         | **Não é usada nesta POC.** O coordenador e o subagente usam o alias `sonnet`, definido no script. |

```powershell
# Windows (PowerShell) — usando o login do Claude Code
$env:USE_CLAUDE_LOGIN = "true"; python coordinator_demo.py
```

```bash
# Linux / macOS / Git Bash
USE_CLAUDE_LOGIN=true python coordinator_demo.py
```

### Mensagens comuns

| Mensagem | O que significa |
| -------- | --------------- |
| `⚠ claude.ai connectors are disabled because ANTHROPIC_API_KEY ... is set` | **Aviso, não erro.** Confirma que a chave foi carregada e que tem prioridade sobre o login do claude.ai. Some com `USE_CLAUDE_LOGIN=true`. |
| `[FAILED] ... api_status=400` + `You have reached your specified API usage limits` | A conta da chave atingiu o limite de gasto. Aumente o limite no Console (platform.claude.com → Settings → Limits), espere a data indicada ou use `USE_CLAUDE_LOGIN=true`. |
| `ANTHROPIC_API_KEY not found. Set it in ...\.env` | A chave não está no `../../.env` da raiz, e `USE_CLAUDE_LOGIN` não está ativo. |
| `[FAILED] ... error_max_turns` | O limite `max_turns=10` foi atingido antes de o coordenador terminar. |
| Não aparece `[PARALLEL SPAWN]` | O coordenador disparou os subagentes em turnos separados, sem seguir a regra de paralelismo. A execução funciona, mas é sequencial. |

> O script também força a saída em UTF-8 (`sys.stdout.reconfigure`). Quando a saída é redirecionada no Windows (console de IDE, `| tee`), o padrão é `cp1252`, que quebra ao imprimir caracteres como `→` ou `≈`, comuns nas respostas do modelo.

---

## Conceitos cobrados na certificação

- **Padrão coordenador → subagentes (hub-and-spoke):** um agente central decompõe a tarefa, delega partes independentes e agrega os resultados.
- **Isolamento de contexto:** cada subagente começa do zero e devolve só a resposta final. Isso protege o contexto do coordenador, mas exige que o prompt de delegação seja **completo**.
- **Paralelismo por turno:** várias chamadas de ferramenta (aqui, `Agent`) na mesma mensagem do assistente são executadas em paralelo.
- **A `description` é a interface da delegação:** escreva-a como a descrição de uma ferramenta, dizendo o que o subagente faz e quando usá-lo.
- **Menor privilégio:** dê a cada agente só as ferramentas de que ele precisa. Diferencie as ferramentas **disponíveis** (`tools`) das **aprovadas automaticamente** (`allowed_tools`).
- **Contratos entre agentes:** saída estruturada (JSON de uma linha) torna a agregação previsível, como o erro estruturado da POC 1.
- **Disjuntores:** `max_turns` limita os turnos, e o SDK também oferece `max_budget_usd` para limitar o custo.
- **Custo x benefício:** cada subagente tem o próprio system prompt e contexto, então o total de tokens aumenta. O padrão compensa quando as subtarefas são independentes, pesadas em leitura ou podem rodar em paralelo. Para três arquivos pequenos, um agente único bastaria: a demo usa um caso pequeno só para deixar o padrão visível.

## Experimentos sugeridos

1. Retire do `COORDINATOR_SYSTEM_PROMPT` a exigência *"ALL IN PARALLEL"* e veja se o `[PARALLEL SPAWN]` deixa de aparecer, ou seja, se os subagentes passam a ser disparados um por turno.
2. Adicione `tools=["Agent", "Read"]` ao `ClaudeAgentOptions` do coordenador para limitar de fato as ferramentas dele. Depois teste `tools=["Agent"]` e verifique se os subagentes continuam conseguindo usar `Read`.
3. Remova `"Read"` do `tools` do `researcher`. O subagente não consegue mais ler o arquivo. Observe se ele admite a falha ou **inventa números**, e confira com o gabarito.
4. Troque o `model` do `researcher` para `"haiku"` e compare o custo (`cost=`) e a qualidade da extração. Extração simples costuma funcionar bem com um modelo menor.
5. Crie um quarto relatório (por exemplo `benchmarks/milvus_benchmark.md`), ajuste os prompts e veja o coordenador disparar quatro subagentes.
6. Adicione `max_budget_usd=0.05` ao `ClaudeAgentOptions` e observe a execução parar com o erro `error_max_budget_usd` quando o orçamento estoura.

---

> **Observação:** como o nome da pasta tem um ponto (`poc2.coordinator_...`), ela não pode ser importada como pacote Python. Ela funciona como pasta de scripts, executados diretamente.
