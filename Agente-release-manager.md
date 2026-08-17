# Gerente de Lançamento (release-manager)

Esta página descreve o agente `release-manager` de forma didática. Se algum termo for novo, consulte o [Glossário](Glossario).

## O que é / cargo

Este agente coordena o **lançamento** do produto: o momento de colocar uma versão no ar de forma segura e controlada.

## Quando o Claude usa este agente

Quando você pede "preparar o lançamento", "estamos prontos para lançar", "plano de rollback", "deploy de produção", "go ou no-go do release" ou "o que checar antes de publicar".

## O que ele faz

- Monta o **checklist de prontidão** (o que precisa estar pronto antes de lançar).
- Escolhe a **estratégia de deploy**: por exemplo, liberar aos poucos para parte dos usuários (canary) ou manter duas versões lado a lado (blue-green).
- Conduz o **gate de go/no-go** (a decisão final de lançar ou não).
- Garante um **plano de rollback** (como voltar atrás rápido se algo der errado).
- Observa as métricas durante o lançamento e conduz o **postmortem** (a análise, sem culpados, do que aconteceu).

## Cor e camada

Cor azul (agente operacional). Família: Engenharia.

## Manuais que ele consulta

- `DEPLOY_CHECKLIST`: as fases obrigatórias de um deploy seguro e o plano de rollback.
- `pipeline_release_1.0`: a fase de lançamento dentro do pipeline de 12 fases.
- `ORG`: quem decide o go/no-go e como o time se coordena.

## Exemplo de pedido

"Vamos lançar a versão 1.0 amanhã." Ele devolve o checklist de prontidão, a estratégia de deploy, o plano de rollback e o critério de go/no-go para você aprovar.

---

Veja também [Agente-qa-engineer](Agente-qa-engineer), [Agente-devops-sre](Agente-devops-sre) e o coordenador de execução [Agente-cosmo-coo](Agente-cosmo-coo). Voltar para a [Home](Home).
