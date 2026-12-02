# Anthropic Architect Foundations (CCA-F): anotações de aula, Seção 5

> Títulos de slides, código e citações estão em inglês, como aparecem no curso e no exame. As explicações estão em português.

*As afirmações técnicas dos slides foram conferidas em 01/12/2026 na documentação da Claude API (`platform.claude.com/docs`: prompting best practices, thinking, extended thinking, structured outputs, batch processing e rate limits). Onde o slide diverge da documentação atual, há uma **Nota** logo depois.*

---

## Visão geral: Section 5, Prompt Engineering & Structured Output

> *Section 5 — Domain 4. 20% of the CCA-F exam — eight lectures.*

*Os slides citam "lecture 5.31", "5.34", "5.35", "5.36" e "5.37". Os números 5.32, 5.33 e 5.38 foram inferidos pela sequência, que continua a da Seção 4 (a demo da Seção 4 é a 4.30). O repositório da demo usa o caminho `S05/L08-...`, que confirma a demo como a oitava aula da seção.*

> *First — the architectural foundation. Where does prompt content go, and why?*

---

## Aula 5.31: Prompt Architecture: Where Content Goes

*Fonte: fotos 1–6 (30/11, 07:40–07:56). A aula não tem slide de "In this lecture": ela abre na visão geral da seção (foto 1), que marca o primeiro item como "(this lecture)". Entre a foto 4 (07:44) e a foto 5 (07:54) há 10 minutos sem fotos, ainda dentro da mesma aula.*

### You ported the GPT-4 prompt to Claude. Quality dropped. Why?

**WHAT GOT PORTED:**

```python
system="You are a helpful customer support agent."

messages=[
  {"role": "user", "content": "Refund my order #12345"}
]

# ~50 words of system prompt total.
# Claude's outputs are inconsistent, under-steered,
# missing the team's escalation logic.
```

**WHAT CLAUDE NEEDS:**

```python
system="""
  <role>
    You are the customer support agent for...
  </role>
  <instructions>
    For refund requests: verify the order, check
    eligibility against <eligibility_rules>, ...
  </instructions>
  <eligibility_rules>...</eligibility_rules>
  <escalation_criteria>...</escalation_criteria>
  <examples>...</examples>
"""

# ~1500-2000 words. Anthropic's own production
# system prompts land in this range.
```

Um system prompt de uma linha deixa o Claude sem direção: ele não conhece as regras de elegibilidade nem os critérios de escalonamento do time, e as respostas variam. A versão da direita separa cada tipo de conteúdo numa tag (papel, instruções, regras, critérios de escalonamento, exemplos), e as instruções apontam para as tags pelo nome (*"check eligibility against `<eligibility_rules>`"*).

> *Claude weights system prompts more heavily than GPT-4. Short prompts leave it under-steered.*

> **Nota (conferida na documentação):** a documentação não compara Claude com GPT-4 nem fixa um tamanho para o system prompt. Os números (~50 e ~1.500–2.000 palavras) são do curso. O que a página de best practices recomenda é dar um papel no system prompt (*"Even a single sentence makes a difference"*), ser explícito e estruturar o prompt com tags XML.

### System vs user — stability is the rule.

> *system is a top-level parameter on messages.create. messages array is user + assistant only.*

| `system` parameter | `user` message |
|---|---|
| **Stable across requests. Cacheable.** | **Specific to THIS request. Not cacheable.** |
| Papel e persona | A pergunta ou a tarefa em si |
| Regras de comportamento | O documento sendo processado agora |
| Convenções de formato de saída | ID do cliente, número do pedido, data de hoje |
| Conhecimento de domínio que não muda a cada chamada | Contexto da conversa dos turnos anteriores |
| Exemplos few-shot que codificam uma política reutilizável (*Task Statement 5.2 — escalation criteria with few-shot live in the system prompt*) | Exemplos pontuais, que não generalizam |
| Definições de tools, se você usa tools | |
| O cache funciona na camada da API quando o conteúdo é idêntico entre requisições. Colocar dado da requisição aqui derruba o cache. | É na mensagem do usuário que o Claude procura **o que** você quer. É no system prompt que ele procura **como** se comportar. |

> *Stable goes in system. This-request goes in user. Wrong placement defeats prompt caching.*

O diagrama abaixo não está nos slides. Ele transforma a tabela em uma pergunta: o conteúdo muda a cada requisição?

```mermaid
flowchart TD
    C["Conteúdo do prompt"] --> Q{"Muda a cada<br/>requisição?"}
    Q -- "Não" --> S["Parâmetro system<br/>papel, regras, formato de saída,<br/>domínio, few-shot de política, tools"]
    Q -- "Sim" --> U["Mensagem user<br/>pergunta, documento atual,<br/>ID do cliente, data, contexto"]
    S --> P["Prefixo idêntico entre requisições:<br/>o cache acerta"]
    U --> F["Fica depois do prefixo cacheado"]
    X["Dado da requisição<br/>colocado no system"] -.->|quebra| P
```

> **Nota (conferida na documentação):**
>
> - **O cache não é automático: ele é opt-in.** Você o liga com `cache_control`, no topo da requisição (`cache_control={"type": "ephemeral"}`, que cacheia o último bloco cacheável) ou em blocos específicos (até 4 breakpoints). O cache é por **prefixo**, na ordem `tools` → `system` → `messages`, e qualquer byte diferente invalida tudo o que vem depois dele. Por isso um dado da requisição no `system` derruba o cache do `system` e das mensagens, mas não o das `tools`. Prefixos abaixo do mínimo do modelo (de 512 a 4.096 tokens, conforme o modelo) não são cacheados. Para conferir se o cache está acertando, olhe `usage.cache_read_input_tokens`.
> - **`role: "system"` dentro de `messages` já existe nos modelos recentes.** Claude Opus 4.8, Opus 5, Opus 5.5, Fable 5.x, Sonnet 5.5 e Haiku 5.5 aceitam uma mensagem `{"role": "system", ...}` **no meio** da conversa, para instruções de operador que chegam durante a sessão sem invalidar o cache. Ela nunca pode ser `messages[0]` e precisa vir depois de uma mensagem `user`. Em modelos sem suporte, como Sonnet 4.6 e Sonnet 5, ela dá 400. O system prompt principal continua no parâmetro `system`: o "NEVER" do recap combate o hábito da sintaxe da OpenAI de pôr o system prompt como primeira mensagem do array.

### XML tags — Claude was trained to read them.

> *Wrap each content type in its own tag. Use consistent, descriptive names.*

```python
system="""
  <role>
    You are a contract analysis assistant for...
  </role>

  <instructions>
    For each contract, extract the parties,
    effective date, and termination clause.
    Flag any unusual indemnification language.
  </instructions>

  <examples>
    <example>
      <input>...</input>
      <output>...</output>
    </example>
    # 3-5 examples is the sweet spot
  </examples>

  <output_format>
    Return a JSON object with keys: parties
    (array), effective_date (ISO 8601),
    termination (string), indemnification_flag
    (boolean).
  </output_format>
"""
```

- **CANONICAL NAMES.** Segundo o slide, a Anthropic documenta estes nomes de tag: `<instructions>`, `<context>`, `<input>`, `<example>`, `<examples>`, `<document>`, `<documents>`, `<thinking>`, `<answer>`. Use esses por padrão e invente outros só quando o conjunto canônico não servir.
- **WHY XML.** Os dados de treino do Claude têm muito XML. As tags são delimitadores sem ambiguidade e sinalizam estrutura melhor que markdown ou texto corrido.
- **NESTING IS OK.** `<documents><document>...</document></documents>` é o padrão documentado. Use o aninhamento para agrupar conteúdo do mesmo tipo.

> *3-5 examples is the documented sweet spot. More is not better — it crosses into instruction saturation.*

> **Nota (conferida na documentação):** a página de best practices recomenda tags XML para *"parse complex prompts unambiguously"* e cita `<instructions>`, `<context>` e `<input>` como exemplos, além de `<example>`/`<examples>` e `<documents>`/`<document index="n">`. Mas ela não apresenta uma lista fechada de "nomes canônicos" nem diz que o Claude foi treinado em tags específicas: a regra é *"Use consistent, descriptive tag names across your prompts"*. Os 3–5 exemplos estão lá (*"Include 3–5 examples for best results"*). A mesma página acrescenta uma regra que o slide não traz: documentos longos vão no **topo** do prompt, acima da pergunta, das instruções e dos exemplos (*"Put long-form data at the top"*).

### Three things the docs don't warn you about loudly enough.

> *All three burn architects in production. Worth a sticky note on the monitor.*

1. **MISMATCHED XML TAGS CAUSE SILENT DRIFT — NOT ERRORS.** Uma tag `<context>` ou `<example>` sem fechamento **não** devolve erro 400. O Claude absorve em silêncio o resto do prompt (instruções, exemplos, especificação de formato) como dado dentro da tag aberta. A saída deriva, sem linha de log e sem aviso. A correção é validar o pareamento das tags no template do prompt antes de enviar.
2. **TAG-NAME COLLISIONS WITH USER CONTENT.** Você envolve a entrada do usuário em `<query>...</query>`, e o usuário cola um texto que contém a string `</query>`. O Claude trata o primeiro `</query>` que encontra como o fechamento da tag, e o resto do conteúdo do usuário fica **fora** do seu invólucro, como instrução crua do prompt. A correção é usar nomes de tag raros (`<user_input_2026_q4>`) ou escapar tags de fechamento literais no conteúdo do usuário.
3. **PER-REQUEST DATA IN THE SYSTEM PROMPT DEFEATS CACHING.** A data de hoje, o ID do cliente, o documento atual: qualquer coisa que muda a cada requisição. No system prompt, ela muda a chave do cache a cada chamada. A taxa de acerto do cache vai a zero, a conta vem a preço cheio, e você não sabe por quê. A correção é a regra do slide "System vs user": o estável no `system`, o desta requisição no `user`.

> *Anti-patterns are how architects learn the layer below the docs.*

### Recap + references

**Três coisas para lembrar:**

1. `system` é um parâmetro de primeiro nível do `messages.create`. O array `messages` só tem `user` e `assistant`. **Nunca** ponha `role: "system"` dentro do array `messages`: é sintaxe da OpenAI e está errada para o Claude. (Veja a nota acima: os modelos mais novos aceitam mensagens de sistema no **meio** da conversa.)
2. O estável vai no `system`, o desta requisição vai no `user`. O lugar errado derruba o prompt caching. Exemplos few-shot que codificam uma política reutilizável (critérios de escalonamento) moram no `system` (Task Statement 5.2).
3. Tags XML não são decoração opcional. Use os nomes canônicos da Anthropic. Cuidado com tags não fechadas (deriva silenciosa) e com colisão de nomes de tag com o conteúdo do usuário.

**Referências:**

- Anthropic docs, Claude prompting best practices: `platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices`
- Anthropic docs, Messages API reference: `platform.claude.com/docs/en/api/messages`
- *(Note: old /system-prompts, /use-xml-tags, and /be-clear-and-direct URLs all redirect to the consolidated page above.)*

---

## Aula 5.32: Few-Shot Examples Done Right

*Fonte: fotos 7–11 (07:58–08:13).*

> *Maps to Task Statement 4.2 in the exam guide.*

**Nesta aula:**

- Os três critérios de seleção que a Anthropic nomeia, e o que eles significam
- A quantidade certa: os 3–5 da Anthropic e os 2–4 do exame
- A armadilha da diversidade: exemplos que travam padrões por acidente
- Viés de recência, o "penhasco" do excesso de exemplos e onde os exemplos ficam

### Claude flags every minor style issue as severity=high. How do you fix it?

| | |
|---|---|
| **THE ASK** | Construir uma skill de code review que marque bugs reais com severidade alta e mostre problemas de estilo como notas. |
| **WHAT KEEPS HAPPENING** | O Claude marca tudo como severidade alta. Uma inconsistência de nome? high. Uma vírgula final faltando? high. Um possível null-pointer? high. Fadiga do revisor, em todo PR. |
| **THE THREE WRONG FIXES — TRIED IN ORDER** | `1. "Be less strict" added.` → no change. `2. Temperature lowered.` → no change. `3. "Only flag real bugs."` → no change. |

**THE RIGHT FIX — TWO EXAMPLES:**

```text
<example>
  Input:  data.filter(
            x => x.active);
  Output: severity=note
          (style, not a bug)
</example>
<example>
  Input:  data.filter(
            x => x.active
            == true);
  Output: severity=high
          (== coerces truthy)
</example>
```

Instruções em prosa como "seja menos rigoroso" não dizem **onde** fica o limiar entre nota e bug. Dois exemplos lado a lado, um de cada lado da linha, mostram o limiar.

> *Few-shot examples calibrate the threshold. Prose instructions don't.*

### Three selection criteria. One number.

> *Verbatim from Anthropic's prompting best practices page.*

1. **RELEVANT.** *"Mirror your actual use case closely."* Os exemplos precisam sair do tipo de entrada que o Claude vai ver em produção. Uma skill de code review precisa de exemplos de code review, não de exemplos genéricos de "seja útil".
2. **DIVERSE.** *"Cover edge cases and vary enough that Claude doesn't pick up unintended patterns."* Se todos os exemplos por acaso têm 3 bullets, o Claude produz 3 bullets mesmo quando o caso pede 5. A diversidade evita a captura de padrões incidentais.
3. **STRUCTURED.** *"Wrap examples in `<example>` tags (multiple in `<examples>` tags)."* A estrutura XML diz ao Claude onde os exemplos terminam e as instruções começam. É o mesmo padrão XML da aula 5.31.

**COUNT:**

| Fonte | Quantidade |
|---|---|
| Ponto ideal documentado pela Anthropic | **3–5 exemplos** |
| Formulação do exam guide do CCA-F | **2–4 exemplos** |

Os dois são *"a small handful"*, e nenhum está errado. O exame cobra o número 2–4. Em produção, ajuste para 3–5.

> *Relevant. Diverse. Structured. 3-5 examples in `<example>` tags.*

> **Nota (conferida na documentação):** os três critérios estão na página de best practices com essas palavras, e o terceiro termina com *"so Claude can distinguish them from instructions"*. A dica que acompanha a lista diz *"Include 3–5 examples for best results"* e sugere pedir ao próprio Claude que avalie a relevância e a diversidade dos exemplos ou gere outros a partir do conjunto inicial. O número 2–4 vem do exam guide e não aparece na documentação.

### Three things the docs don't tell you about few-shot.

> *Empirical studies + production scars. All three earn architect attention.*

1. **THE DIVERSITY TRAP — INCIDENTAL PATTERN CAPTURE.** O seguimento preciso de instruções do Claude 4.x amplifica uma falha conhecida: ele pega padrões que você não queria fixar. Quatro exemplos que por acaso têm 3 bullets? O Claude produz 3 bullets, sempre. O sintoma é *"Claude won't generalize"*. A correção errada é "mais exemplos". A certa é exemplos mais **DIVERSOS**: varie de propósito o tamanho, a estrutura e o vocabulário.
2. **RECENCY BIAS — ORDER EFFECTS ARE MEASURABLE.** Há uma diferença de desempenho de até 16,3% entre a ordem com o exemplo mais negativo por último e a ordem com o mais positivo por último (arXiv 2302.11042). Se você agrupa os exemplos por classe (três positivos e depois três negativos), o Claude puxa para a classe que fecha a lista. A Anthropic não documenta isso. A correção é ordem aleatória ou intercalada por classe. Nunca agrupe.
3. **THE OVER-PROMPTING CLIFF — MORE IS NOT BETTER.** Um estudo da Siemens AG com a TU Munich (set/2025) mediu GPT-4o, GPT-3.5, LLaMA-3.1-8B e Gemma-3 em várias quantidades de exemplos. Os quatro atingem o pico entre 5 e 20 exemplos e depois **CAEM** à medida que mais exemplos entram. Os "3–5" da Anthropic ficam na zona segura. Passando de 10 exemplos, prove o ganho marginal de precisão num eval antes de ir para produção. O custo também conta: cada exemplo multiplica os tokens de entrada.

*Sources: Anthropic best-practices page; arxiv 2509.13196 (Siemens); arxiv 2302.11042 (recency).*

O diagrama abaixo não está nos slides. Ele junta a aula num mapa de sintoma para correção.

```mermaid
flowchart TD
    S{"Qual é o sintoma?"}
    S -- "Limiar errado:<br/>tudo vira severity=high" --> E["Exemplos dos dois lados do limiar<br/>em vez de instrução em prosa<br/>ou temperature"]
    S -- "Claude não generaliza:<br/>repete um padrão acidental" --> D["Exemplos mais DIVERSOS,<br/>não mais exemplos"]
    S -- "Puxa para a classe<br/>do fim da lista" --> O["Ordem aleatória ou<br/>intercalada por classe"]
    S -- "Muitos exemplos e<br/>a precisão caiu" --> N["Volte para 3–5.<br/>Acima de 10, prove no eval"]
```

### Recap + references

**Três coisas para lembrar:**

1. Relevante, diverso e estruturado: os três critérios de seleção que a Anthropic nomeia. A quantidade é 3–5 (produção) ou 2–4 (exame). Os dois são *"a small handful"*.
2. Exemplos few-shot calibram limiares e fixam o formato de saída. Instruções em prosa como *"be less strict"* não fazem isso. Quando as saídas do Claude se agrupam do jeito errado, recorra primeiro aos exemplos.
3. Três pegadinhas de produção: a armadilha da diversidade (varie de propósito, ou o Claude trava padrões incidentais), o viés de recência (ordem aleatória ou intercalada, nunca agrupada) e o penhasco do excesso de exemplos (mais não é melhor depois de um punhado).

**Referências:**

- Anthropic docs, Claude prompting best practices — Use examples: `platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices`
- *Worth reading if you ship few-shot in production:* "Optimal Number of Few-Shot Examples", Siemens AG, `arxiv.org/abs/2509.13196`. *Empirical study showing the over-prompting cliff across four frontier models.*

---

## Aula 5.33: Chain of Thought + Extended Thinking

*Fonte: fotos 12–16 (08:15–08:22).*

> *Two mechanisms. One exam trap. Pick the right one for the task.*

**Nesta aula:**

- CoT por prompt x extended thinking da API: o que cada um é
- Adaptive thinking: o caminho atual da API (`budget_tokens` está deprecated)
- As incompatibilidades: `tool_choice` forçado e prefill não funcionam
- A armadilha do Root Cause Bias: quando extended thinking é a resposta errada

### Two mechanisms. They're not interchangeable.

| | Prompt-CoT | API extended thinking |
|---|---|---|
| **O que é** | **A PROMPT PATTERN.** | **A RUNTIME MODEL MODE.** |
| **Onde vive** | No texto do prompt | Na chamada da API |
| **Forma** | `<thinking>Let me work through this...</thinking>` `<answer>...</answer>` | `thinking: {type: "adaptive", ...}` `output_config: {effort: "medium"}` |
| **Saída** | Visível na resposta do Claude | Blocos de thinking separados |
| **Custo** | De graça, sem custo extra | Custa tokens de saída |
| **Use como** | Plano B quando o thinking está desligado, estrutura nos exemplos, para moldar o formato do raciocínio | Raciocínio mais profundo, verificação em várias etapas, profundidade adaptativa |

> *Wrong answer on the exam: 'add `<thinking>` tags' when thinking is already on. They double-narrate.*

### Adaptive thinking — the current path. budget_tokens is legacy.

> *Manual enabled returns 400 on Opus 4.8/4.7. Adaptive works everywhere.*

```python
# Current path — adaptive thinking (Sonnet 4.6+)
client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=4096,
    thinking={"type": "adaptive"},
    output_config={"effort": "medium"},
    messages=[...],
)

# Legacy — manual budget_tokens (returns
#          400 on Opus 4.8/4.7)
client.messages.create(
    model="claude-opus-4-5",
    max_tokens=4096,
    thinking={"type": "enabled",
              "budget_tokens": 2048},
    messages=[...],
)
```

- **EFFORT LEVELS:** `low | medium | high | xhigh | max`. Comece em `low` e só suba se a precisão ficar irregular num eval. `xhigh` e `max` são caros.
- **BUDGET RULE:** no caminho legado, `budget_tokens` precisa ser menor que `max_tokens`. O adaptive gerencia isso internamente.
- **INTERLEAVED:** no 4.6+, o thinking entre chamadas de tool é **AUTOMÁTICO**, sem header beta. No 4.5 e anteriores, exige o header `interleaved-thinking-2025-05-14`.

> *Adaptive lets the model pick depth. Manual budgets are a foot-gun and are going away.*

> **Nota (conferida na documentação):**
>
> - **"Adaptive works everywhere" não vale para os modelos antigos.** Claude Opus 4.5, Sonnet 4.5 e Haiku 4.5 só têm o modo manual, e neles `type: "adaptive"` devolve 400. A página de extended thinking resume a situação: o modo manual está *deprecated* no Opus 4.6 e no Sonnet 4.6, e *"Claude 4.7 and later models do not support it and reject requests that use it, returning a 400 error"*.
> - **Níveis de effort:** o `xhigh` chegou com o Opus 4.7, e o Sonnet 4.6 aceita `low`, `medium`, `high` e `max`. O padrão é `high` na maioria dos modelos, e `medium` no Opus 5.5 e no Haiku 5.5. A documentação não manda "começar em `low`": ela indica `low` para subagentes e tarefas simples, pelo menos `high` para trabalho que depende de inteligência, e medir em requisições reais antes de subir o padrão.
> - **Regra do budget (modo manual):** no mínimo 1.024 tokens e menos que `max_tokens`. A exceção é o interleaved thinking no modo manual, em que o budget cobre o turno inteiro e pode passar de `max_tokens`.
> - **Interleaved:** com adaptive thinking, ele é automático. O header `interleaved-thinking-2025-05-14` serve ao modo manual no Opus 4.5, Sonnet 4.5, Haiku 4.5 e anteriores. No Sonnet 4.6, o modo manual com o header ainda funciona, mas está deprecated. O Opus 4.6 não tem interleaving no modo manual.

### The two things the exam tests on this topic.

**THINGS EXTENDED THINKING DOES NOT WORK WITH:**

```text
tool_choice: {"type": "any"}    → 400 error
tool_choice: {"type": "tool"}   → 400 error
Only tool_choice: "auto" and "none" are compatible.
```

- Prefill do assistente (o truque `{"role": "assistant", ...}` da aula 5.34) → não é suportado com extended thinking.
- Se você **PRECISA** de uso forçado de tool ou de prefill, desligue o extended thinking e use o prompt-CoT como plano B para o raciocínio.

**THE SEDUCTIVE WRONG ANSWER (TASK STATEMENT 4.6 PATTERN):**

| | |
|---|---|
| **Scenario** | Durante o code review, o Claude racionaliza e deixa passar bugs não óbvios. A saída é confiante, mas errada. |
| **WRONG FIX** | *"Enable extended thinking for deeper review."* Parece certo, mas o mesmo raciocinador que perdeu o bug só o racionaliza com mais cuidado na segunda vez. |
| **RIGHT FIX** | Uma segunda instância revisora, independente. Contexto novo, sem exposição à geração original, revisando a saída como entrada. É o padrão canônico contra o viés de confirmação da autorrevisão. |
| **Root Cause Bias** | O sintoma é *"low quality on hard reasoning"*. A correção errada escala o mesmo raciocinador. A certa acrescenta um revisor independente. |

> *Extended thinking is a tool. It is not a substitute for an independent review pass.*

Os diagramas abaixo não estão nos slides. O primeiro mostra a escolha do mecanismo. O segundo mostra o Root Cause Bias da aula.

```mermaid
flowchart TD
    A["Tarefa que pede raciocínio"] --> B{"Precisa de tool_choice<br/>forçado ou de prefill?"}
    B -- "Sim" --> C["Thinking desligado:<br/>prompt-CoT com tags thinking e answer"]
    B -- "Não" --> D["Adaptive thinking<br/>+ output_config.effort"]
    D --> E["Não acrescente tags de thinking<br/>no prompt: narração dupla"]
```

```mermaid
flowchart LR
    S["Sintoma: o review deixa passar<br/>bugs não óbvios, com confiança"] --> W["Correção errada:<br/>ligar extended thinking"]
    W --> W2["O mesmo raciocinador<br/>racionaliza melhor o mesmo bug"]
    S --> R["Correção certa: segunda<br/>instância revisora, contexto novo"]
    R --> R2["Revisa só a saída,<br/>sem o viés da geração original"]
```

> **Nota (conferida na documentação):** a incompatibilidade com `tool_choice` forçado é do **modo manual** (`type: "enabled"`): *"Using `tool_choice: {"type": "any"}` or `tool_choice: {"type": "tool", "name": "..."}` results in an error because these options force tool use, which is incompatible with manual extended thinking."* Com **adaptive thinking**, o `tool_choice` forçado funciona, e a resposta começa direto na chamada da tool, sem bloco de thinking. A exceção são Claude Opus 5.5, Sonnet 5.5, Fable 5.1/5.2 e Mythos 5.1/5.2, que recusam `tool_choice` forçado em **qualquer** requisição, com ou sem thinking (400 `tool_choice: type "tool" and "any" are not supported for this model.`). Quanto ao prefill: nos modelos 4.6 e posteriores ele dá 400 com ou sem thinking. Só nos modelos anteriores a regra é "sem prefill com thinking ligado". A lição de exame continua de pé: num modelo com thinking manual, quem precisa de `tool_choice` forçado desliga o thinking e usa prompt-CoT. O revisor independente é o mesmo padrão Writer/Reviewer da aula 4.28.

### Recap + references

**Três coisas para lembrar:**

1. São dois mecanismos. O prompt-CoT vive no texto do prompt (de graça, visível, plano B). O extended thinking da API é um modo de execução (custa tokens de saída, produz blocos de thinking separados, raciocina mais fundo em tarefas difíceis).
2. Adaptive thinking com níveis de effort (de `low` a `max`) é o caminho atual da API no 4.6+. O `budget_tokens` manual está deprecated, e o modo manual devolve 400 no Opus 4.8/4.7.
3. Extended thinking **NÃO** é compatível com `tool_choice` forçado nem com prefill do assistente. E **NÃO** substitui uma instância revisora independente: essa é a armadilha canônica do exame. O viés da autorrevisão pede olhos novos, não raciocínio mais fundo.

**Referências:**

- Anthropic docs, Extended thinking: `platform.claude.com/docs/en/build-with-claude/extended-thinking`
- Anthropic docs, Adaptive thinking: `platform.claude.com/docs/en/build-with-claude/adaptive-thinking`
- Anthropic docs, Claude prompting best practices — CoT: `platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices`

---

## Aula 5.34: Prefilling + Controlling Output Shape

*Fonte: fotos 17–21 (08:23–08:37). A foto 19 está tremida, mas legível.*

> *Prefill is legacy on 4.6+. Recognize it. Know what replaced it.*

**Nesta aula:**

- O que era o prefill, e por que ele é um erro 400 nos modelos Claude 4.6+
- Os três padrões clássicos de prefill que o arquiteto precisa reconhecer
- As três substituições documentadas pela Anthropic, em ordem
- `stop_sequences` como a ferramenta estreita de controle de saída que sobrou

### You inherited the codebase. The prefill pattern returns 400.

```python
# Worked on Sonnet 3.5. Returns 400 on Sonnet 4.6+.
client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=4096,
    messages=[
        {"role": "user",      "content": "Extract entities..."},
        {"role": "assistant", "content": "{"},   # prefill
    ],
)

# 400 Bad Request
# "Prefilling assistant messages is not supported
#  for this model."
```

Segundo o slide, o prefill está deprecated em todo modelo Claude 4.6+: Opus 4.6, 4.7 e 4.8, Sonnet 4.6 e Haiku 4.5. Todos os grandes frameworks de agentes (LangChain, LiveKit, CrewAI, Agno) têm issues abertas de times que esbarraram nisso em produção. As substituições não são opcionais: já são o único caminho nos modelos atuais.

> *The lecture covers what prefill did, why Anthropic moved on, and what to use instead.*

> **Nota (conferida na documentação):** o Haiku 4.5 entrou na lista por engano. A página de best practices diz: *"Starting with Claude 4.6 models and Claude Mythos Preview, prefilled responses (providing a partial assistant message for Claude to continue from) on the last assistant turn are no longer supported."* O guia de migração registra que o Haiku 4.5 aceita prefill com o thinking desligado, e que o 400 aparece no sucessor dele, o Haiku 5.5. O prefill também dá 400 em todos os modelos 5.x (Opus 5 e 5.5, Sonnet 5 e 5.5, Fable). Só o **último** turno do assistente é bloqueado: mensagens de assistente no meio da conversa, por exemplo em exemplos few-shot, continuam funcionando.

### Three prefill patterns architects need to recognize.

> *All three are deprecated. All three have documented replacements.*

1. **THE JSON BRACE TRICK.** `{"role": "assistant", "content": "{"}`. Servia para forçar o Claude a começar a resposta com uma chave aberta e pular o preâmbulo típico (*"Here is the JSON you requested:"*). Funcionava, mas produzia em silêncio JSON malformado nos casos de borda: aspas sem escape, corte em `max_tokens`, vírgulas sobrando.
2. **THE "SKIP PREAMBLE" PATTERN.** `{"role": "assistant", "content": "Sure, here's the answer: "}`. Servia para pular a introdução educada do Claude e ir direto ao conteúdo. Funcionava quando funcionava. A regra do espaço no final (não era permitido espaço em branco no fim do prefill) era a armadilha histórica.
3. **THE FORMAT ANCHOR.** `{"role": "assistant", "content": "<answer>"}`. Servia para forçar o Claude a começar a saída dentro de uma tag XML quando o resto da resposta precisava de um invólucro estruturado. Útil para o parsing posterior.

> *All three are now 400 errors on 4.6+. The replacements are stronger anyway.*

### Three replacements. Plus one narrow remaining tool.

> *Anthropic's documented order on the prompting best-practices page.*

1. **PLAIN INSTRUCTION — TRY THIS FIRST.** `"Respond directly. Return only the JSON object — no fence, no explanation."` Nas palavras da Anthropic: *"Newer models can reliably match complex schemas when told to."* Tente isso antes de mecanismos mais pesados. Muitas vezes basta.
2. **`output_config.format` — GUARANTEED SCHEMA.** `output_config={"format": {"type": "json_schema", "schema": {...}}}`. Decodificação restrita na camada da API: o decodificador fisicamente não consegue emitir texto que viole o seu schema. É a garantia de saída mais forte e substitui o truque da chave.
3. **`tool_use` WITH `tool_choice` — STRUCTURED EXTRACTION.** `tool_choice={"type": "tool", "name": "extract"}`. É o padrão do Scenario 6: defina o schema como uma tool e force o Claude a chamá-la. A próxima aula (5.35) cobre isso de ponta a ponta.

**THE NARROW REMAINING TOOL — `stop_sequences`:**

```python
stop_sequences=["</answer>", "END_OF_TRANSCRIPT"]
```

- **Right for:** cortes de transcrição, código que termina num delimitador conhecido, sinais de parada de agentes.
- **Wrong for:** garantias de formato (use `output_config.format`) ou roteamento (use `tool_use`).

> *Cliffhang — replacement 3, tool_use with tool_choice, is the next lecture.*

O diagrama abaixo não está nos slides. Ele junta os padrões de prefill às substituições desta aula e da seção de migração da página de best practices.

```mermaid
flowchart TD
    P["Prefill herdado<br/>400 no 4.6+"] --> Q{"Para que ele servia?"}
    Q -- "JSON brace:<br/>forçar JSON" --> J{"Uma instrução simples basta?"}
    J -- "Sim" --> J1["1. Plain instruction"]
    J -- "Não, precisa de garantia" --> J2["2. output_config.format"]
    Q -- "Skip preamble" --> I["Instrução no system:<br/>responda direto, sem preâmbulo"]
    Q -- "Format anchor:<br/>começar dentro de uma tag" --> X["Instrução para responder dentro da tag<br/>+ stop_sequences no fechamento"]
    Q -- "Extrair para um schema<br/>ou escolher entre ações" --> T["3. tool_use + tool_choice<br/>aula 5.35"]
```

> **Nota (conferida na documentação):** a seção *"Migrating away from prefilled responses"* da página de best practices traz as mesmas substituições. Para formato (JSON, YAML), ela aponta structured outputs, mas diz: *"Try asking the model to conform to your output structure first, as newer models can reliably match complex schemas when told to, especially if implemented with retries."* Para classificação, tools com um campo `enum` ou structured outputs. Para pular o preâmbulo: uma instrução no system prompt (*"Respond directly without preamble. Do not start with phrases like 'Here is...', 'Based on...', etc."*), saída dentro de tags XML, structured outputs ou tool calling, e, se algum preâmbulo escapar, removê-lo no pós-processamento. Sobre o `stop_sequences`: quando uma das sequências aparece, a resposta vem com `stop_reason: "stop_sequence"`, o campo `stop_sequence` diz qual delas foi, e o texto da sequência não entra na saída.

### Recap + references

**Três coisas para lembrar:**

1. O prefill está **DEPRECATED** nos modelos Claude 4.6+ e devolve 400 com *"Prefilling assistant messages is not supported for this model."* Reconheça os três padrões legados (JSON brace, skip preamble, format anchor) para substituí-los em código herdado.
2. As três substituições, na ordem documentada pela Anthropic: instrução simples primeiro (muitas vezes basta), `output_config.format` com JSON schema para conformidade garantida, e `tool_use` com `tool_choice` para extração estruturada (próxima aula).
3. `stop_sequences` continua útil em casos estreitos: cortes de transcrição, delimitadores de geração de código, sinais de parada de agentes. É a ferramenta errada para garantia de formato ou para roteamento.

**Referências:**

- Anthropic docs, Claude prompting best practices (seção *Migrating away from prefilling*): `platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices`
- Anthropic docs, Structured Outputs: `platform.claude.com/docs/en/build-with-claude/structured-outputs`

---

## Aula 5.35: Structured Output via tool_use

*Fonte: fotos 22–26 (01/12, 07:13–07:21).*

> *Maps to Task Statement 4.3. Plus output_config.format — what production looks like in 2026.*

**Nesta aula:**

- Por que "responda em JSON" é o mecanismo errado (e qual é o certo)
- `tool_use` de ponta a ponta: schema, variantes de `tool_choice`, parsing
- `output_config.format`: a alternativa que virou GA em 2025
- A regra de decisão do arquiteto, e o modo de falha que sobrevive aos dois

### You asked for JSON. You got JSON. Most of the time.

| Mechanism | Reliability | When it breaks |
|---|---|---|
| Instrução *"Respond in JSON"* | ~80% | Casos de borda: cerca de markdown, vírgula sobrando, aspas sem escape |
| Prefill com `"{"` (deprecated no 4.6+) | ~95% | Corte em `max_tokens`, escape em casos de borda |
| `tool_use` + `tool_choice` / `output_config.format` | ~100% de conformidade com o schema | Só corte e recusa. A **precisão** ainda depende do prompt. |

Produção precisa de 100%, não de 80%. Os dois mecanismos de decodificação restrita, `tool_use` e `output_config.format`, entregam isso. Os dois restringem o decodificador na camada da API, de modo que ele fisicamente não consegue emitir texto que viole o seu schema.

> *Pick the right mechanism. Don't try harder at the wrong one.*

### tool_use end-to-end — the exam-canon pattern.

> *Task Statement 4.3. The single most testable mechanism in Domain 4.*

```python
extract_metadata = {
    "name": "extract_metadata",
    "description": "Extract metadata from a contract.",
    "input_schema": {
        "type": "object",
        "additionalProperties": false,
        "properties": {
            "parties":         {"type": "array",
                                "items": {"type": "string"}},
            "effective_date":  {"type": "string"},
            "termination":     {"type": "string"},
            "indemnification": {"type": "boolean"},
        },
        "required": ["parties", "effective_date"],
    },
    "strict": true,
}

response = client.messages.create(
    model="claude-sonnet-4-6",
    tools=[extract_metadata],
    tool_choice={"type": "tool",
                 "name": "extract_metadata"},
    messages=[{"role": "user", "content": text}],
)

# Structured payload in the tool_use block:
payload = response.content[0].input
```

**`tool_choice` variants:**

| Valor | Comportamento | Quando usar |
|---|---|---|
| `"auto"` | O Claude decide: resposta em texto **OU** chamada de tool | Agentes que podem ou não extrair |
| `"any"` | O Claude **PRECISA** chamar uma das tools | Extração com vários schemas: defina vários e deixe o Claude escolher |
| `{"type": "tool", "name": "..."}` | Chamada forçada de uma única tool | **O** padrão canônico do Scenario 6. Um schema, nenhuma decisão. |

> *strict: true + forced tool_choice = guaranteed schema-conformant output.*

O diagrama abaixo não está nos slides. Ele escolhe a variante de `tool_choice` pela pergunta que a tabela responde.

```mermaid
flowchart TD
    A{"O Claude pode responder<br/>em texto em vez de extrair?"} -- "Sim" --> AU["tool_choice auto<br/>agente que pode ou não extrair"]
    A -- "Não" --> B{"Quantos schemas?"}
    B -- "Vários: o Claude escolhe" --> AN["tool_choice any"]
    B -- "Um só, sem decisão" --> TO["tool_choice tool + name<br/>padrão canônico do Scenario 6"]
```

> **Nota (conferida na documentação):**
>
> - **Nos modelos mais novos, o `tool_choice` forçado dá 400.** Claude Opus 5.5, Sonnet 5.5, Fable 5.1/5.2 e Mythos 5.1/5.2 recusam `{"type": "any"}` e `{"type": "tool", ...}` em qualquer requisição, inclusive em batches e no `count_tokens`. Neles, o padrão do slide vira `tool_choice={"type": "auto"}` + `strict: true` na tool + uma instrução no prompt para chamar a tool, conferindo se veio um bloco `tool_use` (o `auto` não garante a chamada). A outra saída é `output_config.format`. A POC da demo usa `claude-sonnet-4-6`, em que o `tool_choice` forçado funciona.
> - **O `strict: true` fica na tool**, ao lado de `name`, `description` e `input_schema`, e não no `tool_choice`.
> - **O código dos slides desta aula não roda como está:** falta `max_tokens`, que é obrigatório no `messages.create()`, e `false`/`true` em Python são `False`/`True`.
> - **As porcentagens (~80%, ~95%) são estimativas do curso.** A documentação não publica esses números.

### output_config.format — and when to pick which.

> *GA since November 2025. Not in the v0.1 exam — but it's what production uses now.*

```python
response = client.messages.create(
    model="claude-sonnet-4-6",
    output_config={
        "format": {
            "type": "json_schema",
            "schema": {
                "type": "object",
                "additionalProperties": false,
                "properties": {...},
                "required": [...],
            },
        },
    },
    messages=[{"role":"user","content":"..."}],
)
# Validated JSON in content[0].text:
payload = json.loads(response.content[0].text)
# SDK shortcut: response.parsed_output
```

| PICK `output_config.format` WHEN | PICK `tool_use` WHEN |
|---|---|
| Extração pura de dados: sem efeitos colaterais, sem roteamento | Extrair **E** despachar para uma de N ações |
| Um schema, nenhuma decisão | Vários schemas: o Claude escolhe a tool certa |
| A superfície de API mais limpa para uma chamada única | Precisa de raciocínio: o thinking força `tool_choice` `auto` |
| | Resposta do exame: o TS 4.3 cita `tool_use` explicitamente |

**THE FAILURE MODE THAT SURVIVES BOTH MECHANISMS.** A decodificação restrita garante a aderência ao **FORMATO**, não a **PRECISÃO**. Nas palavras atribuídas à Anthropic: *"Anthropic guarantees the format will adhere; not that any output will be 100% accurate."* Há dois jeitos de uma saída dentro do schema ainda estar errada:

1. **Corte** quando `stop_reason: "max_tokens"` chega no meio do objeto: válido até aquele token, lixo depois.
2. **Lixo sintaticamente perfeito:** a forma certa com valores errados, quando o prompt é fraco.

O loop de retry da aula 5.36 pega os dois. A decodificação restrita é necessária, mas não suficiente.

*Sources: structured-outputs docs; tool-use overview; HN 45930598 (production reality).*

O diagrama abaixo não está nos slides. Ele resume a regra de decisão.

```mermaid
flowchart TD
    Q{"O que a chamada precisa fazer?"}
    Q -- "Só extrair dados:<br/>um schema, sem efeitos" --> F["output_config.format"]
    Q -- "Extrair E despachar para uma de N ações,<br/>ou escolher entre schemas" --> T["tool_use"]
    Q -- "Questão de exame (TS 4.3)" --> T
    F --> V["Validação semântica em código<br/>aula 5.36"]
    T --> V
```

> **Nota (conferida na documentação):**
>
> - **`output_format` virou `output_config.format`.** Structured outputs saiu em beta com o header `structured-outputs-2025-11-13` e o parâmetro `output_format`. Hoje o parâmetro canônico é `output_config.format`, sem header beta. O `output_format` está *deprecated*: só funciona com aquele header, e sem ele devolve 400. No SDK Python 1.x, um dicionário passado como `output_format=` levanta `TypeError`, mas um modelo Pydantic passado ao `parse()` continua funcionando.
> - **`response.parsed_output` vem do `client.messages.parse()`,** não do `messages.create()`. Com o `create()`, você faz o `json.loads` do texto, como no slide.
> - **A frase entre aspas não está na página atual, mas a ideia está.** Na seção *"Invalid outputs"*, a página diz que structured outputs garantem o schema *"in most cases"* e lista as exceções: recusa (`stop_reason: "refusal"`, status 200 e tokens cobrados) e corte por `max_tokens`. Ela acrescenta uma terceira, que o slide não cita: a caixa (maiúsculas e minúsculas) de valores `enum` e `const` não é garantida, então compare enums sem diferenciar caixa.
> - **"Thinking forces `tool_choice` auto"** vale para o thinking manual (veja a nota da aula 5.33). A gramática se aplica só à saída direta do Claude, não aos blocos de thinking, e structured outputs funcionam com thinking, batches, streaming e token counting. São incompatíveis com citations (400) e com prefill.

### Recap + references

**Três coisas para lembrar:**

1. `tool_use` com `tool_choice` forçado é o padrão de extração do Scenario 6 e a resposta do Task Statement 4.3. `strict: true` + `tool_choice` `{type tool, name X}` = saída garantidamente conforme ao schema.
2. Variantes de `tool_choice`: `auto` (o Claude decide), `any` (precisa chamar ALGUMA tool: padrão multi-schema) e `{type tool, name}` (extração forçada com uma tool). O extended thinking obriga você a usar `auto`.
3. `output_config.format` é a alternativa GA desde novembro de 2025 para extração pura, sem efeitos colaterais. API mais limpa, mesmas garantias. Não está no exame v0.1, mas é o que a produção usa hoje.

**Referências:**

- Anthropic docs, Tool use overview: `platform.claude.com/docs/en/agents-and-tools/tool-use/overview`
- Anthropic docs, Strict tool use: `platform.claude.com/docs/en/agents-and-tools/tool-use/strict-tool-use`
- Anthropic docs, Structured Outputs: `platform.claude.com/docs/en/build-with-claude/structured-outputs`

---

## Aula 5.36: JSON Schemas + Validation-Retry Loops

*Fonte: fotos 27–31 (07:22–07:31).*

> *Maps to Task Statement 4.4. Constrained decoding handles syntax — this lecture handles semantics.*

**Nesta aula:**

- O subconjunto de JSON Schema do modo strict: o que entra e o que fica de fora
- Padrões de design de schema: obrigatório x opcional x nullable, enums
- O padrão de validação com retry e feedback do erro (só para erros semânticos)
- Quando os retries NÃO ajudam, e o que fazer no lugar

### Strict mode killed the syntactic retry. Semantic retries are still real.

| Syntactic errors | Semantic errors |
|---|---|
| Eram um problema real antes de novembro de 2025. | Sobrevivem à imposição da gramática. Precisam de tratamento. |
| Cerca de markdown em volta do JSON | Campo `"total"` = 150, mas `sum(line_items)` = 145 |
| Vírgula sobrando | Data no campo errado |
| Aspas sem escape dentro de uma string | Valor de enum que não bate com o documento de origem |
| Objeto cortado, sem a chave de fechamento | Informação que não estava na origem |
| **Fix:** `tool_use` com `strict: true`, ou `output_config.format` com JSON Schema. A decodificação restrita resolve todos esses. Anthropic: *"No retries needed for schema violations."* | **Fix:** loop de validação com retry e feedback do erro, o padrão que esta aula cobre. |

> *If your retry loop is catching invalid JSON, your schema needs strict mode — not more retries.*

O diagrama abaixo não está nos slides. Ele separa os dois tipos de erro.

```mermaid
flowchart LR
    E["Saída com problema"] --> Q{"JSON inválido ou<br/>fora do schema?"}
    Q -- "Sim: erro sintático" --> S["strict: true ou output_config.format<br/>não mais retries"]
    Q -- "Não: valores errados" --> R["Erro semântico:<br/>retry com feedback do erro"]
```

### Schema design — the strict subset + four patterns.

> *additionalProperties: false is required. SDK adds it automatically.*

```json
{
  "type": "object",
  "additionalProperties": false,
  "properties": {
    "category": {
      "type": "string",
      "enum": ["refund", "billing",
        "technical", "other", "unclear"]
    },
    "category_detail": {
      "type": ["string", "null"]
    },
    "calculated_total": {"type": "number"},
    "stated_total":     {"type": "number"},
    "line_items": {"type": "array", ...}
  },
  "required": ["category"]
}
```

- **"OTHER" + DETAIL.** Sempre inclua `"other"` nos enums para os casos que a lista não cobre, e acrescente uma string de detalhe nullable para o Claude descrever o que viu.
- **"UNCLEAR" FOR LOW CONFIDENCE.** Melhor um `"unclear"` honesto que uma categoria errada. Inclua-o como valor do enum quando o chute com pouca confiança for um modo de falha real.
- **NULLABLE FOR OPTIONAL DATA.** Use `["string", "null"]` para campos que podem de fato não estar na origem. Tornar o campo obrigatório empurra o Claude a inventar.
- **SELF-CORRECTION FIELDS.** Extraia `calculated_total` **E** `stated_total` separadamente. O seu código de validação compara os dois e pega a divergência semântica.

**NOT IN THE STRICT SUBSET:** `oneOf` • schemas recursivos • restrições numéricas (`minimum`/`maximum`) • tamanho (`minLength`/`maxLength`) • a maioria dos formatos de string • padrões regex (limitado). O SDK remove as palavras-chave não suportadas, acrescenta-as à descrição do campo e valida no cliente. Planeje em torno do subconjunto, não brigue com ele.

> **Nota (conferida na documentação):** a lista oficial é um pouco diferente.
>
> - **Não suportado:** schemas recursivos, `oneOf` (*"use `anyOf` instead"*), `not`, restrições numéricas (`minimum`, `maximum`, `multipleOf`), restrições de tamanho de string (`minLength`, `maxLength`), restrições de array além de `minItems` 0 ou 1, `$ref` externo e `additionalProperties` diferente de `false`.
> - **Suportado:** `enum`, `const`, `anyOf`, `allOf`, `$ref`/`$defs` internos e os formatos de string `date-time`, `time`, `date`, `duration`, `email`, `hostname`, `uri`, `ipv4`, `ipv6` e `uuid`. Ou seja, os formatos mais comuns **estão** no subconjunto.
> - **Regex:** padrões simples funcionam. Ficam de fora backreferences, lookahead/lookbehind, `\b`/`\B` e quantificadores `{n,m}` com faixas grandes.
> - **SDK:** os helpers removem as restrições não suportadas, acrescentam cada uma à `description` do campo e, se o helper valida a resposta, conferem tudo no cliente. Um helper que não valida, como o `jsonSchemaOutputFormat()` do TypeScript, não pega essas violações.
> - **Limites de complexidade**, somados entre todos os schemas strict da requisição: 20 tools com `strict`, 24 parâmetros opcionais e 16 parâmetros com union type (`anyOf` ou arrays de tipo como `["string", "null"]`). O padrão "nullable para dados opcionais" conta para esse último limite. Acima dos limites internos, a API devolve 400 *"Schema is too complex for compilation."*

### The retry loop — and when retries won't help.

> *Retry-with-error-feedback is for semantic errors only. Specificity decides convergence.*

```python
def extract_with_retry(document, max_retries=3):
    messages = [{"role":"user","content":document}]
    for attempt in range(max_retries):
        response = client.messages.create(
            model="claude-sonnet-4-6",
            tools=[extract_tool],
            tool_choice={"type":"tool",
                         "name":"extract"},
            messages=messages)
        payload = response.content[0].input
        errors = validate(payload, document)
        if not errors:
            return payload              # success
        if not is_recoverable(errors):
            raise Unrecoverable(errors)
        # append the SPECIFIC error as a turn
        messages.append(assistant_turn)
        messages.append({"role":"user",
            "content":f"Re-check: {errors}. "
                f"Specifically: {errors[0].detail}"})
    raise MaxRetriesExceeded()          # give up
```

| WHEN TO RETRY | WHEN NOT TO RETRY |
|---|---|
| ✓ Valores calculados não batem | ✗ Informação que não está na origem (não dá para inventar) |
| ✓ Campo no lugar errado | ✗ Corte (aumente o `max_tokens`) |
| ✓ Valor de enum não bate com a origem | ✗ `stop_reason` de recusa (novo prompt) |
| ✓ Erros de "um a mais" ou de unidade | |

**SPECIFICITY DECIDES CONVERGENCE:**

- **Vague:** *"Validation failed."* → o Claude tenta de novo com o mesmo erro.
- **Specific:** *"Field total=150 but sum(line_items)=145. Re-check totals."* → corrigido no primeiro retry.

Diga o campo, o valor errado e a restrição. Se mais de 5% das extrações precisam de retry, conserte o schema ou o prompt, não a quantidade de retries.

*Sources: paullarionov TS 4.4; Anthropic structured-outputs docs; production practitioner reports.*

O diagrama abaixo não está nos slides. Ele junta o código e as duas tabelas num fluxo só.

```mermaid
flowchart TD
    A["Documento"] --> B["Chamada com schema strict"]
    B --> C{"stop_reason"}
    C -- "max_tokens" --> MT["Sem retry com feedback:<br/>aumente max_tokens"]
    C -- "refusal" --> RF["Sem retry com feedback:<br/>novo prompt"]
    C -- "tool_use / end_turn" --> D["validate(payload, documento)"]
    D --> E{"Erros?"}
    E -- "Nenhum" --> OK["Devolve o payload"]
    E -- "Algum irrecuperável:<br/>dado ausente na origem" --> X["Unrecoverable:<br/>revisão humana"]
    E -- "Todos recuperáveis" --> G{"Ainda há tentativas?<br/>máximo 3"}
    G -- "Sim" --> H["Devolve o erro ESPECÍFICO:<br/>campo, valor, restrição"]
    H --> B
    G -- "Não" --> M["MaxRetriesExceeded:<br/>revisão humana"]
```

> **Nota:** o código do slide não roda como está. Depois de um turno do assistente com um bloco `tool_use`, a mensagem `user` seguinte precisa trazer um `tool_result` com o mesmo `tool_use_id`. Uma mensagem só de texto, como a do slide, faz a API devolver 400. A demo (aula 5.38) e o `extract.py` da POC fazem do jeito certo: devolvem o erro dentro de um `tool_result` com `is_error: true`, o mesmo sinal de erro estruturado da aula 3.19. Além disso, `assistant_turn` não está definido (seria `{"role": "assistant", "content": response.content}`) e falta `max_tokens`. A frase *"No retries needed for schema violations"* está na página de structured outputs. O padrão de retry com feedback, como o próprio slide de referências avisa, vem do guia de estudo da comunidade, não da documentação: a página de best practices só diz que os modelos novos seguem schemas complexos *"especially if implemented with retries"*.

### Recap + references

**Três coisas para lembrar:**

1. O modo strict matou os retries sintáticos. O subconjunto strict aceita tipos básicos, enums e campos obrigatórios, opcionais e nullable. Fora dele: `oneOf`, schemas recursivos, restrições numéricas e regex. Planeje em torno disso.
2. Quatro padrões documentados de design de schema: `"other"` + detalhe para extensibilidade, `"unclear"` para pouca confiança, nullable para dados opcionais e campos calculado **E** declarado para a autocorreção semântica.
3. Validação com retry e feedback do erro é um padrão **SEMÂNTICO**. Mensagens de erro específicas num turno do usuário, sem nunca modificar o system prompt. Não faça retry quando a informação não está na origem. Limite a 3 retries; se precisar de mais, conserte o schema.

**Referências:**

- Anthropic docs, Structured Outputs (subconjunto do schema + saídas inválidas): `platform.claude.com/docs/en/build-with-claude/structured-outputs`
- Anthropic docs, Strict tool use: `platform.claude.com/docs/en/agents-and-tools/tool-use/strict-tool-use`
- *Companion study guide:* paullarionov CCA-F guide — Task Statement 4.4, `github.com/paullarionov/claude-certified-architect`. *(The retry-with-feedback pattern lives here, not in Anthropic's canonical docs.)*

---

## Aula 5.37: The Message Batches API

*Fonte: fotos 32–36 (07:32–07:39).*

> *Maps to Task Statement 4.5. 50% off — for the workloads that can wait.*

**Nesta aula:**

- A decisão do arquiteto: rotear pela tolerância à latência, não pelo custo
- A mecânica da Batches API: criar, consultar, recuperar e correlacionar por `custom_id`
- Três realidades de produção que a documentação não destaca o suficiente
- O padrão de retry em escala de batch, e por que ele não é "refazer o batch"

### 50% off Claude inference — but not every workload.

| Batch it | Keep it synchronous |
|---|---|
| **Trabalho que não bloqueia e tolera latência.** | **Trabalho que bloqueia e é sensível à latência.** |
| Extração noturna sobre um acervo de documentos | Code review antes do merge (o PR fica bloqueado até terminar) |
| Auditorias semanais de compliance | Chat ou extração interativa |
| Backfill de dados históricos | Checagens de CI/CD que liberam um deploy |
| Classificação ou rotulagem em massa | Qualquer coisa no caminho de uma requisição do usuário |
| Suítes de eval que rodam por agendamento | |
| O trabalho pode esperar. 50% de economia nos tokens de entrada **E** de saída vale algumas horas. | 50% de desconto não ajuda se o usuário fecha a aba. A maioria dos batches termina em menos de 1 hora, mas o SLA é *"up to 24 hours"*, e em picos de demanda os batches podem expirar. |

> *Route by latency tolerance, not by cost alone. That's the exam-canonical answer.*

O diagrama abaixo não está nos slides. Ele transforma a tabela na pergunta que decide.

```mermaid
flowchart TD
    W["Carga de trabalho"] --> Q{"Alguém ou algo está<br/>esperando a resposta?"}
    Q -- "Sim: PR bloqueado, chat,<br/>gate de deploy, request do usuário" --> S["Síncrono<br/>Messages API, preço cheio"]
    Q -- "Não: extração noturna, auditoria,<br/>backfill, rotulagem, eval agendado" --> B["Message Batches API<br/>50% de desconto, até 24 h"]
```

### Create, poll, retrieve — and correlate by custom_id.

> *Results are NOT in submission order. Always map by custom_id.*

```python
# 1. CREATE
batch = client.messages.batches.create(
    requests=[
        {
            "custom_id": f"doc-{i}",
            "params": {
                "model": "claude-sonnet-4-6",
                "max_tokens": 4096,
                "tools": [extract_tool],
                "tool_choice": {"type": "tool"},
                "messages": [{"role": "user",
                              "content": doc}],
            },
        }
        for i, doc in enumerate(documents)
    ]
)
# 2. POLL until ended
while batch.processing_status != "ended":
    time.sleep(30)
    batch = client.messages.batches \
        .retrieve(batch.id)
# 3. RETRIEVE (JSONL stream, unordered)
results_by_id = {}
for r in client.messages.batches \
        .results(batch.id):
    results_by_id[r.custom_id] = r  # MAP
```

- **SIZE LIMITS:** 100.000 requests **OU** 256 MB por batch, o que vier primeiro. Trabalhos maiores se dividem em vários batches.
- **RESULT TYPES:** `succeeded | errored | canceled | expired`. `errored` e `expired` **NÃO** são cobrados. Erros numa request não derrubam o batch.
- **SUPPORTED:** `tool_use`, `output_config.format`, multi-turno, extended thinking, prompt caching e a maioria dos betas. **NOT:** streaming, fast mode, threads.

> *results_by_id[result.custom_id] = result. The most-cited Batches bug is indexing into an array.*

O diagrama abaixo não está nos slides. Ele mostra o ciclo de vida do batch.

```mermaid
sequenceDiagram
    participant C as Seu código
    participant B as Message Batches API
    C->>B: batches.create(requests com custom_id)
    B-->>C: batch.id (processing_status = in_progress)
    loop a cada 30 s, porque não há webhook
        C->>B: batches.retrieve(batch.id)
        B-->>C: processing_status e request_counts
    end
    C->>B: batches.results(batch.id)
    B-->>C: JSONL em qualquer ordem
    C->>C: results_by_id[r.custom_id] = r
    C->>C: copia para armazenamento durável (retenção de 29 dias)
```

### Three production realities — and retries at batch scale.

> *Batches buys 50% cost. Not throughput, not operability.*

1. **NO WEBHOOKS — YOU MUST POLL.** A Anthropic não dispara um callback quando o batch termina. Consulte o endpoint de retrieve até `processing_status == "ended"`. Os times constroem um daemon de polling ou usam Temporal/Airflow. Polling a cada 30 s é comum em produção.
2. **QUEUE LIMIT IS PER-REQUEST, NOT PER-BATCH.** O Tier 1 permite 100.000 requests de batch em andamento somando **TODOS** os seus batches. Envie 50 mil e depois mais 50 mil, e o segundo envio fica na fila. Em escala, divida em blocos de 2 mil a 5 mil e espace os envios.
3. **24-HOUR EXPIRY DURING PEAK DEMAND.** O SLA de 24 h é um teto, não uma garantia. Sob alta demanda, batches mais longos expiram. Requests expiradas não são cobradas, mas se perdem. Copie os resultados para um armazenamento durável assim que o batch termina (a retenção de 29 dias é o único colchão).

**THE RETRY PATTERN AT BATCH SCALE.** A validação com retry da aula 5.36 continua valendo, mas a unidade do retry muda. Você não "refaz o batch". Você monta um **NOVO** batch com o subconjunto de `custom_id` que falhou.

```python
failed_ids = [r.custom_id for r in
              results if needs_retry(r)]
retry_batch = client.messages \
    .batches.create(requests=[
        rebuild_with_feedback(orig[id])
        for id in failed_ids])
```

Isso mantém os 50% de desconto nos retries **E** paraleliza o trabalho. Um `invalid_request_error` precisa de correção no corpo da request antes de reenviar. Erros de servidor e `expired` são reenviados como estão.

*Sources: Anthropic batch-processing docs; rate-limits docs; jangwook.net production guide.*

O diagrama abaixo não está nos slides. Ele mostra o que fazer com cada resultado antes de montar o batch de retry.

```mermaid
flowchart TD
    R["Resultados mapeados por custom_id"] --> Q{"Tipo do resultado"}
    Q -- "succeeded e validação ok" --> OK["Pronto"]
    Q -- "succeeded, mas a<br/>validação semântica falhou" --> FB["Reconstrói a request<br/>com o feedback do erro"]
    Q -- "errored:<br/>invalid_request_error" --> FIX["Corrige o corpo da request"]
    Q -- "errored: erro de servidor,<br/>ou expired" --> AS["Reenvia como está"]
    FB --> NB["NOVO batch só com os<br/>custom_id que falharam"]
    FIX --> NB
    AS --> NB
```

> **Nota (conferida na documentação):**
>
> - **Limites e prazos confirmados:** 100.000 requests ou 256 MB por batch, a maioria termina em menos de 1 hora, o batch expira se não terminar em 24 horas e os resultados ficam disponíveis por 29 dias. A documentação confirma o risco em pico de demanda: *"processing might be slowed down based on current demand and your request volume. In that case, you might see more requests expiring after 24 hours."*
> - **Cobrança:** além de `errored` e `expired`, os resultados `canceled` também não são cobrados.
> - **Fora do batch:** `stream: true`, `speed` (fast mode), `fallbacks` e `max_tokens: 0` devolvem erro de validação, e message threads não se combinam com batches. Como um batch pode levar mais de 5 minutos, a documentação sugere o cache de 1 hora para contexto compartilhado entre as requests.
> - **Fila:** os tiers hoje se chamam Start, Build e Scale, e comportam 200.000, 300.000 e 500.000 requests de batch na fila de processamento, com no máximo 100.000 por batch em todos. O "Tier 1 = 100.000" do slide está desatualizado, mas o ponto continua: *"You can create a Message Batch containing thousands of batch requests, each of which counts toward this limit."* A Batches API não tem *ramp limits*.
> - **No código do slide de create,** `"tool_choice": {"type": "tool"}` está sem o `name`, que é obrigatório nesse tipo. O `batch_extract.py` da POC passa o nome. E, como na aula 5.35, os modelos que recusam `tool_choice` forçado também o recusam dentro de batches.

### Recap + references

**Três coisas para lembrar:**

1. Roteie pela tolerância à latência, não só pelo custo. Mande para batch o que não bloqueia (extração noturna, auditorias, backfills). Mantenha síncrono o que é sensível à latência. *"Move everything to Batches to save 50%"* é a resposta errada canônica do exame.
2. Os resultados **NÃO** vêm em ordem. Correlacione sempre por `custom_id`. O bug de Batches mais citado é indexar num array. Mapeie por `custom_id`, sempre.
3. Três realidades de produção: não há webhooks (você consulta), o limite da fila é por request e não por batch, e a expiração de 24 h é um teto, não uma garantia. O retry em escala é "novo batch com o subconjunto de `custom_id` que falhou", não "refazer o batch".

**Referências:**

- Anthropic docs, Batch processing: `docs.claude.com/en/docs/build-with-claude/batch-processing`
- Anthropic docs, Rate limits (Message Batches API): `docs.claude.com/en/api/rate-limits`
- *Worth reading if you ship Batches at scale:* Message Batches API production guide, `jangwook.net`. *Covers the unordered-results bug, polling patterns, and queue-limit handling.*

---

## Aula 5.38: Demo: Build a Structured Extractor (Scenario 6)

*Fonte: fotos 37–40 (07:40–07:58). O código da demo está em [`poc1.extractor/`](poc1.extractor/), e a análise dele (schema, validadores, loop de retry, batch e o caso do `contract_004`) está no [README da POC](poc1.extractor/README.pt-BR.md).*

> *Section 5 capstone. Watch tool_use + retry + batches operate on real contracts.*

**What you'll see:**

- Um extrator de verdade: `tool_use` com `strict`, `tool_choice` forçado, loop de retry e batch
- Demo síncrona num contrato limpo: os itens de pagamento são extraídos e o schema valida
- Demo síncrona num contrato com divergência semântica: o retry dispara e falha de forma controlada
- Demo em batch com os cinco contratos: 50% de desconto e correlação por `custom_id`

### Three lectures, one extractor.

> *Each lecture from this section contributes one architectural building block.*

| # | Aula | Bloco | Código |
|---|---|---|---|
| 1 | 5.35 | **`tool_use` + `strict` + `tool_choice` forçado.** O schema é a tool. `strict: true` restringe a saída pela gramática, de modo que ela fisicamente não consegue violar o JSON Schema. O `tool_choice` força o Claude a chamar a tool de extração: não há resposta em texto possível. | `build_tool()` em `extract.py` |
| 2 | 5.36 | **Validação com retry e feedback do erro.** A decodificação restrita cuida da sintaxe. O validador semântico cuida de coisas como *"stated_total doesn't match sum of line_items"*. Na falha, o próximo turno do usuário é um bloco `tool_result` com `is_error=True` e a mensagem de erro específica, e o Claude tenta de novo. | função `extract()` + `validators.py` |
| 3 | 5.37 | **Message Batches API.** Processamento em massa com 50% de desconto. Cada request tem um `custom_id`. Os resultados vêm fora de ordem: mapeie por `custom_id`, nunca indexe num array. | `batch_extract.py` |

> *What you're about to see is these three building blocks operating on real documents.*

O diagrama abaixo não está nos slides. Ele liga os três blocos aos arquivos da POC.

```mermaid
flowchart LR
    C["contracts/*.txt"] --> T["build_tool()<br/>schema Pydantic como tool<br/>strict + tool_choice forçado<br/>aula 5.35"]
    T --> X["extract()<br/>uma chamada por contrato"]
    X --> V["validators.py<br/>regras semânticas<br/>aula 5.36"]
    V -- "erro recuperável" --> TR["tool_result is_error=True<br/>com o erro específico"]
    TR --> X
    V -- "3 tentativas sem convergir" --> H["Revisão humana"]
    V -- "sem erros" --> OK["JSON da extração"]
    T --> BX["batch_extract.py<br/>custom_id = nome do arquivo<br/>aula 5.37"]
```

### Batch mechanics — what to watch for.

1. **EACH REQUEST NEEDS A `custom_id`.** A demo usa o nome do arquivo sem extensão (`contract_001`, `contract_002`, ...). O `custom_id` é o **SEU** identificador para ligar o resultado de volta à entrada. Campo obrigatório.
2. **POLL UNTIL `processing_status == "ended"`.** Não há webhooks. A demo consulta a cada 30 segundos. A maioria dos batches termina em menos de uma hora. A execução de hoje, com 5 contratos pequenos, levou uns 10 minutos (a gravação foi pausada durante a espera).
3. **RESULTS ARE UNORDERED — MAP, NEVER INDEX.** O bug de Batches mais citado. A demo mapeia por `custom_id` toda vez: `results_by_id[result.custom_id] = result`.

> *All three rules covered in lecture 5.37. Now watch them operate live.*

### Recap + references

**Três coisas para levar:**

1. O formato de código do Scenario 6: o schema Pydantic vira a tool com `strict: true`, o `tool_choice` é forçado, e a validação com retry usa `tool_result` + `is_error=True`. É assim que a extração de produção se parece em 2026.
2. O loop de retry pega erros semânticos. Quando a origem é inconsistente, como a divergência de $10 mil do `contract_004` (as fases somam $205.000 e o total declarado é $215.000), os retries não convergem. Três tentativas e depois revisão humana. Essa é a resposta arquitetural, não "tente mais".
3. Batches dão 50% de desconto na extração em massa. Mapeie por `custom_id`, nunca indexe. Não há webhooks: você consulta. As três regras da aula 5.37 aparecem na saída da demo.

**Referências:**

- Anthropic docs, Tool use overview: `platform.claude.com/docs/en/agents-and-tools/tool-use/overview`
- Anthropic docs, Structured Outputs (the modern alternative): `platform.claude.com/docs/en/build-with-claude/structured-outputs`
- Anthropic docs, Batch processing: `docs.claude.com/en/docs/build-with-claude/batch-processing`
- *Clone and replay:* `github.com/command0r/CCA-F`, pasta `S05/L08-Structured-Extractor-Scenario-6/`. *Five sample contracts, three Python scripts, replay every beat from this lecture on your own machine.*

> **Nota:** a POC usa `MODEL = "claude-sonnet-4-6"` nos dois scripts, e nesse modelo o `tool_choice` forçado funciona. Trocar para `claude-opus-5-5` ou `claude-sonnet-5-5` faz a chamada devolver 400 (veja a nota da aula 5.35). O README da POC descreve como adaptar o código e discute os dois desfechos possíveis do `contract_004`: o modelo manter a extração fiel (correto, vai para revisão humana) ou "conciliar" os números para passar na validação.

---

## Mapa do exam guide

Referências ao CCA-F Exam Guide e às aulas das seções anteriores:

| Referência | Tema | Aula(s) |
|---|---|---|
| Domain 4 (20% do exame) | Prompt Engineering & Structured Output | Seção 5 inteira |
| Task Statement 4.2 | Few-shot: relevante, diverso, estruturado; 2–4 exemplos no exame | 5.32 |
| Task Statement 4.3 | Saída estruturada via `tool_use` + `tool_choice` forçado + `strict: true` | 5.35, 5.38 |
| Task Statement 4.4 | JSON Schema strict, padrões de schema e validação com retry (só erros semânticos) | 5.36, 5.38 |
| Task Statement 4.5 | Message Batches: rotear pela latência, `custom_id`, retry com novo batch | 5.37, 5.38 |
| Task Statement 4.6 (padrão) | A "resposta sedutora": extended thinking no lugar de um revisor independente | 5.33 |
| Task Statement 5.2 | Critérios de escalonamento com few-shot moram no system prompt | 5.31 |
| Scenario 6 | Extrator estruturado: schema como tool, retry, batch | 5.34, 5.35, 5.38 |
| Exam guide v0.1 | `output_config.format` não cai no v0.1, mas é o que a produção usa | 5.35 |
| Root Cause Bias | *"Claude won't generalize"* → exemplos mais diversos, não mais exemplos | 5.32 |
| Root Cause Bias | *"Low quality on hard reasoning"* → revisor independente, não mais thinking | 5.33 |
| Root Cause Bias | Retry pegando JSON inválido → modo strict, não mais retries; mais de 5% de retries → conserte o schema ou o prompt | 5.36 |
| Resposta errada canônica | *"Move everything to Batches to save 50%"* | 5.37 |
| Seção 4: lecture 4.28 | Writer/Reviewer em contextos separados. Reaparece como a segunda instância revisora | 5.33 |
| Seção 4: lecture 4.29 | `--json-schema` e `structured_output` no Claude Code em CI, a mesma ideia de saída validada contra um schema | 5.35 |
| Seção 3: lecture 3.18 | `tool_choice` forçado por um classificador na frente do agente é anti-padrão. Aqui o `tool_choice` forçado é canônico porque há uma tool só e o objetivo é o formato, não o roteamento | 5.35 |
| Seção 3: lecture 3.19 | Erros estruturados com a flag de erro. Reaparece no `tool_result` com `is_error=True` do retry | 5.36, 5.38 |
| Seção 3: lecture 3.17 | A descrição como instrução para o modelo. Na POC, as `description` dos campos do schema viajam no `input_schema` e o Claude as lê | 5.38 |

---
