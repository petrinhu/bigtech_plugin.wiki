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
- `--add_tests_audit`: acrescenta, só quando você pede, os itens de teste e de auditoria que você escolher (veja "Testes e auditoria: só o necessário", mais abaixo).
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

- `🔍 Pendente verificação`: a implementação foi entregue, mas a verificação automática do repositório (o [CI](Glossario) do ramo) ainda não fechou verde.
- `✅ Concluído`: quando o CI do ramo fecha verde. Em projeto sem CI na nuvem, vale a verificação local seletiva (o pré-CI).

Ou seja, assim que você termina de implementar, marque `🔍 Pendente verificação`; o `✅ Concluído` fica para quando o CI do ramo ficar verde. Isso evita dar por pronto algo que ainda não passou pela verificação.

**3. Trabalho novo no meio do caminho vai para a INBOX.** Quando surge uma tarefa nova enquanto você está focado em outra, não pare para repriorizar tudo. Anote-a na **INBOX** do `TODO.md` (a seção de entrada, que fica antes da tabela) e siga o que estava fazendo. A INBOX é a caixa de entrada da tabela: um lugar para não perder a ideia sem quebrar o seu ritmo. Mais tarde, o `--drain` integra esses itens na ordem certa.

**4. Reordenar é a parte cara, use com critério.** Recalcular a ordem das linhas (`/bigtech:tab_pendencias --reorder`) exige julgamento e pode acionar o time de agentes em tabelas grandes. Por isso, reordene só quando uma prioridade real mudar: surgiu uma dependência nova, a INBOX acumulou itens, ou apareceu algo urgente. No dia a dia, os passos 1 a 3 mantêm a tabela viva sem esse custo.

O plugin ajuda a lembrar desses hábitos: o [Hook: tab-pendencias-reminder](Hook-tab-pendencias-reminder) avisa quando a tabela falta ou parece defasada.

## Testes e auditoria: só o necessário

A skill segue o **piso de testes**: teste só para a lógica do produto (as regras que o seu programa precisa cumprir), e a verificação automática do repositório, o CI, é a barreira única. Por isso, ela **não injeta** itens de teste nem de auditoria na tabela e não cria o `TESTES.md` nem o `AUDITORIAS.md` por conta própria.

No fim do `--create` e do `--reorder`, ela faz no máximo **uma linha de sugestão**, sem escrever nada na tabela:

- **Teste da lógica do produto:** quando um item traz uma regra de produto e nenhum teste previsto, ela sugere testar essa regra junto do próprio item. O **teste unitário** anda junto com o código (é escrito antes ou ao mesmo tempo, pela disciplina de TDD), então não vira uma tarefa separada.
- **Auditoria de segurança, só na exceção:** quando o projeto toca segurança, privacidade (dados pessoais) ou deploy irreversível (login, permissão, token, segredo, apagar dados, schema de banco ou rotação de chave), ela sugere um item de auditoria de segurança (`AUD-SEC`) numa onda depois do código que ele cobre.

Fora desses dois casos, ela não sugere teste nem auditoria.

**Quer outros testes ou auditorias?** Peça com o `--add_tests_audit`. A skill acrescenta os itens que você escolher do catálogo, já filtrados pela tecnologia do projeto, cria o `TESTES.md` e o `AUDITORIAS.md` se faltarem (sem sobrescrever nada) e reordena a tabela.

Quando esses itens existem, eles vêm sempre **depois** do que verificam, nunca antes: auditar algo que ainda não foi feito não faz sentido. Cada auditoria roda uma vez, e a correção de um achado é conferida no CI, sem nova auditoria.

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
4. Ordena tudo pelo método (dependência, depois valor) e agrupa em ondas.
5. Escreve a tabela no `TODO.md`, com as linhas já na ordem de execução.
6. No fim, mostra no máximo uma linha de sugestão de teste ou de auditoria de segurança, sem escrever nada na tabela.

Depois, quando novas tarefas surgirem, use o `--add` (uma tarefa) ou o `--reorder` (muitas, ou uma mudança de prioridade) para reencaixar tudo na melhor ordem, sem perder o que já estava marcado como concluído.

## Segurança ao consultar o git do projeto

Algumas ferramentas da skill consultam o git (o programa que guarda a história do projeto). O `--audit`, por exemplo, confere se uma tarefa que a tabela descreve como "não pushado" (ainda não enviada ao servidor) ou "commit local" já foi enviada. Só que a configuração local de um repositório (o arquivo `config` dentro da pasta `.git`) pode mandar o git rodar outros programas. Num repositório que veio de outra pessoa, uma simples consulta poderia, assim, rodar um programa malicioso no seu computador.

Desde a versão 2.3.13, antes de rodar o git, as ferramentas leem essa configuração como texto, sem executar nada, e só seguem quando todas as opções dela estão numa lista de opções conhecidas, como o nome e o e-mail do autor, o tratamento do fim de linha e o endereço do remoto (a cópia do projeto guardada num servidor, como o GitHub). Os programas da skill escritos em Python passam as consultas ao git por esse filtro, que também desliga, nessas consultas, os recursos do git que poderiam rodar outros programas; a consulta ao remoto roda à parte, fora do repositório, como explicado abaixo. As suas configurações globais do git (as que valem para todos os seus projetos) continuam valendo nessas consultas.

O que muda para você:

- **Repositório com uma opção fora da lista:** o git não roda, e a ferramenta avisa "não verificável", com o nome da opção que barrou a consulta, em vez de seguir. O mesmo acontece, com o aviso de configuração ilegível, quando a configuração está escrita de um jeito que essa leitura simples não entende.
- **Endereço do remoto:** a conferência do que já foi enviado só consulta um endereço que começa com `https://` ou `ssh://`, ou que tem o formato `usuario@servidor:caminho`, e só quando o remoto tem um endereço só. Um remoto numa pasta do próprio computador, ou com outro tipo de endereço, não é consultado: essa conferência dá "não verificável", e o endereço, que pode conter uma senha, não aparece. A consulta ao remoto roda numa pasta temporária, fora do repositório, sem as suas configurações globais do git, sem o programa que guarda as suas senhas do git e sem perguntar a senha; então, num remoto `https://` que só aceita a senha guardada por esse programa ou digitada na hora, essa conferência também dá "não verificável".
- **Checagem do travessão antes do commit** (a checagem opcional que barra o travessão longo e o curto em texto feito para o leitor): num repositório com uma opção fora da lista, ou que o próprio git recusa, ela se desliga e avisa "não verificável (...); gate desligado", sem barrar o commit.

## Os testes das ferramentas da skill

A skill usa ferramentas próprias, pequenos programas que cuidam do frescor da tabela, da entrada de tarefas novas, da auditoria e da correção do `TODO.md`, entre outras tarefas. Desde a versão 2.3.11, os testes dessas ferramentas vêm dentro do plugin, na pasta `skills/tab_pendencias/tests`, e o [CI](Glossario) os roda junto com os outros testes do plugin: no Linux e no Windows e, a cada lançamento, também no Debian, no Fedora e no Arch. O teste de uma ferramenta que não veio para o plugin aparece como pulado (*skip*), com o motivo à vista.

Esses testes conferem o próprio plugin. Eles não entram na tabela do seu projeto e não mudam a regra de "Testes e auditoria: só o necessário", mais acima.

## Relação com as outras skills

- A [/bigtech:bigtech](Skill-bigtech) e a [/bigtech:proj_software](Skill-proj_software) usam a `/bigtech:tab_pendencias` como a tabela oficial de planejamento do projeto.
- Os agentes conferem se a tabela existe antes de começar (o "pre-flight"), mas nunca a criam sozinhos: quem inicia esta skill é a conversa principal.

---

Veja também o agente que coordena a ordenação quando a tabela é grande: [Cosmo (COO)](Agente-cosmo-coo). Voltar para a [Home](Home).
