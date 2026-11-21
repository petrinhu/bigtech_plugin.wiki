# Designer de Níveis (level-designer)

Esta página descreve o agente `level-designer` de forma didática. Se algum termo for novo, consulte o [Glossário](Glossario).

## O que é / cargo

Este agente é o designer de níveis do jogo. Ele projeta o espaço por onde o jogador anda: o layout da fase, os caminhos, os lugares onde é possível ver o inimigo antes de ser visto e os pontos de passagem obrigatórios. Ele também cuida do ritmo, alternando momentos de tensão e de respiro.

## Quando o Claude usa este agente

O Claude Code aciona o designer de níveis quando o pedido é sobre o espaço da fase. Exemplos:

- "Projete a fase da fábrica."
- "O jogador está se perdendo no mapa."
- "Crie um encontro com três inimigos nesta sala."
- "A fase está monótona, ajuste o ritmo."
- "Faça o blockout desta área." (um rascunho em formas simples, antes da arte final)

Ele **não** é acionado para a regra da mecânica (isso é do [Diretor de Criação](Agente-lead-game-designer)), nem para a curva matemática da economia (isso é do [Designer de Economia](Agente-economy-designer)). Para o pass de arte e iluminação, veja o [Diretor de Arte](Agente-art-director).

## O que ele faz

- Projeta a topologia, que é a forma e a ligação entre os espaços.
- Cuida das linhas de visão (*sightlines*), dos pontos de passagem obrigatória (*choke points*) e dos pontos altos de observação (*vantage points*).
- Desenha a curva de ritmo, entre tensão e respiro, e o encontro com inimigos (*encounter design*).
- Usa marcos visuais (*landmarks*) para o jogador se orientar sem mapa.
- Ensina o jogador pelo próprio espaço, sem recorrer a textos longos.
- Faz o blockout e o greybox, versões em formas simples da fase, para testar a jogabilidade antes de gastar tempo com arte.
- Planeja o playtest da fase, a sessão em que jogadores reais percorrem o espaço.

## Cor e camada

Cor azul (agente operacional). Família: Desenvolvimento de jogos.

## Manuais que ele consulta

Ele não depende de um manual específico do plugin. Ele segue o cânone do próprio projeto (veja o [Glossário](Glossario)).

## Exemplo de pedido

Você diz: "Os jogadores passam direto pela ponte e nunca usam a rota de cima." O designer de níveis analisa as linhas de visão, percebe que a rota de cima fica escondida, propõe um marco visual e um item que a revele, e entrega o greybox com as duas versões.

---

Veja também o [Diretor de Criação](Agente-lead-game-designer), o [Designer de Narrativa](Agente-narrative-designer), o [Artista 3D e Rigger](Agente-3d-artist-rigger), o [Diretor de Arte](Agente-art-director) e o [Produtor de Jogos](Agente-game-producer). Voltar para a [Home](Home).
