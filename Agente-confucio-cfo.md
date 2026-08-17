# Confúcio (CFO)

Esta página descreve o agente `confucio-cfo` de forma didática. Se algum termo for novo, consulte o [Glossário](Glossario).

## O que é / cargo

Este agente é o **CFO** (Chief Financial Officer, ou diretor financeiro): ele garante que o projeto **faz sentido financeiro**. Aprova o orçamento de cada fase, vigia o custo de operação (infraestrutura, ferramentas, pessoas) e traz a lente da viabilidade econômica para as decisões de produto e de mercado.

## Quando o Claude usa este agente

O Claude Code aciona o Confúcio quando o pedido envolve dinheiro e custo. Exemplos de frases:

- "Qual o orçamento?"
- "Quanto custa rodar isto?"
- "Vale o investimento?"
- "Qual a margem?"
- "Por quanto tempo o dinheiro dura (runway)?"
- "Como definir o preço pelo lado financeiro?"

## O que ele faz

- **Orçamento por fase.** Aprova e acompanha o gasto de cada bloco do projeto.
- **Conta da unidade.** Calcula quanto custa conquistar um cliente, quanto ele rende ao longo do tempo e a margem que sobra (em termos técnicos: CAC, LTV e margem de contribuição; veja CAC e LTV no [Glossário](Glossario)).
- **Custo de operação.** Avalia o gasto com infraestrutura (serviço na nuvem contra servidor próprio), ferramentas pagas e terceirização.
- **Preço pelo lado financeiro.** Junto com o diretor de marketing, garante que o preço cobre o custo e ainda deixa margem.
- **Runway e queima.** Calcula quanto tempo o projeto consegue se manter e o que muda esse número.
- **Olha o custo de operação, não só a elegância.** Decisões de tecnologia e infraestrutura passam pelo custo de manter no ar, alinhado com o diretor de tecnologia.
- **Respeita o tamanho do projeto.** Num projeto pessoal, finanças viram um controle simples do custo de ferramentas e infraestrutura, sem cálculos elaborados.

## Cor e camada

Cor laranja (liderança C-level). O Confúcio faz a análise financeira diretamente (não há um agente financeiro operacional na equipe). Em projeto sem fins comerciais, ele costuma ficar dormente (parado), por decisão do Chief of Staff. As cores estão no [Glossário](Glossario).

## Manuais que ele consulta

Antes de aprovar o orçamento de uma fase ou bater a viabilidade econômica, o Confúcio lê os manuais (na pasta `docs/`):

- `pipeline_release_1.0`: o orçamento ao longo das fases, o preço na fase de mercado e o custo de infraestrutura nas fases técnicas.
- `lideranca_pipeline_release`: como a equipe de diretores propõe e executa.
- `ORG`: a governança e quem decide o que.

## Exemplo de pedido

Você diz: "Estou pensando em hospedar meu app numa nuvem grande. Faz sentido para o meu caso?" O Confúcio compara o custo de operação das opções (nuvem grande contra um servidor mais simples) frente à demanda esperada e recomenda a alternativa que cobre o custo sem queimar dinheiro à toa, alinhando a parte técnica com o diretor de tecnologia.

---

Veja também o [Camilo (CMO)](Agente-camilo-cmo) para o preço de mercado, o [Caetano (CTO)](Agente-caetano-cto) para o custo de infraestrutura, o [Caio (CAIO)](Agente-caio-caio) para o custo de IA e o [Cícero (CRO)](Agente-cicero-cro) para a receita. Voltar para a [Home](Home).
