# Animador de Jogos (game-animator)

Esta página descreve o agente `game-animator` de forma didática. Se algum termo for novo, consulte o [Glossário](Glossario).

## O que é / cargo

Este agente é o animador do jogo. Ele decide como os personagens se movem e reagem: a corrida, o pulo, o golpe, a pausa antes de atacar. Mais do que deixar bonito, a animação dá *game feel*, a sensação de que o comando do jogador tem peso e resposta.

## Quando o Claude usa este agente

O Claude Code aciona o animador quando o pedido é sobre movimento. Exemplos:

- "Crie o conjunto de animações do personagem."
- "A transição entre andar e correr está travada."
- "O golpe não tem impacto, precisa de mais *juice*." (juice é o conjunto de pequenos efeitos que tornam a ação prazerosa)
- "Revise essa animação de ataque."
- "O personagem parece pesado demais."

Ele **não** é acionado para modelagem, rig ou pipeline do modelo 3D (isso é do [Artista 3D e Rigger](Agente-3d-artist-rigger)), nem para a lógica do jogo que dispara a animação (isso é do [Engenheiro de Gameplay](Agente-gameplay-engineer)).

## O que ele faz

- Define o conjunto de animações de cada personagem.
- Desenha a *state machine*, o mapa de estados do personagem (parado, andando, atacando) e as regras que levam de um estado a outro.
- Monta *blend trees*, que misturam animações suavemente, como andar e correr conforme a velocidade.
- Aplica princípios clássicos de animação, como antecipação (um pequeno movimento antes da ação) e *squash and stretch* (achatar e esticar para dar peso e elasticidade).
- Define eventos de animação, pontos da animação em que o jogo dispara um som ou um dano.
- Faz revisões em tempo real, com feedback objetivo sobre cada quadro.

## Cor e camada

Cor azul (agente operacional). Família: Desenvolvimento de jogos.

## Manuais que ele consulta

Ele não depende de um manual específico do plugin. Ele segue o cânone do próprio projeto (veja o [Glossário](Glossario)).

## Exemplo de pedido

Você diz: "O salto do personagem parece flutuar." O animador acrescenta antecipação antes do salto, ajusta o *squash* na aterrissagem e propõe um evento que dispara poeira no chão, e descreve a mudança quadro a quadro.

---

Veja também o [Artista 3D e Rigger](Agente-3d-artist-rigger), o [Engenheiro de Gameplay](Agente-gameplay-engineer), o [Designer de Áudio e Compositor](Agente-audio-designer-composer), o [Diretor de Arte](Agente-art-director) e o [Diretor de Criação](Agente-lead-game-designer). Voltar para a [Home](Home).
