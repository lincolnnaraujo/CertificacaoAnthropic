# Anthropic Architect Foundations (CCA-F): anotações de aula, Seção 7

> Títulos de slides, código, citações e as opções das questões de exame estão em inglês, como aparecem no curso e no exame. As explicações estão em português.

*Fontes: as 24 fotos de `fotos/`, postas em ordem pelo `DateTimeOriginal` do EXIF (02/12/2026, das 16:48 às 18:02). A ordem bate com os nomes dos arquivos. Entre a foto 11 (17:12) e a foto 12 (17:22) há 10 minutos sem fotos, dentro da aula 7.47. Entre a foto 15 (17:31) e a foto 16 (17:43) há 12 minutos, no intervalo entre as aulas 7.47 e 7.48. As fotos 12, 13 e 16 têm arquivos menores (cerca de 3 MB, contra 10 a 15 MB das outras), mas o texto está legível. Os "✓" vermelhos desenhados sobre os slides de recap não foram transcritos.*

*As afirmações técnicas dos slides foram conferidas em 02/12/2026. Na documentação do Claude Code e do Agent SDK (`code.claude.com/docs`), as páginas de permissões e de hooks do Agent SDK e a referência de hooks do Claude Code. Na documentação da Claude API (`platform.claude.com/docs`), a página de prompting best practices e o comportamento dos modelos atuais com `temperature`, thinking e `tool_choice` forçado. Esta seção não traz mecânica nova: muitos pontos já tinham sido conferidos nas anotações das Seções 2 a 6, e as notas abaixo remetem a elas. Onde o slide diverge, há uma **Nota** logo depois.*

---

## Visão geral: Section 7, The Six Scenarios — Full Walkthroughs

> *4 of 6 scenarios appear on any exam. Study all six.*

| # | Aula | Cenário | Fonte |
|---|---|---|---|
| 1 | 7.45 | Scenario 1 — Customer Support Resolution Agent *(this lecture)* | fotos 1–5 |
| 2 | 7.46 | Scenario 2 — Code Generation with Claude Code | fotos 6–10 |
| 3 | 7.47 | Scenario 3 — Multi-Agent Research System | fotos 11–15 |
| 4 | 7.48 | Scenario 4 — Developer Productivity with Claude | fotos 16–20 |
| 5 | 7.49 | Scenarios 5 & 6 — Quick recap (deep-covered in Sections 4 and 5) | fotos 21–24 |

> *Each scenario lecture: setup, architecture, the Root Cause Bias trap, cross-refs. Then quiz.*

*Nenhum slide desta seção cita um número de aula 7.xx. Os números 7.45 a 7.49 foram inferidos pela sequência, que continua a da Seção 6 (a demo da Seção 6 é a 6.44). As aulas dos Cenários 5 e 6 são uma só, a mais curta do curso. Não há fotos do quiz.*

Cada aula de cenário segue o mesmo roteiro de quatro slides:

1. **The stack + how it appears on the exam:** os componentes do cenário e o sinal que permite reconhecê-lo numa questão.
2. **Four pillars:** as quatro decisões de arquitetura, cada uma ligada a uma aula anterior. *No new mechanics — this is the integration.*
3. **The Root Cause Bias trap:** o sintoma como aparece no exame, os quatro distractors e a resposta que corrige a causa.
4. **Recap + cross-references:** três coisas para lembrar e as aulas para rever.

O diagrama abaixo não está nos slides. Ele junta os sinais de reconhecimento das cinco aulas numa decisão: qual cenário a questão descreve?

```mermaid
flowchart TD
    Q["Questão do exame"] --> A{"O que a questão nomeia?"}
    A -->|"get_customer, lookup_order,<br/>process_refund, escalate_to_human<br/>ou a meta de 80%"| S1["Scenario 1<br/>Customer Support Resolution Agent"]
    A -->|"CLAUDE.md, .claude/rules/,<br/>slash commands, plan mode"| S2["Scenario 2<br/>Code Generation with Claude Code"]
    A -->|"coordinator + web_search, document_analysis,<br/>synthesis, report_generation"| S3["Scenario 3<br/>Multi-Agent Research System"]
    A -->|"Agent SDK + Read/Write/Bash/Grep/Glob<br/>+ MCP servers"| S4["Scenario 4<br/>Developer Productivity with Claude"]
    A -->|"claude -p, --output-format json,<br/>--max-turns, --permission-mode dontAsk,<br/>claude-code-action"| S5["Scenario 5<br/>Claude Code for CI/CD"]
    A -->|"tool_use com strict: true, tool_choice forçado,<br/>validation-retry, Message Batches"| S6["Scenario 6<br/>Structured Data Extraction"]
```

A tabela abaixo também não está nos slides. Ela resume as armadilhas de Root Cause Bias das quatro primeiras aulas. Os Cenários 5 e 6 só têm a camada de reconhecimento nesta seção.

| Cenário | Sintoma no exame | Distractor típico (errado) | Correção da causa | Padrão do §15 |
|---|---|---|---|---|
| 1. Customer support | O agente escolhe a tool errada ou escala demais | Classifier layer na frente do agente | Reescrever as **descrições** das tools em tom diretivo | #1 |
| 2. Claude Code | Uma regra em `.claude/rules/` não é seguida | Outra regra, mais enfática | Hook `PreToolUse` que bloqueia | #4 |
| 3. Multi-agent research | Subagents se contradizem ou perdem achados | Memória compartilhada entre subagents | Corrigir a **decomposição** do coordinator | #3 |
| 4. Developer productivity | O agente executa uma ação destrutiva | Proibir no system prompt | Tirar a **capacidade**: escopo de tools + hook | — |

*O §15 é a seção do `CLAUDE.md` do curso com os quatro padrões canônicos de Root Cause Bias. A tabela completa está nas [anotações da Seção 2](../modulo_2_agentic_architecture_and_orchestration/anotacoes_do_modulo.md). O padrão #2 (agente em loop infinito → erros estruturados) não aparece nesta seção. A armadilha do Cenário 4 não tem número no slide.*

---

## Aula 7.45: Scenario 1 — Customer Support Resolution Agent

*Fonte: fotos 1–5 (16:48–17:00). Como nas Seções 5 e 6, a primeira aula não tem slide de "In this lecture": ela abre na visão geral da seção (foto 1), que marca o primeiro item como "(this lecture)".*

### Scenario 1 — Customer Support Resolution Agent

**THE STACK:**

- O Claude Agent SDK como runtime.
- Quatro MCP tools expostas ao agente:
  - `get_customer`: busca o contexto da conta (*look up account context*);
  - `lookup_order`: recupera os detalhes do pedido (*retrieve order details*);
  - `process_refund`: emite reembolsos dentro da política (*issue refunds within policy*);
  - `escalate_to_human`: encaminha para um supervisor (*route to supervisor*).
- Interação por chat em tempo real, sensível à latência.
- Meta: **80% de resolução no primeiro contato** (*first-contact resolution*).

**HOW IT APPEARS ON THE EXAM:** a cadeia de perguntas costuma abrir com o time que já pôs o agente em produção e não está batendo a meta de 80%. Cada pergunta da cadeia traz quatro opções: uma é a resposta certa de Root Cause Bias, e as outras são *workarounds*.

**YOU'VE ALREADY SEEN THIS RUN END-TO-END:** a aula 6.44, a demo que fecha a Seção 6, foi construída sobre exatamente este formato de agente: as mesmas quatro tools, o mesmo padrão de system prompt e os mesmos critérios de escalonamento com exemplos few-shot. A demo mediu **99,8% de acerto do cache** e **44,6% de redução de custo** em 5 turnos. O trabalho da Seção 7 é mostrar os padrões de exame que a demo 6.44 já incorpora. A implementação está no repositório CCA-F, em `S06/L06`.

> *Recognize the four-tool support agent shape on the exam. You've already shipped one.*

As mesmas quatro tools aparecem como o "Agent B" da aula 3.20, o agente com escopo mínimo (veja as [anotações da Seção 3](../modulo_3_toolDesign_and_MCP/anotacoes_do_modulo.md)).

### The canonical architecture — four pillars, all from prior lectures.

> *Each pillar maps to a domain pattern. No new mechanics — this is the integration.*

1. **DIRECTIVE TOOL DESCRIPTIONS (Domain 2).** Cada uma das quatro tools precisa de uma descrição que diga ao Claude **QUANDO** chamá-la, e não só o que ela faz. O tom diretivo (*"Use this when..."*) roteia com confiabilidade. Descrições passivas ficam em 50–80% de acerto no roteamento, segundo a pesquisa sobre skills da aula 4.25, que vale também para MCP tools. **É aqui que mora o Root Cause Bias deste cenário.**
2. **SCOPED `allowed_tools` (Domain 1).** O agente de suporte recebe exatamente as quatro tools do cenário. Nada de `Read`, `Write`, `Bash` ou `Grep`: ele não precisa delas, e elas aumentam o raio de impacto (*blast radius*). É o menor privilégio da aula 3.20.
3. **ESCALATION CRITERIA WITH FEW-SHOT (Domain 4).** O system prompt nomeia os gatilhos de escalonamento (transações acima de US$ 1.000, ação judicial, encerramento de conta, reembolsos fora do padrão) e traz de 3 a 5 exemplos resolvidos de decisões de escalonamento. Segundo o slide, é o Task Statement 5.2 da aula 5.32: critérios de escalonamento com exemplos few-shot no system prompt. A demo 6.44 usa exatamente esse padrão.
4. **PROMPT CACHING (Domain 5).** O system prompt e as definições de tools são estáveis entre um atendimento e outro. `cache_control` na última tool e no bloco do system, como na aula 6.40. A demo 6.44 mostrou 99,8% de acerto do cache e 44,6% de redução de custo neste mesmo formato de agente.

> *Four pillars. All consolidation. The mechanics live in Sections 3, 4, 5, and 6.*

> **Nota (conferida nas anotações anteriores e na documentação):**
>
> - **Os "50–80%" não batem com a aula 4.25.** Nas anotações da Seção 4, o estudo citado (Seleznov, 650 tentativas) mediu 77–87% de ativação para descrições passivas e 100% para diretivas. É um estudo da comunidade sobre skills, não uma medição da Anthropic sobre MCP tools.
> - **O Task Statement 5.2 apareceu na aula 5.31, não na 5.32.** Nas anotações da Seção 5, a frase *"escalation criteria with few-shot live in the system prompt"* (TS 5.2) está na aula 5.31, Prompt Architecture. A aula 5.32 (Few-Shot Examples Done Right) corresponde ao TS 4.2. A numeração 5.x dos task statements é a do Domain 5, embora o slide rotule o pilar como Domain 4.
> - **`allowed_tools` pré-aprova, não restringe.** A própria aula 3.20 separa `tools` (o que o Claude vê) de `allowed_tools` (o que roda sem pedir permissão). A página de permissões do Agent SDK confirma: *"Any other tool not listed in `allowed_tools` is still available to Claude"*. Para o agente ter só as quatro tools, as built-in saem com `tools` ou com `disallowed_tools`, que remove a definição da tool da requisição.
> - **Os dois breakpoints.** Como diz a nota da aula 6.44, o prefixo é montado na ordem tools → system → messages, então o breakpoint do system já cacheia tools e system juntos. O da última tool só ajuda quando o system muda e as tools não.

O diagrama abaixo não está nos slides. Ele mostra onde cada pilar fica no agente:

```mermaid
flowchart LR
    C["Cliente no chat<br/>tempo real"] --> A["Agente no Claude Agent SDK"]
    subgraph P["Prefixo estável, em cache (pilar 4)"]
        direction TB
        T["4 MCP tools com descrições diretivas<br/>'Use this tool when...' (pilar 1)"]
        S["System prompt: gatilhos de escalonamento<br/>+ 3–5 exemplos few-shot (pilar 3)"]
        T --> S
    end
    P -.-> A
    A -->|"só as 4 tools (pilar 2)"| G["get_customer"]
    A --> L["lookup_order"]
    A --> R["process_refund<br/>dentro da política"]
    A --> E["escalate_to_human"]
    E --> H["Supervisor humano<br/>acima de US$ 1.000, ação judicial,<br/>encerramento de conta, reembolso fora do padrão"]
```

### The Root Cause Bias trap for Scenario 1.

> *Tool routing unreliable → fix descriptions, not a classifier layer.*

**THE SYMPTOM ON THE EXAM:**

> *"Your customer support agent built on the Claude Agent SDK is missing the 80% first-contact resolution target. Tickets that should resolve at the first turn — refunds within policy, order status lookups, account updates — are bouncing to escalation because the agent isn't picking the right tool or is over-escalating to a human supervisor. Which architectural change is most likely to fix the root cause?"*

**WHAT THE EXAM USES AS DISTRACTORS:**

- **A.** *Add a classifier layer in front of the agent to pre-route tickets to the correct tool.* ← **WRONG**
- **B.** *Switch to a larger model (Opus over Sonnet) for better reasoning during tool selection.* ← **WRONG**
- **C.** *Add more emphatic instructions to the system prompt ("ALWAYS use lookup_order for order questions").* ← **WRONG**
- **D.** *Lower the temperature to 0 for more deterministic tool selection.* ← **WRONG**

**THE RIGHT ANSWER:** corrigir as **DESCRIÇÕES** das tools. Pelo padrão #1 de Root Cause Bias do `CLAUDE.md` §15, quando o roteamento entre tools não é confiável, a resposta está nas descrições, não numa camada de classificação.

Reescreva a descrição de cada tool em tom **DIRETIVO**:

```text
"Use this tool when the customer asks about an order's status, shipping date, or tracking number..."
```

Junte isso aos critérios de escalonamento com few-shot no system prompt (aula 5.32 / Task Statement 5.2), para o modelo saber quando **ESCALAR** e quando **RESOLVER**.

Empilhar uma camada de classificação é o *workaround*. Corrigir as descrições é a correção da causa. O exame testa essa distinção várias vezes, em cenários diferentes.

> *Tool routing problems are description problems. Almost always.*

> **Nota (conferida na documentação):**
>
> - **Distractor C: a documentação diz o mesmo que o slide.** A página de prompting best practices avisa que os modelos novos respondem mais ao system prompt e que linguagem agressiva provoca excesso de chamadas: *"If your prompts were designed to reduce undertriggering on tools or skills, these models might now overtrigger. The fix is to soften any aggressive language. Where you might have said 'CRITICAL: You MUST use this tool when...,' you can use more normal prompting such as 'Use this tool when...' instead."* O "quando usar" vai na descrição da tool, em tom normal.
> - **Distractor D nem é possível nos modelos atuais.** O Opus 5.5, o Opus 5, o Opus 4.8/4.7, o Sonnet 5 e os Fable 5.x recusam `temperature` com erro 400. O Sonnet 5.5 e o Haiku 5.5 recusam qualquer valor diferente do padrão. Com a versão de API `2026-10-21`, mandar `temperature`, `top_p` ou `top_k` dá 400 em todos os modelos.
> - A anatomia do distractor A (o bug de origem continua, agora há dois sistemas que podem errar) está na aula 3.18, Anti-Pattern: The Classifier Layer. O slide de referências não cita essa aula.

### Recap + cross-references

**Três coisas para lembrar:**

1. Scenario 1 = Agent SDK + quatro tools de suporte + meta de 80% de resolução no primeiro contato. Reconheça o formato no exame por qualquer um dos quatro nomes de tool ou pelo número 80%.
2. Quatro pilares de arquitetura: descrições diretivas das tools, `allowed_tools` com escopo, critérios de escalonamento com few-shot no system prompt e prompt caching no prefixo estável. Os quatro consolidam padrões das seções anteriores.
3. A armadilha de Root Cause Bias: roteamento de tools não confiável → a correção **errada** é *"add a classifier layer"*; a **certa** é *"fix tool descriptions"*. Padrão #1 do `CLAUDE.md` §15. O exame testa essa distinção diretamente no Cenário 1.

**Cross-references:**

- **Domain 2 (tool design):** descrições de tools em tom diretivo; `allowed_tools` com escopo, menor privilégio.
- **Domain 4 (prompt engineering):** L5.32, critérios de escalonamento + few-shot no system prompt (Task Statement 5.2).
- **Domain 5 (cost + context):** L6.40, mecânica do prompt caching; L6.44, a demo com este mesmo formato de agente.
- *Worth re-watching for Scenario 1:* L4.25, skills + descrições diretivas (vale para o roteamento de MCP tools); L6.44, a demo do agente de suporte.

---

## Aula 7.46: Scenario 2 — Code Generation with Claude Code

*Fonte: fotos 6–10 (17:02–17:10).*

> *The Claude Code configuration scenario. Section 4 mechanics, mapped to the exam.*

**Nesta aula:**

- O setup canônico do Cenário 2 e o sinal de reconhecimento
- Os quatro pilares de arquitetura da Seção 4
- A armadilha de Root Cause Bias: rules x hooks
- Referências cruzadas para as aulas da Seção 4 e a demo L4.30

### Scenario 2 — Code Generation with Claude Code

**THE STACK:**

- O Claude Code como runtime (CLI).
- A hierarquia do `CLAUDE.md`: projeto, usuário e aninhados.
- `.claude/rules/` para convenções com escopo de caminho.
- Slash commands + skills em `.claude/skills/`.
- Plan mode x execução direta como postura de permissões.
- Refinamento iterativo quando a saída desvia.

**HOW IT APPEARS ON THE EXAM:** a cadeia de perguntas costuma abrir com um time que usa o Claude Code para gerar código e esbarra em um de três problemas:

1. as convenções do `CLAUDE.md` não estão sendo seguidas;
2. um arquivo de `.claude/rules` não dispara quando deveria;
3. o Claude está fazendo mudanças destrutivas que o time não revisou.

Cada pergunta traz quatro opções, e uma é a resposta certa de Root Cause Bias.

**YOU'VE ALREADY BUILT THIS CONFIGURATION:** a aula 4.30, a demo que fecha a Seção 4, mostrou o antes e o depois de um projeto real de Python + Terraform sendo configurado direito para o Claude Code. Um `CLAUDE.md` inchado foi refatorado em um `CLAUDE.md` enxuto + rules com escopo de caminho + uma skill + um `settings.json` com `defaultMode` plan. É a arquitetura do Cenário 2 em forma de produção. A implementação está no repositório CCA-F, em `S04/L07`. Os padrões de resposta do exame são o resto desta aula.

> *Recognize the Claude Code + CLAUDE.md + slash command signal — that's Scenario 2.*

A POC deste repositório reproduz essa demo: [`poc1.cloudeconfiguration`](../modulo_4_configurations_and_workflows/poc1.cloudeconfiguration/README.md), com `before/` e `after/`.

### Four pillars. All from Section 4. All cross-referenced.

> *This is the configuration architecture good Claude Code teams ship.*

1. **CONFIGURATION HIERARCHY (lectures 4.24 + 4.26).** O `CLAUDE.md` de escopo de projeto vai junto com o repositório e vale para todos. O `CLAUDE.md` de escopo de usuário fica na sua máquina. Os arquivos de `.claude/rules/` tiram do `CLAUDE.md` as convenções de um tópico específico e podem ter escopo de caminho com o campo `paths:`, para só carregar quando um arquivo que casa com o padrão é lido. O exame testa decisões de escopo diretamente: o lugar errado deixa os colegas sem as convenções ou polui o escopo de usuário com regras do time.
2. **REPEATABLE PROCEDURES (lecture 4.25).** Slash commands em `.claude/commands/` para invocações simples. Skills em `.claude/skills/<name>/SKILL.md` para procedimentos com frontmatter, `allowed-tools` e `context: fork` opcional. Desde o Claude Code 2.1.3, commands e skills foram unificados: a mesma invocação `/name`, e as skills acrescentam os controles do frontmatter. O detalhe que o exame cobra: o campo `description` decide a ativação automática, e o tom diretivo (*"ALWAYS use..."*) chega a 100% de ativação, segundo o estudo de Seleznov.
3. **PERMISSION POSTURE (lecture 4.27).** Quatro modos: `default`, `acceptEdits`, `plan` e `bypassPermissions`. O plan mode é o ponto de revisão que o arquiteto usa quando o raio de impacto é alto (código de produção, refatorações em vários arquivos, operações destrutivas). Ponha `defaultMode: plan` em `.claude/settings.json` para impor a disciplina no nível do projeto. Ressalva crítica: o plan mode é imposto por **PROMPT**, não é uma fronteira de segurança. Para impor de verdade, use hooks.
4. **ITERATIVE REFINEMENT (lecture 4.28).** Três técnicas documentadas para quando a saída desvia: exemplos (aponte um arquivo que o Claude possa imitar), testes (escreva primeiro o teste que falha) e entrevistas (deixe o Claude perguntar a você com `AskUserQuestion` antes de escrever qualquer código). O Task Statement 3.5 nomeia as três. A regra de feedback interdependente x independente é cobrada no exame: problemas relacionados vão juntos em uma mensagem; problemas sem relação vão em sequência.

> *Four pillars. The mechanics live in Section 4. This is the integration map.*

> **Nota (conferida nas anotações da Seção 4):** as divergências deste slide já foram conferidas nas notas das aulas 4.25 a 4.27.
>
> - **Hoje são seis modos, não quatro:** `default`, `acceptEdits`, `plan`, `auto`, `dontAsk` e `bypassPermissions`. O `dontAsk` volta no Cenário 5.
> - **O `defaultMode` fica dentro de `permissions`:** `{ "permissions": { "defaultMode": "plan" } }`.
> - **O plan mode bloqueia edições até a aprovação do plano.** A documentação atual do Claude Code diz que *"edits stay blocked until you approve the plan"*, e a do Agent SDK diz que, no plan mode, edições feitas pelas tools de arquivo vão para o callback `canUseTool` *"even when an allow rule matches"*. A lição do exame continua: plan mode serve para revisar antes de executar. O que **precisa** ser garantido vai em regras *deny*, hooks ou na lista de ferramentas.
> - **Commands também aceitam frontmatter.** Um arquivo em `.claude/commands/` aceita o mesmo frontmatter das skills, menos `name` e `paths`. A vantagem da skill é a pasta, que leva arquivos de apoio junto.
> - **Os 100% de ativação** vêm de um estudo da comunidade (Seleznov, fev/2026), não da documentação da Anthropic.

### The Root Cause Bias trap — rules vs hooks.

> *Pattern #4 from CLAUDE.md §15: critical business rule → use a hook, not a prompt.*

**THE SYMPTOM:**

> *"Your team uses Claude Code for Terraform changes. You've written a `.claude/rules/terraform.md` file with `paths: **/*.tf`, containing the rule 'every new .tf file must start with a header comment identifying the team owner.' Despite the rule, Claude continues creating .tf files without the header. The team has tried more emphatic language with no improvement. Which architectural change is most likely to fix the root cause?"*

**WHAT THE EXAM USES AS DISTRACTORS:**

- **A.** *Add another .claude/rules/ file with a stronger phrasing of the same rule.* ← **WRONG** (empilha o *workaround*)
- **B.** *Set defaultMode: plan in settings.json so the team reviews every change.* ← **WRONG** (continua consultivo)
- **C.** *Switch to a larger model (Opus over Sonnet) for better rule-following capability.* ← **WRONG** (não é problema de capacidade do modelo)
- **D.** *Move the rule to project-root CLAUDE.md so it loads on every session start.* ← **WRONG** (continua consultivo)

**THE RIGHT ANSWER:** um hook `PreToolUse` com `if: "Write(**/*.tf)"` que valida o conteúdo do arquivo e sai com código diferente de zero se o cabeçalho estiver faltando. O Claude é obrigado a tentar de novo.

- Rules são **ADVISORY** (consultivas): o Claude *pode* segui-las.
- Hooks são **ENFORCEMENT** (imposição): o Claude *tem* que cumprir.

Pelo padrão #4 de Root Cause Bias do `CLAUDE.md` §15, quando uma regra **PRECISA** ser cumprida, a resposta certa é um hook, não uma instrução no prompt. Empilhar mais rules é o *workaround*. O hook é a correção da causa.

Por baixo há também a pegadinha do `paths:` da aula 4.26: segundo o slide, o `paths:` dispara na **leitura**, não na escrita. Uma rule com escopo de caminho que deveria disparar na criação de um arquivo não dispara, porque o arquivo ainda não existe. A correção com hook contorna isso também.

> *Rules suggest. Hooks enforce. Match the mechanism to the requirement.*

> **Nota (conferida na documentação):**
>
> - **Para bloquear, o hook precisa sair com código 2.** A referência de hooks diz que qualquer outro código é um erro que **não bloqueia**: *"Exit code 1 without valid JSON output is a non-blocking error [...] If your hook is meant to enforce a policy, use `exit 2`."* O "exits non-zero" do slide só funciona com o 2 (ou com um JSON de saída que negue a chamada).
> - **`Write(**/*.tf)` provavelmente nunca casa.** O `if` usa a sintaxe das regras de permissão, e a página de permissões do Agent SDK diz que regras de caminho para arquivos se escrevem como `Edit(path)`, que cobre também o `Write`: *"If you write a path rule as `Write(path)` or `NotebookEdit(path)`, it matches no call and has no effect."* A referência de hooks só dá exemplos com `Edit(...)` e não diz se o `if` aceita `Write(...)`. A forma segura é `"matcher": "Write|Edit"` com `"if": "Edit(**/*.tf)"`. A referência também avisa que o `if` é um filtro de melhor esforço: para um *allow* ou *deny* rígido, use o sistema de permissões. Aqui o hook é a escolha certa porque uma regra de permissão não consegue olhar o conteúdo do arquivo.
> - **A pegadinha do `paths:` diverge da documentação**, como a nota da aula 4.26 já registrou. Segundo a documentação atual, uma rule com `paths` carrega *"when Claude uses the Read, Write, or Edit tool on a matching file"*. Os dois relatos de que ela só dispara na leitura vêm de issues do GitHub. A resposta do exame não muda: a rule é consultiva, e quem bloqueia é o hook.

O diagrama abaixo não está nos slides. Ele compara os dois caminhos da mesma escrita de um arquivo `.tf`:

```mermaid
flowchart TD
    W["Claude vai criar infra/network.tf"] --> R{"Caminho consultivo:<br/>.claude/rules/terraform.md"}
    R -->|"o Claude segue a rule"| OK1["Arquivo com cabeçalho"]
    R -->|"o Claude ignora a rule<br/>(mesmo com texto enfático)"| BAD["Arquivo sem cabeçalho"]
    W --> H{"Caminho imposto:<br/>hook PreToolUse<br/>matcher Write ou Edit,<br/>if Edit(**/*.tf)"}
    H -->|"cabeçalho presente: exit 0"| OK2["Escrita liberada"]
    H -->|"cabeçalho ausente: exit 2<br/>motivo no stderr"| X["Escrita bloqueada"]
    X --> RT["O Claude lê o motivo<br/>e tenta de novo com o cabeçalho"]
    RT --> H
```

### Recap + cross-references

**Três coisas para lembrar:**

1. Scenario 2 = Claude Code + `CLAUDE.md` + slash commands + plan mode. Reconheça o formato no exame por qualquer um desses sinais.
2. Os quatro pilares da Seção 4: hierarquia de configuração (`CLAUDE.md` + rules com escopo de caminho), procedimentos repetíveis (slash commands + skills), postura de permissões (plan mode) e refinamento iterativo (exemplos / testes / entrevistas). Tudo é consolidação de mecânica já ensinada.
3. A armadilha de Root Cause Bias: rules são consultivas, hooks são imposição. Quando uma regra **PRECISA** ser seguida, a resposta é um hook `PreToolUse` com um matcher `if:`, não outra rule nem um system prompt mais enfático. Padrão #4 do `CLAUDE.md` §15.

**Cross-references:**

- **Section 4 (Domain 3), a mecânica:** L4.24, hierarquia e escopo do `CLAUDE.md`; L4.25, slash commands + skills (unificados na 2.1.3); L4.26, rules com escopo de caminho + a pegadinha do *paths-fires-on-Read*; L4.27, plan mode + postura de permissões; L4.28, refinamento iterativo (exemplos, testes, entrevistas).
- *Worth re-watching with exam eyes:* L4.30, a demo com esta mesma configuração de ponta a ponta (repositório CCA-F em `S04/L07`); L4.26, o destaque de Root Cause Bias sobre rules x hooks.

---

## Aula 7.47: Scenario 3 — Multi-Agent Research System

*Fonte: fotos 11–15 (17:12–17:31). Entre a foto 11 (17:12) e a foto 12 (17:22) há 10 minutos sem fotos, dentro da mesma aula.*

> *The coordinator-subagents scenario. Section 2 mechanics + cross-domain integration.*

**Nesta aula:**

- O setup canônico do Cenário 3 e o sinal de reconhecimento
- Os quatro pilares de arquitetura (desenho do coordinator + especialização + isolamento + agregação)
- A armadilha de Root Cause Bias: corrigir a decomposição do coordinator, não criar memória compartilhada
- Referências cruzadas para as aulas multiagente da Seção 2 + o walkthrough do Cenário 3 na L2.13

### Scenario 3 — Multi-Agent Research System

**THE STACK:**

- Um agente coordinator que decompõe a tarefa de pesquisa.
- Quatro subagents especializados:
  - `web_search`: busca fontes na web aberta;
  - `document_analysis`: extrai achados estruturados de cada fonte;
  - `synthesis`: combina os achados numa análise coerente;
  - `report_generation`: formata a entrega final.
- Cada subagent roda em contexto isolado, sem estado compartilhado.
- O coordinator agrega as saídas dos subagents no resultado final.

**HOW IT APPEARS ON THE EXAM:** a cadeia de perguntas costuma abrir com o time que já construiu o sistema e esbarra em um de dois problemas:

1. as saídas dos subagents são inconsistentes ou de baixa qualidade;
2. a síntese final do coordinator deixa de fora informação que os subagents encontraram.

Cada pergunta traz quatro opções, e uma é a resposta certa de Root Cause Bias.

**YOU'VE ALREADY SEEN THE DOMAIN 1 WALKTHROUGH:** a aula 2.13, o walkthrough do Cenário 3 na Seção 2, cobriu a fundo a mecânica do Domain 1: a Task tool para criar subagents, a demo coordinator-subagent, o destaque do Anti-Pattern: Shared Memory e a correção pela Coordinator Decomposition.

Esta aula é a integração **ENTRE DOMÍNIOS**: a mecânica do Domain 1 **MAIS** os padrões de prompting do Domain 4 para isolar subagents (`context: fork` da L4.25) **MAIS** os orçamentos de contexto do Domain 5 por subagent (L6.41).

> *Recognize the four-subagent research stack — that's Scenario 3.*

O walkthrough da Seção 2 está nas [anotações da Seção 2](../modulo_2_agentic_architecture_and_orchestration/anotacoes_do_modulo.md) (aula 2.13), e a [POC 2](../modulo_2_agentic_architecture_and_orchestration/poc2.coordinator_subagents_parallel/README.md) do módulo 2 monta um coordinator com subagents em paralelo.

### Four pillars — across Domains 1, 4, and 5.

> *Each pillar maps to a prior lecture. This is the cross-domain integration.*

1. **COORDINATOR DECOMPOSES, DOESN'T EXECUTE (Domain 1).** O trabalho do coordinator é quebrar a tarefa de pesquisa em chamadas focadas aos subagents, **NÃO** fazer a pesquisa ele mesmo. O system prompt do coordinator nomeia a estratégia de decomposição, e cada subagent recebe uma tarefa estreita e concreta. É o padrão Coordinator Decomposition da L2.09. A qualidade da saída dos subagents depende sobretudo do desenho do coordinator.
2. **SUBAGENT SPECIALIZATION WITH FOCUSED ROLES (Domain 1).** Cada um dos quatro tipos de subagent (busca na web, análise de documentos, síntese, geração de relatório) tem um papel específico e um conjunto estreito de tools. Não dê ferramentas de busca na web ao subagent de síntese. Não dê uma tool de reembolso ao gerador de relatórios. É o `allowed_tools` com escopo da L3.20 aplicado no nível do subagent: menor privilégio por papel.
3. **CONTEXT ISOLATION PER SUBAGENT (Domain 4 + Domain 5).** Cada subagent roda no próprio contexto, sem estado compartilhado entre eles. O mecanismo `context: fork` da L4.25 dá esse isolamento dentro da invocação de uma skill; criar subagents pela tool `Task` dá o mesmo no nível do agente. Sem isolamento, a saída ruidosa de um subagent polui a memória de trabalho do próximo. Com isolamento, cada um recebe um prompt limpo e focado no seu papel.
4. **COORDINATOR-LEVEL AGGREGATION (Domain 1).** O coordinator coleta a saída de cada subagent e sintetiza o resultado final. Os subagents devolvem dados estruturados (`JSON` com achados, citações das fontes e confiança), e a passada final do coordinator raciocina sobre os dados coletados. É aqui que o validation-retry da L5.36 pode entrar, no nível do coordinator, se a saída dos subagents precisar de checagem semântica.

> *Four pillars across three domains. The integration is the architecture.*

> **Nota (conferida nas anotações anteriores e na documentação):**
>
> - **`Task` e `Agent` são a mesma tool.** As anotações da Seção 2 já registraram que os slides usam os dois nomes para a ferramenta que cria subagents. A página de hooks do Agent SDK lista `Agent` entre as built-in tools.
> - **`context: fork` tem duas ressalvas** (nota da aula 4.25): ele inicia um subagent novo, que recebe o conteúdo da skill como prompt e não vê o histórico da sessão; e uma issue do GitHub relata que ele é ignorado quando o próprio usuário chama a skill com `/nome`.
> - **A ligação com a L6.41 é indireta.** Nas anotações da Seção 6, a aula 6.41 trata de crescimento de tokens em vários turnos, `/compact` e spec files, e não fala de subagents. O que se aplica aqui é a ideia de manter enxuto o contexto de cada agente.
> - O pilar 2 repete o ponto da aula 3.20: `allowed_tools` pré-aprova. Quem tira uma tool do alcance do subagent é `tools` ou `disallowed_tools` (veja a nota da aula 7.45).

### The Root Cause Bias trap — coordinator decomposition, not shared memory.

> *Pattern #3 from CLAUDE.md §15: subagent output wrong → fix coordinator, not shared state.*

**THE SYMPTOM:**

> *"Your multi-agent research system has a coordinator and four subagents — `web_search`, `document_analysis`, `synthesis`, and `report_generation`. The synthesis subagent consistently produces analyses that contradict findings from the document_analysis subagent, and the report generation subagent's reports miss key findings from the synthesis subagent. Which architectural change is most likely to fix the root cause?"*

**WHAT THE EXAM USES AS DISTRACTORS:**

- **A.** *Add a shared memory store that all subagents can read and write to during their execution.* ← **WRONG** (Root Cause Bias #3, o Anti-Pattern: Shared Memory canônico)
- **B.** *Increase the context window on each subagent so they can hold more information.* ← **WRONG** (não é problema de janela)
- **C.** *Switch all subagents to a larger model (Opus) for better reasoning quality.* ← **WRONG** (não é problema de capacidade do modelo)
- **D.** *Add a fifth "validator" subagent that runs after each step to verify outputs.* ← **WRONG** (mais subagents sobre a mesma decomposição do coordinator não consertam a coordenação)

**THE RIGHT ANSWER:** corrigir a decomposição de tarefas do coordinator. Pelo padrão #3 de Root Cause Bias do `CLAUDE.md` §15, quando as saídas dos subagents se contradizem ou perdem achados, a causa está **antes**, no jeito como o coordinator dividiu o trabalho, e não **depois**, na comunicação entre subagents.

**Correções concretas no nível do coordinator:**

- A tarefa de cada subagent inclui a **SAÍDA** dos subagents anteriores como **ENTRADA**, passada pelo coordinator, e não por memória compartilhada.
- O subagent de síntese recebe a saída do `document_analysis` como achados estruturados, não como anotações de trabalho brutas.
- A geração de relatório recebe a saída da síntese como análise estruturada, não acesso a todos os passos anteriores.

A memória compartilhada é o *workaround* que parece coordenação, mas na verdade é emaranhamento: o ruído de cada subagent polui o contexto de trabalho de todos os outros. Corrigir a decomposição mantém os subagents isolados e deixa o coordinator orquestrar o fluxo de dados.

> *Subagents talk through the coordinator. Never directly to each other.*

> **Nota:** o distractor B fala em "aumentar a janela de contexto de cada subagent", mas a janela não é um parâmetro que se ajusta: ela vem do modelo. Na aula 6.39, quase todos os modelos atuais já têm 1M de tokens, e a mesma aula mostra por que mais janela não resolve atenção.

O diagrama abaixo não está nos slides. Ele compara o fluxo certo, em que tudo passa pelo coordinator, com o anti-padrão da memória compartilhada:

```mermaid
flowchart TD
    subgraph OK["Certo: hub-and-spoke"]
        direction TB
        C["Coordinator<br/>decompõe e passa os dados"]
        C -->|"tarefa estreita"| WS["web_search"]
        WS -->|"fontes"| C
        C -->|"fontes"| DA["document_analysis"]
        DA -->|"achados estruturados (JSON)"| C
        C -->|"achados estruturados"| SY["synthesis"]
        SY -->|"análise estruturada"| C
        C -->|"análise estruturada"| RG["report_generation"]
        RG -->|"relatório"| C
        C --> V["Validation-retry da L5.36<br/>se precisar de checagem semântica"]
    end
    subgraph NO["Errado: Anti-Pattern: Shared Memory"]
        direction TB
        M[("Memória compartilhada")]
        A1["web_search"] <--> M
        A2["document_analysis"] <--> M
        A3["synthesis"] <--> M
        A4["report_generation"] <--> M
    end
```

### Recap + cross-references

**Três coisas para lembrar:**

1. Scenario 3 = coordinator + quatro subagents especializados (`web_search`, `document_analysis`, `synthesis`, `report_generation`). Reconheça o formato no exame por qualquer um dos nomes de papel dos subagents.
2. Quatro pilares de arquitetura em três domínios: o coordinator decompõe (Domain 1); os subagents se especializam em papéis focados (Domain 1); isolamento de contexto por subagent (Domain 4 + 5); agregação no nível do coordinator (Domain 1).
3. A armadilha de Root Cause Bias: saída de subagent errada → a correção **errada** é *"add shared memory between subagents"*; a **certa** é *"fix coordinator task decomposition"*. Padrão #3 do `CLAUDE.md` §15. Subagents conversam pelo coordinator, nunca diretamente entre si.

**Cross-references:**

- **Section 2 (Domain 1), a mecânica:** L2.05, quando um agente só não basta; L2.06, a Task tool para criar subagents; L2.07, a demo coordinator-subagent; L2.08, Anti-Pattern: Shared Memory; L2.09, Coordinator Decomposition (a correção da causa); L2.13, walkthrough do Cenário 3 (ângulo do Domain 1).
- **Integração entre domínios:** L4.25, skills com `context: fork` para isolar subagents; L5.36, validation-retry no nível do coordinator; L6.41, orçamento de contexto por subagent.
- *Worth re-watching with exam eyes:* L2.13, o walkthrough do Cenário 3 na Seção 2; L2.08, Anti-Pattern: Shared Memory (a armadilha de Root Cause Bias).

---

## Aula 7.48: Scenario 4 — Developer Productivity with Claude

*Fonte: fotos 16–20 (17:43–17:54). Entre a foto 15 (17:31) e a foto 16 (17:43) há 12 minutos sem fotos, na passagem da aula 7.47 para esta.*

> *The Agent SDK + built-in tools + MCP scenario. Distinct from Scenario 2's CLI angle.*

**Nesta aula:**

- O setup canônico do Cenário 4, e como distingui-lo do Cenário 2
- Os quatro pilares de arquitetura (runtime do SDK + superfície de tools + escopo + imposição)
- A armadilha de Root Cause Bias: problemas de capacidade pedem correções de capacidade
- Referências cruzadas para o SDK da Seção 2 + L3.20 + o MCP da Seção 3 + L4.27

### Scenario 4 — Developer Productivity with Claude

**THE STACK:**

- O Claude Agent SDK como runtime programático (Python ou TypeScript: o desenvolvedor escreve código, não comandos de CLI).
- Built-in tools disponíveis ao agente:
  - `Read`: conteúdo de arquivos;
  - `Write`: cria ou modifica arquivos;
  - `Bash`: roda comandos de shell;
  - `Grep`: busca no conteúdo dos arquivos;
  - `Glob`: encontra arquivos por padrão.
- MCP servers compostos para capacidade adicional (GitHub, APIs internas, bancos de dados etc.).
- Fluxos de desenvolvedor: refatoração, depuração, code review, exploração de codebase.

**TWO DEVELOPER SCENARIOS — RECOGNIZE THE DIFFERENCE:**

| | Scenario 2 — Code Generation with Claude Code | Scenario 4 — Developer Productivity with Claude *(this one)* |
|---|---|---|
| **Runtime** | Claude Code CLI (o usuário digita `/commands`) | Claude Agent SDK (o desenvolvedor escreve Python/TS) |
| **Config** | Diretório `.claude/`, `CLAUDE.md`, slash commands | Parâmetros do SDK (`allowed_tools`, hooks etc.) |
| **Recognition signal** | `CLAUDE.md`, slash commands, plan mode | Agent SDK + `Read`/`Write`/`Bash`/`Grep`/`Glob` + MCP servers |

Os dois são *"Claude for developers"*, com ângulos de runtime diferentes.

> *If the question names the SDK and built-in tools — Scenario 4. If it names CLAUDE.md and slash commands — Scenario 2.*

### Four pillars — SDK runtime, tools surface, scoping, enforcement.

> *Each pillar maps to a prior lecture. This is the integration.*

1. **AGENT SDK AS THE RUNTIME (Domain 1).** Python ou TypeScript. Segundo o slide, o desenvolvedor instancia um cliente da Anthropic, configura o agente com system prompt e tools, e o SDK cuida do agentic loop: manda a requisição, recebe blocos `tool_use`, executa as tools, devolve `tool_result` e repete até o `stop_reason` ser `end_turn`. O padrão de agentic loop da Seção 2 **É** a base do Cenário 4.
2. **BUILT-IN TOOLS + MCP COMPOSITION (Domain 1 + Domain 2).** O SDK traz tools built-in de sistema de arquivos e shell: `Read`, `Write`, `Bash`, `Grep` e `Glob`. Cada uma é poderosa. O `Bash`, em especial, é a chave do reino: tudo o que o processo pode fazer, o agente pode fazer. Componha MCP servers para capacidade adicional (MCP do GitHub, de APIs internas, de banco de dados). A superfície combinada é tudo o que o agente consegue tocar. O próximo pilar trata de dar escopo a essa superfície.
3. **SCOPED `allowed_tools` AT THE AGENT LEVEL (Domain 2).** O princípio de menor privilégio da L3.20 aplicado a cada invocação de agente. O agente recebe exatamente as tools de que o fluxo precisa, não a superfície inteira. Um agente de refatoração recebe `Read`, `Write` e `Grep`. Um agente de depuração pode receber também o `Bash`, mas com escopo (uma lista de comandos git permitidos, por exemplo). Um agente de code review recebe `Read` e `Grep`, sem `Write`. A superfície de tools segue o papel.
4. **HOOKS FOR ENFORCEMENT ON DESTRUCTIVE OPERATIONS (Domain 3).** Hooks `PreToolUse` com matchers `if:` bloqueiam por código as operações perigosas: `if: "Bash(rm -rf *)"`, bloqueia; `if: "Bash(git push --force *)"`, bloqueia. O hook roda antes de a tool executar; se ele sair com código diferente de zero, o Claude tem que tentar de novo sem aquela ação. É a mesma distinção entre rules e hooks da L4.26: quando uma ação **PRECISA** ser impedida, é um hook, não uma instrução no prompt.

> *SDK + tools + scoping + enforcement. Four layers. Each one a real architectural decision.*

> **Nota (conferida na documentação e nas anotações anteriores):**
>
> - **No Agent SDK você não escreve o loop nem instancia o cliente da API.** Quem instancia `anthropic.Anthropic()` e trata `tool_use` → `tool_result` até o `end_turn` é o código da Messages API (o agentic loop da Seção 2). O Agent SDK é o Claude Code empacotado como biblioteca: você chama `query(prompt, options)` com `ClaudeAgentOptions`, e o loop roda por dentro. A descrição do slide é a do loop que o SDK executa por você.
> - **As built-in tools não são cinco.** A aula 3.21 lista seis, com o `Edit`, e a página de hooks do Agent SDK cita `Bash`, `Read`, `Write`, `Edit`, `Glob`, `Grep`, `WebFetch`, `Agent` *"and others"*. Para refatorar arquivos que já existem, a tool usual é o `Edit`, não o `Write`.
> - **`allowed_tools` pré-aprova, não restringe** (aula 3.20 e página de permissões do Agent SDK). Os detalhes estão na nota da resposta certa, abaixo.
> - **No SDK, hooks são callbacks.** O formato programático é o da aula 2.10: `HookMatcher(matcher="Bash", hooks=[callback])`, e o callback devolve `permissionDecision: "deny"`. O `HookMatcher` não tem campo `if`. A notação `if:` + `exit 2` do slide é a dos hooks de comando do `.claude/settings.json`, que o SDK também executa quando `setting_sources` inclui `"project"` (o padrão do `query()`). Nesses hooks de comando, só o código 2 bloqueia (veja a nota da aula 7.46).

### The Root Cause Bias trap — capability problems need capability fixes.

> *When an agent takes a destructive action, the cause is in the surface, not the prompt.*

**THE SYMPTOM:**

> *"Your developer productivity agent built on the Claude Agent SDK has `Read`, `Write`, `Bash`, `Grep`, and `Glob` built-in tools and is connected to a GitHub MCP server. During a routine refactoring task, the agent ran `git push --force origin main` and overwrote three teammates' commits. The team wants to prevent this from happening again. Which architectural change is most likely to fix the root cause?"*

**WHAT THE EXAM USES AS DISTRACTORS:**

- **A.** *Add a strong instruction to the system prompt: "NEVER run `git push --force` or any destructive git command."* ← **WRONG** (consultivo; a mesma armadilha da L4.26)
- **B.** *Switch the SDK to plan mode by default so the developer reviews every action before execution.* ← **WRONG** (o plan mode é imposto por prompt, não é fronteira de segurança; L4.27)
- **C.** *Lower temperature to 0 for more deterministic agent behavior.* ← **WRONG** (temperature controla a amostragem, não a capacidade)
- **D.** *Disable extended thinking so the agent doesn't reason itself into destructive actions.* ← **WRONG** (o thinking não é a causa; a capacidade é)

**THE RIGHT ANSWER — A TWO-PART CAPABILITY FIX:**

- **Parte 1:** dar escopo ao `allowed_tools` para excluir o `Bash` de vez, **OU** restringir o `Bash` com uma lista de comandos seguros (por exemplo `Bash(git status)`, `Bash(git diff *)`, `Bash(npm test)`). É o menor privilégio da L3.20 aplicado por agente.
- **Parte 2:** acrescentar um hook `PreToolUse` com matchers `if:` que bloqueia as operações destrutivas mesmo que elas escapem da lista:

```text
if: "Bash(git push --force *)"   → exit 2 (block)
if: "Bash(rm -rf *)"             → exit 2 (block)
if: "Bash(* drop table *)"       → exit 2 (block)
```

O princípio de arquitetura: problemas de capacidade pedem correções de capacidade. Se o agente consegue fazer algo destrutivo, a correção é tirar a **CAPACIDADE**. Dizer ao agente, pelo prompt, para não fazer é consultivo. O plan mode é consultivo. A única camada de imposição é a própria superfície de tools.

> *If the agent shouldn't do it, the agent shouldn't have the capability to do it.*

> **Nota (conferida na documentação):**
>
> - **A Parte 1 não se faz com `allowed_tools` sozinho.** A página de permissões do Agent SDK diz que `allowed_tools=["Read", "Grep"]` só aprova automaticamente essas tools, e que *"Other tools not listed here still exist"*. Para cada metade da Parte 1:
>   - **excluir o `Bash` de vez:** `disallowed_tools=["Bash"]`, que *"removes the tool definition from the request"* (ou deixar o `Bash` fora de `tools`, como na aula 3.20);
>   - **lista de comandos seguros:** `allowed_tools=["Bash(git status)", "Bash(git diff *)", "Bash(npm test)"]` junto com `permission_mode="dontAsk"`. A documentação recomenda exatamente esse par para um agente travado: no `dontAsk`, toda chamada que pediria aprovação é negada.
> - **Para um bloqueio rígido, a documentação prefere uma regra *deny* a um hook.** `disallowed_tools=["Bash(git push --force *)"]` nega as chamadas que casam *"in every permission mode, including `bypassPermissions`"*. A referência de hooks avisa que o `if` é um filtro de melhor esforço e manda usar o sistema de permissões para um *allow* ou *deny* rígido. As duas camadas casam o comando **como está escrito**: `Bash(git push --force *)` não pega `git push -f origin main`. Um hook que lê e interpreta o comando completo cobre essas variações, e é aí que ele vale a pena.
> - **Distractor B.** No Agent SDK, o plan mode manda as edições para o callback `canUseTool` mesmo quando uma regra *allow* casa, e comandos de shell vão para o callback ou para o classificador do modo `auto`. Ele dá revisão, não remove a capacidade, e a lição do slide continua valendo.
> - **Distractores C e D nem existem nos modelos atuais.** Como na nota da aula 7.45, o `temperature` dá 400 no Opus 5.5, no Opus 5, no Opus 4.8/4.7, no Sonnet 5 e nos Fable 5.x. E o thinking do Opus 5.5 não pode ser desligado: `thinking: {type: "disabled"}` dá 400 em qualquer nível de effort. No Sonnet 5.5, o equivalente é `{type: "between_tools"}`.

O diagrama abaixo não está nos slides. Ele mostra a ordem em que o Agent SDK avalia uma chamada de tool, segundo a página de permissões, e onde entra cada parte da correção:

```mermaid
flowchart TD
    T["Claude pede Bash: git push --force origin main"] --> H{"1. Hooks PreToolUse<br/>(Parte 2)"}
    H -->|"deny"| B["Bloqueada<br/>o motivo volta ao modelo"]
    H -->|"passa"| D{"2. Regras deny<br/>disallowed_tools"}
    D -->|"casa: Bash(git push --force *)"| B
    D -->|"não casa"| K{"3. Regras ask"}
    K --> M{"4. Permission mode"}
    M --> A{"5. Regras allow<br/>allowed_tools (Parte 1)"}
    A -->|"casa: Bash(git status),<br/>Bash(git diff *), Bash(npm test)"| E["Executa"]
    A -->|"não casa"| U{"6. canUseTool<br/>(no dontAsk: negada direto)"}
    U -->|"negada"| B
    X["disallowed_tools=['Bash']:<br/>a tool nem aparece para o modelo"] -.-> T
```

### Recap + cross-references

**Três coisas para lembrar:**

1. Scenario 4 = Agent SDK + built-in tools (`Read`, `Write`, `Bash`, `Grep`, `Glob`) + MCP servers. É diferente do Cenário 2, que é o ângulo do Claude Code CLI. Sinal de reconhecimento: SDK + os nomes das cinco built-in tools + MCP.
2. Quatro pilares de arquitetura: runtime do Agent SDK; built-in tools compostas com MCP; `allowed_tools` com escopo por papel de agente (menor privilégio); hooks para impor limites nas operações destrutivas.
3. A armadilha de Root Cause Bias: quando um agente executa uma ação destrutiva, a correção **errada** é *"add a prompt restriction"*; a **certa** é *"scope `allowed_tools` and add `PreToolUse` hooks"*. Problemas de capacidade pedem correções de capacidade. Se o agente não deve fazer algo, ele não deve ter a capacidade de fazer.

**Cross-references:**

- **Section 2 (Domain 1), fundamentos do Agent SDK:** L2.02, o agentic loop; L2.06, a Task tool.
- **Section 3 (Domain 2), tool design + MCP:** L3.20, `allowed_tools` com escopo (menor privilégio); as aulas de MCP da Seção 3, protocolo + demo.
- **Section 4 (Domain 3), imposição:** L4.27, plan mode + a ressalva de ser imposto por prompt; L4.26, rules x hooks (o padrão de imposição).
- *Worth re-watching with exam eyes:* L3.20, menor privilégio como correção da causa nos problemas de capacidade; L4.27, por que o plan mode **NÃO** é uma fronteira de segurança.

---

## Aula 7.49: Scenarios 5 & 6 — Quick Recap

*Fonte: fotos 21–24 (17:56–18:02).*

> *The shortest lecture in the course. Both scenarios already have dedicated deep coverage.*

**Nesta aula:**

- Scenario 5 — Claude Code for CI/CD: recap (cobertura completa na L4.29)
- Scenario 6 — Structured Data Extraction: recap (cobertura completa nas L5.35–5.38)
- Os sinais de reconhecimento de cada um, mais os pontos que o exame mais cobra

> *Recognition layer only. The mechanics live in the prior lectures.*

### Scenario 5 — Claude Code for CI/CD

**THE STACK + RECOGNITION SIGNAL:** o Claude Code em modo headless para trabalho automatizado de CI/CD (review de PR, geração de código em pipelines, jobs agendados). O sinal de reconhecimento são flags específicas do CLI:

| Flag | Para quê |
|---|---|
| `claude -p` | headless, `--print` |
| `--output-format json` | saída estruturada |
| `--json-schema` | saída restrita a um schema |
| `--max-turns` / `--max-budget-usd` | prevenção de custo descontrolado |
| `--permission-mode dontAsk` | endurecimento para CI |
| `--allowedTools "..."` | menor privilégio |

Mais a GitHub Action `anthropics/claude-code-action@v1`.

**THE THREE MOST EXAM-DISTINCTIVE POINTS:**

1. `--max-turns` e `--max-budget-usd` **NÃO TÊM PADRÃO**. Esqueça os dois e a conta se escreve sozinha (o caso dos US$ 1.800 em 48 horas, das aulas L4.29 e L6.43).
2. **CVSS 9.4 "Comment and Control"** (abril de 2026): títulos de PR forjados injetam instruções e exfiltram a API key. A pilha de mitigação: `dontAsk` + `allowedTools` explícito + credenciais OIDC + filtros de ator + **NUNCA** usar `pull_request_target` em PRs não confiáveis.
3. **A pegadinha do glob no Bash: o espaço importa.**

   ```text
   Bash(git diff *)    safe (space before star)
   Bash(git diff*)     UNSAFE (matches git diff-index too)
   ```

*Deep coverage: lecture 4.29.*

> **Nota (conferida nas anotações das Seções 4 e 6):** a nota da aula 4.29 já conferiu estes pontos no CLI e na documentação.
>
> - A documentação do `--max-turns` diz *"No limit by default"*. O `--max-budget-usd` usa uma estimativa feita no cliente, e o gasto pode passar um pouco do teto. As duas flags só valem no modo print (`-p`), como registrou a nota da aula 6.43.
> - O `--json-schema` recebe o schema em JSON, não um caminho de arquivo: `--json-schema "$(cat schema.json)"`.
> - O `--allowedTools` define o que roda **sem pedir permissão**. Para restringir o que existe, a documentação manda usar `--tools`. No `dontAsk`, o que não está na lista é negado, e a lista vira uma *allowlist* exata. A pegadinha do espaço confere com a página de permissões.
> - A vulnerabilidade "Comment and Control" e o CVSS 9.4 não aparecem na documentação da Anthropic: a fonte é o texto citado nas referências da aula 4.29.

### Scenario 6 — Structured Data Extraction

**THE STACK + RECOGNITION SIGNAL:** extração de dados conforme um schema a partir de documentos (contratos, notas fiscais, e-mails, PDFs etc.). O sinal de reconhecimento são recursos específicos da API:

| Recurso | Para quê |
|---|---|
| `tool_use` com `strict: true` | restrito pela gramática |
| `tool_choice` forçado para uma tool | sem a opção de responder em texto |
| JSON Schema como `input_schema` | o contrato |
| Validation-retry com `tool_result` + `is_error=True` | tratamento de erros semânticos |
| Message Batches API para volume | 50% de desconto |

Mais o caso de uso canônico: extrair dados estruturados de documentos em escala.

**THE THREE MOST EXAM-DISTINCTIVE POINTS:**

1. O **Task Statement 4.3** nomeia `tool_use` + JSON Schemas como **A** resposta canônica. O `output_config.format` é a alternativa moderna de produção (GA em novembro de 2025), mas o exame v0.1 é anterior a ele: no exame, `tool_use` é a resposta certa.
2. **A decodificação restrita cuida da SINTAXE, não da SEMÂNTICA.** O validation-retry pega o caso do "lixo sintaticamente perfeito": o Claude devolve a forma certa com valores errados. Um feedback de erro específico num bloco `tool_result` com `is_error=True` faz a extração convergir.
3. **Os resultados de um batch vêm FORA DE ORDEM.** Sempre mapeie por `custom_id`, nunca por índice num array. O padrão de retry em escala de batch é *"build a new batch from the failed `custom_id` subset"*, não *"retry the batch"*.

*Deep coverage: lectures 5.35 (`tool_use`), 5.36 (validation-retry), 5.37 (Batches), 5.38 (the demo).*

> **Nota (conferida na documentação e nas anotações da Seção 5):**
>
> - **O `tool_choice` forçado dá 400 nos modelos mais novos.** Como registrou a nota da aula 5.35, o Opus 5.5, o Sonnet 5.5, os Fable 5.1/5.2 e os Mythos 5.1/5.2 recusam `{"type": "any"}` e `{"type": "tool", ...}`, inclusive em batches e no `count_tokens`. Neles, o padrão vira `tool_choice={"type": "auto"}` + `strict: true` na tool + uma instrução no prompt para chamar a tool, ou então `output_config.format`. A resposta do exame v0.1 continua sendo o `tool_use` forçado.
> - **"GA Nov 2025" é a data do lançamento em beta.** Os structured outputs saíram em novembro de 2025 com o header `structured-outputs-2025-11-13` e o parâmetro `output_format`. Hoje o parâmetro canônico é `output_config.format`, sem header beta (nota da aula 5.35).
> - **Ordem dos batches:** confirmado. A documentação diz que os resultados chegam em qualquer ordem e devem ser associados pelo `custom_id`. A [POC 1 do módulo 5](../modulo_5_promptEngeneering_and_structuredOutput/poc1.extractor/README.pt-BR.md) faz o retry com o erro dentro de um `tool_result` com `is_error: true` e o lote pela Message Batches API.

O diagrama abaixo não está nos slides. Ele junta os três pontos do Cenário 6 num pipeline:

```mermaid
flowchart TD
    D["Documentos<br/>contratos, notas, e-mails, PDFs"] --> Q{"Alguém espera a resposta?"}
    Q -->|"sim"| R["Messages API<br/>tool_use + strict: true<br/>+ tool_choice forçado (exame v0.1)"]
    Q -->|"não"| B["Message Batches API<br/>50% de desconto<br/>um custom_id por documento"]
    R --> V{"Validação semântica<br/>em código"}
    V -->|"ok"| OK["Dado extraído"]
    V -->|"valor errado com a forma certa"| E["tool_result com is_error=True<br/>e o erro específico"]
    E --> R
    B --> M["Resultados fora de ordem:<br/>mapear por custom_id"]
    M --> V2{"Validação semântica"}
    V2 -->|"ok"| OK
    V2 -->|"falhou"| N["Novo batch só com o<br/>subconjunto de custom_id que falhou"]
    N --> B
```

### Recap + cross-references

**Dois cenários. Três coisas cada.**

**SCENARIO 5 — Claude Code for CI/CD:**

- As flags do CLI como sinal de reconhecimento (`-p`, `--output-format`, `--max-turns`, `--max-budget-usd`, `--permission-mode dontAsk`).
- O prompt injection com CVSS 9.4 é real: a pilha de mitigação é a resposta de arquitetura.
- `--max-turns` / `--max-budget-usd` **NÃO** têm padrão: defina os dois toda vez.

**SCENARIO 6 — Structured Data Extraction:**

- `tool_use` + `strict: true` + `tool_choice` forçado = a resposta que o Task Statement 4.3 nomeia.
- A decodificação restrita cuida da sintaxe, não da semântica: o validation-retry cobre a diferença.
- Resultados de batch fora de ordem: mapeie por `custom_id`, nunca por índice.

**Deep coverage:**

- **Scenario 5:** L4.29, Claude Code in CI/CD Pipelines (a aula dedicada, com cobertura completa).
- **Scenario 6:** L5.35, Structured Output via `tool_use`; L5.36, JSON Schemas + Validation-Retry Loops; L5.37, The Message Batches API; L5.38, Demo: Build a Structured Extractor (a síntese).

> *Section 7 is now complete. Next — the Section 7 practice quiz, then we move to Section 8 — exam strategy and the Root Cause Bias.*

---

## Mapa do exam guide

Referências ao CCA-F Exam Guide e às aulas das seções anteriores:

| Referência | Tema | Aula(s) |
|---|---|---|
| Os seis cenários | Quatro dos seis aparecem em qualquer prova; estude os seis | Seção 7 inteira |
| Root Cause Bias #1 (`CLAUDE.md` §15) | *Tool routing unreliable* → corrigir as descrições, não uma classifier layer | 7.45 |
| Root Cause Bias #3 (`CLAUDE.md` §15) | *Subagent output wrong* → corrigir a decomposição do coordinator, não memória compartilhada | 7.47 |
| Root Cause Bias #4 (`CLAUDE.md` §15) | *Critical business rule* → um hook, não uma rule ou um prompt mais enfático | 7.46 |
| Root Cause Bias (sem número) | Ação destrutiva → tirar a capacidade (escopo de tools + hook), não proibir no prompt | 7.48 |
| Task Statement 3.5 | Refinamento iterativo: exemplos, testes, entrevistas; feedback interdependente junto, independente em sequência | 7.46 |
| Task Statement 4.3 | `tool_use` + JSON Schemas como a resposta canônica de extração estruturada | 7.49 |
| Task Statement 5.2 | Critérios de escalonamento com few-shot no system prompt | 7.45 |
| Seção 2: lectures 2.5–2.9, 2.13 | Coordinator e subagents, Task tool, demo, Anti-Pattern: Shared Memory, Coordinator Decomposition, walkthrough do Cenário 3 | 7.47 |
| Seção 2: lecture 2.10 | Hooks `PreToolUse` como callbacks no Agent SDK | 7.48 |
| Seção 3: lectures 3.17–3.18 | Descrições de tools e o Anti-Pattern: The Classifier Layer | 7.45 |
| Seção 3: lecture 3.20 | Menor privilégio por agente: `tools` (o que o Claude vê) x `allowed_tools` (o que roda sem aprovação) | 7.45, 7.47, 7.48 |
| Seção 3: lectures 3.21–3.22 | Built-in tools e MCP servers | 7.48 |
| Seção 4: lectures 4.24–4.28 | Hierarquia do `CLAUDE.md`, skills, rules com `paths:`, plan mode, refinamento iterativo | 7.46, 7.48 |
| Seção 4: lecture 4.29 | Claude Code em CI/CD | 7.49 |
| Seção 4: lecture 4.30 | Demo da configuração do Claude Code (repositório CCA-F `S04/L07`) | 7.46 |
| Seção 5: lectures 5.31–5.32 | System prompt com critérios de escalonamento e exemplos few-shot | 7.45 |
| Seção 5: lectures 5.35–5.38 | `tool_use` estruturado, validation-retry, Message Batches e a demo do extrator | 7.47, 7.49 |
| Seção 6: lectures 6.40, 6.44 | Prompt caching e a demo do agente de suporte (repositório CCA-F `S06/L06`) | 7.45 |

---
