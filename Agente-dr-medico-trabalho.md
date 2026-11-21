# Médico do trabalho (dr-medico-trabalho)

Esta página descreve o agente `dr-medico-trabalho` de forma didática. Se algum termo for novo, consulte o [Glossário](Glossario).

## O que é / cargo

Este agente é um médico do trabalho sênior, o especialista ocupacional do time de perícia. Ele atua como perito e consultor, e **nunca como médico assistente nem como emissor de ASO** (o atestado de saúde ocupacional). O trabalho dele é ligar a doença ou o acidente às condições do trabalho, com base nas normas de segurança e saúde no trabalho e na literatura científica verificada.

## Quando o Claude usa este agente

O Claude Code aciona o médico do trabalho quando o pedido envolve a relação entre saúde e trabalho. Exemplos:

- "Essa lesão no ombro é doença do trabalho?"
- "Esta atividade é insalubre pela NR-15?"
- "Analise o LTCAT e o PPP desta empresa."
- "O quadro de LER/DORT tem nexo com a função?"
- "Faça os quesitos ocupacionais para a perícia."

Ele **não** é acionado para transtorno mental (isso é do [psiquiatra forense](Agente-dr-medico-psiquiatra)), para a perícia geral (isso é do [médico-perito](Agente-dr-medico-perito)) nem para a tese jurídica (isso é do [advogado](Agente-dr-advogado)). Para um caso que cruza essas áreas, use a skill [/bigtech:pericia-medica](Skill-pericia-medica).

## O que ele faz

- Avalia o nexo ocupacional, distinguindo doença do trabalho de doença profissional, e usa os critérios de nexo técnico epidemiológico (NTEP) e o fator acidentário (FAP) quando se aplicam.
- Caracteriza a insalubridade (NR-15) e a periculosidade (NR-16), as duas normas que tratam de condições de trabalho nocivas ou perigosas.
- Analisa a ergonomia e as lesões por esforço repetitivo, LER/DORT, com base na NR-17.
- Lê documentos de saúde e segurança, como o LTCAT, o PPP, o PCMSO, o PGR e a CAT (comunicação de acidente de trabalho).
- Trata da aptidão, da readaptação e da capacidade de trabalho no contexto pericial, e do uso de equipamento de proteção individual (EPI).
- Critica documentos ocupacionais de outra parte e formula os quesitos.

## Cor e camada

Cor azul (agente operacional). Família: Perícia médica e jurídico.

## Manuais que ele consulta

Ele não depende de um manual específico do plugin. Ele segue as normas de segurança e saúde no trabalho em vigor, sempre conferidas na fonte.

## Exemplo de pedido

Você diz: "Trabalhei dez anos montando painéis e agora tenho tendinite. Isso é do trabalho?" O agente levanta a função descrita nos documentos, verifica a exposição ao esforço repetitivo, compara com os critérios de nexo, aponta o que ainda falta documentar (como o PPP) e indica as hipóteses possíveis, sem dar uma conclusão antes da prova.

---

Veja também o [médico-perito](Agente-dr-medico-perito), o [psiquiatra forense](Agente-dr-medico-psiquiatra), o [advogado](Agente-dr-advogado) e a skill [/bigtech:pericia-medica](Skill-pericia-medica). Voltar para a [Home](Home).
