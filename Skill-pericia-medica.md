# Skill: /bigtech:pericia-medica

Esta página explica a skill `/bigtech:pericia-medica` de forma didática. Se algum termo for novo, consulte o [Glossário](Glossario).

## O que a /bigtech:pericia-medica faz

A `/bigtech:pericia-medica` conduz um **caso médico-jurídico** inteiro. Ela reúne o quarteto de especialistas do plugin e decide quem entra, conforme a natureza do caso:

- o [médico-perito](Agente-dr-medico-perito), para a perícia geral (dano corporal, incapacidade física, erro médico, medicina legal);
- o [médico do trabalho](Agente-dr-medico-trabalho), para a perícia ocupacional (acidente de trabalho, doença ocupacional, insalubridade, LER/DORT);
- o [psiquiatra forense](Agente-dr-medico-psiquiatra), para a perícia psiquiátrica (imputabilidade, capacidade civil, dano psíquico, Burnout);
- o [advogado](Agente-dr-advogado), para a tese, a peça e a estratégia jurídica.

Cada um fica no seu papel: os médicos não dão tese jurídica, e o advogado não faz diagnóstico. A perícia médica é o núcleo; o jurídico vem por cima dela.

## Quando usar

Use quando o caso precisa de base médica **e** de trabalho jurídico. Exemplos:

- "Quero impugnar este laudo do INSS."
- "Este acidente de trabalho rende uma ação? Monte a tese."
- "Preciso dos quesitos para a perícia de insalubridade."
- "O réu é imputável? Prepare a defesa."

Se a tarefa for só médica, use o atalho do especialista ([/bigtech:dr-medico-perito](Skill-dr-medico-perito), [/bigtech:dr-medico-trabalho](Skill-dr-medico-trabalho) ou [/bigtech:dr-medico-psiquiatra](Skill-dr-medico-psiquiatra)). Se for só jurídica, use a [/bigtech:dr-advogado](Skill-dr-advogado).

## Como invocar

Dentro do Claude Code:

```
/bigtech:pericia-medica "impugnar o laudo que negou o auxílio-doença" --objetivo impugnar-laudo
/bigtech:pericia-medica "avaliar se a LER tem nexo com o trabalho" --objetivo ler-dort --arquivo caminho/dos/autos.pdf
/bigtech:pericia-medica "caso de Burnout de uma professora" --med_only
```

O que os ajustes significam:

- `--objetivo`: o que o caso busca. Alguns valores: `impugnar-laudo`, `erro-medico-autor`, `defesa-medico`, `formular-quesitos`, `viabilidade`, `doenca-ocupacional`, `insalubridade`, `acidente-trabalho`, `ler-dort`, `imputabilidade`, `capacidade-civil`, `incapacidade-psiquica`, `dano-psiquico` e `burnout`.
- `--arquivo`: o caminho do documento a ler (os autos, o laudo).
- `--med_only`: entrega só a parte médica. O advogado fica como próximo passo opcional, que a skill oferece, sem acionar antes do seu "sim".

Se o objetivo não estiver claro, a skill pergunta de 1 a 3 coisas (objetivo, lado do processo, documentos), com a opção recomendada primeiro.

## Como ela funciona, passo a passo

1. **Entende o caso:** o objetivo, o lado do processo (autor ou réu) e os documentos.
2. **Escolhe o especialista médico** pela natureza do caso. Um caso misto, como um transtorno mental ligado ao trabalho, aciona o psiquiatra e o médico do trabalho juntos.
3. **Define a sequência.** Em geral, o médico vem primeiro e entrega a base técnica; depois o advogado monta a tese ou a peça. A exceção é a formulação de quesitos: ali o advogado define primeiro o que precisa provar, e o médico escreve os quesitos técnicos.
4. **Aciona um especialista de cada vez,** passando o resultado do anterior para o seguinte.
5. **Junta tudo numa resposta única,** que preserva as marcações de verificação de cada especialista e a nota de responsabilidade profissional de cada lado (médica e de advocacia).

## Limites importantes

- Os agentes atuam como **peritos**, nunca como médicos que tratam alguém. Um pedido de cuidado clínico de um paciente real é recusado, e a skill orienta procurar atendimento; risco psíquico vai para a emergência.
- Toda literatura, norma e jurisprudência é **verificada na fonte** antes de ser citada.
- As peças e os laudos são apoio técnico: precisam da revisão e da assinatura de profissionais habilitados antes de qualquer uso no processo.

---

Veja também os quatro especialistas: [médico-perito](Agente-dr-medico-perito), [médico do trabalho](Agente-dr-medico-trabalho), [psiquiatra forense](Agente-dr-medico-psiquiatra) e [advogado](Agente-dr-advogado). Voltar para a [Home](Home).
