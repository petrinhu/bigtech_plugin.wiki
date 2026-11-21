# Designer de Economia (economy-designer)

Esta página descreve o agente `economy-designer` de forma didática. Se algum termo for novo, consulte o [Glossário](Glossario).

## O que é / cargo

Este agente é o designer de economia do jogo. Ele modela como o dinheiro e os recursos entram e saem do jogo: quanto o jogador ganha, quanto ele gasta e como isso evolui ao longo do tempo. Ele faz essas contas em planilha e em Python antes de qualquer código ser escrito, para não descobrir um desequilíbrio depois do lançamento.

## Quando o Claude usa este agente

O Claude Code aciona o designer de economia quando o pedido trata de recursos e de preço. Exemplos:

- "A moeda está inflacionando, o que fazer?"
- "Defina a taxa de drop de itens raros."
- "Monte a curva de progressão para os primeiros 30 níveis."
- "Quero uma loja com season pass."
- "O jogador fica rico fácil no começo."

Ele **não** é acionado para a mecânica que gera a economia (isso é do [Diretor de Criação](Agente-lead-game-designer)), nem para implementar a economia no código (isso é do [Engenheiro de Gameplay](Agente-gameplay-engineer)). Análise de comportamento de clientes, como churn ou teste A/B de preço, é do [Cientista de Dados](Agente-data-scientist).

## O que ele faz

- Mapeia as fontes (*faucets*, por onde o recurso entra) e os ralos (*sinks*, por onde ele sai).
- Separa as moedas: a *soft* é a que se ganha jogando; a *hard* é a que se compra com dinheiro real.
- Define as taxas de drop, incluindo o *pity*, um mecanismo que garante um item raro depois de muitas tentativas.
- Desenha curvas de progressão, para o avanço não ficar lento nem rápido demais.
- Projeta a loja, o season pass e os sistemas de sorteio (gacha).
- Simula tudo em planilha e em Python antes de passar para a implementação.

## Cor e camada

Cor azul (agente operacional). Família: Desenvolvimento de jogos.

## Manuais que ele consulta

Ele não depende de um manual específico do plugin. Ele segue o cânone do próprio projeto (veja o [Glossário](Glossario)).

## Exemplo de pedido

Você diz: "Os jogadores estão acumulando moeda e a loja não vende mais nada." O designer identifica as fontes que estão acima dos ralos, propõe novos ralos (como itens de upgrade caros), simula o efeito ao longo de 60 dias e entrega a planilha com os números antes e depois.

---

Veja também o [Diretor de Criação](Agente-lead-game-designer), o [Engenheiro de Gameplay](Agente-gameplay-engineer), o [Designer de Níveis](Agente-level-designer), o [Cientista de Dados](Agente-data-scientist) e o [Especialista em Compliance e Jurídico](Agente-compliance-legal) (que cuida da conformidade legal de sorteios e caixas-surpresa). Voltar para a [Home](Home).
