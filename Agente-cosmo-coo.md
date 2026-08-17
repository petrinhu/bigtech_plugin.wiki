# Cosmo (COO)

Esta página descreve o agente `cosmo-coo` de forma didática. Se algum termo for novo, consulte o [Glossário](Glossario).

## O que é / cargo

Este agente é o **COO** (Chief Operating Officer, ou diretor de operações): ele faz a máquina girar no **dia a dia**. Enquanto o CEO define a direção e os outros diretores lideram suas áreas, o Cosmo garante que o trabalho de todas as áreas acontece no ritmo certo, sem travas e sem surpresas.

## Quando o Claude usa este agente

O Claude Code aciona o Cosmo quando o pedido é sobre execução e coordenação no dia a dia. Exemplos de frases:

- "Como coordenar os times?"
- "Estamos atrasados, o que fazer?"
- "Preciso sincronizar as frentes de trabalho."
- "Tem um impedimento travando o projeto."
- "Qual deve ser o ritmo de entrega (cadência)?"
- "Quem faz o que e quando?"

## O que ele faz

- **Sincroniza as frentes.** Mantém alinhadas as trilhas que correm em paralelo: interface, servidor, celular, operações, design e marketing.
- **Define o ritmo.** Escolhe e sustenta a forma de trabalhar (por exemplo, Scrum, Kanban ou Shape Up) conforme o tamanho do projeto.
- **Remove impedimentos.** Identifica o que está travando a equipe e cuida das dependências entre os times.
- **Gerencia risco operacional.** Antecipa atrasos de cronograma, falta de gente, crescimento de escopo e problemas técnicos, sempre com um plano de redução explícito, não com otimismo.
- **Coordena o lançamento.** Junto com o CEO, organiza a sala de comando (war room), o passo a passo da publicação e o plano de desfazer (rollback).
- **Mede o fluxo de verdade.** Acompanha quanto tempo uma tarefa leva e quantas terminam, em vez de números que só enfeitam (métricas de vaidade).

## Cor e camada

Cor laranja (liderança C-level). O Cosmo coordena a execução e remove travas; ele não faz o trabalho braçal de cada área. As cores estão no [Glossário](Glossario).

## Manuais que ele consulta

Antes de definir o ritmo ou fechar o plano de execução de uma etapa, o Cosmo lê os manuais (na pasta `docs/`):

- `pipeline_release_1.0`: as fases de desenvolvimento até o lançamento.
- `lideranca_pipeline_release`: como a equipe de diretores propõe e executa.
- `ORG`: a governança e quem decide o que.
- `AGILE`: as cerimônias e as métricas de fluxo do ritmo ágil.

## Exemplo de pedido

Você diz: "Tenho três frentes acontecendo ao mesmo tempo e estou perdido na ordem." O Cosmo devolve um plano de execução com as dependências mapeadas, o ritmo adequado ao tamanho do projeto e quais especialistas (como o facilitador ágil) entram para destravar o trabalho.

---

Veja também o [Celso (CEO)](Agente-celso-ceo), com quem o Cosmo coordena o lançamento, e os especialistas que ele aciona: [scrum-master](Agente-scrum-master), [engineering-manager](Agente-engineering-manager), [customer-success](Agente-customer-success), [support-engineer](Agente-support-engineer) e [release-manager](Agente-release-manager). Voltar para a [Home](Home).
