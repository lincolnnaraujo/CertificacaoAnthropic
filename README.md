# Certificação Anthropic — Scripts de Estudo

Repositório pessoal com scripts Python usados nos estudos para a certificação Anthropic, explorando a Claude API através do SDK oficial [`anthropic`](https://pypi.org/project/anthropic/).

## Pré-requisitos

- Python 3.10 ou superior
- Uma chave de API da Anthropic ([gerar chave](https://platform.claude.com/settings/keys))

## Configuração

### 1. Clonar o repositório

```bash
git clone <url-do-repositorio>
cd CertificacaoAnthopic
```

### 2. Criar e ativar o ambiente virtual

**Windows (PowerShell):**

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

**Linux / macOS:**

```bash
python -m venv .venv
source .venv/bin/activate
```

### 3. Instalar as dependências

```bash
pip install -r requirements.txt
```

### 4. Configurar as variáveis de ambiente

Copie o arquivo de exemplo e preencha sua chave:

```bash
cp .env.example .env
```

| Variável            | Descrição                                   | Padrão            |
| ------------------- | ------------------------------------------- | ----------------- |
| `ANTHROPIC_API_KEY` | Chave da API da Anthropic (obrigatória)     | —                 |
| `ANTHROPIC_MODEL`   | Modelo usado nos scripts de estudo          | `claude-opus-5-5` |

> **Importante:** o arquivo `.env` está no `.gitignore` e nunca deve ser commitado. Apenas o `.env.example` (sem segredos) vai para o repositório.

## Uso básico

Exemplo mínimo de como os scripts carregam o `.env` e chamam o Claude:

```python
import os

import anthropic
from dotenv import load_dotenv

load_dotenv()  # carrega as variáveis do arquivo .env

client = anthropic.Anthropic()  # lê ANTHROPIC_API_KEY do ambiente
model = os.getenv("ANTHROPIC_MODEL", "claude-opus-5-5")

response = client.messages.create(
    model=model,
    max_tokens=1024,
    messages=[{"role": "user", "content": "Olá, Claude!"}],
)

for block in response.content:
    if block.type == "text":
        print(block.text)
```

Para executar um script:

```bash
python nome_do_script.py
```

## Estrutura do projeto

```
.
├── .env.example       # Modelo das variáveis de ambiente (sem segredos)
├── .gitignore
├── main.py
├── modulo_2_agentic_architecture_and_orchestration/
│   ├── anotacoes_do_modulo.md                   # Anotações de aula do módulo 2
│   ├── poc1.fix_broken_loop_with_structured_error/  # POC 1: loop agêntico quebrado x erro estruturado
│   └── poc2.coordinator_subagents_parallel/     # POC 2: coordenador + subagentes em paralelo (Agent SDK)
├── modulo_3_toolDesign_and_MCP/
│   ├── anotacoes_do_modulo.md                   # Anotações de aula do módulo 3
│   └── poc1.mcpserver/                          # POC 1: servidor MCP in-process (+ anotacoes_demo.md)
├── modulo_4_configurations_and_workflows/
│   ├── anotacoes_do_modulo.md                   # Anotações de aula do módulo 4
│   └── poc1.cloudeconfiguration/                # POC 1: configuração do Claude Code (before/ x after/)
├── modulo_5_promptEngeneering_and_structuredOutput/
│   ├── anotacoes_do_modulo.md                   # Anotações de aula do módulo 5
│   ├── fotos/                                   # Fotos dos slides (só locais, fora do git)
│   └── poc1.extractor/                          # POC 1: extração estruturada de contratos (tool strict + retry + batch)
├── modulo_6_contextManagement_and_reliability/
│   ├── anotacoes_do_modulo.md                   # Anotações de aula do módulo 6
│   ├── fotos/                                   # Fotos dos slides (só locais, fora do git)
│   ├── poc1.context_compaction/                 # POC 1: compactação da conversa (resumo + últimos turnos literais)
│   ├── poc2.retry_behavior_529_vs_429/          # POC 2: retry do SDK em 529 x 429 (MockTransport, sem API)
│   └── poc3.optimize_multi_turn_agent/          # POC 3: agente de vários turnos com e sem cache_control
├── modulo_7_walktroughs/
│   ├── anotacoes_do_modulo.md                   # Anotações de aula do módulo 7 (walkthroughs dos seis cenários do exame)
│   └── fotos/                                   # Fotos dos slides (só locais, fora do git)
├── README.md
└── requirements.txt   # Dependências do projeto
```

## POCs

| Módulo | POC | Tema |
| ------ | --- | ---- |
| 2 | [POC 1 — Loop quebrado x erro estruturado](modulo_2_agentic_architecture_and_orchestration/poc1.fix_broken_loop_with_structured_error/README.md) | Como a saída ambígua de uma ferramenta faz o agente entrar em loop, e como um erro estruturado (`status` / `error` / `next_action`) corrige isso |
| 2 | [POC 2 — Coordenador e subagentes em paralelo](modulo_2_agentic_architecture_and_orchestration/poc2.coordinator_subagents_parallel/README.md) | Orquestração multiagente com o Claude Agent SDK: delegação por `description`, disparo paralelo de subagentes, isolamento de contexto e menor privilégio |
| 3 | [POC 1 — Servidor MCP in-process](modulo_3_toolDesign_and_MCP/poc1.mcpserver/README.md) | Servidor MCP criado com o Claude Agent SDK (`@tool` + `create_sdk_mcp_server`) e uma tool que conta os arquivos de um repositório do GitHub por extensão: nome `mcp__<servidor>__<tool>`, `tools` x `allowed_tools`, erros estruturados e credencial (`GITHUB_TOKEN`) no ambiente |
| 4 | [POC 1 — Configuração do Claude Code de um projeto](modulo_4_configurations_and_workflows/poc1.cloudeconfiguration/README.md) | Refatoração de um `CLAUDE.md` inchado (`before/`) em peças com papéis distintos (`after/`): `CLAUDE.md` enxuto, `.claude/rules/` carregadas por `paths:`, skill `/review` com `context: fork`, permissões em `settings.json` e hook `PreToolUse` que audita e bloqueia comandos Bash |
| 5 | [POC 1 — Extração estruturada de contratos](modulo_5_promptEngeneering_and_structuredOutput/poc1.extractor/README.pt-BR.md) | Extração de metadados de contratos com schema Pydantic como tool (`strict: true` + `tool_choice` forçado), validação semântica em código, retry com o erro devolvido como `tool_result` (e o caso em que o retry não resolve: fonte inconsistente → revisão humana) e extração em lote pela Message Batches API (`custom_id`, 50% do custo) |
| 6 | [POC 1 — Compactação de contexto](modulo_6_contextManagement_and_reliability/poc1.context_compaction/README.md) | O mecanismo do `/compact` pela API: resume os turnos 1–8 de uma conversa de suporte, mantém os turnos 9–10 literais e compara a contagem de tokens antes e depois com `count_tokens` (modo `--mock` sem chave de API) |
| 6 | [POC 2 — Retry: 429 x 529](modulo_6_contextManagement_and_reliability/poc2.retry_behavior_529_vs_429/README.md) | Retry automático do SDK nos dois erros, provocados com `MockTransport` (sem chamadas à API): `RateLimitError` (limite da sua organização) x `OverloadedError` (capacidade da Anthropic) e a resposta certa para cada um |
| 6 | [POC 3 — Agente com prefixo compartilhado em cache](modulo_6_contextManagement_and_reliability/poc3.optimize_multi_turn_agent/README.md) | Agente de suporte rodando cinco perguntas sem cache e com `cache_control` no system prompt e na última tool: custo por chamada a partir de `response.usage`, prêmio da escrita na chamada 1 e leituras a 0,1x nas seguintes |

## Referências

- [Documentação da Claude API](https://platform.claude.com/docs)
- [SDK Python da Anthropic](https://github.com/anthropics/anthropic-sdk-python)
