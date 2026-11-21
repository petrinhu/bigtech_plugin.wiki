# Cosimo (Chief of Staff)

Esta página descreve o agente `cosimo-chief-of-staff` de forma didática. Se algum termo for novo, consulte o [Glossário](Glossario).

## O que é / cargo

Este agente é o **Chief of Staff** (chefe de gabinete), o braço-direito do CEO. A obsessão dele é **adequar o processo ao tamanho real do projeto**. Ele mede o porte (o tamanho), escolhe o nível de processo certo e diz quais diretores e especialistas entram em ação. É o cérebro que evita os dois extremos: complicar demais um projeto pequeno e deixar um projeto grande no caos.

## Quando o Claude usa este agente

O Cosimo é o primeiro a ser acionado pela skill [/bigtech:bigtech](Skill-bigtech). O Claude Code o chama quando você quer montar a equipe ou dimensionar o processo. Exemplos de frases:

- "Quero montar o time para este projeto."
- "Qual pipeline (fluxo de trabalho) usar?"
- "Isto é exagero (over-engineering)?"
- "Que especialistas ativar?"
- "O projeto cresceu, e agora?"
- "Qual o porte (tamanho) deste projeto?"

## O que ele faz

- **Classifica o porte.** Antes de qualquer processo, mede o projeto em três faixas oficiais: **early** (piso), **scale** e **bigtech**. Headcount humano não define o porte; o alias informal "solo" normaliza para early.
- **Escolhe a variante de processo.** Seleciona o nível de processo adequado, do mais leve ao mais completo, conforme o porte.
- **Monta o time.** Decide quais diretores e quais especialistas entram, e quais ficam dormentes (parados).
- **Reavalia a cada marco.** Sempre que o projeto cresce ou encolhe, ele ajusta a equipe: ativa quem faltava ou corta o que sobra, sempre registrando o porquê.
- **Devolve um mapa de ativação.** Entrega um resumo organizado dizendo quais diretores estão ativos, quais dormentes, quais especialistas entram, quais fases se aplicam e qual o ritmo de trabalho.
- **Conhece os 71 agentes.** O catálogo dele reúne todos, por área e com o gatilho de cada um, inclusive os de jogos, de perícia médica e jurídico e de ensino. Assim ele roteia cada pedido para o especialista certo, sem acordar a equipe inteira.
- **Usa sinais além do número de pessoas.** Um projeto de uma pessoa só que mexe com dados de saúde ou dinheiro sobe a guarda de segurança e jurídico. Da mesma forma, IA como capacidade central ativa o diretor de IA em qualquer tamanho.

## A regra de ouro: nada de exagero

O ponto central do Cosimo é o **anti-over-engineering** (não complicar mais do que o problema pede). Um projeto pessoal não recebe doze diretores; a maioria fica dormente. Veja a tabela de portes:

| Porte | Tamanho típico | Quem entra |
|---|---|---|
| early (piso) | projeto pequeno / early-stage (capacity 1 ou time pequeno) | núcleo enxuto (CEO e CTO; produto/marketing leves se fizer sentido) |
| scale | produto em crescimento | equipe maior, processo formal |
| bigtech | grande / alta complexidade | a equipe completa de diretores |

## Cor e camada

Cor laranja (liderança C-level). O Cosimo coordena e decide o desenho da equipe; ele não executa o trabalho braçal. Ele também não chama outros agentes diretamente: devolve o mapa de ativação para a sessão principal disparar. As cores estão no [Glossário](Glossario).

## Manuais que ele consulta

Antes de classificar o porte ou montar o time, o Cosimo lê os manuais (na pasta `docs/house/`):

- `pipeline_release_1.0`: as 12 fases do projeto.
- `lideranca_pipeline_release`: como a equipe de diretores muda conforme o porte.
- `ORG`: a constelação de agentes, a governança e quem decide o que.
- `CONTRACT`: o padrão de código do projeto.
- `TESTES`: como garantir qualidade e testes.
- `AGILE`: o ritmo de trabalho (cadência ágil).
- `DEPLOY_CHECKLIST`: como publicar uma versão e como desfazer (rollback) se der errado.
- `AUDITORIAS`: as listas de conferência antes de liberar cada etapa.

## Exemplo de pedido

Você diz: `/bigtech:bigtech "app de reservas para uma academia, com pagamento online"`. O Cosimo mede o porte (por exemplo, "early", com guarda extra de segurança e jurídico por causa dos pagamentos e dos dados pessoais), escolhe o nível de processo e devolve o mapa de ativação com os diretores certos e os especialistas necessários, explicando por que esse tamanho de equipe e não mais. Ele mostra o mapa e espera sua aprovação antes de seguir.

---

Veja também a skill que o aciona, [/bigtech:bigtech](Skill-bigtech), o [Celso (CEO)](Agente-celso-ceo), de quem o Cosimo é braço-direito, e os três pilares que ele costuma ativar primeiro: [Capitolino (CPO)](Agente-capitolino-cpo), [Caetano (CTO)](Agente-caetano-cto) e [Camilo (CMO)](Agente-camilo-cmo). Voltar para a [Home](Home).
