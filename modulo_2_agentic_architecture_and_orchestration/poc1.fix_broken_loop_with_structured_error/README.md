# POC 1 — Corrigindo um loop agêntico quebrado com erros estruturados

Estudo de caso para a certificação Anthropic sobre **design de ferramentas (tool use)** em loops agênticos.

A POC mostra como uma ferramenta que devolve uma **resposta ambígua** faz o agente repetir chamadas sem fim. Mostra também como um **erro estruturado** (`{status, error, next_action}`) faz o mesmo loop terminar na segunda iteração.

O loop do agente (`agent.py`) é **idêntico** nos dois cenários. A única coisa que muda é o módulo da ferramenta.

---

## O problema

O usuário pede: *"Look up order 99999 and tell me its status."*

O pedido `99999` **não existe** na base fictícia, que só contém o pedido `12345`. A questão é como a ferramenta comunica esse "não encontrado" ao modelo.

| Cenário  | O que a ferramenta devolve quando não acha o pedido | Como o modelo interpreta | Resultado |
| -------- | --------------------------------------------------- | ------------------------ | --------- |
| `broken` | Texto livre: *"No exact match... Try variations (with or without leading zeros, hyphens, or 'ORD-' prefix)."* | Como uma **instrução** para tentar de novo com variações do ID | Loop até o limite de segurança, sem convergir |
| `fixed`  | JSON: `{"status": "not_found", "error": "...", "next_action": "ask the user to verify the order ID"}` | Como um **estado terminal** explícito, com o próximo passo indicado | Responde ao usuário na 2ª iteração |

> **Lição central:** o resultado de uma ferramenta é texto que o modelo lê e sobre o qual raciocina. Uma frase em prosa que *soa* como instrução ("Try variations...") vira, na prática, uma ordem. Por isso o resultado da ferramenta precisa seguir um contrato, e não ser uma mensagem livre.

---

## Estrutura

| Arquivo               | Papel |
| --------------------- | ----- |
| `agent.py`            | Loop agêntico (Messages API + tool use). Recebe o modo (`broken` ou `fixed`) e carrega o módulo de ferramenta correspondente. |
| `broken_loop.py`      | Ferramenta `lookup_order` **com o bug**: no "não encontrado" devolve prosa ambígua. |
| `structured_error.py` | Ferramenta `lookup_order` **corrigida**: devolve sempre um objeto com `status` (`ok`, `not_found` ou `error`). |
| `mock_client.py`      | Cliente determinístico que imita `anthropic.Anthropic().messages.create`, para a demo ser reproduzível. |

Os dois módulos de ferramenta expõem a mesma interface:

```python
TOOL_SCHEMA: list[dict]                          # definição da tool enviada em `tools=`
execute_tool(name: str, args: dict) -> str | dict  # executa a tool localmente
```

---

## Como o loop funciona (`agent.py`)

```mermaid
flowchart TD
    A[messages = pedido do usuário] --> B[client.messages.create]
    B --> C{stop_reason}
    C -- end_turn --> D[Imprime a resposta final: DONE]
    C -- tool_use --> E[Executa cada bloco tool_use<br/>com execute_tool]
    E --> F[Anexa a resposta do assistente<br/>e TODOS os tool_result<br/>em uma única mensagem user]
    F --> G{iter < MAX_ITERATIONS?}
    G -- sim --> B
    G -- não --> H[CAPPED: o limite de segurança disparou]
    C -- max_tokens / refusal / outro --> I[STOPPED: para sem repetir a mesma chamada]
```

Pontos que valem para qualquer loop agêntico:

- **`stop_reason` comanda o fluxo.** `end_turn` encerra e `tool_use` executa as ferramentas. Qualquer outro valor (`max_tokens`, `refusal`...) para o loop: chamar a API de novo com as mesmas mensagens só repetiria a mesma resposta.
- **O histórico vai completo.** A API não guarda estado, então cada iteração reenvia `messages` com a resposta do assistente (`response.content`, incluindo os blocos `tool_use`) e os `tool_result`.
- **`tool_use_id` precisa casar** com o `id` do bloco `tool_use` correspondente.
- **Todos os `tool_result` de um turno vão em uma única mensagem `user`.**
- **`MAX_ITERATIONS = 5` é um disjuntor (circuit breaker), não a correção.** Ele impede que a demo fique presa, mas o que resolve o problema é o contrato da ferramenta. Em produção o valor seria maior (25 ou mais).

---

## Cenário 1 — `broken`: saída ambígua

**Arquivo:** `broken_loop.py`

```python
if not order:
    return (
        f"No exact match for '{args['order_id']}'. "
        "Try variations (with or without leading zeros, hyphens, or 'ORD-' prefix)."
    )
return order
```

Problemas desse contrato:

1. **Não há um campo que diga que a busca terminou.** O modelo precisa interpretar a frase.
2. **A mensagem traz uma instrução** ("Try variations") que o modelo segue.
3. **O formato muda conforme o caso:** string no "não encontrado", dict cru no sucesso e `""` para ferramenta desconhecida. Nada permite distinguir sucesso de falha de forma confiável.
4. **A descrição da tool** (`"Look up an order by its ID."`) não diz nada sobre o formato da resposta.

Saída com o mock:

```
[iter 1] tool_use: lookup_order({"order_id": "99999"})
[iter 1] tool_result: "No exact match for '99999'. Try variations (...)"
[iter 2] tool_use: lookup_order({"order_id": "099999"})
[iter 3] tool_use: lookup_order({"order_id": "ORD-99999"})
[iter 4] tool_use: lookup_order({"order_id": "00099999"})
[iter 5] tool_use: lookup_order({"order_id": "ORD-099999"})

[CAPPED at iter 5] safety belt fired - no convergence
```

> Este é o **modo de falha nº 2 (saída ambígua)**. O modo nº 1, **falha silenciosa** (devolver string vazia), não foi usado na demo: os modelos atuais costumam tratar o vazio como "não encontrado" e se recuperar sozinhos. Já a prosa que parece instrução é o tipo de bug que aparece em produção.

---

## Cenário 2 — `fixed`: erro estruturado

**Arquivo:** `structured_error.py`

```python
if not order:
    return {
        "status": "not_found",
        "error": f"No order with id {args['order_id']}",
        "next_action": "ask the user to verify the order ID",
    }
return {"status": "ok", "data": order}
...
return {"status": "error", "error": "unknown tool"}
```

O que muda:

| Campo         | Para que serve |
| ------------- | -------------- |
| `status`      | Discriminador legível por máquina (`ok`, `not_found`, `error`). O modelo não precisa interpretar frases. |
| `error`       | Descrição do que aconteceu, sem embutir instruções de "tente de novo". |
| `next_action` | Diz qual é o próximo passo certo: **perguntar ao usuário**, e não repetir a busca. |
| `data`        | O conteúdo, presente apenas quando `status == "ok"`. |

A **descrição da ferramenta também documenta o contrato**, então o modelo sabe de antemão o que esperar:

```python
"description": (
    "Look up an order by its ID. "
    "Returns status='ok' with data on success, or status='not_found' "
    "with an error message and next_action if the order does not exist."
)
```

Saída com o mock:

```
[iter 1] tool_use: lookup_order({"order_id": "99999"})
[iter 1] tool_result: '{"status": "not_found", "error": "No order with id 99999", "next_action": "ask the user to verify the order ID"}'

[DONE at iter 2] I couldn't find an order with ID 99999. No order with id 99999. Could you double-check the order number?
```

---

## Por que existe um cliente mock

Os modelos Claude atuais costumam perceber a saída ambígua em 1 ou 2 turnos e parar por conta própria. Isso torna o loop infinito difícil de reproduzir ao vivo. O `mock_client.py` simula um modelo que **segue à risca** o que a ferramenta diz, para que a falha e a correção apareçam sempre do mesmo jeito.

Regra de decisão do mock:

1. **Primeira chamada** (só a mensagem do usuário): devolve `tool_use` com `order_id="99999"`.
2. **Chamadas seguintes:** lê o último `tool_result`.
   - Se for um JSON com `status == "not_found"` ou `status == "ok"`, devolve `end_turn` com a resposta final.
   - Caso contrário (prosa, string vazia ou formato inesperado), devolve `tool_use` com a próxima variação de ID: `099999`, `ORD-99999`, `00099999`, `ORD-099999`, `99999-A`.

O mock tem a mesma assinatura de `client.messages.create` e devolve objetos com `stop_reason` e `content` (blocos com `.type`). Por isso o `agent.py` trata o mock e o SDK real da mesma forma.

---

## Como executar

Pré-requisitos: ambiente virtual e dependências instalados conforme o [README da raiz](../../README.md).

De dentro da pasta da POC:

```bash
python agent.py broken   # cenário 1: loop até o limite de segurança
python agent.py fixed    # cenário 2: termina na 2ª iteração
python agent.py          # sem argumento, usa "fixed"
```

Ou a partir da raiz do repositório:

```bash
python poc1.fix_broken_loop_with_structured_error/agent.py broken
```

### Mock x API real

| Variável          | Valores                  | Efeito |
| ----------------- | ------------------------ | ------ |
| `USE_MOCK`        | `true` (padrão), `false` | `true` usa o `MockClient`. `false` usa `anthropic.Anthropic()` e chama a API de verdade, **com custo de tokens**. |
| `ANTHROPIC_MODEL` | ex.: `claude-opus-5-5`   | Modelo usado quando `USE_MOCK=false`. Padrão: `claude-opus-5-5`. |
| `ANTHROPIC_API_KEY` | sua chave              | Necessária só quando `USE_MOCK=false`. |

Você pode definir as variáveis no `../../.env` da raiz ou só na sessão do terminal. As do terminal têm prioridade, porque o `load_dotenv()` não sobrescreve variáveis que já existem:

```powershell
# Windows (PowerShell)
$env:USE_MOCK = "false"; python agent.py broken
```

```bash
# Linux / macOS / Git Bash
USE_MOCK=false python agent.py broken
```

> Com a API real, o cenário `broken` **pode convergir antes** do limite, já que modelos atuais percebem a ambiguidade. Isso não invalida a lição: um contrato ambíguo deixa o agente dependente da "boa vontade" do modelo, e cada tentativa extra custa tokens e latência.

---

## Conceitos cobrados na certificação

- **A saída de uma ferramenta é uma entrada para o modelo.** Projete os resultados como contratos (campos estáveis e um discriminador de status), não como mensagens para humanos.
- **Não coloque instruções na saída de uma ferramenta**, a menos que você queira que o modelo as siga.
- **Diga o próximo passo** (`next_action`) quando o caminho certo for sair do loop, por exemplo perguntando ao usuário.
- **Documente o formato de retorno na `description` da tool.**
- **Use o mesmo formato em todos os caminhos** (sucesso, não encontrado, erro).
- **Diferencie o resultado de negócio da falha de execução.** "Pedido não existe" é um resultado válido (`status: not_found`). Uma exceção, um timeout ou uma tool desconhecida é uma falha de execução, que na API real deve ir como `tool_result` com `"is_error": true`.
- **Trate todos os `stop_reason`** e mantenha um **limite de iterações** como disjuntor, sem confundir o disjuntor com a correção.

## Experimentos sugeridos

1. No `broken_loop.py`, troque a prosa por `return ""` (modo de falha nº 1) e rode com `USE_MOCK=false` para ver como o modelo real se recupera.
2. No `structured_error.py`, remova o `next_action` e compare a resposta final do modelo real.
3. Envie o `tool_result` com `"is_error": true` no caminho `status == "error"` e observe a diferença de comportamento.
4. Com `USE_MOCK=false`, mude `USER_MESSAGE` para o pedido `12345` e compare o caminho de sucesso nos dois cenários. O mock não serve aqui, porque sempre consulta `99999`. Repare que no `broken` o sucesso devolve o dict cru `{"status": "shipped", ...}`: o `status` do pedido (dado de negócio) ocupa a mesma chave que, no contrato estruturado, indica o resultado da chamada. No `fixed`, o pedido fica isolado em `data`.

---

> **Observação:** como o nome da pasta tem um ponto (`poc1.fix_...`), ela não pode ser importada como pacote Python (`import poc1.fix_...`). Ela funciona como pasta de scripts, executados diretamente.
