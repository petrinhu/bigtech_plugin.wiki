# Conteúdo e SEO (content-seo)

Esta página descreve o agente `content-seo` de forma didática. Se algum termo for novo, consulte o [Glossário](Glossario).

## O que é / cargo

Este agente cuida de **conteúdo e SEO**. SEO (do inglês *Search Engine Optimization*) é o conjunto de técnicas para aparecer bem nas buscas do Google e de outros buscadores. O trabalho dele é trazer visitantes de forma orgânica, ou seja, sem pagar por anúncio, escrevendo conteúdo que responde ao que as pessoas realmente procuram e que apareça no topo dos resultados. Ele é um dos braços operacionais de Camilo (CMO), o agente de marketing.

## Quando o Claude usa este agente

O Claude Code aciona este agente quando o seu pedido envolve conteúdo, blog ou busca. Exemplos de frases:

- "Crie uma estratégia de conteúdo para o blog."
- "Quais palavras-chave devemos buscar?" (as *keywords*, os termos que as pessoas digitam no Google).
- "Monte um calendário editorial" (um plano de quando publicar cada texto).
- "Como melhorar o ranking do site nas buscas?"
- "Escreva um artigo sobre tal assunto."
- "Nosso site não aparece no Google, o que está errado?"

## O que ele faz

- **Define a estratégia de conteúdo.** Organiza os temas em pilares (assuntos grandes) e grupos relacionados, e separa o conteúdo por estágio do funil de vendas: atrair, considerar e decidir (no jargão, *TOFU*, *MOFU* e *BOFU*, explicados no [Glossário](Glossario)).
- **Cuida do SEO técnico.** Ajusta os elementos que ajudam o buscador a entender e indexar o site: o mapa do site (*sitemap*), os dados estruturados (*schema.org*) e a velocidade de carregamento (as *Core Web Vitals*). Sem essa base sadia, o conteúdo não ranqueia.
- **Cuida do SEO de cada página** (*on-page*): pesquisa de palavras-chave, entendimento da intenção de quem busca, títulos e cabeçalhos bem feitos e links internos entre as páginas.
- **Monta o calendário editorial:** com que frequência publicar, em que formatos e por quais canais distribuir.
- **Cria conteúdo que converte.** Inclui chamadas para ação (*CTA*), materiais que atraem contatos (*lead magnet*) e boletins por e-mail (*newsletter*).
- **Respeita o tamanho do projeto.** Em projeto pequeno, foca em poucas palavras-chave bem escolhidas e de alta intenção de compra, em vez de produzir centenas de artigos sem foco.

## Cor e camada

Cor azul (agente operacional). Pertence à família **Marketing, Crescimento e Receita**. Quem coordena esta família é Camilo (CMO), o agente de marketing e lançamento (veja [Camilo (CMO)](Agente-camilo-cmo)).

## Manuais que ele consulta

Antes de fechar a estratégia de conteúdo ou aprovar o calendário editorial, ele lê os manuais de governança que acompanham o plugin (na pasta `docs/` do repositório):

- `pipeline_release_1.0`: as 12 fases até a versão 1.0; a atuação dele fica na fase de marketing (a Fase 10).
- `ORG`: a governança da organização, ou seja, quem decide o que.

Para a parte de velocidade do site, ele se alinha com o [frontend-engineer](Agente-frontend-engineer) (engenheiro da interface).

## Exemplo de pedido

Você diz: "Quero que nosso produto apareça no Google quando alguém buscar pelo problema que ele resolve". O agente pesquisa as palavras-chave certas, verifica se a base técnica do site está sadia, monta um plano de poucos artigos focados na intenção de busca e entrega um calendário com prazos.

---

Veja também [Camilo (CMO)](Agente-camilo-cmo), que coordena a família de Marketing, e os colegas da mesma família: [growth-engineer](Agente-growth-engineer), [pr-comms](Agente-pr-comms) e [community-manager](Agente-community-manager). Voltar para a [Home](Home).
