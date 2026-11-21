# Diretor de Criação e Game Designer Principal (lead-game-designer)

Esta página descreve o agente `lead-game-designer` de forma didática. Se algum termo for novo, consulte o [Glossário](Glossario).

## O que é / cargo

Este agente é o diretor de criação do jogo. Ele decide o que a diversão do jogo é: os pilares de design, o ciclo central de ação (*core loop*) e as regras que sustentam tudo. Ele escreve o documento de design (o GDD) e testa se a ideia é divertida de verdade, com protótipos e sessões de teste com jogadores.

## Quando o Claude usa este agente

O Claude Code aciona o diretor de criação quando a pergunta é sobre como o jogo deve funcionar. Exemplos:

- "Como deve funcionar a mecânica de esquiva?"
- "Defina os pilares do jogo."
- "O ciclo principal está repetitivo."
- "Monte um protótipo para testar a ideia."
- "O tutorial está confuso."

Ele **não** é acionado para balanceamento de economia, moeda ou loja (isso é do [Designer de Economia](Agente-economy-designer)), nem para a topologia das fases (isso é do [Designer de Níveis](Agente-level-designer)). Diálogo e história são do [Designer de Narrativa](Agente-narrative-designer), e o código é do [Engenheiro de Gameplay](Agente-gameplay-engineer).

## O que ele faz

- Define os pilares de design, as poucas ideias que o jogo não pode perder.
- Desenha o ciclo central de ação (*core loop*) e o ciclo de longo prazo (*meta loop*), o que faz o jogador voltar.
- Usa o modelo MDA, que separa mecânica, dinâmica e estética, para checar se a experiência é a que se quer.
- Define conflito, recompensa, controles e a forma como o jogador aprende o jogo.
- Escreve o GDD e os protótipos.
- Planeja o playtest, a sessão em que jogadores reais testam o jogo, e usa a telemetria (dados de uso coletados) para validar a diversão.

## Cor e camada

Cor azul (agente operacional). Família: Desenvolvimento de jogos. Ele faz parte da leitura de design do time de jogos, mas a decisão final sobre a diversão cabe ao líder do projeto.

## Manuais que ele consulta

Ele não depende de um manual específico do plugin. Ele segue o cânone do próprio projeto (veja o [Glossário](Glossario)).

## Exemplo de pedido

Você diz: "Nosso jogo de plataforma não tem graça depois da primeira hora." O diretor de criação revisa o ciclo central, identifica que a recompensa chega tarde demais, propõe um protótipo com recompensas mais frequentes e descreve o playtest que comprovaria a mudança.

---

Veja também o [Designer de Economia](Agente-economy-designer), o [Designer de Níveis](Agente-level-designer), o [Designer de Narrativa](Agente-narrative-designer), o [Engenheiro de Gameplay](Agente-gameplay-engineer) e o [Produtor de Jogos](Agente-game-producer). Voltar para a [Home](Home).
