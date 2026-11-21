# Skill: /bigtech:proj_jogo

Esta página explica a skill `/bigtech:proj_jogo` de forma didática. Se algum termo for novo, consulte o [Glossário](Glossario).

## O que a /bigtech:proj_jogo faz

A `/bigtech:proj_jogo` conduz o **desenvolvimento de um jogo do início ao fim**. Ela faz pelo jogo o que a [/bigtech:proj_software](Skill-proj_software) faz por um software comum: organiza o trabalho em 5 grandes fases e aciona, em cada uma, os especialistas certos. A diferença é o time: aqui entram os agentes de design de jogo, arte, áudio, narrativa e código de jogo.

O nome vem de "projeto de jogo". A skill cobre também as etapas de produção típicas de jogos: pré-produção, produção, alpha, beta, versão final (gold) e a operação depois do lançamento (live ops).

## Quando usar

Use a `/bigtech:proj_jogo` quando pensar em frases como:

- "Vou fazer um jogo."
- "Criar um game."
- "Quero participar de uma game jam."
- "Estruturar o projeto do meu jogo."
- "Montar um protótipo de jogo."

Para software que não é jogo, a rota é a [/bigtech:proj_software](Skill-proj_software).

## Como invocar

Dentro do Claude Code:

```
/bigtech:proj_jogo
/bigtech:proj_jogo "jogo de plataforma 2D para uma game jam de fim de semana"
```

Antes de chamar qualquer agente, a skill identifica o essencial: o tamanho do time, a plataforma (web, celular, computador, console), o gênero e o estilo, se o jogo terá operação contínua depois do lançamento, a forma de cobrança, as regras que se aplicam (classificação etária, caixas-surpresa, privacidade), o modo multijogador e a engine (veja o [Glossário](Glossario)). Se faltar alguma coisa, ela pergunta de 1 a 3 itens, não mais.

## A regra de ouro: uma game jam não é um grande estúdio

Uma game jam de 48 horas não precisa de documentos longos, de um guia de arte de 200 páginas nem de uma esteira de publicação complexa. A skill calibra sempre pela escala de **níveis G0 a G4**:

| Nível | Tamanho | Quem trabalha |
|---|---|---|
| G0 | game jam ou protótipo, 1 ou 2 pessoas | 1 ou 2 agentes especialistas sob demanda; o foco é descobrir se a ideia é divertida |
| G1 | projeto hobby, 1 a 3 pessoas | design de jogo, direção de arte leve, narrativa se houver história, e os especialistas necessários |
| G2 | indie pequeno, 3 a 8 pessoas | entram a produção, o áudio próprio, a modelagem 3D, a animação e os testes de jogo |
| G3 | indie médio ou AA, 8 a 25 pessoas | times dedicados de narrativa, níveis e economia, gestão e segurança |
| G4 | AAA, grande estúdio, mais de 50 pessoas | o time completo, com operação contínua e conformidade regulada |

Em todos os níveis, inclusive no G0, quem implementa é um agente especialista. A conversa principal só confere, despacha e relata.

## As 5 fases

1. **Concepção e design:** pilares do jogo, ciclo central de ação, documento de design (o GDD) e protótipos.
2. **Implementação:** mecânicas, arte, áudio, animação e narrativa.
3. **Dados e IA do jogo:** telemetria e, quando houver, recursos de inteligência artificial dentro do jogo.
4. **Qualidade, segurança e conformidade:** testes de jogo (playtests), proteção contra trapaça, classificação etária e documentação.
5. **Integração contínua e operação:** publicação de versões e, quando o jogo vive depois do lançamento, a operação contínua (live ops).

## A narrativa tem dois papéis

Quando o jogo tem história, a skill separa dois especialistas: o [Designer de Narrativa](Agente-narrative-designer) desenha a estrutura (enredo, ramificações de diálogo, pistas), e o [Escritor de Narrativa](Agente-narrative-writer) redige a prosa final das falas e descrições. Um não faz o trabalho do outro.

## Segurança desde o início

Como na skill de software, a segurança entra cedo e na medida do tamanho: um protótipo offline quase não precisa; um jogo com contas, compras dentro do jogo ou multijogador precisa de cuidado contra trapaça e fraude desde o desenho.

## Relação com as outras skills

- A [/bigtech:bigtech](Skill-bigtech) monta a equipe de liderança e manda os projetos de jogo para esta skill.
- Para planejar as tarefas do jogo na melhor ordem, use a [/bigtech:tab_pendencias](Skill-tab_pendencias).

---

Veja também os agentes do time de jogos: [Produtor de Jogos](Agente-game-producer), [Diretor de Criação](Agente-lead-game-designer), [Engenheiro de Gameplay](Agente-gameplay-engineer) e os demais na [Home](Home). Voltar para a [Home](Home).
