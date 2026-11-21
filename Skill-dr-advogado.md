# Skill: /bigtech:dr-advogado

Esta página explica a skill `/bigtech:dr-advogado` de forma didática. Se algum termo for novo, consulte o [Glossário](Glossario).

## O que a /bigtech:dr-advogado faz

A `/bigtech:dr-advogado` é o atalho que aciona o agente [dr-advogado](Agente-dr-advogado), um advogado brasileiro sênior e generalista, tanto para o processo judicial quanto para a consultoria. A skill entende o seu pedido, pergunta o essencial quando falta e entrega o trabalho ao agente.

A regra de ouro do agente: ele **nunca cita um precedente sem conferir na fonte oficial**. Ele é firme na análise e rigoroso na verificação.

## Quando usar

- "Resuma este processo e aponte os prazos."
- "Escreva a contestação com base nesses fatos."
- "Quais teses servem para este recurso?"
- "Esta jurisprudência do STJ se aplica ao caso?"
- "Explique este processo em linguagem simples."

## Como invocar

Dentro do Claude Code:

```
/bigtech:dr-advogado "resumir a ação de cobrança e calcular o prazo de contestação"
/bigtech:dr-advogado "explicar este processo" --resumir --arquivo caminho/dos/autos.pdf
/bigtech:dr-advogado "contestação" --tarefa peca --area civil
```

O que os ajustes significam:

- `--resumir`: modo de resumo puro. O agente só descreve o processo em linguagem acessível, sem opinião jurídica, sem tese e sem peça.
- `--tarefa`: o tipo de trabalho (`resumo`, `analise`, `peca`, `pesquisa`, `tese`, `parecer` ou `prazo`).
- `--area`: a área do direito (`civil`, `penal`, `trabalhista`, `tributario` e outras).
- `--arquivo`: o caminho dos autos a ler. O agente lê também autos digitalizados.

Se faltar algo essencial (qual peça, qual lado do processo, qual prazo), a skill pergunta de 1 a 3 coisas, com a opção recomendada primeiro.

## O que você recebe

Conforme o pedido: um resumo do processo, a análise dos autos peça por peça, a pesquisa de legislação e de jurisprudência verificada, uma peça (petição inicial, contestação, réplica, recurso, memoriais, alegações finais, quesitos, impugnação de laudo, parecer, contrato), teses e contra-teses, a análise de risco e a contagem de prazos.

Toda peça destinada a protocolo traz, no fim, uma nota de revisão: é uma minuta de apoio técnico, que um advogado inscrito na OAB precisa revisar, ajustar e assinar antes de protocolar.

## Quando NÃO usar

- Conformidade de software, LGPD de produto, lojas de aplicativos e licenças de código aberto: o [compliance-legal](Agente-compliance-legal).
- Jurídico de produto digital (termos de uso, política de privacidade, contratos de software como serviço): o [Cláudio (CLO)](Agente-claudio-clo).
- Um caso que precisa também de base médica: a [/bigtech:pericia-medica](Skill-pericia-medica).

---

Veja também o agente que ela aciona, [dr-advogado](Agente-dr-advogado), e a skill que reúne o quarteto, [/bigtech:pericia-medica](Skill-pericia-medica). Voltar para a [Home](Home).
