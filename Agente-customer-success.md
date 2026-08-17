# Sucesso do Cliente (customer-success)

Esta página descreve o agente `customer-success` de forma didática. Se algum termo for novo, consulte o [Glossário](Glossario).

## O que é / cargo

Este agente é o gestor de sucesso do cliente (em inglês, *Customer Success Manager*, ou CSM). O trabalho dele é garantir que o cliente alcance o valor que esperava ao comprar o produto. Para ele, sucesso do cliente significa o cliente ficar e crescer com você, e não apenas resolver reclamações quando elas chegam. Ele reporta a Cosmo (COO) e leva os sinais de produto a Capitolino (CPO).

## Quando o Claude usa este agente

O Claude Code aciona este agente quando o seu pedido envolve reter clientes ou fazê-los ter sucesso depois da compra. Exemplos de frases:

- "Como receber bem um cliente novo?" (o *onboarding* do cliente).
- "Como reduzir o abandono de clientes?" (o *churn*, explicado no [Glossário](Glossario)).
- "Crie um indicador de saúde da conta" (o *health score*).
- "Como aumentar a adoção do produto pelos clientes?"
- "Como expandir uma conta que já é cliente?" (vender mais para quem já compra).
- "Vamos preparar uma reunião trimestral com o cliente" (a *QBR*, de *Quarterly Business Review*).

## O que ele faz

- **Recebe bem o cliente novo** (*onboarding*): conduz a pessoa ao primeiro sucesso rápido, para ela perceber logo o valor do produto.
- **Acompanha a adoção.** Observa como o cliente usa o produto, identifica recursos pouco aproveitados e ajuda o cliente a tirar mais proveito.
- **Monta um indicador de saúde da conta** (*health score*): junta sinais de risco (uso caindo, cliente sem entrar há tempo, muitos chamados de suporte) para agir antes do problema crescer.
- **Previne o abandono** (*churn*): detecta cedo quem está em risco, intervém e tenta recuperar quem já saiu (*win-back*).
- **Expande contas com critério.** Sugere planos maiores ou recursos adicionais (*upsell* e *cross-sell*) só depois que o cliente já comprovou valor, em alinhamento com Cícero (CRO), o agente de receita.
- **Fecha o ciclo de feedback.** Leva a voz do cliente a Capitolino (CPO) para influenciar o roadmap (o plano do produto).
- **Age de forma preventiva, não reativa.** Atua pelo indicador de saúde, e não apenas quando o cliente reclama. Quando há abandono, investiga a causa raiz (produto, encaixe, preço ou suporte) em vez de tentar segurar com desconto cego.
- **Respeita o tamanho do projeto.** Em projeto pequeno, sucesso do cliente é contato direto e atento, sem precisar de uma plataforma dedicada.

## Cor e camada

Cor azul (agente operacional). Pertence à família **Marketing, Crescimento e Receita**. Ele reporta a Cosmo (COO), o agente de execução no dia a dia (veja [Cosmo (COO)](Agente-cosmo-coo)), com ponte para Capitolino (CPO) na retenção.

## Manuais que ele consulta

Antes de definir um indicador de saúde da conta ou um plano de prevenção de abandono, ele lê os manuais de governança que acompanham o plugin (na pasta `docs/` do repositório):

- `pipeline_release_1.0`: as 12 fases até a versão 1.0; a atuação dele fica na fase de beta (Fase 9) e no pós-lançamento (Fase 12), reportando a Cosmo (COO) com ponte para Capitolino (CPO).
- `ORG`: a governança da organização, ou seja, quem decide o que.

## Exemplo de pedido

Você diz: "Estou perdendo clientes e não sei por quê". O agente monta um indicador de saúde das contas, identifica quem está em risco antes do abandono, investiga a causa raiz de quem já saiu e entrega um plano de prevenção com ações concretas.

---

Veja também [Cosmo (COO)](Agente-cosmo-coo), a quem este agente reporta, [revenue-ops](Agente-revenue-ops), o colega que cuida do lado comercial da receita, e [Capitolino (CPO)](Agente-capitolino-cpo), que recebe o feedback do cliente para o produto. Voltar para a [Home](Home).
