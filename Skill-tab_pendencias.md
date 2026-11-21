# Skill: /bigtech:tab_pendencias

Esta página explica a skill `/bigtech:tab_pendencias` de forma didática. Se algum termo for novo, consulte o [Glossário](Glossario).

## O que a /bigtech:tab_pendencias faz

A `/bigtech:tab_pendencias` cria e mantém uma **tabela de tarefas** (o que falta fazer no projeto), ordenada de cima para baixo na melhor sequência para **evitar retrabalho**. O nome significa "tabela de pendências".

O diferencial: a ordem das linhas já é a ordem recomendada de execução. E tarefas que podem ser feitas ao mesmo tempo aparecem agrupadas em uma "onda".

A tabela é gravada sempre no arquivo `TODO.md`, na raiz do projeto.

## Quando usar

Use quando pensar em frases como:

- "O que ainda falta fazer aqui?"
- "Em que ordem devo fazer as coisas?"
- "Planejar os passos do projeto."
- "Organizar o backlog (a lista de tarefas)."
- "Reordenar para perder menos tempo com retrabalho."

## Como invocar

Dentro do Claude Code, use uma das opções:

```
/bigtech:tab_pendencias --create
/bigtech:tab_pendencias --show
/bigtech:tab_pendencias --main
/bigtech:tab_pendencias --reorder
/bigtech:tab_pendencias --add_tests_audit
/bigtech:tab_pendencias --add
/bigtech:tab_pendencias --drain
/bigtech:tab_pendencias --audit
/bigtech:tab_pendencias --fix
```

O que cada opção faz:

- `--create`: cria a tabela do zero, a partir das tarefas que você listar.
- `--show`: mostra a tabela completa, inclusive o que já foi concluído.
- `--main`: mostra só o que ainda falta (esconde o que já terminou).
- `--reorder`: recalcula a ordem quando novas tarefas entram ou as dependências mudam.
- `--add_tests_audit`: acrescenta itens de testes e auditoria que faltavam no planejamento.
- `--add`: acrescenta uma tarefa nova. O agente julga o impacto, e a skill grava a tarefa no lugar certo da tabela, ou na INBOX quando ela é ambígua ou depende de uma decisão sua.
- `--drain`: esvazia a INBOX, integrando à tabela os itens que já dá para classificar. O que depende de decisão sua fica lá, à espera.
- `--audit`: confere a estrutura do `TODO.md` e lista os defeitos que achar. Não muda nada no arquivo.
- `--fix`: corrige só os defeitos mecânicos que o `--audit` encontrou (por exemplo, um trecho duplicado), um tipo de cada vez e com a sua confirmação. Nunca muda o status de uma tarefa nem reordena.

Você também pode falar em português: "o que falta" leva ao `--main`; "criar tabela" leva ao `--create`; "reordenar" leva ao `--reorder`; "auditar a tabela" leva ao `--audit`.

## Como ela decide a ordem

A skill usa dois critérios combinados, explicados no [Glossário](Glossario):

1. **Ordenação topológica:** nada aparece antes daquilo de que depende. Se a tarefa B precisa da A pronta, A vem antes.
2. **WSJF** (menor trabalho ponderado primeiro): dentro do que é possível fazer, sobe o que entrega mais valor por menos esforço. O efeito prático: as decisões de base e as difíceis de reverter sobem ao topo, porque errar nelas custa o retrabalho mais caro.

Depois, a skill agrupa em **ondas** (W1, W2, W3): tarefas da mesma onda não dependem umas das outras e têm valor parecido, então podem ser feitas em paralelo.

## A tabela tem 10 colunas

Cada tarefa vira uma linha com estas informações:

| Coluna | O que indica |
|---|---|
| WSJF | a nota de valor por esforço que ajuda a ordenar a tarefa |
| ID | um código curto para a tarefa |
| Onda | grupo de tarefas paralelizáveis (W1, W2, ...) |
| Grupo | a área da tarefa |
| Descrição Técnica | o que precisa ser feito |
| Prioridade | Alta, Média ou Baixa |
| Pré-requisito | o que precisa estar pronto antes |
| Dificuldade | Alta, Média ou Baixa |
| Status | pendente, em andamento, pendente de verificação, concluído, e assim por diante |
| Estado Auditado | se já passou por revisão de qualidade |

Tabelas antigas, com menos colunas, continuam válidas para o `--show` e o `--main`. Ao rodar o `--reorder` numa delas, a skill acrescenta a coluna que falta.

## Frescor: manter a tabela viva

Uma tabela só ajuda enquanto reflete a realidade. Manter esse "frescor" é barato e quase todo manual: não precisa acionar o time de agentes a cada passo. Quatro hábitos simples bastam.

**1. Ao fechar ou avançar um item, registre no commit.** Quando você termina um trabalho que conclui ou faz progredir uma linha da tabela, cite o ID do item (por exemplo, `V-12`) na mensagem do commit e atualize a coluna `Status` dessa linha no mesmo commit. Assim o código e a tabela andam juntos, e quem ler o histórico entende o que cada commit fechou. Isso é manual e leve: não dispara a equipe de agentes.

**2. O Status segue um caminho.** Entregar a implementação não é o fim. O Status percorre uma sequência:

- `🔍 Pendente verificação`: a implementação foi entregue, mas ainda não passou por teste ou auditoria.
- `✅ Concluído`: só depois da onda de teste e auditoria confirmar que está correto.

Ou seja, assim que você termina de implementar, marque `🔍 Pendente verificação`; o `✅ Concluído` fica reservado para quando a verificação acontecer. Isso evita dar por pronto algo que ninguém revisou ainda.

**3. Trabalho novo no meio do caminho vai para a INBOX.** Quando surge uma tarefa nova enquanto você está focado em outra, não pare para repriorizar tudo. Anote-a na **INBOX** do `TODO.md` (a seção de entrada, que fica antes da tabela) e siga o que estava fazendo. A INBOX é a caixa de entrada da tabela: um lugar para não perder a ideia sem quebrar o seu ritmo. Mais tarde, o `--drain` integra esses itens na ordem certa.

**4. Reordenar é a parte cara, use com critério.** Recalcular a ordem das linhas (`/bigtech:tab_pendencias --reorder`) exige julgamento e pode acionar o time de agentes em tabelas grandes. Por isso, reordene só quando uma prioridade real mudar: surgiu uma dependência nova, a INBOX acumulou itens, ou apareceu algo urgente. No dia a dia, os passos 1 a 3 mantêm a tabela viva sem esse custo.

O plugin ajuda a lembrar desses hábitos: o [Hook: tab-pendencias-reminder](Hook-tab-pendencias-reminder) avisa quando a tabela falta ou parece defasada.

## Testes e auditoria entram automaticamente

Um cuidado importante da skill: ela garante que **testes** e **auditoria** (revisão de qualidade) estejam no planejamento, porque eles fazem parte do "trabalho terminado" (a definição de pronto).

Duas regras de ordem que ela respeita sempre:

- O **teste unitário** anda junto com o código (ele é escrito antes ou ao mesmo tempo, pela disciplina de TDD), então não vira uma tarefa separada na tabela.
- Os **demais testes** (integração, ponta a ponta, segurança) e as **auditorias** vêm **depois** do que eles verificam, nunca antes. Auditar algo que ainda não foi feito não faz sentido.

Se faltarem esses itens, a skill pergunta antes de acrescentar (ela nunca faz isso em silêncio), com forte recomendação a favor.

## Cada auditoria já sugere as ferramentas

O catálogo de auditorias usado pela skill tem uma coluna **Ferramentas**: para cada tema de auditoria, ela já indica as ferramentas típicas adequadas ao tipo de projeto. Por exemplo, a auditoria de **cobertura de testes** (AUD-COV) sugere `lcov`/`gcov` para projetos em C e C++, `coverage.py`/`pytest-cov` para Python, e os equivalentes de cada tecnologia. Assim, quando uma auditoria entra na tabela, você já sabe com que ferramenta começar, sem precisar pesquisar. As ferramentas são sugestões úteis; a escolha final continua sendo sua.

## Anti-exagero também aqui

A skill se ajusta ao tamanho da tabela. Antes de montar, o Cosimo (Chief of Staff) recomenda a abordagem, e você escolhe:

- **Tabela pequena** (até cerca de 8 itens, poucas dependências): a própria skill faz a ordenação, sem acionar um time de agentes.
- **Tabela grande**, cheia de dependências cruzadas: a skill aciona um time coordenado pelo Cosmo (COO). Cada agente olha os itens por uma lente diferente (dependência técnica, valor de negócio, esforço, sequenciamento), e o Cosmo consolida a ordem final.

## Exemplo simples, passo a passo

Você digita:

```
/bigtech:tab_pendencias --create
```

O que acontece:

1. A skill coleta as tarefas (suas, ou de um documento que você indicar).
2. Pergunta o essencial: onde gravar (sugere `TODO.md` na raiz) e o título do projeto.
3. Recomenda a abordagem (sozinha ou com o time), conforme o tamanho da tabela, e espera a sua escolha.
4. Detecta a tecnologia do projeto e calcula quais testes e auditorias se aplicam.
5. Ordena tudo pelo método (dependência, depois valor) e agrupa em ondas.
6. Escreve a tabela no `TODO.md`, com as linhas já na ordem de execução.

Depois, quando novas tarefas surgirem, use o `--add` (uma tarefa) ou o `--reorder` (muitas, ou uma mudança de prioridade) para reencaixar tudo na melhor ordem, sem perder o que já estava marcado como concluído.

## Relação com as outras skills

- A [/bigtech:bigtech](Skill-bigtech) e a [/bigtech:proj_software](Skill-proj_software) usam a `/bigtech:tab_pendencias` como a tabela oficial de planejamento do projeto.
- Os agentes conferem se a tabela existe antes de começar (o "pre-flight"), mas nunca a criam sozinhos: quem inicia esta skill é a conversa principal.

---

Veja também o agente que coordena a ordenação quando a tabela é grande: [Cosmo (COO)](Agente-cosmo-coo). Voltar para a [Home](Home).
