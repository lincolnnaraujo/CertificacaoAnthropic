# Anthropic Architect Foundations (CCA-F): anotações da demo da Seção 3

> Títulos de slides, código e citações estão em inglês, como aparecem no curso e no exame. As explicações estão em português.

*Fontes: as 5 fotos de `fotos/`, postas em ordem pelo `DateTimeOriginal` do EXIF (28/11/2026, das 12:37 às 12:48). O player da Udemy mostra a aula "Demo: Build an MCP Server, Watch Claude Call It", com 8:04 de duração. A primeira foto é de 0:20 e a última de 7:28, e a parte ao vivo no terminal não foi fotografada. Na visão geral da seção, a aula aparece como "Demo: Build an MCP Server + Watch Tool Selection Live" (aula 3.23 nas [anotações do módulo](../anotacoes_do_modulo.md)). O código desta pasta implementa o mesmo padrão e está documentado no [README da POC](README.md).*

---

## Aula 3.23: Demo: Build an MCP Server, Watch Claude Call It

> *One tool, one config, one real GitHub repo as the agent's input.*

**Nesta aula:**

- Como o Claude chama código na sua máquina (a arquitetura)
- As três primitivas do SDK que montam um MCP server
- Como restringir o agente para que ele use **SÓ** a sua tool
- Uma demo ao vivo contra um repositório real do GitHub

### Claude doesn't call your code. Your CLI does.

> *Same flow whether the MCP server runs in-process or in a Docker container.*

```mermaid
sequenceDiagram
    participant S as Your script
    participant C as Claude<br/>on Anthropic API
    participant M as MCP server<br/>in-process OR Docker
    participant E as External system<br/>e.g., GitHub API
    S->>C: 1. prompt
    C-->>S: 2. tool_use block
    S->>M: 3. MCP request
    M->>E: 4. local call
    E-->>M: 5. data
    M-->>S: 6. result
    S->>C: 7. tool result
```

1. **prompt:** o script envia o prompt ao Claude, que roda na API da Anthropic.
2. **tool_use block:** o Claude não executa nada. Ele devolve um bloco `tool_use` dizendo qual tool chamar e com quais argumentos.
3. **MCP request:** o script transforma esse bloco em uma requisição MCP para o servidor.
4. **local call:** o servidor chama o sistema externo, como a API do GitHub.
5. **data:** os dados voltam ao servidor.
6. **result:** o servidor devolve o resultado ao script.
7. **tool result:** o script envia o resultado ao Claude, que continua de onde parou.

> *No webhooks. No reverse callbacks. Your CLI is in the loop on every turn.*

É o mesmo agentic loop da Seção 2: o Claude para com `stop_reason: tool_use`, quem executa é o cliente e o resultado volta como `tool_result`. O MCP só padroniza a conversa entre o cliente e o servidor da tool.

**Na POC:** o *script* é o `agent.py` junto com o CLI do Claude Code, que o SDK roda como subprocesso. O *MCP server* é o `project_stats` in-process (`server.py`). O *sistema externo* é a API do GitHub.

### Three primitives. That's the whole MCP server.

> *Each one does one job. Put them together and you've got a working server.*

1. **`@tool`:** envolve uma função Python com nome, descrição e input schema. Devolve um `SdkMcpTool` que o Claude pode chamar.
2. **`create_sdk_mcp_server(name, tools=[...])`:** agrupa uma ou mais tools em um MCP server in-process. Devolve um objeto de configuração que o SDK sabe hospedar.
3. **`ClaudeAgentOptions(mcp_servers={...})`:** conecta o servidor ao agente. As tools passam a ser chamáveis como `mcp__<server_name>__<tool_name>`.

> *About thirty lines of Python and you've shipped an MCP integration.*

```mermaid
flowchart LR
    F["Função async Python"] -- "1. @tool<br/>name · description · input_schema" --> T["SdkMcpTool"]
    T -- "2. create_sdk_mcp_server<br/>(name, tools=[...])" --> S["Config do MCP server<br/>in-process"]
    S -- "3. ClaudeAgentOptions<br/>(mcp_servers={...})" --> A["Agente vê a tool como<br/>mcp__server_name__tool_name"]
```

**Na POC:**

| Primitiva | Onde está | Resultado |
|---|---|---|
| `@tool` | `server.py`, função `count_files_by_extension` | `SdkMcpTool` com nome, descrição e input schema |
| `create_sdk_mcp_server` | `server.py`, `project_stats_server` | Servidor `project_stats` (`type: "sdk"`) |
| `mcp_servers={...}` | `agent.py`, `mcp_servers={"project_stats": project_stats_server}` | Tool chamável como `mcp__project_stats__count_files_by_extension` |

### Three options that lock the agent to your tool and nothing else

> *Set all three. Each one closes a different hole.*

1. **`tools=[]`:** remove **TODAS** as ferramentas built-in da visão do Claude. Sem Read, sem Bash, sem WebSearch: o Claude nem sabe que elas existem.
2. **`allowed_tools=["mcp__server__tool"]`:** a única MCP tool que o agente pode chamar sem pedir aprovação. *"Everything else gets blocked."*
3. **`permission_mode="bypassPermissions"`:** diz ao SDK que é uma execução por script. Ele confia na configuração de `allowed_tools` e não pede aprovação ao usuário no CLI.

> *All three together. Skip one and the agent finds a hole to walk through.*

> **Nota (conferida no `claude-agent-sdk` 0.2.188 instalado):** o SDK descreve `bypassPermissions` como *"Bypass all permission checks"*: o modo aprova toda chamada de ferramenta, exceto regras explícitas de negação (*deny rules*). Assim, com `bypassPermissions` o `allowed_tools` **não bloqueia** o que estiver fora da lista. O modo que faz o `allowed_tools` funcionar como lista branca é o `dontAsk` (*"Don't prompt for permissions; deny if not pre-approved"*). Na demo, o agente fica preso à tool por causa do `tools=[]`, porque a única ferramenta que sobra é a MCP tool. Para o exame, vale a regra da aula 3.20: `tools` controla o que o Claude **vê** e `allowed_tools` controla o que roda **sem aprovação**.

O diagrama abaixo não está nos slides. Ele mostra o que acontece com uma chamada conforme as três opções.

```mermaid
flowchart TD
    A["Claude quer chamar uma tool"] --> B{"É built-in?"}
    B -- "Sim" --> X["Não acontece:<br/>tools=[] tirou as built-in do contexto"]
    B -- "Não (MCP tool)" --> C{"Está em allowed_tools?"}
    C -- "Sim" --> R["Roda sem pedir aprovação"]
    C -- "Não" --> D{"permission_mode"}
    D -- "bypassPermissions" --> R
    D -- "dontAsk" --> N["Negada"]
    D -- "default" --> P["Fluxo de permissão<br/>(pedido de aprovação)"]
```

**Na POC:** o `agent.py` usa as três opções exatamente como no slide, com `allowed_tools=["mcp__project_stats__count_files_by_extension"]`.

### Recap + references

**Três coisas para lembrar:**

1. O modelo nunca toca a sua máquina. O CLI está no loop: ele lê os blocos `tool_use` da resposta do Claude e executa localmente o código correspondente.
2. Três primitivas montam um servidor: `@tool`, `create_sdk_mcp_server` e `mcp_servers={...}` no `ClaudeAgentOptions`. São cerca de trinta linhas.
3. Três opções restringem o agente: `tools=[]` tira as built-in, `allowed_tools` lista o que é aprovado automaticamente e `permission_mode` deixa o script rodar sem supervisão.

**Referências oficiais:**

- Custom tools (Agent SDK): `docs.claude.com/en/api/agent-sdk/custom-tools`
- Agent SDK, MCP: `docs.claude.com/en/api/agent-sdk/mcp`
- MCP specification: `modelcontextprotocol.io`
- Código da demo: `github.com/command0r/CCA-F/tree/main/S03/L07-MCP-Server-Demo`

---
