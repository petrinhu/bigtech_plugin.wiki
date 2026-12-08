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
- `--drain`: esvazia a INBOX, integrando à tabela os itens que já dá para classificar. O que depende de decisão sua fica lá, à espera (veja "Como o `--drain` trata a INBOX", mais abaixo).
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

### Como o `--drain` trata a INBOX

A INBOX guarda as descobertas que ainda não entraram na tabela. O `--drain --apply` é o modo que grava as mudanças no `TODO.md`. Nele, você passa num arquivo JSON (um formato de texto que um programa lê direto), indicado na opção `--judgments-json`, uma decisão para cada linha da INBOX que ainda não tem uma. Essa decisão se chama **julgamento**: `integrate` ou `split` transformam a linha em uma ou mais tarefas da tabela, e `keep` a deixa na INBOX, marcada com um bloco `[triage ...]`, o sinal de que a linha já passou pela triagem. No arquivo, cada julgamento leva uma **chave**, o nome que aponta a linha da INBOX a que ele se refere.

A partir da versão 2.3.15:

- **Julgamentos misturados funcionam:** o mesmo arquivo pode ter `integrate` ou `split` e também `keep`. Até a versão 2.3.14, essa mistura fazia o drain falhar sempre, com o erro `classifiable_inbox_present`.
- **O bloco `[triage ...]` vale também no começo da linha:** até a versão 2.3.14, ele só era procurado depois do primeiro `:` da linha. Ele continua valendo logo depois do ID (o código curto da tarefa, como `LEG-9` em `LEG-9: texto`), e um `:` no meio do texto não muda nada.
- **Numa linha sem ID, a chave é o texto inteiro da linha:** o trecho antes do primeiro `:` só conta como ID quando é uma palavra sem espaço e sem sinais como crase, colchete ou barra. Até a versão 2.3.14, numa linha sem ID com `:` no texto, a chave era o trecho antes do `:`, e essa linha, mantida com `keep`, perdia esse trecho.
- **Chaves completas no relatório:** o relatório do drain, o texto que ele mostra ao rodar, lista cada linha sem decisão com a chave dela e a descrição cortada em 60 caracteres. Agora ele traz também a linha `judgment_keys: [...]`, com todas as chaves completas numa lista em JSON. Copie as chaves dali para o seu arquivo de julgamentos.

Continua como antes:

- **O resultado pode ser parcial, mas nada se perde:** se uma gravação falhar no meio, o drain para com erro. O que já foi gravado fica gravado, e as linhas que faltaram, inclusive as julgadas com `keep`, continuam na INBOX sem decisão. Para tentar de novo, corrija o julgamento, faça commit do `TODO.md` e rode outra vez, porque o `--apply` recusa um `TODO.md` com mudança ainda não commitada.
- **O `--json` lê os julgamentos da entrada padrão:** com o `--drain`, a opção `--json` continua querendo dizer ler os julgamentos da entrada padrão (stdin), o canal por onde o comando recebe texto direto, sem precisar de um arquivo. Não existe opção que mostre o relatório em JSON: a parte feita para um programa ler é a linha `judgment_keys:`.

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

## Segurança com repositório vindo de outra pessoa

Um repositório git guarda na pasta `.git` a história do projeto e também configurações e hooks (pequenos programas que o git roda sozinho em certos momentos). Quando um projeto chega a você como zip, tar ou pasta copiada, a pasta `.git` vem inteira, do jeito que a outra pessoa a deixou. O próprio manual do git avisa que não é seguro rodar o git dentro de uma pasta `.git` vinda de fonte não confiável. Um `git clone` comum é diferente: ele monta uma pasta `.git` nova e não traz a configuração, os hooks nem os outros arquivos de dentro do `.git` de origem.

Até a versão 2.3.13, um `.git` preparado por outra pessoa podia fazer a skill gravar fora do projeto. Um link simbólico (um arquivo que só aponta para outro) plantado no lugar certo fazia a trava de escrita da tabela esvaziar um arquivo seu, fazia o registro das tarefas que estão entrando na tabela gravar numa pasta escolhida por quem preparou o projeto e fazia o registro do hook de frescor acrescentar uma linha a um arquivo seu. A skill também rodava o git dentro do projeto, então a configuração e os hooks daquele `.git` podiam fazer o git rodar um programa.

A partir da versão 2.3.14:

- Todo arquivo que a skill lê ou grava passa por um único módulo, que nunca segue link simbólico e confere o arquivo depois de aberto, e não antes. Ele também recusa um FIFO (um arquivo especial que fica parado à espera de que outro programa o leia) e um hard link (o mesmo arquivo com mais de um nome) onde esperava um arquivo comum.
- O git roda numa pasta-sombra: uma pasta temporária que o plugin cria só para aquela consulta, com uma configuração mínima escrita por ele, e apaga logo depois. Dali o git lê só os dados do projeto, como a história e os arquivos registrados. A configuração e os hooks do repositório nunca são lidos, nem as suas configurações globais do git.
- O git é procurado só nas pastas do PATH escritas com o caminho completo; a pasta atual e a do projeto não contam. Assim, no Windows, um `git.exe` deixado dentro do projeto não roda no lugar do git de verdade.
- O plugin precisa do Python 3.11 ou mais novo (veja a [Instalação](Instalacao)).

### O que muda para você

- **Conferência com o remoto:** o `--audit` não confere mais, no remoto (a cópia do projeto guardada num servidor, como o GitHub), as tarefas descritas como "não pushado", "commit local" ou "está na branch X", porque o endereço do remoto fica na configuração do repositório. Vale para qualquer repositório, inclusive os seus. Essas tarefas aparecem como um aviso leve (COSMÉTICO) "não verificável", mesmo quando a descrição ainda é verdade. A exceção é uma tarefa "não pushado" ou "commit local" que cita entre crases um arquivo já idêntico no branch principal local: ela continua aparecendo como "possivelmente OBSOLETA".
- **Repositório que o plugin não lê com segurança:** a skill para e diz o motivo, em vez de seguir em frente. Isso acontece, por exemplo, com as referências no formato reftable, com objetos guardados fora do repositório (um clone feito com `--shared` ou `--reference`), com um `.git` que é link ou com um repositório de outro usuário do computador. Um submódulo comum e uma segunda pasta de trabalho criada com `git worktree add` continuam funcionando.
- **Hook de frescor copiado para o projeto:** se você seguiu a receita que copia os arquivos para `.githooks/`, copie de novo. Agora são cinco: `todo_freshness.py`, `todo_lib.py`, `git_cru.py`, `es_confinada.py` e `es_confinada_win.py`. Se faltar algum, aparece um erro depois de cada commit. Uma cópia antiga continua rodando do jeito da 2.3.13, sem as proteções novas.
- **No Windows:** a skill só usa pastas temporárias e de estado dentro da sua pasta de usuário (o perfil), que por padrão só você, o sistema e os administradores podem abrir.

### Se aparecer "não verificável" ou "RECUSADO"

Antes de tudo, pergunte: esta pasta veio de outra pessoa, como um zip, um tar, uma pasta copiada ou uma pasta compartilhada? Se veio, não tente consertar o `.git` dela. Faça um `git clone` novo a partir do endereço original e trabalhe no clone.

As mensagens das ferramentas saem sem acentos, do jeito mostrado abaixo. Há quatro situações diferentes.

**1. O aviso COSMÉTICO "não verificável" do `--audit`.** É a conferência com o remoto que deixou de rodar (veja acima). Não há nada a fazer. Se o aviso for `CHK-21 nao verificavel (muitos)`, num projeto sem git, a busca por tabelas de checklist fora do `TODO.md` parou num teto da varredura (10 mil pastas, 1 milhão de entradas ou 50 mil arquivos `.md`) e não rodou; o resto da auditoria vale.

**2. O repositório inteiro foi recusado.** O `todo_sync`, o `todo_health`, o `--audit` e o `--fix` param com esta linha e não gravam nada:

```text
Repositorio git nao pode ser verificado com seguranca: nao verificavel: <motivo>.
```

Nesse repositório, o aviso de frescor depois do commit e os avisos de começo de sessão não aparecem; no lugar deles, a cada mensagem sua, o assistente recebe a nota `tab_pendencias: repositorio nao verificavel (<motivo>); sinais deste repo suspensos nesta sessao.`. No `--audit`, um problema que só aparece na hora de rodar o git, como o `info/grafts`, vira um achado `CHK-21 nao verificavel`, e o resto da auditoria segue. O motivo indica o que fazer:

| Motivo na mensagem | O que fazer |
|---|---|
| `refs em reftable` | Converta as referências para o formato comum: `git refs migrate --ref-format=files`. |
| `objetos fora do repo` | Rode `git repack -a -d` e apague `.git/objects/info/alternates` (e `http-alternates`, se existir). Num clone novo, use `git clone --dissociate`. |
| `objects/ tem entrada recusada (hard_link)` | No Linux e no macOS, só quando os objetos são de outro usuário. Rode `git repack -a -d` ou clone de novo com `git clone --no-local`. |
| `objects/ (muitos)` | A pasta de objetos do git passou do teto da varredura, que é de 1 milhão de entradas. Junte os objetos soltos num pacote com `git repack -a -d`. |
| `info/grafts` | Converta o arquivo antigo que reescreve a história: `git replace --convert-graft-file`. |
| `split index com index.skipHash` | Rode os comandos que a própria mensagem mostra. |
| `GIT_INDEX_FILE fora dos nomes do gitdir` | Desfaça a variável `GIT_INDEX_FILE` (ou abra um terminal novo) e rode de novo. |
| `dono` | O repositório é de outro usuário do computador. Trabalhe num clone seu. |
| `extensao` | O repositório usa um recurso do git que o plugin não conhece. Trabalhe num clone comum. |

**3. Um arquivo foi recusado.** Esta linha fala de um arquivo, não do repositório inteiro, e nunca diz "não verificável":

```text
tab_pendencias: RECUSADO <raiz>:<caminho> (<motivo>). Nada foi lido nem gravado nesse caminho. <o que fazer>
```

Ela aparece quando o `TODO.md`, uma configuração da skill ou um arquivo que a skill usa para controle é um link simbólico, um FIFO ou um hard link, é de outro usuário ou é grande demais. Nada foi lido nem gravado ali, e o arquivo para onde um link aponta fica intacto. O fim da linha diz o que fazer; para um link, por exemplo: "Substitua o link por um arquivo comum; o tab_pendencias nao segue links dentro do repositorio." Para um hard link, ela mostra o comando que separa os dois nomes. Se o motivo for `modo`:

- no Linux e no macOS, uma pasta de estado da skill está aberta para o grupo ou para outros usuários. O nome dela aparece na mensagem, depois de `estado:`, e ela fica na pasta da variável `XDG_RUNTIME_DIR` ou, sem essa variável, em `~/.cache`. Rode `chmod 700` nessa pasta;
- no Windows, uma pasta temporária ou de estado está fora da sua pasta de usuário, em geral porque a variável `TEMP` aponta para fora dela (como `C:\Temp`). Volte a `TEMP` para o padrão, dentro do seu perfil.

Durante a sessão, o assistente também pode receber um aviso como `tab_pendencias: TODO.md recusado (link); sinais deste repo suspensos nesta sessao.`: os avisos de pendências daquele projeto param até a próxima sessão.

**4. A checagem do travessão barrou o commit.** É a checagem opcional antes do commit (a que barra o travessão longo e o curto em texto feito para o leitor). Num repositório não verificável, ela barra o commit e diz o motivo, em vez de deixá-lo passar sem conferir:

```text
no_mdash_staged: FAILED. repositorio nao verificavel (<motivo>). ...
```

Resolva o motivo como na tabela da situação 2. Ela também barra o commit quando não acha o git numa pasta do PATH escrita com o caminho completo (`no_mdash_staged: FAILED. git nao encontrado por caminho absoluto no PATH ...`); até a versão 2.3.13, sem o git, ela deixava passar. E barra quando o `.no_mdash.json` do projeto é recusado, por exemplo por ser um link (aí vem junto a linha `RECUSADO` da situação 3). Fora de um repositório git, ela deixa passar, com um aviso. Se ela barrar todo commit, em qualquer repositório, com um erro do Python, confira se o `python3 --version` mostra 3.11 ou mais novo.

## Os testes das ferramentas da skill

A skill usa ferramentas próprias, pequenos programas que cuidam do frescor da tabela, da entrada de tarefas novas, da auditoria e da correção do `TODO.md`, entre outras tarefas. Desde a versão 2.3.11, os testes dessas ferramentas vêm dentro do plugin, na pasta `skills/tab_pendencias/tests`, e o [CI](Glossario) os roda junto com os outros testes do plugin: no Linux e no Windows e, a cada lançamento, também no Debian, no Fedora e no Arch. O teste de uma ferramenta que não veio para o plugin aparece como pulado (*skip*), com o motivo à vista.

Esses testes conferem o próprio plugin. Eles não entram na tabela do seu projeto e não mudam a regra de "Testes e auditoria: só o necessário", mais acima.

## Relação com as outras skills

- A [/bigtech:bigtech](Skill-bigtech) e a [/bigtech:proj_software](Skill-proj_software) usam a `/bigtech:tab_pendencias` como a tabela oficial de planejamento do projeto.
- Os agentes conferem se a tabela existe antes de começar (o "pre-flight"), mas nunca a criam sozinhos: quem inicia esta skill é a conversa principal.

---

Veja também o agente que coordena a ordenação quando a tabela é grande: [Cosmo (COO)](Agente-cosmo-coo). Voltar para a [Home](Home).
