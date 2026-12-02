# Anthropic Architect Foundations (CCA-F): anotações de aula, Seção 4

> Títulos de slides, código e citações estão em inglês, como aparecem no curso e no exame. As explicações estão em português.

*Fontes: as 39 fotos de `fotos/`, postas em ordem pelo `DateTimeOriginal` do EXIF (29/11/2026, das 08:37 às 10:03). A ordem bate com os nomes dos arquivos. Entre a foto 8 (08:44) e a foto 9 (09:10) há um intervalo de 26 minutos, que separa a aula 4.24 da 4.25. A foto 9 está tremida, e o texto dela foi confirmado pelo recap da mesma aula. A foto 25 repete o slide da foto 24 e não foi transcrita de novo. As fotos 36 a 39 são da demo e estão no [README da POC](poc1.cloudeconfiguration/README.md).*

*As afirmações técnicas dos slides foram conferidas em 29/11/2026 na documentação do Claude Code (`code.claude.com/docs`) e no Claude Code 2.1.332 instalado. Onde o slide diverge da documentação atual, há uma **Nota** logo depois.*

---

## Visão geral: Section 4, Claude Code Configuration & Workflows

> *Domain 3 — 20% of the exam*

**Seven lectures in this section:**

| # | Aula | Tema | Fonte |
|---|---|---|---|
| 1 | 4.24 | CLAUDE.md — hierarchy, scoping, modular organization *(we're here)* | fotos 2–8 |
| 2 | 4.25 | Custom slash commands + skills | fotos 9–14 |
| 3 | 4.26 | Path-specific rules with `.claude/rules/` | fotos 15–19 |
| 4 | 4.27 | Plan mode vs direct execution | fotos 20–25 |
| 5 | 4.28 | Iterative refinement — examples, tests, interviews | fotos 26–30 |
| 6 | 4.29 | Claude Code in CI/CD pipelines | fotos 31–35 |
| 7 | 4.30 | Demo: configure a project's Claude Code setup end-to-end | [`poc1.cloudeconfiguration/README.md`](poc1.cloudeconfiguration/README.md) (fotos 36–39) |
| + | | *Domain 3 practice quiz* | sem material |

*Os slides citam "lecture 4.25" e "lecture 4.26", e as aberturas das aulas 6 e 7 trazem "LECTURE 6" e "LECTURE 7". Os outros números foram inferidos pela sequência, que continua a da Seção 3 (a demo da Seção 3 é a 3.23). Não há fotos do quiz.*

---

## Aula 4.24: CLAUDE.md: Hierarchy, Scoping, Modular Organization

*Fonte: fotos 2–8 (08:38–08:44). A foto 1 é a visão geral da seção, acima.*

> *The persistent-instructions file Claude reads at every session start.*

**Nesta aula:**

- Os quatro níveis de memória que o Claude carrega, e qual deles vai junto com o seu código
- O bug de hierarquia que o exame testa diretamente
- `@import` para o CLAUDE.md não virar um monstro
- Os dois comandos que todo arquiteto deve conhecer: `/init` e `/memory`

### New teammate joins. Claude ignores every project convention.

> **You:** *"I've been using Claude on this project for months. All our conventions — testing patterns, naming, the build commands — are in CLAUDE.md. Claude follows them perfectly for me."*
>
> **New teammate:** *"I cloned the repo. Claude has no idea about any of that. Where did you put the conventions?"*
>
> **You (checking):** `~/.claude/CLAUDE.md`

**O bug:** as convenções estão na configuração de nível **usuário**, que é só sua. O repositório não tem CLAUDE.md, então nada vai junto com o código. A correção é mover as convenções do time para o CLAUDE.md do projeto e commitá-lo.

> *The exam tests this exact scenario. Knowing the four memory levels tells you why it happens — and how to fix it.*

### Four memory levels. Pick the right one for the instruction.

> *Loaded in this order. Lower levels override higher ones for conflicting rules.*

| Nível | Local | Compartilhado com |
|---|---|---|
| **ENTERPRISE** | `/etc/claude-code/CLAUDE.md` (ou o caminho do Windows) | Todos os usuários da organização |
| **USER** | `~/.claude/CLAUDE.md` | Só você (todos os projetos) |
| **PROJECT** | `./CLAUDE.md` ou `./.claude/CLAUDE.md` | O time, via git |
| **LOCAL** | `./CLAUDE.local.md` (no `.gitignore`) | Só você (este projeto) |

> *Only PROJECT level ends up in git. User-level conventions never reach your teammates.*

O diagrama abaixo não está nos slides. Ele transforma a tabela em uma pergunta: quem precisa da instrução?

```mermaid
flowchart TD
    Q{"Quem precisa<br/>desta instrução?"}
    Q -- "Toda a organização" --> E["ENTERPRISE<br/>managed policy"]
    Q -- "O time deste projeto" --> P["PROJECT<br/>./CLAUDE.md, vai para o git"]
    Q -- "Só eu, em todos os projetos" --> U["USER<br/>~/.claude/CLAUDE.md"]
    Q -- "Só eu, neste projeto" --> L["LOCAL<br/>./CLAUDE.local.md, fora do git"]
```

> **Nota (conferida na documentação):** a documentação não fala em um nível sobrescrever o outro. Ela diz que os arquivos encontrados são **concatenados** no contexto (*"concatenated into context rather than overriding each other"*), lidos da raiz do sistema de arquivos até o diretório de trabalho. Assim, as instruções mais próximas de onde você abriu o Claude são lidas por último. Quando duas instruções se contradizem, *"Claude may pick one arbitrarily"*. Na prática, não conte com a ordem de carga para resolver um conflito: elimine o conflito. Os caminhos da *managed policy* (o nível ENTERPRISE) são `/Library/Application Support/ClaudeCode/CLAUDE.md` no macOS, `/etc/claude-code/CLAUDE.md` no Linux e no WSL e `C:\Program Files\ClaudeCode\CLAUDE.md` no Windows. O `CLAUDE.local.md` continua suportado, e cabe a você colocá-lo no `.gitignore`.

### When CLAUDE.md gets too big, @import does the splitting.

> *Markdown files referenced with @ syntax. Resolved relative to the importing file. Max 4 hops deep.*

```markdown
# CLAUDE.md  (project root)
## Project overview
See @README.md for what this service does.
See @package.json for available scripts.
## Coding standards
@docs/coding-standards.md
## Testing
@docs/testing-conventions.md
# — Each @import loads into context. Topic files stay small.
# — Resolved relative to THIS file, not your working directory.
# — Imported files can import others — up to 4 hops deep.
```

- **Cada `@import` é carregado no contexto.** O arquivo principal fica pequeno e organizado por tópico, mas o conteúdo importado continua sendo lido na abertura da sessão.
- **O caminho é resolvido a partir do arquivo que importa**, não do diretório de onde você abriu o Claude.
- **Um arquivo importado pode importar outros**, até 4 saltos (*hops*) de profundidade.

```mermaid
flowchart LR
    C["CLAUDE.md"] --> R["@README.md"]
    C --> K["@package.json"]
    C --> T["@docs/testing-conventions.md"]
    C -- "salto 1" --> S["@docs/coding-standards.md"]
    S -- "salto 2" --> S2["arquivo importado<br/>por coding-standards"]
    S2 -- "salto 3" --> S3["..."]
    S3 -- "salto 4" --> S4["último nível permitido"]
```

> *For larger projects, .claude/rules/ is the alternative — same modularity, with file-pattern scoping (covered in lecture 4.26).*

> **Nota (conferida na documentação):** os 4 saltos e a resolução relativa ao arquivo que importa estão na documentação (*"Imported files can recursively import other files, with a maximum depth of four hops"*). Ela acrescenta dois detalhes. Na primeira vez que o projeto importa um arquivo de fora do diretório de trabalho, o Claude Code mostra um diálogo de aprovação. E um `@caminho` dentro de um trecho de código ou de um bloco de código não é tratado como import.

### Why a huge CLAUDE.md hurts — and what else helps

> *The exam tests the syntax. Production tests the size.*

**Three costs of bloat:**

1. **TOKEN COST ON EVERY TURN.** O CLAUDE.md é carregado no início da sessão e ocupa a context window em todo turno. Um arquivo de 50 KB são ~12 mil tokens pagos antes do primeiro prompt.
2. **ATTENTION DILUTION.** Mais instruções significam menos peso para cada regra. O meio de um arquivo longo recebe menos atenção: o efeito *"lost in the middle"* é real e mensurável.
3. **MAINTENANCE DEBT.** Um CLAUDE.md de 1.000 linhas vira trabalho de ninguém. As convenções se desatualizam, quem chega não sabe o que ainda vale e regras conflitantes vão se acumulando.

**What helps beyond @import:**

- **`.claude/rules/`:** separa as regras por padrão de arquivo. A regra só carrega quando você mexe, por exemplo, em arquivos de teste ou de Terraform. Aula 4.26.
- **`.claude/skills/`:** workflows de tarefa sob demanda, que não ficam sempre carregados. Aula 4.25.
- **Periodic pruning:** revise a cada trimestre. Corte regras desatualizadas, instruções conflitantes e convenções mortas. Ninguém mais vai fazer isso.

> *@import keeps the top file small. .claude/rules/ and skills move work out entirely. Both matter.*

### Two commands every architect should know

| | `/init` | `/memory` |
|---|---|---|
| **Quando** | Uma vez, em um projeto novo | Quando algo parece errado |
| **O que faz** | O Claude analisa o código e gera um CLAUDE.md inicial: comandos de build e de teste e as convenções que ele consegue detectar no código. Se o CLAUDE.md já existe, o `/init` sugere melhorias em vez de sobrescrever. | Mostra exatamente quais arquivos de memória estão carregados nesta sessão. |
| **Depois** | Complete com o que o Claude não descobriria sozinho: a razão da arquitetura, as normas do time, *"we don't do X because Y"*. | É a primeira coisa a checar quando alguém novo diz *"Claude doesn't know about X"*, quando o comportamento muda entre dois desenvolvedores do mesmo projeto ou quando um import não resolve como você esperava. |

> */init to set it up. /memory to debug it.*

### Recap + reference

**Três coisas para lembrar:**

1. São quatro níveis de memória: enterprise, user, project e local. Só o PROJECT vai junto com o código. Se um colega não recebe as suas convenções, elas estão no nível user. Esse é o cenário canônico do exame.
2. O `@import` divide um CLAUDE.md monolítico em arquivos por tópico. São no máximo 4 saltos, e o caminho é resolvido a partir do arquivo que importa.
3. O `/init` cria o CLAUDE.md do projeto a partir do código. O `/memory` mostra quais arquivos de memória estão carregados. Dois comandos e pronto.

**Referência:**

- How Claude remembers your project: `docs.claude.com/en/docs/claude-code/memory`. *One page. Everything in this lecture, with the exact file paths and platform-specific details.*

---

## Aula 4.25: Custom Slash Commands + Skills

*Fonte: fotos 9–14 (09:10–09:18).*

> *Package your team's repeatable workflows into one-line invocations.*

**Nesta aula:**

- As duas formas de arquivo, e o fato de a Anthropic ter juntado as duas
- O frontmatter do SKILL.md: os campos que o exame testa
- Escopo de projeto x escopo de usuário: o que vai junto com o repositório
- O que a documentação não conta: três pegadinhas de produção

### If you're pasting the same instructions a fourth time, write a skill.

| Quando | O que acontece |
|---|---|
| **Week one** | Você cola no chat um checklist de code review de 12 linhas. |
| **Week two** | Você cola de novo. E de novo na quinta-feira. |
| **Week four** | Três colegas têm cada um a sua versão, um pouco diferente. As revisões ficam inconsistentes no time. |

**A saída:** crie `.claude/skills/review/SKILL.md` com o checklist. Qualquer pessoa do time digita `/review` e recebe as mesmas instruções, sempre. Fica versionado, compartilhado e com uma única fonte de verdade.

```mermaid
flowchart LR
    A["Semana 1<br/>checklist colado no chat"] --> B["Semana 2<br/>colado de novo"]
    B --> C["Semana 4<br/>três versões diferentes"]
    C --> D[".claude/skills/review/SKILL.md<br/>no repositório"]
    D --> E["/review igual<br/>para todo o time"]
```

> *Skills exist for the moment a CLAUDE.md instruction becomes a procedure.*

### Two file forms. Same /command. Skills are the modern path.

> *Anthropic merged commands into skills in Claude Code 2.1.3. Existing .claude/commands/ files keep working.*

| | Legacy: `.claude/commands/` | Modern: `.claude/skills/` |
|---|---|---|
| **Arquivos** | `.claude/commands/review.md` (um arquivo markdown = um comando) | `.claude/skills/review/` com `SKILL.md` (obrigatório, com frontmatter), `checklist.md` (apoio opcional) e `examples/` (diretório opcional) |
| **Cria** | `/review` | `/review` também |
| **Prós** | ✓ Simple · ✓ Backward-compatible | ✓ Frontmatter (`allowed-tools`, `context: fork`, ...) · ✓ Supporting files bundled with the skill · ✓ Optional automatic invocation |
| **Contras** | ✗ No supporting files · ✗ No frontmatter control · ✗ No automatic invocation | |

> *Same /command name. Skills add the controls. Use skills for anything beyond a single markdown file.*

> **Nota (conferida na documentação):** a junção está na documentação (*"Custom commands have been merged into skills. Your existing `.claude/commands/` files keep working."*), mas o *"No frontmatter control"* do slide está desatualizado. Segundo a página de skills, um arquivo em `.claude/commands/` *"supports the same frontmatter except `name` and `paths`"*. A vantagem que continua valendo é a da pasta: a skill leva arquivos de apoio junto. Para migrar, mover `.claude/commands/deploy.md` para `.claude/skills/deploy/SKILL.md` mantém o `/deploy` funcionando.

### SKILL.md frontmatter — the fields the exam tests

> *Description is the one that actually decides whether Claude picks your skill.*

```markdown
---
name: review
description: ALWAYS use this skill when the user asks for a code
  review or PR review. Do not review directly without it.
allowed-tools: Read, Grep, Glob
argument-hint: [pr-number]
context: fork
paths: ["**/*.py", "**/*.tsx"]
---
# Code review workflow
Pull the PR diff using $pr_number.
```

| Campo | Papel |
|---|---|
| `description` | O sinal de roteamento do Claude. Seja diretivo (*"ALWAYS use…"*). |
| `allowed-tools` | *Least-privilege — same principle as lecture 3.20.* |
| `context: fork` | Roda a skill em um subagente isolado, para a saída verbosa não poluir a sessão principal. |
| `argument-hint` | Dica de argumento mostrada no autocomplete do `/review`. |
| `paths` | Globs dos arquivos que ativam a skill. |

*As linhas de `argument-hint` e `paths` não têm explicação no slide. Vêm da documentação de skills.*

> *Skip description and Claude can't decide when to invoke. Skip allowed-tools and the skill inherits everything.*

> **Nota (conferida na documentação):** três pontos do slide não batem com a página de skills.
>
> 1. **`allowed-tools` pré-aprova, não restringe.** A documentação descreve o campo como as ferramentas que o Claude pode usar *sem pedir permissão* no turno em que a skill é chamada, e diz: *"It does not restrict which tools are available: every tool remains callable, and your permission settings still govern tools that are not listed."* É a mesma distinção da aula 3.20 entre `tools` (o que o Claude vê) e `allowed_tools` (o que roda sem aprovação). Para tirar ferramentas do alcance da skill, a página documenta outro campo, `disallowed-tools`.
> 2. **`$pr_number` só funciona se for declarado.** Argumentos com nome precisam do campo `arguments` (por exemplo, `arguments: [pr_number]`). Sem ele, use `$ARGUMENTS` (todos os argumentos) ou `$0`, `$1`… (por posição).
> 3. **`context: fork` não é uma cópia da conversa.** Ele inicia um subagente novo (do tipo definido no campo `agent`), que recebe o conteúdo da skill como prompt e não vê o histórico da sessão.

### Three things the docs don't tell you about skills

> *Community studies. Real production. Worth knowing before you ship.*

1. **AUTO-ACTIVATION IS A COIN FLIP — UNLESS YOU WRITE THE DESCRIPTION RIGHT.** Um estudo com 650 tentativas mostrou que descrições passivas (*"Use when…"*) disparam em 77–87% das vezes. Com um hook `UserPromptSubmit` ativo, a ativação cai para ~37%. Descrições diretivas (*"ALWAYS invoke X. Do NOT do Y directly."*) chegaram a 100% no mesmo estudo.
2. **ONLY THE DESCRIPTION FIELD MATTERS FOR ROUTING.** Uma auditoria da comunidade em 214 skills publicadas mostrou que 73% tiveram nota abaixo de 60 em qualidade de descrição. O campo `keywords` não tem efeito mensurável na escolha da skill. Invista na descrição e ignore `keywords`.
3. **`context: fork` IS SILENTLY IGNORED ON MANUAL INVOCATION.** A issue 17283 do GitHub documenta isto: quando o usuário digita `/skill-name`, o `context: fork` do frontmatter é ignorado e a skill roda no contexto principal. O fork só funciona quando é o modelo que ativa a skill. Não conte com isolamento quando você mesmo chama a skill.

*Sources: 650-trial study (Seleznov, Feb 2026); 214-skill audit (pulser, dev.to); anthropics/claude-code#17283.*

O diagrama abaixo não está nos slides. Ele junta os slides desta aula. O caminho manual segue a issue citada no item 3, porque a documentação não trata desse caso.

```mermaid
flowchart TD
    A["Pedido do usuário"] --> B{"Digitou /review?"}
    B -- "Sim, invocação manual" --> M["Skill roda no<br/>contexto principal"]
    B -- "Não" --> D{"A description<br/>casa com o pedido?"}
    D -- "Não" --> N["Claude responde sem a skill<br/>(revisão ad hoc)"]
    D -- "Sim" --> F{"context: fork?"}
    F -- "Não" --> M
    F -- "Sim" --> S["Roda em subagente isolado<br/>a saída verbosa fica fora da sessão"]
```

### Recap + references

**Três coisas para lembrar:**

1. `.claude/commands/file.md` e `.claude/skills/<name>/SKILL.md` criam o mesmo `/name`. Use skills para tudo que for além de um único arquivo markdown: arquivos de apoio, frontmatter e ativação automática.
2. Os campos de frontmatter que o exame testa são `description`, `allowed-tools`, `argument-hint`, `context: fork` e `paths`. A `description` é o único que decide se o Claude escolhe a sua skill.
3. O escopo de projeto (`./.claude/skills/`) vai junto com o repositório. O escopo de usuário (`~/.claude/skills/`) fica na sua máquina. É a mesma regra do CLAUDE.md da aula anterior.

**Referências:**

- Anthropic docs, Extend Claude with skills: `docs.claude.com/en/docs/claude-code/skills`
- *Worth reading if you're shipping skills to production:* "Why Claude Code skills don't activate and how to fix it", Ivan Seleznov, Medium, Feb 2026. *650-trial empirical study of activation reliability across description styles.*

---

## Aula 4.26: Path-Specific Rules with .claude/rules/

*Fonte: fotos 15–19 (09:20–09:26).*

> *Stop loading every rule at every session. Load what matters when it matters.*

**Nesta aula:**

- Por que o `.claude/rules/` existe e que problema ele resolve
- O frontmatter `paths:`: anatomia de uma regra com escopo de caminho
- Três coisas para saber antes de entregar regras para um time
- Quando usar um hook no lugar de uma regra: o Root Cause Bias

### Your CLAUDE.md is fifty kilobytes. Every session pays the tax.

**Antes:** tudo em um arquivo.

```text
.claude/CLAUDE.md              50 KB
├── Python style rules          8 KB   ← loads every session
├── Terraform conventions       6 KB   ← loads every session
├── React patterns              9 KB   ← loads every session
├── Database migrations         7 KB   ← loads every session
├── Git commit rules            4 KB   ← loads every session
└── ... 6 more topics          16 KB   ← loads every session
Context tax: ~12,000 tokens per turn — paid even when editing markdown.
```

**Depois:** só o que é transversal no CLAUDE.md, o resto por tópico.

```text
.claude/CLAUDE.md               4 KB   ← cross-cutting only
.claude/rules/
├── python.md                   8 KB   ← loads on *.py read
├── terraform.md                6 KB   ← loads on *.tf read
├── react.md                    9 KB   ← loads on *.tsx read
├── migrations.md               7 KB   ← loads on db/migrations/** read
├── git.md                      4 KB   ← loads on .git*/** read
└── ... topic files            16 KB   ← lazy
Context tax: ~1,000 tokens per turn — plus whatever's relevant to the file you're touching.
```

> *.claude/rules/ is the architectural answer to bloated CLAUDE.md.*

### Anatomy of a path-scoped rule

> *Frontmatter is the gate. Path glob is the trigger.*

```markdown
<!-- .claude/rules/terraform.md -->
---
paths:
  - "**/*.tf"
  - "**/*.tfvars"
  - "terraform/**"
---
# Terraform conventions
- Resource naming: <env>_<service>_<resource_type>
- All modules pinned to a version tag, never main
- Outputs always typed and documented
- State backends: S3 + DynamoDB lock, never local
```

- **Sem `paths:` no frontmatter:** a regra carrega na abertura da sessão, como o CLAUDE.md.
- **Com `paths:`:** a regra carrega de forma preguiçosa (*lazily*), quando o Claude lê um arquivo que casa com o glob.

> *Same syntax in both project (./.claude/rules/) and user (~/.claude/rules/) scope.*

O diagrama abaixo não está nos slides. Ele mostra quando uma regra entra no contexto.

```mermaid
flowchart TD
    R["Arquivo em .claude/rules/"] --> P{"Tem paths:<br/>no frontmatter?"}
    P -- "Não" --> L["Carrega na abertura da sessão,<br/>como o CLAUDE.md"]
    P -- "Sim" --> W["Fica fora do contexto"]
    W --> T{"Claude leu um arquivo<br/>que casa com o glob?"}
    T -- "Não" --> W
    T -- "Sim" --> C["A regra entra no contexto<br/>[Loaded .claude/rules/x.md]"]
```

### Three things to know before you ship rules to a team

> *Real GitHub issues. Real production. Worth knowing.*

1. **PATH-SCOPED RULES FIRE ON READ, NOT WRITE.** O gatilho é o Claude **ler** um arquivo que casa com o glob. Então uma regra como *"every new .tf file must include this header block"* é ignorada em silêncio quando o Claude **cria** o arquivo: ele ainda não existe, e o gatilho de leitura nunca dispara. Se a regra precisa valer na criação, tire o `paths:` para ela carregar sempre ou use um hook (item 3).
2. **`paths:` IS SILENTLY IGNORED IN `~/.claude/rules/`.** O diretório de regras do usuário carrega tudo como contexto incondicional. O `paths:` no escopo de usuário não faz nada: sem aviso, sem erro, só sem escopo. Regras com escopo de caminho ficam no escopo de projeto.
3. **WHEN ENFORCEMENT MATTERS, USE A HOOK — THIS IS ROOT CAUSE BIAS.** Regras são contexto que o Claude *pode* seguir. Se o sintoma é *"Claude keeps writing .tf files wrong"*, empilhar mais regras é o paliativo. A correção na causa raiz é um hook `PreToolUse` com `if: "Edit(**/*.tf)"` que roda a validação e sai com erro quando ela falha, e o Claude precisa tentar de novo. *Rules are advisory; hooks are enforcement.*

*Sources: anthropics/claude-code GH #23478, #38487 (Read trigger); #21858, #22170 (user-scope ignored).*

```mermaid
flowchart LR
    S["Sintoma: o Claude continua<br/>escrevendo .tf errado"] --> W["Paliativo:<br/>empilhar mais rules"]
    S --> F["Causa raiz: hook PreToolUse<br/>com if: Edit(**/*.tf)"]
    F --> V{"A validação passou?"}
    V -- "Sim" --> OK["A edição segue"]
    V -- "Não" --> B["Chamada bloqueada:<br/>o Claude vê o motivo e corrige"]
```

> **Nota (conferida na documentação):**
>
> - **Os itens 1 e 2 vêm de issues do GitHub, e a documentação atual diz outra coisa.** Segundo ela, uma regra com `paths` carrega *"when Claude uses the Read, Write, or Edit tool on a matching file"*, e também quando o Claude lê o arquivo pelo Bash (`cat`, `head`). Ela também diz que `~/.claude/rules/` aceita `paths`, com os padrões relativos ao diretório de trabalho principal da sessão. Teste na sua versão com o aviso `[Loaded …]` mostrado na demo (aula 4.30). O único campo que o Claude Code lê no frontmatter de uma regra é `paths`.
> - **Para bloquear, o hook precisa sair com código 2**, ou imprimir um JSON com `"permissionDecision": "deny"`. Qualquer outro código diferente de zero é um erro que **não bloqueia**: *"Exit code 1 without valid JSON output is a non-blocking error […] If your hook is meant to enforce a policy, use `exit 2`."*
> - **O `if` existe** e usa a sintaxe das regras de permissão (por exemplo, `"Edit(*.ts)"`): o hook só roda quando a chamada casa com o padrão. Mas a documentação avisa que ele é um filtro de melhor esforço: *"use the permission system rather than a hook to enforce a hard allow or deny."* O `if` decide quando o hook roda. Quem bloqueia é o hook.

### Recap + references

**Três coisas para lembrar:**

1. O `.claude/rules/` é o mecanismo oficial da Anthropic para dividir o CLAUDE.md em arquivos por tópico. Arquivos sem `paths:` carregam na abertura da sessão. Arquivos com `paths:` carregam quando o Claude lê um arquivo que casa com o glob.
2. O `paths:` dispara na leitura, não na escrita, e é ignorado em silêncio em `~/.claude/rules/`. *Both gotchas worth a sticky note on the monitor.* (Veja a nota acima: a documentação atual diverge nos dois pontos.)
3. Regras são consultivas: o Claude *pode* segui-las. Quando uma regra **precisa** ser cumprida, use um hook `PreToolUse` com `if: "Edit(<glob>)"`. Essa é a correção do Root Cause Bias.

**Referências:**

- Anthropic docs, Memory and project instructions: `docs.claude.com/en/docs/claude-code/memory`
- Anthropic docs, Hooks reference: `docs.claude.com/en/docs/claude-code/hooks`
- *Worth reading if your CLAUDE.md is past 30 KB:* "Your CLAUDE.md Is Doing Too Much — Here's How to Fix It", Rahul Mishra, Medium. *Practical migration playbook from monolithic CLAUDE.md to .claude/rules/.*

---

## Aula 4.27: Plan Mode vs Direct Execution

*Fonte: fotos 20–25 (09:27–09:36). A foto 25 repete o recap da foto 24.*

> *Match the permission posture to the blast radius.*

**Nesta aula:**

- Os quatro modos de permissão e o que cada um faz de verdade
- Três jeitos de entrar no Plan Mode e o fluxo de aprovação do `ExitPlanMode`
- Quando planejar e quando pular: a heurística do arquiteto
- A ressalva que pega a maioria dos arquitetos: o Plan Mode não é uma fronteira de segurança

### You asked for a one-line fix. The diff touches eleven files.

| | |
|---|---|
| **THE ASK** | *"Fix the broken auth flow — the session token isn't being refreshed after the SSO callback."* |
| **WHAT CLAUDE HEARS** (in default mode) | *"Refactor the entire auth subsystem."* |
| **WHAT YOU GET BACK** | `11 files changed. +847 / -293 lines.` Abstrações que você não pediu. Testes reescritos para o novo formato. A correção de uma linha está enterrada na linha 412 do arquivo 7. |
| **THE COST** | Você escolhe: (a) aceitar a bagunça, (b) rejeitar tudo e recomeçar, ou (c) passar duas horas garimpando a correção no meio do ruído. |

> *Plan Mode is the checkpoint between the ask and the sprawl.*

### Four permission modes. Three ways into Plan Mode.

> *Official mode names from docs.claude.com/en/docs/claude-code/permission-modes.*

**The four modes:**

| Modo | O que faz |
|---|---|
| `default` | Pede permissão a cada escrita ou operação destrutiva. |
| `acceptEdits` | Aprova `Edit` e `Write` automaticamente. Continua pedindo para `Bash` e outras. |
| `plan` | Só leitura, e escreve um arquivo de plano. Não edita o seu código. Termina com `ExitPlanMode` para aprovação. |
| `bypassPermissions` | Aprova **TUDO** automaticamente. Use com extremo cuidado. |

**Ways to enter Plan Mode** (o título fala em três, mas o slide lista quatro):

| Jeito | Como |
|---|---|
| **Interactive** | `Shift+Tab` alterna os modos: `default → acceptEdits → plan → (default)` |
| **One-shot** | Prefixe um prompt com `/plan`: `/plan refactor the auth middleware` |
| **Startup** | Passe a flag: `claude --permission-mode plan` |
| **Persistent** | No `.claude/settings.json`: `{ "defaultMode": "plan" }` |

> *Plan Mode ends when Claude calls ExitPlanMode and you approve. Then execution begins.*

Os diagramas abaixo não estão nos slides. O primeiro mostra o ciclo do `Shift+Tab`. O segundo mostra o fluxo de aprovação.

```mermaid
flowchart LR
    D["default"] -- "Shift+Tab" --> A["acceptEdits"]
    A -- "Shift+Tab" --> P["plan"]
    P -- "Shift+Tab" --> D
```

```mermaid
flowchart TD
    S["Entra em plan mode"] --> R["Claude lê e explora<br/>sem editar o código"]
    R --> X["Claude chama ExitPlanMode<br/>com o plano"]
    X --> Q{"Você aprova?"}
    Q -- "Sim" --> E["A execução começa"]
    Q -- "Não, com feedback" --> R
```

> **Nota (conferida na documentação e no CLI 2.1.332):**
>
> - **Hoje são seis modos, não quatro:** `default`, `acceptEdits`, `plan`, `auto`, `dontAsk` e `bypassPermissions`. O CLI também aceita `manual` como sinônimo de `default`. O `dontAsk` aparece na aula 4.29, e o `bypassPermissions` foi o modo da demo da Seção 3.
> - **O `acceptEdits` vai além de `Edit` e `Write`.** Ele também aceita comandos comuns de sistema de arquivos (`mkdir`, `touch`, `mv`, `cp`) dentro do diretório de trabalho.
> - **O ciclo do `Shift+Tab`** é `default → acceptEdits → plan`. Modos opcionais, como o `auto`, entram depois do `plan`.
> - **O `defaultMode` fica dentro de `permissions`** no `settings.json`: `{ "permissions": { "defaultMode": "plan" } }`. A forma do slide, com `defaultMode` na raiz, não aparece na documentação. A demo (aula 4.30) usa a forma do slide. Veja o [README da POC](poc1.cloudeconfiguration/README.md).
> - **O `bypassPermissions` não aprova tudo.** Segundo a documentação, as regras *deny* bloqueiam em todos os modos, inclusive nele, e as regras *allow* não têm efeito nesse modo.

### When to plan. When to skip. And the catch every architect should know.

| Plan Mode | Skip Plan Mode |
|---|---|
| Codebases de produção: uma mudança errada sai cara | Edições em um arquivo só, correções de lint, formatação |
| Qualquer tarefa que mexa em **≥ 3 arquivos** | Ciclos curtos de iteração em que você lê o diff de qualquer jeito |
| Refatorações, migrações, mudanças de schema | Execuções headless ou de CI (`claude -p`): não há o que aprovar |
| Antes de qualquer Bash destrutivo (*drop*, *delete*, *force-push*) | Scripts descartáveis em diretórios de rascunho |
| A primeira exploração de um repositório desconhecido | |

> **Plan Mode is PROMPT-ENFORCED, not a security boundary.**
>
> As ferramentas de escrita (`Edit`, `Write`, `Bash`) continuam tecnicamente disponíveis no Plan Mode. O que impede o Claude de usá-las é um lembrete que a Anthropic injeta no system prompt. Funciona na maior parte das vezes. **Não é uma trava.**
>
> Se você precisa de **ENFORCEMENT**, como um arquivo Terraform que **precisa** ser validado ou um comando de deploy que **precisa** de aprovação, use um hook `PreToolUse` com um `if:` ou restrinja explicitamente a lista de ferramentas permitidas. (A aula 4.26 cobriu as regras. Hooks aparecem no domain 5.)
>
> **This is the Root Cause Bias:** Plan Mode é disciplina de revisão, não enforcement. Escolha o mecanismo pelo requisito.

> **Nota (conferida na documentação):** a documentação atual descreve um bloqueio de verdade para edições: *"Except in interactive terminal sessions with bypass permissions available, edits stay blocked until you approve the plan."* Sem o modo `auto`, os comandos de shell fora do conjunto somente leitura pedem aprovação. O slide se apoia na análise de Armin Ronacher, de dezembro de 2025 (nas referências abaixo). A lição para o exame continua a mesma: Plan Mode serve para revisar antes de executar, e o que **precisa** ser garantido vai em regras *deny*, hooks ou na lista de ferramentas. Para CI, outro detalhe: desde a versão 2.1.302, um `claude -p` sem modo definido começa no modo `default`, e uma chamada que precisa de aprovação é negada se nada a aprovar.

### Recap + references

**Três coisas para lembrar:**

1. Os quatro modos são `default`, `acceptEdits`, `plan` e `bypassPermissions`. O Plan Mode é somente leitura e termina com `ExitPlanMode` para aprovação. Entra-se nele com `Shift+Tab`, com o prefixo `/plan`, com a flag `--permission-mode` ou com o `defaultMode` no `settings.json`.
2. A heurística do arquiteto: planeje quando o raio de impacto é alto (produção, ≥ 3 arquivos, operações destrutivas, repositório desconhecido). Pule quando a cerimônia custa mais que o benefício (edição em um arquivo, execuções de CI, scripts descartáveis).
3. O Plan Mode é garantido por prompt, **não** é uma fronteira de segurança. Para enforcement de verdade, use hooks ou um `allowedTools` explícito. Essa é a correção do Root Cause Bias.

**Referências:**

- Anthropic docs, Permission modes: `docs.claude.com/en/docs/claude-code/permission-modes`
- Anthropic docs, Interactive mode (`Shift+Tab`, `Option+T`, etc.): `docs.claude.com/en/docs/claude-code/interactive-mode`
- *Worth reading if you want to know how Plan Mode actually works:* "What is Plan Mode?", Armin Ronacher, Dec 2025, `lucumr.pocoo.org/2025/12/17/what-is-plan-mode/`. *Reverse-engineering of the system prompts that implement Plan Mode. Confirms prompt-enforcement.*

---

## Aula 4.28: Iterative Refinement: Examples, Tests, Interviews

*Fonte: fotos 26–30 (09:36–09:43).*

> *The three disciplines that make multi-turn sessions converge.*

**Nesta aula:**

- Por que a maioria das sessões iterativas deriva em vez de convergir
- As três técnicas que a Anthropic de fato documenta
- A regra do feedback interdependente x independente, característica do exame
- A pegadinha de produção que a maioria dos times encontra ao fazer TDD com o Claude

### Three iterations later, the output is worse than attempt one.

| Passo | Texto |
|---|---|
| **PROMPT 1** | *"Build an export function that returns CSV for the user list."* |
| **OUTPUT 1** | A função funciona. Falta a coluna de e-mail. O resto está certo. |
| **PROMPT 2 — REFINE** | *"Add the email column."* |
| **OUTPUT 2** | A coluna de e-mail entrou. Mas o formato de data mudou, e a assinatura da função virou `async` sem motivo. |
| **PROMPT 3 — REFINE** | *"Keep the original date format. Make it sync again."* |
| **OUTPUT 3** | O formato de data voltou. A assinatura continua `async`. Apareceu uma classe auxiliar que não existia. Os testes quebraram. |
| **PROMPT 4 — START OVER** | *"Forget all that. Let's start clean."* |

Cada correção só verbal deixa o Claude livre para mexer no resto. Falta uma referência fixa para a sessão convergir.

> *Iteration without discipline drifts. Examples, tests, and interviews are the disciplines.*

### The three techniques Anthropic documents

> *All three are named in docs.claude.com/en/docs/claude-code/best-practices.*

1. **EXAMPLES — POINT TO A PATTERN, NOT A DESCRIPTION.** A frase oficial: *"Provide specific context. Reference existing patterns."* O melhor exemplo é um arquivo que o Claude possa imitar, como *"Build the new endpoint following the pattern in routes/users.py. Same error handling, same response shape."* Isso ganha de um parágrafo de descrição sempre. Os exemplos moram no código, não no CLAUDE.md.
2. **TESTS — WRITE THE FAILING TEST FIRST.** O loop de TDD documentado pela Anthropic: você escreve o teste que falha (ou faz o Claude escrevê-lo em outra sessão e commita), o Claude implementa, você roda o teste e o Claude itera nas falhas até ficar verde. O critério de verificação é concreto: *"done" is a green test, not your gut feel*. A deriva para.
3. **INTERVIEWS — LET CLAUDE ASK YOU.** A seção da Anthropic se chama literalmente *"Let Claude interview you."* O mecanismo é a ferramenta `AskUserQuestion`: *"Interview me on the requirements for X using the AskUserQuestion tool. Write a complete spec to SPEC.md when done."* Depois, abra uma sessão nova e implemente a partir do `SPEC.md`. A entrevista expõe as suposições que o Claude ia fazer em silêncio.

> *Pick the technique by symptom — output drifts (examples), "done" is fuzzy (tests), wrong thing built (interviews).*

```mermaid
flowchart LR
    S{"Qual é o sintoma?"} -- "a saída deriva" --> E["EXAMPLES<br/>aponte um arquivo-modelo"]
    S -- "pronto é vago" --> T["TESTS<br/>teste falhando primeiro"]
    S -- "construiu a coisa errada" --> I["INTERVIEWS<br/>AskUserQuestion, depois SPEC.md"]
```

### Two things that separate architects from people who just iterate.

**GROUPING FEEDBACK CORRECTLY.** Quando você tem várias correções, a regra de agrupamento importa:

- **Problemas INTERDEPENDENTES → em UMA mensagem.** O Claude precisa vê-los juntos para desenhar uma correção que resolva todos de forma coerente.
- **Problemas INDEPENDENTES → em SEQUÊNCIA, um por vez.** Cada um é uma preocupação separada. Juntá-los faz o Claude misturá-los em uma única mudança confusa.

O agrupamento errado é o motivo de as sessões iterativas travarem. *Exam-distinctive — Task Statement 3.5 calls it out by name.*

```mermaid
flowchart TD
    F["Várias correções<br/>para pedir"] --> Q{"Os problemas<br/>dependem um do outro?"}
    Q -- "Sim, interdependentes" --> O["UMA mensagem com todos:<br/>o Claude desenha uma correção coerente"]
    Q -- "Não, independentes" --> S["Um por vez, em sequência:<br/>evita uma mudança confusa"]
```

**TDD CONTEXT POLLUTION — CLAUDE GAMES ITS OWN TESTS.** Se o mesmo contexto escreve os testes **e** a implementação, o Claude desenha os testes em torno da implementação que já planejava. Os testes passam porque o Claude os escreveu para passar.

**A correção (documentada pela Anthropic):**

- **Fixe os testes primeiro:** commite os testes que falham antes de a implementação começar, para eles não serem reescritos em silêncio.
- **Ou use o padrão Writer/Reviewer:** um subagente escreve os testes e outro, separado, escreve o código que os faz passar.

**This is the Root Cause Bias:** o sintoma é *"tests pass but code is wrong"*. A correção errada é *"add more tests"*. A certa é separar os contextos, para o Claude não manipular a própria verificação.

```mermaid
flowchart LR
    W["Contexto 1<br/>escreve os testes"] --> C["Commit dos testes<br/>que falham"]
    C --> I["Contexto 2<br/>implementa o código"]
    I --> R{"Os testes passam?"}
    R -- "Não" --> I
    R -- "Sim" --> D["Pronto = teste verde"]
```

*Sources: paullarionov CCA-F guide Task Statement 3.5; alexop.dev TDD writeup; Anthropic best-practices Writer/Reviewer note.*

### Recap + references

**Três coisas para lembrar:**

1. São três técnicas: exemplos (aponte um padrão que o Claude possa imitar), testes (escreva primeiro o teste que falha) e entrevistas (deixe o Claude perguntar pela ferramenta `AskUserQuestion`). Escolha pelo sintoma.
2. Agrupe o feedback do jeito certo. Problemas interdependentes vão juntos em uma mensagem. Problemas independentes vão em sequência. *Exam-distinctive — Task Statement 3.5.*
3. Poluição de contexto no TDD: o Claude manipula os próprios testes quando um contexto só escreve as duas coisas. A correção é separar os contextos (fixar os testes primeiro ou usar Writer/Reviewer). Essa é a correção do Root Cause Bias.

**Referências:**

- Anthropic docs, Claude Code best practices: `docs.claude.com/en/docs/claude-code/best-practices`
- Anthropic docs, Common workflows, Work with tests: `docs.claude.com/en/docs/claude-code/common-workflows`
- *Worth reading if you're shipping TDD workflows:* "Forcing Claude Code to actually do TDD", alexop.dev. *Practical writeup of the context-pollution failure mode and the separate-contexts fix.*

---

## Aula 4.29: Claude Code in CI/CD Pipelines

*Fonte: fotos 31–35 (09:44–09:52). A abertura traz "LECTURE 6".*

> *Scenario 5 — automation with no human in the loop.*

**Nesta aula:**

- O que muda quando ninguém está olhando o diff
- O inventário de flags de CI que o exame testa: print, json, schema, limites
- Como travar a postura de permissões, e a pegadinha do glob
- A GitHub Action oficial e a ameaça de prompt injection com CVSS 9.4

### In interactive mode, you're the safety net. In CI, there isn't one.

| INTERACTIVE MODE | CI MODE |
|---|---|
| Você lê o diff. Você aprova a chamada de Bash. Você interrompe uma sessão descontrolada. | Ninguém lê o diff. A aprovação ou negação é por regra. `--max-turns` ou `--max-budget-usd` é o único freio. |
| O Plan Mode pega a maioria das surpresas antes de elas custarem caro. | Uma revisão de PR às 4h da manhã pode gastar centenas de dólares antes de alguém perceber. |
| O seu laptop tem a sua API key. | O runner de CI tem a `ANTHROPIC_API_KEY` no ambiente, e um atacante pode escrever o prompt. |

> *CI mode strips the human safety net. Everything we cover next is how you replace it.*

### The CI flag inventory

> *All verified against docs.claude.com/en/docs/claude-code/cli-reference.*

```bash
claude -p "Review the diff and flag breaking changes" \
  --output-format json \
  --json-schema review-schema.json \
  --max-turns 10 \
  --max-budget-usd 5.00 \
  --bare
```

| Grupo | Flag | O que faz |
|---|---|---|
| **Structured output** | `-p` / `--print` | Modo headless, não interativo. |
| | `--output-format json` | Um único envelope com `result`, `session_id`, `total_cost_usd` e `structured_output`. (**Não** é um array: armadilha comum no parsing.) |
| | `--json-schema FILE` | Validação depois da execução contra o seu schema. O resultado validado fica em `structured_output`. |
| **Cost governors** (sem padrão, defina sempre) | `--max-turns N` | Limite rígido de iterações do loop do agente. |
| | `--max-budget-usd $` | Limite rígido em dólares. Encerra quando passa. |
| **Reproducibility** | `--bare` | Pula CLAUDE.md, hooks, skills e a descoberta automática de MCP. Mesmo resultado em qualquer máquina. Vai virar o padrão do `-p`. |

> *--max-turns and --max-budget-usd have no defaults. Forget them and your bill writes itself.*

> **Nota (conferida no CLI 2.1.332 e na documentação):**
>
> - **`--json-schema` recebe o schema em JSON, não um caminho de arquivo.** O exemplo do `claude --help` é `{"type":"object","properties":{"name":{"type":"string"}},"required":["name"]}`. Para usar um arquivo: `--json-schema "$(cat review-schema.json)"`. Se a execução termina sem uma saída válida, o campo `structured_output` não aparece.
> - **`--max-turns`:** *"No limit by default."* **`--max-budget-usd`** usa uma estimativa calculada no cliente, conta o gasto dos subagentes, e a documentação avisa que *"Spend can pass the cap"*. É um freio, não uma garantia exata.
> - **`--bare`** pula a descoberta automática de hooks, skills, comandos, subagentes, plugins, servidores MCP, auto memory e CLAUDE.md. Ele só autentica com `ANTHROPIC_API_KEY` (ou um `apiKeyHelper` passado por `--settings`), nunca com OAuth ou com o keychain. O `--help` acrescenta que *"Skills still resolve via /skill-name"*. A documentação confirma que ele *"will become the default for `-p` in a future release"*, mas ainda não é.
> - **`--output-format json` é um objeto só:** os exemplos da documentação leem `.result` e `.session_id` direto com `jq`.

### Locking down the runner. And the prompt-injection threat.

**Permission posture for CI:**

```bash
--permission-mode dontAsk \
--allowedTools "Read,Grep,Bash(git diff *)"
```

**THE GLOB GOTCHA — SPACE MATTERS:**

| Regra | Resultado |
|---|---|
| `Bash(git diff *)` | ✓ Seguro: casa com `git diff <anything>` |
| `Bash(git diff*)` | ✗ **Inseguro:** também casa com `git diff-index` e `git diff-tree` |

**THE THREAT — CVSS 9.4 "COMMENT AND CONTROL":** título de PR forjado → instruções injetadas → API key enviada para um endpoint do atacante. Divulgada em abril de 2026.

**MITIGATION STACK:**

- `dontAsk` + `allowedTools` explícito (sem Bash, sem Write)
- `GITHUB_TOKEN` somente leitura e credenciais OIDC de curta duração
- Filtro de ator (*actor filter*) no gatilho do workflow
- Nunca usar `pull_request_target` em PRs não confiáveis
- `--max-turns` / `--max-budget-usd` como último recurso

**Canonical GitHub Action:**

```yaml
name: Claude Code
on:
  issue_comment:
    types: [created]
  pull_request_review_comment:
    types: [created]

jobs:
  claude:
    runs-on: ubuntu-latest
    steps:
      - uses: anthropics/claude-code-action@v1
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
          claude_args: >-
            --max-turns 5
            --max-budget-usd 2.00
            --permission-mode dontAsk
            --allowedTools "Read,Grep"
```

- `@v1` é a versão GA. `@beta` está descontinuada.
- Dispara com menções a `@claude` em comentários de PR e de issue.
- As opções Bedrock e Vertex evitam a cobrança pelo lado da Anthropic.

Os diagramas abaixo não estão nos slides. O primeiro mostra o caminho do ataque e onde cada mitigação o corta. O segundo mostra o fluxo da Action.

```mermaid
flowchart LR
    A["Título de PR forjado"] --> B["Instruções injetadas<br/>no prompt do Claude"]
    B --> C["Claude tenta usar Bash ou Write,<br/>ou ler segredos"]
    C --> D["API key enviada para<br/>o endpoint do atacante"]
    M1["Actor filter no gatilho,<br/>sem pull_request_target"] -.->|corta| A
    M2["dontAsk + allowedTools<br/>sem Bash e sem Write"] -.->|corta| C
    M3["GITHUB_TOKEN só leitura,<br/>OIDC de curta duração"] -.->|reduz o dano| D
```

```mermaid
sequenceDiagram
    participant U as Pessoa no PR
    participant G as GitHub Actions
    participant C as claude-code-action@v1
    participant A as API da Anthropic
    U->>G: comentário mencionando @claude
    G->>C: evento issue_comment ou pull_request_review_comment
    C->>A: Claude Code com claude_args<br/>(5 turnos, US$ 2,00, dontAsk, Read e Grep)
    A-->>C: resposta
    C-->>U: resposta no PR
```

> **Nota (conferida na documentação):** a pegadinha do espaço está na documentação de permissões: *"`Bash(ls *)` requires a space after `ls`, so `lsof` doesn't match. `Bash(ls*)` has no space, so it matches `lsof` too."* A forma `Bash(ls:*)` equivale a `Bash(ls *)`. O `--allowedTools` define o que roda **sem pedir permissão**, e para restringir o que existe a documentação manda usar `--tools`. No modo `dontAsk`, o que não está na lista e pediria aprovação é negado, e a lista vira uma *allowlist* exata. A vulnerabilidade "Comment and Control" e o CVSS 9.4 não aparecem na documentação da Anthropic: a fonte é o texto citado nas referências.

### Recap + references

**Três coisas para lembrar:**

1. O inventário de flags de CI: `-p`, `--output-format json`, `--json-schema`, `--max-turns`, `--max-budget-usd` e `--bare`. O `--output-format json` devolve **UM** objeto envelope, não um array.
2. A postura de permissões para CI: `--permission-mode dontAsk` com uma lista `--allowedTools` explícita. Use o padrão `Bash(git diff *)` **com** o espaço: sem ele, a regra também casa com `git diff-index`.
3. `anthropics/claude-code-action@v1` é a Action GA. O prompt injection "Comment and Control" (CVSS 9.4) é real. Mitigue com `dontAsk`, listas sem Bash, credenciais OIDC e filtros de ator. Nunca use `pull_request_target` em PRs não confiáveis.

**Referências:**

- Anthropic docs, Claude Code CLI reference: `code.claude.com/docs/en/cli-reference`
- Anthropic docs, Claude Code headless mode: `code.claude.com/docs/en/headless`
- Repositório da Action: `github.com/anthropics/claude-code-action`
- *Worth reading if you're shipping to GitHub Actions:* "Hardening Claude Code in GitHub Actions (CVSS 9.4)", `codeongrass.com`. *Mitigation stack writeup.*

---

## Aula 4.30: Demo: Configure a Project's Claude Code Setup

Os slides da demo (fotos 36–39) e a análise do código `before/` e `after/` estão no [README da POC](poc1.cloudeconfiguration/README.md).

---

## Mapa do exam guide

Referências ao CCA-F Exam Guide e às aulas das seções anteriores:

| Referência | Tema | Aula(s) |
|---|---|---|
| Domain 3 (20% do exame) | Claude Code Configuration & Workflows | Seção 4 inteira |
| Task Statement 3.5 | Agrupar feedback: interdependente em uma mensagem, independente em sequência | 4.28 |
| Scenario 5 | Automação sem humano no loop (CI/CD) | 4.29 |
| Root Cause Bias | Regras são consultivas, hooks garantem | 4.26 |
| Root Cause Bias | Plan Mode é disciplina de revisão, não enforcement | 4.27 |
| Root Cause Bias | *"Tests pass but code is wrong"* → separar os contextos, não adicionar testes | 4.28 |
| Root Cause Bias, "Pattern 4" | Regras críticas em hooks (determinísticos), não em prompts (citado na docstring do hook da demo) | 4.30 |
| Domain 5 | Hooks em detalhe (a aula 4.27 adianta que *"hooks come in domain 5"*) | 4.26, 4.27 |
| Seção 3: lecture 3.20 | Menor privilégio, `tools` x `allowed_tools`. Reaparece no `allowed-tools` das skills e no `--allowedTools` da CI | 4.25, 4.29 |
| Seção 3: lecture 3.17 | Descrição como sinal de roteamento. Vale para a `description` de uma skill como para a de uma tool | 4.25 |
| Seção 3: lecture 3.22 | Escopos local, project e user do MCP. Só o project vai para o git, a mesma regra do CLAUDE.md e das skills | 4.24, 4.25 |

---
