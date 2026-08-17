# Designer de UX e UI (ux-ui-designer)

Esta página descreve o agente `ux-ui-designer` de forma didática. Se algum termo for novo, consulte o [Glossário](Glossario).

## O que é / cargo

Este agente desenha **como o produto funciona e se parece para o usuário**: as telas, os fluxos e a interface. UX é a experiência de uso; UI é a interface visual em si.

## Quando o Claude usa este agente

Quando você pede "como deve ficar esta tela", "desenhar o fluxo", "wireframe", "design system", "está confuso para o usuário", "qual o melhor jeito de mostrar isso" ou fala em jornada do usuário.

## O que ele faz

- Estrutura a **jornada do usuário** e os **fluxos** (o caminho que a pessoa percorre para realizar uma tarefa).
- Cria **wireframes** (rascunhos da tela) e descreve a organização da informação.
- Define o **design system** e os **tokens** (as peças reutilizáveis: cores, tipos, espaçamentos, componentes), para tudo ficar consistente.
- Cuida dos **estados** de cada tela (vazio, carregando, erro, sucesso) e das microinterações.
- Aplica heurísticas de usabilidade e cuida de hierarquia, contraste e foco.

## Cor e camada

Cor azul (agente operacional). Família: Produto, UX e Design.

## Manuais que ele consulta

- `ORG`: onde o design entra no fluxo de produto e com quem se coordena.
- `pipeline_release_1.0`: as fases de produto e usabilidade.

## Exemplo de pedido

"Como deve ser a tela de checkout?" Ele propõe o fluxo, o wireframe, os estados (carrinho vazio, pagamento recusado) e os componentes do design system, para você escolher.

---

Veja também [Agente-ux-writer](Agente-ux-writer), [Agente-art-director](Agente-art-director), [Agente-accessibility-specialist](Agente-accessibility-specialist) e o C-level de produto [Agente-capitolino-cpo](Agente-capitolino-cpo). Voltar para a [Home](Home).
