# Anthropic Architect Foundations (CCA-F): anotações de aula, Seção 3

> Títulos de slides, código e citações do *exam guide* estão em inglês, como aparecem no curso e no exame. As explicações estão em português.

*Fontes: a aula 3.17 vem do PDF `L17-Resources.pdf`. As aulas 3.18 a 3.22 vêm das 31 fotos de `Photos-1-001/`, postas em ordem pelo `DateTimeOriginal` do EXIF (28/11/2026, das 11:08 às 12:24). As fotos 1 a 3 repetem os slides 1 a 3 do PDF e não foram transcritas de novo. A numeração das aulas segue os próprios slides, que citam "L3.17" e "lecture 3.20".*

---

## Visão geral: Section 3, Tool Design & MCP Integration

> *Domain 2 — 18% of the exam*

**What you'll learn in this section:**

| # | Aula | Tema | Fonte |
|---|---|---|---|
| 1 | 3.17 | Tool Descriptions — the architect's primary lever *(we're here)* | PDF |
| 2 | 3.18 | Anti-Pattern: The Classifier Layer *(Root Cause Bias #1)* | fotos 4–8 |
| 3 | 3.19 | Structured Error Responses for Tools | fotos 9–13 |
| 4 | 3.20 | Scoped Tool Access — least privilege per agent | fotos 14–18 |
| 5 | 3.21 | Built-in Tools — Read, Write, Edit, Bash, Grep, Glob | fotos 19–24 |
| 6 | 3.22 | MCP — protocol, servers, and the `.mcp.json` config | fotos 25–31 |
| 7 | 3.23 | Demo: Build an MCP Server + Watch Tool Selection Live | [`poc1.mcpserver/anotacoes_demo.md`](poc1.mcpserver/anotacoes_demo.md) |
| + | | *Domain 2 practice quiz* | sem material |

*O número 3.23 da demo foi inferido pela sequência. As anotações dela ficam junto da POC, em `poc1.mcpserver/`. Não há fotos do quiz.*

---

## Aula 3.17: Tool Descriptions, the architect's primary lever

*Fonte: `L17-Resources.pdf` (6 slides).*

### Two tools. Almost identical descriptions. The agent picks wrong.

| Tool | Description |
|---|---|
| `analyze_content` | "Retrieves analysis of content." |
| `analyze_document` | "Retrieves analysis of document." |

```text
user: "analyze this web search result"
agent: tool_use: analyze_document(content="<web result>")
       ← wrong tool, similar description
```

> *The model picked by reading the descriptions. The descriptions didn't differentiate.*

O modelo escolhe a ferramenta lendo as descrições. Como as duas dizem quase a mesma coisa, ele não tem como saber que um resultado de busca na web deveria ir para `analyze_content`.

### Descriptions are the primary mechanism. Four elements make them work.

> **Exam guide:** *"Tool descriptions as the primary mechanism LLMs use for tool selection; minimal descriptions lead to unreliable selection among similar tools."*
> — CCA-F Exam Guide v0.1, page 9

1. **PURPOSE + BOUNDARIES:** o que a ferramenta faz **e** quando usá-la em vez das alternativas.
2. **INPUT FORMATS:** o formato exato da entrada (*"order_id string, format ORD-{6 digits}"*).
3. **EXAMPLE QUERIES:** 2 ou 3 invocações realistas.
4. **EDGE CASES:** resultado vazio, entrada malformada, correspondência parcial.

> *Skip any one and the model has to guess.*

### Three ways to fix overlap

> *All three appear as 'Skills in' on the exam.*

1. **REWRITE:** mantém os nomes e deixa as descrições mais precisas. Cada uma diz o que a ferramenta faz **e** quando preferi-la às outras.
2. **RENAME:** muda o nome da ferramenta para que ele carregue a fronteira.
3. **SPLIT:** quebra uma ferramenta genérica em ferramentas de propósito específico.

```mermaid
flowchart LR
    subgraph RENAME
        A1["analyze_content"] --> A2["extract_web_results"]
    end
    subgraph SPLIT
        B1["analyze_document"] --> B2["extract_data_points"]
        B1 --> B3["summarize_content"]
        B1 --> B4["verify_claim_against_source"]
    end
```

> **Exam guide:** *"Splitting generic tools into purpose-specific tools with defined input/output contracts."*

### Your system prompt is reading your tool names.

> *Keyword-sensitive prompts create unintended tool associations.*

**Keyword-sensitive (don't)**

```text
You are a content analyst. Use the
appropriate analyze tool for each request.
```

✗ A palavra "analyze" puxa o modelo para **toda** ferramenta cujo nome começa com `analyze_`, mesmo quando não deveria.

**Neutral (do)**

```text
You help users understand information
from web searches and uploaded documents.
Pick the tool that matches the source
of the data.
```

✓ Orienta pela **intenção** (a origem dos dados), e não pela coincidência de palavras com o nome das ferramentas.

> **Exam guide:** *"keyword-sensitive instructions can create unintended tool associations."*

### Recap + references

**Três coisas para lembrar:**

1. As descrições são o mecanismo **PRINCIPAL** de seleção de ferramentas. Não é o prompt nem a entrada: são as descrições.
2. Toda boa descrição tem quatro elementos: propósito + fronteiras, formatos de entrada, exemplos de consulta e casos de borda.
3. Sobreposição se corrige de três jeitos: reescrever para diferenciar, renomear para codificar o escopo e dividir em ferramentas de propósito específico.

**Referências oficiais:**

- Tool use overview: `docs.claude.com/en/docs/agents-and-tools/tool-use/overview`
- Implement tool use (best practices): `docs.claude.com/en/docs/agents-and-tools/tool-use/implement-tool-use`
- CCA-F Exam Guide v0.1: Task Statement 2.1 (page 9) e Sample Question 2 (page 26)

---

## Aula 3.18: Anti-Pattern: The Classifier Layer

*Fonte: fotos 4–8 (11:30–11:34). O player da Udemy mostra "18. Anti-Pattern: The Classifier Layer", com 4:55 de duração.*

### 12% misrouting in production. The team wants to add a classifier.

```text
Production logs, last 7 days:
  Requests handled:          8,422
  Wrong tool called:        ~1,011   (~12%)
  Customer-visible errors:    ~340
```

```text
Team proposal:
  "Add a routing classifier in front of the agent.
   Parse user input. Detect keywords. Pre-select
   the right tool. Bypass the model's choice."
```

> *Sounds reasonable. Looks deterministic. Catches the exam writer's eye as wrong-answer bait.*

### What 'add a classifier' looks like in code

> *A second system in front of the model that intercepts user input and picks the tool.*

```python
# New classifier layer the team proposes:
def route_to_tool(user_input: str) -> str:
    if "order" in user_input.lower():
        return "lookup_order"
    if "customer" in user_input.lower():
        return "get_customer"
    if "refund" in user_input.lower():
        return "process_refund"
    return "escalate_to_human"
# Then force the model to use the classifier's pick:
options.tool_choice = {"type": "tool", "name": route_to_tool(input)}
```

Por que a proposta parece certa:

- **Looks deterministic:** a mesma entrada sempre escolhe a mesma ferramenta.
- **Looks predictable:** é fácil de testar e de registrar em log.
- **Looks like the architect is "in control"** do roteamento.

> *Three reasons it looks right. Three reasons it's actually wrong — next slide.*

### Three reasons it doesn't fix anything

> *The bug is in the tool descriptions. The classifier just hides them.*

1. **THE SAME BUG IS STILL THERE.** As descrições continuam ambíguas. Você adicionou um paliativo (*workaround*), não uma correção. O próximo colega que ler o código cai na mesma confusão.
2. **YOU NOW HAVE TWO SYSTEMS THAT CAN BE WRONG.** O classificador tem regras de palavra-chave, e a entrada real do usuário não respeita essas regras. Ele erra em casos que o modelo teria acertado.
3. **YOU'VE BYPASSED THE MODEL'S BIGGEST STRENGTH.** É a compreensão de linguagem do LLM que torna a seleção de ferramentas adaptável. Um classificador por palavra-chave joga isso fora e põe no lugar uma lógica de regex frágil.

> **Exam guide, Sample Question 2:** *"A routing layer is over-engineered and bypasses the LLM's natural language understanding."*

O diagrama abaixo não está nos slides. Ele compara o distractor com a correção na causa.

```mermaid
flowchart TB
    subgraph D["✗ Distractor: classifier layer"]
        U1["User input"] --> K{"Keyword classifier<br/>route_to_tool()"}
        K -- "força tool_choice" --> M1["Modelo"]
        M1 --> T1["Tool escolhida pela regra<br/>(descrições continuam ambíguas)"]
    end
    subgraph R["✓ Root cause: descrições"]
        U2["User input"] --> M2["Modelo lê descrições<br/>reescritas · renomeadas · divididas"]
        M2 --> T2["Tool certa"]
    end
```

### The fix isn't a new layer. It's the descriptions you already have.

> *Root Cause Bias canonical pattern #1 — same shape as the forever loop (L2.3) and shared memory (L2.8).*

**✗ What the team wanted (the distractor)**

- Add a keyword classifier in front of the agent
- Pre-select the tool, force `tool_choice`
- Hope the keyword rules cover real user input
- Maintain two systems instead of one

**✓ What actually fixes it (root cause)**

1. **Rewrite the ambiguous tool descriptions:** usando os quatro elementos da L3.17 (*purpose, inputs, examples, edges*).
2. **Rename for scope clarity if needed:** `analyze_content` → `extract_web_results`.
3. **Split overloaded tools into purpose-specific ones:** `analyze_document` → três ferramentas focadas.

> *Same fix L3.17 covered as the affirmative case. This lecture is the negative case for the same lesson.*

### Root Cause Bias: a linha em destaque é "Tool routing unreliable"

| Symptom | The distractor (wrong) | The right answer (root cause) |
|---|---|---|
| **Tool routing unreliable** | Add a classifier layer | **Fix tool descriptions** |

Esta aula cobre a linha 1 das quatro. A tabela completa está em [`../modulo_2_agentic_architecture_and_orchestration/anotacoes_do_modulo.md`](../modulo_2_agentic_architecture_and_orchestration/anotacoes_do_modulo.md).

### Recap + references

**Três coisas para lembrar:**

1. *"Add a classifier layer"* é o distractor do Domain 2. O exame vai oferecer essa opção. Não escolha.
2. São três razões para estar errado: o bug de origem continua intacto, agora há dois sistemas que podem errar e a maior força do modelo foi contornada.
3. A correção certa é a mesma da L3.17: reescrever, renomear ou dividir as ferramentas até que as descrições se diferenciem.

**Referências oficiais:**

- Tool use overview: `docs.claude.com/en/docs/agents-and-tools/tool-use/overview`
- CCA-F Exam Guide v0.1: Sample Question 2 (page 26), *the exact classifier-layer distractor on the exam*, e Task Statement 2.1 (page 9)
- Root Cause Bias canonical patterns: `CLAUDE.md` §15 do curso, *this lecture covers row 1 of four*

---

## Aula 3.19: Structured Error Responses for Tools

*Fonte: fotos 9–13 (11:35–12:02).*

### Your tool returns 'Error.' The agent doesn't know what to do with it.

```text
tool_result: process_refund(order_id="A-9921", amount=1000)
  → { "status": "error", "message": "Operation failed" }

Possible reasons:
  • Database timed out   (transient — agent should retry)
  • Amount over policy   (business — agent should escalate, not retry)
  • Invalid order_id     (validation — agent should ask user)
  • Insufficient access  (permission — agent should escalate)

What the agent does with "Operation failed":
  → retries 5 times, burns tokens, gives up, hallucinates a fix
```

> *One error message. Four different right answers. The tool didn't tell the agent which one applied.*

### Four error categories. Four different right answers.

> *From Task Statement 2.2. Each one drives a different recovery action.*

| # | Categoria | O que é | Ação do agente |
|---|---|---|---|
| 1 | **TRANSIENT** | Timeouts, serviço indisponível, falhas de rede passageiras (*network blips*) | Tentar de novo, com *backoff* |
| 2 | **VALIDATION** | Entrada inválida: formato errado, campo obrigatório ausente, valor fora do intervalo | Pedir ao usuário a entrada corrigida |
| 3 | **BUSINESS** | Violação de política: reembolso acima do limite, conta restrita etc. | Explicar ao usuário e escalar se necessário |
| 4 | **PERMISSION** | Acesso insuficiente para a operação | Escalar para um humano |

> *Same agent. Same tool. Four wildly different responses — depending on which category the error falls into.*

### Same tool. Same failure. Two different return shapes.

> *Left: nothing actionable. Right: everything the agent needs to recover.*

**Generic error (don't)**

```json
{
  "status": "error",
  "message": "Operation failed"
}
```

✗ O agente não consegue saber que tipo de erro é. Vai repetir às cegas ou desistir.

**Structured error (do)**

```json
{
  "isError": true,
  "errorCategory": "transient",
  "isRetryable": true,
  "description": "Database timeout after 30s",
  "next_action": "Retry after 5s with same args"
}
```

✓ *Four signals.* O agente escolhe a recuperação certa sem adivinhar.

> *The exam tests these field names: `isError`, `errorCategory`, `isRetryable`. Memorize them.*

### Two distinctions the exam tests

> *Both from the Skills section of Task Statement 2.2.*

**1. Empty result ≠ failure**

Uma consulta que retorna zero resultados é um **SUCESSO**, não uma falha.

*Wrong:*

```text
lookup_order("X-999")
  → { "status": "error", "message": "Not found" }
```

*Right:*

```text
lookup_order("X-999")
  → { "isError": false, "results": [],
      "description": "No orders match this ID" }
```

O agente trata esses dois retornos de formas completamente diferentes.

**2. Recover locally, propagate only what you must**

Uma falha transitória dentro de um subagent deve ser repetida **LOCALMENTE**, uma ou duas vezes, antes de ser devolvida ao coordinator.

O que sobe para o coordinator deve incluir:

- **Failure type:** o tipo da falha
- **What was attempted:** o que foi tentado
- **Any partial results:** os resultados parciais, se houver
- **Suggested alternatives:** as alternativas sugeridas

Isso ecoa a Sample Question 8, em que o padrão de propagação estruturada é a única resposta correta oferecida.

> *Exam guide page 30 — sample question 8 tests this propagation pattern directly.*

O diagrama abaixo não está nos slides. Ele junta as quatro categorias e as duas distinções em um só fluxo.

```mermaid
flowchart TD
    R["tool_result"] --> E{"isError?"}
    E -- "false" --> OK["Sucesso<br/>(results: [] também é sucesso)"]
    E -- "true" --> C{"errorCategory"}
    C -- "transient" --> T{"Retry local<br/>(1–2x, com backoff)<br/>resolveu?"}
    T -- "sim" --> OK
    T -- "não" --> P["Propaga ao coordinator:<br/>failure type · what was attempted<br/>partial results · suggested alternatives"]
    C -- "validation" --> V["Pede ao usuário<br/>a entrada corrigida"]
    C -- "business" --> B["Explica ao usuário<br/>e escala se necessário"]
    C -- "permission" --> H["Escala para um humano"]
```

### Recap + references

**Três coisas para lembrar:**

1. São quatro categorias de erro: transient, validation, business e permission. Cada uma leva a uma ação de recuperação diferente.
2. Toda resposta de erro inclui `isError`, `errorCategory`, `isRetryable` e uma `description`. Um "Operation failed" genérico deixa o agente adivinhando.
3. Resultado vazio não é falha. E falhas transitórias são repetidas localmente antes de subir para o coordinator.

**Referências oficiais:**

- Model Context Protocol, tool error patterns: `modelcontextprotocol.io/docs/concepts/tools`
- Tool use overview: `docs.claude.com/en/docs/agents-and-tools/tool-use/overview`
- CCA-F Exam Guide v0.1: Task Statement 2.2 (page 10), com as quatro categorias, a flag `isError` e os metadados estruturados; Sample Question 8 (page 30), com o padrão canônico de propagação
- *Course callback:* *"This is the same pattern that fixed the forever loop in 2.6 — structured errors prevent the agent from looping blindly."*

> Nota: este slide cita o *forever loop* como aula 2.6, mas o slide da aula 3.18 o cita como L2.3. Nas anotações da Seção 2, o tema aparece em "Aula 2.x: The agentic loop e a Root Cause Bias".

---

## Aula 3.20: Scoped Tool Access, least privilege per agent

*Fonte: fotos 14–18 (12:03–12:08).*

### Same agent. Same task. The version with fewer tools wins.

**Agent A — 18 tools**

```python
tools=[
  "Read", "Write", "Edit", "Bash",
  "Grep", "Glob", "WebSearch",
  "WebFetch", "Computer", "Notebook",
  "process_refund", "get_customer",
  "lookup_order", "escalate_to_human",
  "send_email", "schedule_meeting",
  "create_ticket", "update_inventory",
]
```

**Agent B — 4 tools**

```python
tools=[
  "get_customer", "lookup_order",
  "process_refund",
  "escalate_to_human",
]
```

| | Agent A (18 tools) | Agent B (4 tools) |
|---|---|---|
| **Production result** | ~14% wrong-tool calls | ~2% wrong-tool calls |
| **Efeito** | Routing confusion. Customer errors. | Tight routing. Reliable. |

> *Same model. Same prompt. Same users. Different reliability.*

### Three reasons fewer tools wins

> *Straight from the Anthropic Agent SDK docs.*

1. **EVERY TOOL EATS CONTEXT.** A documentação diz: *"Every tool in this array consumes context window space on every turn."* Dezoito ferramentas significam dezoito descrições no prompt do Claude, em todo turno.
2. **MORE TOOLS = MORE SELECTION AMBIGUITY.** O modelo precisa diferenciar tudo o que foi carregado. Mesmo com descrições perfeitas, mais opções significam mais chances de errar. A precisão da seleção cai conforme o conjunto de ferramentas cresce.
3. **TOOLS OUTSIDE THE AGENT'S ROLE GET MISUSED.** Um agente de síntese que recebe `web_search` vai usá-la, às vezes para coisas que `web_search` não deveria fazer. Especialização não é só confiabilidade: é disciplina de escopo.

Fonte: `docs.claude.com/en/api/agent-sdk/custom-tools`

### Two layers in the SDK. Pick the right one.

> *Same words, different meanings. The exam tests this.*

**`tools` → Availability**

```python
ClaudeAgentOptions(
    tools=["Read", "Grep"],
    ...
)
```

Controla **QUAIS** ferramentas entram no contexto do Claude. O que não está nessa lista o Claude nunca vê. É o jeito mais barato de restringir o escopo.

✓ Use para *"this agent has no business touching that tool."*

**`allowed_tools` → Permission**

```python
ClaudeAgentOptions(
    tools=["Read", "Grep", "Bash"],
    allowed_tools=["Read", "Grep"],
    ...
)
```

Controla **QUAIS** chamadas rodam sem pedido de permissão. Ferramentas que estão em `tools` mas não em `allowed_tools` continuam passando por um fluxo de permissão.

✓ Use para *"the agent can SEE this tool but needs approval to call it."*

> *Both fields on `ClaudeAgentOptions`. Both verified against claude-agent-sdk 0.2.87.*

O diagrama abaixo não está nos slides. Ele mostra como as duas listas se combinam.

```mermaid
flowchart TD
    A["Tool"] --> B{"Está em tools?"}
    B -- "Não" --> X["Claude nunca vê a tool<br/>(fora do contexto)"]
    B -- "Sim" --> C{"Está em allowed_tools?"}
    C -- "Sim" --> R["Roda sem pedido<br/>de permissão"]
    C -- "Não" --> P["Passa pelo fluxo<br/>de permissão"]
```

### When you actually need dozens of tools: use tool search

> *Load on demand instead of loading everything upfront.*

**Regra prática da Anthropic (docs):**

- Menos de ~10 ferramentas → carregue todas de início (comportamento padrão).
- Dezenas de ferramentas → habilite o *tool search*.

**Como o tool search funciona:**

- O Claude recebe um **RESUMO** das ferramentas disponíveis, não os schemas completos.
- Quando uma tarefa precisa de uma capacidade, o Claude busca no resumo.
- As 3 a 5 ferramentas mais relevantes são carregadas no contexto naquele turno.
- Elas continuam disponíveis nos turnos seguintes.

**Trade-off:**

- Custa uma ida e volta (*round-trip*) extra na primeira vez que o Claude encontra uma ferramenta.
- Economiza espaço da context window em todos os outros turnos.
- O saldo é positivo quando o conjunto de ferramentas é grande.

> *Requires Claude Sonnet 4 or Opus 4 and later. Tool search is on by default for those models.*

Fonte: `docs.claude.com/en/api/agent-sdk/tool-search`

```mermaid
flowchart LR
    N{"Quantas tools<br/>o agente precisa?"} -- "menos de ~10" --> U["Carrega todas upfront<br/>(default)"]
    N -- "dezenas" --> S1["Tool search:<br/>Claude vê só um resumo"]
    S1 --> S2["Busca no resumo<br/>quando precisa"]
    S2 --> S3["Top 3–5 tools carregadas,<br/>mantidas nos próximos turnos"]
```

### Recap + references

**Três coisas para lembrar:**

1. Toda ferramenta carregada custa espaço da context window em todo turno. Dezoito ferramentas significam dezoito descrições no prompt, sempre. Menos ferramentas = seleção mais precisa.
2. São duas camadas no SDK, com dois trabalhos: `tools` controla a disponibilidade (o que o Claude consegue **VER**) e `allowed_tools` controla a permissão (o que roda sem pedido de aprovação).
3. Com menos de dez ferramentas, carregue todas de início. Com dezenas, habilite o tool search, e o Claude carrega sob demanda as 3 a 5 mais relevantes.

**Referências oficiais:**

- Custom tools (Agent SDK): `docs.claude.com/en/api/agent-sdk/custom-tools`
- Scale to many tools with tool search: `docs.claude.com/en/api/agent-sdk/tool-search`
- Tool use overview: `docs.claude.com/en/docs/agents-and-tools/tool-use/overview`
- *Supplementary reading:* CCA-F Exam Guide v0.1, para praticar no formato do exame. *Anthropic docs above are the source of truth for technical claims in this lecture.*

---

## Aula 3.21: Built-in Tools: Read, Write, Edit, Bash, Grep, Glob

*Fonte: fotos 19–24 (12:09–12:14).*

> *The six tools every Claude Code session ships with — and when to pick which one.*

**Nesta aula:**

- O que cada uma das seis ferramentas built-in faz melhor
- Grep vs. Glob, *the exam's favorite tool-scope trap*
- Quando o Edit falha e você precisa do fallback Read + Write
- Como explorar um codebase que você nunca viu: Grep primeiro

### Same task. Same agent. One uses Grep. The other reads 47 files.

```text
User: "Where is process_refund defined in this codebase?"

Agent A (no Grep available):
  tool_use: Read(app/main.py)
  tool_use: Read(app/handlers.py)
  tool_use: Read(app/routes.py)
  ... [44 more files]
  → 47 Read calls. 30 turns. ~$0.18.
  Found it in app/payments/refund.py

Agent B (has Grep):
  tool_use: Grep(pattern="def process_refund")
  → 1 turn. $0.002.   Result: app/payments/refund.py:42
```

> *Both agents got the right answer. One did it 90x cheaper. Tool choice matters.*

### The six built-in tools, in one table

> *Each one has a sweet spot. Each one has a wrong-tool-for-the-job failure mode.*

| Tool | Use para | Não use para |
|---|---|---|
| **Read** | Carregar o conteúdo completo de um arquivo | Buscar em muitos arquivos |
| **Write** | Criar arquivos novos; substituir arquivos inteiros | Edições pontuais dentro de um arquivo existente |
| **Edit** | Edições pontuais com uma âncora de texto única | Arquivos em que a âncora não é única |
| **Bash** | Comandos de shell, rodar scripts e testes | Qualquer coisa que Read/Write/Edit façam com segurança |
| **Grep** | Buscar o **CONTEÚDO** dos arquivos no codebase | Encontrar arquivos por padrão de nome |
| **Glob** | Encontrar arquivos por padrão de **CAMINHO** (`**/*.test.tsx`) | Buscar o que há dentro dos arquivos |

> *Grep searches content. Glob searches paths. Mixing them up is the most common wrong call.*

### When Edit fails: fall back to Read + Write

> *Edit needs unique text to match against. When that fails, two tools do the job.*

```python
# Edit needs a UNIQUE anchor in the file:
Edit(
    file_path="auth.py",
    old_string="def login():",
    new_string="def login(remember_me=False):",
)
  → fails if the file has multiple "def login():" definitions
    (e.g., in different classes)
# The fallback that always works:
text = Read("auth.py")              # load the file
new_text = your_code(text)          # transform it
Write("auth.py", new_text)          # save it back
# Now you control exactly which occurrence changes.
```

> *When uniqueness can't be guaranteed, Read + Write beats Edit. Every time.*

O diagrama abaixo não está nos slides. Ele resume a regra de decisão.

```mermaid
flowchart TD
    A["Alterar parte de um<br/>arquivo existente"] --> B{"A âncora (old_string)<br/>é única no arquivo?"}
    B -- "Sim" --> E["Edit"]
    B -- "Não (ex.: vários<br/>def login(): em classes diferentes)" --> R["Read: carrega o arquivo"]
    R --> T["Transforma o texto,<br/>escolhendo a ocorrência certa"]
    T --> W["Write: salva o arquivo inteiro"]
```

### The right way to explore a codebase you don't know

> *Start narrow. Widen only when you have to.*

1. **GREP FIRST.** Encontre os pontos de entrada pelo conteúdo: *"Where is X defined?"*, *"Which files mention Y?"*. Uma chamada, resultado focado.
2. **READ SECOND.** Com um arquivo candidato em mãos, carregue-o. Siga os imports e as referências de que o arquivo realmente depende.
3. **NEVER READ EVERYTHING UPFRONT.** Ler 50 arquivos para achar uma função é exatamente a falha do primeiro slide. Cada Read custa espaço da context window, a mesma lição da aula 3.20.

> **Architect's rule of thumb:** *Grep tells you WHERE to look. Read tells you WHAT'S there. Use them in that order.*

```mermaid
flowchart LR
    Q["Pergunta sobre um<br/>codebase desconhecido"] --> G["1. Grep<br/>onde está X?"]
    G --> R["2. Read<br/>só os arquivos candidatos"]
    R --> F{"Falta contexto?"}
    F -- "Sim: seguir imports<br/>e referências" --> R
    F -- "Não" --> A["Responde"]
```

### Recap + references

**Três coisas para lembrar:**

1. São seis ferramentas built-in, cada uma com seu ponto forte. Grep busca conteúdo. Glob busca caminhos. Read carrega arquivos. Edit altera partes de arquivos (com uma âncora única). Write cria ou substitui arquivos inteiros. Bash roda comandos de shell.
2. Quando o Edit não encontra uma correspondência única, recorra a Read + Write. Você abre mão da concisão do Edit, mas ganha confiabilidade.
3. Explorando um codebase novo? Grep primeiro para achar os pontos de entrada, Read depois para seguir os imports. Nunca leia tudo de início.

**Referências oficiais:**

- Custom tools (Agent SDK): `docs.claude.com/en/api/agent-sdk/custom-tools`
- Agent SDK overview: `docs.claude.com/en/api/agent-sdk/overview`
- Quickstart, read-only agent example: `docs.claude.com/en/api/agent-sdk/quickstart`
- *Supplementary:* CCA-F Exam Guide v0.1, para praticar no formato do exame

---

## Aula 3.22: MCP: Protocol, Servers, and the .mcp.json Config

*Fonte: fotos 25–31 (12:15–12:24).*

> *How to give Claude access to your real systems — and how to scope that access right.*

**Nesta aula:**

- O que é MCP, em uma frase, para arquitetos que já sabem o que é uma API
- Os três escopos de configuração: local, project e user
- O formato do `.mcp.json` e como expandir variáveis de ambiente para credenciais com segurança
- Por que as descrições das suas MCP tools precisam competir com as ferramentas built-in do Claude

### Without MCP, you wrote a wrapper. With MCP, the wrapper is the wrapper.

**Before MCP — the architect's reality.** Para cada sistema que o agente precisava acessar:

- uma classe Python própria encapsulando a API do GitHub;
- uma classe Python própria encapsulando as queries do Postgres;
- uma classe Python própria encapsulando Sentry, PagerDuty, Linear…;
- definições de schema, tratamento de erro e autenticação, tudo feito sob medida.

**With MCP:**

- Você aponta o Claude para um MCP server.
- O server expõe automaticamente suas tools, schemas e resources.
- As tools de todos os servers configurados ficam disponíveis ao mesmo tempo.
- O agente escolhe, e você mantém um arquivo de configuração, não dez wrappers.

> *MCP is the standard adapter. Anthropic ships one for GitHub. The community ships dozens more. You stop writing wrappers.*

### Hub and spoke. Claude at the top, your systems at the bottom.

> *Three layers. One client. Any number of servers in the middle.*

```mermaid
flowchart TB
    C{{"Claude Code / Agent SDK<br/>the client"}}
    C -- "MCP protocol" --> GH["GitHub MCP server<br/>Tools · Resources · Prompts"]
    C -- "MCP protocol" --> PG["Postgres MCP server<br/>Tools · Resources · Prompts"]
    C -- "MCP protocol" --> SE["Sentry MCP server<br/>Tools · Resources · Prompts"]
    GH -- "API calls" --> GHA["GitHub API"]
    PG -- "SQL queries" --> PGD[("Postgres database")]
    SE -- "API calls" --> SEA["Sentry API"]
```

- **No topo, o client:** Claude Code ou Agent SDK.
- **No meio, os MCP servers:** cada um expõe três primitivas, *tools*, *resources* e *prompts*.
- **Na base, os seus sistemas:** cada server conversa com o sistema real por chamadas de API ou queries SQL.

### Three scopes. Three different jobs.

> *The scope decides who sees the server and where the config lives.*

| Scope | Onde carrega | Compartilhado com o time? | Onde fica |
|---|---|---|---|
| **LOCAL** | Só no projeto atual | Não, é privado | `~/.claude.json` |
| **PROJECT** | Só no projeto atual | Sim, via `.mcp.json` | `.mcp.json` (no repo) |
| **USER** | Em todos os seus projetos | Não, é privado | `~/.claude.json` |

- **LOCAL:** *"I'm trying out a server. Don't ship it yet."*
- **PROJECT:** *"Everyone on this repo should have this tool."*
- **USER:** *"I want this tool in every project I open."*

> *Project scope is the only one that ends up in git. Local and user scopes stay on your machine.*

O diagrama abaixo não está nos slides. Ele resume a escolha de escopo.

```mermaid
flowchart TD
    A{"Quem deve ter<br/>este MCP server?"}
    A -- "Só eu, testando<br/>neste projeto" --> L["LOCAL<br/>~/.claude.json"]
    A -- "Todo o time<br/>deste repo" --> P["PROJECT<br/>.mcp.json no repo (vai para o git)"]
    A -- "Só eu, em todos<br/>os meus projetos" --> U["USER<br/>~/.claude.json"]
```

### .mcp.json: what goes in, what stays out of git

> *The standard team-shared format. Anthropic docs verbatim.*

```jsonc
// .mcp.json — checked into your repo
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y",
        "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_TOKEN": "${GITHUB_TOKEN}"
      }
    }
  }
}
```

> Nota: o comentário da primeira linha só identifica o arquivo no slide. JSON puro não aceita comentários, então ele não vai no arquivo real.

- O arquivo inteiro pode ser commitado, porque não há segredo nele.
- `${GITHUB_TOKEN}` é expandido a partir do ambiente local na hora da execução.
- Todo colega recebe o mesmo MCP server, e cada um fornece a própria credencial.

> *The pattern: config in git, credentials in your shell. Never both in the same place.*

O diagrama abaixo não está nos slides. Ele mostra de onde vem cada parte na execução.

```mermaid
flowchart LR
    G[".mcp.json no git<br/>GITHUB_TOKEN = ${GITHUB_TOKEN}"] --> C["Claude Code<br/>expande a variável na execução"]
    S["Shell de cada dev<br/>com GITHUB_TOKEN definido"] --> C
    C --> M["GitHub MCP server<br/>roda com o token daquele dev"]
```

### Your MCP tool description has to beat Grep.

> *Built-in tools have rich descriptions. MCP tools you ship need to compete on the same field.*

**Weak MCP description (loses)**

```json
{
  "name": "search_codebase",
  "description": "Search the codebase."
}
```

O Claude compara essa descrição com a descrição rica do Grep e escolhe o Grep toda vez. Sua MCP tool nunca é chamada.

**Strong description (wins)**

```json
{
  "name": "search_codebase",
  "description": "Semantic search across our codebase AND linked design docs. Returns code locations plus the design-doc rationale for each match. Use this instead of Grep when the user needs the WHY, not just WHERE."
}
```

Agora o Claude tem um motivo para preferir a MCP tool ao Grep na tarefa específica em que ela é melhor.

> *Same rule as lecture 3.17 — the description IS the contract.*

### Recap + references

**Três coisas para lembrar:**

1. MCP é o adaptador padrão entre o Claude e sistemas externos. Um arquivo de configuração substitui o código de wrapper que você escrevia para cada API.
2. São três escopos: *local* para "estou testando", *project* para "vai junto com o repo" e *user* para "quero isto em todo lugar". Só o escopo project vai para o git.
3. No `.mcp.json`, use expansão `${VAR}` para credenciais. A configuração fica no git e os segredos ficam no seu shell. Nunca misture os dois.

**Referências oficiais:**

- Claude Code, MCP integration: `docs.claude.com/en/docs/claude-code/mcp`
- Agent SDK, MCP: `docs.claude.com/en/api/agent-sdk/mcp`
- MCP specification: `modelcontextprotocol.io`, *the open protocol spec*
- *Supplementary:* CCA-F Exam Guide v0.1, para praticar no formato do exame

---

## Mapa do exam guide

Referências ao CCA-F Exam Guide e às aulas da Seção 2:

| Referência | Tema | Aula(s) |
|---|---|---|
| Domain 2 (18% do exame) | Tool Design & MCP Integration | Seção 3 inteira |
| Task Statement 2.1 (p. 9) | Descrições como mecanismo principal de seleção de ferramentas | 3.17, 3.18 |
| Sample Question 2 (p. 26) | O distractor da classifier layer | 3.17, 3.18 |
| Task Statement 2.2 (p. 10) | Quatro categorias de erro, flag `isError`, metadados estruturados | 3.19 |
| Sample Question 8 (p. 30) | Propagação estruturada de erros (subagent → coordinator) | 3.19 |
| Root Cause Bias, padrão #1 | *Tool routing unreliable* → *Fix tool descriptions* | 3.18 |
| Sem Task Statement citado | Scoped tool access, built-in tools e MCP. Os slides indicam o exam guide só como prática | 3.20, 3.21, 3.22 |
| Seção 2: forever loop (L2.3 / 2.6) | Structured errors evitam o loop às cegas | 3.18, 3.19 |
| Seção 2: shared memory (L2.8) | Mesmo formato de Root Cause Bias da classifier layer | 3.18 |

---
