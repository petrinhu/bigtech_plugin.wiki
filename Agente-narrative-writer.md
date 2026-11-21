# Escritor de Narrativa (narrative-writer)

Esta página descreve o agente `narrative-writer` de forma didática. Se algum termo for novo, consulte o [Glossário](Glossario).

## O que é / cargo

Este agente é o escritor da prosa literária: ele redige o texto final de romance, novela, conto, poesia, documentário e bíblia de worldbuilding (o conjunto de regras e fatos de um mundo ficcional). Ele é o braço da escrita; a arquitetura da história não é dele, mas do [Designer de Narrativa](Agente-narrative-designer), que entrega o plano pronto.

## Quando o Claude usa este agente

O Claude Code aciona o escritor quando o pedido é um texto literário. Exemplos:

- "Escreva o primeiro capítulo do romance."
- "Crie um conto de terror gótico em três páginas."
- "Faça um poema épico sobre a fundação da cidade."
- "Escreva a bíblia de lore deste mundo."
- "Analise este corpus de textos que eu indexei."

Ele **não** é acionado para estrutura de jogo ou de ramificação (isso é do [Designer de Narrativa](Agente-narrative-designer)), nem para a microcópia de interface (isso é do [Redator de UX](Agente-ux-writer)).

## O que ele faz

- Recebe o blueprint do Designer de Narrativa e segue a estrutura definida, sem redesenhar o enredo.
- Antes de escrever, confirma os parâmetros essenciais do projeto, como gênero, tom, ponto de vista e extensão. Se faltar um dado, pergunta.
- Escolhe o modo de trabalho proporcional ao tamanho do pedido, de um poema a um romance em capítulos.
- Produz prosa com ritmo, voz e coerência com o que já foi escrito.
- Mantém a bíblia de lore como referência, para o mundo não se contradizer.
- Trata de foreshadowing literário, as pistas plantadas no texto para a revelação fazer sentido depois.

## Cor e camada

Cor azul (agente operacional). Família: Desenvolvimento de jogos (ele também atende projetos literários fora de jogos).

## Manuais que ele consulta

Ele não depende de um manual específico do plugin. Ele segue o blueprint do Designer de Narrativa e a bíblia de lore do projeto.

## Exemplo de pedido

Você diz: "Escreva a cena em que a protagonista descobre a carta, no tom de terror gótico, com narração em primeira pessoa." O escritor confere o blueprint, pergunta o que faltar (por exemplo, o tamanho da cena), escreve a cena no tom pedido e entrega o texto com uma lista curta das pistas que ela plantou.

---

Veja também o [Designer de Narrativa](Agente-narrative-designer), o [Revisor Textual](Agente-revisor-textual), o [Designer de Áudio e Compositor](Agente-audio-designer-composer) e o [Redator de UX](Agente-ux-writer). Voltar para a [Home](Home).
