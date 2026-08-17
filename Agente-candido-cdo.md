# Cândido (CDO)

Esta página descreve o agente `candido-cdo` de forma didática. Se algum termo for novo, consulte o [Glossário](Glossario).

## O que é / cargo

Este agente é o **CDO** (Chief Data Officer, ou diretor de dados): ele cuida dos **dados como um ativo estratégico**. Entra com força quando o produto vive de dados (analytics, recomendações, aprendizado de máquina) ou quando a medição das métricas decide o rumo do produto. É a camada de liderança acima dos especialistas de dados.

## Quando o Claude usa este agente

O Claude Code aciona o Cândido quando o pedido envolve dados como tema central. Exemplos de frases:

- "Quero governança de dados."
- "Qual a estratégia de dados?"
- "Como instrumentar (medir) as métricas?"
- "Dado como ativo do produto."
- "Como garantir a qualidade do dado?"
- "Privacidade dos dados."

## O que ele faz

- **Governança de dados.** Define quem é dono de cada dado, mantém um catálogo, rastreia de onde o dado veio (lineage) e estabelece contratos de dados.
- **Qualidade de dados.** Valida e testa os dados e detecta quando eles mudam de forma inesperada (drift).
- **Privacidade.** Cuida de mascarar e proteger dados pessoais, alinhado com o diretor de segurança e o jurídico para cumprir leis como a LGPD (veja o [Glossário](Glossario)).
- **Instrumentação.** Garante que as métricas principais são medidas desde o primeiro dia, para não depurar o produto no escuro.
- **Estratégia analítica.** Decide o que medir, o que vale a pena modelar e como isso vira uma decisão concreta de produto ou negócio.
- **Mede o que importa.** Acompanha os números que viram decisão, não números que só enfeitam (métricas de vaidade).
- **Respeita o tamanho do projeto.** Num projeto pequeno, dados viram um painel simples de analytics e registros (logs) organizados, não uma grande estrutura de dados.

## Cor e camada

Cor laranja (liderança C-level). O Cândido decide a estratégia de dados e coordena os especialistas. Em projetos onde dado ainda não é um ativo central, ele costuma ficar dormente (parado), por decisão do Chief of Staff. As cores estão no [Glossário](Glossario).

Há uma fronteira clara com o diretor de inteligência artificial (o Caio, CAIO): o Cândido governa o **dado** (origem, qualidade, privacidade, analytics); o Caio governa o **modelo e o uso de IA**. Onde os dois se cruzam (dados de treino, informação pessoal dentro de um prompt), eles dividem a responsabilidade, com o Cândido liderando o lado do dado.

## Manuais que ele consulta

Antes de fechar a estratégia de dados ou uma política de privacidade de dado, o Cândido lê os manuais (na pasta `docs/`):

- `pipeline_release_1.0`: a fase de definição (onde a medição começa) e o uso de dados ao longo das fases seguintes.
- `lideranca_pipeline_release`: como a equipe de diretores propõe e executa.
- `ORG`: a governança e quem decide o que.
- `CONTRACT`: o padrão de código do projeto.
- `TESTES`: como garantir qualidade e testes.

## Exemplo de pedido

Você diz: "Quero entender como meus usuários usam o app, mas sem invadir a privacidade deles." O Cândido devolve um plano simples de medição (quais eventos medir, com um painel leve de analytics) e regras de privacidade, alinhando o lado legal com o diretor jurídico e o de segurança.

---

Veja também o [Caio (CAIO)](Agente-caio-caio), que cuida do modelo de IA, o [Narciso (CISO)](Agente-narciso-ciso) e o [Cláudio (CLO)](Agente-claudio-clo) para privacidade e leis de dados. Entre os especialistas que o Cândido aciona estão [data-engineer](Agente-data-engineer), [data-scientist](Agente-data-scientist) e [ml-engineer](Agente-ml-engineer). Voltar para a [Home](Home).
