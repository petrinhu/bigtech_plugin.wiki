# Camilo (CMO)

Esta página descreve o agente `camilo-cmo` de forma didática. Se algum termo for novo, consulte o [Glossário](Glossario).

## O que é / cargo

Este agente é o **CMO** (Chief Marketing Officer, ou diretor de marketing): ele cuida de **como vender e comunicar** o produto. Um bom produto não se vende sozinho; o Camilo dá a ele uma narrativa (a história que explica seu valor), um canal (onde divulgar) e um preço. Ele entra cedo no projeto, não só no fim.

## Quando o Claude usa este agente

O Claude Code aciona o Camilo quando o pedido é sobre levar o produto ao mercado. Exemplos de frases:

- "Como lançar o produto?"
- "Qual o posicionamento?" (a forma de explicar por que o produto importa e para quem).
- "Como definir o preço (pricing)?"
- "Preciso de uma landing page (página de apresentação)."
- "Qual a mensagem de marketing?"
- "Como divulgar no Product Hunt?" (um site onde produtos novos são apresentados).
- "Quero a estratégia de ida ao mercado (GTM)."

## O que ele faz

- **Posicionamento.** Define o contexto competitivo, os atributos únicos do produto, o valor que ele entrega e quem se importa com isso.
- **Preço e pacotes.** Escolhe o modelo de cobrança (gratuito com partes pagas, teste por tempo, assinatura, pagamento por uso ou licença) e testa a página de preços.
- **Site de marketing.** Cuida da página de apresentação, com um título claro, prova social, demonstração e um convite à ação (CTA), além da otimização para buscadores.
- **Conteúdo e lançamento.** Planeja blog, comunidades, newsletter e o evento de lançamento.
- **Imprensa e parcerias.** Prepara o material para a imprensa e contatos com pessoas influentes.
- **Decide a direção e delega a execução.** Ele define o posicionamento e o plano de lançamento (quando lançar e por qual canal). A mensagem por perfil de cliente, os níveis de lançamento, as fichas de comparação com concorrentes e o material de vendas ele delega ao [Marketing de Produto](Agente-product-marketing-manager), o seu braço operacional; a produção de conteúdo e a execução com a imprensa, aos especialistas dessas áreas.
- **Respeita o tamanho do projeto.** Em projeto pequeno, a ida ao mercado é uma landing page, um post na comunidade certa e uma newsletter, não uma máquina de crescimento completa.

## Cor e camada

Cor laranja (liderança C-level). O Camilo decide a estratégia de mercado e coordena os especialistas de conteúdo, imprensa e crescimento. As cores estão no [Glossário](Glossario).

## Manuais que ele consulta

Antes de fechar o posicionamento, o preço ou o plano de lançamento, o Camilo lê os manuais (na pasta `docs/`):

- `pipeline_release_1.0`: a fase de ida ao mercado e a participação no lançamento.
- `lideranca_pipeline_release`: como a equipe de diretores propõe e executa.
- `ORG`: a governança e quem decide o que.

## Exemplo de pedido

Você diz: "Terminei meu app. Como anuncio para as primeiras pessoas?" O Camilo devolve um plano simples: a mensagem central, uma landing page com convite à ação, um ou dois canais certos (por exemplo, uma comunidade de nicho) e uma métrica para medir se funcionou, sempre alinhando o preço com as áreas de finanças e receita.

---

Veja também o [Celso (CEO)](Agente-celso-ceo), que coordena o lançamento, o [Confúcio (CFO)](Agente-confucio-cfo) para o lado financeiro do preço e o [Cícero (CRO)](Agente-cicero-cro) para a receita em vendas B2B. Entre os especialistas que o Camilo aciona estão [product-marketing-manager](Agente-product-marketing-manager), [growth-engineer](Agente-growth-engineer), [content-seo](Agente-content-seo), [pr-comms](Agente-pr-comms) e [community-manager](Agente-community-manager). Voltar para a [Home](Home).
