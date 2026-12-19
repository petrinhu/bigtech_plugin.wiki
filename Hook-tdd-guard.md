# Hook: tdd-guard

Esta página explica o hook `tdd_guard.py` de forma didática. Se algum termo for novo, consulte o [Glossário](Glossario).

## O que é um hook

Um **hook** (gancho automático) é um pequeno programa que dispara sozinho em um momento específico, sem você pedir. Ele aplica regras de qualidade automaticamente. O **bigtech** traz 11 hooks; este é um deles.

## O que o tdd-guard faz

O `tdd-guard` é um **guarda de TDD**. Ele impede que o assistente escreva código de produção sem antes ter um **teste que falha**. Em outras palavras, ele faz cumprir a disciplina do TDD (desenvolvimento guiado por testes; veja o ciclo red, green, refactor no [Glossário](Glossario)).

A ideia: em TDD, primeiro você escreve um teste para algo que ainda não existe (ele falha, fica "vermelho"), e só depois escreve o código que faz o teste passar (fica "verde"). O `tdd-guard` garante essa ordem.

## Quando ele dispara

Ele dispara no evento **PreToolUse**, ou seja, **antes** de o assistente salvar ou editar um arquivo com as ferramentas Write e Edit. Ele intercepta a escrita antes de ela acontecer e decide se permite ou bloqueia.

## Por que ele existe

Sem disciplina, é comum escrever o código primeiro e os testes depois (ou nunca). Isso deixa passar erros e dificulta a manutenção. O `tdd-guard` torna a boa prática automática: só dá para avançar no código de produção se já existir um teste cobrindo o que vai ser feito. O resultado é código mais confiável desde o início.

## Como ele decide (em palavras simples)

Quando o assistente tenta salvar um arquivo, o guarda pensa assim, em ordem:

1. Se você desligou o controle de TDD na sessão (variável `TDD_GUARD=off`), ele libera sem verificar.
2. Se o projeto **não** tem o arquivo de configuração `.claude/tdd-guard.json`, ele libera (fica inerte). Sem esse arquivo, o hook não atua em projeto nenhum. Se o arquivo existe mas está inválido, ele avisa que o guarda não está ativo, em vez de desligar calado. Esse aviso, como todo aviso do guarda que libera a edição, sai em dois canais: você vê o texto em português na tela, e o assistente recebe o mesmo sentido. Desde a versão 2.3.10, a cópia do assistente vem em inglês, e o detalhe técnico que o plugin escreve entre parênteses, como o motivo de o arquivo ser inválido, sai em inglês nos dois canais; uma mensagem de erro do sistema operacional sai no idioma do sistema. A mensagem de bloqueio não muda: continua em português, e quem a lê é o assistente.
3. Se o arquivo é válido, mas você ainda não aprovou a configuração do projeto, ou ela mudou desde a aprovação, ele também libera (fica inerte) e avisa uma vez por sessão. O comando que a configuração executa e a linha para aprovar aparecem só na sua tela, não na cópia do assistente (veja o [passo 4 da página do tdd-runner](Hook-tdd-runner#como-ele-funciona-em-palavras-simples)).
4. Se o arquivo editado fica fora da pasta do projeto, ele não o avalia.
5. Ele olha o tipo do arquivo. Se for um arquivo de **teste**, ou um arquivo que você isentou, libera sempre: escrever teste nunca é bloqueado.
6. Se você avisou que está apenas reorganizando o código (variável `TDD_PHASE=refactor`), ele libera.
7. Para um arquivo de **produção**, ele consulta o último resultado de testes:
   - Se nunca rodou teste, **bloqueia** e pede um teste que falhe primeiro.
   - Se há um teste vermelho (falhando), **libera**: é a hora de escrever o código que faz ele passar.
   - Se está tudo verde (nenhum teste falhando), **bloqueia** e pede um novo teste que falhe.

## Quem decide relaxar o guarda é você

Quando o guarda bloqueia, a mensagem diz ao assistente para escrever primeiro um teste que falhe e, **para refatorar ou desligar o guarda, pedir a você**. O assistente não se libera sozinho: as válvulas de escape abaixo são controles seus.

## Opt-in: ele só atua se você quiser

Este hook é **opt-in** (adesão voluntária). Ele só funciona em projetos que têm o arquivo de configuração `.claude/tdd-guard.json` na raiz. Sem esse arquivo, ele fica completamente parado e nenhum projeto é afetado. Você ativa criando esse arquivo, que diz qual é o comando de teste do projeto, e aprovando a configuração uma vez, num terminal (veja o [passo 4 da página do tdd-runner](Hook-tdd-runner#como-ele-funciona-em-palavras-simples)).

Desde a versão 2.3.11, as skills [/bigtech:proj_software](Skill-proj_software) e [/bigtech:proj_jogo](Skill-proj_jogo) criam esse arquivo quando o projeto já tem código de produto, nunca numa pasta vazia. O arquivo traz o preset da linguagem detectada, um comando de teste explícito e a lista do que o guarda deixa de fora naquele tipo de projeto, e um arquivo que já existe nunca é sobrescrito. Criar o arquivo não liga o guarda: a skill não aprova a configuração por você, e sim mostra a linha exata para você rodar no seu terminal. Até você aprovar, o guarda fica inerte. Desde a versão 2.3.12, o arquivo também não é criado em mais dois casos: quando a raiz tem mais de uma stack (a linguagem com a sua ferramenta de teste) com preset, e aí a skill pergunta qual delas roda os testes; e num projeto CMake sem nenhum teste registrado no CTest. Veja [como as skills escolhem o preset](Hook-tdd-runner#como-as-skills-escolhem-o-preset).

## Válvulas de escape (controles seus)

- **Desligar na sessão atual:** no terminal, antes de abrir o Claude Code, defina `TDD_GUARD=off`. O hook fica inerte até o fim da sessão.
- **Modo refatoração:** defina `TDD_PHASE=refactor` para reorganizar código com os testes já verdes, sem precisar de um teste novo.
- **Isentar arquivos:** no arquivo de configuração, liste padrões em `exclude_globs` (por exemplo, pastas de protótipos ou scripts) que nunca serão bloqueados.
- **Desligar no projeto:** remova o arquivo `.claude/tdd-guard.json`, ou ponha `"enabled": false` dentro dele.

## Ele nunca trava o seu trabalho por engano

O guarda foi feito para errar do lado seguro. Se o resultado dos testes não puder ser lido por algum defeito (por exemplo, o programa de teste não está instalado, demorou demais, ou o disco não deixou ler o estado), ele **libera com aviso** em vez de bloquear. Esse comportamento se chama *fail-open* (veja o [Glossário](Glossario)). Assim, um defeito do plugin nunca deixa você preso.

## Funciona em par com o tdd-runner

O `tdd-guard` decide se libera olhando o **último resultado de testes**. Quem roda os testes e grava esse resultado é o hook companheiro [tdd-runner](Hook-tdd-runner). Os dois trabalham juntos: o runner roda e anota; o guard lê a anotação e decide. O runner só roda os testes depois que você aprova a configuração do projeto, uma vez (veja o [passo 4 da página do tdd-runner](Hook-tdd-runner#como-ele-funciona-em-palavras-simples)); até lá, o guard fica inerte: libera as edições e avisa você uma vez por sessão.

> Detalhe técnico: os dois hooks de TDD compartilham um arquivo auxiliar interno chamado `tdd_common.py`, que guarda a lógica comum (presets de tecnologia, classificação de arquivos, leitura e escrita do estado). Você não precisa mexer nele.

---

Veja também o [tdd-runner](Hook-tdd-runner) e o agente de qualidade [qa-engineer](Agente-qa-engineer). Voltar para a [Home](Home).
