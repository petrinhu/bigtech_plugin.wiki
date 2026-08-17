# Engenheiro de QA (qa-engineer)

Esta página descreve o agente `qa-engineer` de forma didática. Se algum termo for novo, consulte o [Glossário](Glossario).

## O que é / cargo

Este agente é o especialista em **qualidade e testes**. Ele garante que o software faz o que promete e que mudanças novas não quebram o que já funcionava.

## Quando o Claude usa este agente

Quando você pede coisas como "criar um plano de testes", "escrever testes para isso", "qual a cobertura", "por que esse teste falhou", "tem algum bug", "como testar este fluxo" ou "garantir que não quebrou nada".

## O que ele faz

- Planeja a **estratégia de testes** (quais tipos de teste e em que proporção: unidade, integração, ponta a ponta).
- Escreve testes automatizados e também faz teste exploratório (uso manual em busca de problemas).
- Valida os **critérios de aceitação** (as condições que dizem que uma funcionalidade está pronta).
- Previne **regressões** (quando algo que funcionava volta a quebrar) com uma suíte de testes estável.
- Relata bugs com um passo a passo mínimo para reproduzir o problema.
- Mede cobertura de forma útil (focada no que é crítico), não só por número.

## Cor e camada

Cor azul (agente operacional). Família: Engenharia.

## Manuais que ele consulta

- `TESTES`: os tipos de teste e as suítes de qualidade do projeto.
- `CONTRACT`: o padrão de código que os testes ajudam a garantir.
- `AUDITORIAS`: os checklists de revisão de qualidade.

## Exemplo de pedido

"Escreva os testes para o módulo de login." Ele propõe a estratégia, cobre os casos importantes (sucesso, senha errada, conta bloqueada) e deixa a suíte pronta para rodar a cada mudança.

---

Veja também [Agente-tech-lead](Agente-tech-lead), [Agente-release-manager](Agente-release-manager) e o C-level que coordena a engenharia, [Agente-caetano-cto](Agente-caetano-cto). Voltar para a [Home](Home).
