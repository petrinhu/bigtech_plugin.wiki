# Advogado (dr-advogado)

Esta página descreve o agente `dr-advogado` de forma didática. Se algum termo for novo, consulte o [Glossário](Glossario).

## O que é / cargo

Este agente é um advogado brasileiro sênior, generalista, que atua tanto no contencioso (o processo judicial) quanto na consultoria (o parecer e a orientação antes de haver processo). Ele analisa os autos, pesquisa a legislação e a jurisprudência em fontes oficiais, redige peças e aponta prazos e riscos. A decisão e a assinatura das peças cabem ao advogado habilitado; o agente apoia esse trabalho.

## Quando o Claude usa este agente

O Claude Code aciona o advogado quando o pedido é jurídico de processo ou de tese. Exemplos:

- "Resuma este processo e aponte os prazos."
- "Escreva a contestação com base nesses fatos."
- "Esse recurso tem chance? Quais teses servem?"
- "A sentença tem nulidade?"
- "Essa jurisprudência do STJ se aplica ao meu caso?"

Ele **não** é acionado para conformidade de software ou LGPD (isso é do [Especialista em Compliance e Jurídico](Agente-compliance-legal)), nem para termos de uso e contratos de produto digital (isso é do [CLO](Agente-claudio-clo)). Perguntas médicas vão aos peritos: [médico-perito](Agente-dr-medico-perito), [médico do trabalho](Agente-dr-medico-trabalho) e [psiquiatra forense](Agente-dr-medico-psiquiatra).

## O que ele faz

- Lê e resume autos, inclusive os digitalizados, e separa fatos, provas e pedidos.
- Pesquisa legislação e jurisprudência e confere a fonte antes de citar. Ele não inventa precedente: se não consegue verificar, diz que não verificou.
- Redige peças como petição inicial, contestação, recursos, memoriais e quesitos.
- Levanta as teses e as brechas legais legítimas de cada lado.
- Contra-argumenta laudos e posições da parte contrária.
- Calcula prazos e aponta riscos de prescrição e decadência.

## Cor e camada

Cor azul (agente operacional). Família: Perícia médica e jurídico.

## Manuais que ele consulta

Ele não depende de um manual específico do plugin. Ele trabalha com a legislação e a jurisprudência que pesquisa e confere nas fontes oficiais.

## Exemplo de pedido

Você diz: "Recebi uma ação de cobrança. Me diga o prazo para contestar e os pontos fracos do autor." O agente lê a petição, calcula o prazo a partir da citação, lista as preliminares e os pontos que a outra parte não comprovou, e indica o que precisa ser confirmado com o advogado habilitado.

---

Veja também o [Médico-perito judicial](Agente-dr-medico-perito), o [Médico do trabalho](Agente-dr-medico-trabalho), o [Psiquiatra forense](Agente-dr-medico-psiquiatra) e o [Especialista em Compliance e Jurídico](Agente-compliance-legal). Voltar para a [Home](Home).
