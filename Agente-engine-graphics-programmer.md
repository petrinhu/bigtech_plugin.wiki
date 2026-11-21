# Programador de Engine e Gráficos (engine-graphics-programmer)

Esta página descreve o agente `engine-graphics-programmer` de forma didática. Se algum termo for novo, consulte o [Glossário](Glossario).

## O que é / cargo

Este agente é o programador de baixo nível do jogo: a parte que faz o motor (a *engine*) desenhar a tela, calcular a física e usar a memória sem travar. Ele cuida do que o jogador não vê diretamente, mas sente quando falta: a taxa de quadros (o FPS), a fluidez e o consumo de memória da placa de vídeo.

## Quando o Claude usa este agente

O Claude Code aciona o programador de engine quando o problema está no desempenho gráfico ou físico. Exemplos:

- "O jogo engasga nessa cena."
- "Preciso de um shader para a água." (um shader é um pequeno programa que decide a cor de cada pixel)
- "O tempo de quadro subiu para 40 ms."
- "Quantas chamadas de desenho (*draw calls*) essa tela faz?"
- "Essa mecânica é viável com a física atual?"

Ele **não** é acionado para carga e latência de serviço de backend (isso é do [Engenheiro de Performance](Agente-performance-engineer)), nem para a regra da mecânica (isso é do [Engenheiro de Gameplay](Agente-gameplay-engineer)).

## O que ele faz

- Otimiza o pipeline de renderização, comparando o modo *forward* e o *deferred*, duas formas de organizar o desenho da luz.
- Escreve e ajusta shaders.
- Gerencia a memória em tempo de execução, com alocadores e *pools* (reservas de memória reutilizáveis), para evitar pausas.
- Controla o *streaming*, que carrega partes do mundo conforme o jogador se aproxima.
- Implementa física e colisão, incluindo as etapas de detecção aproximada e precisa.
- Faz *profiling*, ou seja, medição detalhada de onde o tempo do quadro está sendo gasto, na CPU e na GPU.

## Cor e camada

Cor azul (agente operacional). Família: Desenvolvimento de jogos.

## Manuais que ele consulta

Ele não depende de um manual específico do plugin. Ele segue o cânone do próprio projeto (veja o [Glossário](Glossario)).

## Exemplo de pedido

Você diz: "A cidade cai para 25 FPS quando há chuva." O programador faz a medição, descobre que a chuva gera partículas demais sem limite de desenho, propõe um agrupamento das partículas e um teto de quantidade, e mostra o tempo do quadro antes e depois.

---

Veja também o [Engenheiro de Gameplay](Agente-gameplay-engineer), o [Artista 3D e Rigger](Agente-3d-artist-rigger), o [Engenheiro de Performance](Agente-performance-engineer), o [Diretor de Arte](Agente-art-director) e o [Engenheiro Backend](Agente-backend-engineer). Voltar para a [Home](Home).
