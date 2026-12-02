# POC 1 — Compactação de contexto (o `/compact` do Claude Code por dentro)

*Corresponde à aula 6.41 (S06-L03), "Multi-Turn State + Conversation Compaction", das [anotações do módulo](../anotacoes_do_modulo.md).*

Conversas longas consomem contexto. Quando você se aproxima do limite da janela de contexto do modelo, há três opções:

1. **Começar uma conversa nova.** Perde tudo: objetivos, decisões, perguntas em aberto.
2. **Editar o histórico à mão.** Trabalhoso e sujeito a erro.
3. **Resumir os turnos antigos e manter os recentes literalmente.** É o padrão de compactação.

O comando `/compact` do Claude Code implementa a opção 3 com um único comando. Esta demo mostra o mecanismo diretamente, pela API da Anthropic, para você ver a contagem real de tokens antes e depois.

## Arquivos

```
compact_demo.py    Simula uma conversa de suporte de 10 turnos, resume os turnos 1..8,
                   mantém os turnos 9..10 literalmente e mostra a contagem de tokens
                   antes e depois. Tem um modo --mock que roda sem chave de API.
```

## Como rodar

A configuração é a mesma do resto do repositório: crie o ambiente virtual, instale o `requirements.txt` da raiz e coloque a `ANTHROPIC_API_KEY` no `.env` da raiz (veja o [README da raiz](../../README.md)). O `load_dotenv()` sobe a partir desta pasta até encontrar esse `.env`.

```bash
python compact_demo.py           # API real: mostra a contagem de tokens de verdade
python compact_demo.py --mock    # determinístico, sem chamadas à API
```

No modo real, o script faz duas chamadas a `count_tokens` (antes e depois) e uma chamada a `messages.create` para gerar o resumo, com `claude-sonnet-4-6`.

## O que observar

- **A diferença de tokens antes e depois.** Na conversa de exemplo, de 10 turnos, o modo com a API real costuma mostrar uma redução de 60–70%. O modo `--mock` mostrou 66,1% (de ~608 para ~206 tokens estimados) na execução de 02/12/2026.
- **O que foi preservado.** O resumo mantém os objetivos do usuário, todas as decisões (valor do reembolso, número de referência, flag na conta), as perguntas em aberto e a causa raiz identificada. Os dois últimos turnos ficam literais, para a conversa continuar com o contexto recente completo.
- **O que se perdeu.** A redação exata, as cortesias e o tom. Se você precisasse da fala literal do cliente para uma revisão de QA, compactar teria sido a escolha errada.

## Reproduzindo no Claude Code

A demo em Python mostra o mecanismo. Para ver o mesmo efeito direto no Claude Code:

1. Abra uma sessão do Claude Code e tenha uma conversa longa (10 ou mais turnos de trabalho de verdade).
2. Digite `/context` para ver o uso atual da janela de contexto.
3. Digite `/compact` para comprimir os turnos antigos num resumo.
4. Digite `/context` de novo: a contagem de tokens cai, geralmente de 50% a 80%.

O `/compact` pode ser usado no meio de uma tarefa. Os turnos recentes ficam literais, então o Claude não perde a continuidade do trabalho em andamento.

## Quando usar o `/compact`

- **Sessões longas de colaboração.** Qualquer coisa acima de ~50k tokens de contexto no Sonnet ou de ~30k no Haiku.
- **Perto do limite de contexto.** Segundo o README original, o Claude Code avisa quando você passa de ~80% da janela, e o `/compact` é a correção rápida.
- **Depois de uma mudança de fase.** Terminou de planejar e vai executar? Compacte os turnos de planejamento antes de escrever código: o plano fica nos seus arquivos e no `CLAUDE.md`, não só no chat.

## Quando NÃO usar o `/compact`

- **Quando você precisa lembrar o texto literal.** Tarefas de extração, revisões de compliance e contextos jurídicos em que a redação exata importa: não compacte. Comece uma sessão nova com a transcrição carregada como arquivo.
- **Quando os turnos "antigos" ainda não envelheceram.** Se uma decisão do turno 3 vai voltar a ser relevante no turno 15, resumir o turno 3 tira um detalhe de que você vai precisar.

## Por que isso importa para o exame

O exame CCA-F (Domain 5, Context Management & Reliability) cobra noção da janela de contexto. Uma alternativa errada comum é "aumentar a janela de contexto" para resolver a pressão de tokens numa sessão longa. A resposta certa é gerenciar o contexto: compactar, acompanhar com `/context`, tirar estado da conversa e levar para arquivos.

Root Cause Bias aplicado à pressão de contexto:

- **Resposta errada:** "aumentar a janela de contexto". O tamanho da janela não é a restrição.
- **Resposta certa:** gerenciar o que fica no contexto. Compactar os turnos antigos, levar o estado para arquivos, usar o `CLAUDE.md` para regras estáveis e skills para procedimentos pontuais.

> **Nota (conferida na documentação em 02/12/2026):**
>
> - **Janela do Sonnet.** O README original diz que a janela do Sonnet "já é de 200k". Hoje o Sonnet 4.6 (o modelo desta demo), o Sonnet 5 e o Sonnet 5.5 têm 1M de tokens; 200K é a janela de modelos mais antigos, como o Haiku 4.5. O argumento do exame não muda: tamanho é capacidade, não solução para atenção (aula 6.39).
> - **Limiar do auto-compact.** As páginas de context window e de custos do Claude Code não falam em aviso a 80% (nem a 95%). O limiar depende do modelo e da configuração e pode ser ajustado com `/autocompact <tokens>`. As faixas de "~50k no Sonnet e ~30k no Haiku" também não são da documentação.
> - **O que sobrevive ao `/compact`.** System prompt, `CLAUDE.md` da raiz, rules sem `paths:`, auto memory e skills invocadas (até 5.000 tokens por skill e 25.000 no total) são reinjetados. Rules com `paths:` e `CLAUDE.md` de subdiretório só voltam quando o arquivo gatilho é lido de novo. Detalhes na nota da aula 6.41 das anotações.

## Referências

- Claude Code, context window (`/context`, `/compact`, `/clear`): `code.claude.com/docs/en/context-window` (o README original apontava para `docs.claude.com/en/docs/claude-code/context`)
- Claude API, endpoint de contagem de tokens: `platform.claude.com/docs/en/build-with-claude/token-counting`
- Claude API, janelas de contexto por modelo: `platform.claude.com/docs/en/build-with-claude/context-windows`
