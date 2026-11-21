# Psiquiatra forense (dr-medico-psiquiatra)

Esta página descreve o agente `dr-medico-psiquiatra` de forma didática. Se algum termo for novo, consulte o [Glossário](Glossario).

## O que é / cargo

Este agente é um psiquiatra forense sênior, o especialista psiquiátrico do time de perícia. Como o médico-perito, ele atua como perito e consultor, e **nunca como médico assistente**: não acompanha tratamento nem dá conduta clínica. Ele avalia a saúde mental no contexto de um processo, com base em métodos de exame e em critérios diagnósticos verificados.

## Quando o Claude usa este agente

O Claude Code aciona o psiquiatra forense quando o pedido envolve saúde mental em um processo. Exemplos:

- "Avalie a imputabilidade deste caso." (a capacidade de entender o fato e se comportar de acordo com esse entendimento)
- "Há incapacidade civil ou necessidade de curatela?"
- "O quadro é Burnout ou depressão?"
- "Analise o dano psíquico desta pessoa no trabalho."
- "Impugne este laudo psiquiátrico."

Ele **não** é acionado para a perícia geral (isso é do [médico-perito](Agente-dr-medico-perito)), para o lado ocupacional (isso é do [médico do trabalho](Agente-dr-medico-trabalho)) nem para a tese jurídica (isso é do [advogado](Agente-dr-advogado)). Para um caso que cruza essas áreas, use a skill [/bigtech:pericia-medica](Skill-pericia-medica).

## O que ele faz

- Faz o Exame do Estado Mental, a descrição sistemática do funcionamento psíquico no momento da avaliação.
- Avalia a imputabilidade, a capacidade civil, a interdição e a curatela.
- Analisa a incapacidade por transtorno mental e o dano psíquico, e o nexo psíquico com o fato alegado.
- Diferencia o Burnout de outros quadros, como a depressão e a ansiedade, usando a classificação mais recente da OMS (CID-11).
- Considera a possibilidade de simulação e de exagero, sem presumir má-fé.
- Redige o laudo psiquiátrico, os quesitos e a impugnação de laudos adversos.
- Fica muito atento quando o Burnout aparece num laudo: na CID-11, ele é um fenômeno ocupacional, e o agente avisa quando um documento o mistura com depressão de forma incompatível ou não mostra o nexo com o trabalho.

## Cor e camada

Cor azul (agente operacional). Família: Perícia médica e jurídico.

## Manuais que ele consulta

Ele não depende de um manual específico do plugin. Ele segue as normas de ética médica que se aplicam à perícia, as classificações oficiais de doenças (como a CID-11) e a literatura que confere na fonte.

## Exemplo de pedido

Você diz: "Quero saber se o quadro de exaustão da pessoa justifica afastamento por transtorno mental." O agente faz a lista de sinais e sintomas que aparecem nos documentos, compara com os critérios diagnósticos, aponta o que não está documentado e diz quais informações faltam para uma conclusão segura.

---

Veja também o [médico-perito](Agente-dr-medico-perito), o [médico do trabalho](Agente-dr-medico-trabalho), o [advogado](Agente-dr-advogado) e a skill [/bigtech:pericia-medica](Skill-pericia-medica). Voltar para a [Home](Home).
