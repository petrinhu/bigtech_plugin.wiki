# Hook: bigtech-session-init

Esta página explica o hook `bigtech_session_init.py` de forma didática. Se algum termo for novo, consulte o [Glossário](Glossario).

## O que é um hook

Um **hook** (gancho automático) é um pequeno programa que dispara sozinho em um momento específico, sem você pedir. O **bigtech** traz 11 hooks; este é um deles.

## O que o bigtech-session-init faz

O `bigtech-session-init` **prepara a sessão** logo quando você abre o Claude Code. Ele faz três coisas, todas sem atrapalhar o seu trabalho:

1. **Carrega o caminho dos manuais** (docs-bootstrap). Ele descobre onde estão os manuais de governança do plugin (a pasta `docs/house/`) e os princípios (a pasta `docs/principles/`), e injeta esses caminhos no contexto, junto com a regra de "leia o manual antes de decidir". Assim o assistente sabe onde encontrar as regras. Ele lembra também que as suas instruções (o seu CLAUDE.md e as regras que ele cita) valem mais que os manuais do plugin, quando os dois divergem.
2. **Avisa sobre um possível conflito.** Ele verifica se o plugin `caveman` está ativo. Se estiver, avisa que ele pode interferir no reforço de modo do bigtech. Manter ou desativar o `caveman` é decisão sua.
3. **Avisa das dependências recomendadas que faltam.** Ele confere se o `playwright`, o `superpowers` e o `frontend-design` estão ativos. Se faltar algum, ele acrescenta ao contexto da sessão um aviso, que nomeia só os que faltam. Desde a versão 2.3.11, o aviso é mais brando: diz que essas dependências são recomendadas, não obrigatórias, que o bigtech funciona sem elas, com menos recursos, e que o pacote `bigtech-completo` traz todas. Por exemplo (o texto original é em inglês):

   > Falta playwright. As dependências recomendadas não são obrigatórias: o bigtech funciona sem elas, mas com menos recursos. Para ter todas, instale o pacote bigtech-completo.

   Quando nada falta, ele não diz nada sobre dependências. O aviso se repete em toda sessão enquanto faltar alguma.

O nome significa "inicialização de sessão do bigtech".

## Onde ele procura as dependências

O hook lê a lista de plugins ativos em todos os lugares que a sua sessão lê:

- as configurações do seu usuário (`settings.json` e `settings.local.json` da sua pasta de configuração do Claude Code, ou da pasta indicada em `CLAUDE_CONFIG_DIR`);
- as configurações do projeto aberto (`.claude/settings.json` e `.claude/settings.local.json`).

O `frontend-design` conta como presente tanto pelo plugin `frontend-design` quanto pelo pacote `example-skills`, que também o traz. Se algum desses arquivos existir mas não puder ser lido, o hook diz que não conseguiu conferir, em vez de afirmar que falta algo.

## Quando ele dispara

Ele dispara no evento **SessionStart**, ou seja, no **início de cada sessão** do Claude Code. Por isso, depois de instalar o plugin, é preciso reiniciar a sessão para que ele rode (veja a [Instalação](Instalacao)).

## Por que ele existe

O plugin tem manuais de governança (regras de quem decide o que, padrões de código, testes e deploy). Para o assistente segui-los, ele precisa saber onde eles estão **antes** de começar a trabalhar. Esse hook resolve isso de forma automática, no início da sessão. Sem ele, os manuais não entrariam em contexto e o plugin não operaria no modo correto. E, como o plugin funciona com menos recursos sem as dependências recomendadas, ele também é quem avisa você disso a cada sessão.

## O que é o docs-bootstrap

"docs-bootstrap" é o nome da parte que carrega os manuais. "Bootstrap" significa "preparação inicial automática" (veja o [Glossário](Glossario)). Em palavras simples: assim que a sessão começa, o hook diz ao assistente "os manuais estão nesta pasta; leia o manual certo antes de tomar qualquer decisão de governança, código, teste, deploy ou auditoria".

Ele também lembra de uma regra importante: quando o assistente principal aciona um especialista (um subagente), precisa passar o caminho dos manuais junto, porque o subagente não herda esse contexto sozinho.

## Como ele descobre o caminho

O hook usa uma informação que o Claude Code fornece (a localização do plugin instalado) para montar o caminho até a pasta `docs/house/`. Esse caminho é resolvido na hora, no computador de quem usa o plugin. Nenhum caminho fixo fica escrito no código, então funciona em qualquer máquina.

## Ele nunca trava o seu trabalho

Este hook foi feito para **nunca interromper** a sessão. Ele sempre termina sem erro. Se algo der errado, ele simplesmente segue, sem bloquear. Esse comportamento seguro se chama *silent-fail* (falha em silêncio): na dúvida, ele não atrapalha. Ele também não usa a rede: só lê arquivos da sua máquina.

## Relação com os outros hooks

- O [bigtech-porte-reminder](Hook-bigtech-porte-reminder) também roda no início da sessão, mas com outro propósito: lembrar de medir o tamanho do projeto.
- O [tab-pendencias-reminder](Hook-tab-pendencias-reminder) também roda no início da sessão, para cuidar da tabela de tarefas.
- O [bigtech-reinforce](Hook-bigtech-reinforce) age a cada mensagem que você envia, para manter o plugin no modo certo.

---

Veja também a [Instalação](Instalacao) e o [Glossário](Glossario). Voltar para a [Home](Home).
