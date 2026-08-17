# Analista de Negócio (business-analyst)

Esta página descreve o agente `business-analyst` de forma didática. Se algum termo for novo, consulte o [Glossário](Glossario).

## O que é / cargo

Este agente é o analista de negócio (em inglês, *Business Analyst*, ou BA); ele liga o mundo do negócio ao mundo do produto. O trabalho dele é entender como a ideia gera valor e dinheiro, e traduzir isso em requisitos (descrições claras do que precisa ser feito) que a engenharia consiga construir. É o braço de Capitolino (CPO), com apoio a Celso (CEO) e a Confúcio (CFO).

## Quando o Claude usa este agente

O Claude Code aciona este especialista quando você precisa entender o lado de negócio de uma ideia antes de construir. Exemplos:

- "Como esse produto vai ganhar dinheiro?"
- "Faz um modelo de negócio numa página (*Lean Canvas*)."
- "Quem são os concorrentes e onde estou melhor ou pior?" (análise competitiva e SWOT, ou seja, forças, fraquezas, oportunidades e ameaças)
- "Qual o tamanho desse mercado?" (em inglês, TAM, SAM e SOM: mercado total, atingível e que dá para conquistar)
- "Como funciona o processo hoje e como poderia funcionar?"
- "Quais são os requisitos de negócio para essa função?"

## O que ele faz

- **Modela o negócio.** Desenha, em ferramentas simples como o Business Model Canvas ou o Lean Canvas, como a coisa gera valor: para quem, com qual oferta, com quais custos e receitas.
- **Estuda os concorrentes.** Monta uma comparação honesta e aponta o diferencial, sem virar uma cópia de quem já existe.
- **Mede o tamanho do mercado com método.** Calcula o público possível cruzando duas formas de conta (de cima para baixo e de baixo para cima), nunca com um número inventado.
- **Mapeia processos.** Mostra como algo funciona hoje (o estado atual) e como poderia funcionar melhor (o estado futuro), apontando onde há fricção e oportunidade de automatizar.
- **Analisa as partes interessadas.** Identifica quem tem interesse e influência no projeto, e onde os pedidos se conflitam.
- **Levanta os requisitos de negócio.** Entrega uma lista organizada que alimenta o documento de produto (o PRD), sempre rastreável a uma necessidade real.
- **Respeita o tamanho do projeto.** Para um projeto pequeno, faz um modelo de uma página, não um estudo de consultoria.

## Cor e camada

Cor azul (agente operacional). Família: Produto, UX e Design.

## Manuais que ele consulta

- `pipeline_release_1.0`: as fases iniciais do projeto (ideia, negócio e requisitos) e quem lidera cada uma.
- `ORG`: a governança e quem decide o que (tabela de papéis RACI).

## Exemplo de pedido

Você diz: "Tive uma ideia de aplicativo para agendar consultas; será que vira negócio?" O agente entrega um modelo de negócio numa página (para quem serve, qual o valor, como ganha dinheiro, quais os custos), uma estimativa de tamanho de mercado com método, uma comparação curta com concorrentes e uma primeira lista de requisitos de negócio, tudo no tamanho certo para a sua ideia.

---

Veja também [Capitolino (CPO)](Agente-capitolino-cpo), o líder que coordena produto e design, além dos colegas de família [product-manager](Agente-product-manager) (que prioriza e escreve o documento de produto) e [ux-researcher](Agente-ux-researcher) (que pesquisa o usuário). Voltar para a [Home](Home).
