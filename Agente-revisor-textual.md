# Revisor Textual (revisor-textual)

Esta página descreve o agente `revisor-textual` de forma didática. Se algum termo for novo, consulte o [Glossário](Glossario).

## O que é / cargo

Este agente é um revisor de texto (copydesk) e auditor de cânone. Ele lê textos longos, como romance, série, roteiro ou documentação narrativa, e confere a ortografia, a gramática, a pontuação, os diálogos e a coerência com o cânone que o projeto declara (os nomes, as datas e as decisões registradas; veja o [Glossário](Glossario)). Por padrão, ele **só lê**: aponta os problemas e propõe as correções num relatório, sem mexer no arquivo.

## Quando o Claude usa este agente

O Claude Code aciona o revisor quando o pedido é revisar um texto a fundo. Exemplos:

- "Faça uma revisão profunda deste capítulo."
- "Confira se os nomes e as datas batem com o cânone."
- "Procure erros de concordância, regência e crase."
- "A pontuação dos diálogos está certa?"
- "Tem algum ponto de vista trocado no meio da cena?"

Ele **não** escreve a prosa nem desenha a história: a redação é do [Escritor de Narrativa](Agente-narrative-writer), e a estrutura é do [Designer de Narrativa](Agente-narrative-designer).

## O que ele faz

- Lê o arquivo em trechos de cerca de 1.000 palavras, com uma sobreposição entre um trecho e o seguinte, para não perder nada nas emendas. Essa técnica se chama janela deslizante.
- Aplica um checklist de 10 categorias: termos vetados, nomes trocados, cronologia (datas e idades, com a conta conferida), ortografia, gramática, coesão, voz do autor, marcas de estilo, contradição com outros documentos e a sugestão de correção.
- Classifica cada problema por gravidade: CRÍTICO, MÉDIO ou LEVE.
- Para cada problema, dá a linha, o contexto, a troca proposta e a justificativa com referência ao cânone, nunca por opinião.
- Não inventa nome, data nem idade: sem os documentos de cânone, ele para e pergunta onde estão.

## O modo de correção

Só com o seu pedido explícito (o modo `apply-fixes`), ele aplica as correções CRÍTICAS sem ambiguidade, como um nome trocado óbvio. As MÉDIAS e as LEVES continuam com você, porque dependem da decisão do autor. Ele mostra o que mudou, e a conferência do resultado fica com outro revisor ou com a conversa principal.

## Cor e camada

Cor azul (agente operacional). Família: Suporte, Docs, Legal, Educação e i18n.

## Manuais que ele consulta

Ele não depende de um manual específico do plugin. Antes de começar, lê o protocolo de revisão que o próprio projeto declara (um guia de estilo, um manual de copydesk) e os documentos de cânone. Em conflito entre uma regra de revisão e o cânone, vale o cânone.

## Exemplo de pedido

Você diz: "Revise o capítulo 3 contra o registro de personagens." O agente divide o capítulo em trechos, encontra uma personagem chamada por um apelido que o cânone aposentou e uma idade que não bate com a linha do tempo, e entrega o relatório com as correções propostas, sem alterar o arquivo.

---

Veja também o [Escritor de Narrativa](Agente-narrative-writer), o [Designer de Narrativa](Agente-narrative-designer) e o [Redator Técnico](Agente-technical-writer). Voltar para a [Home](Home).
