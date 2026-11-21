# Designer de Áudio e Compositor (audio-designer-composer)

Esta página descreve o agente `audio-designer-composer` de forma didática. Se algum termo for novo, consulte o [Glossário](Glossario).

## O que é / cargo

Este agente é o designer de áudio e o compositor do jogo. Ele decide a trilha musical, os efeitos sonoros, a mixagem, as falas dos personagens e o orçamento de áudio (quanto de memória e de canais sonoros o jogo pode usar). Ele também usa o som como ferramenta de emoção: uma melodia recorrente (*leitmotiv*) ou um silêncio no momento certo podem criar tensão.

## Quando o Claude usa este agente

O Claude Code aciona o designer de áudio quando o pedido envolve som. Exemplos:

- "Preciso de uma trilha para a fase da floresta."
- "Os efeitos de passos estão repetitivos."
- "O mix está embolado quando há muitos sons ao mesmo tempo."
- "Crie um tema musical para o vilão" (um leitmotiv).
- "Integre essa música com o Wwise" (um middleware, programa intermediário que organiza os sons no jogo).

Ele **não** decide a mecânica que dispara o som (isso é do [Diretor de Criação](Agente-lead-game-designer)), nem escreve o código que toca o áudio (isso é do [Engenheiro de Gameplay](Agente-gameplay-engineer)).

## O que ele faz

- Define os pilares sonoros do jogo, a identidade que o som deve transmitir.
- Projeta os efeitos sonoros (*sound design*), desde o tiro até o ambiente.
- Compõe trilhas e planeja a transição entre elas, para não cortar a música de forma brusca.
- Cuida da mixagem: o equilíbrio entre música, efeitos e falas, para que nada se perca.
- Planeja as falas e o diálogo (VO, de *voice over*).
- Integra o áudio com middlewares como o Wwise, o FMOD ou o MetaSounds, que organizam os sons dentro da engine.
- Controla o orçamento de áudio e de memória, para o som não travar o jogo.

## Cor e camada

Cor azul (agente operacional). Família: Desenvolvimento de jogos.

## Manuais que ele consulta

Ele não depende de um manual específico do plugin. Ele segue o cânone do próprio projeto (veja o [Glossário](Glossario)).

## Exemplo de pedido

Você diz: "Quero que a cidade pareça abandonada." O designer propõe um ambiente com poucos sons, um tema musical que aparece só em momentos específicos e um silêncio calculado antes de um evento importante, e descreve como montar isso no middleware.

---

Veja também o [Diretor de Criação](Agente-lead-game-designer), o [Engenheiro de Gameplay](Agente-gameplay-engineer), o [Diretor de Arte](Agente-art-director), o [Especialista em Acessibilidade](Agente-accessibility-specialist) (legendas e áudio acessível) e o [Produtor de Jogos](Agente-game-producer). Voltar para a [Home](Home).
