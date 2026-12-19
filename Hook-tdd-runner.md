# Hook: tdd-runner

Esta página explica o hook `tdd_runner.py` de forma didática. Se algum termo for novo, consulte o [Glossário](Glossario).

## O que é um hook

Um **hook** (gancho automático) é um pequeno programa que dispara sozinho em um momento específico, sem você pedir. Ele aplica regras de qualidade automaticamente. O **bigtech** traz 11 hooks; este é um deles.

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

Desde a versão 2.3.13, duas execuções ao mesmo tempo no mesmo projeto (por exemplo, com duas sessões abertas nele) não dividem mais um arquivo temporário ao gravar o resultado, então o resultado gravado sai sempre inteiro: o da execução que terminou por último. No Windows, duas mudanças nas aprovações ao mesmo tempo (como aprovar e revogar) passam a esperar uma pela outra, como já acontecia no Linux e no macOS, e uma revogação não volta mais atrás; se a outra mudança não termina em 10 segundos, a nova dá erro e não grava nada. Também no Windows, quando outro programa está com o arquivo do resultado ou o das aprovações aberto naquele instante, a gravação tenta de novo algumas vezes, por pouco tempo, em vez de falhar logo.

## Opt-in: ele só atua se você quiser

Assim como o guard, este hook é **opt-in** (adesão voluntária). Ele só roda em projetos que têm o arquivo `.claude/tdd-guard.json` na raiz, que diz qual é o comando de teste. Sem esse arquivo, o runner fica inerte e nenhum projeto é afetado.

Desde a versão 2.3.11, as skills [/bigtech:proj_software](Skill-proj_software) e [/bigtech:proj_jogo](Skill-proj_jogo) criam esse arquivo quando o projeto já tem código de produto, sem sobrescrever um arquivo que já existe (veja a página do [tdd-guard](Hook-tdd-guard)). Mesmo assim, o runner só roda o comando depois da sua aprovação (veja o [passo 4](#como-ele-funciona-em-palavras-simples)).

## Atenção: ele roda o comando que o projeto declara

O comando de teste vem do arquivo `.claude/tdd-guard.json` do próprio projeto, e o runner o executa como um comando de shell. Isso tem a mesma confiança de rodar `make test` ou `npm test` no repositório. O runner só roda esse comando depois que você aprova a configuração do projeto, uma vez (veja o [passo 4](#como-ele-funciona-em-palavras-simples)). Por isso:

- ao abrir um projeto de terceiros que você não conhece, confira qual comando está configurado antes de aprovar;
- prefira apontar o comando de teste para um executor isolado (um container ou uma sandbox) com limite de processos, e rode direto na sua máquina só onde as suas regras permitirem.

O [SECURITY.md](https://github.com/petrinhu/bigtech_plugin/blob/main/SECURITY.md) do repositório traz o modelo de confiança completo.

## Ele nunca trava o seu trabalho

O runner foi feito para **nunca interromper** o fluxo do Claude Code. Ele sempre termina sem erro, mesmo quando os testes falham (afinal, teste falhando é justamente o que o TDD espera no início). Se o comando de teste não puder rodar (por exemplo, o programa de teste não está instalado, ou demorou demais), ele anota "não rodou", avisa e segue, sem bloquear. Esse comportamento seguro se chama *fail-open* (veja o [Glossário](Glossario)).

Os avisos do runner (testes que não rodaram, configuração inválida ou erro interno) saem em dois canais: você vê o texto em português na tela, e o assistente recebe o mesmo sentido. Desde a versão 2.3.10, a cópia do assistente vem em inglês, e o detalhe técnico que o plugin escreve entre parênteses, como `timeout` quando o teste demorou demais, sai em inglês nos dois canais; uma mensagem de erro do sistema operacional sai no idioma do sistema.

## Presets prontos por tecnologia

Para facilitar, o TDD vem com **presets** (configurações prontas), de modo que você não precisa escrever o comando de teste na mão. São 9 presets: Python (pytest), PHP (PHPUnit), Node (Vitest, Jest e `npm test`), Go, Rust (Cargo), C++ (CTest) e .NET; os de Rust e de `npm test` chegaram na versão 2.3.12. Você escolhe o preset no arquivo de configuração e o comando certo já vem definido. Se quiser, pode sobrescrever com um comando próprio.

**C e C++:** o preset de CTest só roda os testes, sem compilar; sem uma compilação antes, os testes passariam sempre e o guard bloquearia todo código novo. Por isso, desde a versão 2.3.11, o comando de teste que as skills escrevem para C e C++ compila o projeto antes de rodar os testes. A compilação passa pela fila `pesado` de trabalho pesado, que vem da sua própria configuração do Claude Code, não do plugin (veja [Trabalho pesado, um de cada vez](Skill-proj_software#trabalho-pesado-um-de-cada-vez)), e acontece só numa pasta privada do seu usuário. Antes de compilar, o comando confere que as pastas dele são pastas de verdade (não links simbólicos), são suas e não podem ser alteradas por outros usuários; assim, outro usuário do mesmo computador não consegue plantar ali um arquivo de build que rode código em seu nome. Sem a fila, com a fila ocupada, quando a compilação passa do tempo máximo da fila ou quando a conferência de uma pasta falha, o comando não compila nem roda teste e sai com o código 126: o runner anota que os testes não rodaram, e o guard libera a edição com aviso (*fail-open*).

**Rust:** o preset de Rust (`rust-cargo`) roda o `cargo test` pela mesma fila `pesado` do C e do C++. Sem a fila ou com a fila ocupada, o comando não roda teste; quando os testes passam do tempo máximo da fila, ele os interrompe. Nos dois casos, sai com o código 126: o runner anota que os testes não rodaram, e o guard libera a edição com aviso (*fail-open*). Só contam como teste os arquivos sob `tests/` e os que terminam em `_test.rs`. Um módulo de teste escrito dentro de um arquivo de `src/` (o módulo `#[cfg(test)]`) conta como código de produção: isso pode fazer o guard bloquear uma edição que devia liberar, mas nunca o faz liberar uma edição que devia bloquear. Para o guard reconhecer o seu teste, escreva-o em `tests/` ou num arquivo `*_test.rs`.

**Node com `npm test`:** o preset `node-npm` vale para um projeto Node que não usa Vitest nem Jest e que declara no `package.json` um script `test` de verdade. O script provisório que o `npm init` grava, que só avisa que não há teste, não conta. Vitest e Jest continuam com prioridade.

### Como as skills escolhem o preset

Desde a versão 2.3.12, o `tdd_init`, o programa que a [/bigtech:proj_software](Skill-proj_software) e a [/bigtech:proj_jogo](Skill-proj_jogo) usam para criar o arquivo de configuração, escolhe o preset pelas marcas que acha na raiz do projeto, com estas regras:

- **Uma stack por raiz.** A stack é a linguagem do projeto junto com a sua ferramenta de teste. Se a raiz tem marcas de mais de uma stack com preset (por exemplo, um `Cargo.toml` e um `package.json` com script de teste de verdade, ou um `pyproject.toml` com pytest e um `go.mod`), ele não escolhe pela ordem, porque o executor de testes errado daria um verde falso: não cria o arquivo e diz quais stacks achou. A skill então pergunta qual stack roda os testes, ou se você escreve o comando de teste à mão (a opção recomendada), ou se o projeto fica sem o guard.
- **Marca sem executor de testes não conta.** Um `package.json` só com o script provisório do `npm init`, ou um `composer.json` sem PHPUnit, não faz do projeto uma stack com preset. Um `Cargo.toml` com um `package.json` assim fica com o preset de Rust.
- **Arquivo Python só de ferramentas cede.** Um `pyproject.toml`, `setup.py` ou `requirements*.txt` só conta como stack Python de teste quando cita o `pytest` ou quando o repositório tem testes Python (arquivos `test_*.py` ou `*_test.py`, ou arquivos `.py` sob `tests/`); um `pytest.ini` conta sozinho. Quando há outra stack com preset, como CMake, Jest, Go ou Cargo, um arquivo que só lista ferramentas ou bibliotecas (como ruff, maturin, black ou requests) cede a ela. Sem nenhuma outra stack, o arquivo Python basta para o preset de Python, como na 2.3.11, para que um projeto novo ligue o guard antes do primeiro teste.
- **C e C++ exigem teste registrado no CTest.** Um projeto CMake só recebe o preset de C++ quando algum `CMakeLists.txt` ou arquivo `*.cmake` dele registra testes no CTest: `enable_testing()`, `add_test()`, `include(CTest)`, `gtest_discover_tests()`, `catch_discover_tests()`, `doctest_discover_tests()`, `qt_add_test()` ou `ecm_add_tests()` (estes dois últimos chamam o `add_test()` por dentro). A busca deixa de fora as pastas de build, as ocultas e as de terceiros, e ignora comentários e textos entre aspas. Sem nenhum registro, ele não cria o arquivo e mostra uma mensagem que pede para acrescentar `enable_testing()` e `add_test()` (ou o comando de descoberta de testes do seu framework) e rodar o `tdd_init` de novo, porque um `ctest` sem teste passa sempre, e o guard não guardaria nada. Na 2.3.11, um projeto assim recebia o preset.

## Funciona em par com o tdd-guard

O `tdd-runner` roda os testes e anota o resultado; o [tdd-guard](Hook-tdd-guard) lê esse resultado e decide se libera o próximo código. Os dois são um par: um executa e anota, o outro lê e julga.

> Detalhe técnico: os dois hooks de TDD compartilham um arquivo auxiliar interno chamado `tdd_common.py`, que guarda a lógica comum (presets de tecnologia, classificação de arquivos, leitura e escrita do estado). Você não precisa mexer nele.

---

Veja também o [tdd-guard](Hook-tdd-guard) e o agente de qualidade [qa-engineer](Agente-qa-engineer). Voltar para a [Home](Home).
