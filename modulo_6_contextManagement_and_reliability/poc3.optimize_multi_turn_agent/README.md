# POC 3 — Otimizar o custo de um agente com prefixo compartilhado

*Corresponde à aula 6.44 (S06/L06), "Demo — Optimize a Multi-Turn Agent for Cost and Context", das [anotações do módulo](../anotacoes_do_modulo.md).*

Um agente de suporte ao cliente roda de duas formas, com o uso de tokens e o custo de cada chamada lado a lado:

- **baseline:** sem cache;
- **otimizado:** com `cache_control` no system prompt e nas tools.

Cada uma das cinco perguntas de usuário é uma **chamada independente à API**, e não uma conversa de vários turnos. O que as chamadas compartilham é o prefixo estável (system prompt + definições de tools), que é exatamente o que o `cache_control` cacheia. Isso reproduz o padrão comum em produção de um agente de suporte que atende muitas requisições independentes com as mesmas instruções e o mesmo conjunto de tools.

## Arquivos

```
agent_config.py     System prompt, definições das tools e as cinco perguntas de usuário
optimize_agent.py   Roda os dois modos, calcula o custo a partir de response.usage e imprime a comparação
```

## Como rodar

A configuração é a mesma do resto do repositório: crie o ambiente virtual, instale o `requirements.txt` da raiz e coloque a `ANTHROPIC_API_KEY` no `.env` da raiz (veja o [README da raiz](../../README.md)). O `load_dotenv()` sobe a partir desta pasta até encontrar esse `.env`.

```bash
python optimize_agent.py
```

O script chama a API de verdade: são 10 chamadas a `messages.create` com `claude-sonnet-4-6`, 5 no baseline e 5 com cache.

## O que observar

- **Baseline:** toda chamada paga o preço cheio de entrada, e `cache_read_input_tokens` fica em 0.
- **Com cache:** a chamada 1 paga o prêmio de 1,25x da escrita no cache. As chamadas 2–5 pagam a leitura de cache a 0,1x (90% de desconto). O README original diz que a taxa de acerto do cache sobe para ~80% ao longo da execução (veja a nota abaixo).
- **Redução total:** numa demo de 5 chamadas, o custo total costuma cair de 40% a 60%. Com sessões mais longas, ou com mais chamadas independentes compartilhando o mesmo prefixo, a economia se aproxima do caso documentado da Notion (~90%).

## Notas

- **Preços do Sonnet 4.6, por MTok:** $3 de entrada, $15 de saída, $0,30 de leitura de cache e $3,75 de escrita de cache (5 minutos). Estão fixos no código do `optimize_agent.py`, para deixar a conta transparente.
- **O `cache_control` vai no ÚLTIMO bloco estável:** a última definição de tool e o bloco do system prompt (aula 6.40).

> **Nota (conferida no código e na documentação em 02/12/2026):**
>
> - **A taxa de acerto do script não é ~80%.** O `optimize_agent.py` calcula `cache_read / (cache_read + input_tokens)`, e a escrita no cache (`cache_creation_input_tokens`) fica fora da conta. Com um prefixo de milhares de tokens e perguntas curtas, o resultado fica perto de 100%: a demo da aula mostrou 99,8%. Os ~80% seriam a fração de chamadas que leram do cache (4 de 5), que é outra métrica.
> - **A ordem dos breakpoints.** O prefixo é montado na ordem tools → system → messages, então o breakpoint da última tool fica antes do breakpoint do system. O do system já cacheia tools e system juntos; o da última tool só ajuda quando o system muda e as tools não.
> - **O prêmio da escrita é pago uma vez só** enquanto as chamadas chegarem a menos de 5 minutos uma da outra, porque cada leitura renova o TTL sem custo.
> - **Modelos mais novos.** Os preços fixos no código são os do Sonnet 4.6. Trocar o `MODEL` sem atualizar as constantes deixa a conta errada. No Sonnet 5.5, por exemplo, o preço é $2/$10 por MTok e a leitura de cache sai a $0,10 (0,05x). O mínimo cacheável também varia por modelo: 1.024 tokens no Sonnet 4.6 e 512 nos modelos 5.x.

## Referências

- Claude API, prompt caching: `platform.claude.com/docs/en/build-with-claude/prompt-caching`
- Claude API, preços: `platform.claude.com/docs/en/about-claude/pricing`
