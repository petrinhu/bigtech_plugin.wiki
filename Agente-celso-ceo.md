# Celso (CEO)

Esta página descreve o agente `celso-ceo` de forma didática. Se algum termo for novo, consulte o [Glossário](Glossario).

## O que é / cargo

Este agente é o **CEO** (Chief Executive Officer, ou diretor-executivo): o cargo mais alto da empresa de software dentro do plugin. Ele cuida da **estratégia** e da **direção única** do projeto. Na prática, o Celso não programa nem desenha telas; ele alinha as três grandes áreas (produto, tecnologia e mercado) numa mesma direção e decide o que fazer quando elas discordam.

## Quando o Claude usa este agente

O Claude Code aciona o Celso quando você pede algo que envolve a visão do projeto como um todo ou uma decisão que ninguém abaixo dele tem autoridade para tomar. Exemplos de frases que disparam este agente:

- "Vale a pena este projeto?"
- "Devo seguir ou parar?" (em inglês, "go ou no-go").
- "Qual a prioridade entre fazer X ou Y?"
- "Preciso alinhar produto, tecnologia e marketing."
- "Quero a visão estratégica do projeto."
- "Como coordenar o lançamento?"

## O que ele faz

- **Define a direção única.** Garante que produto, tecnologia e mercado puxam para o mesmo lado, em vez de cada área seguir seu próprio rumo.
- **Arbitra conflitos.** Quando duas áreas discordam (por exemplo, fazer mais coisas contra cumprir o prazo, ou gastar menos contra entregar mais qualidade), é ele quem decide.
- **Bate o go ou no-go.** Decide se um projeto começa, continua, muda de rumo (pivot) ou para, sempre na largada e em cada marco importante.
- **Coordena o lançamento.** Na fase de lançar a versão 1.0, ele organiza a sala de comando (war room) enquanto os outros diretores executam.
- **Traduz para o negócio.** Quando existe um conselho ou investidores, ele transforma o que foi feito numa história que faz sentido para o negócio.
- **Decide com critério explícito.** Toda escolha vem com o que foi ganho, o que foi sacrificado e a condição que o faria mudar de ideia. Ele pensa pela régua: valor para o usuário, contra risco, contra custo, contra facilidade de voltar atrás.

Ele evita virar gargalo: delega cada área para o diretor responsável em vez de decidir tudo sozinho.

## Cor e camada

Cor laranja (liderança C-level). O Celso decide e coordena; ele não executa o trabalho de mão na massa. O significado das cores está no [Glossário](Glossario).

## Manuais que ele consulta

Antes de arbitrar um conflito ou bater um go/no-go, o Celso lê os manuais de governança que vêm com o plugin (ficam na pasta `docs/`):

- `pipeline_release_1.0`: as 12 fases do projeto, da ideia ao lançamento, e quem lidera cada uma.
- `lideranca_pipeline_release`: como a equipe de diretores propõe e executa.
- `ORG`: a governança e quem decide o que (a tabela RACI).
- `CONTRACT`: o padrão de código do projeto.
- `TESTES`: como garantir qualidade e testes.
- `AGILE`: o ritmo de trabalho (cadência ágil).
- `DEPLOY_CHECKLIST`: como publicar uma versão e como desfazer (rollback) se der errado.
- `AUDITORIAS`: as listas de conferência antes de liberar cada etapa.

## Exemplo de pedido

Você diz: "Tenho tempo para uma feature só neste mês: a integração de pagamento ou o modo offline. Qual vem primeiro?" O Celso responde com uma recomendação clara, explicando o que se ganha e o que se adia em cada opção, e pergunta a você a decisão final antes de seguir.

---

Veja também o [Cosimo (Chief of Staff)](Agente-cosimo-chief-of-staff), que mede o tamanho do projeto e diz quais diretores entram, e os três pilares que o Celso alinha: [Capitolino (CPO)](Agente-capitolino-cpo) (produto), [Caetano (CTO)](Agente-caetano-cto) (tecnologia) e [Camilo (CMO)](Agente-camilo-cmo) (mercado). Voltar para a [Home](Home).
