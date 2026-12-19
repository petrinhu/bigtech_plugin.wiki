# Hook: tab-pendencias-reminder

Esta página explica o hook `tab_pendencias_reminder.py` de forma didática. Se algum termo for novo, consulte o [Glossário](Glossario).

## O que é um hook

Um **hook** (gancho automático) é um pequeno programa que dispara sozinho em um momento específico, sem você pedir. O **bigtech** traz 11 hooks; este é um deles.

## O que o tab-pendencias-reminder faz

O `tab-pendencias-reminder` cuida da **tabela de tarefas do projeto** (o arquivo `TODO.md`). Ele lembra de criá-la quando falta e avisa quando ela parece defasada, sempre como lembrete leve.

O nome significa "lembrete de tabela de pendências". "Tabela de pendências" é a lista do que falta fazer no projeto, ordenada para evitar retrabalho (veja a [Skill: /bigtech:tab_pendencias](Skill-tab_pendencias)). "Defasagem" aqui quer dizer: a tabela ficou para trás em relação ao trabalho que de fato aconteceu no projeto.

Este hook tem **duas partes**, em dois arquivos com o mesmo nome, `tab_pendencias_reminder.py`. Uma fica dentro da pasta da skill `tab_pendencias`; a outra fica na pasta de hooks do plugin. Cada parte cuida de um tipo de aviso, e nenhuma repete o aviso da outra.

## Parte 1: o motor de sinais da tabela

Esta parte mora dentro da própria skill `tab_pendencias`. Ela lê o estado do projeto e emite **sinais**, cada um no momento certo.

Os sinais são para o assistente: o hook os põe no contexto dele, sem mandar mensagem para a sua tela. Desde a versão 2.3.10, o texto de cada sinal chega ao assistente em inglês e diz, em forma de ordem, a ação que ele deve tomar. O que outros programas leem fica igual, sem tradução: o nome de cada sinal (que começa com `TAB_`), os comandos e as opções (como `--create` e `--drain`), a palavra INBOX e o status "Pendente verificação".

### No início da sessão (SessionStart)

- **Criar a tabela:** o projeto é um repositório git e ainda não tem `TODO.md` na raiz. O aviso manda rodar `/bigtech:tab_pendencias --create`.
- **Atualizar o status:** há tarefas pendentes ou em andamento, e a tabela não é tocada há pelo menos 5 commits ou 3 dias. O aviso manda rodar o `todo_sync.py`, uma ferramenta da skill que atualiza o status, gasta pouco e nunca reordena a tabela.
- **Triar a INBOX:** a caixa de entrada da tabela tem itens que já dá para classificar, itens parados há tempo demais ou anotações de outra sessão na pasta `inbox/`. O aviso manda rodar o `--drain` no próximo ponto seguro, sem reordenar a tabela inteira só porque o tempo passou.
- **Decisão sua envelhecida:** um item da INBOX que espera uma decisão sua ficou velho. O aviso manda apresentar a você de 2 a 3 opções, com os prós e os contras de cada uma, numa pergunta, e rodar de novo a inclusão da tarefa depois da sua decisão.
- **Verificação acumulada:** há 5 ou mais tarefas em "pendente de verificação", ou há pelo menos uma e a tabela não é tocada há 7 dias ou mais. O aviso manda conferir o CI do ramo (a verificação automática do repositório) e marcar como concluídas as tarefas que ficaram verdes.
- **Recuperar uma entrada interrompida:** uma inclusão de tarefa ficou pela metade. O aviso manda rodar a recuperação, que pode ser repetida sem estragar nada, antes de uma nova inclusão.

Um "commit" é um ponto salvo na história do projeto pelo **git**, a ferramenta que registra a história das mudanças.

### A cada mensagem sua (UserPromptSubmit)

- **Entradas de outra sessão:** outra sessão deixou anotações novas na pasta `inbox/` do projeto. O aviso manda integrá-las à tabela na conversa principal. Um mesmo aviso não se repete na mesma sessão, a menos que o fato mude.

### Como ajustar os limiares

Os valores acima já funcionam bem na maioria dos casos, então **você não precisa configurar nada**. Se quiser personalizar, crie um arquivo `.tab_pendencias.ini` ao lado do `TODO.md`, com uma seção `[signals]`:

```ini
[signals]
status_sync_min_commits = 5
status_sync_min_days = 3
verification_aging_min_count = 5
verification_aging_min_days = 7
```

### Quando os sinais param

Desde a versão 2.3.14, o hook lê os arquivos do projeto sem seguir link simbólico (um arquivo que só aponta para outro). Se o `TODO.md`, o `.tab_pendencias.ini` ou o `.tab-staleness.json` for um link, um FIFO (um arquivo especial que fica parado à espera de que outro programa o leia) ou um hard link (o mesmo arquivo com mais de um nome), o assistente recebe um aviso como `tab_pendencias: TODO.md recusado (link); sinais deste repo suspensos nesta sessao.`, com o nome do arquivo e o motivo, e os sinais daquele projeto param até a próxima sessão. Num repositório que o plugin não lê com segurança, os sinais desta parte não aparecem, e a parte 2 (abaixo) passa ao assistente, a cada mensagem sua, a nota `tab_pendencias: repositorio nao verificavel (<motivo>); sinais deste repo suspensos nesta sessao.`. Com um Python mais antigo que o 3.11, esta parte falha com um erro, e a parte 2 avisa `tab_pendencias: modulo de E/S ausente; hook inativo.` e fica parada; a causa, aí, é a versão do Python. O que fazer em cada caso está na página da [Skill: /bigtech:tab_pendencias](Skill-tab_pendencias), na seção sobre segurança.

## Parte 2: o lembrete de sessão longa

Esta parte mora na pasta de hooks do plugin e faz só o que o motor de sinais não faz: medir o tempo da sessão.

- No **início da sessão**, ela anota a hora em que a sessão começou, numa pasta privada do seu usuário.
- A **cada mensagem**, se a sessão já passou de 2 horas e o projeto tem o marcador de porte (`.bigtech-porte`) e o `TODO.md`, ela dá um **nudge** (cutucão gentil) único: lembra de marcar no `Status` o que já foi entregue e de reordenar só se a prioridade mudou.

Você pode ajustar esta parte com um arquivo `.tab-staleness.json` na raiz do projeto:

- `horas_sessao`: depois de quantas horas de sessão o nudge aparece.
- `off`: se for `true`, desliga o nudge.

Para silenciar esta parte em todos os projetos, defina a variável de ambiente `BIGTECH_TAB_REMINDER=off`.

## Quem cria ou reordena a tabela

O hook **apenas avisa**; ele nunca cria nem reordena a tabela sozinho. Quem inicia a skill `/bigtech:tab_pendencias` é a **conversa principal** (a conversa com você), porque os agentes especialistas não têm a ferramenta que dispara skills. Quando você roda a `/bigtech:tab_pendencias`, a skill gera ou reorganiza o `TODO.md` com as tarefas na ordem recomendada (por dependência e por valor, agrupadas em ondas).

## Ele lê o git em modo somente-leitura

Para medir a defasagem, o hook faz só **consultas** ao git, com argumentos fixos, sem passar por um shell e com tempo limite de 15 segundos. Ele só **lê** o histórico: não grava nada no repositório, não acessa a rede e não altera arquivos. Desde a versão 2.3.14, cada consulta roda numa pasta-sombra, uma pasta temporária que o plugin cria só para aquela consulta e apaga logo depois. Dali o git lê só os dados do projeto, como a história e a lista de arquivos, e nunca a configuração nem os hooks do repositório. O git é procurado só nas pastas do PATH (a lista de pastas onde o sistema procura os comandos) escritas com o caminho completo; a pasta atual e a do projeto não contam. Assim, no Windows, um `git.exe` deixado dentro do projeto não roda no lugar do git de verdade. É um comportamento benigno, detalhado no [SECURITY.md](https://github.com/petrinhu/bigtech_plugin/blob/main/SECURITY.md) do projeto.

## Ele nunca trava o seu trabalho

Este hook foi feito para **nunca interromper** a sessão. Ele é apenas um lembrete: sempre termina sem erro e nunca bloqueia o turno. A exceção é um Python mais antigo que o 3.11, em que a parte 1 falha ao carregar (veja "Quando os sinais param", acima); mesmo aí o turno segue. Se algo der errado (o projeto não é um repositório, a saída do git veio diferente do esperado), ele simplesmente não mostra nada. Desde a versão 2.3.14, ele reconhece o repositório pela pasta `.git`, mesmo quando não acha o git; aí mede a defasagem só pela data do `TODO.md`, sem contar commits. Diante de um arquivo recusado ou de um repositório que o plugin não lê com segurança, ele deixa uma nota curta para o assistente, em vez do silêncio (veja "Quando os sinais param", acima). Esse comportamento se chama **fail-open**: na dúvida, deixa passar.

## Relação com os outros hooks

- O [bigtech-porte-reminder](Hook-bigtech-porte-reminder) lembra de medir o porte quando ele ainda não foi classificado.
- O [bigtech-session-init](Hook-bigtech-session-init) também roda no início da sessão, para carregar os manuais e avisar das dependências que faltam.
- O [bigtech-reinforce](Hook-bigtech-reinforce) faz o reforço do modo a cada mensagem.

---

Veja também a [Skill: /bigtech:tab_pendencias](Skill-tab_pendencias) e o [Uso](Uso) no dia a dia. Voltar para a [Home](Home).
