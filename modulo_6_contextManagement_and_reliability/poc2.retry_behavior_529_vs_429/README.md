# POC 2 — Comportamento de retry: 429 x 529

*Corresponde à aula 6.42 (S06-L04), "Reliability Patterns — Timeouts, Backoff, Degradation", das [anotações do módulo](../anotacoes_do_modulo.md).*

Dois códigos de erro HTTP que o SDK da Anthropic devolve para você. Na rede, os dois parecem o mesmo "espere um pouco", mas as causas e as respostas certas são completamente diferentes:

| Código | Significado | Alcance | Sua resposta |
|------|---------|-------|---------------|
| **429** — `rate_limit_error` | A cota por minuto ou por dia da SUA organização acabou. | Só a sua organização. | Diminua a taxa de chamadas. Enfileire antes de chamar. Compre mais cota se for persistente. |
| **529** — `overloaded_error` | A plataforma da Anthropic está sem capacidade agora. | Todo mundo na plataforma. | Espere passar, com backoff com jitter. Considere a Batches API ou um modelo de fallback. |

Os dois aceitam retry. O SDK tenta de novo automaticamente nos dois casos, até `max_retries` vezes (padrão 2), com backoff exponencial. O que muda é **o que você faz quando o SDK desiste.**

## Arquivos

```
retry_demo.py     Provoca os dois códigos de forma determinística com httpx.MockTransport.
                  Nenhuma chamada real à API: nenhum token gasto.
```

## Como rodar

A configuração é a mesma do resto do repositório: crie o ambiente virtual e instale o `requirements.txt` da raiz (veja o [README da raiz](../../README.md)). Não precisa de chave de API, porque todas as respostas vêm do `MockTransport`.

```bash
python retry_demo.py           # roda os dois cenários
python retry_demo.py 429       # só o cenário do 429
python retry_demo.py 529       # só o cenário do 529
```

## O que observar

- **Cada cenário espera antes de falhar.** É o backoff exponencial embutido no SDK entre os retries. O padrão do SDK é 2 retries, com backoff começando em ~500 ms e dobrando a cada tentativa. Esta demo usa `max_retries=1`, então cada cenário leva bem menos de um segundo (veja as Notas abaixo).
- **O tipo da exceção é diferente:** `RateLimitError` no 429 e `OverloadedError` no 529. As duas são subclasses de `APIStatusError`, então um `except APIStatusError` também pega o 529.
- **O backoff recomendado na aplicação é diferente.** No 429, respeite o header `Retry-After` que o servidor mandar (o SDK já faz isso). O 529 normalmente vem sem `Retry-After` e pede um backoff exponencial mais longo, com jitter, para não sobrecarregar a plataforma quando ela se recuperar.
- **A resposta organizacional é mais diferente ainda.** O 429 é um problema "do seu lado" (cota, limitação de vazão, filas). O 529 é um problema "do lado da Anthropic" (esperar, mover para Batches, cair para um modelo menos disputado).

## Por que isso importa para o exame

O exame CCA-F distingue explicitamente esses dois códigos. O README original cita o Domain 5, Task Statement 5.3 — Reliability Patterns; os slides da Seção 6 não citam esse número. Uma alternativa errada comum é "tentar de novo com um `max_retries` maior" para um 429: está errada porque o problema de fundo é cota, não uma falha passageira. Outra alternativa errada comum é "pedir aumento de rate limit" para um 529: está errada porque o 529 vem da plataforma, não da sua organização.

Root Cause Bias aplicado a retries:

- **429:** a resposta errada é "tentar com mais força". A certa é "parar de mandar mais trabalho do que a sua cota permite".
- **529:** a resposta errada é "pedir mais cota". A certa é "esperar mais entre as tentativas, ou mandar o trabalho por um canal que não esteja degradado agora".

## Notas (adaptações feitas neste repositório)

- **`httpx2` no lugar de `httpx`.** O script original fazia `import httpx` e o `requirements.txt` da pasta pedia `httpx>=0.27.0`. O `requirements.txt` da raiz fixa `anthropic>=2.12.0`, e o `anthropic` 2.x é construído sobre o `httpx2`: passar um `httpx.Client` comum dá `TypeError: Invalid http_client argument; Expected an instance of httpx2.Client`. O script agora faz `import httpx2 as httpx` (`retry_demo.py:22`), e o resto do código ficou igual. O `httpx2` já vem com o `anthropic` e tem os mesmos `MockTransport`, `Client`, `Request` e `Response`, então nenhuma dependência nova foi necessária. O `requirements.txt` original (`anthropic>=0.116.0`) também instalaria o `anthropic` 2.x e cairia no mesmo erro.
- **A exceção do 529 é `OverloadedError`.** O README original dizia que o 529 aparece como `APIStatusError`. Com o `anthropic` 2.12, ele vem como `OverloadedError`, uma subclasse de `APIStatusError`. O `except APIStatusError` do script continua pegando o erro e imprime o nome da classe que pegou.
- **Execução conferida (02/12/2026, `.venv` da raiz, `anthropic` 2.12.0).** Os dois cenários terminaram com exit code 0. O 429 levantou `RateLimitError` depois de 0,7 s e o 529 levantou `OverloadedError` depois de 0,4 s, cada um depois de um retry do SDK (`max_retries=1`).
- **Configuração compartilhada.** O `requirements.txt` e o `.env.example` desta pasta foram removidos em favor dos arquivos da raiz. A demo não precisa de chave de API.
- **O que mais foi conferido no SDK e na documentação** (detalhes na aula 6.42 das anotações):
  - o jitter do SDK só **reduz** a espera, em até 25% (`1 - 0.25 * random()`); não é ±25%;
  - o SDK também tenta de novo nos status 408, 409, em todo status ≥ 500 e em erros de conexão, e obedece ao header `x-should-retry`;
  - nem todo 429 se resolve esperando: o 429 também cobre o teto de gasto mensal do tier.

## Referências

- Claude API, erros: `platform.claude.com/docs/en/api/errors` (códigos de erro, incluindo o 529 `overloaded_error`)
- Claude API, rate limits: `platform.claude.com/docs/en/api/rate-limits` (tratamento do 429)
- O README original também apontava para `docs.claude.com/en/api/overloaded-error`, que não foi conferido.
