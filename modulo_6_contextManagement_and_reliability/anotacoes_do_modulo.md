# Anthropic Architect Foundations (CCA-F): anotações de aula, Seção 6

> Títulos de slides, código e citações estão em inglês, como aparecem no curso e no exame. As explicações estão em português.

*Fontes: as 30 fotos de `fotos/`, postas em ordem pelo `DateTimeOriginal` do EXIF (02/12/2026, das 07:06 às 08:18). A ordem bate com os nomes dos arquivos. Entre a foto 17 (07:37) e a foto 18 (07:49) há 12 minutos sem fotos, dentro da aula 6.42. As fotos 27 a 30 são da demo, e a execução dela no terminal não foi fotografada. Os "✓" vermelhos desenhados sobre os slides de recap não foram transcritos.*

*As afirmações técnicas dos slides foram conferidas em 02/12/2026 em quatro fontes. Na documentação da Claude API (`platform.claude.com/docs`), as páginas de prompting best practices, context windows, token counting, prompt caching, pricing, errors, rate limits, service tiers e choosing a model. Na documentação do Claude Code (`code.claude.com/docs`), as páginas de context window, costs e CLI reference. Também foram conferidos o SDK `anthropic` 2.12.0 instalado no `.venv` do repositório e o issue do GitHub citado na aula 6.41. Onde o slide diverge, há uma **Nota** logo depois.*

---

## Visão geral: Section 6, Context Management & Reliability

> *Section 6 — Domain 5. 15% of the CCA-F exam — six lectures.*

| # | Aula | Tema | Fonte |
|---|---|---|---|
| 1 | 6.39 | Context windows + the lost-in-the-middle problem *(this lecture)* | fotos 1–6 |
| 2 | 6.40 | Prompt caching — mechanics and economics | fotos 7–11 |
| 3 | 6.41 | Multi-turn state + conversation compaction | fotos 12–16 |
| 4 | 6.42 | Reliability patterns — timeouts, backoff, degradation | fotos 17–21 |
| 5 | 6.43 | Token economics at production scale | fotos 22–26 |
| 6 | 6.44 | Demo — optimize a multi-turn agent for cost and context | fotos 27–30 |

*Os slides citam "lecture 6.39" (na aula 6.41), "lecture 6.40" (na aula 6.42 e, como "L6.40", na demo) e "L6.43" (na demo). Os números 6.41, 6.42 e 6.44 foram inferidos pela sequência, que continua a da Seção 5 (a demo da Seção 5 é a 5.38). O repositório da demo usa o caminho `S06/L06-...`, que confirma a demo como a sexta aula da seção.*

O diagrama abaixo não está nos slides. Ele mostra como as seis aulas se encadeiam:

```mermaid
flowchart LR
    A["6.39 Janela de contexto<br/>tamanho não é atenção"] --> B["6.40 Prompt caching<br/>mecânica e conta"]
    A --> C["6.41 Vários turnos<br/>thinking preservado, /compact, spec file"]
    B --> E["6.43 Economia de tokens<br/>ordem da auditoria, modelo por último"]
    C --> E
    D["6.42 Confiabilidade<br/>retry do SDK, 529 x 429, fallback"] --> E
    B -. "cache libera folga de ITPM" .-> D
    E --> F["6.44 Demo<br/>0% → 99,8% de acerto,<br/>44,6% mais barato"]
```

> *First — the foundation. How big is the window, and why does bigger not always help?*

---

## Aula 6.39: Context Windows + the Lost-in-the-Middle Problem

*Fonte: fotos 1–6 (07:06–07:15). Como na Seção 5, a primeira aula não tem slide de "In this lecture": ela abre na visão geral da seção (foto 1), que marca o primeiro item como "(this lecture)".*

### Anthropic's documentation: queries at the end improve quality by 30%.

> *"Queries at the end can improve response quality by up to 30% in tests, especially with complex, multi-document inputs."*
> — docs.claude.com, Long context prompting

Segundo o slide, os 30% não vêm de material de marketing: são uma medição da própria Anthropic em benchmarks documentados. O número existe por causa de uma propriedade real da atenção do transformer em contextos longos: o conteúdo do **meio** recebe atenção menos confiável que o conteúdo do **início** ou do **fim**.

A Anthropic chama isso de **"context rot"**. A comunidade conhece como **"lost in the middle"**. Os dois nomes descrevem a mesma verdade arquitetural: a atenção não é uniforme ao longo da janela de contexto.

> *The Root Cause Bias trap: 'Claude won't focus on the right content' → wrong fix is bigger window; right fix is restructure placement.*

> **Nota (conferida na documentação):** a frase está na página de prompting best practices, seção "Long context prompting": *"Queries at the end can improve response quality by up to 30 percent in tests, especially with complex, multidocument inputs."* O termo "context rot" aparece em outra página, a de context windows: *"As token count grows, accuracy and recall degrade, a phenomenon known as context rot."* A definição da documentação fala da precisão que cai conforme o contexto **cresce**. A ideia de que o meio recebe menos atenção que as pontas é o "lost in the middle" da literatura, que o curso trata como o mesmo fenômeno.

### Current context windows + how to measure them.

> *1M context is GA on the 4.6+ generation. Token counting is an API, not a rule of thumb.*

**Context windows (June 2026):**

| Modelo | Janela de contexto |
|---|---|
| Opus 4.8 / 4.7 / 4.6 | 1,000,000 tokens |
| Sonnet 4.6 | 1,000,000 tokens |
| Sonnet 4.5 | 200,000 tokens |
| Haiku 4.5 | 200,000 tokens |

- *The 2x/1.5x premium above 200K was REMOVED in March 2026. All 1M tokens at standard pricing on Claude API, Bedrock, Vertex.*
- *Note: Opus 4.8 on Microsoft Foundry is capped at 200K (provider-specific limit).*

**Token counting — use the API:**

```python
# The official endpoint
response = client.messages.count_tokens(
    model="claude-sonnet-4-6",
    messages=[{"role": "user",
               "content": text}],
)
print(response.input_tokens)
# → {"input_tokens": 4823}
```

O endpoint é gratuito e tem rate limit próprio. A documentação chama o resultado de **"estimate"**. A regra de bolso de "~4 caracteres por token em inglês" **não** está na documentação atual: use `count_tokens`.

> *Size on its own doesn't fix attention. The next slide explains why.*

> **Nota (conferida na documentação):**
>
> - **A tabela é de junho de 2026.** Segundo a página de context windows, hoje têm janela de 1M de tokens o Opus 5.5, o Opus 5, os Opus 4.8/4.7/4.6, o Sonnet 5.5, o Sonnet 5, o Sonnet 4.6, o Haiku 5.5 e os Fable/Mythos 5.x. Os outros modelos têm 200K, o que inclui o Haiku 4.5. O Sonnet 4.5 estava descontinuado, com aposentadoria marcada para 30/11/2026. Em tempo de execução, a janela de um modelo sai de `client.models.retrieve(...).max_input_tokens`.
> - **Sobretaxa de contexto longo.** A página de preços diz que os modelos 4.6 em diante cobram a janela inteira de 1M a preço padrão, com uma exceção nova. O Haiku 5.5 tem duas tabelas de preço: prompts acima de 100K tokens pagam $0,50/$2,50 por MTok em vez de $0,10/$0,50. A documentação não dá a data de março de 2026 nem fala de um limite de 200K no Microsoft Foundry: essas duas afirmações não foram confirmadas.
> - **`count_tokens`.** Confirmado. O endpoint é gratuito e tem limite próprio de requisições por minuto (5.000, 10.000 ou 20.000 RPM, conforme o tier), separado do limite de criação de mensagens. A página chama o resultado de *"estimate"*, e a regra de "~4 caracteres por token" não aparece. A mesma página avisa que o Claude 4.7+ usa um tokenizer novo, que gera cerca de 30% mais tokens para o mesmo texto. Por isso a contagem tem que ser feita com o modelo que vai rodar.

### Anthropic's three placement rules for long-context prompts.

> *Verbatim from docs.claude.com — and from Task Statement 5.1.*

```python
system="""
<documents>
  <document index="1">
    <source>contract_2026_Q1.pdf</source>
    <document_content>
      ...contract text — at the TOP...
    </document_content>
  </document>
  <document index="2"> ... </document>
</documents>

<instructions>
  Scoped instructions AFTER the docs.
</instructions>
"""

messages=[{"role": "user",
  "content": "Indemnification diffs?"}]
# The query — at the BOTTOM, strongest.
```

1. **LONGFORM DATA AT THE TOP.** Documentos de referência, codebases, transcrições. Use a estrutura XML de documentos: `documents` → `document` → `document_content` + `source`.
2. **INSTRUCTIONS IN THE MIDDLE.** Escopadas e curtas. O meio é onde o *attention rot* é pior, então não ponha conteúdo crítico ali. Use o meio só para roteamento e orientação.
3. **QUERY AT THE BOTTOM.** A pergunta do usuário vai por último, que é onde a atenção do Claude é mais confiável. Melhora de 30% na qualidade, pela medição da própria Anthropic.

> *Bonus: ground responses in quotes — have Claude extract relevant quotes first, then answer.*

> **Nota (conferida na documentação):** duas das três regras estão na documentação. Uma é *"Put long-form data at the top"*, acima da pergunta, das instruções e dos exemplos. A outra é a pergunta no fim. A estrutura `<documents>` → `<document index>` → `<source>` + `<document_content>` e o *"Ground responses in quotes"* também estão lá. As "instruções no meio" são uma leitura do curso: a página não fala de meio, só diz que os documentos longos ficam acima das instruções. O slide diz "Verbatim from docs.claude.com", mas só as regras 1 e 3 vêm da documentação.

O diagrama abaixo não está nos slides. Ele junta a curva de atenção do primeiro slide com as três regras de posicionamento:

```mermaid
flowchart TD
    subgraph P["Prompt de contexto longo, de cima para baixo"]
        direction TB
        T["TOPO: documentos longos<br/>documents → document index<br/>→ source + document_content"]
        M["MEIO: instruções curtas e escopadas<br/>só roteamento e orientação"]
        B["FIM: a pergunta do usuário"]
        T --> M --> B
    end
    T -.- A1["Atenção forte"]
    M -.- A2["Atenção mais fraca<br/>context rot / lost in the middle"]
    B -.- A3["Atenção mais confiável<br/>até 30% de qualidade a mais"]
    B --> Q["Bônus: pedir citações dos trechos<br/>relevantes antes da resposta"]
```

### Three things architects discover after shipping long-context to production.

> *Cost surprises, the rerank pattern, and the just-in-time retrieval bridge.*

1. **1M CONTEXT BURNS BUDGET WAY FASTER THAN YOU EXPECT.** Mesmo sem a sobretaxa, 1M de tokens a preço padrão ainda custa 5x um prompt de 200K. Há relatos públicos de praticantes que esgotaram a cota de 4 horas em 3 prompts quando o plan mode carregou um monorepo inteiro. A correção é **just-in-time retrieval**: carregar sob demanda, identificar por referência e nunca pré-carregar o corpus inteiro.
2. **THE RERANK PATTERN — ARRANGE FOR ATTENTION, NOT RANK ORDER.** Times que fazem rerank dos resultados de retrieval para os 3–5 melhores chunks descobriram que a **ordem** dos chunks importa. O padrão canônico os arranja como `[rank 1, rank 4, rank 5, rank 3, rank 2]`, para que o conteúdo mais relevante fique no início **e** no fim. Isso combate o context rot diretamente.
3. **`count_tokens` IS NOT A COST ESTIMATE.** O endpoint devolve a contagem de tokens de entrada, mas a entrada cacheada é cobrada a 10% do preço base. Times que usam `count_tokens` para prever gasto superestimam em até 90%. Ele também não desconta os tokens cacheados, então usá-lo para controlar rate limit faz o sistema se segurar sem necessidade. Use-o para saber se o conteúdo **cabe** no contexto, não para prever a conta.

> *Sources: Anthropic docs; Chroma context rot study (July 2025); dev.to + Medium production reports.*

> **Nota (conferida na documentação):** o item 3 confere com a página de token counting: *"token counting provides an estimate without using caching logic. Although you may provide `cache_control` blocks in your token counting request, prompt caching only occurs during actual message creation."* O rerank `[1, 4, 5, 3, 2]` e os relatos de cota esgotada não vêm da documentação da Anthropic: o slide cita o estudo da Chroma e relatos no dev.to e no Medium. Sobre o rate limit, quem não conta no ITPM são as leituras de cache (veja a nota da aula 6.42). Por isso usar a contagem bruta para controlar a vazão superestima o consumo.

O diagrama abaixo não está nos slides. Ele mostra o rerank do item 2: os chunks continuam os mesmos, só muda a posição.

```mermaid
flowchart LR
    subgraph R["Ordem do reranker"]
        direction TB
        r1["rank 1"] --- r2["rank 2"] --- r3["rank 3"] --- r4["rank 4"] --- r5["rank 5"]
    end
    subgraph C["Ordem no prompt"]
        direction TB
        c1["rank 1<br/>início: atenção forte"] --- c4["rank 4"] --- c5["rank 5<br/>meio: atenção fraca"] --- c3["rank 3"] --- c2["rank 2<br/>fim: atenção forte"]
    end
    R -- "rearranjo para a atenção" --> C
```

### Recap + references

**Três coisas para lembrar:**

1. O contexto de 1M é GA no Opus 4.6+ e no Sonnet 4.6. O Haiku 4.5 tem 200K. Tamanho é **capacidade**, não solução para atenção. Use `count_tokens` (a API) para estimar: a regra de "~4 caracteres por token" não está mais na documentação da Anthropic.
2. As três regras de posicionamento documentadas: dados longos no **topo**, instruções escopadas no meio, a pergunta no **fim**. Melhora de 30% na qualidade, pela medição da própria Anthropic em tarefas com vários documentos.
3. A armadilha de Root Cause Bias do Domain 5: o sintoma *"Claude won't focus on the right content"* → a correção **errada** é uma janela maior; a **certa** é reestruturar o posicionamento. A Anthropic chama o mecanismo de "context rot". O padrão de rerank é a correção prática.

**Referências:**

- Anthropic docs, Context windows: `docs.claude.com/.../context-windows`
- Anthropic docs, Long context prompting: `docs.claude.com/.../claude-prompting-best-practices`
- Anthropic docs, Token counting API: `docs.claude.com/.../token-counting`
- Effective context engineering for AI agents: `anthropic.com/engineering/effective-context-engineering-for-ai-agents`
- *Worth reading if you ship to production:* "Context Rot", Chroma research, July 2025: `research.trychroma.com/context-rot`

---

## Aula 6.40: Prompt Caching — Mechanics and Economics

*Fonte: fotos 7–11 (07:17–07:25).*

> *The sharpest pricing math in the Claude API.*

**Nesta aula:**

- A sintaxe do `cache_control` e o máximo de 4 breakpoints
- Cache de 5 minutos x cache de 1 hora, e a cascata de invalidação
- A conta do preço: multiplicadores de leitura e escrita, leituras por escrita para empatar
- A assimetria do mínimo por modelo (e a armadilha do Haiku)

> *Same prompt, same model — and a 60% smaller bill if you get the mechanics right.*

### Same prompt. Same model. 60% smaller bill.

| | WITHOUT CACHING | WITH CACHING (5-MIN) |
|---|---|---|
| **System prompt + tools** | 50,000 tokens | 50,000 tokens |
| **Cost per call** | $0.150 | $0.015 (cache read)<br/>$0.187 (first call — cache write at 1.25x) |
| **100 calls / hour** | **$15.00** ($0.15 × 100) | **$1.69** ($0.187 + $0.015 × 99) |

Segundo o slide, o estudo de caso de suporte ao cliente documentado pela Anthropic mostra taxas de acerto de cache entre 30% e 98% em cargas de produção. A redução de 88% da tabela é conservadora: o extremo documentado passa de 90% de economia. O problema é que chegar lá exige entender a mecânica, a conta do preço e as pegadinhas, que são o resto da aula.

> *Caching isn't a toggle. It's an architectural discipline with sharp math.*

> **Nota:** o título fala em 60% de economia, mas a tabela do próprio slide vai de $15,00 a $1,69, uma redução de ~89% (o texto do slide diz "88%"). A conta usa o preço de entrada do Sonnet 4.6, de $3/MTok:
>
> - sem cache, 50.000 tokens custam $0,15;
> - a leitura, a 0,1x, custa $0,015;
> - a escrita, a 1,25x, custa $0,1875;
> - 100 chamadas com cache custam $0,1875 + 99 × $0,015 = $1,67 (o slide arredonda para $1,69).
>
> O "60%" do título só fecharia com uma taxa de acerto bem menor. A página de prompt caching também não traz o estudo de caso com acerto "entre 30% e 98%". O caso que o curso cita nas aulas 6.43 e 6.44 é o da Notion (`claude.com/customers/notion`).

### cache_control mechanics — the four rules that decide what caches.

```python
client.messages.create(
  model="claude-sonnet-4-6",
  tools=[{
    "name": "search_docs",
    "input_schema": {...},
    "cache_control": {"type": "ephemeral"},
        # ← breakpoint 1
  }],
  system=[
    { "type": "text",
      "text": "You are a support agent...",
      "cache_control": {"type": "ephemeral"},
        # ← breakpoint 2
    },
    { "type": "text",
      "text": "Reference KB: <kb>...</kb>",
      "cache_control":
        {"type": "ephemeral", "ttl": "1h"},
          # ← breakpoint 3
    },
  ],
  messages=[
    {"role": "user",
     "content": user_question},  # NOT cached
  ],
)
```

1. **MAXIMUM 4 BREAKPOINTS PER REQUEST.** Ponha os breakpoints em fronteiras de conteúdo **estável**: tools, system, prefixo da conversa. Cada um marca "tudo acima disto pode ser cacheado". O breakpoint vai no **último** bloco estável, não no que varia.
2. **TWO DURATION TIERS — ephemeral (5 min) AND ttl "1h".** Os dois são `type: "ephemeral"`; o campo `ttl` é o que os distingue. Cada leitura renova o TTL sem custo.
3. **INVALIDATION CASCADE — tools → system → messages.** Mudou a definição de uma tool? O cache inteiro é invalidado. Mudou o system? O cache das mensagens é invalidado (as tools sobrevivem). Mudou as mensagens? Só aquela mensagem e as de baixo.
4. **ALSO INVALIDATES.** Versão do modelo, ligar/desligar web search, ligar/desligar citations, `tool_choice`, imagens, parâmetros de thinking. Muita coisa que você não espera.

> *Place breakpoints on STABLE content. One varying byte above a breakpoint kills the cache below.*

> **Nota (conferida na documentação):**
>
> - **A ordem dos TTLs no exemplo está invertida.** Quando uma requisição mistura TTLs, as entradas de TTL mais longo têm que vir **antes** das mais curtas: um breakpoint de 1 hora antes de qualquer breakpoint de 5 minutos. No código do slide, o breakpoint 3 (`"ttl": "1h"`) vem depois dos breakpoints 1 e 2, que são de 5 minutos. Para seguir a regra, os breakpoints acima da base de conhecimento também precisariam de `"ttl": "1h"`, ou teriam que sair.
> - **A regra 4 mistura níveis.** A tabela de invalidação da documentação mostra que nem tudo derruba o cache inteiro:
>   - mudar uma definição de tool invalida tools, system e messages;
>   - ligar ou desligar web search, citations ou o `speed` (fast mode) invalida system e messages, e as tools sobrevivem;
>   - mudar o `tool_choice` ou pôr e tirar imagens invalida só o cache de messages;
>   - mudar thinking ou `effort` sempre invalida messages, e tools e system dependem do modelo;
>   - trocar de modelo invalida tudo, porque o cache é por modelo.
> - **A cascata da regra 3 está certa**, inclusive o "mudou o system? as tools sobrevivem". Nos modelos que aceitam mensagens `role: "system"` no meio da conversa (Opus 5.5, Sonnet 5.5, Haiku 5.5, Fable 5.x e outros), uma instrução nova pode entrar por elas sem invalidar o cache do system (veja a nota da aula 5.31).

O diagrama abaixo não está nos slides. Ele mostra a cascata da regra 3: a mudança em um nível invalida aquele nível e todos os de baixo.

```mermaid
flowchart TD
    T["tools<br/>breakpoint 1"] --> S["system<br/>breakpoints 2 e 3"] --> M["messages<br/>histórico da conversa"] --> Q["pergunta atual<br/>nunca cacheada"]
    CT["Mudou uma tool"] -.->|invalida| T
    CT -.->|invalida| S
    CT -.->|invalida| M
    CS["Mudou o system"] -.->|invalida| S
    CS -.->|invalida| M
    CM["Mudou a mensagem N"] -.->|"invalida da N para baixo"| M
    O["tool_choice, imagens, thinking,<br/>web search, citations"] -.->|"também invalidam"| M
```

### The economics — pricing math + when caching costs MORE.

**PRICING MULTIPLIERS (vs base input price):**

| Operação | Multiplicador |
|---|---|
| Cache READ | 0.10x (90% discount) |
| Cache WRITE (5-min cache) | 1.25x (25% premium) |
| Cache WRITE (1-hour cache) | 2.00x (100% premium) |

*Stacks with Batch API (50% discount) and data residency.*

**BREAK-EVEN — READS PER WRITE:**

| Cache | Empate |
|---|---|
| 5-min cache | ~1.3 reads per write |
| 1-hour cache | ~2.0 reads per write |

Prompts de tráfego esparso (menos de 1 leitura a cada 5 minutos) custam **mais** com cache do que sem. Ligue o cache nos prompts quentes e desligue nos frios.

**THE MODEL-SPECIFIC MINIMUM — EXAM BAIT + PRODUCTION TRAP:**

| Modelos | Mínimo cacheável |
|---|---|
| Opus 4.8, Sonnet 4.6 / 4.5 | 1,024 tokens |
| Opus 4.7 / 4.6 / 4.5, Haiku 4.5 | **4,096 (4x!)** |

Abaixo do mínimo, o cache é **pulado em silêncio**, sem erro. Times que trocam para o Haiku 4.5 "para economizar" podem desligar sem querer o cache de todo prompt abaixo de 4K tokens. O custo cai pela troca de modelo e depois os ganhos de cache somem. O resultado líquido muitas vezes é **pior** que a combinação original de Sonnet + cache.

> *Sources: docs.claude.com/prompt-caching, pricing page; community-verified break-even math.*

> **Nota (conferida na documentação):**
>
> - **O mínimo do Opus 4.7 está errado no slide.** A tabela atual de prompt caching:
>   - 512 tokens: Opus 5.5, Opus 5, Sonnet 5.5, Haiku 5.5 e os Fable/Mythos 5.x;
>   - 1.024 tokens: Opus 4.8, Sonnet 5 e Sonnet 4.6;
>   - 2.048 tokens: Opus 4.7 e Mythos Preview;
>   - 4.096 tokens: Opus 4.6, Opus 4.5 e Haiku 4.5.
>
>   O Sonnet 4.5, que o slide põe em 1.024, estava descontinuado e com aposentadoria marcada para 30/11/2026. A armadilha do Haiku continua valendo para o Haiku 4.5, mas não para o Haiku 5.5, cujo mínimo é 512 tokens. O comportamento abaixo do mínimo está confirmado: *"processed without caching, and no error is returned"*. Os campos `cache_creation_input_tokens` e `cache_read_input_tokens` vêm zerados.
> - **O empate chega antes do que o slide diz.** A página de preços diz *"5-minute duration (1.25x write): after one cache read"* e *"1-hour duration (2x write): after two cache reads"*.
>   - Cache de 5 minutos: 1,25 + 0,1 = 1,35 contra 2,0 sem cache, já na primeira leitura.
>   - Cache de 1 hora: 2 + 0,1 + 0,1 = 2,2 contra 3,0, na segunda leitura.
>
>   Os números do slide (~1,3 e ~2,0) parecem contar o total de requisições por escrita no ponto exato de empate (1,28 e 2,11), e não as leituras.
> - **Os multiplicadores mudaram nos modelos novos.** A escrita continua a 1,25x (5 minutos) e 2x (1 hora). Já a leitura é 0,05x no Opus 5.5 e no Sonnet 5.5 e 0,025x nos Fable 5.1/5.2, o que antecipa ainda mais o empate. A documentação confirma que os multiplicadores se acumulam com o desconto da Batch API, com o preço de contexto longo e com a residência de dados (`inference_geo: "us"`, 1,1x nos modelos 4.6+).

### Recap + references

**Três coisas para lembrar:**

1. **Mecânica:** `cache_control` nos blocos estáveis, no máximo 4 breakpoints por requisição, TTL padrão de 5 minutos ou `ttl: "1h"`. A invalidação desce em cascata: tools → system → messages. Um byte que varia acima de um breakpoint mata o cache abaixo dele.
2. **Economia:** leitura a 0.10x, escrita de 5 minutos a 1.25x, escrita de 1 hora a 2x. Empate em ~1,3 leitura por escrita (5 min) ou ~2,0 (1 hora). Tráfego esparso pode custar **mais** com cache.
3. **O mínimo por modelo:** 1.024 tokens para Sonnet 4.6 e Opus 4.8, **mas** 4.096 para Haiku 4.5 e Opus 4.7/4.6/4.5. Abaixo do mínimo, o cache é pulado em silêncio. Trocar para o Haiku "para economizar" pode desligar o cache de todo prompt abaixo de 4K.

**Referências:**

- Anthropic docs, Prompt caching: `docs.claude.com/en/docs/build-with-claude/prompt-caching`
- Anthropic docs, Pricing: `docs.claude.com/en/docs/about-claude/pricing`
- Anthropic docs, Tool use with prompt caching: `platform.claude.com/docs/en/agents-and-tools/tool-use/tool-use-with-prompt-caching`
- Anthropic docs, Cache diagnostics: `platform.claude.com/docs/en/build-with-claude/cache-diagnostics`

---

## Aula 6.41: Multi-Turn State + Conversation Compaction

*Fonte: fotos 12–16 (07:27–07:35).*

> *Token growth, the /compact discipline, and the spec-file pattern.*

**Nesta aula:**

- O crescimento de tokens em conversas de vários turnos, e a mudança da preservação do thinking no Opus 4.5+
- A mecânica do `/compact`: o que sobrevive e o que se perde
- A regra dos 50% e a falha de compactar com o contexto cheio
- O padrão do spec file: preservar estado através do `/clear`

> *The conversation is volatile. Disk isn't — and the bill compounds if you forget it.*

### On Opus 4.5+ and Sonnet 4.6+, prior thinking blocks count every single turn.

| | OLDER MODELS (Opus 4.4 and prior, all Haiku) | OPUS 4.5+ / SONNET 4.6+ (Mythos Preview also) |
|---|---|---|
| **Last turn's thinking** | KEPT | KEPT |
| **Earlier turns' thinking** | STRIPPED | **KEPT (billed every turn)** |
| **Cost trajectory over a thinking-heavy session** | Linear in turns | **Super-linear when thinking is on** |
| **Mitigation** | Not needed — thinking discarded | `/effort low`, `MAX_THINKING_TOKENS`, or compact early |

A implicação arquitetural, segundo o slide: uma sessão com muito thinking no Opus 4.5 ou no Sonnet 4.6 pode chegar a 10–30 vezes o custo por turno no décimo turno, comparado ao primeiro. O mesmo fluxo num Opus antigo ou em qualquer Haiku é linear. O slide chama isso de *"the single most exam-distinctive multi-turn cost behavior in 2026"*, e a correção errada é "trocar para um modelo menor". A correção certa é o resto da aula.

> *The Root Cause Bias: "bill balloons over a long session" → wrong fix is bigger model; right fix is compaction discipline.*

> **Nota (conferida na documentação):**
>
> - **A lista de modelos está certa, com dois ajustes.** Pela página de context windows, a API mantém o thinking dos turnos anteriores por padrão (*"The API keeps previous thinking blocks by default"*) nestes modelos: Opus 4.5 e posteriores, Sonnet 4.6 e posteriores, Haiku 5.5, Fable/Mythos 5.x e Mythos Preview. Nos Opus e Sonnet anteriores e em todos os Haiku até o Haiku 4.5, a API remove esses blocos. Os ajustes:
>   - não existe Opus 4.4: o Opus anterior ao 4.5 é o 4.1;
>   - "all Haiku" deixou de valer, porque o Haiku 5.5 preserva o thinking.
> - **"Billed every turn" precisa de contexto.** Os blocos preservados são tokens de entrada e fazem parte do prefixo cacheado, então nas leituras seguintes custam 0,1x (ou menos nos modelos 5.5). A documentação de prompt caching mostra que preservar o thinking é justamente o que mantém válido o cache das mensagens nesses modelos. Nos modelos que removem o thinking, uma mensagem comum do usuário depois de um tool use invalida o cache a partir do primeiro bloco removido. Os "10 a 30 vezes" do slide não estão na documentação.
> - **As mitigações são do Claude Code.** A página de custos do Claude Code cita o `/effort` (ou o `/model`) e a variável `MAX_THINKING_TOKENS`, mas avisa: *"Adaptive-reasoning models ignore nonzero budgets, so use effort levels there instead."* Nos modelos com adaptive thinking, o controle é o effort. Na API, o equivalente é o `output_config.effort`. No Opus 5.5 o thinking nem pode ser desligado.

### /compact replaces conversation with a structured summary.

> *What survives the summary — and what doesn't. Verbatim from docs.claude.com.*

| What survives compaction | What's LOST in compaction |
|---|---|
| System prompt (o system message no nível da API) | Rules com escopo de caminho em `.claude/rules/` (aula 4.26: rules com `paths:` no frontmatter). Precisam ser disparadas de novo na próxima leitura de um arquivo que case com o padrão |
| O `CLAUDE.md` da raiz do projeto (`./CLAUDE.md`) | `CLAUDE.md` aninhados (os de subdiretórios). Precisam ser disparados de novo quando você trabalha no subdiretório |
| Rules sem escopo em `.claude/rules/` (as que **não** têm `paths:` no frontmatter) | Instruções que só existiram na conversa: *"Don't change the imports section"* dito num turno some depois da compactação |
| Entradas da auto memory | Números detalhados: valores, datas e IDs viram "cerca de X". É o risco da sumarização progressiva, que o padrão do spec file (próximo slide) mitiga |
| Skills invocadas, com teto: 5K tokens por skill, 25K tokens no total | |
| O próprio resumo da compactação: a reescrita estruturada que o Claude faz da conversa anterior | |

**CUSTOM COMPACTION VIA FOCUS DIRECTIVE:**

```text
/compact focus on the auth bug fix and skip the design discussion
```

Segundo o slide, a Anthropic documenta isso em `costs.md`. A orientação de compactação também pode ficar no `CLAUDE.md`, numa seção `# Compact instructions`, e aí vale para todo `/compact` da sessão.

O diagrama abaixo não está nos slides. Ele separa o que é recarregado do disco depois do `/compact` do que só existia na conversa:

```mermaid
flowchart LR
    C["Conversa longa"] --> K["/compact<br/>(opcional: focus directive<br/>ou # Compact instructions)"]
    K --> S["Sobrevive"]
    K --> L["Se perde"]
    S --> S1["system prompt"]
    S --> S2["./CLAUDE.md da raiz"]
    S --> S3["rules sem paths:"]
    S --> S4["auto memory"]
    S --> S5["skills invocadas<br/>5K por skill, 25K total"]
    S --> S6["o resumo estruturado"]
    L --> L1["rules com paths:<br/>voltam ao ler arquivo que casa"]
    L --> L2["CLAUDE.md de subdiretório<br/>volta ao trabalhar nele"]
    L --> L3["instruções ditas só na conversa"]
    L --> L4["números exatos viram 'cerca de X'"]
    L3 --> D["Mitigação: escrever no disco<br/>CLAUDE.md, MEMORY.md, SPEC.md"]
    L4 --> D
```

> **Nota (conferida na documentação):** a página "context window" do Claude Code confere com a tabela do slide e acrescenta detalhes:
>
> - O system prompt e o output style continuam valendo. O `CLAUDE.md` da raiz, as rules sem `paths:` e a auto memory são **reinjetados do disco**.
> - As skills invocadas são reinjetadas com teto de 5.000 tokens por skill e 25.000 no total, e as mais antigas são descartadas primeiro. Uma skill que passa do teto é cortada no fim.
> - O Claude Code também relê até cinco dos arquivos lidos ou editados, começando pelos modificados mais recentemente.
> - Rules com `paths:` e `CLAUDE.md` de subdiretório *"load into message history when Claude reads, writes, or edits their trigger file, so compaction summarizes them away"*. Elas voltam sob demanda quando o arquivo gatilho é lido de novo. A página dá a correção: se uma rule precisa sobreviver à compactação, tire o `paths:` ou mova o conteúdo para o `CLAUDE.md` da raiz.
> - O `/compact focus ...` está documentado nas duas páginas. A seção `# Compact instructions` no `CLAUDE.md` da raiz está na página de custos.
> - A página não fala de instruções ditas só na conversa nem de números que viram "cerca de X". Isso é consequência de a conversa virar um resumo.

### Three things teams discover the hard way — and the architectural responses.

1. **COMPACT AT ~50% FILL — PRACTITIONER CONSENSUS, NOT ANTHROPIC DOCTRINE.** A documentação diz *"compact proactively as you approach the limit"*. O consenso dos praticantes fica em 50–60% de ocupação, com base no comportamento de atenção "lost in the middle" da aula 6.39. Passando de ~50%, a qualidade das respostas cai de forma mensurável mesmo antes de o contexto estar "cheio".
   *Sources: claudefa.st, ortemtech, MindStudio — cite these on the exam, NOT docs.claude.com (Anthropic doesn't publish the 50% number).*
2. **THE COMPACTION-WHEN-FULL FAILURE — DOCUMENTED, REAL.** GitHub `anthropics/claude-code` #23751 (fev/2026, ainda presente na v2.1.34): a compactação manda a conversa para um modelo sumarizador **menor**, que dá erro quando a conversa passa dos limites **dele**. Isso pode acontecer com o contexto principal abaixo de 50% (~78K tokens / 48%), porque o sumarizador tem um limite mais apertado que a sessão principal. Lição: não espere o auto-compact no aviso de 95%. Faça o `/compact` manual cedo, numa fronteira natural do trabalho. A regra dos 50% não é só disciplina de qualidade: ela também evita essa falha concreta.
3. **THE SPEC-FILE PATTERN — COMMUNITY-CANONICAL, NOT ANTHROPIC-NAMED.** Tudo o que precisa sobreviver a um `/clear` tem que ir para o disco. As variantes convergem num `SPEC.md` ou `PLAN.md` que o time escreve antes do `/clear` e relê na nova sessão:

   ```text
   Pimzino claude-code-spec-workflow:  Requirements → Design → Tasks → Implementation
   alexop.dev:  "interview → write SPEC.md → /clear → execute"   •   augmentcode: similar variants
   ```

   **Heurística do arquiteto:** se um fato que sustenta o trabalho é um número, um prazo ou uma restrição que precisa sobreviver a uma mudança de assunto, ele pertence ao `CLAUDE.md`, ao `MEMORY.md` ou a um `SPEC.md`, não à conversa.

> *Sources: GitHub #23751, claudefa.st context-management, Pimzino claude-code-spec-workflow, alexop.dev.*

> **Nota (conferida na documentação e no GitHub):**
>
> - **A frase "compact proactively as you approach the limit" não está nas páginas de context window e de custos do Claude Code.** Elas mandam rodar o `/compact` com instruções *"before starting a long new task"* e o `/clear` *"when switching to unrelated work"*. O limiar do auto-compact depende do modelo e da configuração, e dá para ajustar com `/autocompact <tokens>` ou com a flag `--autocompact`. O "aviso de 95%" não aparece. O próprio slide diz que os 50% são consenso de praticantes.
> - **O issue #23751 existe, mas está fechado.** O título é *"Compaction fails with 'Conversation too long' at 48% context usage (Opus 4.6)"*, e ele foi aberto em 06/02/2026. Em 27/04/2026 foi fechado como duplicata do #2038, com a resposta de que o problema foi corrigido na versão 2.1.85. A explicação do "sumarizador menor" é do curso: a documentação não diz qual modelo faz a compactação. Ela diz só que *"/compact reads the conversation it summarizes, so compacting a large context is itself a large request"*. A lição de compactar cedo, numa fronteira natural, continua boa, mas essa falha específica não deve aparecer numa versão atual.
> - **O spec file não tem nome na documentação**, como o slide diz. O mais perto disso é o plano do plan mode, que é reinjetado do disco depois da compactação.

O diagrama abaixo não está nos slides. Ele junta os itens 2 e 3 numa sequência de trabalho:

```mermaid
flowchart TD
    W["Sessão de trabalho"] --> F{"Ocupação do contexto"}
    F -- "abaixo de ~50%" --> W
    F -- "~50–60%<br/>numa fronteira natural" --> SP["Escrever no disco o que importa<br/>SPEC.md / PLAN.md / CLAUDE.md:<br/>números, prazos, restrições"]
    SP --> CH{"Próximo passo"}
    CH -- "mesmo assunto" --> CP["/compact manual<br/>com focus directive"]
    CH -- "assunto novo" --> CL["/clear e reler o SPEC.md<br/>na sessão nova"]
    CP --> W
    CL --> W
    F -. "esperar o aviso de 95%" .-> X["Auto-compact tardio:<br/>o sumarizador pode estourar<br/>o próprio limite<br/>(#23751, corrigido na v2.1.85)"]
```

### Recap + references

**Três coisas para lembrar:**

1. **Preservação do thinking em vários turnos:** no Opus 4.5+ e no Sonnet 4.6+, o thinking de todo turno anterior é mantido e cobrado a cada turno. O custo fica super-linear em sessões com muito thinking. Mitigue com `/effort low`, `MAX_THINKING_TOKENS` ou compactando cedo, não com um modelo menor.
2. **O que sobrevive e o que se perde na compactação:** system prompt, `CLAUDE.md` da raiz, rules sem escopo, memória, skills e o resumo sobrevivem. Rules com escopo de caminho, `CLAUDE.md` aninhados, instruções ditas só na conversa e números exatos se perdem. Direcione a compactação com `/compact focus` ou uma seção de compactação no `CLAUDE.md`.
3. **Três lições de produção:** compacte com ~50% do contexto ocupado (não quando estiver cheio), a falha de compactar com o contexto cheio é o GitHub #23751, e escreva um spec file no disco antes do `/clear` para o estado sobreviver ao reset.

**Referências:**

- Anthropic docs, Context window (Claude Code): `docs.claude.com/en/docs/claude-code/context-window`
- Anthropic docs, Costs (custom compaction): `docs.claude.com/en/docs/claude-code/costs`
- Anthropic docs, Checkpointing (`/rewind`): `docs.claude.com/en/docs/claude-code/checkpointing`
- Anthropic docs, Extended thinking: `docs.claude.com/en/docs/build-with-claude/extended-thinking`
- *Worth reading if you ship long sessions:* Pimzino/claude-code-spec-workflow: `github.com/Pimzino/claude-code-spec-workflow`

---

## Aula 6.42: Reliability Patterns — Timeouts, Backoff, Degradation

*Fonte: fotos 17–21 (07:37–07:56). Entre a foto 17 (07:37) e a foto 18 (07:49) há 12 minutos sem fotos, ainda dentro da mesma aula.*

> *What the SDK already does for you, and what you still have to ship.*

**Nesta aula:**

- O retry embutido no SDK da Anthropic, e os padrões que surpreendem os times
- Status codes que valem retry x falhas permanentes, e a diferença entre 529 e 429
- Streaming para requisições longas e `service_tier` para a capacidade Priority
- A regra cardinal: não construa um loop de retry próprio que brigue com o loop do SDK

> *The SDK ships the hard part. Reliability is what you build around it.*

### Anthropic ships a new Opus. Your retries make the outage worse.

- **THE PATTERN.** Nas primeiras 24–72 horas depois do lançamento de um novo Opus ou Sonnet, a taxa de `529 overloaded_error` dispara em toda a capacidade da Anthropic. Segundo o slide, isso foi documentado várias vezes desde 2025.
- **THE WRONG RESPONSE.** Seu código pega o 529 e tenta de novo na hora. Ou num loop apertado. Ou com backoff linear. Seus retries somam à saturação que a Anthropic já está tentando aliviar, e os retries dos outros times fazem o mesmo. O pool fica saturado por mais tempo por sua causa.
- **THE RIGHT RESPONSE.** Confie no backoff exponencial com jitter do SDK: é o jitter que impede que as suas N máquinas tentem de novo todas no mesmo instante. Respeite o header `retry-after`. Tenha um caminho de fallback: modelo menor, resposta em cache, uma tela de "estamos com alta demanda". A resposta arquitetural para "o Claude está sobrecarregado" é **degradação graciosa**, não retries mais insistentes.

> *The Root Cause Bias: "Claude API is down or slow" → wrong fix is retry harder; right fix is the SDK's defaults + a fallback path.*

### The SDK already does the right thing. Most of the time.

> *Verified from anthropic-sdk-python installed source.*

```python
# Default behavior — what you get for free
client = Anthropic()
# max_retries = 2     (NOT 3 — surprises
#                      OpenAI migrants)
# timeout = 600 sec   (10 minutes total)
# backoff = exponential, 0.5s→8s, ±25% jitter
# retries: 408, 409, 429, all 5xx
# respects retry-after (and retry-after-ms)

# Per-request override
client.with_options(
    max_retries=5, timeout=120.0
).messages.create(...)

# Catch the right exception types
from anthropic import (APIError,
    APIStatusError, RateLimitError,
    APIConnectionError, APITimeoutError)

try:
    response = client.messages.create(...)
except RateLimitError as e:
    # 429 — your-org limit, retry-after
except APIStatusError as e:
    # others — check e.status_code
except APIConnectionError as e:
    # network failure, not an API response
```

- **DEFAULT IS 2 RETRIES.** Quem veio da OpenAI supõe 3. Depois de 2 retries a exceção propaga, e código sem um handler externo quebra.
- **DEFAULT TIMEOUT IS 10 MIN.** Generoso para requisições sem streaming. Streaming tem outra semântica: cada chunk reinicia o timer de leitura.
- **DON'T BUILD A SECOND LOOP.** Um loop de retry seu em volta do loop do SDK multiplica as tentativas: 2 retries do SDK × 3 retries externos = 6 tentativas por chamada. Escolha **UMA** camada.

> *The SDK already implements industry-standard backoff. Your job is to size the budget and ship a fallback.*

> **Nota (conferida no código do SDK e na documentação):** conferi o `anthropic` 2.12.0 instalado no `.venv` deste repositório, nos arquivos `_constants.py` e `_base_client.py`.
>
> - Os padrões são `DEFAULT_MAX_RETRIES = 2`, `DEFAULT_TIMEOUT` de 10 minutos (com 5 segundos para conectar), `INITIAL_RETRY_DELAY = 0.5` e `MAX_RETRY_DELAY = 8.0`. A página de erros confirma: *"the SDK retries a failed request up to two times (three attempts in all)"*.
> - **O jitter não é ±25%.** O código faz `jitter = 1 - 0.25 * random()`, então a espera fica entre 75% e 100% do valor do backoff: o jitter só **reduz** a espera, até 25%.
> - O SDK tenta de novo nos status 408, 409, 429 e em todo status ≥ 500, e também nos erros de conexão (`APIConnectionError`, que inclui o `APITimeoutError`).
> - O servidor pode mandar o header `x-should-retry` (`true` ou `false`), que vale mais que o status code. Quando a resposta traz `retry-after-ms` ou `retry-after`, o SDK espera o tempo pedido no lugar do backoff.
> - O SDK não tenta de novo um erro que acontece no meio de um stream.
> - No código do slide, o `except RateLimitError` vem antes do `except APIStatusError`, e essa é a ordem certa: `RateLimitError` é subclasse de `APIStatusError`, então na ordem inversa ele nunca seria alcançado. Mesmo assim, o código não roda como está: os blocos `except` só têm comentário e precisam de pelo menos um `pass` ou `raise`.

### Four architectural rules the exam tests on reliability.

1. **NEVER RETRY PERMANENT FAILURES.** 400, 401, 402, 403, 404, 413 e 422 não melhoram com retry. O SDK só tenta de novo 408, 409, 429 e 5xx. Envolver um 4xx num loop de retry só queima latência e cota.
2. **529 ≠ 429 — DIFFERENT CAUSES.** `529 overloaded_error` é a capacidade global da Anthropic (comum nas primeiras 24–72h de um modelo novo). 429 é o limite da **SUA** organização. Para 429, respeite o `retry-after`. Para 529, use backoff com jitter e considere um fallback para um modelo menor.
3. **STREAM LONG REQUESTS.** Requisições sem streaming acima de ~21K tokens levantam `ValueError`: a duração esperada passa do timeout padrão de 10 minutos. Extended thinking esbarra nisso. A correção é usar streaming e depois `.get_final_message()`.
4. **USE `service_tier="auto"`.** O padrão `"auto"` usa a capacidade Priority se ela estiver contratada, senão a standard. `usage.service_tier` informa qual pool atendeu. `"standard_only"` desliga o Priority, e isso é errado a menos que você tenha um motivo específico.

**ONE MORE RULE FROM LECTURE 6.40 THAT MATTERS HERE:** tokens de entrada cacheados **não** contam para o ITPM (exceto no Haiku 3.5). Cachear pouco pode fazer você bater no rate limit com uma vazão artificialmente baixa: cache e confiabilidade andam juntos.

O diagrama abaixo não está nos slides. Ele junta as quatro regras numa decisão por status code:

```mermaid
flowchart TD
    R["Resposta de erro da API"] --> C{"Status code"}
    C -- "400, 401, 402, 403,<br/>404, 413" --> P["Falha permanente:<br/>não tente de novo.<br/>Corrija a requisição ou a conta"]
    C -- "429 rate_limit_error" --> L["Limite da SUA organização:<br/>respeite retry-after.<br/>Cache libera folga de ITPM"]
    C -- "529 overloaded_error" --> O["Capacidade global da Anthropic:<br/>backoff exponencial com jitter"]
    C -- "408, 409, 5xx" --> B["Retry do SDK:<br/>0,5s → 8s com jitter,<br/>max_retries = 2"]
    L --> E{"Ainda falhou depois<br/>dos retries do SDK?"}
    O --> E
    B --> E
    E -- "sim" --> F["Degradação graciosa:<br/>modelo menor, resposta em cache,<br/>aviso de alta demanda"]
    E -- "não" --> OK["Resposta"]
    X["Seu loop em volta do loop do SDK<br/>2 × 3 = 6 tentativas"] -.->|anti-padrão| B
```

> **Nota (conferida na documentação e no SDK):**
>
> - **Códigos de erro.** A página de erros lista 400 `invalid_request_error`, 401 `authentication_error`, 402 `billing_error`, 403 `permission_error`, 404 `not_found_error`, 409 `conflict_error`, 413 `request_too_large`, 429 `rate_limit_error`, 500 `api_error`, 504 `timeout_error` e 529 `overloaded_error`. O 422 não é um erro da API: ele só aparece como classe de exceção do SDK (`UnprocessableEntityError`). E nem todo 429 se resolve com retry. O 429 também cobre o teto de gasto mensal do tier (*"reached its usage tier's monthly spend cap"*), e esse não melhora com espera.
> - **529 x 429.** Confere. O 529 é *"temporarily overloaded"* e *"can occur when the API experiences high traffic across all users"*. O 429 é o limite da sua organização. O padrão das "24–72h depois de um lançamento" não está na documentação.
> - **O "~21K tokens" é o `max_tokens`, não o tamanho da requisição.** O SDK calcula `expected_time = 3600 × max_tokens / 128.000`. Quando o resultado passa de 600 segundos, ou seja, com `max_tokens` acima de ~21.333, ele levanta `ValueError` (*"Streaming is required for operations that may take longer than 10 minutes"*). Um prompt de entrada enorme com `max_tokens` baixo não dispara o erro.
> - **O `service_tier` virou legado.** A página de service tiers abre com *"Service tiers are legacy"*, e os compromissos de Priority Tier *"are no longer available for purchase"*. O padrão continua `"auto"`, e a resposta informa o pool em `usage.service_tier`. Mas o Priority Tier não é suportado nos modelos novos: Opus 5.5, Opus 5, Sonnet 5.5, Sonnet 5, Haiku 5.5 e Fable/Mythos 5.1 e 5.2. Sem um contrato antigo de Priority, o parâmetro não muda nada.
> - **ITPM.** A página de rate limits confirma que `cache_read_input_tokens` *"Do NOT count toward ITPM"* e que `cache_creation_input_tokens` contam. Ela não cita mais exceção, porque o Haiku 3.5, que era a exceção, se aposentou em 19/02/2026.

### Recap + references

**Três coisas para lembrar:**

1. **O SDK já faz a coisa certa:** `max_retries=2` (não 3), timeout de 10 minutos, backoff exponencial de 0,5s a 8s com ±25% de jitter, retries em 408/409/429/5xx, e respeita o `retry-after`. Ajuste por requisição com `with_options()`; não envolva o SDK num segundo loop de retry.
2. **Saiba o que NÃO tentar de novo:** 400, 401, 402, 403, 404, 413 e 422 são permanentes; tentar de novo só queima cota. E 529 (capacidade global da Anthropic) não é 429 (limite da sua organização): backoff + fallback para 529, respeitar o `retry-after` para 429.
3. **Projete para os limites:** use streaming em qualquer requisição acima de ~21K tokens para escapar do `ValueError` de timeout, use `service_tier="auto"` para a capacidade Priority, e lembre que o cache libera folga de rate limit (tokens cacheados não contam no ITPM).

**Referências:**

- Anthropic docs, Errors & retries: `docs.claude.com/en/api/errors`
- Anthropic docs, Rate limits: `docs.claude.com/en/api/rate-limits`
- Anthropic docs, Service tiers: `docs.claude.com/en/api/service-tiers`
- Anthropic docs, Streaming messages: `docs.claude.com/en/docs/build-with-claude/streaming`
- *Worth reading if you run into 529s:* 529 overloaded debugging playbook: `github.com/anthropics/anthropic-sdk-python/issues`

---

## Aula 6.43: Token Economics at Production Scale

*Fonte: fotos 22–26 (07:58–08:06).*

> *The architect's cost audit order — and the model swap as the LAST lever.*

**Nesta aula:**

- A ordem da auditoria de custo: cache, batch, corte de contexto, prompt, modelo
- Por que "trocar para um modelo mais barato" é a ÚLTIMA alavanca, não a primeira
- Mudanças de tokenizer que mexem na sua conta em silêncio
- Uma heurística de escolha de modelo que sobrevive ao contato com a produção

> *The cheapest token is the one you never send. Audit in order — swap the model last.*

### Two teams, same workload. One bill is 8x the other.

| RUNAWAY COST | CONTROLLED COST |
|---|---|
| Sem cache: o system prompt + tools inteiro, de 60K tokens, reenviado a cada chamada | Prefixo estável com prompt caching (leituras a 0.10x) |
| Toda requisição fora de batch, no tier de tempo real | Tráfego não urgente na Batch API (50% de desconto) |
| O histórico inteiro da conversa reenviado a cada turno, sem compactação | Contexto compactado com ~50% de ocupação |
| Foi direto no Opus "pela qualidade" e nunca mediu de novo | Sonnet por padrão; Opus só onde a medição mostrou que faz diferença |
| **Resultado: ~$10,800 / mês para 100 chamadas/hora** | **Resultado: ~$1,350 / mês, mesma carga** |

Nenhum dos dois times trocou o modelo primeiro. A diferença de 8x veio de quatro alavancas aplicadas em ordem (cache, batch, disciplina de contexto, higiene de prompt) antes de alguém mexer na escolha do modelo. O instinto do time descontrolado era "usar um modelo menor": isso teria derrubado a qualidade e ainda deixado a maior parte do desperdício no lugar. A conta barata é uma arquitetura, não uma escolha de modelo.

> *The model is the last lever. The first four are where the 8x lives.*

### When the bill is too high — audit in this order.

> *Model swap is the LAST lever. Most teams reach for it first. That's the trap.*

1. **CACHE HIT RATE FIRST.** `cache_read / (cache_read + uncached_input)`. Abaixo de 50% numa carga que deveria cachear, é bug de cache, não problema do Claude. Muitas vezes é um timestamp ou um ID de usuário acima do breakpoint. Consertar isso pode derrubar a conta em 60–90%.
2. **TERMINATION CONDITIONS.** Agentes sem `--max-turns` nem `--max-budget-usd`, loops de retry sem teto, jobs de CI sem orçamento. O caso dos US$ 1.800 em 48 horas rodou sem parar porque nada mandou ele parar.
3. **PROMPT STRUCTURE.** Um system prompt inchado, cujos tokens não se pagam. Dados da requisição acima do breakpoint de cache. Documentos enfiados no prompt onde um retrieval teria encolhido o contexto. Reestruture antes de trocar de modelo.
4. **MODEL SWAP — THE LAST LEVER.** Só depois que 1–3 estiverem limpos. Cuidado com a armadilha do cache no Haiku: um modelo "mais barato" pode desligar o cache abaixo do mínimo de 4.096 tokens e sair mais caro. Prefira o parâmetro effort (adaptive thinking) a trocar de modelo.

> *Root Cause Bias on cost — "switch to Haiku" is almost always the wrong first move.*

O diagrama abaixo não está nos slides. Ele transforma a ordem da auditoria num fluxo de decisão:

```mermaid
flowchart TD
    A["A conta está alta"] --> C1{"1. Taxa de acerto do cache<br/>cache_read / (cache_read + uncached_input)<br/>acima de 50%?"}
    C1 -- "não" --> F1["Bug de cache: timestamp ou ID<br/>acima do breakpoint.<br/>Consertar: 60–90% a menos"]
    C1 -- "sim" --> C2{"2. Todo agente, retry e job de CI<br/>tem condição de parada?"}
    C2 -- "não" --> F2["--max-turns, --max-budget-usd,<br/>teto de retries, orçamento no CI"]
    C2 -- "sim" --> C3{"3. O prompt está enxuto?"}
    C3 -- "não" --> F3["Cortar system prompt inchado,<br/>tirar dado da requisição de cima do breakpoint,<br/>retrieval em vez de documento inteiro"]
    C3 -- "sim" --> C4["4. Só agora: modelo.<br/>Primeiro o parâmetro effort.<br/>Trocar de modelo por último"]
    C4 -. "Haiku 4.5 com prompt abaixo<br/>de 4.096 tokens" .-> T["Armadilha: o cache desliga<br/>em silêncio e a conta sobe"]
```

> **Nota:** os slides desta aula não concordam entre si sobre a ordem:
>
> - a abertura lista "cache, batch, context trim, prompt, model";
> - o slide dos dois times fala em "caching, batching, context discipline, prompt hygiene" e só depois no modelo;
> - o slide da auditoria numera "cache hit rate, termination conditions, prompt structure, model swap", sem batch.
>
> Os três concordam no que o exame cobra: cache primeiro, modelo por último. Na fórmula do item 1, a escrita no cache (`cache_creation_input_tokens`) fica fora do denominador. As flags `--max-turns` e `--max-budget-usd` existem no CLI do Claude Code, mas só no modo print (`-p`). O `--max-budget-usd` para a execução quando o gasto **estimado** chega ao valor. A documentação avisa que a estimativa pode diferir da conta e que o gasto pode passar um pouco do teto.

### Current pricing + the tokenizer change you need to know about.

| MODEL | INPUT / MTok | OUTPUT / MTok | CACHE READ (0.1x) |
|---|---|---|---|
| Opus 4.8 / 4.7 / 4.6 / 4.5 | $5 | $25 | $0.50 |
| Sonnet 4.6 / 4.5 | $3 | $15 | $0.30 |
| Haiku 4.5 | $1 | $5 | $0.10 |

*Cache writes: 1.25x base input (5-min) or 2x (1-hour). Batch API: 50% off input AND output — and it stacks with caching.*

- **THE OPUS 4.7+ TOKENIZER CHANGE — BREAKS OLD FORECASTS.** O Opus 4.7+ usa um tokenizer novo que pode produzir até 35% **mais** tokens para o mesmo texto, comparado ao Opus 4.5 e anteriores. O preço por MTok é o mesmo, mas cada requisição tem mais MTok. Previsões de custo feitas com contagens do Opus 4.5 ficam até 35% abaixo na entrada. Meça de novo no modelo que você realmente vai usar.
- **ANTHROPIC'S CHOOSE-A-MODEL HEURISTIC.** As duas direções funcionam: começar com o Haiku 4.5 e subir se faltar capacidade, ou começar com o Opus 4.8 e descer se o custo ou a latência pesarem. Quando a restrição é custo, a Anthropic recomenda o parâmetro effort (aula 5.33) em vez de trocar de modelo: o adaptive thinking ajusta o custo sem mudar o modelo.

> *Sources: docs.claude.com/about-claude/pricing, choosing-a-model; devtoolpicks.com runaway case; Notion + Anthropic prompt-caching case study.*

> **Nota (conferida na documentação):**
>
> - **A tabela de preços parou nos modelos 4.x.** Os preços atuais da página de pricing, por MTok:
>
> | Modelo | Entrada | Saída | Leitura de cache |
> |---|---|---|---|
> | Fable 5.2 | $8 | $40 | $0.20 (0.025x) |
> | Opus 5.5 | $4 | $20 | $0.20 (0.05x) |
> | Opus 5, 4.8, 4.7, 4.6, 4.5 | $5 | $25 | $0.50 |
> | Sonnet 5.5 | $2 | $10 | $0.10 (0.05x) |
> | Sonnet 5 | $2 | $10 | $0.20 |
> | Sonnet 4.6 | $3 | $15 | $0.30 |
> | Haiku 5.5 (prompt de até 100K tokens) | $0.10 | $0.50 | $0.01 |
> | Haiku 5.5 (prompt acima de 100K tokens) | $0.50 | $2.50 | $0.05 |
> | Haiku 4.5 | $1 | $5 | $0.10 |
>
> Então "Opus $5/$25, Sonnet $3/$15, Haiku $1/$5" só vale para a geração 4.x, e a leitura a "0.1x" deixou de ser universal. A Batch API continua com 50% de desconto na entrada e na saída e se combina com o cache.
> - **Tokenizer.** A página de token counting fala em cerca de 30% mais tokens no Claude 4.7+. O guia de migração de modelos dá uma faixa de 1x a 1,35x, conforme o conteúdo, para quem vem do Opus 4.6, do Sonnet 4.6, do Haiku 4.5 ou de modelos mais antigos. O Sonnet 5/5.5 e o Haiku 5.5 adotaram o tokenizer novo: cerca de 30% mais tokens que o Sonnet 4.6 e o Haiku 4.5.
> - **Escolha de modelo.** A página "choosing a model" hoje usa o Haiku 5.5 como exemplo do começo econômico (*"Start efficiency-first"*) e diz que *"Most workloads start with Claude Opus 5.5"*. Sobre o effort, a frase é *"Tuning effort is often a better lever than switching models."*

### Recap + references

**Três coisas para lembrar:**

1. **A ordem da auditoria:** primeiro a taxa de acerto do cache (abaixo de 50% é problema de cache), depois as condições de parada (`--max-turns` e `--max-budget-usd` em todo loop de agente), depois a estrutura do prompt. Trocar de modelo é a ÚLTIMA alavanca, quase nunca a primeira.
2. **Preços atuais:** Opus $5/$25, Sonnet $3/$15, Haiku $1/$5 por MTok; leituras de cache a 0.1x do preço base. O Opus 4.7+ usa um tokenizer novo que gera até 35% mais tokens para o mesmo texto: meça de novo se você fez a previsão com contagens de um Opus antigo.
3. **Escolha de modelo documentada:** comece no Haiku e suba, **ou** comece no Opus e desça. Quando a restrição é custo, use o parâmetro effort (aula 5.33) em vez de trocar de modelo: o adaptive thinking mantém a força do modelo e ajusta o custo.

**Referências:**

- Anthropic docs, Pricing (canonical): `docs.claude.com/en/about-claude/pricing`
- Anthropic docs, Choosing a model: `docs.claude.com/en/about-claude/models/choosing-a-model`
- Anthropic docs, Usage and Cost API (Admin API): `docs.claude.com/en/manage-claude/usage-cost-api`
- *Case studies:* Notion, 90% de redução de custo com cache: `claude.com/customers/notion`
- *Case studies:* The $1,800 / 48-hour runaway: `devtoolpicks.com`

---

## Aula 6.44: Demo — Optimize a Multi-Turn Agent for Cost and Context

*Fonte: fotos 27–30 (08:07–08:18). A execução no terminal não foi fotografada: as fotos cobrem só os slides de abertura, o slide com a mudança no código, o slide com os números e o recap. O número 6.44 foi inferido pela sequência e pelo caminho `S06/L06-...` do repositório da demo, que a coloca como a sexta aula da seção.*

> *Section 6 capstone. Watch cache_control turn a 0% hit rate into 99.8%.*

**What you'll see:**

- Um agente de suporte: system prompt + 4 tools + 5 perguntas de usuário
- Fase 1: a execução de base, sem cache
- Fase 2: `cache_control` acrescentado no system prompt e nas tools
- Resultado principal: 44,6% de redução de custo e 99,8% de taxa de acerto do cache

> *Two breakpoints, two lines of config — and almost half the bill disappears.*

### What changes when we add cache_control.

> *Two breakpoints. Same system prompt. Same tools. Different bill.*

**SONNET 4.6 PRICING (verified June 2026):**

| Item | Preço |
|---|---|
| Input | $3.00 / MTok |
| Output | $15.00 / MTok |
| Cache read | $0.30 / MTok (0.1x base = 90% discount) |
| Cache write (5-min) | $3.75 / MTok (1.25x base = 25% premium) |

**WHAT CHANGES IN THE CODE:**

```python
# Baseline:
system = SYSTEM_PROMPT_TEXT           # plain string
tools  = [tool1, tool2, tool3, tool4]

# Cached:
system = [{"type": "text",
           "text": SYSTEM_PROMPT_TEXT,
           "cache_control": {"type": "ephemeral"}}]   # ← breakpoint 1
tools  = [tool1, tool2, tool3, {**tool4,
           "cache_control": {"type": "ephemeral"}}]   # ← breakpoint 2
```

Dois breakpoints, dentro do limite de 4. O system e as tools (~2.500 tokens) são cacheados juntos; a pergunta do usuário (~30 tokens) fica fora do cache, porque muda a cada turno.

> *Now watch what that produces on five back-to-back requests.*

O diagrama abaixo não está nos slides. Ele mostra as duas fases da demo e onde cada turno paga escrita ou leitura de cache:

```mermaid
flowchart LR
    subgraph F1["Fase 1: baseline, sem cache"]
        direction TB
        a1["Turno 1: tools + system + pergunta<br/>preço cheio"] --> a2["Turnos 2–5: tudo de novo<br/>preço cheio"]
    end
    subgraph F2["Fase 2: 2 breakpoints"]
        direction TB
        b1["Turno 1: escreve o prefixo no cache<br/>1.25x: sai MAIS caro que o baseline"] --> b2["Turnos 2–5: lêem o prefixo<br/>0.1x + só a pergunta nova"]
    end
    F1 -- "$0.0441" --> R["44,6% de redução<br/>99,8% de acerto"]
    F2 -- "$0.0245" --> R
```

### What the numbers mean — the audit order in practice.

**WHAT WE JUST WATCHED:**

| Baseline / 5 turns | Cached / 5 turns | Cost reduction | Cache hit rate |
|---|---|---|---|
| **$0.0441** | **$0.0245** | **44.6%** | **99.8%** |

O turno 1 com cache custou **mais** que o turno 1 do baseline: é o prêmio da escrita no cache (1.25x a entrada base, aula 6.40). A economia vem dos turnos 2–5, que lêem do cache a 0.1x do preço base.

**THE L6.43 AUDIT ORDER, APPLIED:** o passo 1, "cache hit rate first", levou esta carga de 0% para 99,8% com dois breakpoints. Como isso escala:

| Sessão | Redução |
|---|---|
| 5 turns (this demo) | 44.6% reduction |
| 50 turns | ~75% reduction (write premium amortized) |
| 500 turns | ~88% reduction (approaching Notion) |
| Notion (documented) | up to 90% reduction (the documented ceiling) |

O prêmio da escrita é um custo fixo pago **uma vez** por breakpoint por janela de 5 minutos; o desconto de 90% na leitura vale para toda requisição seguinte. Sessões mais longas diluem a escrita.

> *Model swap is the LAST lever. Caching is the FIRST — this is "audit cache hit rate first" in practice.*

> **Nota:**
>
> - **"Uma vez por janela de 5 minutos" é impreciso.** Cada leitura renova o TTL sem custo (aula 6.40). Com requisições a menos de 5 minutos uma da outra, a escrita é paga **uma vez só**, na primeira requisição. Ela só volta a ser paga quando a entrada expira por falta de uso.
> - **A ordem dos breakpoints.** O prefixo é montado na ordem tools → system → messages, então o breakpoint "2", na última tool, fica na frente do breakpoint "1", no system. O breakpoint do system já cacheia tools e system juntos. O da última tool só ajuda quando o system muda e as tools não. Os ~2.500 tokens passam do mínimo do Sonnet 4.6, que é de 1.024.
> - **A taxa de acerto não conta a escrita.** Pela fórmula da aula 6.43, `cache_read / (cache_read + uncached_input)`, os tokens escritos no turno 1 ficam fora da conta. Por isso a taxa chega perto de 100% numa sessão em que o primeiro turno não leu nada do cache.
> - **Medição.** A Usage and Cost API tem endpoints novos, `GET /v1/organizations/analytics/usage` e `/cost`, ainda em beta. Os campos separam `uncached_input_tokens`, `cache_read_input_tokens` e as escritas de 5 minutos e de 1 hora. Os relatórios antigos (`usage_report/messages` e `cost_report`) ficaram para datas anteriores a 2026.
> - **Modelos novos.** No Sonnet 5.5 a mesma demo sairia mais barata dos dois lados: $2/$10 por MTok e leitura de cache a $0,10 (0,05x). E o mínimo cacheável cai para 512 tokens.

### Recap + references

**Três coisas para levar:**

1. Dois breakpoints de `cache_control` em conteúdo estável (o system prompt e a última tool) levaram uma carga de 0% para 99,8% de acerto e cortaram 44,6% do custo numa demo de 5 turnos. Com mais turnos, a economia se aproxima dos 90% documentados pela Notion.
2. O turno 1 sempre custa **mais** com cache: é o prêmio de escrita de 1.25x (aula 6.40). A economia está no desconto de 90% das leituras dos turnos seguintes. O cache se paga no **tráfego de leitura**, não numa requisição isolada.
3. Este é o passo "cache hit rate first" da ordem de auditoria da aula 6.43, aplicado: trocar de modelo é a ÚLTIMA alavanca, cache é a PRIMEIRA. A medição diz qual é qual: a Usage API devolve as contagens de `cache_read` e `cache_creation`, e você calcula a taxa de acerto.

**Referências:**

- Anthropic docs, Prompt caching (mechanics): `docs.claude.com/en/docs/build-with-claude/prompt-caching`
- Anthropic docs, Pricing: `docs.claude.com/en/about-claude/pricing`
- Notion case study (90% reduction): `claude.com/customers/notion`
- *Clone and replay:* CCA-F demo repo, `github.com/command0r/CCA-F`, pasta `S06/L06-Optimize-Multi-Turn-Agent/`. *Five sample queries, two Python files — replay every beat on your own machine.*

---

## Mapa do exam guide

Referências ao CCA-F Exam Guide e às aulas das seções anteriores:

| Referência | Tema | Aula(s) |
|---|---|---|
| Domain 5 (15% do exame) | Context Management & Reliability | Seção 6 inteira |
| Task Statement 5.1 | Posicionamento em contexto longo: dados no topo, pergunta no fim | 6.39 |
| Root Cause Bias | *"Claude won't focus on the right content"* → reestruturar o posicionamento, não uma janela maior | 6.39 |
| Root Cause Bias | *"Bill balloons over a long session"* → disciplina de compactação, não um modelo maior (nem menor) | 6.41 |
| Root Cause Bias | *"Claude API is down or slow"* → os padrões do SDK + um caminho de fallback, não retries mais insistentes | 6.42 |
| Root Cause Bias | Custo: *"switch to Haiku"* quase sempre é o primeiro passo errado. Cache primeiro, modelo por último | 6.43, 6.44 |
| Exam bait | O mínimo cacheável por modelo e a armadilha do Haiku (o cache desliga em silêncio abaixo do mínimo) | 6.40, 6.43 |
| Regras que o exame cobra | Não tentar de novo falhas permanentes; 529 ≠ 429; streaming em saídas longas; `service_tier` | 6.42 |
| Comportamento de custo "mais distintivo" | Thinking dos turnos anteriores preservado (e cobrado) no Opus 4.5+ e no Sonnet 4.6+ | 6.41 |
| Seção 5: lecture 5.31 | O estável no `system`, o desta requisição no `user`. O dado da requisição acima do breakpoint é o bug de cache mais comum | 6.40, 6.43 |
| Seção 5: lecture 5.33 | Effort e adaptive thinking. Reaparecem como a alavanca de custo preferida no lugar de trocar de modelo | 6.41, 6.43 |
| Seção 5: lecture 5.37 | Message Batches: 50% de desconto, que se acumula com o cache | 6.40, 6.43 |
| Seção 4: lecture 4.24 | Hierarquia do `CLAUDE.md`. O da raiz sobrevive à compactação; os de subdiretório voltam sob demanda | 6.41 |
| Seção 4: lecture 4.26 | Rules com `paths:` no frontmatter. Somem no resumo da compactação e voltam quando o arquivo gatilho é lido | 6.41 |
| Seção 4: lecture 4.29 | Claude Code em CI/CD. Jobs de CI sem orçamento são uma das condições de parada que faltam na auditoria de custo | 6.43 |

---
