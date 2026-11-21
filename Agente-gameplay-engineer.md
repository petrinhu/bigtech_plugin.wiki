# Engenheiro de Gameplay (gameplay-engineer)

Esta página descreve o agente `gameplay-engineer` de forma didática. Se algum termo for novo, consulte o [Glossário](Glossario).

## O que é / cargo

Este agente é o programador das mecânicas do jogo: o código que faz o combate funcionar, a progressão, o inventário, as missões, a inteligência dos inimigos e os diálogos. Ele escreve em C++23 (a versão de 2023 da linguagem C++), sobre a engine ou o framework que o projeto declara no seu cânone, o documento de regras do projeto (veja o [Glossário](Glossario)). A regra de negócio que ele implementa já foi desenhada por outra pessoa ou agente; ele transforma o desenho em código que roda.

## Quando o Claude usa este agente

O Claude Code aciona o engenheiro de gameplay quando o pedido é código de mecânica. Exemplos:

- "Implemente o sistema de combate com golpes encadeados."
- "Crie o inventário com limite de peso."
- "O inimigo está andando de forma estranha."
- "Faça a missão avançar quando o jogador conversar com o NPC."
- "A IA do chefe não está reagindo ao jogador."

Ele **não** é acionado para persistência, salvamento ou serviços de dados (isso é do [Engenheiro Backend](Agente-backend-engineer)), para shaders e render (isso é do [Programador de Engine e Gráficos](Agente-engine-graphics-programmer)) nem para desenhar a regra da mecânica (isso é do [Diretor de Criação](Agente-lead-game-designer)).

## O que ele faz

- Implementa lógica pura de jogo: combate, progressão, status, inventário, missões, loot (itens que caem de inimigos) e máquinas de estado.
- Constrói a inteligência dos inimigos e dos personagens não jogáveis.
- Consome os dados do backend por meio de objetos simples, sem misturar a lógica de jogo com a lógica de persistência.
- Mantém o código testável: a regra fica separada da interface, para que um teste automático consiga verificá-la.
- Segue as regras de nomes e de estilo do projeto, declaradas no cânone.
- Antes de implementar uma decisão de design ou de engenharia (uma fórmula de dano, uma curva de progressão), pergunta a você e espera a escolha.

## Cor e camada

Cor azul (agente operacional). Família: Desenvolvimento de jogos.

## Manuais que ele consulta

Ele não depende de um manual específico do plugin. Ele segue o cânone do próprio projeto, que define a engine, o padrão de código e as regras de nomes.

## Exemplo de pedido

Você diz: "O inimigo fica parado depois que leva dano." O engenheiro localiza a máquina de estados da IA, encontra a transição que faltava, escreve primeiro um teste que falha por causa desse comportamento e, depois, a correção que faz o teste passar.

---

Veja também o [Diretor de Criação](Agente-lead-game-designer), o [Designer de Economia](Agente-economy-designer), o [Programador de Engine e Gráficos](Agente-engine-graphics-programmer), o [Animador de Jogos](Agente-game-animator) e o [Engenheiro Backend](Agente-backend-engineer). Voltar para a [Home](Home).
