# Produtor de Jogos (game-producer)

Esta página descreve o agente `game-producer` de forma didática. Se algum termo for novo, consulte o [Glossário](Glossario).

## O que é / cargo

Este agente é o produtor do jogo: quem cuida do cronograma, dos marcos e dos riscos de produção. Ele faz as equipes de design, arte, áudio e código andarem juntas, e avisa cedo quando uma delas está prestes a atrasar as outras.

## Quando o Claude usa este agente

O Claude Code aciona o produtor quando a pergunta é sobre prazo e risco de um jogo. Exemplos:

- "Quanto falta para o alpha?"
- "Estamos atrasados no projeto de jogo."
- "Monte o cronograma com os marcos até o lançamento."
- "Vale terceirizar a arte de personagens?"
- "Faça o post-mortem do protótipo."

Ele **não** é acionado para produtos que não são jogos, com cronograma e prioridade de operação (isso é do [COO](Agente-cosmo-coo)), nem para o desenho da mecânica (isso é do [Diretor de Criação](Agente-lead-game-designer)).

## O que ele faz

- Define os marcos (*milestones*) do projeto, com critérios claros do que precisa estar pronto em cada um.
- Mantém o *RAID log*, o registro de riscos, premissas, questões e dependências.
- Monta o cronograma em alto nível e acompanha o status semanal.
- Controla mudanças de escopo, para que nada entre no jogo sem trocar algo de lugar.
- Planeja a terceirização de arte e de áudio, com entregas e critérios de aceite.
- Conduz a certificação e o post-mortem, a análise honesta do que deu certo e do que deu errado ao fim do projeto.

## Cor e camada

Cor azul (agente operacional). Família: Desenvolvimento de jogos.

## Manuais que ele consulta

- `CONTRACT`: o contrato de qualidade do projeto, que ele trata como a autoridade de onde derivam os pilares e os marcos do jogo.

## Exemplo de pedido

Você diz: "A arte de cenário está três semanas atrasada e isso afeta o alpha." O produtor atualiza o registro de riscos, mostra quais marcos dependem da cena, propõe duas saídas (cortar um nível ou terceirizar parte da arte) e registra a decisão para o líder aprovar.

---

Veja também o [Diretor de Criação](Agente-lead-game-designer), o [Designer de Níveis](Agente-level-designer), o [Designer de Áudio e Compositor](Agente-audio-designer-composer), o [Scrum Master](Agente-scrum-master) e o [Gerente de Release](Agente-release-manager). Voltar para a [Home](Home).
