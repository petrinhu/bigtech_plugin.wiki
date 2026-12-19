# Day-to-day usage

*English below · Português abaixo*

This page teaches you how to use the **bigtech** plugin day to day, with simple examples. If any term is new, check the [Glossary](Glossario). To install first, see [Installation](Instalacao).

## The general idea

You do not need to memorize anything. The plugin has **16 skills** (ready-made flows), and you trigger one by typing, inside Claude Code, a slash, the prefix `bigtech:`, and the skill name. For example: `/bigtech:bigtech`. The prefix is the plugin name; it keeps the plugin's skills apart from skills with the same name that come from elsewhere.

For most skills, you can also just describe what you want in plain language. Each of those skills carries a description with the phrases that call for it, and Claude reads those descriptions to pick the right skill.

Six skills are the exception: `/bigtech:dr-advogado`, `/bigtech:dr-medico-perito`, `/bigtech:dr-medico-psiquiatra`, `/bigtech:dr-medico-trabalho`, `/bigtech:learning-designer`, and `/bigtech:autopilot`. Claude does not trigger them on its own (the first five since version 2.3.0, and the autopilot since it arrived, in version 2.4.0); they run only when you type the command yourself, for example `/bigtech:dr-advogado "summarize this lawsuit"`.

The 16 skills come in four groups:

| Skill | What it is for | Example of a request |
|---|---|---|
| **Orchestration** | | |
| `/bigtech:bigtech` | Assembles the team of specialists and measures the size of the project | "organize this as a company", "who handles this" |
| `/bigtech:proj_software` | Drives the building of a piece of software from start to finish | "I am going to create a system" |
| `/bigtech:proj_jogo` | Drives the making of a game, from a game jam to a large studio | "I am going to make a game" |
| `/bigtech:tab_pendencias` | Organizes the task list in the best order | "what is left", "in what order to do it" |
| **Agent shortcuts** | | |
| `/bigtech:visual-design-director` | High-fidelity visual design, in rendered screens | "redesign this screen", "dark mode" |
| `/bigtech:dr-advogado` | Brazilian legal work: lawsuits, legal theses, filings | "summarize this lawsuit" |
| `/bigtech:dr-medico-perito` | General medical-expert work: reports, causal link, damage | "analyze this medical report" |
| `/bigtech:dr-medico-psiquiatra` | Forensic psychiatry | "assess civil capacity" |
| `/bigtech:dr-medico-trabalho` | Occupational medicine | "is this a work-related illness?" |
| `/bigtech:learning-designer` | Lessons, activities, quizzes, and course outlines | "create a lesson plan" |
| `/bigtech:suporte-linux` | Linux support, step by step, with you | "my Wi-Fi stopped working" |
| **Case orchestrator** | | |
| `/bigtech:pericia-medica` | A medical-legal case with the four specialists | "challenge this expert report" |
| **Operational tools** | | |
| `/bigtech:watchcode` | Watches for real crashes while the agents write code | "watch for crashes while you code" |
| `/bigtech:manter_ligado` | Keeps the connection alive with the lid closed | "I am putting the laptop in my backpack" |
| `/bigtech:eficacia` | More useful work for less spend: watches the sessions and queues the questions while you are away | "open a manager session" |
| `/bigtech:autopilot` | Autonomous work in the current project, which only you turn on, by typing the command | only the typed command, such as `/bigtech:autopilot --on` |

Each skill except `/bigtech:autopilot` has its own page with more detail; the full list is on the [Home](Home) page. The [Commands and parameters](Comandos) page lists every command with its parameters and examples, the autopilot included.

## Starting a project: `/bigtech:bigtech`

When you want to structure a project as a company, start here. The skill calls the Cosimo agent (the Chief of Staff), who **measures the size of the project** (the **porte**) and returns the team map: which leaders and which specialists join, and in which phases.

Official porte values are only three:

| Porte | Meaning (short) |
|---|---|
| **early** | Floor and default. Small or early-stage project. Most C-levels stay dormant. |
| **scale** | Growing product, more process and more specialists. |
| **bigtech** | Large or highly complex organization; the full team. |

The number of people on the team does **not** set the porte; complexity, criticality, and scale do. The floor is always **early**: even a one-person project is classified as `early`, not as a separate band.

**Old alias:** if you pass `--porte solo`, the skill accepts it and **turns it into `early`**, with a short warning. "Solo" is only informal language; it is **not** a porte value and is never written into new `.bigtech-porte` markers.

Examples of how to invoke it:

```
/bigtech:bigtech ./my-project
/bigtech:bigtech "booking app for a gym, with online payment"
/bigtech:bigtech ./my-project --porte early
```

In the first example, you point to an existing project folder. In the second, you describe the idea in words. In the third, you give an explicit porte hint (Cosimo still checks it against the signals of the project). The plugin never turns on the whole company for a small project: it calibrates by porte, avoiding over-engineering.

## Building software: `/bigtech:proj_software`

When the focus is building the software itself (programming, testing, releasing), use this skill. It drives the software life cycle through 5 major phases and only calls the specialists needed for the size of the project.

Examples:

```
/bigtech:proj_software
/bigtech:proj_software "payments API with idempotency"
```

The difference from `/bigtech:bigtech`: `/bigtech:bigtech` handles the **business and leadership** side (product, marketing, sales, legal) and hands the engineering part to `/bigtech:proj_software`. On engineering-only projects, you can go straight to `/bigtech:proj_software`.

## Making a game: `/bigtech:proj_jogo`

When the project is a game, use this skill instead of `/bigtech:proj_software`. It calls the game team (design, art, audio, narrative, and code) in proportion to the size: a 48-hour game jam gets one or two specialists, and a large studio gets the full team.

```
/bigtech:proj_jogo "2D platformer for a weekend game jam"
```

## Planning tasks: `/bigtech:tab_pendencias`

When you want to organize what is left to do, use this skill. It creates and maintains a task table **ordered top to bottom in the best sequence**, so as to avoid rework. Tasks that can be done at the same time appear in the same "wave".

Examples:

```
/bigtech:tab_pendencias --create
/bigtech:tab_pendencias --show
/bigtech:tab_pendencias --reorder
```

What each one does:

- `--create`: creates the task table from scratch.
- `--show`: shows the full table, including what has already been completed.
- `--reorder`: reorders the table when new tasks come in or dependencies change.

The table follows the test floor: tests only for the logic of the product, with the CI (the automatic check of the repository) as the single gate. So it does not add test or audit tasks on its own. At the end of `--create` and `--reorder`, it suggests at most one line: a test of the product logic, together with the task itself, and, when the project touches security, privacy, or an irreversible deploy, a security audit. To add other tests or audits, ask for them with `--add_tests_audit`.

When the table plans a test or an audit whose external tool is missing, the agent offers to install it with your confirmation, using the command that fits your system. It never installs silently, and it never skips the step without telling you.

The table is written to the `TODO.md` file at the root of the project. To keep it fresh, follow a cheap convention: when a commit closes or advances a task, cite its ID in the commit message and update the `Status` column in the same commit, marking delivered work as pending verification and moving it to done when the branch CI turns green (see [Skill: /bigtech:tab_pendencias](Skill-tab_pendencias) for the details).

## Specialists and tools

- **One specialist:** the agent shortcuts call a single agent. For example, `/bigtech:learning-designer "a one-hour workshop on password safety"` goes straight to the educator.
- **A medical-legal case:** `/bigtech:pericia-medica` picks the right medical specialist for the case, then hands the technical result to the lawyer.
- **Watching the machine:** `/bigtech:watchcode --on` watches for crashes while the agents work; `/bigtech:watchcode --off` turns it off and gives a summary.
- **Laptop in the backpack:** `/bigtech:manter_ligado --on` keeps the connection alive with the lid closed; `--off` gives back the normal power behavior.
- **Agents that went quiet:** [`/bigtech:eficacia --sessao`](Skill-eficacia) checks every 5 minutes whether the agents have stopped and why.
- **Sessions that stop and wait for you:** `/bigtech:eficacia --gerente` turns a session into the manager of the others; while the project sleeps, after you type `/bigtech:autopilot --sleep`, the questions go to a queue and the work goes on.

The operational tools take their options with two dashes (`--on`, `--off`, `--status`); the old form, without the dashes, still works, except in `/bigtech:autopilot`, which takes only the form with dashes.

## Speaking in plain language, without a command

For most skills, you are not required to remember the commands. You can simply write what you want, for example:

- "I want to assemble the team for this project." Claude picks `/bigtech:bigtech`.
- "I am going to create a sign-up system." Claude picks `/bigtech:proj_software`.
- "What is still left to do here?" Claude picks `/bigtech:tab_pendencias`.

This works because most skills show Claude a description of the requests they serve. The six exceptions named at the start of this page (the four medical-expert and legal shortcuts, `/bigtech:learning-designer`, and `/bigtech:autopilot`) run only when you type the command. For requests about assembling or managing the team, the [bigtech-reinforce](Hook-bigtech-reinforce) hook also reinforces the way to `/bigtech:bigtech`.

## You are the one in charge

At any moment, **the final decision is yours**. The agents propose paths and execute them, but on important choices (what to build, which technology to use, how much to spend, what to publish) they **ask first**, presenting the options with the recommended one in first place. If a decision of yours could cause a problem, a good agent will point out the risk and suggest an alternative, but the final word remains yours.

## The agents check the planning before they start

Whenever one of the agents is called on a project, it runs a quick start-up check, a "pre-flight of the pending-tasks table": it checks whether the `TODO.md` file (the task table from [/bigtech:tab_pendencias](Skill-tab_pendencias)) already exists at the root.

- If the table **does not exist**, the agent warns right at the start of the reply that it recommends generating it (by running `/bigtech:tab_pendencias`) before proceeding, and goes on with the task you asked for. It does not create the table on its own, because the one who starts skills is the main conversation, not the agents.
- If the table **exists**, the agent aligns the work with it: it respects the waves, the task identifiers, and the prerequisites.

This behavior applies to 63 of the 71 agents, leadership included. Eight agents skip it: the four medical-expert and legal agents, the educator, the narrative writer, the copy editor, and Linux diagnosis. The goal is simple: to prevent someone from starting to work out of order and generating rework. You do not need to do anything to activate it; it is automatic.

## Typical flow of a new project

A common path, from start to finish:

1. **`/bigtech:bigtech`** to measure the size and assemble the right team.
2. **`/bigtech:proj_software`** (or **`/bigtech:proj_jogo`**, for a game) to drive the building through the specialists.
3. **`/bigtech:tab_pendencias`** to organize what is left and in what order to do it.
4. At each important milestone (the end of a phase, a launch, a change in complexity), go back to **`/bigtech:bigtech`** to re-evaluate whether the project has grown or shrunk in size.

---

For the detail of each skill, see [/bigtech:bigtech](Skill-bigtech), [/bigtech:proj_software](Skill-proj_software), and [/bigtech:tab_pendencias](Skill-tab_pendencias). Back to the [Home](Home).

---

# Uso no dia a dia

*English above · Português abaixo*

Esta página ensina a usar o plugin **bigtech** no dia a dia, com exemplos simples. Se algum termo for novo, consulte o [Glossário](Glossario). Para instalar antes, veja a [Instalação](Instalacao).

## A ideia geral

Você não precisa decorar nada. O plugin tem **16 skills** (fluxos prontos), e você aciona uma digitando, dentro do Claude Code, uma barra, o prefixo `bigtech:` e o nome da skill. Por exemplo: `/bigtech:bigtech`. O prefixo é o nome do plugin; ele separa as skills do plugin de skills de mesmo nome que venham de outro lugar.

Para a maioria das skills, também dá para apenas descrever o que você quer em português. Cada uma delas traz uma descrição com as frases que pedem por ela, e o Claude lê essas descrições para escolher a skill certa.

Seis skills são a exceção: `/bigtech:dr-advogado`, `/bigtech:dr-medico-perito`, `/bigtech:dr-medico-psiquiatra`, `/bigtech:dr-medico-trabalho`, `/bigtech:learning-designer` e `/bigtech:autopilot`. O Claude não as aciona sozinho (as cinco primeiras desde a versão 2.3.0, e o autopilot desde que chegou, na versão 2.4.0); elas só rodam quando você mesmo digita o comando, por exemplo `/bigtech:dr-advogado "resuma este processo"`.

As 16 skills vêm em quatro grupos:

| Skill | Para que serve | Exemplo de pedido |
|---|---|---|
| **Orquestração** | | |
| `/bigtech:bigtech` | Monta a equipe de especialistas e mede o tamanho do projeto | "organizar como empresa", "quem cuida disso" |
| `/bigtech:proj_software` | Conduz a construção de um software do início ao fim | "vou criar um sistema" |
| `/bigtech:proj_jogo` | Conduz a criação de um jogo, da game jam ao grande estúdio | "vou fazer um jogo" |
| `/bigtech:tab_pendencias` | Organiza a lista de tarefas na melhor ordem | "o que falta", "em que ordem fazer" |
| **Atalhos de agente** | | |
| `/bigtech:visual-design-director` | Design visual de alta fidelidade, em telas renderizadas | "refazer o visual desta tela", "dark mode" |
| `/bigtech:dr-advogado` | Trabalho jurídico brasileiro: processos, teses e peças | "resuma este processo" |
| `/bigtech:dr-medico-perito` | Perícia médica geral: laudos, nexo causal e dano | "analise este laudo" |
| `/bigtech:dr-medico-psiquiatra` | Psiquiatria forense | "avalie a capacidade civil" |
| `/bigtech:dr-medico-trabalho` | Medicina do trabalho | "isso é doença do trabalho?" |
| `/bigtech:learning-designer` | Aulas, atividades, quizzes e planos de curso | "crie um plano de aula" |
| `/bigtech:suporte-linux` | Suporte Linux passo a passo, com você junto | "meu Wi-Fi parou de funcionar" |
| **Orquestrador de caso** | | |
| `/bigtech:pericia-medica` | Um caso médico-jurídico com os quatro especialistas | "impugne este laudo pericial" |
| **Ferramentas operacionais** | | |
| `/bigtech:watchcode` | Vigia crashes reais enquanto os agentes programam | "vigia os crashes enquanto você coda" |
| `/bigtech:manter_ligado` | Mantém a conexão viva com a tampa fechada | "vou pôr o laptop na mochila" |
| `/bigtech:eficacia` | Mais trabalho útil pelo menor gasto: vigia as sessões e enfileira as perguntas enquanto você está fora | "abra uma sessão de gerência" |
| `/bigtech:autopilot` | Trabalho autônomo no projeto atual, que só você liga, digitando o comando | só o comando digitado, como `/bigtech:autopilot --on` |

Cada skill, menos a `/bigtech:autopilot`, tem sua própria página com mais detalhes; a lista completa está na [Home](Home). A página [Comandos e parâmetros](Comandos) traz todos os comandos com os parâmetros e exemplos, o autopilot incluído.

## Começando um projeto: `/bigtech:bigtech`

Quando você quer estruturar um projeto como uma empresa, comece por aqui. A skill aciona o agente Cosimo (o Chief of Staff), que **mede o tamanho do projeto** (o **porte**) e devolve o mapa da equipe: quais líderes e quais especialistas entram, e em quais fases.

Os valores oficiais de porte são só três:

| Porte | Significado (curto) |
|---|---|
| **early** | Piso e padrão. Projeto pequeno ou em estágio inicial. A maioria dos C-levels fica dormente. |
| **scale** | Produto em crescimento, mais processo e mais especialistas. |
| **bigtech** | Organização grande ou muito complexa; a equipe completa. |

O número de pessoas na equipe **não** define o porte; complexidade, criticidade e escala definem. O piso é sempre **early**: mesmo um projeto de uma pessoa é classificado como `early`, não como uma faixa separada.

**Apelido antigo:** se você passar `--porte solo`, a skill aceita e **transforma em `early`**, com um aviso curto. "Solo" é só linguagem informal; **não** é valor de porte e nunca é gravado em marcadores `.bigtech-porte` novos.

Exemplos de como invocar:

```
/bigtech:bigtech ./meu-projeto
/bigtech:bigtech "app de reservas para uma academia, com pagamento online"
/bigtech:bigtech ./meu-projeto --porte early
```

No primeiro exemplo, você aponta para uma pasta de projeto existente. No segundo, você descreve a ideia em palavras. No terceiro, você dá uma dica explícita de porte (o Cosimo ainda confere a dica contra os sinais do projeto). O plugin nunca liga a empresa inteira para um projeto pequeno: ele calibra pelo porte, evitando over-engineering.

## Construindo software: `/bigtech:proj_software`

Quando o foco é construir o software em si (programar, testar, lançar), use esta skill. Ela conduz o ciclo de vida do software em 5 grandes fases e aciona só os especialistas necessários para o tamanho do projeto.

Exemplos:

```
/bigtech:proj_software
/bigtech:proj_software "API de pagamentos com idempotência"
```

A diferença para a `/bigtech:bigtech`: a `/bigtech:bigtech` cuida do lado de **negócio e liderança** (produto, marketing, vendas, jurídico) e passa a parte de engenharia para a `/bigtech:proj_software`. Em projetos só de engenharia, você pode ir direto à `/bigtech:proj_software`.

## Fazendo um jogo: `/bigtech:proj_jogo`

Quando o projeto é um jogo, use esta skill no lugar da `/bigtech:proj_software`. Ela aciona o time de jogos (design, arte, áudio, narrativa e código) na medida do tamanho: uma game jam de 48 horas recebe um ou dois especialistas, e um grande estúdio recebe o time completo.

```
/bigtech:proj_jogo "jogo de plataforma 2D para uma game jam de fim de semana"
```

## Planejando tarefas: `/bigtech:tab_pendencias`

Quando você quer organizar o que falta fazer, use esta skill. Ela cria e mantém uma tabela de tarefas **ordenada de cima para baixo na melhor sequência**, de modo a evitar retrabalho. Tarefas que podem ser feitas ao mesmo tempo aparecem na mesma "onda".

Exemplos:

```
/bigtech:tab_pendencias --create
/bigtech:tab_pendencias --show
/bigtech:tab_pendencias --reorder
```

O que cada um faz:

- `--create`: cria a tabela de tarefas do zero.
- `--show`: mostra a tabela completa, incluindo o que já foi concluído.
- `--reorder`: reordena a tabela quando novas tarefas entram ou as dependências mudam.

A tabela segue o piso de testes: teste só para a lógica do produto, com o CI (a verificação automática do repositório) como barreira única. Por isso, ela não acrescenta sozinha tarefas de teste nem de auditoria. No fim do `--create` e do `--reorder`, ela sugere no máximo uma linha: um teste da lógica do produto, junto da própria tarefa, e, quando o projeto toca segurança, privacidade ou deploy irreversível, uma auditoria de segurança. Para acrescentar outros testes ou auditorias, peça com o `--add_tests_audit`.

Quando a tabela planeja um teste ou uma auditoria cuja ferramenta externa está ausente, o agente oferece instalá-la com a sua confirmação, no comando adequado ao seu sistema. Ele nunca instala em silêncio nem pula o passo sem avisar.

A tabela é gravada no arquivo `TODO.md` na raiz do projeto. Para mantê-la viva, siga uma convenção barata: quando um commit fecha ou avança uma tarefa, cite o ID dela na mensagem do commit e atualize a coluna `Status` no mesmo commit, marcando o trabalho entregue como pendente de verificação e passando para concluído quando o CI do ramo fica verde (veja a [Skill: /bigtech:tab_pendencias](Skill-tab_pendencias) para os detalhes).

## Especialistas e ferramentas

- **Um especialista:** os atalhos de agente chamam um único agente. Por exemplo, `/bigtech:learning-designer "uma oficina de uma hora sobre senhas seguras"` vai direto ao pedagogo.
- **Um caso médico-jurídico:** a `/bigtech:pericia-medica` escolhe o especialista médico certo para o caso e depois entrega o resultado técnico ao advogado.
- **Vigiar a máquina:** `/bigtech:watchcode --on` vigia crashes enquanto os agentes trabalham; `/bigtech:watchcode --off` desliga e dá um resumo.
- **Laptop na mochila:** `/bigtech:manter_ligado --on` mantém a conexão viva com a tampa fechada; `--off` devolve o comportamento normal de energia.
- **Agentes que ficaram calados:** [`/bigtech:eficacia --sessao`](Skill-eficacia) confere a cada 5 minutos se os agentes pararam e por quê.
- **Sessões que param esperando você:** `/bigtech:eficacia --gerente` transforma uma sessão em gerente das outras; enquanto o projeto dorme, depois que você digita `/bigtech:autopilot --sleep`, as perguntas vão para uma fila e o trabalho segue.

As ferramentas operacionais recebem as opções com dois traços (`--on`, `--off`, `--status`); a forma antiga, sem os traços, continua aceita, menos na `/bigtech:autopilot`, que só aceita a forma com traços.

## Falando em português, sem comando

Para a maioria das skills, você não é obrigado a lembrar dos comandos. Pode simplesmente escrever o que quer, por exemplo:

- "Quero montar o time para este projeto." O Claude escolhe a `/bigtech:bigtech`.
- "Vou criar um sistema de cadastro." O Claude escolhe a `/bigtech:proj_software`.
- "O que ainda falta fazer aqui?" O Claude escolhe a `/bigtech:tab_pendencias`.

Isso funciona porque a maioria das skills mostra ao Claude uma descrição dos pedidos que atende. As seis exceções citadas no começo desta página (os quatro atalhos de perícia médica e jurídico, a `/bigtech:learning-designer` e a `/bigtech:autopilot`) só rodam quando você digita o comando. Nos pedidos de montar ou gerenciar a equipe, o hook [bigtech-reinforce](Hook-bigtech-reinforce) também reforça o caminho até a `/bigtech:bigtech`.

## Quem manda é você

Em qualquer momento, **a decisão final é sua**. Os agentes propõem caminhos e executam, mas em escolhas importantes (o que construir, qual tecnologia usar, quanto gastar, o que publicar) eles **perguntam antes**, apresentando as opções com a recomendada em primeiro lugar. Se uma decisão sua puder causar problema, um bom agente vai apontar o risco e sugerir alternativa, mas a palavra final continua sendo sua.

## Os agentes checam o planejamento antes de começar

Sempre que um dos agentes é acionado em um projeto, ele faz uma checagem rápida de início, um "pre-flight da tabela de pendências": confere se já existe o arquivo `TODO.md` (a tabela de tarefas da [/bigtech:tab_pendencias](Skill-tab_pendencias)) na raiz.

- Se a tabela **não existe**, o agente avisa logo no começo da resposta que recomenda gerá-la (rodando a `/bigtech:tab_pendencias`) antes de prosseguir e segue com a tarefa que você pediu. Ele não cria a tabela sozinho, porque quem inicia skills é a conversa principal, não os agentes.
- Se a tabela **existe**, o agente alinha o trabalho a ela: respeita as ondas, os identificadores das tarefas e os pré-requisitos.

Esse comportamento vale para 63 dos 71 agentes, inclusive os da liderança. Oito agentes não fazem essa checagem: os quatro de perícia médica e jurídico, o pedagogo, o escritor de narrativa, o revisor textual e o diagnóstico Linux. O objetivo é simples: evitar que alguém comece a trabalhar fora de ordem e gere retrabalho. Você não precisa fazer nada para ativá-lo; é automático.

## Fluxo típico de um projeto novo

Um caminho comum, do começo ao fim:

1. **`/bigtech:bigtech`** para medir o porte e montar a equipe certa.
2. **`/bigtech:proj_software`** (ou **`/bigtech:proj_jogo`**, se for um jogo) para conduzir a construção pelos especialistas.
3. **`/bigtech:tab_pendencias`** para organizar o que falta e em que ordem fazer.
4. A cada marco importante (fim de uma fase, um lançamento, mudança de complexidade), volte à **`/bigtech:bigtech`** para reavaliar se o projeto cresceu ou diminuiu de porte.

---

Para o detalhe de cada skill, veja [/bigtech:bigtech](Skill-bigtech), [/bigtech:proj_software](Skill-proj_software) e [/bigtech:tab_pendencias](Skill-tab_pendencias). Voltar para a [Home](Home).
