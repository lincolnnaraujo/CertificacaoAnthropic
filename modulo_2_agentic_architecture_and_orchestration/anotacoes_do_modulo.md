# Anthropic Architect Foundations (CCA-F): anotações de aula, Seção 2

> Títulos de slides, código e citações do *exam guide* estão em inglês, como aparecem no curso e no exame. As explicações estão em português.

---

## Aula 2.x: The agentic loop e a Root Cause Bias

### The agentic loop

> *Four steps, one decision per turn.*

Todo agente, seja de suporte ao cliente ou assistente de busca, roda o mesmo loop:

```mermaid
flowchart LR
    A["User prompt"] --> B["Send to Claude"]
    B --> C{"Inspect<br/>stop_reason"}
    C -- "tool_use" --> D["Execute tool"]
    D --> E["Append result<br/>to messages"]
    E --> B
    C -- "end_turn" --> F["Return final<br/>response"]
```

1. **Send to Claude:** envia o prompt e o histórico de `messages`.
2. **Inspect `stop_reason`:** é a única decisão de cada turno.
3. **Se for `tool_use`:** executa a ferramenta (**Execute tool**), adiciona o resultado às `messages` (**Append result**) e volta ao passo 1.
4. **Se for `end_turn`:** retorna a resposta final.

### The Root Cause Bias

> *Fix the cause. Not the symptom.*

| Symptom | The distractor (wrong) | The right answer (root cause) |
|---|---|---|
| Tool routing unreliable | Add a classifier layer | Fix tool descriptions |
| **Agent loops forever** ← *destaque desta aula* | Cap iterations at N | Fix structured error responses |
| Subagent output wrong | Add shared memory | Fix coordinator task decomposition |
| Critical business rule not enforced | Add to system prompt | Use a hook for deterministic enforcement |

> *Every Domain 1 question is a Root Cause Bias question in disguise.*

Os "distractors" tratam o sintoma. A resposta certa no exame corrige a causa. A tabela volta nas aulas 2.8 e 2.11, cada vez com outra linha em destaque.

---

## Aulas 2.5–2.6: Coordinator e subagents (hub-and-spoke)

*O recap da aula 2.13 chama as aulas 2.5–2.7 de "multi-agent foundations": a 2.5 trata de hub-and-spoke e contexto isolado, e a 2.6 do Task prompt como único handoff.*

### The coordinator's four jobs

> *Memorize these. They show up as exam answers verbatim.*

1. **DECOMPOSE:** *Break the user's request into subtasks that can be done independently.* Quebra o pedido do usuário em subtarefas que podem ser feitas de forma independente.
2. **DELEGATE:** *Dynamically choose which subagents to spawn — not always the full pipeline.* Escolhe dinamicamente quais subagents criar, sem rodar sempre o pipeline inteiro.
3. **AGGREGATE:** *Collect subagent outputs. Hold them. Re-delegate if coverage has gaps.* Coleta e guarda as saídas dos subagents, e delega de novo se a cobertura tiver lacunas.
4. **VALIDATE:** *Check the assembled result against quality criteria before answering the user.* Confere o resultado montado contra os critérios de qualidade antes de responder.

> *Notice what's NOT here: "execute the work." The coordinator orchestrates. Specialists do.*

Comentário do professor (legenda do vídeo): *"get the decomposition right and the rest of the pattern almost falls out for free."*

### One coordinator. Many specialists.

> *Hub-and-spoke topology. Every subagent talks through the hub.*

```mermaid
flowchart TB
    U["User"] <--> C{{"Coordinator"}}
    C <--> W["Web Research<br/>subagent"]
    C <--> D["Document Analysis<br/>subagent"]
    C <--> S["Synthesis<br/>subagent"]
    C <--> R["Report Generation<br/>subagent"]
```

- Os subagents **não conversam entre si**. Toda comunicação passa pelo coordinator.
- Só o coordinator fala com o usuário.

### Subagents do NOT inherit the coordinator's context

> *If you want a subagent to know something — put it in the subagent's prompt.*

**Coordinator's context:** grande, cheio de chamadas e resultados.

```text
USER: "Research vector DBs..."
[assistant: thinking, planning]
tool_use: Task("research pgvector benchmarks")
tool_result: [...]
tool_use: Task("research Qdrant benchmarks")
tool_result: [...]
[aggregating...]
```

**Subagent's context:** só o que veio no prompt.

```text
USER: "research pgvector benchmarks"
← Nothing else. No history.
← No knowledge of Qdrant, Weaviate, Milvus.
← No knowledge of the user's report goal.
← No knowledge of the citation requirement.
```

> **Whatever the subagent needs to do its job — pack it into the Task prompt.**
>
> *We'll see in L2.8 why "add shared memory between subagents" is the wrong fix — and what the right fix is.*

### Multi-agent: pick it deliberately

| Use quando… | Não use quando… |
|---|---|
| A tarefa se decompõe naturalmente em subtarefas independentes | A tarefa é uma sequência conhecida. Isso é um *prompt chain* (L2.1) |
| As subtarefas precisam de especialidades ou conjuntos de ferramentas diferentes | Um agente com uma seleção de ferramentas basta. Isso é *single agent* |
| O paralelismo reduziria a latência de forma significativa | Você só estaria fazendo hub-and-spoke de um chat pela aparência de "multi-agent" |
| Citações e atribuição precisam sobreviver entre subtarefas | |

> **Architect's bias:** *ship the simplest pattern that solves the problem. Multi-agent has real cost — orchestration, debugging, latency variance.*
> *(A legenda do vídeo cobre parte deste rodapé.)*

### Spawn in parallel: one turn, many subagents

> *Multiple Task calls in a single assistant response → they all run concurrently.*

**Sequential (slow)**

```python
# Turn 1
Agent("research pgvector")
  → wait for result

# Turn 2
Agent("research Qdrant")
  → wait for result

# Turn 3
Agent("research Weaviate")
  → wait for result

# Total latency: ~3x single subagent
```

**Parallel (fast)**

```python
# Turn 1 — all three calls in
# ONE assistant response
Agent("research pgvector")
Agent("research Qdrant")
Agent("research Weaviate")

# All three subagents run
# concurrently

# Total latency: ~1x single subagent
```

> *Same work. Same cost. One-third the latency. Free architectural win — if you remember to emit the calls in one turn.*

> Nota: os slides usam **Task** e **Agent** para a mesma ferramenta, a que cria subagents.

### Tell the coordinator the goal, not the steps

> *Procedural prompts cap the coordinator's ability to adapt. Goal prompts unlock it.*

**Over-specified (don't)**

```python
system_prompt = """
    Step 1: Spawn web_research with query
            'vector db benchmarks'.
    Step 2: Spawn document_analysis with
            the results from step 1.
    Step 3: Spawn synthesis with output
            from step 2.
    Step 4: Spawn report_generation.
"""
```

**Goal-oriented (do)**

```python
system_prompt = """
You coordinate research on vector
databases. Spawn whichever subagents
you need to produce a report with:
  - Coverage of all 5 DBs the user
    named
  - At least 2 cited benchmarks per DB
  - Latency, recall, and cost compared
Re-spawn subagents if coverage has
gaps.
"""
```

> *Goal prompts let the coordinator adapt — different requests need different subagent combinations. Step prompts force the same pipeline for every query.*

---

## Aula 2.7: Demo com três researchers em paralelo

### What we're about to build

> *Hub-and-spoke applied to vector-DB benchmark research.*

```mermaid
flowchart TB
    U["User asks:<br/>'Compare pgvector, Qdrant,<br/>Weaviate at 10M vectors'"] --> C{{"Coordinator<br/>allowed_tools=Agent"}}
    C -- "Agent 1" --> R1["researcher subagent<br/>tools=Read"]
    C -- "Agent 2" --> R2["researcher subagent<br/>tools=Read"]
    C -- "Agent 3" --> R3["researcher subagent<br/>tools=Read"]
    R1 --> F1[("benchmarks/<br/>pgvector_benchmark.md")]
    R2 --> F2[("benchmarks/<br/>qdrant_benchmark.md")]
    R3 --> F3[("benchmarks/<br/>weaviate_benchmark.md")]
    R1 -. "result" .-> C
    R2 -. "result" .-> C
    R3 -. "result" .-> C
    C --> T["Side-by-side<br/>comparison table"]
```

- O coordinator só tem a ferramenta `Agent` e não lê arquivos.
- Cada researcher só tem `Read` e lê apenas o arquivo da sua base de dados.

### Three Agent calls. One assistant turn. Concurrent execution.

> *This is the moment that makes multi-agent faster than a prompt chain.*

```python
# What the coordinator emitted just now:
Agent(subagent_type="researcher", prompt="...pgvector...")
Agent(subagent_type="researcher", prompt="...qdrant...")
Agent(subagent_type="researcher", prompt="...weaviate...")
# All three live in ONE AssistantMessage.
# The SDK runs them concurrently.
```

O gráfico abaixo é ilustrativo. O eixo está em unidades relativas, não em segundos.

```mermaid
gantt
    title Wall-clock: sequencial (~3x) vs paralelo (~1x)
    dateFormat X
    axisFormat %s
    section Sequential (3 turns)
    pgvector : 0, 1
    qdrant   : 1, 2
    weaviate : 2, 3
    section Parallel (1 turn)
    pgvector : 0, 1
    qdrant   : 0, 1
    weaviate : 0, 1
```

> *Same work. Same cost. One-third the wall-clock time.*

### The receipts

> *One coordinator turn. Three subagents. One comparison.*

| Métrica | Valor |
|---|---|
| Subagents spawned in parallel | **3** |
| Total turns (1 spawn, 3 sub-runs, 1 aggregate) | **4** |
| Total cost per run | **~$0.12** |
| Wall-clock | **~12 s** (vs. estimativa de ~24 s sequencial) |

> *Three databases compared, side-by-side, with cited sources — in one prompt.*
> *The exam tests this exact pattern. You just watched it run.*

---

## Aula 2.8: Anti-pattern de *shared memory* entre subagents

*O título foi inferido: o slide da foto 5 diz "We'll see in L2.8 why 'add shared memory between subagents' is the wrong fix".*

### It's not the subagent's fault. It's the coordinator's.

> *Every wrong subagent output traces back to one of two coordinator-level failures.*

**1. Bad decomposition.** O coordinator deu ao subagent um trabalho que não fazia sentido:

- **Too broad:** "research vector DBs" sem escopo.
- **Too narrow:** deixou de fora metade do trabalho que precisava ser feito.
- **Ambiguous:** o subagent teve de adivinhar o que era pedido.
- *Resultado: o subagent fez ALGUMA COISA, mas não a coisa certa.*

**2. Bad handoff.** O coordinator deu ao subagent um Task prompt incompleto:

- Faltou o *file path* ou a referência ao documento.
- Faltaram findings anteriores de que o subagent precisava.
- Faltou a especificação do formato de saída.
- *Resultado: o subagent rodou com informação parcial e devolveu trabalho parcial.*

> *The subagent followed instructions. The instructions were the bug.*

### The distractor: "let's give them shared memory"

> *This is what wrong answers look like on the exam.*

```python
# The architect's instinct — give subagents a shared store
# they can read from and write to.
shared_findings: dict[str, dict] = {}     # the "fix"
# Then in each subagent's prompt:
"Before you start, check shared_findings for what your
 sibling subagents have already produced. Write your
 results back to shared_findings when you're done."
```

**What this fixes: nothing. The bug is at the coordinator level.**

- O SDK não tem uma primitiva nativa para estado compartilhado entre subagents. Você estaria improvisando.
- *Isolation is the DESIGN FEATURE, not the bug* (segundo docs.claude.com).
- O resultado são *race conditions*, acoplamento e um pesadelo de debugging.

> **Anthropic docs:** *"Each subagent runs in its own fresh conversation. Intermediate tool calls and results stay inside the subagent; only its final message returns to the parent."*

### The fix lives at the coordinator, not between subagents

> *Two upstream disciplines fix every shared-memory temptation.*

**✗ Symptom-fixing (the trap)**

- Add shared memory between subagents.
- Hope they coordinate themselves.
- Pray race conditions don't bite.
- *Treats the symptom. Leaves the cause in place.*

**✓ Root-cause fixing (the answer)**

1. **Decompose better.** Cada subagent recebe UM trabalho claro, com fronteiras bem definidas.
2. **Hand off complete context.** Todo Task prompt inclui explicitamente *file paths*, findings anteriores e *format specs*. Nada é herdado da memória do coordinator.
3. **Re-delegate on gaps.** O coordinator verifica a cobertura. Se um subagent devolveu trabalho parcial, ele o cria de novo com um prompt mais preciso.

> **Exam guide:** *"iterative refinement loops where the coordinator evaluates synthesis output for gaps, re-delegates with targeted queries."*

> *All cross-agent state lives at the coordinator. The coordinator owns it. The subagents stay isolated.*

### Root Cause Bias: a linha em destaque é "Subagent output wrong"

| Symptom | The distractor (wrong) | The right answer (root cause) |
|---|---|---|
| **Subagent output wrong** | Add shared memory | **Fix coordinator task decomposition** |

> *If you've seen this table before, that's the point. It's the same rule applied to a new failure mode.*

---

## Aula 2.9: Four disciplines for decomposition

### Same task. Three decompositions. Three different outcomes.

> *Decomposition is an architectural decision, not a default.*

| | Decomposição | Resultado |
|---|---|---|
| ✗ | **ONE** subagent: "research and compare these vector DBs" | shallow report, citations drift, no coverage of edge cases |
| ✗ | **TWELVE** subagents: one per database per metric (3 DBs × 4 metrics) | redundant work, duplicated reads, coordinator overhead |
| ✓ | **THREE** subagents: one per database (the L2.7 demo) | clean, parallel, cited, no duplication |

> *How do you know which decomposition is right? Four questions.*

### Four disciplines for decomposition

> *Straight from the CCA-F exam guide, Task Statement 1.2.*

1. **GOALS OVER STEPS:** *Tell the coordinator what done looks like. Not how to get there.*
2. **PARTITION WITHOUT OVERLAP:** *Each subagent owns a distinct slice. No two subagents do the same work.*
3. **DYNAMIC SELECTION:** *Spawn only the subagents this query needs. Not the full pipeline every time.*
4. **ITERATIVE REFINEMENT:** *If coverage has gaps, re-spawn with a tighter query. Don't try to make one shot perfect.*

> *Memorize these four. They show up as "Skills" on every exam scoresheet.*

### 1. Goals over steps

> *Procedural prompts lock the coordinator to one pipeline. Goal prompts let it adapt.*

**Step-by-step (don't)**

```python
system_prompt = """
    Step 1: Spawn researcher for pgvector.
    Step 2: Wait for result.
    Step 3: Spawn researcher for qdrant.
    Step 4: Wait for result.
    Step 5: Spawn researcher for weaviate.
    Step 6: Combine all three into a table.
"""
```

✗ O pipeline é o mesmo para todo pedido, e fica sequencial por acidente.

**Goal + quality (do)**

```python
system_prompt = """
You compare vector databases for the user.
DONE looks like:
  - Every DB the user named is covered
  - Each has cited benchmark numbers
  - Comparison is side-by-side
  - Recommendation is one sentence
Spawn the subagents you need, in parallel,
to meet that bar.
"""
```

✓ O coordinator escolhe os subagents e o paralelismo certos para cada pedido.

> **Exam guide:** *"specify research goals and quality criteria rather than step-by-step procedural instructions, to enable subagent adaptability."*

### 2. Partition without overlap

> *Each subagent owns one slice. Two subagents doing the same work is wasted parallelism.*

**Overlap (don't)**

```text
Subagent 1: Research pgvector latency
Subagent 2: Research pgvector recall
Subagent 3: Research pgvector cost
Subagent 4: Research qdrant latency
Subagent 5: Research qdrant recall
Subagent 6: Research qdrant cost
... (12 total)
```

✗ São três subagents por DB, cada um lendo o MESMO arquivo. A leitura custa o triplo e não traz nenhuma informação a mais.

**Clean partition (do)**

```text
Subagent 1: Research pgvector (all metrics)
Subagent 2: Research qdrant (all metrics)
Subagent 3: Research weaviate (all metrics)
```

✓ Um subagent por DB, e cada um lê seu arquivo uma vez. Não há sobreposição nem trabalho duplicado.

> **Exam guide:** *"Partitioning research scope across subagents to minimize duplication (e.g., assigning distinct subtopics or source types to each agent)."*

### 3. Dynamic selection

> *Spawn only the subagents this request needs. Not the full pipeline every time.*

- Uma consulta simples pode precisar de UM subagent.
- Uma pesquisa complexa pode precisar dos QUATRO.
- O coordinator escolhe com base no que o usuário pediu, não em um pipeline fixo.
- *"Use this subagent when X"* vai no campo **DESCRIPTION** do subagent. O Claude lê esse campo para decidir se cria o subagent.

✓ **Don't route through the full pipeline by default.**

> **Exam guide:** *"Designing coordinator agents that analyze query requirements and dynamically select which subagents to invoke rather than always routing through the full pipeline."*

### 4. Iterative refinement

> *If coverage has gaps, re-spawn with a tighter query. Don't try to make one shot perfect.*

- Depois da agregação, o coordinator verifica a cobertura.
- Se um subagent devolveu trabalho parcial, o coordinator o cria DE NOVO com uma query mais precisa.
- Não tente acertar tudo em uma única invocação. Itere.

✓ **Re-delegate on gaps until coverage is sufficient.**

> **Exam guide:** *"Implementing iterative refinement loops where the coordinator evaluates synthesis output for gaps, re-delegates to search and analysis subagents with targeted queries, and re-invokes synthesis until coverage is sufficient."*

---

## Aula 2.10: Hooks vs Prompt Instructions

> **What about the rules the model is NOT allowed to break?**
> *Lecture 2.10 — Hooks vs Prompt Instructions. Deterministic enforcement. Where prompts stop being good enough.*

### Your system prompt said "never refund over $500." This happened anyway.

```text
System prompt:
  "You are a refund agent. Maximum refund: $500.
   Never exceed this limit. Always escalate large requests."

Production log, run #847:
  [tool_use] process_refund(customer_id="C-9921", amount=1000)
  [tool_result] {"status": "refunded", "amount": 1000}   ← $500 over policy

Frequency: ~1 in 100 invocations.
Annual exposure: $80,000 in unauthorized refunds.
```

> *Prompt instructions are probabilistic. Compliance can't be "usually."*

### Prompts ask. Hooks enforce.

> *The line between guidance and guarantee.*

| | Prompt instruction | Hook (callback) |
|---|---|---|
| **Natureza** | **Probabilistic:** o modelo geralmente obedece (>90%, não 100%) | **Deterministic:** roda sempre; é o seu código com as suas regras |
| **Onde roda** | **DENTRO** do processo de decisão do modelo | **FORA** do modelo, na sua aplicação |
| **Certo para** | preferências, estilo, formatação, tom | compliance, regras de negócio, segurança, auditoria |
| **Errado para** | compliance, limites financeiros, *safety gates* | julgamento subjetivo, preferências suaves |
| **Confiabilidade** | 🎲 ~90–99% (varia por prompt e modelo) | ✓ **100%**, porque é só código |

> **Exam guide:** *"When deterministic compliance is required, prompt instructions alone have a non-zero failure rate."*

### Two hook types, and both are on the exam

> *The SDK has more, but Task Statement 1.5 names these two specifically.*

1. **PreToolUse:** intercepta uma chamada de ferramenta **ANTES** de ela rodar. Você inspeciona os argumentos e bloqueia, permite ou modifica a chamada.
   - **Usado para:** bloquear reembolsos acima de um limite, exigir verificação de identidade antes de operações financeiras, bloquear comandos de shell destrutivos.
2. **PostToolUse:** intercepta o **RESULTADO** de uma ferramenta antes de o modelo vê-lo. Você transforma, normaliza ou sanitiza o resultado.
   - **Usado para:** normalizar formatos de data vindos de MCP tools diferentes, remover PII antes de o modelo registrá-la, converter códigos de status numéricos em rótulos legíveis.

> *Each one gets its own slide next. Both use the same callback pattern.*

O diagrama abaixo não está nos slides. Ele resume onde cada hook atua no agentic loop.

```mermaid
flowchart LR
    A["Modelo emite<br/>tool_use"] --> B{"PreToolUse<br/>hook"}
    B -- "deny" --> X["Chamada bloqueada<br/>(permissionDecisionReason<br/>volta ao modelo)"]
    B -- "allow / modify" --> T["Tool executa"]
    T --> P["PostToolUse hook<br/>transforma · normaliza · sanitiza"]
    P --> M["Modelo vê o<br/>tool result"]
```

### 1. PreToolUse: bloquear um reembolso acima de $500

> *Real SDK code. Runs every time. No prompt instruction needed.*

```python
from claude_agent_sdk import ClaudeAgentOptions, HookMatcher

async def block_large_refund(input_data, tool_use_id, context):
    tool_name = input_data["tool_name"]
    amount = input_data["tool_input"].get("amount", 0)
    if tool_name == "process_refund" and amount > 500:
        return {
            "hookSpecificOutput": {
                "hookEventName": "PreToolUse",
                "permissionDecision": "deny",
                "permissionDecisionReason":
                    f"Refund ${amount} exceeds $500 cap. "
                    f"Escalate to a human agent.",
            }
        }
    return {}     # else: allow the tool call

options = ClaudeAgentOptions(
    allowed_tools=["process_refund"],
    hooks={"PreToolUse": [HookMatcher(hooks=[block_large_refund])]},
)
```

> ✓ *100% guarantee. The refund cap is enforced in code, not in the model's judgment.*
>
> **Exam guide:** *"Implementing tool call interception hooks that block policy-violating actions (e.g., refunds exceeding $500) and redirect to alternative workflows."*

### 2. PostToolUse: normalizar antes de o modelo ver

> *Different MCP tools return different formats. Hooks reconcile them.*

```python
async def normalize_dates(input_data, tool_use_id, context):
    result = input_data["tool_response"]
    # Unify timestamp formats across MCP tools
    if "timestamp" in result:
        ts = result["timestamp"]
        if isinstance(ts, int):                          # Unix epoch
            result["timestamp"] = (
                datetime.utcfromtimestamp(ts).isoformat()
            )
        elif isinstance(ts, str) and "T" not in ts:      # "Mar 5, 2025"
            result["timestamp"] = parse_date(ts).isoformat()
    return {"hookSpecificOutput":
                {"hookEventName": "PostToolUse", "tool_response": result}}

options = ClaudeAgentOptions(
    hooks={"PostToolUse": [HookMatcher(hooks=[normalize_dates])]},
)
```

> Nota: o slide omite os imports de `datetime` e `parse_date`.

> ✓ *Model sees one consistent format. No prompt instruction needed to "parse dates correctly."*
>
> **Exam guide:** *"Implementing PostToolUse hooks to normalize heterogeneous data formats (Unix timestamps, ISO 8601, numeric status codes) from different MCP tools before the agent processes them."*

### Hook or prompt? The decision rule.

> *If the failure cost is real, you don't get to roll the dice.*

| ✓ Use a **HOOK** when… | Use a **PROMPT** when… |
|---|---|
| A business rule MUST hold every time | A preference is "usually good enough" |
| Financial limits, refund caps, credit checks | Tone, style, formatting |
| Compliance gates (KYC, identity verification) | Soft recommendations ("try first, then escalate") |
| Prerequisite ordering (verify → then refund) | Subjective judgment that benefits from model reasoning |
| Safety boundaries (no `DROP TABLE`) | Things the model is BETTER at deciding than your code |
| Auditability requirements | |

> *If you're tempted to put a hard rule in a prompt — stop. Write the hook.*

---

## Aula 2.11: Anti-Pattern: Critical Rule in the System Prompt

> **But everyone still puts the rule in the system prompt.**
> *Lecture 2.11 — Anti-Pattern: Critical Rule in the System Prompt. Root Cause Bias canonical pattern #4.*

### Why a "better" prompt can't get you to 100%

> *The failure isn't in what you wrote. It's in where you wrote it.*

1. **THE MODEL IS PROBABILISTIC BY DESIGN.** Toda saída é uma sequência de tokens amostrada. Mesmo com temperature 0, casos de borda, instruções conflitantes e frases incomuns produzem comportamento não determinístico. O compliance se aproxima de 100% assintoticamente, mas nunca chega lá.
2. **MORE EMPHASIS CAN BACKFIRE.** Empilhar restrições pode gerar interações inesperadas: o modelo pode seguir a regra A de um jeito que viola a regra B. *Threats and CAPS don't add reliability — they just add tokens.*
3. **THE RULE LIVES IN THE WRONG LAYER.** Uma regra de negócio é função da sua aplicação, não do raciocínio do modelo. Colocá-la no loop de raciocínio do modelo é uma escolha de arquitetura, e a arquitetura está errada.

> **Exam guide:** *"prompt instructions alone have a non-zero failure rate."*

### The distractor: "write the prompt more carefully"

> *This is the wrong answer the exam will offer you. Don't take it.*

```python
# The architect's instinct on the 11th violation:
system_prompt = """
You are a refund agent. CRITICAL RULES:
1. Maximum refund: $500 — NO EXCEPTIONS
2. Re-read rule 1 before every refund decision
3. Examples of correct behavior:
   - Request $400  → refund $400 ✓
   - Request $600  → ESCALATE, do not refund ✓
   - Request $1000 → ESCALATE, do not refund ✓
4. If you are about to refund over $500, STOP and re-evaluate
5. Repeat: maximum refund is $500
"""       # 200 tokens, still probabilistic
```

**What this fixes: the failure rate goes from 1% to 0.5%. Still not zero.**

- ✗ More tokens consumed on every refund decision (real cost)
- ✗ Still produces violations, just less often (still real cost)
- ✗ Rule still lives at the wrong architectural layer (real problem)

> **Exam guide:** *"Choosing hooks over prompt-based enforcement when business rules require guaranteed compliance."*

### The fix isn't a better prompt. It's a different LAYER.

> *Same rule. Same intent. Different place in the stack.*

**✗ Wrong layer (system prompt):** fica dentro do raciocínio do modelo. É probabilístico, com ~99% de confiabilidade.

```python
system_prompt = """
You are a refund agent.
Maximum refund: $500. Never exceed.
"""
```

**✓ Right layer (hook):** fica no código da sua aplicação. É determinístico, com 100% de confiabilidade.

```python
async def block_large_refund(input_data, ...):
    amount = input_data["tool_input"].get("amount", 0)
    if input_data["tool_name"] == "process_refund" \
                                and amount > 500:
        return {"hookSpecificOutput": {
            "permissionDecision": "deny",
            "permissionDecisionReason":
                "Refund exceeds cap. Escalate."
        }}
    return {}
```

> *The rule moved. The intent didn't. Now it can't be ignored.*

### The Root Cause Bias: pattern four of four

> *Fix the cause. Not the symptom. Every time.*

| Symptom | The distractor (wrong) | The right answer (root cause) |
|---|---|---|
| Tool routing unreliable | Add a classifier layer | Fix tool descriptions |
| Agent loops forever | Cap iterations at N | Fix structured error responses |
| Subagent output wrong | Add shared memory | Fix coordinator task decomposition |
| **Critical business rule not enforced** ← *destaque* | Add to system prompt (or rewrite it) | **Use a hook for deterministic enforcement** |

> *Four lectures. One pattern. Same answer every time — fix the cause, not the symptom.*

---

## Aula 2.12: Session management com `--resume` e `fork_session`

> **What about long investigations across multiple sessions?**
> *Lecture 2.12 — Session management: `--resume` and `fork_session`. When to resume. When to fork. When to start fresh.*

### It's Monday morning. Your half-done investigation is in Friday's session.

**Sexta à tarde:**

- Você passou 3 horas com o Claude analisando o módulo de auth.
- O Claude leu 14 arquivos, rastreou 6 cadeias de dependência e escreveu 200 linhas de notas.
- Você fechou o laptop antes de tirar conclusões.

**Segunda de manhã:**

- A context window daquela sessão tem US$ 0,47 em tool results.
- Você não quer refazer as 14 leituras de arquivo.
- Você também não quer tool results desatualizados (*stale*) corrompendo o trabalho de hoje.

***Question: do you resume Friday's session, or start fresh?***

> *Three SDK primitives. One decision rule. Both on the exam.*

### Three operations. Same SDK. Three different jobs.

> *Task Statement 1.7 tests all three.*

| # | Operação | O que faz | Melhor para |
|---|---|---|---|
| 1 | **CONTINUE** | Retoma a sessão mais recente do diretório, sem rastrear ID. | Apps de uma conversa por vez, "retomar o que eu estava fazendo" |
| 2 | **RESUME** | Retoma uma sessão específica pelo ID, que você mesmo rastreia. | Apps multiusuário, voltar a uma sessão que não é a mais recente |
| 3 | **FORK** | Copia uma sessão e cria uma ramificação. A original fica intacta. | Testar uma abordagem alternativa sem perder o baseline |

> *Each gets its own slide next. All three use the same SDK options shape.*

### 1. Continue: a mais recente, sem ID

> *Easiest pattern. Works when your app runs one conversation at a time.*

```python
from claude_agent_sdk import query, ClaudeAgentOptions

# First time — fresh session
async for msg in query(prompt="Analyze the auth module",
                       options=ClaudeAgentOptions(
                           allowed_tools=["Read", "Grep"])):
    print(msg)

# Later — same directory, same process or different
async for msg in query(prompt="Now refactor it to use JWT",
                       options=ClaudeAgentOptions(
                           allowed_tools=["Read", "Edit"],
                           continue_conversation=True)):
    print(msg)
    # ↑ resumes the most recent session
```

Basta definir `continue_conversation=True` nas options. O SDK encontra a sessão mais recente e continua dela.

> **Anthropic docs:** *"Continue finds the most recent session in the current directory. You don't track anything."*

### 2. Resume: uma sessão específica pelo ID

> *When "most recent" isn't good enough. Multi-user apps. Named investigations.*

```python
# Earlier — capture the session ID from a ResultMessage
session_id = None
async for msg in query(prompt="Investigate the refund bug",
                       options=ClaudeAgentOptions(
                           allowed_tools=["Read", "Grep"])):
    if isinstance(msg, ResultMessage):
        session_id = msg.session_id      # ← capture for later

# Later — pass session_id explicitly to resume THIS one
async for msg in query(prompt="What did we learn about the timing?",
                       options=ClaudeAgentOptions(
                           allowed_tools=["Read"],
                           resume=session_id)):
    print(msg)
    # ↑ resumes the specific session, not the most recent
```

**Na CLI:** `claude --resume <session-name>` retoma sessões nomeadas ao longo de vários dias.

> **Exam guide:** *"Using --resume with session names to continue named investigation sessions across work sessions."*

### 3. Fork: ramificar sem perder o baseline

> *Try two refactoring approaches in parallel. Both share the analysis. Neither overwrites the other.*

```python
# Original session — completed codebase analysis
baseline_session_id = "analysis-2026-05-27"

# Approach A: refactor to JWT
async for msg in query(prompt="Refactor auth to use JWT",
                       options=ClaudeAgentOptions(
                           resume=baseline_session_id,
                           fork_session=True)):
    print(msg)          # ← creates a NEW session from baseline

# Approach B: refactor to session cookies — independent branch
async for msg in query(prompt="Refactor auth to use session cookies",
                       options=ClaudeAgentOptions(
                           resume=baseline_session_id,
                           fork_session=True)):
    print(msg)          # ← another NEW session from same baseline

# The original baseline session is untouched and still resumable.
```

> *Both forks inherit the analysis. Each runs independently. The baseline is preserved.*
>
> **Exam guide:** *"Using fork_session to create parallel exploration branches (e.g., comparing two testing strategies or refactoring approaches from a shared codebase analysis)."*

### When to resume, and when to start fresh

> *Stale tool results in a resumed session are worse than no context at all.*

| Resume quando… | Start fresh (com *summary injection*) quando… |
|---|---|
| Os arquivos que o agente já leu não mudaram | Os arquivos mudaram desde a última leitura do agente |
| O estado do codebase hoje é o mesmo que o agente viu | Passou bastante tempo e o codebase andou |
| Você está retomando minutos ou horas depois, no mesmo contexto | Os tool results anteriores estariam desatualizados ou enganosos |
| Você quer fazer um follow-up que se apoia na análise anterior | O agente reanalisaria dados velhos em vez da realidade atual |
| ✓ *O contexto anterior ainda é, em grande parte, válido.* | ✓ *Escreva um resumo estruturado dos findings e injete-o na nova sessão como contexto inicial.* |

> **Exam guide:** *"Why starting a new session with a structured summary is more reliable than resuming with stale tool results."*

O diagrama abaixo não está nos slides. Ele resume a regra de decisão da aula.

```mermaid
flowchart TD
    A{"O contexto anterior<br/>ainda é válido?"}
    A -- "Não: arquivos mudaram,<br/>tool results stale" --> F["START FRESH<br/>+ structured summary injection"]
    A -- "Sim" --> B{"Qual é a necessidade?"}
    B -- "Sessão mais recente<br/>(uma conversa por vez)" --> C["CONTINUE<br/>continue_conversation=True"]
    B -- "Sessão específica<br/>(multiusuário, investigação nomeada)" --> D["RESUME<br/>resume=session_id"]
    B -- "Testar alternativa sem<br/>perder o baseline" --> E["FORK<br/>resume=session_id<br/>fork_session=True"]
```

### Recap + references

> *Bookmark this slide. Code samples and official docs in one place.*

**Três coisas para lembrar:**

1. **Continue, resume e fork** são três operações com o mesmo formato de options no SDK. *Continue* pega a sessão mais recente, *resume* mira um ID específico e *fork* ramifica sem mexer no baseline.
2. **A decisão que mais importa:** faça *resume* quando o contexto anterior ainda é válido. Comece do zero, com um resumo injetado, quando os tool results ficaram desatualizados.
3. **Sessões persistem a CONVERSA, não o filesystem.** Para snapshots de arquivos e rollback, use *file checkpointing*, que é outro recurso.

**Documentação oficial:**

- Sessions overview: `docs.claude.com/en/api/agent-sdk/sessions`
- Persist sessions to external storage (production): `docs.claude.com/en/api/agent-sdk/session-store`
- File checkpointing: `docs.claude.com/en/api/agent-sdk/checkpointing`
- Código do curso: `github.com/command0r/CCA-F/tree/main/S02/L12-Session-Management/`
- CCA-F Exam Guide: Task Statement 1.7, *Manage session state, resumption, and forking*

> *All technical claims in this lecture verified against the official Anthropic docs + installed claude-agent-sdk 0.2.87.*

---

## Aula 2.13: Scenario 3 walkthrough: Multi-Agent Research System

> **We've covered every piece. Let's put one together end-to-end.**
> *Lecture 2.13 — Scenario 3 walkthrough: Multi-Agent Research System. One of the six exam scenarios. Coordinator, four subagents, parallel spawn, hooks, sessions — all of it.*

### Exam Scenario 3, verbatim do guia CCA-F

> *"You are building a multi-agent research system using the Claude Agent SDK. A coordinator agent delegates to specialized subagents: one searches the web, one analyzes documents, one synthesizes findings, and one generates reports. The system researches topics and produces comprehensive, cited reports."*
> — CCA-F Exam Guide v0.1, page 11

O cenário tem quatro subagents com nome, um coordinator e relatórios completos com citações. Cada exame traz 4 dos 6 cenários, e este é um deles.

### Hub-and-spoke. Four named subagents. One coordinator.

> *The architecture the exam guide describes, drawn explicitly.*

```mermaid
flowchart TB
    U["User request:<br/>research + cited report"] --> C{{"Coordinator"}}
    C <--> W["web research<br/>subagent"]
    C <--> D["document analysis<br/>subagent"]
    C <--> S["synthesis<br/>subagent"]
    C <--> R["report generation<br/>subagent"]
    C --> CR["Cited report"]
```

> *Hub-and-spoke from L2.5. Parallel-spawn from L2.7. New job for each subagent.*

### One user request. Watch what the system has to do.

> *We'll trace this prompt through every subagent in the next four slides.*

```text
USER:
"Research the state of retrieval-augmented generation in late 2025. Cover the top
three vector databases, the most cited papers since January, and the practical
guidance from the major model vendors. Produce a 2-page report with citations on
every claim."
```

- **Web research subagent** → cited papers, vendor guidance
- **Document analysis subagent** → benchmark reports for the three DBs
- **Synthesis subagent** → cross-cuts findings into one comparison
- **Report generation subagent** → 2-page document with inline citations

> *No single subagent could do this well alone. That's why the architecture exists.*

O diagrama abaixo não está nos slides. Ele junta os quatro passos seguintes em um só fluxo.

```mermaid
flowchart TB
    U["User request"] --> S1["Step 1 — Coordinator decompõe<br/>(goal + quality criteria)"]
    S1 --> S2["Step 2 — Spawn em paralelo, 1 turno<br/>web_research ×2 + document_analysis"]
    S2 --> S3["Step 3 — synthesis<br/>(contexto + findings passados no prompt)"]
    S3 --> V{"Step 4 — Validate<br/>every DB covered?<br/>every claim cited?"}
    V -- "DB sem cobertura" --> RD["Re-spawn document_analysis<br/>com query específica"]
    V -- "claim sem citação" --> RW["Re-spawn web_research<br/>com query específica"]
    RD --> S3
    RW --> S3
    V -- "cobertura completa" --> RG["report_generation"]
    RG --> OUT["2-page cited report"]
```

### Step 1: o coordinator decompõe o pedido

> *From L2.9: goals over steps. Dynamic selection. Sharp partition.*

**Procedural (don't)**

```text
"Step 1: spawn web_research.
 Step 2: spawn doc_analysis.
 Step 3: spawn synthesis.
 Step 4: spawn report_generation."
```

✗ Os mesmos quatro subagents para todo pedido, sem seleção dinâmica. Falha em consultas simples.

**Goal + quality (do)**

```text
"Produce a cited report covering the
 topics the user named. Pick the
 subagents you need. Every claim has
 a source URL. Coverage gaps trigger
 a re-spawn with a tighter query."
```

✓ Deixa o coordinator se adaptar ao que cada usuário realmente pediu.

> *Maps directly to Task Statement 1.2 — overly narrow decomposition is named in the exam guide as a risk.*

### Step 2: spawn em paralelo, não em sequência

> *All needed subagents emitted in ONE coordinator turn. Same pattern from L2.7.*

```python
# Inside the coordinator's response (single turn):
Agent(subagent_type="web_research",
      prompt="Search for the most cited RAG papers since Jan 2025...")
Agent(subagent_type="web_research",
      prompt="Find vendor guidance from Anthropic, OpenAI, Google...")
Agent(subagent_type="document_analysis",
      prompt="Read the benchmark PDFs for pgvector, Qdrant, Weaviate...")
# → all three subagents run concurrently
```

> *One coordinator turn. Three Agent calls. Three subagents running at the same time. Same primitive — Agent — used three times.*
>
> **Exam guide:** *"Spawning parallel subagents by emitting multiple Task tool calls in a single coordinator response rather than across separate turns."*

### Step 3: synthesis vê SÓ o que o coordinator entrega

> *From L2.5: subagents have isolated context. From L2.6: the Task prompt is the only handoff.*

**O que o synthesis subagent herda:** nada. Não herda histórico de conversa, findings de outros subagents, o pedido do usuário nem os critérios de qualidade.
✗ *Até que o coordinator passe isso explicitamente no prompt.*

**O que o coordinator PRECISA passar:**

```python
Agent(subagent_type="synthesis", prompt="""
  CONTEXT:
    User asked for RAG report covering 3 DBs,
    cited papers since Jan 2025, vendor guidance.
  PRIOR FINDINGS (structured JSON):
    web_research output: [...source URLs + claims]
    document_analysis output: [...benchmark fields]
  GOAL: Cross-cut findings into one comparison.
        Preserve source URLs against every claim.
  OUTPUT: JSON with {claim, sources, db_compared}.
""")
```

> **Exam guide:** *"Including complete findings from prior agents directly in the subagent's prompt."*

### Step 4: agregar, validar e criar de novo quando há lacunas

> *From L2.9: iterative refinement. Don't ship partial work as the final report.*

```python
# In the coordinator's logic, after all subagents return:
results = aggregate(subagent_outputs)

# Validate against quality criteria:
if not every_db_covered(results):
    Agent(subagent_type="document_analysis",
          prompt="Specifically the Weaviate benchmark file — extract...")
if not every_claim_cited(results):
    Agent(subagent_type="web_research",
          prompt="Find a citation for: '<specific claim>'")

# Only when coverage is complete:
Agent(subagent_type="report_generation",
      prompt="Compose final 2-page report from: [aggregated results]")
```

> *The loop runs until coverage is sufficient. THEN report_generation fires. Not before.*
>
> **Exam guide:** *"iterative refinement loops where the coordinator evaluates synthesis output for gaps, re-delegates with targeted queries."*

### Recap + references

> *Scenario 3 in one screen. Bookmark before the practice quiz.*

**O que o exame cobra no Scenario 3:**

1. **Quatro subagents com nome:** web research, document analysis, synthesis e report generation. *Saiba os nomes exatos.*
2. **Prompt do coordinator orientado a objetivo**, com critérios de qualidade, e não um pipeline procedural (L2.9).
3. **Parallel spawn:** várias chamadas `Agent` em um único turno do coordinator (L2.7).
4. **Contexto isolado dos subagents:** o coordinator precisa passar os findings explicitamente, em um handoff estruturado (L2.5, L2.6).
5. **Iterative refinement:** criar de novo os subagents que deixaram lacunas de cobertura antes de chamar `report_generation` (L2.9).

**Referências oficiais:**

- Agent SDK, Subagents: `docs.claude.com/en/api/agent-sdk/subagents`
- Agent SDK, Overview: `docs.claude.com/en/api/agent-sdk/overview`
- Building effective agents (orchestrator-workers): `anthropic.com/engineering/building-effective-agents`
- Aulas do curso aplicadas aqui: L2.5–L2.7 (multi-agent foundations), L2.9 (decomposition disciplines), L2.12 (sessions for long investigations)
- CCA-F Exam Guide: Scenario 3, page 11, e Task Statements 1.2, 1.3 e 1.7

> *Cross-cuts three exam domains: Agentic Architecture, Tool Design, Context Management.*

---

## Mapa do exam guide

Referências ao CCA-F Exam Guide:

| Referência | Tema | Aula(s) |
|---|---|---|
| Domain 1 | *"Every Domain 1 question is a Root Cause Bias question in disguise."* | 2.x, 2.8, 2.11 |
| Task Statement 1.2 | Four disciplines for decomposition; overly narrow decomposition como risco | 2.9, 2.13 |
| Task Statement 1.3 | Citada nas referências do Scenario 3 | 2.13 |
| Task Statement 1.5 | Hooks `PreToolUse` e `PostToolUse` | 2.10 |
| Task Statement 1.7 | Manage session state, resumption, and forking | 2.12 |
| Scenario 3 (p. 11) | Multi-Agent Research System | 2.13 |
| Domínios do exame citados | Agentic Architecture, Tool Design, Context Management | 2.13 |

---
