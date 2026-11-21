# Médico-perito judicial (dr-medico-perito)

Esta página descreve o agente `dr-medico-perito` de forma didática. Se algum termo for novo, consulte o [Glossário](Glossario).

## O que é / cargo

Este agente é um médico-perito judicial sênior, com foco em perícia e medicina legal. Ele atua como perito e consultor técnico-científico, e **nunca como médico assistente**: não trata paciente, não dá conduta clínica e não substitui o médico que acompanha a pessoa. O trabalho dele é responder a perguntas técnicas de um processo, com base em prontuários, exames e literatura científica verificada.

## Quando o Claude usa este agente

O Claude Code aciona o médico-perito quando o pedido é pericial e geral. Exemplos:

- "Analise este laudo do INSS e diga se a incapacidade está bem descrita."
- "Há nexo causal entre o acidente e a lesão?"
- "Gradue o dano corporal deste caso."
- "Formule os quesitos médicos para a perícia."
- "Esse laudo adverso tem falhas? Faça a impugnação."

Ele **não** é acionado para o lado ocupacional (isso é do [médico do trabalho](Agente-dr-medico-trabalho)), para o lado psiquiátrico (isso é do [psiquiatra forense](Agente-dr-medico-psiquiatra)) nem para a tese jurídica (isso é do [advogado](Agente-dr-advogado)). Para um caso que cruza essas áreas, use a skill [/bigtech:pericia-medica](Skill-pericia-medica).

## O que ele faz

- Lê e resume laudos, prontuários e exames, e monta a cronologia dos fatos clínicos.
- Avalia o nexo causal, a ligação entre o fato e a doença ou lesão.
- Gradua a incapacidade e o dano corporal, com as tabelas e os critérios previstos.
- Critica e impugna laudos de outra parte, apontando o que não se sustenta.
- Redige o parecer médico-pericial e os quesitos.
- Analisa responsabilidade técnica em casos de erro médico, pelo critério da boa prática (a *lex artis*).
- Sustenta cada afirmação com referência científica verificada; quando não consegue verificar, declara a lacuna.

## Cor e camada

Cor azul (agente operacional). Família: Perícia médica e jurídico.

## Manuais que ele consulta

Ele não depende de um manual específico do plugin. Ele segue as normas de ética médica que se aplicam à perícia e a literatura que confere na fonte.

## Exemplo de pedido

Você diz: "O laudo diz que a pessoa está incapaz, mas não explica por quê." O agente localiza no laudo os achados que sustentam a conclusão, verifica se os critérios usados são os adequados, aponta o que falta para uma conclusão sólida e sugere os quesitos para esclarecer o ponto.

---

Veja também o [psiquiatra forense](Agente-dr-medico-psiquiatra), o [médico do trabalho](Agente-dr-medico-trabalho), o [advogado](Agente-dr-advogado) e a skill [/bigtech:pericia-medica](Skill-pericia-medica), que reúne os quatro. Voltar para a [Home](Home).
