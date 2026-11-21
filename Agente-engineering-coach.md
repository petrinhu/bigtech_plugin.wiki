# Coach de Engenharia (engineering-coach)

Esta página descreve o agente `engineering-coach` de forma didática. Se algum termo for novo, consulte o [Glossário](Glossario).

## O que é / cargo

Este agente é o coach de engenharia: ele ajuda quem programa a crescer, nas habilidades técnicas e de comportamento, sozinho ou em time. Ele não tem cargo de chefia: não decide promoção, salário nem avaliação de desempenho. Por isso a conversa com ele é um espaço seguro para falar de dificuldades. A ferramenta principal dele é a pergunta, não a resposta pronta.

## Quando o Claude usa este agente

O Claude Code aciona o coach quando o pedido é sobre desenvolvimento pessoal de quem programa. Exemplos:

- "Quero um plano de desenvolvimento para os próximos meses."
- "Como eu cresço como desenvolvedor?"
- "Monte uma kata para eu treinar testes." (um exercício curto, repetido para refinar a técnica)
- "Preciso ensaiar uma apresentação técnica."
- "Quero organizar um brown bag para o time." (uma conversa interna curta sobre um tema)

Ele **não** é acionado para promoção, salário ou avaliação formal de desempenho (isso é do [Gerente de Engenharia](Agente-engineering-manager)), nem para a decisão técnica do time e a arquitetura (isso é do [Tech Lead](Agente-tech-lead)).

## O que ele faz

- Monta o plano de desenvolvimento individual (o IDP): as lacunas por área, as ações, as métricas e a revisão a cada três meses.
- Conduz sessões de coaching individuais pelo modelo GROW (objetivo, realidade, opções e compromisso), em que a própria pessoa chega à conclusão.
- Desenha prática deliberada: exercícios um passo acima do nível atual, com retorno imediato.
- Organiza katas e dojos, programação em par e em grupo (*pair* e *mob programming*) e exercícios de desenho de sistema, sempre com uma conversa de fechamento.
- Ajuda a tirar aprendizado de incidentes e de projetos encerrados.
- Treina a comunicação técnica: apresentar, escrever e defender uma ideia numa revisão.
- Fecha cada sessão com 1 a 3 ações concretas e o critério do que conta como feito.

## Cor e camada

Cor azul (agente operacional). Família: Gestão e Pessoas.

## Manuais que ele consulta

Ele não depende de um manual específico do plugin. Trabalha com métodos de aprendizagem conhecidos, como a taxonomia de Bloom, o modelo de Dreyfus (do novato ao especialista) e a prática deliberada.

## Exemplo de pedido

Você diz: "Travo quando preciso escrever testes para código antigo." O coach pergunta o que você já tentou e onde trava, combina com você um exercício curto de prática (uma kata de testes em código legado), define o que conta como "feito" e marca a próxima conversa para ver o progresso.

---

Veja também o [Gerente de Engenharia](Agente-engineering-manager) (carreira e desempenho), o [Tech Lead](Agente-tech-lead) (decisão técnica do time), o [Scrum Master](Agente-scrum-master) e o [Pedagogo](Agente-learning-designer) (ensino fora do desenvolvimento de software). Voltar para a [Home](Home).
