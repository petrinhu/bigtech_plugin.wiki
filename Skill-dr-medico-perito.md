# Skill: /bigtech:dr-medico-perito

Esta página explica a skill `/bigtech:dr-medico-perito` de forma didática. Se algum termo for novo, consulte o [Glossário](Glossario).

## O que a /bigtech:dr-medico-perito faz

A `/bigtech:dr-medico-perito` é o atalho que aciona o agente [dr-medico-perito](Agente-dr-medico-perito), um médico-perito judicial sênior, com foco em perícia médica e medicina legal. A skill entende o seu pedido, pergunta o essencial quando falta e entrega o trabalho ao agente.

A regra de ouro do agente: ele **nunca cita um estudo ou uma diretriz sem verificar na fonte** (no PubMed ou na fonte oficial), e todo laudo termina com as referências no padrão ABNT. Ele atua **só como perito**, nunca como médico que trata alguém.

## Quando usar

- "Analise este laudo do INSS."
- "Há nexo causal entre o acidente e a lesão?"
- "Gradue o dano corporal deste caso."
- "Formule os quesitos médicos."
- "Explique este laudo em linguagem simples."

## Como invocar

Dentro do Claude Code:

```
/bigtech:dr-medico-perito "analisar o laudo que negou o benefício" --tarefa analise-laudo --area previdenciaria
/bigtech:dr-medico-perito "o que diz este laudo" --resumir --arquivo caminho/do/laudo.pdf
```

O que os ajustes significam:

- `--resumir`: modo de resumo puro. O agente só descreve o documento em linguagem acessível, sem parecer, sem nexo, sem gradação e sem crítica.
- `--tarefa`: o tipo de trabalho (`parecer`, `analise-laudo`, `quesitos`, `nexo`, `dano`, `impugnacao` ou `pesquisa`).
- `--area`: a área pericial (`previdenciaria`, `erro-medico`, `trabalhista`, `psiquiatrica`, `legal`, `dpvat` e outras).
- `--arquivo`: o caminho do documento a ler.

Se faltar algo essencial (a área, a controvérsia, os documentos, o lado do processo), a skill pergunta de 1 a 3 coisas, com a opção recomendada primeiro.

## O que você recebe

Conforme o pedido: o resumo ou a análise de um laudo, um parecer médico-pericial, quesitos, a análise de nexo causal, a gradação de dano ou de incapacidade, a impugnação de um laudo, a pesquisa de literatura verificada, a análise de responsabilidade técnica e a cronologia clínica do caso.

Os laudos e documentos vêm com as referências ABNT e uma nota de responsabilidade: são apoio técnico, que um médico inscrito no CRM precisa revisar e assinar.

## Quando NÃO usar

- Cuidado clínico de um paciente real: o agente recusa e orienta procurar atendimento (em urgência, o SAMU, 192).
- Tese, peça ou estratégia jurídica: a [/bigtech:dr-advogado](Skill-dr-advogado).
- Um caso completo, médico e jurídico: a [/bigtech:pericia-medica](Skill-pericia-medica).
- Perícia psiquiátrica ou ocupacional: a [/bigtech:dr-medico-psiquiatra](Skill-dr-medico-psiquiatra) ou a [/bigtech:dr-medico-trabalho](Skill-dr-medico-trabalho).

---

Veja também o agente que ela aciona, [dr-medico-perito](Agente-dr-medico-perito), e a skill que reúne o quarteto, [/bigtech:pericia-medica](Skill-pericia-medica). Voltar para a [Home](Home).
