# Skill: /bigtech:eficacia

Esta página explica a skill `/bigtech:eficacia` de forma didática. Se algum termo for novo, consulte o [Glossário](Glossario).

## O que a /bigtech:eficacia faz

A `/bigtech:eficacia` serve para quem deixa várias sessões do Claude Code trabalhando ao mesmo tempo, inclusive quando sai de perto do computador. A meta é o máximo de trabalho útil pelo menor gasto. Ela ataca dois desperdícios:

- a sessão que passa horas parada numa pergunta enquanto você dorme;
- a sessão de gerência que gasta o uso da sua conta só para concluir que nada mudou.

Ela tem duas partes:

1. **Um vigia sem inteligência artificial.** É um pequeno programa que o próprio sistema roda a cada 5 minutos, por meio de um timer (um despertador do systemd, que dispara um programa no horário marcado). Ele confere o estado de cada sessão e avisa você só quando algo sai do normal. Como não usa modelo de IA, ele não gasta o uso da sua conta.
2. **Um roteiro para as sessões.** A sessão pergunta tudo o que precisa antes de você sair, anota as dúvidas numa fila em vez de ficar parada e só fala com você quando algo muda.

**O timer e a bandeira automática só rodam em Linux com systemd.**

## Quando usar

- "Abra uma sessão de gerência."
- "Vou dormir."
- "A sessão parou esperando resposta."
- "Autogerencie este projeto."
- "Enfileire as perguntas e siga."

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

- **Disponibilidade:** a fração do tempo em que a sessão estava trabalhando, e não parada. O vigia mede.
- **Produtividade:** as entregas aceitas divididas pelo gasto. O gasto vem do percentual de uso da sua conta, que só você vê; por isso a skill pergunta esse número a você.

Um **token** é um pedaço de texto que o modelo lê ou escreve. É a unidade em que o uso da conta é contado.

## O que o vigia percebe

A cada passada, o vigia põe cada sessão num destes estados:

- **Ocupada:** trabalhando normalmente.
- **Esperando:** parada à espera de uma resposta sua. Depois de 10 minutos, vira um desvio.
- **Travada:** a conversa da sessão não muda há mais de 15 minutos.
- **Morta:** uma sessão que você disse que deveria estar rodando e não está.
- **Parada ordenada:** uma pausa que você mandou. Nunca conta como problema.

Quando um problema aparece (um "desvio"), o vigia manda um aviso ao seu celular pelo KDE Connect (um aplicativo que liga o celular ao computador pela rede de casa) ou, sem celular pareado, uma notificação na área de trabalho. Enquanto o mesmo desvio continua, ele não é avisado de novo.

Os limites de 10 e 15 minutos e a lista de sessões que devem estar rodando ficam num arquivo opcional de configuração, `~/.config/bigtech/eficacia.json`.

## "Vou dormir": a trava "líder dormindo"

Quando você sai, a sessão não deve passar horas parada numa pergunta. Para isso existe a bandeira "líder dormindo": um arquivo-sinal que, enquanto existe, diz às sessões que você não está.

- Diga "vou dormir" à sessão de gerência. Ela confere as sessões antes (o pré-voo) e liga a bandeira.
- A bandeira também liga sozinha quando a tela fica bloqueada por mais de 30 minutos. Depois que você desbloqueia a tela, essa bandeira automática se apaga sozinha na passada seguinte do vigia. A bandeira que você ligou só se apaga quando você mandar.

### Os três hooks da trava

Enquanto a bandeira existir, três hooks (ganchos automáticos) do plugin mudam de comportamento em **todas as sessões** do seu usuário:

- **Antes de uma pergunta:** a pergunta é negada e vai para uma fila, com as opções. A sessão leva a dúvida técnica a um líder C-level do assunto ou, se a decisão for só sua, troca de trabalho.
- **Num pedido de permissão:** o pedido é negado e anotado na mesma fila, e a sessão troca de trabalho.
- **No fim do turno:** quando a sessão tenta parar, o hook a manda seguir. Primeiro, ela pega um item do `TODO.md` que não dependa da sua resposta. Se não houver e a escolha for reversível (dá para desfazer), ela segue a opção recomendada num ramo separado, sem juntar ao principal, para você aprovar ou descartar depois. Se nada sobrar, ela para. O hook faz isso uma vez só: se a sessão tentar parar de novo, ele deixa, para não prendê-la num laço.

Sem a bandeira, os três ficam em silêncio e tudo funciona como sempre.

## Quem decide o quê: as 3 classes

| Classe | Quem decide | Exemplos |
|---|---|---|
| 1 | a própria sessão | escolha técnica reversível, dentro da tarefa; desempate barato |
| 2 | o líder C-level do assunto, com você dormindo; você, acordado | dúvida técnica ou de produto, reversível, fora da tarefa |
| 3 | só você | commit barrado pelo sistema de permissão, permissão, regra, gasto, ação irreversível, uso da placa de vídeo, merge, tag e deploy |

As decisões da classe 3 nunca são tomadas no seu lugar: vão para a fila, com uma recomendação, e esperam você. O C-level custa caro, então só entra na dúvida técnica de verdade.

## Ao voltar

Diga à sessão de gerência que voltou. Ela apaga a bandeira e entrega um resumo único, agrupado por sessão: as perguntas e as permissões barradas, as decisões que os líderes C-level tomaram e os desvios da noite, cada pendência com a sua recomendação. Depois, esses arquivos vão para uma pasta de arquivo, com a data e a hora; nada é apagado.

Se a bandeira era a automática, o próprio vigia faz esse arquivamento quando você desbloqueia a tela, e o conteúdo fica guardado na mesma pasta de arquivo.

## Segurança e o que fica na máquina

- O vigia não usa modelo de IA nem internet. Ele lê os arquivos de sessão do Claude Code e a hora em que cada conversa mudou pela última vez. No `--status`, ele lê as conversas das últimas 24 horas só para contar tokens e o histórico do `git` só para contar commits.
- O estado fica numa pasta do seu usuário, `~/.local/state/bigtech-eficacia/`, que só o seu usuário pode abrir. A fila guarda o texto das perguntas e o comando inteiro dos pedidos de permissão barrados: trate-a como privada.
- Só o aviso ao celular sai da máquina: ele leva o nome da sessão e vai ao celular que você pareou pelo KDE Connect.
- Antes de gravar ou mostrar qualquer texto, a skill tira dele os caracteres de controle, para um texto malicioso não bagunçar o seu terminal.
- O timer só é instalado com o seu sim e continua instalado mesmo se você desinstalar o plugin. Antes de desinstalar, peça à skill para removê-lo (o comando é `vigia.sh remover`).

O [SECURITY.md](https://github.com/petrinhu/bigtech_plugin/blob/main/SECURITY.md) e o [PRIVACY.md](https://github.com/petrinhu/bigtech_plugin/blob/main/PRIVACY.md) trazem o detalhe.

## Relação com o /bigtech:olhe_agentes

O [/bigtech:olhe_agentes](Skill-olhe_agentes) é um monitor que vive dentro da sessão e gasta o uso da conta a cada passada. Com o timer da eficácia ligado, ele não arma o próprio ciclo de 5 minutos e sugere `/bigtech:eficacia --gerente`, para não haver dois ciclos ao mesmo tempo.

---

Veja também as outras ferramentas operacionais: [/bigtech:watchcode](Skill-watchcode), [/bigtech:manter_ligado](Skill-manter_ligado) e [/bigtech:olhe_agentes](Skill-olhe_agentes). Voltar para a [Home](Home).
