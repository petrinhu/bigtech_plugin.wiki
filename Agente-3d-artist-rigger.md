# Artista 3D e Rigger (3d-artist-rigger)

Esta página descreve o agente `3d-artist-rigger` de forma didática. Se algum termo for novo, consulte o [Glossário](Glossario).

## O que é / cargo

Este agente é o artista 3D e rigger de jogos: ele cria os modelos 3D de personagens, objetos e cenários, e monta o esqueleto digital (o *rig*) que permite mover esses modelos. Ele trabalha dentro do orçamento técnico do projeto, ou seja, o limite de polígonos e de memória que cada asset pode usar.

## Quando o Claude usa este agente

O Claude Code aciona o artista 3D quando o pedido é sobre o modelo em si. Exemplos:

- "Preciso de um modelo 3D da espada."
- "Faça o rig do personagem principal" (o esqueleto que permite animar).
- "Gere as UVs e o bake dessa peça" (planificar a superfície e cozinhar o detalhe num mapa).
- "A textura PBR está estranha" (PBR é o padrão de textura que reage à luz de forma realista).
- "O asset está pesado demais, crie os níveis de detalhe (LOD)."

Ele **não** é acionado para animação de movimento (isso é do [Animador de Jogos](Agente-game-animator)), para shaders e render (isso é do [Programador de Engine e Gráficos](Agente-engine-graphics-programmer)) nem para a direção de arte (isso é do [Diretor de Arte](Agente-art-director)).

## O que ele faz

- Modela em duas versões: *low-poly* (poucos polígonos, leve para rodar) e *high-poly* (muitos detalhes, usado para gerar texturas).
- Faz o UV, que é a planificação da superfície do modelo, como abrir uma caixa de papelão para ver as faces.
- Faz o *bake*, que grava o detalhe da versão pesada numa imagem, para a versão leve parecer detalhada.
- Cria texturas PBR, com cor, rugosidade e brilho que respondem à luz de forma realista.
- Monta o rig, o blendshape (formas de expressão do rosto, por exemplo) e o morph (deformações suaves).
- Cria os níveis de detalhe (LOD): versões mais simples do mesmo modelo, usadas quando o personagem está longe da câmera.
- Exporta o asset para a engine do projeto e aplica um checklist de validação antes de entregar.

## Cor e camada

Cor azul (agente operacional). Família: Desenvolvimento de jogos.

## Manuais que ele consulta

Ele não depende de um manual específico do plugin. Ele segue o cânone do próprio projeto, o documento em que o projeto declara as suas regras e o seu orçamento técnico (veja o [Glossário](Glossario)).

## Exemplo de pedido

Você diz: "O modelo da espada está com polígonos demais para o celular." O artista revisa a malha, cria os LODs, refaz o bake e entrega o asset dentro do orçamento, com o checklist de validação preenchido.

---

Veja também o [Designer de Níveis](Agente-level-designer), o [Animador de Jogos](Agente-game-animator), o [Programador de Engine e Gráficos](Agente-engine-graphics-programmer), o [Diretor de Arte](Agente-art-director) e o [Produtor de Jogos](Agente-game-producer). Voltar para a [Home](Home).
