# Skill: /bigtech:dr-medico-psiquiatra

Esta página explica a skill `/bigtech:dr-medico-psiquiatra` de forma didática. Se algum termo for novo, consulte o [Glossário](Glossario).

## O que a /bigtech:dr-medico-psiquiatra faz

A `/bigtech:dr-medico-psiquiatra` é o atalho que aciona o agente [dr-medico-psiquiatra](Agente-dr-medico-psiquiatra), um psiquiatra forense sênior: o especialista psiquiátrico do time de perícia. A skill entende o seu pedido, pergunta o essencial quando falta e entrega o trabalho ao agente.

A regra de ouro do agente: ele **nunca cita um estudo, uma diretriz, um código da CID ou uma resolução do CFM sem verificar**, e todo laudo termina com as referências no padrão ABNT. Ele atua **só como perito**, nunca como médico que trata alguém. E fica muito atento ao Burnout: avisa quando um laudo mistura Burnout e depressão de forma incompatível ou quando falta o nexo com o trabalho.

## Quando usar

- "Avalie a imputabilidade deste caso."
- "Há incapacidade civil ou necessidade de curatela?"
- "O quadro é Burnout ou depressão?"
- "Redija o laudo pericial psiquiátrico."
- "Impugne este laudo psiquiátrico."

## Como invocar

Dentro do Claude Code:

```
/bigtech:dr-medico-psiquiatra "avaliar a capacidade civil para a curatela" --tarefa capacidade-civil
/bigtech:dr-medico-psiquiatra "o que diz este laudo" --resumir --arquivo caminho/dos/autos.pdf
```

O que os ajustes significam:

- `--resumir`: modo de resumo puro. O agente só descreve o documento em linguagem acessível, sem parecer, sem diagnóstico, sem nexo e sem conduta.
- `--tarefa`: o tipo de trabalho (`imputabilidade`, `capacidade-civil`, `incapacidade-psiquica`, `dano-psiquico`, `burnout`, `eem`, `laudo`, `quesitos` ou `impugnacao`). O EEM é o Exame do Estado Mental.
- `--arquivo`: o caminho do documento a ler.

Antes de redigir um laudo, o agente repassa com você uma lista de decisões técnicas (por exemplo, o diagnóstico, a data de início da incapacidade e o prognóstico). Se faltar algo essencial, a skill pergunta de 1 a 3 coisas, com a opção recomendada primeiro.

## O que você recebe

Conforme o pedido: um laudo pericial psiquiátrico completo, um parecer ou uma assistência técnica, a avaliação de imputabilidade, de capacidade ou de incapacidade, o Exame do Estado Mental estruturado, a análise de nexo psíquico (inclusive de Burnout), quesitos, a impugnação de um laudo ou um resumo.

Os laudos vêm com as referências ABNT e uma nota de responsabilidade: são apoio técnico, que um médico inscrito no CRM (com título de especialista em Psiquiatria, quando exigido) precisa revisar e assinar.

## Quando NÃO usar

- Cuidado clínico de um paciente real: o agente recusa e orienta procurar atendimento. Em risco real (de suicídio ou de violência), ele orienta a emergência: o CVV (188), o CAPS e o SAMU (192).
- Perícia que não é psiquiátrica (dano corporal, erro médico, medicina legal): a [/bigtech:dr-medico-perito](Skill-dr-medico-perito).
- Perícia ocupacional (insalubridade, LER/DORT, documentos de segurança do trabalho): a [/bigtech:dr-medico-trabalho](Skill-dr-medico-trabalho).
- Tese ou peça jurídica: a [/bigtech:dr-advogado](Skill-dr-advogado). Caso completo: a [/bigtech:pericia-medica](Skill-pericia-medica).

---

Veja também o agente que ela aciona, [dr-medico-psiquiatra](Agente-dr-medico-psiquiatra), e a skill que reúne o quarteto, [/bigtech:pericia-medica](Skill-pericia-medica). Voltar para a [Home](Home).
