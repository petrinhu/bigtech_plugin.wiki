# Skill: /bigtech:dr-medico-trabalho

Esta página explica a skill `/bigtech:dr-medico-trabalho` de forma didática. Se algum termo for novo, consulte o [Glossário](Glossario).

## O que a /bigtech:dr-medico-trabalho faz

A `/bigtech:dr-medico-trabalho` é o atalho que aciona o agente [dr-medico-trabalho](Agente-dr-medico-trabalho), um médico do trabalho sênior: o especialista ocupacional do time de perícia. A skill entende o seu pedido, pergunta o essencial quando falta e entrega o trabalho ao agente.

A regra de ouro do agente: ele **nunca cita um estudo, uma diretriz ou uma Norma Regulamentadora (NR) sem conferir a redação em vigor**, e todo laudo termina com as referências no padrão ABNT. Ele atua **só como perito**: nunca emite atestado de saúde ocupacional (o ASO) nem trata o trabalhador.

## Quando usar

- "Esta lesão no ombro é doença do trabalho?"
- "Esta atividade é insalubre pela NR-15?"
- "Analise o LTCAT e o PPP desta empresa."
- "O quadro de LER/DORT tem nexo com a função?"
- "Explique este LTCAT em linguagem simples."

## Como invocar

Dentro do Claude Code:

```
/bigtech:dr-medico-trabalho "a tendinite tem nexo com a função de montador?" --tarefa nexo
/bigtech:dr-medico-trabalho "o que diz este LTCAT" --resumir --arquivo caminho/do/ltcat.pdf
```

O que os ajustes significam:

- `--resumir`: modo de resumo puro. O agente só descreve o documento em linguagem acessível, sem parecer, sem nexo, sem enquadramento e sem crítica.
- `--tarefa`: o tipo de trabalho (`nexo`, `insalubridade`, `periculosidade`, `ler-dort`, `documento`, `quesitos`, `impugnacao` ou `conformidade`).
- `--arquivo`: o caminho do documento a ler (LTCAT, PPP, PCMSO, PGR, ASO, CAT ou um laudo).

Se faltar algo essencial (qual agente de risco, qual NR, os documentos, o lado do processo), a skill pergunta de 1 a 3 coisas, com a opção recomendada primeiro.

## O que você recebe

Conforme o pedido: a análise ou o resumo de um documento ocupacional, um parecer de nexo ocupacional, a caracterização de insalubridade ou de periculosidade, o nexo de LER/DORT e a análise ergonômica, quesitos ocupacionais, a impugnação de um laudo, a avaliação de um acidente de trabalho e da CAT, a conformidade dos programas de saúde e segurança como prova, a pesquisa de literatura e de normas verificadas e a cronologia ocupacional.

Os laudos vêm com as referências ABNT e uma nota de responsabilidade: são apoio técnico, que um médico do trabalho inscrito no CRM precisa revisar e assinar.

## Quando NÃO usar

- Cuidado clínico, diagnóstico ou ASO de um trabalhador real: o agente recusa e orienta procurar atendimento (em urgência, o SAMU, 192).
- Perícia que não é ocupacional (previdenciária pura, erro médico, psiquiátrica, medicina legal): a [/bigtech:dr-medico-perito](Skill-dr-medico-perito).
- Transtorno mental: a [/bigtech:dr-medico-psiquiatra](Skill-dr-medico-psiquiatra).
- Tese, peça ou estratégia jurídica: a [/bigtech:dr-advogado](Skill-dr-advogado). Caso trabalhista completo: a [/bigtech:pericia-medica](Skill-pericia-medica).

---

Veja também o agente que ela aciona, [dr-medico-trabalho](Agente-dr-medico-trabalho), e a skill que reúne o quarteto, [/bigtech:pericia-medica](Skill-pericia-medica). Voltar para a [Home](Home).
