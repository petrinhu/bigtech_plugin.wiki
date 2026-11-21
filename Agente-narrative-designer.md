# Designer de Narrativa (narrative-designer)

Esta página descreve o agente `narrative-designer` de forma didática. Se algum termo for novo, consulte o [Glossário](Glossario).

## O que é / cargo

Este agente é o arquiteto da história do jogo. Ele projeta a estrutura: o enredo, os arcos dos personagens, a ordem dos acontecimentos (os *beats*), as ramificações de diálogo e a bíblia de lore, que é o conjunto de regras e fatos do mundo. Ele não escreve o texto final das cenas; ele entrega o plano que outro agente redige.

## Quando o Claude usa este agente

O Claude Code aciona o designer de narrativa quando o pedido é sobre a estrutura da história. Exemplos:

- "Monte o arco do personagem principal."
- "Crie a árvore de diálogo para o mercador."
- "Escreva a bíblia de lore do reino." (o conjunto de regras e fatos do mundo)
- "O jogador não entende a história." (diagnóstico de ludonarrativa, a relação entre história e jogabilidade)
- "Onde plantar a pista que explica a reviravolta?" (*foreshadowing*)

Ele **não** redige a prosa final de uma cena ou capítulo (isso é do [Escritor de Narrativa](Agente-narrative-writer)), nem escreve a microcópia de botões e telas (isso é do [Redator de UX](Agente-ux-writer)).

## O que ele faz

- Constrói a arquitetura do enredo, com começo, meio e fim e os pontos de virada.
- Define os arcos dos personagens e as fichas que descrevem cada um.
- Desenha as ramificações de diálogo, mostrando as escolhas do jogador e as consequências.
- Monta a bíblia de lore e o checklist de worldbuilding (construção do mundo).
- Usa o *foreshadowing*, a pista plantada cedo para a revelação ser compreensível depois.
- Diagnostica problemas entre história e mecânica, quando o que o jogo faz contradiz o que a história diz.
- Entrega um blueprint para o Escritor de Narrativa, com a estrutura pronta para a redação.

## Cor e camada

Cor azul (agente operacional). Família: Desenvolvimento de jogos.

## Manuais que ele consulta

Ele não depende de um manual específico do plugin. Ele segue o cânone do próprio projeto (veja o [Glossário](Glossario)).

## Exemplo de pedido

Você diz: "A traição do mentor precisa fazer sentido, mas sem entregar tudo cedo." O designer de narrativa propõe três pistas espalhadas em atos diferentes, um beat de revelação e uma ramificação de diálogo que permite ao jogador descobrir a traição antes ou depois, e entrega o blueprint para a redação.

---

Veja também o [Escritor de Narrativa](Agente-narrative-writer), o [Revisor Textual](Agente-revisor-textual), o [Diretor de Criação](Agente-lead-game-designer), o [Designer de Níveis](Agente-level-designer) e o [Redator de UX](Agente-ux-writer). Voltar para a [Home](Home).
