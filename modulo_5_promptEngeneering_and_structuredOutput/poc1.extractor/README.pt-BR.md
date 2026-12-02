# POC 1 — Extração estruturada de contratos (tool_use strict + validação com retry + Message Batches)

Estudo de caso para a certificação Anthropic sobre **prompt engineering e saída estruturada** (módulo 5). O código e o [README original](README.md) chamam o exercício de **"Scenario 6"**, e as docstrings citam as aulas **5.35** (`output_config.format`) e **5.36** (padrões de schema e o caso em que "retries don't help").

A POC lê contratos em texto livre e extrai deles um JSON com partes, tipo de contrato, datas, cláusulas e valores. Ela faz isso de dois jeitos:

- **`extract.py`**: um contrato por vez, de forma síncrona, com um **loop de validação e retry com feedback do erro**;
- **`batch_extract.py`**: todos os contratos de uma vez, pela **Message Batches API** (assíncrona, metade do preço).

> **Lição central:** `strict: true` garante a **forma** do JSON (o schema), mas não garante que o conteúdo **faça sentido**. Regras de negócio, como "a soma dos itens bate com o total", ficam numa camada de validação em código. Quando a validação falha, devolver o erro **específico** ao Claude costuma corrigir erros de extração. Mas se o **documento de origem** está inconsistente, nenhum retry resolve, e o caminho certo é mandar para revisão humana.

---

## O cenário

| Etapa | Quem faz | O que acontece |
| ----- | -------- | -------------- |
| 1. Definir o formato | `schemas.py` | Um modelo Pydantic (`ContractMetadata`) descreve os campos. O `model_json_schema()` o converte em JSON Schema. |
| 2. Transformar o schema em tool | `extract.py` / `batch_extract.py` | O JSON Schema vira o `input_schema` da tool `extract_contract_metadata`, com `strict: true`. |
| 3. Forçar a chamada | API | `tool_choice={"type": "tool", ...}` obriga o Claude a responder chamando essa tool. Os argumentos da chamada **são** a extração. |
| 4. Validar a estrutura | Pydantic | `ContractMetadata.model_validate(...)` confere tipos e enums. |
| 5. Validar o significado | `validators.py` | Regras que o schema não expressa: parte obrigatória, `other` exige detalhe, soma dos itens igual ao total. |
| 6. Corrigir ou escalar | `extract.py` | Erro recuperável: devolve o erro ao Claude como `tool_result` com `is_error: true` e tenta de novo. Erro irrecuperável ou tentativas esgotadas: para e preserva o último payload para um humano. |

---

## Estrutura

| Arquivo | Papel |
| ------- | ----- |
| `schemas.py` | Modelos Pydantic (`ContractType`, `LineItem`, `ContractMetadata`). As `description` dos campos também funcionam como **instruções para o modelo**. |
| `validators.py` | Validação semântica. Cada erro diz o campo, a mensagem e se é **recuperável** por retry. |
| `extract.py` | Extração síncrona de um contrato, com o loop de retry (até 3 chamadas). |
| `batch_extract.py` | Extração de uma pasta inteira em um único batch: envio, polling e coleta por `custom_id`. |
| `contracts/` | Cinco contratos fictícios em inglês, cada um com um caso de teste diferente (tabela abaixo). |
| `requirements.txt` | `anthropic`, `pydantic` e `python-dotenv`. |
| `README.md` | README original, em inglês. |

---

## Os contratos de exemplo

Os totais abaixo foram conferidos somando os itens de cada arquivo.

| Arquivo | Tipo | Itens de pagamento | Total declarado | O que o contrato testa |
| ------- | ---- | ------------------ | --------------- | ---------------------- |
| `contract_001.txt` | SaaS (Master SaaS Subscription) | 3 itens, soma **$50.000** | $50.000 | **Caminho feliz.** Tudo presente e consistente: data, rescisão, indenização. |
| `contract_002.txt` | Professional Services | 4 itens, soma **$300.000** | $300.000 | Consistente nos valores, mas o **tipo é ambíguo**: "Professional Services Agreement" com uma parte chamada "Consultant". Pode sair `services` ou `consulting`. |
| `contract_003.txt` | NDA mútuo | nenhum | nenhum | **Ausência legítima.** `line_items` deve vir `[]` e `stated_total_usd` deve vir `null`, então a regra da soma não se aplica. Não há indenização (`false`). Também não há cláusula de rescisão propriamente dita, só a de prazo (TERM), e por isso `termination_clause` pode sair `null` ou com o texto do prazo. |
| `contract_004.txt` | Software Development Services | 5 fases, soma **$205.000** | **$215.000** | **Inconsistência no próprio documento:** o total declarado é $10.000 maior que a soma das fases. É o contrato que dispara o retry (seção [O caso `contract_004`](#o-caso-contract_004-quando-o-retry-não-deveria-funcionar)). |
| `contract_005.txt` | Reseller Agreement | nenhum (preços em um "Exhibit B" que não está no texto) | nenhum | **Tipo fora do enum:** deve sair `contract_type: "other"` com `contract_type_detail` preenchido. O compromisso mínimo é em **unidades** (4.000), não em dólares, então o modelo **não deve inventar** itens nem total. |

---

## Peça 1 — O schema (`schemas.py`)

```python
class ContractType(str, Enum):
    SERVICES = "services"; SAAS = "saas"; NDA = "nda"; CONSULTING = "consulting"
    OTHER = "other"; UNCLEAR = "unclear"

class LineItem(BaseModel):
    model_config = ConfigDict(extra="forbid")
    description: str
    amount_usd: float

class ContractMetadata(BaseModel):
    model_config = ConfigDict(extra="forbid")
    parties: list[str]
    contract_type: ContractType
    contract_type_detail: Optional[str]
    effective_date: Optional[str]
    termination_clause: Optional[str]
    line_items: list[LineItem]
    stated_total_usd: Optional[float]
    indemnification: bool
```

(Versão resumida. No arquivo, cada campo tem um `Field(description=...)`.)

### Do Pydantic ao JSON Schema

O `ContractMetadata.model_json_schema()` gera o schema que vai na tool. Trecho do schema real gerado (Pydantic 2.14):

```json
{
  "$defs": {
    "ContractType": { "enum": ["services", "saas", "nda", "consulting", "other", "unclear"], "type": "string" },
    "LineItem": { "additionalProperties": false, "required": ["description", "amount_usd"], "...": "..." }
  },
  "additionalProperties": false,
  "properties": {
    "contract_type": { "$ref": "#/$defs/ContractType", "description": "..." },
    "effective_date": { "anyOf": [{ "type": "string" }, { "type": "null" }], "description": "..." },
    "line_items": { "type": "array", "items": { "$ref": "#/$defs/LineItem" }, "description": "..." }
  },
  "required": ["parties", "contract_type", "contract_type_detail", "effective_date",
               "termination_clause", "line_items", "stated_total_usd", "indemnification"]
}
```

O que importa para o `strict: true`:

- **`extra="forbid"` vira `additionalProperties: false`**, e o modo strict exige isso em **todos** os objetos. Sem o `extra="forbid"` no `LineItem`, a API recusaria o schema.
- **`$ref`/`$defs`, `enum` e `anyOf` são suportados** pelo modo strict. Schemas recursivos, `minimum`/`maximum` e `minLength`/`maxLength` não são.
- **`Optional[str]` sem valor default vira `anyOf [string, null]` e continua em `required`.** O campo sempre aparece na resposta e, quando não existe no documento, vem com `null` explícito. Isso separa "o modelo verificou e não achou" de "o modelo esqueceu o campo".
- **As `description` são prompt.** Elas viajam dentro do `input_schema`, e o Claude as lê. Por isso estão escritas como instrução: *"EVERY itemized payment line"*, *"extract EXACTLY as written, even if it doesn't reconcile"*.

> O script envia o resultado de `model_json_schema()` **sem tratamento**. Se você acrescentar uma restrição que o strict não suporta (por exemplo, `Field(ge=0)`, que gera `minimum`), a API devolve **400**. Os helpers do SDK, como o `client.messages.parse()`, removem essas restrições do schema enviado e as validam no cliente. Aqui esse papel fica com o Pydantic.

### Os quatro padrões de schema (aula 5.36)

| Padrão | Onde aparece | Para que serve |
| ------ | ------------ | -------------- |
| **`"other"` + campo de detalhe** | `ContractType.OTHER` + `contract_type_detail` | O enum fica fechado (bom para código), mas um tipo não previsto, como o *Reseller Agreement* do `contract_005`, não é forçado numa categoria errada: vai como `other` com uma descrição livre. |
| **Valor `"unclear"` no enum** | `ContractType.UNCLEAR` | Dá ao modelo uma saída honesta quando o documento não permite decidir. Sem ela, o enum força um **chute**. |
| **Nullable para opcionais** | `contract_type_detail`, `effective_date`, `termination_clause`, `stated_total_usd` | `null` quer dizer "não está no documento". Junto com a instrução *"Only return null/empty for fields that are GENUINELY ABSENT"*, reduz tanto a invenção quanto a omissão. |
| **Campos de autocorreção** | `stated_total_usd` (copiado *exatamente* como escrito) + `line_items` (todos os itens) | O modelo **não** soma nem concilia nada, só copia. A conferência fica no código (`validators.py`). É isso que permite **detectar** a inconsistência do `contract_004` em vez de escondê-la. |

Sobre o último padrão: uma variação comum é pedir ao próprio modelo um `calculated_total` e um booleano `conflict_detected`. Esta POC prefere fazer a conta em Python, o que é mais confiável que aritmética feita pelo modelo, mas fica sem um campo para o modelo **sinalizar** o conflito (experimento 2).

---

## Peça 2 — A validação semântica (`validators.py`)

> *"The layer constrained decoding can't see."*

O `strict: true` usa amostragem restrita por gramática (*constrained decoding*): o modelo só consegue gerar tokens que mantêm o JSON válido para o schema. Isso resolve a **sintaxe**. As regras abaixo são de **semântica** e ficam em código:

| Campo | Regra | `recoverable` | Por quê |
| ----- | ----- | ------------- | ------- |
| `parties` | A lista não pode estar vazia | `False` | Todo contrato tem partes. Se nenhuma foi encontrada, o problema provavelmente é a entrada (não é um contrato, ou o texto veio vazio), e repetir não ajuda. |
| `contract_type_detail` | Se `contract_type == "other"`, o detalhe não pode ser `null` | `True` | O modelo esqueceu um campo que o próprio documento permite preencher. |
| `stated_total_usd` | `abs(soma(line_items) - stated_total_usd) <= 0.01` (quando há itens **e** total) | `True` | Pode ser um item que faltou ou um valor lido errado, e aí o retry corrige. **Ou** pode ser o documento que está errado (veja o `contract_004`). |

Duas decisões de design:

- **`is_recoverable` só devolve `True` se *todos* os erros forem recuperáveis.** Basta um erro irrecuperável para o loop parar, porque não adianta gastar chamadas corrigindo o detalhe se o problema de fundo não tem conserto.
- **A tolerância de 0,01** absorve o arredondamento de `float`. Para dinheiro em produção, `Decimal` evitaria a questão.

> A regra de `parties` poderia ir para o próprio schema: `Field(min_length=1)` gera `minItems: 1`, que o modo strict **suporta** (o limite é `minItems` 0 ou 1). Aí ela deixaria de ser uma regra que só se descobre depois da chamada (experimento 5).

---

## Peça 3 — Extração síncrona com retry (`extract.py`)

### A tool

```python
{
    "name": "extract_contract_metadata",
    "description": "Extract structured metadata from a contract document. REQUIRED BEHAVIOR for optional fields: ...",
    "input_schema": ContractMetadata.model_json_schema(),
    "strict": True,
}
```

Aqui a tool não executa nada. É o padrão **schema-as-tool**: a tool só existe para que o Claude devolva os dados no formato do `input_schema`. O `input` do bloco `tool_use` **é** o resultado da extração.

| Parâmetro | Efeito |
| --------- | ------ |
| `strict: True` (na **tool**, não no `tool_choice`) | Liga a amostragem restrita. O `tool_use.input` sempre valida contra o schema. |
| `tool_choice={"type": "tool", "name": "extract_contract_metadata"}` | Obriga o Claude a chamar **essa** tool. Ele não pode responder em texto nem "pular" a extração. |
| `description` da tool | Repete as regras dos campos opcionais em linguagem de instrução: extrair **todos** os itens, copiar o total **exatamente**, usar `null` só para o que realmente falta. |
| `USER_INSTRUCTION` + documento | A mensagem do usuário reforça o pedido e cola o contrato inteiro. |

### O loop

```mermaid
flowchart TD
    A[contrato .txt] --> B["messages.create<br/>tool strict + tool_choice forçado"]
    B --> C[bloco tool_use.input]
    C --> D{"Pydantic<br/>model_validate"}
    D -- falhou --> R1["tool_result is_error=true<br/>com o erro do Pydantic"]
    D -- ok --> E{"validate()<br/>regras semânticas"}
    E -- sem erros --> OK["imprime o JSON<br/>exit 0"]
    E -- algum irrecuperável --> X[RuntimeError]
    E -- todos recuperáveis --> R2["tool_result is_error=true<br/>com campo + mensagem"]
    R1 --> L{"ainda há tentativas?<br/>(máx. 3 chamadas)"}
    R2 --> L
    L -- sim --> B
    L -- não --> H["MaxRetriesExceeded<br/>último payload para revisão humana<br/>exit 2"]
```

A cada retry, o histórico cresce assim:

```
[user]      USER_INSTRUCTION + texto do contrato
[assistant] tool_use  (id=toolu_A, input={... extração 1 ...})
[user]      tool_result (tool_use_id=toolu_A, is_error=true, "Re-check the extraction. Specific issues: ...")
[assistant] tool_use  (id=toolu_B, input={... extração 2 ...})
...
```

- **Por que `tool_result` e não uma mensagem de texto comum?** Depois de um `tool_use`, a API exige que a próxima mensagem do usuário traga um `tool_result` com o mesmo `tool_use_id`. Com `is_error: true`, o Claude entende que a "chamada" falhou e refaz a extração.
- **O feedback é específico.** Não é um genérico "tente de novo". `_build_retry_message` lista **o campo e o problema**, e o modelo tem o que corrigir.
- **Duas camadas de validação.** Com `strict: true`, o Pydantic quase nunca reclama, porque o schema já foi garantido na geração. O bloco `except PydanticValidationError` é uma rede de segurança, para o caso de validadores customizados ou de alguém desligar o strict.
- **`MAX_RETRIES = 3` é o total de chamadas**, não o número de retries: 1 tentativa original + até 2 retries.

Mensagem de retry que o validador gera para os valores do `contract_004` (calculada rodando `validate()` com os números do documento):

```
Re-check the extraction. Specific issues:
  - stated_total_usd: stated_total_usd = 215000.0, but sum(line_items) = 205000.00. Re-check the totals — either the stated total is wrong, a line item is missing, or a line item amount is wrong.
Return a corrected extraction.
```

### Os três desfechos

| Desfecho | Quando | Saída | Código de saída |
| -------- | ------ | ----- | --------------- |
| Sucesso | Uma tentativa passou em todas as regras | JSON da extração | `0` |
| Não convergiu | 3 chamadas e o erro recuperável continua | Os erros, a explicação *"retries don't help"* e o **último payload preservado para o revisor** | `2` |
| Erro irrecuperável | `parties` vazio | `RuntimeError` **sem tratamento no `main()`**: aparece como traceback | `1` |

### O caso `contract_004`: quando o retry não deveria "funcionar"

As cinco fases somam **$205.000**, mas o documento declara **$215.000**. Uma extração **fiel** falha na regra da soma na primeira tentativa. A partir daí, o retry pode terminar de dois jeitos:

| | O que o Claude faz no retry | Resultado do script | O dado está certo? |
| --- | --- | --- | --- |
| **(a) Mantém a extração fiel** | Copia de novo os 5 itens e o total de $215.000 | A validação falha nas 3 tentativas, `MaxRetriesExceeded`, exit 2, vai para revisão humana | **Sim.** A inconsistência é do documento, e um humano decide. |
| **(b) "Concilia" os números** | Troca o total para $205.000, inventa um 6º item de $10.000 ou altera o valor de uma fase | A validação **passa**, exit 0 | **Não.** O JSON não reflete mais o documento, e a inconsistência **some sem deixar rastro**. |

O **(a)** é o comportamento correto, e é o que a mensagem final do `extract.py` descreve (*"when the source data itself is inconsistent, no amount of retrying will reconcile it. Architectural answer: surface to human review"*). O README original em inglês fala em *"watch Claude reconcile on retry"*, o que se parece com o **(b)**. Vale ler as duas frases lado a lado, porque essa tensão é o ponto da aula:

- **Retry com feedback corrige erros de *extração*** (o modelo pulou uma linha ou leu um valor errado).
- **Retry com feedback não corrige erros da *fonte*.** Pior: uma mensagem que sugere *"the stated total is wrong"* **empurra** o modelo a alterar o dado para passar na validação. A instrução da tool (*"extract EXACTLY as written"*) puxa para o lado oposto.

Para saber qual dos dois aconteceu na sua execução, olhe o JSON final: se `stated_total_usd` não for `215000` ou se `line_items` não tiver exatamente as 5 fases com os valores do texto, o modelo "conciliou". (Esta POC **não foi executada** na preparação deste documento, porque cada execução chama a API e tem custo. A tabela descreve os dois desfechos possíveis, não um resultado observado.)

---

## Peça 4 — Extração em lote (`batch_extract.py`)

```mermaid
sequenceDiagram
    participant S as batch_extract.py
    participant B as Message Batches API
    S->>B: batches.create(requests=[{custom_id: "contract_001", params}, ...])
    B-->>S: batch_id (processing_status = in_progress)
    loop a cada 30 s
        S->>B: batches.retrieve(batch_id)
        B-->>S: processing_status + request_counts
    end
    S->>B: batches.results(batch_id)
    B-->>S: um resultado por request (JSONL, em qualquer ordem)
    S->>S: mapeia por custom_id e separa succeeded / falhas
```

| Etapa | Função | Detalhe |
| ----- | ------ | ------- |
| Envio | `submit_batch` | Cada contrato vira uma request com `custom_id` = nome do arquivo sem extensão (`contract_001`...). Os `params` são os mesmos da chamada síncrona: mesma tool strict, mesmo `tool_choice` forçado. |
| Espera | `wait_for_batch` | Consulta o status a cada 30 s e imprime `succeeded`, `errored` e `processing` até `processing_status == "ended"`. |
| Coleta | `collect_results` | Lê os resultados em streaming e monta um `dict` **por `custom_id`**. |
| Relatório | `main` | `succeeded`: pega o `tool_use.input` e imprime. Os outros tipos (`errored`, `canceled`, `expired`) vão para a lista de falhas. |

Fatos da Message Batches API que caem na prova:

- **50% do preço** em todos os tokens, em troca de latência: a maioria dos batches termina em menos de 1 hora, e o máximo é **24 horas**. Os resultados ficam disponíveis por **29 dias**.
- **Os resultados chegam em qualquer ordem.** Por isso a POC indexa por `custom_id` e nunca por posição (*"Never index into an array"*).
- **Erro em uma request não derruba o batch.** Cada resultado tem o próprio `result.type`: `succeeded`, `errored`, `canceled` ou `expired`.
- **Cada request é uma única chamada à Messages API.** Não há conversa multi-turno dentro de um batch, então o loop de retry do `extract.py` **não cabe** aqui. O retry vira um **novo batch** (ou chamadas síncronas) só com os `custom_id` que falharam.
- Structured outputs (`strict: true`) funcionam com batches.

### O que o batch **não** faz

- **Nenhuma validação.** O `batch_extract.py` não roda o Pydantic nem o `validate()`: ele só imprime o `tool_use.input`. A inconsistência do `contract_004` passa **sem aviso** no modo batch.
- **O "Retry pattern" impresso no final só cobre falhas de API** (`errored`/`expired`/`canceled`). Uma extração que veio com sucesso, mas está semanticamente errada, conta como `succeeded`.

O pipeline completo seria: batch para o volume, validação local de cada resultado e reenvio só dos que falharam, por exemplo com o `extract()` síncrono (experimento 4).

### Síncrono x batch

| | `extract.py` (síncrono) | `batch_extract.py` (batch) |
| --- | --- | --- |
| Latência | Segundos por contrato | Minutos a horas para o lote |
| Custo | Preço cheio | 50% |
| Retry com feedback | Sim, no mesmo histórico | Não. Exige um novo batch. |
| Validação | Pydantic + semântica | Nenhuma (lacuna da POC) |
| Quando usar | Alguém ou algo está **esperando** a resposta (fluxo bloqueante) | Volume grande sem urgência (processamento noturno, backfill) |

---

## Como executar

Pré-requisitos: ambiente virtual e dependências conforme o [README da raiz](../../README.md). O `../../requirements.txt` já inclui `anthropic`, `pydantic` e `python-dotenv`. O `requirements.txt` desta pasta lista as mesmas três bibliotecas, para quem quiser rodar a POC isolada.

De dentro da pasta da POC:

```bash
# Síncrono: um contrato, com o loop de retry
python extract.py contracts/contract_004.txt

# Batch: todos os contratos da pasta em uma única submissão
python batch_extract.py contracts/
```

A partir da raiz do repositório, os caminhos dos contratos também passam a ser relativos à raiz:

```bash
python modulo_5_promptEngeneering_and_structuredOutput/poc1.extractor/extract.py modulo_5_promptEngeneering_and_structuredOutput/poc1.extractor/contracts/contract_004.txt
```

> **Não há cliente mock:** toda execução chama a API de verdade e consome créditos. O batch custa metade, mas pode levar de minutos a horas.

### Variáveis de ambiente

| Variável | Obrigatória? | Efeito |
| -------- | ------------ | ------ |
| `ANTHROPIC_API_KEY` | Sim | Lida pelo `Anthropic()`. O README original manda copiar um `.env.example` **desta pasta**, mas ele não existe aqui. Use o `.env` da raiz: o `load_dotenv()` sobe a partir da pasta do script até encontrá-lo. |
| `ANTHROPIC_MODEL` | — | **Não é usada.** O modelo está fixo no código: `MODEL = "claude-sonnet-4-6"`, nos dois scripts. |

> **Atenção ao trocar o modelo.** O `.env` da raiz aponta para `claude-opus-5-5`. Se você copiar esse valor para o `MODEL` dos scripts (ou usar `claude-sonnet-5-5`), a chamada passa a falhar com **400**: esses modelos não aceitam `tool_choice` forçado (`{"type": "tool", ...}` e `{"type": "any"}`), nem no batch. Nesses modelos, use `tool_choice={"type": "auto"}` com a instrução de chamar a tool no prompt (e confira se veio um `tool_use`, porque `auto` não garante a chamada), mantendo o `strict: true`. A outra saída é `output_config.format` (experimento 6).

### Mensagens comuns

| Mensagem | O que significa |
| -------- | --------------- |
| `Usage: python extract.py <path-to-contract>` | Faltou o caminho do contrato (ou da pasta, no batch). |
| `attempt 1: 1 recoverable error(s) — retrying with feedback` | A validação semântica falhou e o erro voltou ao Claude como `tool_result`. Esperado no `contract_004`. |
| `✗ Retry loop did not converge after 3 attempts.` | O desfecho **(a)** do `contract_004`: a fonte é inconsistente. Exit 2, com o último payload impresso para revisão. |
| `RuntimeError: Unrecoverable semantic errors: [...]` | `parties` veio vazio. O `main()` não trata essa exceção, então ela aparece como traceback. |
| `400 ... tool_choice: type "tool" and "any" are not supported for this model.` | O `MODEL` foi trocado para um modelo sem `tool_choice` forçado (veja o aviso acima). |
| `UnicodeEncodeError: 'charmap' codec ...` | No Windows, com a saída redirecionada (console de IDE, `\| tee`), o `✗` do `extract.py` não existe em `cp1252`. Rode com `python -X utf8 ...` ou defina `PYTHONUTF8=1`. |
| `status=in_progress succeeded=0 errored=0 processing=5` | Polling normal do batch. Repete a cada 30 s até `status=ended`. |

---

## Conceitos cobrados na certificação

- **Saída estruturada via tool use** ("Scenario 6"): schema como `input_schema`, `strict: true` na tool e `tool_choice` forçado. O resultado é o `tool_use.input`, não o texto.
- **`output_config.format` é a alternativa moderna** (aula 5.35) quando não há loop de retry: o JSON vem na resposta, sem tool. O tool use continua útil quando você quer devolver o erro como `tool_result` e manter o protocolo de ferramenta.
- **Sintaxe x semântica:** o strict garante o schema, e as regras de negócio precisam de validação em código. Uma não substitui a outra.
- **Padrões de schema** (aula 5.36): `other` + detalhe, `unclear`, nullable para o que pode faltar e campos de autocorreção (copiar o valor declarado e conferir em código).
- **Retry com feedback específico:** devolva o campo e o problema, separe erros recuperáveis dos irrecuperáveis e limite as tentativas.
- **Retries não consertam a fonte** (aula 5.36): quando o documento é inconsistente, escale para um humano com o último payload. Cuidado com feedback que induz o modelo a "fazer a validação passar".
- **Message Batches:** 50% de desconto, até 24 h, resultados por `custom_id` em qualquer ordem, falhas por request e **sem multi-turno**. O retry vira um novo batch.

## Experimentos sugeridos

1. **Rode o `contract_004` algumas vezes** e classifique cada execução como **(a)** ou **(b)**. Compare o payload final com o texto do contrato.
2. **Dê ao modelo um jeito de sinalizar o conflito.** Acrescente `totals_conflict: bool` e `totals_conflict_note: Optional[str]` ao schema. No validador, se o modelo marcou o conflito, encerre direto com "revisão humana" em vez de pedir retry.
3. **Reescreva a mensagem de retry** para não sugerir que o total está errado (por exemplo: *"Verify each line item against the document. Do not change values that are stated in the document."*) e veja se o desfecho **(b)** desaparece.
4. **Valide o batch.** Em `batch_extract.py`, passe cada `succeeded` pelo `ContractMetadata.model_validate` e pelo `validate()`. Reenvie os que falharem via `extract()` síncrono e compare custo e tempo.
5. **Leve a regra de `parties` para o schema** com `Field(min_length=1)` (gera `minItems: 1`). Confira o schema gerado e veja que o caso irrecuperável deixa de depender do validador.
6. **Troque tool use por `output_config.format`** usando o mesmo schema. O retry passa a ser uma mensagem de usuário comum em vez de `tool_result`. Compare a complexidade dos dois loops.
7. **Troque o `MODEL` para `claude-opus-5-5`**, observe o 400 do `tool_choice` forçado e corrija com `tool_choice={"type": "auto"}` + verificação de que veio um `tool_use`.
8. **Tipos mais fortes.** Troque `effective_date: Optional[str]` por `Optional[datetime.date]`. O Pydantic gera `format: "date"`, que o strict suporta, e a regra do ISO 8601 sai da `description` e entra no schema.
9. **Ambiguidade de enum.** Rode o `contract_002` várias vezes e veja se o tipo oscila entre `services` e `consulting`. Decida se a `description` do enum precisa de critérios, ou se `unclear` seria a resposta honesta.

---

## Observações sobre o código

- **Encoding no Windows (`batch_extract.py`).** O `p.read_text()` não passa `encoding`, e no Windows com Python 3.14 o padrão é `cp1252`. Os contratos 001, 002 e 004 têm caracteres UTF-8 (`—` e `─`), que viram lixo (`â€”`, `â”€`) **sem erro**, e esse texto vai assim para o modelo. O `extract.py` já usa `encoding="utf-8"`. Basta fazer o mesmo no batch.
- **A docstring de `validators.py` está desatualizada.** Ela diz que cada validador devolve `None` ou uma tupla `(message, recoverable)`, mas o `validate()` devolve uma `list[ValidationError]` (dataclass com `field`, `message` e `recoverable`).
- **Dois `ValidationError`.** O `validators.py` define o próprio `ValidationError`, e por isso o `extract.py` importa o do Pydantic como `PydanticValidationError`. Atenção ao ler os `except`.
- **`build_tool()` e `USER_INSTRUCTION` estão duplicados** nos dois scripts, com uma diferença: só o síncrono diz *"The validator depends on this."* Um módulo compartilhado evitaria que os dois divergissem.
- **O `stop_reason` não é verificado.** Se a resposta for cortada (`max_tokens`) ou recusada (`refusal`), o JSON pode vir incompleto ou fora do schema. O `max_tokens=4096` sobra para estes contratos, mas um documento com centenas de itens poderia esbarrar no limite.
- **O nome da pasta tem um ponto (`poc1.extractor`)**, então ela não pode ser importada como pacote Python. Os scripts rodam direto, e o `from schemas import ...` funciona porque o Python põe a pasta do script no `sys.path`.

## Referências

- [Strict tool use](https://platform.claude.com/docs/en/agents-and-tools/tool-use/strict-tool-use)
- [Structured outputs](https://platform.claude.com/docs/en/build-with-claude/structured-outputs)
- [Batch processing](https://platform.claude.com/docs/en/build-with-claude/batch-processing)
