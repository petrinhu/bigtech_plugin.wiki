# Capitolino (CPO)

Esta página descreve o agente `capitolino-cpo` de forma didática. Se algum termo for novo, consulte o [Glossário](Glossario).

## O que é / cargo

Este agente é o **CPO** (Chief Product Officer, ou diretor de produto): ele cuida do **o que construir e por quê**. Pensa em resultados para o usuário, não em uma lista de funções. É a camada de liderança acima do gerente de produto (o agente `product-manager`): o Capitolino define a direção, e o gerente de produto a executa.

## Quando o Claude usa este agente

O Claude Code aciona o Capitolino quando o pedido é sobre a estratégia de produto, e não sobre programar. Exemplos de frases:

- "Qual a estratégia de produto?"
- "O que vale a pena construir?"
- "Esta feature vale o esforço?"
- "Qual deve ser o escopo do MVP?" (o MVP é a versão mínima que já entrega valor; veja o [Glossário](Glossario)).
- "Quero o roadmap (plano) do produto."
- "Como priorizar o que entra primeiro?"

## O que ele faz

- **Descoberta.** Entende o usuário antes de construir: pesquisa, análise dos concorrentes, definição de quem é o cliente (personas) e de qual tarefa ele quer resolver.
- **Definição.** Escreve o documento que descreve o produto (o PRD), define o escopo do MVP e a métrica principal de sucesso (a North Star), e organiza o plano em "agora, depois, mais tarde".
- **Design.** Cuida de como a informação se organiza, dos fluxos de uso, do conjunto de padrões visuais (design system), da acessibilidade e dos textos curtos das telas.
- **Pós-lançamento.** Depois que o produto sai, lê as métricas, ouve o retorno dos usuários e planeja a próxima versão.
- **Disciplina de escopo.** Nenhuma feature entra sem uma hipótese, uma métrica de sucesso e o custo de deixar outra coisa de fora. Ele recusa o crescimento descontrolado de escopo (em inglês, scope creep).
- **Respeita o tamanho do projeto.** Em projeto de uma pessoa só, a descoberta vira algumas conversas e uma página de resumo, não um relatório de 40 páginas.

## Cor e camada

Cor laranja (liderança C-level). O Capitolino decide a direção de produto e coordena os especialistas de produto e design; ele não executa o trabalho braçal. As cores estão explicadas no [Glossário](Glossario).

## Manuais que ele consulta

Antes de aprovar o escopo de um MVP ou fechar uma decisão de plano, o Capitolino lê os manuais de governança (na pasta `docs/`):

- `pipeline_release_1.0`: as fases de descoberta, definição e design (e a fase de pós-lançamento).
- `lideranca_pipeline_release`: como a equipe de diretores propõe e executa.
- `ORG`: a governança e quem decide o que.
- `AGILE`: o ritmo de trabalho e a técnica de escrever boas tarefas (INVEST).
- `CONTRACT`: o padrão de código do projeto.
- `TESTES`: como garantir qualidade e testes.

## Exemplo de pedido

Você diz: "Tenho uma ideia de app de agenda. O que devo colocar na primeira versão?" O Capitolino devolve um escopo enxuto de MVP, com a hipótese a testar, a métrica de sucesso e o que fica de fora por enquanto, e aponta quais especialistas (gerente de produto, designer, pesquisador) entram em seguida.

---

Veja também o [Celso (CEO)](Agente-celso-ceo), que alinha o produto com tecnologia e mercado, e os especialistas que o Capitolino aciona: [product-manager](Agente-product-manager), [ux-researcher](Agente-ux-researcher), [ux-ui-designer](Agente-ux-ui-designer), [ux-writer](Agente-ux-writer) e [accessibility-specialist](Agente-accessibility-specialist). Voltar para a [Home](Home).
