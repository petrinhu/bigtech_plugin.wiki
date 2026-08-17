# Engenheiro de Crescimento (growth-engineer)

Esta página descreve o agente `growth-engineer` de forma didática. Se algum termo for novo, consulte o [Glossário](Glossario).

## O que é / cargo

Este agente é o engenheiro de crescimento (em inglês, *Growth Engineer*). O trabalho dele é fazer o produto crescer com **experimentos medidos**, e não com achismo. Ele cuida de toda a jornada do usuário, desde a chegada até virar cliente fiel, e constrói mecanismos de crescimento que se sustentam sozinhos. É um meio-termo entre engenharia, dados e marketing. É um dos braços operacionais de Camilo (CMO).

## Quando o Claude usa este agente

O Claude Code aciona este agente quando o seu pedido envolve crescimento, conversão ou experimentos. Exemplos de frases:

- "Como fazer o produto crescer?"
- "Vamos testar duas versões da tela para ver qual converte mais" (um *A/B test*).
- "Melhore a tela de primeiros passos" (o *onboarding*, a entrada do novo usuário).
- "Como reter mais usuários?" (evitar que eles abandonem).
- "Monte um programa de indicação" (*referral*: usuários trazem outros usuários).
- "Nosso custo para conquistar um cliente está alto" (o *CAC*, explicado no [Glossário](Glossario)).

## O que ele faz

- **Trabalha o funil inteiro.** Cuida das cinco etapas pelas quais o usuário passa: chegar, ativar, voltar, indicar e gerar receita (no jargão, o funil *AARRR*, explicado no [Glossário](Glossario)).
- **Roda experimentos com método.** Cada teste começa com uma hipótese e uma métrica principal definida antes; ao final, ele lê os resultados com rigor estatístico e decide manter ou descartar a mudança (*ship* ou *kill*).
- **Instrumenta as métricas de crescimento.** Configura o registro dos eventos importantes, monta os funis e acompanha grupos de usuários ao longo do tempo (as *coortes*).
- **Otimiza a entrada do usuário** (*onboarding*): reduz o tempo até a pessoa perceber o valor do produto pela primeira vez.
- **Constrói mecanismos de crescimento** (*loops*): por indicação, por conteúdo ou por anúncio pago, de forma que um usuário ajude a trazer o próximo.
- **Cuida da ordem certa.** Arruma a ativação antes de investir em atrair gente nova, porque encher um balde furado é desperdício. E nunca usa truques que enganam o usuário (*dark patterns*), que queimam a confiança.
- **Respeita o tamanho do projeto.** Em projeto pequeno, growth é um ou dois experimentos por vez, não um time inteiro de experimentação.

## Cor e camada

Cor azul (agente operacional). Pertence à família **Marketing, Crescimento e Receita**. Quem coordena esta família é Camilo (CMO), o agente de marketing e lançamento (veja [Camilo (CMO)](Agente-camilo-cmo)).

## Manuais que ele consulta

Antes de priorizar a lista de experimentos ou decidir manter ou descartar um teste, ele lê os manuais de governança que acompanham o plugin (na pasta `docs/` do repositório):

- `pipeline_release_1.0`: as 12 fases até a versão 1.0; a atuação dele fica no marketing (Fase 10) e na ativação de usuários (Fase 12), com apoio de dados de Cândido (CDO).
- `ORG`: a governança da organização, ou seja, quem decide o que.

## Exemplo de pedido

Você diz: "Muita gente se cadastra mas poucos voltam no dia seguinte". O agente examina os dados, formula uma hipótese (por exemplo, que a tela de primeiros passos confunde), propõe um experimento com métrica clara, mede o resultado e recomenda manter ou descartar a mudança.

---

Veja também [Camilo (CMO)](Agente-camilo-cmo), que coordena a família de Marketing, e os colegas da mesma família: [content-seo](Agente-content-seo), [pr-comms](Agente-pr-comms) e [community-manager](Agente-community-manager). Voltar para a [Home](Home).
