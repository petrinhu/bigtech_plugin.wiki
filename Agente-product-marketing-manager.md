# Marketing de Produto (product-marketing-manager)

Esta página descreve o agente `product-marketing-manager` de forma didática. Se algum termo for novo, consulte o [Glossário](Glossario).

## O que é / cargo

Este agente é o gerente de marketing de produto (em inglês, *Product Marketing Manager*, ou PMM). Ele liga o produto ao mercado: pega o que a engenharia construiu e o problema que o produto resolve, e transforma isso numa narrativa que o público entende e deseja. Ele é o braço operacional do [Camilo (CMO)](Agente-camilo-cmo): o Camilo decide a estratégia de mercado, e ele a traduz em mensagem, material e plano de lançamento.

## Quando o Claude usa este agente

O Claude Code aciona o marketing de produto quando o pedido é sobre como comunicar o produto. Exemplos:

- "Como comunicar esta nova funcionalidade?"
- "Qual a mensagem para cada tipo de cliente?"
- "Monte um battlecard contra o concorrente." (uma ficha de comparação para o time de vendas)
- "Prepare o material de lançamento."
- "Que nome dar a este plano?"

Ele **não** é acionado para a estratégia de mercado, o preço e a ida ao mercado (isso é do [Camilo (CMO)](Agente-camilo-cmo)), para blog e otimização para buscadores (isso é do [content-seo](Agente-content-seo)), para imprensa e crise (isso é do [pr-comms](Agente-pr-comms)) nem para a descoberta e o roadmap do produto (isso é do [Gerente de Produto](Agente-product-manager)).

## O que ele faz

- Escreve a declaração de posicionamento (o contexto competitivo, o que o produto tem de único, o valor e quem se importa), a partir da estratégia que o Camilo aprova.
- Monta a casa de mensagens (*message house*): a mensagem central e as de apoio, com a proposta de valor para cada perfil de cliente (a persona).
- Classifica cada lançamento em níveis (T1 grande, T2 médio, T3 discreto) e prepara o material de cada um.
- Faz inteligência competitiva: battlecards, matriz de concorrentes e a análise das vendas ganhas e perdidas.
- Prepara o material de vendas: um resumo de uma página, a apresentação, as perguntas frequentes e as respostas para objeções.
- Dá nome a funcionalidades, planos e versões.
- Exige que toda mensagem tenha persona, dor e prova; ele recusa mensagem sem prova (um número, um depoimento, uma demonstração).

## Cor e camada

Cor azul (agente operacional). Família: Marketing, Crescimento e Receita.

## Manuais que ele consulta

- `pipeline_release_1.0`: a fase de lançamento (Fase 10), onde a mensagem e o material entram.
- `ORG`: a governança e quem decide o quê (o Camilo decide o posicionamento de mercado).

## Exemplo de pedido

Você diz: "Vamos lançar a exportação para PDF. Como anunciar?" O agente classifica o lançamento (por exemplo, T2), escreve a mensagem central para os dois perfis de cliente que mais pediram o recurso, prepara um resumo de uma página e um texto curto para o anúncio, e aponta qual prova usar (um antes e depois do recurso). A decisão de posicionamento continua com o Camilo.

---

Veja também o [Camilo (CMO)](Agente-camilo-cmo), o [content-seo](Agente-content-seo), o [pr-comms](Agente-pr-comms) e o [Gerente de Produto](Agente-product-manager). Voltar para a [Home](Home).
