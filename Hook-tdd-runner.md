# Hook: tdd-runner

Esta página explica o hook `tdd_runner.py` de forma didática. Se algum termo for novo, consulte o [Glossário](Glossario).

## O que é um hook

Um **hook** (gancho automático) é um pequeno programa que dispara sozinho em um momento específico, sem você pedir. Ele aplica regras de qualidade automaticamente. O **bigtech** traz 9 hooks; este é um deles.

## O que o tdd-runner faz

O `tdd-runner` roda **a suíte de testes** (o conjunto de todos os testes do projeto) automaticamente, logo depois que um arquivo de código ou de teste é salvo. Em seguida, ele grava o resultado (passou ou falhou) num arquivo de estado.

O nome significa "executor de TDD". Ele é a peça que mantém sempre atualizada a resposta para a pergunta "os testes estão passando agora?".

## Quando ele dispara

Ele dispara no evento **PostToolUse**, ou seja, **logo depois** de o assistente salvar ou editar um arquivo com as ferramentas Write e Edit. Por isso o nome "post" (depois), em contraste com o [tdd-guard](Hook-tdd-guard), que age "pre" (antes).

## Por que ele existe

Para que a disciplina de TDD funcione de forma automática, alguém precisa rodar os testes a cada mudança e anotar o resultado. É isso que o `tdd-runner` faz. O resultado que ele grava é lido pelo [tdd-guard](Hook-tdd-guard), que então decide se o próximo código de produção pode ser escrito. Sem o runner, o guard não teria em que se basear.

## Como ele funciona (em palavras simples)

Depois de um arquivo ser salvo, o runner faz o seguinte:

1. Descobre a raiz do projeto (a pasta principal).
2. Confere se o arquivo editado está **dentro da pasta da sessão atual**. Editar um arquivo de um projeto vizinho não dispara o comando de teste da sua sessão.
3. Olha o tipo do arquivo. Se não for de produção nem de teste, não faz nada (nada relevante mudou).
4. Antes de rodar qualquer comando, confere se você **aprovou a configuração de TDD** deste projeto. Sem a sua aprovação, ele não roda nada, porque o comando de teste vem de um arquivo do próprio projeto. Você aprova uma vez por projeto.
   - **O aviso:** na primeira edição num projeto ainda não aprovado, a sua tela mostra, uma vez por sessão, que os testes não rodaram e que o guard está inativo. O aviso traz a raiz do projeto, o comando que a configuração executa e a linha para aprovar.
   - **Como aprovar:** copie a linha do aviso, que já traz os caminhos completos, inclusive o do Python que roda o hook, e rode essa linha num terminal interativo. Ela tem esta forma:
     ```bash
     <python-do-hook> <pasta-do-plugin>/hooks/tdd_trust.py approve <raiz-do-projeto>
     ```
     O `approve` mostra a raiz, os comandos de teste e o tempo máximo, e só grava a aprovação depois que você digita a raiz exatamente como ela aparece.
   - **O que pede uma aprovação nova:** uma mudança em qualquer campo da configuração, ou no comando que ela manda rodar; o comando do preset de Python, por exemplo, muda junto com o Python que roda o hook. Até você aprovar de novo, o runner não roda nada e o aviso volta.
   - **A aprovação é consentimento, não controle de acesso:** ela impede que um projeto clonado rode um comando sozinho, mas não impede o próprio assistente, que, com a ferramenta Bash, consegue aprovar e já poderia rodar qualquer comando. Quem limita o assistente são as permissões do Claude Code. A aprovação cobre a configuração, não os arquivos que o comando roda, como o `conftest.py` ou o `Makefile`.
   - **Tempo máximo:** 120 segundos por padrão, ou o valor de `timeout_sec` na configuração, com teto de 170 segundos. Um valor acima de 170, ou `null`, roda com 170 segundos e gera um aviso; zero ou um valor negativo deixa a configuração inválida.
5. Roda o comando de teste do projeto. Se houver um comando rápido configurado (um subconjunto dos testes), ele usa esse, para ser mais ágil.
6. Grava o resultado num arquivo de estado: se passou ou falhou, quantos testes passaram, e as últimas linhas da saída.

O resultado fica guardado em uma pasta de estado dentro da sua própria configuração do Claude Code, separada por projeto.

## Opt-in: ele só atua se você quiser

Assim como o guard, este hook é **opt-in** (adesão voluntária). Ele só roda em projetos que têm o arquivo `.claude/tdd-guard.json` na raiz, que diz qual é o comando de teste. Sem esse arquivo, o runner fica inerte e nenhum projeto é afetado.

## Atenção: ele roda o comando que o projeto declara

O comando de teste vem do arquivo `.claude/tdd-guard.json` do próprio projeto, e o runner o executa como um comando de shell. Isso tem a mesma confiança de rodar `make test` ou `npm test` no repositório. O runner só roda esse comando depois que você aprova a configuração do projeto, uma vez (veja o [passo 4](#como-ele-funciona-em-palavras-simples)). Por isso:

- ao abrir um projeto de terceiros que você não conhece, confira qual comando está configurado antes de aprovar;
- prefira apontar o comando de teste para um executor isolado (um container ou uma sandbox) com limite de processos, e rode direto na sua máquina só onde as suas regras permitirem.

O [SECURITY.md](https://github.com/petrinhu/bigtech_plugin/blob/main/SECURITY.md) do repositório traz o modelo de confiança completo.

## Ele nunca trava o seu trabalho

O runner foi feito para **nunca interromper** o fluxo do Claude Code. Ele sempre termina sem erro, mesmo quando os testes falham (afinal, teste falhando é justamente o que o TDD espera no início). Se o comando de teste não puder rodar (por exemplo, o programa de teste não está instalado, ou demorou demais), ele anota "não rodou", avisa e segue, sem bloquear. Esse comportamento seguro se chama *fail-open* (veja o [Glossário](Glossario)).

Os avisos do runner (testes que não rodaram, configuração inválida ou erro interno) saem em dois canais: você vê o texto em português na tela, e o assistente recebe o mesmo sentido. Desde a versão 2.3.10, a cópia do assistente vem em inglês, e o detalhe técnico que o plugin escreve entre parênteses, como `timeout` quando o teste demorou demais, sai em inglês nos dois canais; uma mensagem de erro do sistema operacional sai no idioma do sistema.

## Presets prontos por tecnologia

Para facilitar, o TDD vem com **presets** (configurações prontas), de modo que você não precisa escrever o comando de teste na mão. Há presets para Python (pytest), PHP (PHPUnit), Node (Vitest e Jest), Go, C++ (CTest) e .NET. Você escolhe o preset no arquivo de configuração e o comando certo já vem definido. Se quiser, pode sobrescrever com um comando próprio.

## Funciona em par com o tdd-guard

O `tdd-runner` roda os testes e anota o resultado; o [tdd-guard](Hook-tdd-guard) lê esse resultado e decide se libera o próximo código. Os dois são um par: um executa e anota, o outro lê e julga.

> Detalhe técnico: os dois hooks de TDD compartilham um arquivo auxiliar interno chamado `tdd_common.py`, que guarda a lógica comum (presets de tecnologia, classificação de arquivos, leitura e escrita do estado). Você não precisa mexer nele.

---

Veja também o [tdd-guard](Hook-tdd-guard) e o agente de qualidade [qa-engineer](Agente-qa-engineer). Voltar para a [Home](Home).
