# POC 1 — Servidor MCP in-process com o Claude Agent SDK

Estudo de caso para a certificação Anthropic sobre **design de ferramentas e integração MCP** (Domain 2). É a demo da aula 3.23, *"Build an MCP Server + Watch Tool Selection Live"*. As anotações dos slides dessa aula estão em [`anotacoes_demo.md`](anotacoes_demo.md).

A POC cria um **servidor MCP** com uma única ferramenta, `count_files_by_extension`, que consulta a API do GitHub e conta os arquivos de um repositório público por extensão. Depois, um agente do [Claude Agent SDK](https://code.claude.com/docs/en/agent-sdk) que **só enxerga essa ferramenta** usa o resultado para dizer que tipo de projeto é aquele.

O exemplo é pequeno de propósito (um servidor, uma tool, uma pergunta) para que cada peça apareça na tela: a definição da tool, o registro do servidor, o escopo de ferramentas do agente e o contrato de retorno, com sucesso e com erro.

---

## O cenário

O usuário roda `python agent.py <owner>/<repo>`, e o agente recebe o prompt:

> *"Analyze the GitHub repo {owner}/{repo}. From the file composition, what kind of project is it?"*

| Etapa | Quem faz | O que acontece |
| ----- | -------- | -------------- |
| 1. Escolher a ferramenta | Claude | Lê a `description` da única tool disponível e a chama com `owner` e `repo` |
| 2. Buscar a árvore de arquivos | Servidor MCP `project_stats` | Chama `GET /repos/{owner}/{repo}/git/trees/{branch}?recursive=1` na API do GitHub |
| 3. Resumir | Servidor MCP | Conta os arquivos por extensão e devolve um JSON com o total e as 10 extensões mais comuns |
| 4. Responder | Claude | Deduz pelo JSON o tipo de projeto (linguagem, framework, infraestrutura…) |

> **Lição central:** um servidor MCP é só um jeito padronizado de **entregar ferramentas** ao Claude. O modelo continua escolhendo pela `description`, como em qualquer tool (aula 3.17). Por isso a descrição de uma MCP tool precisa ganhar das ferramentas built-in quando as duas competem (aula 3.22). Nesta POC, `tools=[]` remove a concorrência. O experimento 1 a traz de volta.

---

## Estrutura

| Arquivo     | Papel |
| ----------- | ----- |
| `server.py` | Define a tool `count_files_by_extension` com o decorator `@tool` e a registra no servidor MCP in-process `project_stats` (`create_sdk_mcp_server`). |
| `agent.py`  | Configura o `ClaudeAgentOptions` com o servidor MCP, remove as ferramentas built-in, executa a consulta com `query()` e imprime cada mensagem com um marcador. |

---

## Como o fluxo funciona

```mermaid
sequenceDiagram
    participant A as agent.py
    participant C as Claude (via Claude Code CLI)
    participant S as MCP server project_stats<br/>(in-process)
    participant G as GitHub REST API
    A->>C: query(prompt, options) com tools=[]
    C->>S: tool_use count_files_by_extension(owner, repo)
    S->>G: GET /repos/owner/repo/git/trees/main?recursive=1
    G-->>S: árvore de arquivos (tree)
    S-->>C: tool_result JSON (total_files, top_10_extensions)
    C-->>A: AssistantMessage com o tipo de projeto
    C-->>A: ResultMessage (turns, cost)
```

Pontos que valem para qualquer integração MCP:

- **In-process x servidor externo.** O `create_sdk_mcp_server` cria um servidor que roda **no mesmo processo Python** do agente (`type: "sdk"`). O SDK o conecta ao CLI do Claude Code por um transporte MCP em memória, sem `.mcp.json`, sem `npx` e sem subprocesso extra. O `.mcp.json` da aula 3.22 descreve o outro caso, um servidor **externo** (stdio) iniciado por `command` + `args`. O `mcp_servers` do `ClaudeAgentOptions` aceita os dois tipos (e também SSE, HTTP ou o caminho de um `.mcp.json`).
- **Nome das MCP tools.** O Claude vê a tool como `mcp__<servidor>__<tool>`, aqui `mcp__project_stats__count_files_by_extension`. Esse é o nome que vai em `allowed_tools` e que aparece em `[TOOL CALL]`. Na POC, a chave em `mcp_servers` e o `name` do servidor são iguais (`project_stats`). Mantenha os dois iguais para não se confundir.
- **`tools=[]` remove todas as ferramentas built-in** (o SDK passa `--tools ""` ao CLI). As MCP tools não são afetadas, então a única opção do Claude é `count_files_by_extension`. É o `tools` → *Availability* da aula 3.20.
- **`max_turns=4` é o disjuntor (circuit breaker).** Um turno chama a tool e outro responde. A folga cobre uma nova tentativa, por exemplo com outro `branch`.

---

## Peça 1 — A tool `count_files_by_extension` (`server.py`)

```python
@tool(
    name="count_files_by_extension",
    description=(
        "Count files in a public GitHub repository, grouped by file extension. "
        "Returns the total file count and the top 10 extensions by count "
        "(e.g., {'.cs': 423, '.cshtml': 187}). Use this for a quick sense of "
        "what languages and file types make up a project."
    ),
    input_schema={
        "type": "object",
        "properties": {
            "owner": {"type": "string", "description": "GitHub username or org (e.g., 'command0r')"},
            "repo": {"type": "string", "description": "Repository name (e.g., 'eShop')"},
            "branch": {"type": "string", "description": "Branch name. Default: 'main'."},
        },
        "required": ["owner", "repo"],
    },
)
async def count_files_by_extension(args): ...

project_stats_server = create_sdk_mcp_server(
    name="project_stats", version="1.0.0", tools=[count_files_by_extension],
)
```

| Campo          | Para que serve |
| -------------- | -------------- |
| `name`         | Identificador da tool dentro do servidor. Com o prefixo do servidor, vira `mcp__project_stats__count_files_by_extension`. |
| `description`  | O que o Claude lê para decidir **se** e **quando** chamar a tool. |
| `input_schema` | JSON Schema da entrada. O SDK **valida os argumentos antes** de chamar a função. Se faltar `owner` ou `repo`, o Claude recebe `Input validation error: ...` sem que o handler rode. |
| handler        | Função `async` que recebe um `dict` com os argumentos e devolve `{"content": [{"type": "text", "text": ...}]}`. |

### A descrição à luz da aula 3.17

| Elemento | Na `description` atual |
| -------- | ---------------------- |
| **Purpose + boundaries** | ✓ Diz o que faz (conta arquivos por extensão) e para que serve (*"quick sense of what languages and file types"*). ✗ Não diz quando **não** usar: a tool não lê o conteúdo dos arquivos e só funciona com repositórios públicos (sem token). |
| **Input formats** | ✓ Está no `input_schema`, com exemplos (`'command0r'`, `'eShop'`) e o padrão de `branch`. |
| **Example queries** | ✗ Não tem. |
| **Edge cases** | ✗ Não menciona o 404 para repositório privado ou branch inexistente, nem o retorno `truncated` em repositórios grandes. |

Basta para a demo, porque não há outra tool competindo. Em um agente com mais ferramentas, os elementos que faltam fariam diferença (experimentos 1 e 2).

### Contrato de sucesso

Exemplo real de retorno para `anthropics/claude-agent-sdk-python` (os números mudam com o repositório):

```json
{
  "isError": false,
  "owner": "anthropics",
  "repo": "claude-agent-sdk-python",
  "branch": "main",
  "total_files": 161,
  "top_10_extensions": {".py": 113, ".yml": 14, ".md": 12, ".sh": 6, ".json": 2,
                        ".gitignore": 2, "(no extension)": 2, ".txt": 2,
                        ".dockerignore": 1, ".js": 1},
  "truncated": false
}
```

Como a contagem é feita:

- Só entram itens do tipo `blob`, ou seja, arquivos. Diretórios (`tree`) e submódulos (`commit`) ficam de fora.
- A extensão é o que vem depois do **último ponto** do nome. Arquivos sem ponto contam como `"(no extension)"`.
- Dotfiles viram a própria "extensão": `.gitignore` aparece como `.gitignore`.
- A contagem diferencia maiúsculas de minúsculas, então `.JPG` e `.jpg` contam separado.
- `truncated: true` indica que o GitHub cortou a árvore. O limite da API para `recursive=1` é de 100.000 itens ou 7 MB, e nesse caso a contagem é parcial.

### Contrato de erro

Os erros seguem os campos da aula 3.19 (`isError`, `errorCategory`, `isRetryable`, `description`):

| Situação | `errorCategory` | `isRetryable` |
| -------- | --------------- | ------------- |
| HTTP 5xx do GitHub | `transient` | `true` |
| HTTP 4xx do GitHub (404, 401, 403, 429…) | `validation` | `false` |
| `URLError` (DNS, conexão recusada, timeout ao conectar) | `transient` | `true` |

Exemplo real, com um branch que não existe:

```json
{
  "isError": true,
  "errorCategory": "validation",
  "isRetryable": false,
  "description": "GitHub API returned 404: Not Found. Tried anthropics/claude-agent-sdk-python@nao-existe."
}
```

A `description` informa **o que foi tentado** (`owner/repo@branch`), e com isso o modelo consegue corrigir o argumento em vez de repetir a chamada igual.

Três detalhes do contrato que valem para estudo:

1. **O erro vai só no texto.** O handler não devolve `"is_error": True` no dict, então no protocolo MCP o resultado chega com `isError: false`, como uma resposta normal. O Claude lê os campos do JSON e entende o erro, mas o cliente, os hooks e os logs não veem a chamada como falha (experimento 4).
2. **A classificação é simplificada.** Todo 4xx vira `validation`, mas nem todo 4xx é erro de entrada. Um 403 ou 429 por limite de requisições é **transitório** (basta esperar). Um 401 por token inválido é de **permissão**. E um 404 pode ser repositório privado sem token, que também é permissão: o GitHub responde 404 para não revelar que o repositório existe (experimento 5).
3. **Outras exceções não são tratadas no handler**, como um timeout durante a leitura da resposta ou um JSON inválido. O SDK as captura e devolve ao Claude um resultado de erro com a mensagem da exceção, sem derrubar o agente. A mensagem, porém, chega sem categoria nem `isRetryable`.

---

## Peça 2 — O agente (`agent.py`)

```python
options = ClaudeAgentOptions(
    system_prompt=(
        "You analyze GitHub repositories using the single tool available to you. "
        "Do NOT ask for clarification — call the tool with the provided repo."
    ),
    model="sonnet",
    mcp_servers={"project_stats": project_stats_server},
    tools=[],
    allowed_tools=["mcp__project_stats__count_files_by_extension"],
    permission_mode="bypassPermissions",
    max_turns=4,
)
```

| Opção | Para que serve |
| ----- | -------------- |
| `system_prompt` | Diz que há uma única tool e proíbe pedir esclarecimento. O script não é interativo, então uma pergunta ao usuário encerraria a execução sem resposta. |
| `model` | Alias `sonnet`. A variável `ANTHROPIC_MODEL` do `.env` **não é usada**. |
| `mcp_servers` | Registra o servidor in-process. A chave (`project_stats`) é o prefixo do nome das tools. |
| `tools=[]` | Tira **todas** as ferramentas built-in do contexto do Claude (*Availability*). |
| `allowed_tools` | Aprova a MCP tool sem pedido de permissão (*Permission*). |
| `permission_mode="bypassPermissions"` | Aprova **qualquer** chamada sem perguntar. Nesta POC, isso torna o `allowed_tools` redundante: ele fica no código para documentar a intenção e passa a ser necessário se você tirar o `bypassPermissions`. |
| `max_turns=4` | Disjuntor do loop. |

> **Atenção — `bypassPermissions` só é seguro aqui porque `tools=[]`.** Sem ferramentas built-in, a única coisa que o agente pode fazer é contar arquivos no GitHub. Se você devolver `Bash`, `Write` ou `Edit` ao agente (experimento 1) e mantiver o `bypassPermissions`, ele passa a executar comandos e alterar arquivos sem pedir aprovação.

---

## Peça 3 — A saída do script (`print_message`)

O `query()` devolve um fluxo assíncrono de mensagens, e o script imprime cada tipo com um marcador:

| Tipo de mensagem | Marcador impresso | Quando aparece |
| ---------------- | ----------------- | -------------- |
| `AssistantMessage` com `TextBlock` | `[CLAUDE]` | Texto do modelo, como a conclusão sobre o tipo de projeto |
| `AssistantMessage` com `ToolUseBlock` | `[TOOL CALL] nome({...})` | Cada chamada de tool, com o nome completo `mcp__...` e os argumentos |
| `UserMessage` com `ToolResultBlock` | `[TOOL RESULT]` | O JSON devolvido pelo servidor MCP, cortado em 600 caracteres |
| `ResultMessage` | `[DONE] turns=... cost=$...` | Fim da execução, com número de turnos e custo |

Formato esperado de uma execução. O `[TOOL RESULT]` é o retorno real mostrado acima. O texto do Claude e o custo são **ilustrativos** e mudam a cada execução.

```
--- Analyzing anthropics/claude-agent-sdk-python ---

[TOOL CALL] mcp__project_stats__count_files_by_extension({"owner": "anthropics", "repo": "claude-agent-sdk-python"})

[TOOL RESULT] {"isError": false, "owner": "anthropics", "repo": "claude-agent-sdk-python", "branch": "main", "total_files": 161, "top_10_extensions": {".py": 113, ".yml": 14, ".md": 12, ...}, "truncated": false}

[CLAUDE] <conclusão: projeto Python, provavelmente uma biblioteca/SDK, com CI em YAML e scripts de shell...>

[DONE] turns=<n>  cost=$<valor>
```

---

## Como executar

Pré-requisitos: ambiente virtual e dependências instalados conforme o [README da raiz](../../README.md). O `../../requirements.txt` inclui o `claude-agent-sdk`, que já traz o CLI do Claude Code embutido, e o `python-dotenv`. A máquina precisa de acesso a `api.github.com`.

De dentro da pasta da POC:

```bash
python agent.py                                    # usa o DEFAULT_REPO definido no script
python agent.py anthropics/claude-agent-sdk-python # analisa outro repositório
```

Ou a partir da raiz do repositório:

```bash
python modulo_3_toolDesign_and_MCP/poc1.mcpserver/agent.py anthropics/claude-agent-sdk-python
```

O `import server` funciona de qualquer pasta, porque o Python põe a pasta do script no `sys.path`. O `.env` da raiz também é encontrado, porque o `load_dotenv()` sobe a partir da pasta do script até achar um `.env`.

> Assim como a POC 2 do módulo 2, **esta POC não tem cliente mock**: toda execução chama o modelo de verdade e consome uso (o custo aparece em `[DONE]`). A chamada ao GitHub não tem custo.

### Variáveis de ambiente

| Variável | Obrigatória? | Efeito |
| -------- | ------------ | ------ |
| `ANTHROPIC_API_KEY` | Não | O CLI do Claude Code roda como subprocesso e herda o ambiente. Com a chave, o uso conta nos créditos da API. Sem ela, o CLI usa o seu **login do Claude Code**. Diferente da POC 2 do módulo 2, este script não verifica a chave nem lê `USE_CLAUDE_LOGIN`. |
| `GITHUB_TOKEN` | Não | Enviado como `Authorization: Bearer`. Sobe o limite da API do GitHub de 60 para 5.000 requisições por hora e permite ler repositórios privados a que o token tem acesso. Defina no `../../.env` da raiz (o `.env.example` já tem a linha) ou só na sessão do terminal. |
| `ANTHROPIC_MODEL` | — | **Não é usada nesta POC.** O modelo é o alias `sonnet`, definido no script. |

O `GITHUB_TOKEN` segue o padrão da aula 3.22: **a configuração fica no código e a credencial fica no ambiente**. O servidor lê o token de `os.environ` no momento da chamada, e o token nunca aparece no código.

```powershell
# Windows (PowerShell) — token só nesta sessão
$env:GITHUB_TOKEN = "<seu token>"; python agent.py anthropics/claude-agent-sdk-python
```

```bash
# Linux / macOS / Git Bash
GITHUB_TOKEN=<seu token> python agent.py anthropics/claude-agent-sdk-python
```

### Mensagens comuns

| Mensagem | O que significa |
| -------- | --------------- |
| `usage: python agent.py <owner>/<repo>` | O argumento não tem a barra entre dono e repositório. |
| `[TOOL RESULT] {"isError": true, "errorCategory": "validation", ... "GitHub API returned 404 ..."}` | O repositório não existe, é privado (e não há `GITHUB_TOKEN` com acesso) ou o branch não é `main`. Muitos repositórios antigos usam `master`. O Claude pode tentar de novo com outro `branch` dentro do `max_turns`. |
| `[TOOL RESULT] {... "GitHub API returned 403 ..."}` ou `429` | Limite de requisições sem token (60 por hora por IP). Defina `GITHUB_TOKEN` ou espere a janela renovar. |
| `[TOOL RESULT] {... "errorCategory": "transient", ... "Network error reaching GitHub ..."}` | Sem acesso de rede a `api.github.com` (proxy, DNS, firewall). |
| `⚠ claude.ai connectors are disabled because ANTHROPIC_API_KEY ... is set` | **Aviso, não erro.** O CLI encontrou a chave da API e ela tem prioridade sobre o login do claude.ai. |
| `UnicodeEncodeError: 'charmap' codec ...` | No Windows, com a saída redirecionada (console de IDE, `\| tee`), o padrão é `cp1252`, e caracteres como `→` na resposta do modelo quebram o `print`. Rode com `python -X utf8 agent.py ...` ou defina `PYTHONUTF8=1`. |

---

## Conceitos cobrados na certificação

Os temas abaixo estão nas [anotações do módulo 3](../anotacoes_do_modulo.md).

- **MCP é o adaptador padrão** entre o Claude e sistemas externos (aula 3.22). Um servidor expõe tools, e o cliente (Claude Code ou Agent SDK) as entrega ao modelo. O servidor pode rodar no mesmo processo (`create_sdk_mcp_server`) ou ser externo (stdio via `.mcp.json`).
- **A `description` é o contrato** (aulas 3.17 e 3.22). Uma MCP tool só é escolhida se a descrição dela for mais convincente que a das alternativas, inclusive as built-in.
- **Escopo de ferramentas** (aula 3.20). `tools` controla o que o Claude **vê** e `allowed_tools` controla o que roda **sem aprovação**. Aqui, `tools=[]` deixa só a MCP tool à vista.
- **Erros estruturados** (aula 3.19): `isError`, `errorCategory`, `isRetryable` e uma `description` que diz o que foi tentado. O MCP também tem o próprio flag `isError` no resultado, que o handler desta POC não usa.
- **Credenciais no ambiente, não no código** (aula 3.22): o `GITHUB_TOKEN` vem de `os.environ`.
- **Disjuntores:** `max_turns` limita o loop, mas não é o que faz a resposta sair certa.

## Experimentos sugeridos

1. **Veja a seleção de ferramentas ao vivo.** Troque `tools=[]` por `tools=["WebFetch"]` e rode de novo. O Claude continua escolhendo a MCP tool ou tenta buscar a página do repositório com `WebFetch`? Depois, reescreva a `description` dizendo quando preferi-la (*"Use this instead of fetching the repo page when..."*) e compare. Evite devolver `Bash` com `bypassPermissions` ativo (veja o aviso da Peça 2).
2. **Complete a descrição com os quatro elementos da aula 3.17.** Acrescente exemplos de consulta e os casos de borda (404 para repositório privado ou branch errado, `truncated` em repositórios grandes) e observe se o Claude passa a lidar melhor com os erros.
3. **Branch diferente de `main`.** Analise um repositório cujo branch padrão é `master`, sem passar `branch`. A tool devolve `validation` com 404. Como o system prompt proíbe pedir esclarecimento, veja se o Claude tenta `branch="master"` dentro do `max_turns=4`.
4. **Erro também no protocolo.** Nos caminhos de erro, devolva `{"content": [...], "is_error": True}` e imprima `block.is_error` no `print_message`. Compare o `ToolResultBlock` antes e depois.
5. **Corrija a classificação dos erros.** Trate 403 e 429 como `transient` com `isRetryable: true` e 401 como `permission`. Compare com a tabela das quatro categorias da aula 3.19.
6. **Duas tools que se sobrepõem.** Adicione ao servidor uma segunda tool, por exemplo `get_repo_languages`, usando `GET /repos/{owner}/{repo}/languages`, com uma descrição vaga parecida com a da primeira. Observe qual o Claude escolhe e aplique *rewrite*, *rename* ou *split* (aula 3.17) até a escolha ficar estável.

---

> **Observação:** como o nome da pasta tem um ponto (`poc1.mcpserver`), ela não pode ser importada como pacote Python. Ela funciona como pasta de scripts, executados diretamente.
