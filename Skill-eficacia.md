# Skill: /bigtech:eficacia

Esta página explica a skill `/bigtech:eficacia` de forma didática. Se algum termo for novo, consulte o [Glossário](Glossario).

## O que a /bigtech:eficacia faz

A `/bigtech:eficacia` serve para quem deixa várias sessões do Claude Code trabalhando ao mesmo tempo, inclusive quando sai de perto do computador. A meta é o máximo de trabalho útil pelo menor gasto. Ela ataca dois desperdícios:

- a sessão que passa horas parada numa pergunta enquanto você dorme;
- a sessão de gerência que gasta o uso da sua conta só para concluir que nada mudou.

Ela tem duas partes:

1. **Um vigia sem inteligência artificial.** É um pequeno programa que o próprio sistema roda a cada 5 minutos, por meio de um timer (um despertador do systemd, que dispara um programa no horário marcado). Ele confere o estado de cada sessão e avisa você só quando algo sai do normal. Como não usa modelo de IA, ele não gasta o uso da sua conta.
2. **Um roteiro para as sessões.** A sessão pergunta tudo o que precisa antes de você sair, anota as dúvidas numa fila em vez de ficar parada e só fala com você quando algo muda.

**O timer só roda em Linux com systemd.**

## Quando usar

- "Abra uma sessão de gerência."
- "A sessão parou esperando resposta."
- "Autogerencie este projeto."

## Como invocar

Dentro do Claude Code:

```
/bigtech:eficacia --gerente
/bigtech:eficacia --projeto
/bigtech:eficacia --status
```

- `--gerente`: transforma a sessão atual numa sessão só de gerência. Ela confere se o timer está ligado e só o instala com o seu sim. Depois, pergunta de uma vez quais sessões devem estar rodando e quanto da sua conta já foi usado. A partir daí, só age quando o vigia aponta um desvio.
- `--projeto`: a sessão de projeto cuida de si mesma. Antes de você sair, ela junta numa pergunta só as decisões que prevê precisar e marca os próximos itens do `TODO.md`, para ter trabalho quando você não estiver.
- `--status` (o padrão): mostra, por sessão e no total das últimas 24 horas, a disponibilidade, os minutos em espera, os tokens gastos e as entregas (commits).

A forma antiga, sem `--` (por exemplo, `/bigtech:eficacia gerente`), continua aceita.

## A conta da eficácia

**Eficácia = Disponibilidade × Produtividade**

- **Disponibilidade:** a fração das passadas do vigia em que a sessão estava ocupada, executando um comando ou ociosa há pouco tempo. As passadas em parada ordenada ou em estado desconhecido ficam fora da conta, e a sessão ociosa além do limite conta como não disponível. O vigia mede.
- **Produtividade:** as entregas aceitas divididas pelo gasto. O gasto vem do percentual de uso da sua conta, que só você vê; por isso a skill pergunta esse número a você.

Um **token** é um pedaço de texto que o modelo lê ou escreve. É a unidade em que o uso da conta é contado.

## O que o vigia percebe

A cada passada, o vigia põe cada sessão num destes estados:

- **Ocupada:** trabalhando normalmente.
- **Executando:** a sessão está rodando um comando. O Claude Code marca a sessão com o status `shell`, que o vigia lê como um comando em execução. Enquanto o comando roda, é normal a conversa não mudar, então o vigia não alarma; se ela ficar parada por mais de 60 minutos, a sessão vira Travada.
- **Esperando:** parada à espera de uma resposta sua. Depois de mais de 10 minutos, vira um desvio.
- **Ociosa:** parada, sem trabalho em andamento. Depois de mais de 10 minutos assim, vira um desvio.
- **Desconhecida:** o Claude Code diz que a sessão está ocupada, mas ela não tem o arquivo da conversa, e o status dela não muda há mais de 15 minutos (ou não tem data). Um turno longo sem o arquivo da conversa não se distingue de um travamento, então o vigia não alarma. Se o status mudou nos últimos 15 minutos, a sessão conta como Ocupada.
- **Travada:** a conversa da sessão não muda há mais de 15 minutos (ou há mais de 60, se a sessão está executando um comando).
- **Morta:** uma sessão que você disse que deveria estar rodando e não está.
- **Parada ordenada:** uma pausa que você mandou. Nunca conta como problema.

Como o vigia mede o tempo: a hora do status é a última mudança de status que o Claude Code grava no arquivo da sessão (o campo `statusUpdatedAt`) ou, se ela faltar, a última vez em que o arquivo da sessão mudou. Esperando e Ociosa contam desde a hora do status. Travada conta desde a última vez em que a conversa mudou; numa sessão executando um comando sem o arquivo da conversa, conta desde a hora do status. Em Esperando, Ociosa e Executando, quando não há nenhuma data em que confiar, o vigia conta desde a primeira vez em que viu a sessão naquele status, e a contagem recomeça quando o status, ou a hora em que ele foi gravado, muda. Se ele não consegue usar o próprio registro dessa primeira vez (o arquivo de registro é um link simbólico, ou a gravação falhou), ele avisa o desvio `ESTADO` em vez de ficar calado.

O vigia também confere o relógio. Se uma das datas que ele lê está mais de 60 segundos no futuro (sinal de relógio desajustado), ele descarta essa data, usa a outra fonte que houver e avisa o desvio `RELOGIO`. Esse desvio não é avisado para uma sessão em parada ordenada.

Quando um problema aparece (um "desvio"), o vigia manda um aviso ao seu celular pelo KDE Connect (um aplicativo que liga o celular ao computador pela rede de casa) ou, sem celular pareado, uma notificação na área de trabalho. Enquanto o mesmo desvio continua, ele não é avisado de novo.

Os limites e a lista de sessões que devem estar rodando (o campo `esperadas`) ficam num arquivo opcional de configuração, `~/.config/bigtech/eficacia.json`. Cada limite que o arquivo não define fica no valor padrão: 10 minutos de espera (`limiar_espera_min`), 15 minutos de sessão travada (`limiar_travada_min`), 10 minutos de ociosidade (`limiar_ociosa_min`) e 60 minutos de comando parado (`limiar_shell_min`). A folga de 60 segundos do relógio é fixa.

## A trava "líder dormindo"

Quando você sai, a sessão não deve passar horas parada numa pergunta. Antes de você sair, a sessão de gerência confere as sessões (o pré-voo). Desde a versão 2.4.0, o sono vem do autopilot: digite `/bigtech:autopilot --sleep` numa sessão do projeto, e o projeto dorme por 10 horas; o `/bigtech:autopilot --wake` o acorda e entrega a fila. Esta skill não liga nem desliga o sono. Os detalhes estão em [Comandos e parâmetros](Comandos).

### Os três hooks da trava

Enquanto o projeto dormir, três hooks (ganchos automáticos) do plugin mudam de comportamento **só nas sessões desse projeto**:

- **Antes de uma pergunta:** a pergunta é negada e vai para uma fila, com as opções. A sessão leva a dúvida técnica a um líder C-level do assunto ou, se a decisão for só sua, troca de trabalho.
- **Num pedido de permissão:** o pedido é negado, um resumo dele é anotado na mesma fila e a sessão troca de trabalho.
- **No fim do turno:** quando a sessão tenta parar, o hook a manda seguir. Primeiro, ela pega um item do `TODO.md` que não dependa da sua resposta. Se não houver e a escolha for reversível (dá para desfazer), ela segue a opção recomendada num ramo separado, sem juntar ao principal, para você aprovar ou descartar depois. Se nada sobrar, ela para. O hook faz isso uma vez só: se a sessão tentar parar de novo, ele deixa, para não prendê-la num laço.

Fora do sono, os três ficam em silêncio e tudo funciona como sempre.

## Quem decide o quê: as 3 classes

| Classe | Quem decide | Exemplos |
|---|---|---|
| 1 | a própria sessão | escolha técnica reversível, dentro da tarefa; desempate barato |
| 2 | o líder C-level do assunto, com você dormindo; você, acordado | dúvida técnica ou de produto, reversível, fora da tarefa |
| 3 | só você | commit barrado pelo sistema de permissão, permissão, regra, gasto, ação irreversível, uso da placa de vídeo, merge, tag e deploy |

As decisões da classe 3 nunca são tomadas no seu lugar: vão para a fila, com uma recomendação, e esperam você. O C-level custa caro, então só entra na dúvida técnica de verdade.

## Ao voltar

Diga à sessão de gerência que voltou. Ela entrega um resumo único, agrupado por sessão: as perguntas e as permissões barradas e os desvios da noite, cada pendência com a sua recomendação. Depois, esses itens vão para uma pasta de arquivo, com a data e a hora; nada é apagado.

As decisões que os líderes C-level tomam enquanto o projeto dorme não entram na fila: vão para o log de decisões do próprio projeto, o mesmo do autopilot, dentro do repositório, e é lá que o `vigia.sh registrar` grava. O log é um arquivo com nome como `decisoes*.md` na pasta `docs/` ou, se não houver, na raiz, ou o `docs/decisoes_autopilot.md` quando o projeto não tem nenhum (com dois ou mais na mesma pasta, a gravação é recusada). As decisões ficam ali, fora da pasta de arquivo, e podem entrar num commit. Quando o `/bigtech:autopilot --wake` acorda o projeto, a sessão entrega a fila e lista as entradas do log ainda marcadas `a ratificar`; o `/bigtech:autopilot --status` também as mostra. Um `decisoes_clevel.md` antigo, de antes da versão 2.4.0, ainda sai na entrega dos itens sem projeto.

## Segurança e o que fica na máquina

- O vigia não usa modelo de IA nem internet. Ele lê os arquivos de sessão do Claude Code e a hora em que cada conversa mudou pela última vez. No `--status`, ele lê as conversas das últimas 24 horas só para contar tokens e o histórico do `git` só para contar commits.
- O estado fica numa pasta do seu usuário, `~/.local/state/bigtech-eficacia/`, que só o seu usuário pode abrir. O arquivo da fila também fica restrito ao seu usuário; se ele não pode ficar assim (é um link simbólico ou a troca de permissão falha), a entrada não é gravada.
- Desde a versão 2.3.12, os dois hooks que gravam na fila (o das perguntas e o dos pedidos de permissão) entregam a gravação a um pequeno ajudante comum. Ele confere que a pasta de estado é sua e que só você pode abri-la (modo 700); abre o arquivo de trava, `.fila.lock` (o que impede duas sessões de gravarem ao mesmo tempo), e o arquivo da fila sem seguir link simbólico (um arquivo que só aponta para outro) e sem esvaziar a trava; e só grava quando os dois são arquivos comuns seus. Se uma conferência falha, nada é gravado, o arquivo para onde um link aponta fica intacto e um aviso curto vai para a saída de erro; a recusa que o hook dá à pergunta ou ao pedido não muda.
- Desde a versão 2.3.13, o vigia também usa esse ajudante quando arquiva a fila, na entrega. No arquivamento, o ajudante segura a trava enquanto a fila é lida e levada para a pasta de arquivo, até o fim, mesmo que o próprio ajudante seja encerrado no meio, então dois arquivamentos ao mesmo tempo não se misturam: a fila é arquivada uma vez só, sem perder nenhuma linha. Se uma conferência falha, nada é gravado nem movido, o arquivo para onde um link aponta fica intacto, e o vigia termina com erro e um aviso curto. Se a pasta de arquivo não pode ser criada ou um arquivo não pode ser movido, o vigia também termina com erro e não diz mais que moveu a fila.
- Também desde a versão 2.3.13, o ajudante recusa uma pasta de estado que seja um link simbólico e um FIFO (um arquivo especial que fica parado à espera de que outro programa o leia) no lugar da trava ou do arquivo da fila. O hook não fica preso esperando, nada é gravado e a recusa que ele dá à pergunta ou ao pedido não muda. O ajudante confere a pasta de estado uma vez e a usa exatamente como conferiu, então trocá-la por um link simbólico entre a conferência e a gravação não desvia mais a gravação.
- A fila guarda o texto das perguntas como ele veio. De cada pedido de permissão barrado, ela guarda só um resumo, nunca o texto dos argumentos de um comando:
  - num comando, o programa, o subcomando quando ele tem só letras minúsculas e hífens (até 20 caracteres), quantos argumentos sobram e a marca "composto" quando o comando junta vários (com `&&`, `||`, `;`, `|`, crase, `$(` ou quebra de linha). As variáveis definidas no começo (`NOME=valor`) ficam de fora; se o comando começa por `sudo`, `env`, `nohup`, `time`, `command`, `exec` ou `nice`, esse nome entra, sem as opções dele; e um nome de programa fora do padrão simples, ou com cara de chave secreta, vira `?`. Por exemplo, `git push origin main` vira `Bash: git push (+2 args)`;
  - numa ferramenta que recebe um caminho de arquivo, esse caminho, com até 200 caracteres;
  - nas outras ferramentas, só os nomes dos campos do pedido.
- O comando inteiro fica na conversa da sessão que o cabeçalho da entrada indica. Mesmo assim, trate a fila como privada: as perguntas ficam inteiras, e um caminho de arquivo, ou um nome de programa ou subcomando que seja ele mesmo um segredo, ainda pode aparecer nela.
- Só o aviso ao celular sai da máquina: ele leva o nome da sessão e vai ao celular que você pareou pelo KDE Connect.
- Antes de gravar ou mostrar qualquer texto, a skill tira dele os caracteres de controle, para um texto malicioso não bagunçar o seu terminal.
- O timer só é instalado com o seu sim e continua instalado mesmo se você desinstalar o plugin. Antes de desinstalar, peça à skill para removê-lo (o comando é `vigia.sh remover`).

O [SECURITY.md](https://github.com/petrinhu/bigtech_plugin/blob/main/SECURITY.md) e o [PRIVACY.md](https://github.com/petrinhu/bigtech_plugin/blob/main/PRIVACY.md) trazem o detalhe.

## Relação com o modo --sessao

O modo `--sessao` desta skill (`/bigtech:eficacia --sessao`) é um monitor que vive dentro da sessão e gasta o uso da conta a cada passada. Com o timer da eficácia ligado, ele não arma o próprio ciclo de 5 minutos e sugere `/bigtech:eficacia --gerente`, para não haver dois ciclos ao mesmo tempo.

---

Veja também as outras ferramentas operacionais: [/bigtech:watchcode](Skill-watchcode), [/bigtech:manter_ligado](Skill-manter_ligado). Voltar para a [Home](Home).
