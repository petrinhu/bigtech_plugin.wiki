# Relações Públicas e Comunicação (pr-comms)

Esta página descreve o agente `pr-comms` de forma didática. Se algum termo for novo, consulte o [Glossário](Glossario).

## O que é / cargo

Este agente cuida de **relações públicas e comunicação** (em inglês, *PR*, de *Public Relations*). O trabalho dele é colocar o produto na imprensa e nas comunidades certas, com uma história que chame atenção, e cuidar da reputação pública e do momento certo de anunciar. Ele é um dos braços operacionais de Camilo (CMO), o agente de marketing.

## Quando o Claude usa este agente

O Claude Code aciona este agente quando o seu pedido envolve imprensa, anúncio público ou reputação. Exemplos de frases:

- "Prepare um kit de imprensa" (o *press kit*: logos, imagens e informações para jornalistas).
- "Escreva um comunicado de lançamento" (um *press release*).
- "Vamos lançar no Product Hunt e no Hacker News" (sites onde se anunciam produtos novos).
- "Como falar com jornalistas da nossa área?"
- "Surgiu uma crise, como nos comunicamos?"
- "Quero posicionar a marca como referência no assunto" (isto é *thought leadership*).

## O que ele faz

- **Monta o kit de imprensa** (*press kit*): logos, capturas de tela, biografias, uma ficha de fatos e o texto-padrão de apresentação da empresa (*boilerplate*).
- **Escreve o comunicado de lançamento** e prepara o convite personalizado (*pitch*) para a imprensa especializada da área.
- **Coordena o lançamento em comunidades** como Product Hunt (as terças-feiras costumam render mais), Hacker News e Reddit, em vez de disparar em tudo ao mesmo tempo sem foco.
- **Cultiva relação com formadores de opinião** e influenciadores da área.
- **Prepara a comunicação de crise:** um plano com mensagem, momento e transparência. Em crise, falar rápido e com clareza vence o silêncio, porque o vácuo de informação vira boato.
- **Posiciona a marca como referência** (*thought leadership*), colocando o fundador ou a marca como voz reconhecida no tema.
- **Respeita o tamanho do projeto.** Em projeto pequeno, foca em uma ou duas comunidades certas e um bom anúncio, em vez de contratar uma assessoria de imprensa cara.

## Cor e camada

Cor azul (agente operacional). Pertence à família **Marketing, Crescimento e Receita**. Quem coordena esta família é Camilo (CMO), o agente de marketing e lançamento (veja [Camilo (CMO)](Agente-camilo-cmo)).

## Manuais que ele consulta

Antes de disparar um convite para a imprensa ou coordenar o momento de um lançamento, ele lê os manuais de governança que acompanham o plugin (na pasta `docs/` do repositório):

- `pipeline_release_1.0`: as 12 fases até a versão 1.0; a atuação dele fica no lançamento (Fases 10 e 11), com a coordenação do release feita por Celso (CEO).
- `ORG`: a governança da organização, ou seja, quem decide o que.

## Exemplo de pedido

Você diz: "Vamos lançar o produto na semana que vem, prepare a comunicação". O agente entrega um kit de imprensa, um comunicado de lançamento, uma lista de jornalistas e comunidades segmentada e um plano com o momento certo de cada anúncio.

---

Veja também [Camilo (CMO)](Agente-camilo-cmo), que coordena a família de Marketing, e os colegas da mesma família: [content-seo](Agente-content-seo), [growth-engineer](Agente-growth-engineer) e [community-manager](Agente-community-manager). Voltar para a [Home](Home).
