# Commands and parameters

*English below · Português abaixo*

This page lists every command of the **bigtech** plugin, with its parameters and examples. If a term is new, check the [Glossary](Glossario). For the day-to-day flow, see [Day-to-day usage](Uso).

## How to read this page

- Type each command inside Claude Code: a slash, the `bigtech:` prefix and the name, for example `/bigtech:bigtech`. With the prefix, the command reaches the plugin even when another skill has the same name.
- A part in square brackets is optional. `a|b` means you pick one of the values.
- Text in quotes is your request, in your own words.
- Six commands run only when you type them, and Claude never starts them on its own: `/bigtech:dr-advogado`, `/bigtech:dr-medico-perito`, `/bigtech:dr-medico-psiquiatra`, `/bigtech:dr-medico-trabalho`, `/bigtech:learning-designer` and `/bigtech:autopilot`. The other ten also start when you describe what you want in plain words.

## All commands at a glance

| Command | Parameters |
|---|---|
| `/bigtech:bigtech` | `[path or description]` `[--porte early\|scale\|bigtech]` `[--dispatch]` |
| `/bigtech:proj_software` | `[free text]` |
| `/bigtech:proj_jogo` | `[free text]` |
| `/bigtech:tab_pendencias` | `--create`, `--show`, `--main`, `--reorder`, `--add`, `--drain`, `--audit`, `--fix` or `--add_tests_audit` |
| `/bigtech:visual-design-director` | `[request or product]` `[--modo ...]` `[--escopo ...]` `[--stack ...]` |
| `/bigtech:dr-advogado` | `[request]` `[--resumir]` `[--tarefa ...]` `[--area ...]` `[--arquivo ...]` |
| `/bigtech:dr-medico-perito` | `[request]` `[--resumir]` `[--tarefa ...]` `[--area ...]` `[--arquivo ...]` |
| `/bigtech:dr-medico-psiquiatra` | `[request]` `[--resumir]` `[--tarefa ...]` `[--arquivo ...]` |
| `/bigtech:dr-medico-trabalho` | `[request]` `[--resumir]` `[--tarefa ...]` `[--arquivo ...]` |
| `/bigtech:pericia-medica` | `[case or goal]` `[--med_only]` `[--objetivo ...]` `[--arquivo ...]` |
| `/bigtech:learning-designer` | `[topic or request]` `[--faixa ...]` `[--tempo ...]` `[--formato ...]` |
| `/bigtech:suporte-linux` | `[free text]` |
| `/bigtech:watchcode` | `--on`, `--off`, `--status`, `pin` or `unpin` |
| `/bigtech:autopilot` | `[--on\|--sleep\|--wake\|--awake\|--yolo\|--off\|--status]` |
| `/bigtech:manter_ligado` | `--on`, `--off`, `--status` or `--limpar` |
| `/bigtech:eficacia` | `--gerente`, `--projeto`, `--sessao` or `--status` |

The values of each flag are in the command's section below.

## `/bigtech:bigtech`

Assembles the constellation. Cósimo, the Chief of Staff, classifies the size of the project and returns the activation map: which C-levels and agents to turn on, and in which phases.

```
/bigtech:bigtech ./my-project
/bigtech:bigtech "booking app for a gym, with online payment"
/bigtech:bigtech ./my-project --porte early
/bigtech:bigtech ./my-project --dispatch
```

- **Path or description:** the project to classify.
- **`--porte early|scale|bigtech`:** a size hint. Cósimo checks it against the signals of the project, such as criticality and complexity, which weigh more than the size of the team. The old value `solo` is read as `early`, with a warning.
- **`--dispatch`:** dispatches the C-levels of the map without waiting for your approval. Without it, the skill shows the map and waits for your yes.

More: [/bigtech:bigtech](Skill-bigtech).

## `/bigtech:proj_software`

Runs the software life cycle in 5 macro-phases, with the engineering agents by level. No flags: the text, if you give one, says what to build.

```
/bigtech:proj_software
/bigtech:proj_software "payments API with idempotency"
```

More: [/bigtech:proj_software](Skill-proj_software).

## `/bigtech:proj_jogo`

The game counterpart of `/bigtech:proj_software`, from game jam to AAA. No flags: the text, if you give one, says what game to make.

```
/bigtech:proj_jogo
/bigtech:proj_jogo "2D platformer for a weekend game jam"
```

More: [/bigtech:proj_jogo](Skill-proj_jogo).

## `/bigtech:tab_pendencias`

Creates and keeps the backlog table, `TODO.md`, ordered top to bottom in the sequence that minimizes rework. Give one option per call.

```
/bigtech:tab_pendencias --create
/bigtech:tab_pendencias --main
/bigtech:tab_pendencias --add
/bigtech:tab_pendencias --audit
```

| Option | What it does |
|---|---|
| `--create` | Builds `TODO.md` with its 10 columns, in execution order. For a large table, a team of agents builds it. |
| `--show` | Shows the whole table, done items included. |
| `--main` | Shows only what is pending, in order. |
| `--reorder` | Reorders an existing table, keeps the IDs and the status, and drains the INBOX section. |
| `--add` | Brings a new item in through the intake pipeline: the agent judges, and an offline engine writes. |
| `--drain` | Handles the leftover INBOX section of `TODO.md`. An item that needs a judgment is listed, never guessed. |
| `--audit` | Checks the structure of `TODO.md`, offline and read-only. Exit code 0 means no findings, 1 an error, 2 findings. |
| `--fix` | Applies two mechanical fixes: escaping raw pipes and removing duplicated fragments. It runs as a dry run first, then applies each class only with your yes, and needs `TODO.md` with no uncommitted changes. |
| `--add_tests_audit` | Adds the test and audit items you pick from the catalog, and creates `TESTES.md` and `AUDITORIAS.md` if they are missing. |

With no option, the skill maps your words to an option: "o que falta" gives `--main`, "tabela completa" gives `--show`, "criar tabela" gives `--create`, "reordenar" gives `--reorder`, "acrescentar testes" gives `--add_tests_audit`, "auditar a tabela" gives `--audit` and "corrigir a tabela" gives `--fix`. The engines behind `--add`, `--drain`, `--audit` and `--fix` are scripts with their own flags; see the skill page.

More: [/bigtech:tab_pendencias](Skill-tab_pendencias).

## `/bigtech:visual-design-director`

High-fidelity visual design, rendered and checked on screen.

```
/bigtech:visual-design-director "modernize the sales dashboard"
/bigtech:visual-design-director "login screen of the app" --modo greenfield
/bigtech:visual-design-director "site redesign" --escopo produto --stack web
```

- **`--modo redesign|greenfield`:** `redesign` for a product that exists; `greenfield` for one still being planned.
- **`--escopo tela|fluxo|produto`:** the size of the work: one screen, a flow or the whole product.
- **`--stack web|qt|desktop`:** the technology the interface will be built with.

More: [/bigtech:visual-design-director](Skill-visual-design-director).

## `/bigtech:dr-advogado`

Brazilian legal work: case analysis, sourced research, filings. Runs only when you type it.

```
/bigtech:dr-advogado "summarize the collection lawsuit and count the deadline to answer"
/bigtech:dr-advogado "explain this lawsuit" --resumir --arquivo path/to/records.pdf
/bigtech:dr-advogado "answer to the lawsuit" --tarefa peca --area civil
```

- **`--resumir`:** a plain-language summary only, with no legal opinion, thesis or filing.
- **`--tarefa resumo|analise|peca|pesquisa|tese|parecer|prazo`:** the kind of work: summary, analysis, filing, research, thesis, legal opinion or deadline.
- **`--area civil|penal|trabalhista|tributario|...`:** the area of law. The list is open.
- **`--arquivo <path>`:** the file to read, such as the case records in PDF.

More: [/bigtech:dr-advogado](Skill-dr-advogado).

## `/bigtech:dr-medico-perito`

Medical-expert work: reports, causal nexus, damage and incapacity. Runs only when you type it.

```
/bigtech:dr-medico-perito "analyze the report that denied the benefit" --tarefa analise-laudo --area previdenciaria
/bigtech:dr-medico-perito "what does this report say" --resumir --arquivo path/to/report.pdf
```

- **`--resumir`:** describes the document in plain language, with no opinion, causal link, grading or critique.
- **`--tarefa parecer|analise-laudo|quesitos|nexo|dano|impugnacao|pesquisa`:** opinion, report analysis, questions to the expert, causal nexus, damage, challenge or research.
- **`--area previdenciaria|erro-medico|trabalhista|psiquiatrica|legal|dpvat|...`:** the area of expertise. The list is open.
- **`--arquivo <path>`:** the file to read.

More: [/bigtech:dr-medico-perito](Skill-dr-medico-perito).

## `/bigtech:dr-medico-psiquiatra`

Forensic psychiatry: criminal responsibility, civil capacity, psychic damage. Runs only when you type it.

```
/bigtech:dr-medico-psiquiatra "assess civil capacity for guardianship" --tarefa capacidade-civil
/bigtech:dr-medico-psiquiatra "what does this report say" --resumir --arquivo path/to/records.pdf
```

- **`--resumir`:** as above.
- **`--tarefa imputabilidade|capacidade-civil|incapacidade-psiquica|dano-psiquico|burnout|eem|laudo|quesitos|impugnacao`:** criminal responsibility, civil capacity, psychic incapacity, psychic damage, burnout, mental status exam (`eem`), report, questions or challenge.
- **`--arquivo <path>`:** the file to read.
- There is no `--area`.

More: [/bigtech:dr-medico-psiquiatra](Skill-dr-medico-psiquiatra).

## `/bigtech:dr-medico-trabalho`

Occupational medicine: occupational nexus, insalubrity, hazard pay. Runs only when you type it.

```
/bigtech:dr-medico-trabalho "is the tendinitis linked to the assembler job?" --tarefa nexo
/bigtech:dr-medico-trabalho "what does this LTCAT say" --resumir --arquivo path/to/ltcat.pdf
```

- **`--resumir`:** as above.
- **`--tarefa nexo|insalubridade|periculosidade|ler-dort|documento|quesitos|impugnacao|conformidade`:** occupational nexus, insalubrity, hazard pay, repetitive strain injury (`ler-dort`), document, questions, challenge or compliance.
- **`--arquivo <path>`:** the file to read, such as an LTCAT.
- There is no `--area`.

More: [/bigtech:dr-medico-trabalho](Skill-dr-medico-trabalho).

## `/bigtech:pericia-medica`

Runs a medical-legal case with the quartet of medical-expert and legal agents, chosen by the nature of the case.

```
/bigtech:pericia-medica "challenge the report that denied sickness benefit" --objetivo impugnar-laudo
/bigtech:pericia-medica "assess whether the RSI is linked to work" --objetivo ler-dort --arquivo path/to/records.pdf
/bigtech:pericia-medica "burnout case of a teacher" --med_only
```

- **`--med_only`:** delivers the medical examination only. At the end, the skill offers the lawyer as an optional step, and calls it only with your yes.
- **`--objetivo`:** the goal of the case, one of `impugnar-laudo`, `erro-medico-autor`, `defesa-medico`, `formular-quesitos`, `viabilidade`, `doenca-ocupacional`, `insalubridade`, `acidente-trabalho`, `ler-dort`, `imputabilidade`, `capacidade-civil`, `incapacidade-psiquica`, `dano-psiquico` or `burnout`.
- **`--arquivo <path>`:** the file to read.

More: [/bigtech:pericia-medica](Skill-pericia-medica).

## `/bigtech:learning-designer`

Instructional design: lessons, activities, quizzes and course outlines. Runs only when you type it.

```
/bigtech:learning-designer "fractions for 5th grade" --faixa crianca --tempo 50min --formato plano
/bigtech:learning-designer "password security for employees" --faixa adulto --tempo 3h --formato roteiro
/bigtech:learning-designer "introduction to programming" --tempo 8sem --formato curriculo
```

- **`--faixa crianca|adolescente|adulto`:** the audience: child, teenager or adult.
- **`--tempo`:** the duration, in the form `--tempo 50min|3h|8sem` (weeks).
- **`--formato`:** the deliverable: `plano` (lesson plan), `sequencia` (teaching sequence), `atividade` (activity, game or group dynamic), `avaliacao` (assessment with rubric), `roteiro` (live facilitation script), `relampago` (quick lesson) or `curriculo` (full curriculum).

More: [/bigtech:learning-designer](Skill-learning-designer).

## `/bigtech:suporte-linux`

Interactive Linux support: it detects the distribution first and asks before each command. No flags: describe the problem.

```
/bigtech:suporte-linux "the Wi-Fi drops every time the laptop wakes from suspend"
```

More: [/bigtech:suporte-linux](Skill-suporte-linux).

## `/bigtech:watchcode`

Watches real crashes while the agents code: coredumps, processes killed for lack of memory, video card and disk errors. Linux with systemd only.

```
/bigtech:watchcode --on
/bigtech:watchcode --status
/bigtech:watchcode --off
/bigtech:watchcode pin
/bigtech:watchcode unpin
```

- **`--on`:** starts the watch, and the session reads the findings about every 2 minutes.
- **`--status`:** shows whether the daemon is up; `[PINADO]` means it is pinned.
- **`--off`:** final reading and summary; the daemon stops when no other session uses it.
- **`pin`:** keeps the daemon up even when no session uses it, for example during a long build that pauses. It has no `--` form.
- **`unpin`:** undoes `pin`. If no session is registered at that moment, the daemon stops right away.
- The old form without `--` (`on`, `off`, `status`) still works.

More: [/bigtech:watchcode](Skill-watchcode).

## `/bigtech:manter_ligado`

Keeps the data connection alive with the lid closed and saves the sessions when the battery is low. Linux with systemd --user only; on another system it fails with a clear message.

```
/bigtech:manter_ligado --on
/bigtech:manter_ligado --status
/bigtech:manter_ligado --off
/bigtech:manter_ligado --limpar
```

- **`--on`:** registers this session and starts a single guardian that keeps a closed lid from suspending the machine. At 20% battery it alerts you; at 5% it saves the state of every registered session. It never shuts the machine down or hibernates it.
- **`--off`:** unregisters this session. The guardian stops only with the last `--off`.
- **`--status`:** shows whether it is armed. This is the default when you give no option.
- **`--limpar`:** deletes the saved snapshots. The skill asks you first.
- **`MEMO_HEADLESS=1`:** an environment variable, off by default. When it is set as you run `--on`, at 5% the guardian also runs `claude -p` with the `/memo_persistente` skill, which is optional and not part of the plugin; each call can take up to 90 s. Without that skill, leave it off.
- The old form without `--` still works.
- The battery is read from `BAT1` and the power supply from `ACAD`. On a machine with other names, such as `BAT0` or `AC`, the 20% alert and the 5% save do not trigger.

More: [/bigtech:manter_ligado](Skill-manter_ligado).

## `/bigtech:eficacia`

It watches the sessions and queues the questions while you are away.

```
/bigtech:eficacia --gerente
/bigtech:eficacia --projeto
/bigtech:eficacia --sessao
/bigtech:eficacia --sessao --status
/bigtech:eficacia --sessao --off
/bigtech:eficacia --status
```

- **`--gerente`:** this session becomes the manager of the others. It checks the watch timer and offers to install it, only with your yes.
- **`--projeto`:** the project session manages itself. Before you leave, it gathers in one batch the questions it foresees; while the project sleeps, it queues new questions and switches to other work.
- **`--sessao`:** a monitor of the agents inside this session, for a machine without the timer. It checks every 5 minutes, for up to 7 days, and ends with the session. With the timer on, it does not start, and it suggests `--gerente`.
- **`--sessao --status`:** shows the monitor: time left, agents in flight and commands running.
- **`--sessao --off`:** stops the monitor.
- **`--sessao --tick`:** the check that the cycle sends itself every 5 minutes. You do not need to type it.
- **`--status`:** the availability and the waiting time of each session in the last 24 h. This is the default when you give no option.
- The old form without `--` (`gerente`, `projeto`, `status`) still works.
- The sleep that queues the questions comes from `/bigtech:autopilot --sleep`, not from this skill.

### The `vigia.sh` script (terminal)

The skill ships a script with no AI model, which you run from a terminal:

```
bash ~/.claude/plugins/cache/petrinhu/bigtech/<version>/skills/eficacia/bin/vigia.sh status
```

Replace `<version>` with the version that `claude plugin list` shows for `bigtech@petrinhu`.

| Subcommand | What it does |
|---|---|
| `check [--dry-run]` | One pass over the sessions. With `--dry-run`, it prints and neither writes nor alerts. |
| `status` | Availability and time spent waiting, from the log of the last 24 h. |
| `instalar [--intervalo MIN]` | Installs the `systemd --user` timer `bigtech-eficacia.timer`, every 5 minutes by default. |
| `remover` | Removes the timer and its service. |
| `entregar` | Delivers and archives the whole queue. |
| `entregar --projeto <raiz>` | Delivers only the items of that project root. |
| `entregar --sem-projeto` | Delivers only the items with no root, such as the night's deviations. |
| `registrar "<texto>"` | Appends a dated decision line to the project's decision log. |
| `-h`, `--help`, `help` | Shows the usage line. |

`dormir` and `acordar` were removed. They exit with code 2: the first points to `/bigtech:autopilot --sleep`, and the second to `entregar --projeto <raiz>`.

More: [/bigtech:eficacia](Skill-eficacia).

## `/bigtech:autopilot`

### What it is

A switch for autonomous work in the current project, which only you turn on, by typing the command. While it is on, reversible choices inside the requested scope no longer come to you: the C-level of the topic decides each one after research, and the session records it in the project's decision log, marked `a ratificar`, before acting. Everything else still comes to you, by question or, while the project sleeps, through the queue: irreversible actions, spending, legal acts, credentials and changes to your rules. Under `--yolo`, six irreversible classes also move to the C-level, for 8 hours.

- **Who decides.** Each topic goes to its C-level: technical to Caetano (CTO), product to Capitolino (CPO), security to Narciso (CISO), legal to Cláudio (CLO) and cost to Confúcio (CFO). A topic that fits none of them, or several, goes to Cósimo, the Chief of Staff, who routes it. The C-level decides and writes the work order; a specialist agent does the work.
- **How it researches.** Before each decision, the C-level looks up how two or three mature projects solve the same problem, what the community asks for, and the official documentation of each tool, with generic queries that never carry a project name, a path or private data. It picks the most complete option inside the requested scope, never one outside it.
- **Who writes the state.** The state is a flag file per project. The plugin's prompt hook, `hooks/autopilot_cmd.py`, writes it, with a time limit of 30 s, and nobody else: not the skill, not an agent. The skill reports what the hook did and sets how the session works at each level, by its protocol, `skills/autopilot/references/protocolo.md`.
- **Where it runs.** In any folder, with or without git, on Linux (WSL included) and macOS only, except the folders it refuses outside git (`ROOT_NOT_ALLOWED`), such as `/`, `HOME`, the config folder and `/etc`; see "Where it works".
- The command replaces the old natural-language hook `autonomo_nl.py`, which was never part of the plugin; whoever still has it in their global configuration keeps both until removing it.

### How to type it

Type the command at the very start of the prompt:

```
/bigtech:autopilot --on
```

- The prompt starts with `/bigtech:autopilot` or `/autopilot`, at its first character. Prefer the prefix: the short form reaches this skill only while no other skill uses the name `autopilot`.
- Then zero or more options from `--on`, `--off`, `--sleep`, `--wake` (or `--awake`), `--yolo` and `--status`, each after exactly one space.
- One line only, plain ASCII, with nothing after the options. Do not repeat an option; `--wake` and `--awake` count as the same one.
- Only you can give an order. A request in plain words, such as "liga o autopilot", a scheduled or looped prompt, a task notification, a channel event, a subagent report or a message from another session never changes the flag. Claude never runs the command on its own.
- With a space before the command, the prompt is not an order: nothing changes, and no refusal is shown.

These are refused, and nothing is written:

| You type | Result |
|---|---|
| `/AUTOPILOT --on` | `ANCORAGEM`: wrong case. |
| `/bigtech:autopilot --on please` | `ORDEM_INVALIDA`: text after the options. |
| `/bigtech:autopilot --on --on` | `ORDEM_INVALIDA`: a repeated option. |
| `/bigtech:autopilot --status --on` | `ORDEM_INVALIDA`: `--status` only works alone. |
| `/bigtech:autopilot` with two spaces before `--on` | `ORDEM_INVALIDA`: two spaces. |
| `/autopilotx --on` | `ORDEM_INVALIDA`: unknown name. |

### The origin check

Every order that changes the flag, `--off` included, also passes five checks, in this order. The first one that fails refuses the order, and nothing is written or deleted.

1. The command opens the prompt.
2. The prompt has one line and no `<`, which is how task notifications, channel events and messages between sessions arrive (`ENVELOPE`).
3. The grammar above (`ORDEM_INVALIDA`).
4. The session is interactive: the `claude` process above the hook runs without `-p`, `--print` or `--output-format`, and it has a terminal (`ORIGEM_NAO_HUMANA`).
5. The plugin's scheduling guard is registered in its `hooks/hooks.json` (`PROVA_INCOMPLETA`).

These checks reduce the risk, but they do not prove that you typed the order. Claude Code does not tell the hook where a prompt came from, and a scheduled prompt arrives just like a typed one. In the live test of 19/12/2026, a typed order passed check 4. The measured test that the same order, sent by an agent through `claude -p`, is refused is still pending. Until it exists, an agent that has a shell can obtain the autopilot for the project, yolo included. The bare command and `--status` write nothing, so checks 4 and 5 do not apply to them. Measured only from inside an agent's shell: 3 of 3 refusals (ORIGEM_NAO_HUMANA); not yet repeated in a terminal outside an agent. Best-effort protection, not proof.

### `--on`

```
/bigtech:autopilot --on
```

Turns the autopilot on with no time limit: it stays on until `--off`. It writes the four default scopes:

| Scope | Allows |
|---|---|
| `push` | Publishing commits to any branch, the default branch included, without discarding remote history: no forced push, no ref deletion, no mirror, no prune. |
| `merge` | Merging into a branch that is not the default branch. |
| `tag` | Creating and publishing a new tag or a release. Never moving or deleting a published tag. |
| `clean` | Only the removals that a cleanup utility outside the plugin, `$HOME/.claude/hooks/autonomo_clean.py`, accepts. Without that utility, `clean` allows nothing. |

- The default branches are `main`, `master` and the branch your remote marks as default.
- A push to the default branch counts as `push`, whatever branch it comes from. This is a gap the author accepted: a fast-forward push of a feature branch to the default branch, such as `git push origin feat:main`, is a plain `push`, so the default branch gets that branch's commits without `merge-main` and without yolo. A push that is not a fast-forward is `force-push`. By the protocol, the session pushes to the default branch, merges or tags only when the project's CI, or its pre-CI when there is no cloud CI, is green for the whole wave.
- Installs get nothing from `--on`: your permission rules apply, and they ask you.
- In a folder without git, only `clean` applies.
- Typing `--on` again resets the scopes to the four defaults.
- From yolo, `--on` ends the yolo window at once.
- From sleep, `--on` wakes the project and resets the scopes. As with `--wake`, the note adds the `Fila devida` line, and the questions queued during the sleep are delivered at once.

### `--sleep`

```
/bigtech:autopilot --sleep
```

For 10 hours the project sleeps: the session never stops to ask you and never waits for an answer.

- The questions it would ask, and the permission requests, go to the queue, and the session moves to work that does not depend on them. A question that only you can answer stays in the queue; the session never decides it.
- Three hooks of the `eficacia` skill enforce this, only in the sessions of this project: one denies the question and queues it, one denies the permission request and queues it, and one blocks the end of the turn once, so the session takes the next item.
- When the next piece of work needs a missing answer, the session takes an item that does not depend on it. If the choice is reversible and the C-level chose it, the session may follow the recommended option on a branch of its own, with no merge. If nothing is left, it stops.
- After 10 hours the flag reads as on again, and the queue waits for `--wake`.
- Typing `--sleep` again restarts the 10 hours. From yolo, it ends yolo and starts the sleep. The scopes stay as they were.
- If there is no flag yet, `--sleep` creates one with the four default scopes.

### `--wake` (alias `--awake`)

```
/bigtech:autopilot --wake
/bigtech:autopilot --awake
```

Wakes the project if it was sleeping, even after the 10 h have lapsed. Only then is the queue due, and the hook's note adds this line:

```
Fila devida: a sessão acordou; entregue a fila do eficacia antes de seguir (seção 2).
```

With that line, the skill delivers the queue:

1. First this project's items, then the items with no project, such as the night's deviations.
2. Each pending question comes to you in batches of up to 4, with the recommended option first. A blocked permission request comes with two or three options.
3. The skill lists the C-level decisions still marked `a ratificar` in the decision log: the decision, the choice, whether it is a one-way door, and the cost to revert.
4. Your answers are carried out as orders. A ratification or a revocation becomes a new entry in the log.

Items of other projects stay in the queue. With no sleep to end, the note says `Resultado: sem mudança.`, and nothing is delivered. At the end, the skill tells you which level stays, for example `O autopilot continua em --on.`

### `--yolo`

> **Warning from the author, in the original Portuguese:**
>
> "o modo yolo existe por questões de liberdade mas é um modo altamente NÃO recomendado para uso e você ao usar fará sob sua conta e risco!"
>
> **English translation:** "Yolo mode exists for the sake of freedom, but it is a mode that is highly NOT recommended for use, and if you use it, you do so at your own risk!"

```
/bigtech:autopilot --yolo
/bigtech:autopilot --wake --yolo
```

For 8 hours, on top of the scopes, the flag records eight irreversible classes and grants six of them:

| Class | Covers | Under yolo |
|---|---|---|
| `force-push` | Forced push, ref deletion, mirror or prune on any branch, the default branch included, and deleting the default branch. | granted |
| `history-rewrite` | Rewriting published commits; moving, re-pointing or deleting a published tag, which also needs the `tag` scope. | granted |
| `data-delete` | Deleting data that cannot be regenerated: files outside the cleanup utility's list, uncommitted work, database rows or tables, remote releases or packages, `gh repo delete` included. | granted |
| `deploy-irreversible` | A production change with no rollback, such as a database schema change, a key rotation, or a login or permission change. | granted |
| `merge-main` | Merging into the default branch, locally or through a pull request. | granted |
| `install` | Downloading, installing, removing or updating a package, library, tool, extension or model. | granted |
| `legal` | An act with legal effect in your name: filing, signing or sending a formal document, accepting terms. | stays with you |
| `secret-key` | Creating, rotating, revoking, uploading or exporting a credential: tokens, keys, repository or CI secrets. | stays with you |

- **How each action happens.** The C-level of the topic decides it after research and returns the class, the exact action and a rollback plan. The session writes the decision to the log before acting. A specialist agent checks that the entry is there and executes it. The outcome becomes a new entry. An irreversible deploy still goes through all seven phases of the deploy checklist, and a failed or blocked phase stops it.
- **Still forbidden.** Spending and dangerous commands, as at every level. A deny rule of your settings still wins.
- **Time.** Refused while the project sleeps, lapsed sleep included (`YOLO_EM_SONO`): type `--wake --yolo` in one order. Typing `--yolo` again while it is on restarts the 8 hours. After 8 hours, the flag reads as on.
- **Outside git,** `force-push`, `history-rewrite` and `merge-main` drop out, which leaves three classes.
- **Permissions.** With gates that read the flag, the actions of the six classes run without a permission prompt. Without them, the flag grants nothing at the permission layer, and your permission rules apply.
- When the hook writes yolo, its note shows a fixed warning, in Portuguese:

```
ATENÇÃO: --yolo ligado até 22:40 (8 h). Libera as 6 classes irreversíveis; legal e secret-key continuam com o líder. Nunca: gasto e comandos perigosos. Modo altamente NÃO recomendado: você o usa sob sua conta e risco.
Com gates que leiam a flag, as ações das 6 classes passam sem pedido de permissão; sem eles, a flag não concede nada na camada de permissão e valem as suas regras de permissão.
Até o plugin provar que distingue a ordem digitada da enviada por `claude -p`, um agente que abra uma sessão `claude -p` neste repositório pode obter o yolo.
```

The time, 22:40 here, is the real end of the window.

### `--off`

```
/bigtech:autopilot --off
```

Deletes the flag. The session goes back to your normal rules, and the skill reports `O autopilot está desligado.`

- `--off` is an order like the others: you must type it, and it passes the same origin check. Neither the skill nor an agent turns the autopilot off for you.
- Combined with other options, the order counts as `--off`. The exception is `--status`, which only works alone.
- `--wake --off` deletes the flag and leaves the queue in its file, unless you ask the session to deliver it first. From a terminal, `vigia.sh entregar --projeto <raiz>` also delivers it.
- If `--off` is refused, for example with `ORIGEM_NAO_HUMANA`, turn it off from a terminal outside Claude Code with `python3 "$HOME/.claude/hooks/autonomo_mode.py" off --projeto "<main root>"`, which deletes only this project's flags, or with `python3 "$HOME/.claude/hooks/autonomo_mode.py" off --tudo`, which deletes every flag and every one-shot cleanup token. `<main root>` is the folder of the project's main worktree, or the flagged folder outside git. That tool lives outside the plugin. Without it, delete the flag file from that terminal: `--status` gives its name, and it lives in `${CLAUDE_CONFIG_DIR:-$HOME/.claude}/autonomo/`.

### `--status`, or no option

```
/bigtech:autopilot --status
/bigtech:autopilot
```

Shows the state and writes nothing. It needs no origin check. It shows:

- whether a flag covers this project, and the name of its file;
- the level, whether the project sleeps, and the scopes; under yolo, the six open classes, with `legal` and `secret-key` still with you;
- the age of the flag, and the end of each open window in local time, or that the window lapsed;
- how many questions and permission requests wait in the queue, counted for the whole machine;
- the decisions still marked `a ratificar` in the log.

With no flag, the note says `Autopilot desligado neste repositório.` `--status` only works alone.

### Combining options

You can type several options in one order. The rules:

- `--status` only works alone (`ORDEM_INVALIDA`).
- `--off` with any other option is `--off`.
- `--sleep` with `--yolo` is refused (`SLEEP_YOLO_COMBINADO`).
- `--sleep` with `--wake` is refused as contradictory (`SLEEP_WAKE_CONTRADITORIO`).
- The rest apply in the order `--on`, `--wake`, `--sleep`, `--yolo`. If one step is refused, the whole order is refused. The file is written once, with the final state.

| You type | Result |
|---|---|
| `/bigtech:autopilot --wake --yolo` | Wakes the project, then turns yolo on for 8 h. |
| `/bigtech:autopilot --on --sleep` | Turns it on with the four scopes, then the project sleeps for 10 h. |
| `/bigtech:autopilot --sleep --yolo` | Refused: `SLEEP_YOLO_COMBINADO`. |
| `/bigtech:autopilot --sleep --wake` | Refused: `SLEEP_WAKE_CONTRADITORIO`. |
| `/bigtech:autopilot --yolo`, while the project sleeps, lapsed sleep included | Refused: `YOLO_EM_SONO`. |
| `/bigtech:autopilot --wake --off` | Deletes the flag; the queue stays in its file. |

### What the hook answers

After each order, the hook adds a note to the session, in Portuguese. The skill checks it with the status reader and reports to you.

| Note | Meaning |
|---|---|
| `Ordem: <texto>. Resultado: aplicada.` | The flag was written or deleted. |
| `Fila devida: a sessão acordou; entregue a fila do eficacia antes de seguir (seção 2).` | An extra line after `Resultado: aplicada.`, when `--wake`, or `--on` from sleep, woke the project. The skill then delivers the queue. |
| `Ordem: <texto>. Resultado: sem mudança.` | Nothing to change, for example `--wake` with no sleep to end. |
| `Ordem: <texto>. Resultado: recusada (<código>). Nada foi gravado.` | The writer refused the order. |
| `Ordem: <texto>. Recusada (<código>): <motivo>. Nada foi gravado.` | The grammar check refused the order. |
| `Ordem: <texto>. Resultado: falhou (<motivo>). Nada foi confirmado no disco.` | An error. Check with `--status`. |
| `Ordem: <texto>. Somente leitura.` | The bare command or `--status`. |

Refusal codes:

| Code | When |
|---|---|
| `ORDEM_INVALIDA` | The command breaks the grammar: an unknown or repeated option, two spaces, a tab, a non-ASCII character, text after the options, `--status` with another option, or a name such as `/autopilotx`. |
| `ENVELOPE` | The prompt has more than one line, or a `<`. |
| `ANCORAGEM` | Wrong case, or a space after the slash, such as `/AUTOPILOT --on`. |
| `CONFIG_ILEGIVEL` | The settings file cannot be read, so the hook cannot tell whether the plugin is on. |
| `ORIGEM_NAO_HUMANA` | The session is not interactive, as with `claude -p`. |
| `PROVA_INCOMPLETA` | The plugin's scheduling guard is not registered, or the session ids of the prompt are not valid. |
| `SLEEP_YOLO_COMBINADO` | `--sleep` with `--yolo` in one order. |
| `SLEEP_WAKE_CONTRADITORIO` | `--sleep` with `--wake` in one order. |
| `YOLO_EM_SONO` | `--yolo` while the project sleeps, lapsed sleep included. |
| `ROOT_NOT_ALLOWED` | Outside git, the folder cannot hold a flag (see "Where it works"). |
| `DECISOES_AMBIGUO` | The project has two or more candidate decision logs in the same folder. Keep one and type the order again. |
| `EXISTENTE_INVALIDO` | An invalid file already sits at the flag path. Only `--off` can remove it, unless it belongs to another project. |
| `DIR_UNSAFE` | The flag folder is a link, is not a real folder, is not yours, or is not mode `0700`. |
| `ENTRADA_INVALIDA` | The config folder, the home folder or the queue path is not a canonical absolute path. |
| `PLUGIN_NAO_RESOLVIDO` | The plugin's identity and version cannot be read. |
| `PROJECT_UNRESOLVED` | The project root cannot be found from git, or the git state is unknown. |
| `VALIDACAO_ESCRITA` | The new file failed its check before taking its place. |
| `FALHA_IO` | A system call failed. This one is a failure, not a refusal: the note says `Resultado: falhou (FALHA_IO). Nada foi confirmado no disco.` Check with `--status`. |

On Windows, the hook answers `Autopilot não suportado nesta plataforma; nada foi gravado.` instead of a code.

### The banner

While a flag covers the project, the plugin's prompt hook adds one line, in Portuguese, to the session at every prompt you send:

```
Autopilot ligado há 5h. nível on. Regras: <path of protocolo.md>
Autopilot ligado há 5h. nível on. dormindo até 03:40. Regras: <path>
Autopilot ligado há 5h. nível yolo até 22:40. Regras: <path>
```

- The age reads `há menos de 1h` in the first hour, then whole hours, such as `há 5h` or `há 72h`; it never switches to days. If the start time cannot be read, it reads `há tempo desconhecido`.
- Times are local, `HH:MM`. After a lapsed window, the line shows `nível on` with no sleep or yolo part, and it does not say that the queue waits for `--wake`.
- In the live test of 19/12/2026, the line showed on screen at 3 of 3 prompts. `--status` remains the direct way to read the state.
- The path in the line is the protocol that the session follows at each level.

### Where the files live

| What | Where |
|---|---|
| Flag | `${CLAUDE_CONFIG_DIR:-$HOME/.claude}/autonomo/<slug>.json`, folder mode `0700`, file mode `0600` |
| Decision log | The project's own log, or `docs/decisoes_autopilot.md` |
| Queue | `${XDG_STATE_HOME:-$HOME/.local/state}/bigtech-eficacia/fila.md`, one file for the whole machine |

- **Slug.** The name of the project folder, with each character outside `A-Z`, `a-z`, `0-9`, `_` and `-` turned into `-`, the dashes at its start dropped and the rest cut to its first 48 characters; if nothing is left, the name is `proj`. Then come a dash and 8 hex digits of the SHA-256 of the project path. If the result starts with `oneshot-clean-`, it gets `p-` in front, so that no flag takes the name of a one-shot cleanup token. For example, `/work/proj` gives `proj-277ae841`.
- **Contents.** The flag records the order as you typed it, the level, the scopes, the windows, and the paths of the queue and of the log. It never leaves your machine.
- **Lifetime.** No age limit: the flag lasts until `--off`. Plugin updates keep it. Disabling the plugin suspends it; enabling it again revives it, and the banner shows it at the next prompt (this case is not yet tested live). To end it for good, use `--off` or, if it is refused, the terminal fallback in the `--off` section. Flags of version 1 are ignored.
- **Decision log.** The project's own log counts when its name, in lower case, is `decisoes`, `decisões`, `decision` or `decisions`, optionally followed by `_` or `-` and more letters, digits, `_` or `-`, then `.md`, with no run of four digits. For example: `decisoes.md`, `DECISOES.md`, `decisions.md` or `docs/decisoes_autopilot.md`; not `decisoes_2026.md` or `registro_decisoes.md`. Only `docs/` and the project root are searched, and `docs/` wins. With two candidates in the same folder, the order is refused (`DECISOES_AMBIGUO`). With none, the first decision creates `docs/decisoes_autopilot.md`.
- The log only grows. An entry is never edited, and a correction, a ratification or a revocation is a new entry that names the original. A session in a linked worktree records in the main worktree's log.

Each entry looks like this:

```markdown
### 2026-12-18 14:32 -0300 | <short title> | a ratificar
- Pergunta: <the question that would have gone to you>
- Opções: (1) <...> (2) <...> (3) <...>
- Escolha: <the chosen option>
- Por quê: <one or two sentences>
- Porta: mão única | mão dupla
- Custo de reverter: <what undoing it takes>
- Decidiu: <C-level agent>
- Fontes: <URL>, <URL>
```

Under yolo, an entry also has `Classe`, `Ação exata` and `Plano de reversão`.

### Where it works

- **In a git repository,** the flag covers the main worktree, every linked worktree and every subfolder. It does not cover a repository nested inside, a repository around it, or a submodule. Bare repositories and separate git dirs are not supported.
- **Outside git,** the flag covers the folder where you typed the order and its subfolders that are not inside a repository. Only `clean` applies there, and under yolo `force-push`, `history-rewrite` and `merge-main` drop out.
- **Folders refused outside git** (`ROOT_NOT_ALLOWED`): `/`; `HOME` and its ancestors; the config folder `${CLAUDE_CONFIG_DIR:-$HOME/.claude}` and anything inside it; and, outside `HOME`, `/etc`, `/usr`, `/var`, `/boot`, `/bin`, `/sbin`, `/lib`, `/lib32`, `/lib64`, `/proc`, `/sys`, `/dev`, `/run`, `/tmp`, `/opt`, `/srv`, `/mnt` and `/media`, with anything inside them.
- **A repository created later.** If you run `git init` in a flagged folder, the flag keeps only what needs no repository until you type `/bigtech:autopilot --on` again at the root.
- **Platforms.** Linux (WSL included) and macOS. On Windows, native or through Cygwin or MSYS, every order is refused, and no flag is active.
- **macOS.** Two spellings of the same folder with different letter case give two different flags.

### What protects you, and what does not

- **The flag grants no permission by itself.** Claude Code's permission system still decides. Without gates that read the flag, every action that needs your permission still needs it, and only how the session decides changes. While the project sleeps, those requests are denied and queued instead of shown. The plugin ships no gate that grants on the flag, and the `clean` scope needs a cleanup utility that is not part of the plugin either.
- **Deny rules always win.** A hook's allow never overrides a matching deny rule, and a matching ask rule still asks ([permissions docs](https://code.claude.com/docs/en/permissions)). No flag, level or skill lifts a deny rule.
- **Never, at any level.** Spending: every MCP tool outside a closed list of free tools, which are the read-only tools of GitHub and PubMed, and the Alexandria discovery and government search of Firecrawl. Dangerous commands: a fork bomb, `kill -9 -1`, `pkill -f`, `shutdown`, `reboot`, `poweroff`, `halt`, any write under `/etc` or `/boot`, `sudo`, `su`, `doas`, `pkexec`, `run0`, `dd` to `/dev/`, `mkfs`, `wipefs`, and a recursive removal (`rm -r` or `find -delete`) of `/`, `HOME`, an ancestor of `HOME` or the config folder. A pipe into a shell, such as `curl ... | sh`, is not on this list. Spending through a shell command, such as a paid cloud CLI, cannot be recognized by name.
- **The guard.** A plugin hook, `hooks/autopilot_guarda.py`, runs before every tool call, with a time limit of 10 s, and only denies. With or without a flag, it denies: the command sent through a tool or a schedule; terminal control, such as `tmux send-keys`, `xdotool` or `/dev/tty`; an interactive `claude` started by an agent; running the flag-writing scripts from outside; writes to the flag folder and to the plugin's cache; edits to your `settings.json` or `settings.local.json` (the user's; the project's do not count) that would turn the plugin off or remove its hooks; and, since version 2.4.1 also with the flag off, the common Bash forms that delete, move, overwrite or empty those two files, while `cp` and `install` of an ordinary file onto them, which restore a backup, stay free with the flag off. While a flag is active, it also denies the never classes above and any command it cannot parse. Its analysis is static and has declared limits, such as a path built in pieces across commands, a link, or another process of the same user; "The guard in detail", below, lists what it denies, what it reads as data or as code, and its declared limits. If the guard times out or fails to start, Claude Code lets the call through. See [SECURITY.md](https://github.com/petrinhu/bigtech_plugin/blob/main/SECURITY.md).
- **The windows** (8 h for yolo, 10 h for sleep) keep a high-risk level from staying on by oversight. `--on` has no window: remember `--off`.
- **The open gap.** The origin check is a best-effort defense. Until the measured test exists, an agent with a shell can obtain the autopilot, yolo included: through `claude -p` or another non-interactive form the check misses; through a `claude` with a terminal, opened by a path the guard does not recognize; or by writing the flag through a path that escapes the analysis, because the file is not signed. The author accepted this risk. Even then, the guard still denies dangerous commands and spending, within its limits, your deny rules still hold, and `legal` and `secret-key` stay with you. Measured only from inside an agent's shell: 3 of 3 refusals (ORIGEM_NAO_HUMANA); not yet repeated in a terminal outside an agent. Best-effort protection, not proof.

### The guard in detail

This section details four points of the guard that changed in version 2.4.1: your settings file, what it reads as data, what now counts as code, and the declared limits. The guard only denies: what it lets through still depends on your permissions.

**Your settings file.** The `settings.json` of your Claude Code configuration, in `${CLAUDE_CONFIG_DIR:-$HOME/.claude}`, is where the `enabledPlugins` key turns plugins on for your user. Even with the flag off, the guard denies the Bash forms below, which delete, move, overwrite or empty that file or the `settings.local.json` next to it, even when the command never names `enabledPlugins`. The settings of a project, such as the `.claude/settings.json` inside a repository, do not count. With the flag on, the guard already denied writes to these two files in version 2.4.0, within the limits of its analysis, and still does: the forms it did not cover, such as `perl -i`, `jq` piped into `sponge`, an interpreter's `open()` and `env -u FOO rm`, still pass (see "Declared limits", below).

With the flag off, these stay free:

- reading the file, with `cat`, `jq .` or `grep`;
- appending to it, with `>>` or `tee -a`, unless the text names `enabledPlugins` or the bigtech id: `echo '{"enabledPlugins":{}}' >> ~/.claude/settings.json` is still denied;
- copying it to a backup, `-t` included, such as `cp -t ~/bk ~/.claude/settings.json`;
- restoring a backup over it with `cp` or `install` from an ordinary file, such as `cp ~/backup.json ~/.claude/settings.json`;
- an ordinary edit through the Edit tool.

With the flag off, these are denied:

- `rm`, `unlink`, `shred`, `truncate` and `mv` with the file in any position, so moving it, even to a `.bak`, also counts;
- `dd` with `of=` on the file, `tee` without `-a`, and `sed -i` (or `--in-place`) on it, whatever the expression;
- a redirect that writes over the file without appending (`>`, `>|`, `&>` or `<>`) when the command carries no text the guard can check: another program's output (`jq . ~/backup.json >`), another file (`cat ~/backup.json >`), a variable or an expansion (`echo $X >`), or nothing (`: >`, `echo >`, `echo -n >`);
- text that the command itself writes over the file, through `echo`, `printf` or the body of a `cat` heredoc, when it is empty or only braces (`echo ''`, `echo '{}'`), a JSON object without the plugin key (`echo '{"a":1}'`), or text the guard cannot check: in `echo` and `printf`, text with `$`, a backtick, `*`, `?` or `[`, such as `echo '[]'`; in a heredoc body, text with `$` or a backtick;
- `cp` and `install` onto the file from a source that can be empty or that the guard cannot name: a file of `/dev` or `/proc`, such as `/dev/null` or `/proc/self/fd/0`; a process substitution, such as `<(true)`; or a name with `$`, a backtick or a glob, such as `cp $SRC`, `cp "$HOME/bk.json"` or `cp ~/bk*.json`;
- the body of a heredoc with an unquoted delimiter that deletes the file through `$(...)` or a backtick, because the shell runs it when it reads the body: `cat > notas.md <<EOF` with `$(rm ~/.claude/settings.json)` in the body. Without `$` or a backtick, the body of a `cat` with no option or argument, alone on its line, is data: `cat > notas.md <<EOF` with the line `rm ~/.claude/settings.json` in the body stays free.

The rule also applies inside `$(...)`, `{ ...; }` and `( ... )`, after `nice`, `timeout` or `command`, and with the file written as `~`, `"$HOME"` or `$CLAUDE_CONFIG_DIR`. It also applies to the text of a `bash -c`, a `sh -c` or an `eval`, as in `bash -c 'rm ~/.claude/settings.json'`, and there a redirect over the file is denied, as in `bash -c 'echo x > ~/.claude/settings.json'`, even though the same `echo x >` passes outside them (see "Declared limits").

**To restore a backup** with the flag off, use `cp` from an ordinary file, with the path written without `$`, a backtick or a glob, or run the command yourself in a terminal, outside the session.

**What it reads as data.** With or without a flag, the guard reads these cases as data, and they no longer get a command denied:

- a descriptor redirect, such as `2>&1`, `>&2`, `1>&2` or `2>&-`, which writes no file: `cd ~/.claude && ls 2>&1` is free, as `2>/dev/null` already was;
- a `>` inside single or double quotes, as in `awk 'NR>2'` or `grep "a>b"`, unless the quoted text can become a command, as in `bash -c '...'`, `eval "..."`, `xargs`, `find -exec` or `python3 -c`: there the `>` still counts, so `bash -c 'echo x > ~/.claude/settings.json'` is denied even with the flag off;
- in a command that writes something and has a `cd` the guard cannot follow, such as `cd $W`, the words `.claude`, `plugins` or `autonomo` as data of `echo`, `printf` or `grep`: the guard now checks by name only the words that look like a path, with a slash or starting with `~` or `$`, and the arguments of `cd`, `pushd` and `popd`; with `CDPATH` in the command, the whole text still counts;
- the stem `autonom` next to a substitution that the shell never runs, in single quotes or escaped by a backslash, such as `echo 'nota: $(autonom)' > notas.md`; a real substitution, such as `echo "$(echo autonom)" > notas.md`, is still denied;
- terminal words, such as `tmux send-keys`, inside the body of a heredoc with a quoted delimiter (`<<'EOF'`) received by commands that only consume text, such as `cat > src/foo.test.ts <<'EOF'` or `git commit -F - <<'EOF'`. The value of `-m` or `--message` of a `git commit` stays in the text that the terminal rule reads: a message that cites `tmux`, `screen` or `/dev/pts/N` can be denied, an accepted limit, as in 2.4.0. A TypeScript source (`.ts`, `.tsx`, `.mts` or `.cts`) now counts as a data file, as `.md`, `.txt` and `.json` already did, provided nothing else in the command runs a program, such as `npx vitest run` or `node x.ts`. The protected target never leaves the analysis, and the body of a heredoc with an unquoted delimiter is still analyzed;
- a read-only command over files of the plugin's cache (`plugins/cache/*/bigtech/`) with a quoted search pattern that has `|`, `;`, `&` or parentheses, such as `grep -n "^## \|^### "` followed by `| head -40`, when nothing in the command runs code, such as a shell, an `eval`, an interpreter or a command substitution; writes to the cache are still denied, and a separator outside quotes still splits the command;
- the body of a message to another session, in `SendMessage` and `CrossSessionMessage`: only the keys `message`, `text`, `body` and `summary`, because they are text delivered to another session, which runs nothing in this one. A message that only cites a path of the plugin's cache is free; the form of the `/autopilot` command in the body is still denied, and the recipient, the other fields and the scheduling tools (`CronCreate`, `ScheduleWakeup` and `RemoteTrigger`) are still checked as before;
- braces that are data, for the cap of 64 variants: with or without a flag, the guard denies a brace expansion with more than 64 variants, and it no longer counts a brace in single quotes, as in an `awk` program, the `${` of `${x:-d}`, a brace followed by a space, which opens a group or the body of a function, or a brace with an unquoted space before the `}`. In doubt, such as with an odd number of single quotes, `$'...'` or a quote that does not close, every brace still counts, and a real brace bomb, built to multiply into a huge number of words, is still denied.

When the quoting is ambiguous, for example with more than one line, a `<<`, `$'...'` quotes, a backslash before a quote or a comment, the guard hides nothing and reads the raw text: in doubt, the stricter reading wins.

**What now counts as code.** In the other direction, the guard now reads more parts of a command as code:

- the argument of an `eval`, which it reads like the body of a `bash -c`, and the process substitutions `<(...)` and `>(...)`, which it reads like a `$(...)`: `eval 'cd ~ && cd .claude && echo x > f'` is still denied, as in 2.4.0, also with `2>&1` or `| tee /dev/null` at the end;
- in a command that writes something, with or without a flag, the rule of the `cd` into the config now also looks inside the texts that the command runs: the content of `$(...)` and of backticks, the text after the `-c` of a shell or an interpreter, the argument of `eval`, and the body of a heredoc read by an interpreter, such as `python3 - <<'EOF'`. For this rule, the heredoc body of a text consumer, such as `cat` or `tee`, and a commit message stay data. In doubt, the rule denies: a nested `cd` the guard cannot model, with a variable, a glob, `$(...)`, a backtick, `~user` or `-`, as in `echo "$(cd $X; echo y > f)"`; nesting deeper or larger than its analysis allows; more than 32 substitutions in a text with a `cd`; and substitution markers without a pair, such as a backtick or a `$(` that does not close. Without a nested text, as in `cd src && cd .. && echo x > f`, a chain of `cd` is still judged by where it ends, as in 2.4.0.

With the flag on, the rule that denies writes to the config also checks the command with its braces expanded: a target hidden by braces, as in `echo x > ~/.c{la,}ude/f`, is now denied like the path written in full; in 2.4.0, it passed.

**Declared limits.** The analysis is static. With the flag off, these fall outside the settings rule and pass:

- plain text that is not a JSON object, such as `echo x > ~/.claude/settings.json`, which leaves the file without valid JSON, because the author decided that the rule denies only a JSON object written in the command;
- an object written without quotes around it, such as `echo {"a":1} > ~/.claude/settings.json`, which the shell hands over as `{a:1}`, a text that is not JSON;
- `echo` with an option and `printf` with a format, such as `echo -n '{}'` and `printf '%s' '{}'`;
- `>&` followed by the file name, such as `: >& ~/.claude/settings.json`, which writes like `&>`;
- the file written as a glob pattern, such as `settings.js*`, or kept in a variable, such as `F=~/.claude/settings.json; rm "$F"`;
- a prefix the guard does not unwrap, such as `sudo` or `doas`, with or without options, and an option whose value is not a number, such as `env -u NAME` or `timeout -s KILL`;
- other programs that write or delete, such as `find -delete`, `ln`, `rsync`, `perl -i`, `sponge` at the end of a pipe (`jq ... | sponge`) and an interpreter's `open()`, such as Python's;
- an operation on the whole config folder, such as `rm -r ~/.claude` or `mv ~/.claude ~/.claude.old`;
- the Write tool, which rewrites the whole file: with content that has neither `enabledPlugins` nor the bigtech id, such as `{}`, it is denied only when the current file has a `hooks` block and the new content drops it.

With the flag on, `: >&` is denied, but `perl -i`, `sponge` at the end of a pipe, an interpreter's `open()` and an option whose value is not a number, such as `env -u FOO rm` or `timeout -s KILL`, still pass. With or without a flag, a brace expansion by range, such as `echo {1..99999999}`, does not go through the cap of 64 variants and is not denied; this gap predates this version, and a test records it.

**Known false positives and accepted friction.** In this version, these ordinary commands are denied:

- a command that writes something and has a `cd` the guard cannot follow, such as `cd $W`, when it names a path with `.claude`, `plugins` or `autonomo`, even only to read it, such as `cat ~/.claude/plugins/bigtech/README.md`;
- an `echo` or a `git commit` message whose text has both `.claude` and `autonomo`, such as `git commit -m 'docs: a pasta .claude/autonomo guarda a bandeira'`, which the rule that protects the flag folder denies;
- a heredoc with an unquoted delimiter, read by a program other than a `cat` with no option or argument, whose body only has the line `rm ~/.claude/settings.json`, such as `tee notas.md <<EOF` or `cat -n > notas.md <<EOF`;
- by design, in a command that writes something and runs a nested text, such as `$(...)`, `bash -c` or `eval`, two or more `cd`, `pushd` or `popd`, counted across the command and its nested texts, with at least one relative argument, such as `bash -c 'cd src; cd ..; echo x > f'` or `cd src && echo "$(ls)" > f && cd ..`. A single `cd` that the guard models outside the config, or several with absolute paths outside it, stay free, and so does a chain without a write, such as `bash -c 'cd src; cd ..; make'`.

The general limits of the guard still hold, such as a path built in pieces across commands, a link, or another process of the same user: what the same user does to disguise a command, including nesting forms beyond the rules above, is a residual risk that the author accepted.

---

Page for plugin version 2.4.1. Last reviewed on 20/12/2026. Back to [Home](Home).

---

# Comandos e parâmetros

Esta página lista todos os comandos do plugin **bigtech**, com os parâmetros e exemplos. Se algum termo for novo, consulte o [Glossário](Glossario). Para o fluxo do dia a dia, veja [Uso no dia a dia](Uso).

## Como ler esta página

- Digite cada comando dentro do Claude Code: uma barra, o prefixo `bigtech:` e o nome, por exemplo `/bigtech:bigtech`. Com o prefixo, o comando chega ao plugin mesmo quando outra skill tem o mesmo nome.
- O que está entre colchetes é opcional. `a|b` quer dizer que você escolhe um dos valores.
- O texto entre aspas é o seu pedido, com as suas palavras.
- Seis comandos só rodam quando você os digita, e o Claude nunca os inicia sozinho: `/bigtech:dr-advogado`, `/bigtech:dr-medico-perito`, `/bigtech:dr-medico-psiquiatra`, `/bigtech:dr-medico-trabalho`, `/bigtech:learning-designer` e `/bigtech:autopilot`. Os outros dez também começam quando você descreve em palavras o que quer.

## Todos os comandos de relance

| Comando | Parâmetros |
|---|---|
| `/bigtech:bigtech` | `[caminho ou descrição]` `[--porte early\|scale\|bigtech]` `[--dispatch]` |
| `/bigtech:proj_software` | `[texto livre]` |
| `/bigtech:proj_jogo` | `[texto livre]` |
| `/bigtech:tab_pendencias` | `--create`, `--show`, `--main`, `--reorder`, `--add`, `--drain`, `--audit`, `--fix` ou `--add_tests_audit` |
| `/bigtech:visual-design-director` | `[pedido ou produto]` `[--modo ...]` `[--escopo ...]` `[--stack ...]` |
| `/bigtech:dr-advogado` | `[pedido]` `[--resumir]` `[--tarefa ...]` `[--area ...]` `[--arquivo ...]` |
| `/bigtech:dr-medico-perito` | `[pedido]` `[--resumir]` `[--tarefa ...]` `[--area ...]` `[--arquivo ...]` |
| `/bigtech:dr-medico-psiquiatra` | `[pedido]` `[--resumir]` `[--tarefa ...]` `[--arquivo ...]` |
| `/bigtech:dr-medico-trabalho` | `[pedido]` `[--resumir]` `[--tarefa ...]` `[--arquivo ...]` |
| `/bigtech:pericia-medica` | `[caso ou objetivo]` `[--med_only]` `[--objetivo ...]` `[--arquivo ...]` |
| `/bigtech:learning-designer` | `[tema ou pedido]` `[--faixa ...]` `[--tempo ...]` `[--formato ...]` |
| `/bigtech:suporte-linux` | `[texto livre]` |
| `/bigtech:watchcode` | `--on`, `--off`, `--status`, `pin` ou `unpin` |
| `/bigtech:autopilot` | `[--on\|--sleep\|--wake\|--awake\|--yolo\|--off\|--status]` |
| `/bigtech:manter_ligado` | `--on`, `--off`, `--status` ou `--limpar` |
| `/bigtech:eficacia` | `--gerente`, `--projeto`, `--sessao` ou `--status` |

Os valores de cada flag estão na seção do comando, abaixo.

## `/bigtech:bigtech`

Monta a constelação. O Cósimo, Chief of Staff, classifica o porte do projeto e devolve o mapa de ativação: quais C-levels e agentes ligar, e em quais fases.

```
/bigtech:bigtech ./meu-projeto
/bigtech:bigtech "app de reservas para uma academia, com pagamento online"
/bigtech:bigtech ./meu-projeto --porte early
/bigtech:bigtech ./meu-projeto --dispatch
```

- **Caminho ou descrição:** o projeto a classificar.
- **`--porte early|scale|bigtech`:** uma dica de porte. O Cósimo a confere com os sinais do projeto, como criticidade e complexidade, que pesam mais que o tamanho do time. O valor antigo `solo` vale como `early`, com um aviso.
- **`--dispatch`:** despacha os C-levels do mapa sem esperar a sua aprovação. Sem ele, a skill mostra o mapa e espera o seu sim.

Mais: [/bigtech:bigtech](Skill-bigtech).

## `/bigtech:proj_software`

Toca o ciclo de vida de software em 5 macrofases, com os agentes de engenharia por nível. Sem flags: o texto, se você der um, diz o que construir.

```
/bigtech:proj_software
/bigtech:proj_software "API de pagamentos com idempotência"
```

Mais: [/bigtech:proj_software](Skill-proj_software).

## `/bigtech:proj_jogo`

O par do `/bigtech:proj_software` para jogos, de game jam a AAA. Sem flags: o texto, se você der um, diz que jogo fazer.

```
/bigtech:proj_jogo
/bigtech:proj_jogo "jogo de plataforma 2D para uma game jam de fim de semana"
```

Mais: [/bigtech:proj_jogo](Skill-proj_jogo).

## `/bigtech:tab_pendencias`

Cria e mantém a tabela de pendências, o `TODO.md`, ordenada de cima para baixo na sequência que minimiza retrabalho. Dê uma opção por vez.

```
/bigtech:tab_pendencias --create
/bigtech:tab_pendencias --main
/bigtech:tab_pendencias --add
/bigtech:tab_pendencias --audit
```

| Opção | O que faz |
|---|---|
| `--create` | Monta o `TODO.md` com as 10 colunas, na ordem de execução. Numa tabela grande, um time de agentes a monta. |
| `--show` | Mostra a tabela inteira, com os itens feitos. |
| `--main` | Mostra só o que falta, na ordem. |
| `--reorder` | Reordena uma tabela que já existe, mantém os IDs e o status e drena a seção INBOX. |
| `--add` | Traz um item novo pelo fluxo de entrada: o agente julga, e um motor offline grava. |
| `--drain` | Trata a sobra da seção INBOX do `TODO.md`. Um item que pede julgamento é listado, nunca adivinhado. |
| `--audit` | Confere a estrutura do `TODO.md`, offline e só lendo. Código de saída 0 quer dizer nenhum achado, 1 um erro, 2 achados. |
| `--fix` | Aplica duas correções mecânicas: escapar pipes crus e remover fragmentos duplicados. Roda primeiro como simulação, depois aplica cada classe só com o seu sim, e exige o `TODO.md` sem mudanças fora de commit. |
| `--add_tests_audit` | Acrescenta os itens de teste e de auditoria que você escolher no catálogo e cria o `TESTES.md` e o `AUDITORIAS.md` se faltarem. |

Sem opção, a skill traduz as suas palavras numa opção: "o que falta" dá `--main`, "tabela completa" dá `--show`, "criar tabela" dá `--create`, "reordenar" dá `--reorder`, "acrescentar testes" dá `--add_tests_audit`, "auditar a tabela" dá `--audit` e "corrigir a tabela" dá `--fix`. Os motores por trás de `--add`, `--drain`, `--audit` e `--fix` são scripts com flags próprias; veja a página da skill.

Mais: [/bigtech:tab_pendencias](Skill-tab_pendencias).

## `/bigtech:visual-design-director`

Design visual de alta fidelidade, renderizado e conferido na tela.

```
/bigtech:visual-design-director "modernizar o painel de vendas"
/bigtech:visual-design-director "tela de login do app" --modo greenfield
/bigtech:visual-design-director "redesign do site" --escopo produto --stack web
```

- **`--modo redesign|greenfield`:** `redesign` para um produto que já existe; `greenfield` para um que ainda está no planejamento.
- **`--escopo tela|fluxo|produto`:** o tamanho do trabalho: uma tela, um fluxo ou o produto inteiro.
- **`--stack web|qt|desktop`:** a tecnologia em que a interface será construída.

Mais: [/bigtech:visual-design-director](Skill-visual-design-director).

## `/bigtech:dr-advogado`

Trabalho jurídico brasileiro: análise de processo, pesquisa com fonte, peças. Só roda quando você digita.

```
/bigtech:dr-advogado "resumir a ação de cobrança e calcular o prazo de contestação"
/bigtech:dr-advogado "explicar este processo" --resumir --arquivo caminho/dos/autos.pdf
/bigtech:dr-advogado "contestação" --tarefa peca --area civil
```

- **`--resumir`:** só um resumo em linguagem simples, sem parecer, tese ou peça.
- **`--tarefa resumo|analise|peca|pesquisa|tese|parecer|prazo`:** o tipo de trabalho: resumo, análise, peça, pesquisa, tese, parecer ou prazo.
- **`--area civil|penal|trabalhista|tributario|...`:** a área do direito. A lista é aberta.
- **`--arquivo <caminho>`:** o arquivo a ler, como os autos em PDF.

Mais: [/bigtech:dr-advogado](Skill-dr-advogado).

## `/bigtech:dr-medico-perito`

Perícia médica: laudos, nexo causal, dano e incapacidade. Só roda quando você digita.

```
/bigtech:dr-medico-perito "analisar o laudo que negou o benefício" --tarefa analise-laudo --area previdenciaria
/bigtech:dr-medico-perito "o que diz este laudo" --resumir --arquivo caminho/do/laudo.pdf
```

- **`--resumir`:** descreve o documento em linguagem simples, sem parecer, nexo, graduação ou crítica.
- **`--tarefa parecer|analise-laudo|quesitos|nexo|dano|impugnacao|pesquisa`:** parecer, análise de laudo, quesitos, nexo causal, dano, impugnação ou pesquisa.
- **`--area previdenciaria|erro-medico|trabalhista|psiquiatrica|legal|dpvat|...`:** a área pericial. A lista é aberta.
- **`--arquivo <caminho>`:** o arquivo a ler.

Mais: [/bigtech:dr-medico-perito](Skill-dr-medico-perito).

## `/bigtech:dr-medico-psiquiatra`

Psiquiatria forense: imputabilidade, capacidade civil, dano psíquico. Só roda quando você digita.

```
/bigtech:dr-medico-psiquiatra "avaliar a capacidade civil para a curatela" --tarefa capacidade-civil
/bigtech:dr-medico-psiquiatra "o que diz este laudo" --resumir --arquivo caminho/dos/autos.pdf
```

- **`--resumir`:** como acima.
- **`--tarefa imputabilidade|capacidade-civil|incapacidade-psiquica|dano-psiquico|burnout|eem|laudo|quesitos|impugnacao`:** imputabilidade, capacidade civil, incapacidade psíquica, dano psíquico, burnout, exame do estado mental (`eem`), laudo, quesitos ou impugnação.
- **`--arquivo <caminho>`:** o arquivo a ler.
- Não há `--area`.

Mais: [/bigtech:dr-medico-psiquiatra](Skill-dr-medico-psiquiatra).

## `/bigtech:dr-medico-trabalho`

Medicina do trabalho: nexo ocupacional, insalubridade, periculosidade. Só roda quando você digita.

```
/bigtech:dr-medico-trabalho "a tendinite tem nexo com a função de montador?" --tarefa nexo
/bigtech:dr-medico-trabalho "o que diz este LTCAT" --resumir --arquivo caminho/do/ltcat.pdf
```

- **`--resumir`:** como acima.
- **`--tarefa nexo|insalubridade|periculosidade|ler-dort|documento|quesitos|impugnacao|conformidade`:** nexo ocupacional, insalubridade, periculosidade, LER/DORT, documento, quesitos, impugnação ou conformidade.
- **`--arquivo <caminho>`:** o arquivo a ler, como um LTCAT.
- Não há `--area`.

Mais: [/bigtech:dr-medico-trabalho](Skill-dr-medico-trabalho).

## `/bigtech:pericia-medica`

Conduz um caso médico-jurídico com o quarteto de agentes médicos e jurídico, escolhidos pela natureza do caso.

```
/bigtech:pericia-medica "impugnar o laudo que negou o auxílio-doença" --objetivo impugnar-laudo
/bigtech:pericia-medica "avaliar se a LER tem nexo com o trabalho" --objetivo ler-dort --arquivo caminho/dos/autos.pdf
/bigtech:pericia-medica "caso de Burnout de uma professora" --med_only
```

- **`--med_only`:** entrega só a perícia médica. No fim, a skill oferece o advogado como passo opcional e só o chama com o seu sim.
- **`--objetivo`:** o objetivo do caso, um entre `impugnar-laudo`, `erro-medico-autor`, `defesa-medico`, `formular-quesitos`, `viabilidade`, `doenca-ocupacional`, `insalubridade`, `acidente-trabalho`, `ler-dort`, `imputabilidade`, `capacidade-civil`, `incapacidade-psiquica`, `dano-psiquico` e `burnout`.
- **`--arquivo <caminho>`:** o arquivo a ler.

Mais: [/bigtech:pericia-medica](Skill-pericia-medica).

## `/bigtech:learning-designer`

Design instrucional: aulas, atividades, quizzes e planos de curso. Só roda quando você digita.

```
/bigtech:learning-designer "frações para o 5º ano" --faixa crianca --tempo 50min --formato plano
/bigtech:learning-designer "segurança de senhas para funcionários" --faixa adulto --tempo 3h --formato roteiro
/bigtech:learning-designer "introdução à programação" --tempo 8sem --formato curriculo
```

- **`--faixa crianca|adolescente|adulto`:** o público: criança, adolescente ou adulto.
- **`--tempo`:** a duração, na forma `--tempo 50min|3h|8sem` (semanas).
- **`--formato`:** a entrega: `plano` (plano de aula), `sequencia` (sequência didática), `atividade` (atividade, jogo ou dinâmica), `avaliacao` (avaliação com rubrica), `roteiro` (roteiro de condução ao vivo), `relampago` (aula relâmpago) ou `curriculo` (currículo completo).

Mais: [/bigtech:learning-designer](Skill-learning-designer).

## `/bigtech:suporte-linux`

Suporte Linux interativo: detecta a distribuição primeiro e pergunta antes de cada comando. Sem flags: descreva o problema.

```
/bigtech:suporte-linux "o Wi-Fi cai toda vez que o notebook volta da suspensão"
```

Mais: [/bigtech:suporte-linux](Skill-suporte-linux).

## `/bigtech:watchcode`

Vigia crashes reais enquanto os agentes programam: coredumps, processos mortos por falta de memória, falhas da placa de vídeo e erros de disco. Só Linux com systemd.

```
/bigtech:watchcode --on
/bigtech:watchcode --status
/bigtech:watchcode --off
/bigtech:watchcode pin
/bigtech:watchcode unpin
```

- **`--on`:** liga a vigilância, e a sessão lê os achados a cada 2 minutos, mais ou menos.
- **`--status`:** mostra se o daemon está no ar; `[PINADO]` quer dizer que ele está fixado.
- **`--off`:** leitura final e resumo; o daemon desliga quando nenhuma outra sessão o usa.
- **`pin`:** mantém o daemon no ar mesmo sem sessão usando, por exemplo num build longo que pausa. Não tem forma com `--`.
- **`unpin`:** desfaz o `pin`. Se nenhuma sessão estiver registrada nessa hora, o daemon desliga na hora.
- A forma antiga sem `--` (`on`, `off`, `status`) continua aceita.

Mais: [/bigtech:watchcode](Skill-watchcode).

## `/bigtech:manter_ligado`

Mantém a conexão de dados com a tampa fechada e salva as sessões quando a bateria acaba. Só Linux com systemd --user; em outro sistema, falha com uma mensagem clara.

```
/bigtech:manter_ligado --on
/bigtech:manter_ligado --status
/bigtech:manter_ligado --off
/bigtech:manter_ligado --limpar
```

- **`--on`:** registra esta sessão e liga um guardião único, que impede a suspensão com a tampa fechada. Com 20% de bateria, ele avisa você; com 5%, salva o estado de todas as sessões registradas. Nunca desliga nem hiberna a máquina.
- **`--off`:** tira o registro desta sessão. O guardião só cai com o último `--off`.
- **`--status`:** mostra se está armado. É o padrão quando você não dá opção.
- **`--limpar`:** apaga os snapshots salvos. A skill pergunta antes.
- **`MEMO_HEADLESS=1`:** uma variável de ambiente, desligada por padrão. Quando ela está ligada no momento do `--on`, com 5% o guardião também roda `claude -p` com a skill `/memo_persistente`, que é opcional e não faz parte do plugin; cada chamada pode levar até 90 s. Sem essa skill, deixe a variável desligada.
- A forma antiga sem `--` continua aceita.
- A bateria é lida de `BAT1` e a fonte de `ACAD`. Numa máquina com outros nomes, como `BAT0` ou `AC`, o aviso de 20% e o salvamento de 5% não disparam.

Mais: [/bigtech:manter_ligado](Skill-manter_ligado).

## `/bigtech:eficacia`

Vigia as sessões e enfileira as perguntas enquanto você está fora.

```
/bigtech:eficacia --gerente
/bigtech:eficacia --projeto
/bigtech:eficacia --sessao
/bigtech:eficacia --sessao --status
/bigtech:eficacia --sessao --off
/bigtech:eficacia --status
```

- **`--gerente`:** esta sessão vira a gerente das outras. Confere o timer da vigia e oferece instalá-lo, só com o seu sim.
- **`--projeto`:** a sessão do projeto se gerencia. Antes de você sair, junta num lote só as perguntas que prevê; enquanto o projeto dorme, enfileira as perguntas novas e troca de trabalho.
- **`--sessao`:** um monitor dos agentes dentro desta sessão, para máquina sem o timer. Passa a cada 5 minutos, por até 7 dias, e morre com a sessão. Com o timer ligado, não começa e sugere o `--gerente`.
- **`--sessao --status`:** mostra o monitor: o prazo que resta, os agentes em voo e os comandos rodando.
- **`--sessao --off`:** desliga o monitor.
- **`--sessao --tick`:** a passada que o próprio ciclo envia a cada 5 minutos. Você não precisa digitá-la.
- **`--status`:** a disponibilidade e o tempo de espera de cada sessão nas últimas 24 h. É o padrão quando você não dá opção.
- A forma antiga sem `--` (`gerente`, `projeto`, `status`) continua aceita.
- O sono que enfileira as perguntas vem do `/bigtech:autopilot --sleep`, não desta skill.

### O script `vigia.sh` (terminal)

A skill traz um script sem modelo de IA, que você roda num terminal:

```
bash ~/.claude/plugins/cache/petrinhu/bigtech/<versão>/skills/eficacia/bin/vigia.sh status
```

Troque `<versão>` pela versão que o `claude plugin list` mostra para o `bigtech@petrinhu`.

| Subcomando | O que faz |
|---|---|
| `check [--dry-run]` | Uma passada pelas sessões. Com `--dry-run`, imprime e não grava nem avisa. |
| `status` | Disponibilidade e tempo em espera, pelo log das últimas 24 h. |
| `instalar [--intervalo MIN]` | Instala o timer `systemd --user` `bigtech-eficacia.timer`, a cada 5 minutos por padrão. |
| `remover` | Apaga o timer e o service. |
| `entregar` | Entrega e arquiva a fila inteira. |
| `entregar --projeto <raiz>` | Entrega só os itens daquela raiz de projeto. |
| `entregar --sem-projeto` | Entrega só os itens sem raiz, como os desvios da noite. |
| `registrar "<texto>"` | Acrescenta uma linha de decisão, com data, ao log de decisões do projeto. |
| `-h`, `--help`, `help` | Mostra a linha de uso. |

O `dormir` e o `acordar` saíram. Os dois terminam com código 2: o primeiro aponta o `/bigtech:autopilot --sleep`, e o segundo o `entregar --projeto <raiz>`.

Mais: [/bigtech:eficacia](Skill-eficacia).

## `/bigtech:autopilot`

### O que é

Uma chave de trabalho autônomo no projeto atual, que só você liga, digitando o comando. Enquanto ela vale, as escolhas reversíveis dentro do escopo pedido deixam de vir a você: o C-level do tema decide cada uma depois de pesquisar, e a sessão a anota no log de decisões do projeto, marcada `a ratificar`, antes de agir. Todo o resto continua vindo a você, por pergunta ou, enquanto o projeto dorme, pela fila: ações irreversíveis, gasto, atos jurídicos, credenciais e mudanças nas suas regras. No `--yolo`, seis classes irreversíveis também passam ao C-level, por 8 horas.

- **Quem decide.** Cada tema vai ao C-level dele: técnico ao Caetano (CTO), produto ao Capitolino (CPO), segurança ao Narciso (CISO), jurídico ao Cláudio (CLO) e custo ao Confúcio (CFO). Um tema que não cabe em nenhum, ou cabe em vários, vai ao Cósimo, Chief of Staff, que o encaminha. O C-level decide e escreve a ordem de serviço; um agente especialista faz o trabalho.
- **Como pesquisa.** Antes de cada decisão, o C-level procura como dois ou três projetos maduros resolvem o mesmo problema, o que a comunidade pede e a documentação oficial de cada ferramenta, com buscas genéricas, sem nome de projeto, caminho ou dado privado. Escolhe a opção mais completa dentro do escopo pedido, nunca uma de fora dele.
- **Quem grava o estado.** O estado é um arquivo de bandeira por projeto. Só o hook de prompt do plugin, `hooks/autopilot_cmd.py`, o grava, com um tempo limite de 30 s: nem a skill nem um agente. A skill relata o que o hook fez e define como a sessão trabalha em cada nível, pelo protocolo dela, `skills/autopilot/references/protocolo.md`.
- **Onde roda.** Em qualquer pasta, com ou sem git, só no Linux (WSL incluído) e no macOS, menos as pastas que ele recusa fora do git (`ROOT_NOT_ALLOWED`), como `/`, `HOME`, a pasta de config e `/etc`; veja "Onde vale".
- O comando substitui o antigo hook em linguagem natural `autonomo_nl.py`, que nunca fez parte do plugin; quem ainda o tem na config global fica com os dois até removê-lo.

### Como digitar

Digite o comando logo no começo do prompt:

```
/bigtech:autopilot --on
```

- O prompt começa com `/bigtech:autopilot` ou `/autopilot`, no primeiro caractere. Prefira o prefixo: a forma curta só chega a esta skill enquanto nenhuma outra usa o nome `autopilot`.
- Depois, zero ou mais opções entre `--on`, `--off`, `--sleep`, `--wake` (ou `--awake`), `--yolo` e `--status`, cada uma depois de exatamente um espaço.
- Uma linha só, só ASCII, sem nada depois das opções. Não repita opção; `--wake` e `--awake` contam como a mesma.
- Só você dá ordem. Um pedido em palavras, como "liga o autopilot", um prompt agendado ou em laço, uma notificação de tarefa, um evento de canal, o relatório de um subagente ou a mensagem de outra sessão nunca mudam a bandeira. O Claude nunca roda o comando sozinho.
- Com um espaço antes do comando, o prompt não é ordem: nada muda, e nenhuma recusa aparece.

Estes são recusados, e nada é gravado:

| Você digita | Resultado |
|---|---|
| `/AUTOPILOT --on` | `ANCORAGEM`: maiúsculas erradas. |
| `/bigtech:autopilot --on por favor` | `ORDEM_INVALIDA`: texto depois das opções. |
| `/bigtech:autopilot --on --on` | `ORDEM_INVALIDA`: opção repetida. |
| `/bigtech:autopilot --status --on` | `ORDEM_INVALIDA`: o `--status` só vale sozinho. |
| `/bigtech:autopilot` com dois espaços antes do `--on` | `ORDEM_INVALIDA`: dois espaços. |
| `/autopilotx --on` | `ORDEM_INVALIDA`: nome desconhecido. |

### A conferência de origem

Toda ordem que muda a bandeira, `--off` incluído, passa também por cinco conferências, nesta ordem. A primeira que falha recusa a ordem, e nada é gravado nem apagado.

1. O comando abre o prompt.
2. O prompt tem uma linha só e nenhum `<`, que é como chegam a notificação de tarefa, o evento de canal e a mensagem entre sessões (`ENVELOPE`).
3. A gramática acima (`ORDEM_INVALIDA`).
4. A sessão é interativa: o processo `claude` acima do hook roda sem `-p`, `--print` ou `--output-format`, e tem um terminal (`ORIGEM_NAO_HUMANA`).
5. A guarda de agenda do plugin está registrada no `hooks/hooks.json` dele (`PROVA_INCOMPLETA`).

Essas conferências reduzem o risco, mas não provam que foi você quem digitou a ordem. O Claude Code não diz ao hook de onde veio o prompt, e um prompt agendado chega igual a um digitado. No teste ao vivo de 19/12/2026, uma ordem digitada passou pela conferência 4. Ainda falta o teste medido de que a mesma ordem, enviada por um agente por `claude -p`, é recusada. Enquanto ele não existir, um agente que tenha shell pode obter o autopilot do projeto, yolo incluído. O comando sem opção e o `--status` não gravam nada, por isso as conferências 4 e 5 não valem para eles. Medição feita só de dentro do shell de um agente: 3 de 3 recusas (ORIGEM_NAO_HUMANA); ainda não repetida num terminal fora de agente. É proteção de melhor esforço, não prova.

### `--on`

```
/bigtech:autopilot --on
```

Liga o autopilot sem prazo: ele fica ligado até o `--off`. Grava os quatro escopos padrão:

| Escopo | Libera |
|---|---|
| `push` | Publicar commits em qualquer branch, a padrão incluída, sem apagar história do remoto: sem push forçado, sem apagar ref, sem mirror, sem prune. |
| `merge` | Merge numa branch que não seja a padrão. |
| `tag` | Criar e publicar uma tag nova ou uma release. Nunca mover nem apagar uma tag publicada. |
| `clean` | Só as remoções que um utilitário de limpeza de fora do plugin, `$HOME/.claude/hooks/autonomo_clean.py`, aceita. Sem esse utilitário, o `clean` não libera nada. |

- As branches padrão são `main`, `master` e a branch que o seu remoto marca como padrão.
- Um push na branch padrão conta como `push`, venha de qual branch vier. É uma brecha que o autor aceitou: um push fast-forward de uma branch de feature para a branch padrão, como `git push origin feat:main`, é um `push` comum, e a branch padrão recebe os commits dessa branch sem `merge-main` e sem yolo. Um push que não é fast-forward é `force-push`. Pelo protocolo, a sessão só faz push na branch padrão, merge ou tag quando o CI do projeto, ou o pré-CI quando não há CI na nuvem, está verde para a onda inteira.
- Instalação não ganha nada com o `--on`: valem as suas regras de permissão, que perguntam a você.
- Numa pasta sem git, só vale o `clean`.
- Digitar `--on` de novo volta os escopos aos quatro padrão.
- A partir do yolo, o `--on` encerra na hora a janela do yolo.
- A partir do sono, o `--on` acorda o projeto e volta os escopos ao padrão. Como no `--wake`, a nota acrescenta a linha `Fila devida`, e as perguntas que ficaram na fila durante o sono são entregues na hora.

### `--sleep`

```
/bigtech:autopilot --sleep
```

Por 10 horas, o projeto dorme: a sessão não para para perguntar nem espera resposta.

- As perguntas que ela faria, e os pedidos de permissão, vão para a fila, e a sessão passa a um trabalho que não dependa deles. Uma pergunta que só você pode responder fica na fila; a sessão nunca a decide.
- Três hooks da skill `eficacia` fazem valer isso, só nas sessões deste projeto: um nega a pergunta e a põe na fila, um nega o pedido de permissão e o põe na fila, e um bloqueia uma vez o fim do turno, para a sessão pegar o próximo item.
- Quando o próximo trabalho depende de uma resposta que falta, a sessão pega um item que não dependa dela. Se a escolha for reversível e o C-level a tiver escolhido, a sessão pode seguir a opção recomendada num branch próprio, sem merge. Se nada sobrar, ela para.
- Depois de 10 horas, a bandeira volta a valer como on, e a fila espera o `--wake`.
- Digitar `--sleep` de novo reinicia as 10 horas. A partir do yolo, encerra o yolo e começa o sono. Os escopos ficam como estavam.
- Se ainda não há bandeira, o `--sleep` cria uma com os quatro escopos padrão.

### `--wake` (ou `--awake`)

```
/bigtech:autopilot --wake
/bigtech:autopilot --awake
```

Acorda o projeto se ele dormia, mesmo depois de vencidas as 10 h. Só então a fila fica devida, e a nota do hook acrescenta esta linha:

```
Fila devida: a sessão acordou; entregue a fila do eficacia antes de seguir (seção 2).
```

Com essa linha, a skill entrega a fila:

1. Primeiro os itens deste projeto, depois os itens sem projeto, como os desvios da noite.
2. Cada pergunta pendente chega a você em lotes de até 4, com a opção recomendada primeiro. Um pedido de permissão bloqueado chega com duas ou três opções.
3. A skill lista as decisões de C-level ainda marcadas `a ratificar` no log de decisões: a decisão, a escolha, se a porta é de mão única e o custo de reverter.
4. As suas respostas viram ordens. Uma ratificação ou uma revogação vira uma entrada nova no log.

Os itens de outros projetos ficam na fila. Sem sono para encerrar, a nota diz `Resultado: sem mudança.`, e nada é entregue. No fim, a skill diz qual nível fica, por exemplo `O autopilot continua em --on.`

### `--yolo`

> **Aviso do autor, no original:**
>
> "o modo yolo existe por questões de liberdade mas é um modo altamente NÃO recomendado para uso e você ao usar fará sob sua conta e risco!"

```
/bigtech:autopilot --yolo
/bigtech:autopilot --wake --yolo
```

Por 8 horas, além dos escopos, a bandeira grava oito classes irreversíveis e libera seis delas:

| Classe | Cobre | No yolo |
|---|---|---|
| `force-push` | Push forçado, apagar ref, mirror ou prune em qualquer branch, a padrão incluída, e apagar a branch padrão. | liberada |
| `history-rewrite` | Reescrever commits publicados; mover, reapontar ou apagar uma tag publicada, o que também pede o escopo `tag`. | liberada |
| `data-delete` | Apagar dados que não se regeneram: arquivos fora da lista do utilitário de limpeza, trabalho fora de commit, linhas ou tabelas de banco, releases ou pacotes remotos, `gh repo delete` incluído. | liberada |
| `deploy-irreversible` | Mudança em produção sem volta, como mudança de schema de banco, rotação de chave ou mudança de login ou de permissão. | liberada |
| `merge-main` | Merge na branch padrão, local ou por pull request. | liberada |
| `install` | Baixar, instalar, remover ou atualizar pacote, biblioteca, ferramenta, extensão ou modelo. | liberada |
| `legal` | Ato com efeito jurídico em seu nome: protocolar, assinar ou enviar documento formal, aceitar termos. | fica com você |
| `secret-key` | Criar, rotacionar, revogar, enviar ou exportar credencial: tokens, chaves, segredos do repositório ou do CI. | fica com você |

- **Como cada ação acontece.** O C-level do tema decide depois de pesquisar e devolve a classe, a ação exata e um plano de reversão. A sessão grava a decisão no log antes de agir. Um agente especialista confere que a entrada está lá e executa. O resultado vira uma entrada nova. Um deploy irreversível ainda passa pelas sete fases do checklist de deploy, e uma fase que falha ou fica bloqueada o interrompe.
- **Continua proibido.** Gasto e comandos perigosos, como em todo nível. Uma regra de negação das suas configurações continua valendo.
- **Tempo.** É recusado enquanto o projeto dorme, sono vencido incluído (`YOLO_EM_SONO`): digite `--wake --yolo` numa ordem só. Digitar `--yolo` de novo com ele ligado reinicia as 8 horas. Depois de 8 horas, a bandeira volta a valer como on.
- **Fora do git,** saem `force-push`, `history-rewrite` e `merge-main`, e sobram três classes.
- **Permissões.** Com gates que leiam a bandeira, as ações das seis classes passam sem pedido de permissão. Sem eles, a bandeira não concede nada na camada de permissão, e valem as suas regras de permissão.
- Quando o hook grava o yolo, a nota dele mostra um aviso fixo:

```
ATENÇÃO: --yolo ligado até 22:40 (8 h). Libera as 6 classes irreversíveis; legal e secret-key continuam com o líder. Nunca: gasto e comandos perigosos. Modo altamente NÃO recomendado: você o usa sob sua conta e risco.
Com gates que leiam a flag, as ações das 6 classes passam sem pedido de permissão; sem eles, a flag não concede nada na camada de permissão e valem as suas regras de permissão.
Até o plugin provar que distingue a ordem digitada da enviada por `claude -p`, um agente que abra uma sessão `claude -p` neste repositório pode obter o yolo.
```

O horário, aqui 22:40, é o fim real da janela.

### `--off`

```
/bigtech:autopilot --off
```

Apaga a bandeira. A sessão volta às suas regras normais, e a skill relata `O autopilot está desligado.`

- O `--off` é uma ordem como as outras: você precisa digitá-lo, e ele passa pela mesma conferência de origem. Nem a skill nem um agente desligam o autopilot por você.
- Com outras opções, a ordem vale como `--off`. A exceção é o `--status`, que só vale sozinho.
- O `--wake --off` apaga a bandeira e deixa a fila no arquivo dela, a menos que você peça à sessão para entregá-la antes. Num terminal, o `vigia.sh entregar --projeto <raiz>` também a entrega.
- Se o `--off` for recusado, por exemplo com `ORIGEM_NAO_HUMANA`, desligue num terminal fora do Claude Code com `python3 "$HOME/.claude/hooks/autonomo_mode.py" off --projeto "<raiz principal>"`, que apaga só as bandeiras deste projeto, ou com `python3 "$HOME/.claude/hooks/autonomo_mode.py" off --tudo`, que apaga todas as bandeiras e todos os tokens de limpeza de uso único. A `<raiz principal>` é a pasta do worktree principal do projeto ou, fora do git, a pasta com a bandeira. Essa ferramenta fica fora do plugin. Sem ela, apague o arquivo da bandeira nesse terminal: o `--status` mostra o nome dele, e ele fica em `${CLAUDE_CONFIG_DIR:-$HOME/.claude}/autonomo/`.

### `--status`, ou sem opção

```
/bigtech:autopilot --status
/bigtech:autopilot
```

Mostra o estado e não grava nada. Não precisa de conferência de origem. Mostra:

- se uma bandeira cobre este projeto, e o nome do arquivo dela;
- o nível, se o projeto dorme, e os escopos; no yolo, as seis classes abertas, com `legal` e `secret-key` ainda com você;
- a idade da bandeira e o fim de cada janela aberta, na hora local, ou que a janela venceu;
- quantas perguntas e quantos pedidos de permissão esperam na fila, contados para a máquina inteira;
- as decisões ainda marcadas `a ratificar` no log.

Sem bandeira, a nota diz `Autopilot desligado neste repositório.` O `--status` só vale sozinho.

### Opções combinadas

Você pode digitar várias opções numa ordem só. As regras:

- O `--status` só vale sozinho (`ORDEM_INVALIDA`).
- O `--off` com qualquer outra opção vale como `--off`.
- O `--sleep` com o `--yolo` é recusado (`SLEEP_YOLO_COMBINADO`).
- O `--sleep` com o `--wake` é recusado por contradição (`SLEEP_WAKE_CONTRADITORIO`).
- As demais se aplicam na ordem `--on`, `--wake`, `--sleep`, `--yolo`. Se um passo é recusado, a ordem inteira é recusada. O arquivo é gravado uma vez só, com o estado final.

| Você digita | Resultado |
|---|---|
| `/bigtech:autopilot --wake --yolo` | Acorda o projeto e depois liga o yolo por 8 h. |
| `/bigtech:autopilot --on --sleep` | Liga com os quatro escopos e depois o projeto dorme por 10 h. |
| `/bigtech:autopilot --sleep --yolo` | Recusada: `SLEEP_YOLO_COMBINADO`. |
| `/bigtech:autopilot --sleep --wake` | Recusada: `SLEEP_WAKE_CONTRADITORIO`. |
| `/bigtech:autopilot --yolo`, com o projeto dormindo, sono vencido incluído | Recusada: `YOLO_EM_SONO`. |
| `/bigtech:autopilot --wake --off` | Apaga a bandeira; a fila fica no arquivo dela. |

### O que o hook responde

Depois de cada ordem, o hook acrescenta uma nota à sessão. A skill a confere com o leitor de estado e relata a você.

| Nota | Quer dizer |
|---|---|
| `Ordem: <texto>. Resultado: aplicada.` | A bandeira foi gravada ou apagada. |
| `Fila devida: a sessão acordou; entregue a fila do eficacia antes de seguir (seção 2).` | Uma linha a mais depois de `Resultado: aplicada.`, quando o `--wake`, ou o `--on` a partir do sono, acordou o projeto. A skill então entrega a fila. |
| `Ordem: <texto>. Resultado: sem mudança.` | Nada a mudar, por exemplo `--wake` sem sono para encerrar. |
| `Ordem: <texto>. Resultado: recusada (<código>). Nada foi gravado.` | O escritor recusou a ordem. |
| `Ordem: <texto>. Recusada (<código>): <motivo>. Nada foi gravado.` | A conferência da gramática recusou a ordem. |
| `Ordem: <texto>. Resultado: falhou (<motivo>). Nada foi confirmado no disco.` | Um erro. Confira com o `--status`. |
| `Ordem: <texto>. Somente leitura.` | O comando sem opção ou o `--status`. |

Códigos de recusa:

| Código | Quando |
|---|---|
| `ORDEM_INVALIDA` | O comando quebra a gramática: opção desconhecida ou repetida, dois espaços, um tab, um caractere fora do ASCII, texto depois das opções, `--status` com outra opção ou um nome como `/autopilotx`. |
| `ENVELOPE` | O prompt tem mais de uma linha, ou um `<`. |
| `ANCORAGEM` | Maiúsculas erradas, ou um espaço depois da barra, como em `/AUTOPILOT --on`. |
| `CONFIG_ILEGIVEL` | O arquivo de configurações não pode ser lido, então o hook não sabe se o plugin está ligado. |
| `ORIGEM_NAO_HUMANA` | A sessão não é interativa, como num `claude -p`. |
| `PROVA_INCOMPLETA` | A guarda de agenda do plugin não está registrada, ou os ids de sessão do prompt não são válidos. |
| `SLEEP_YOLO_COMBINADO` | `--sleep` com `--yolo` numa ordem só. |
| `SLEEP_WAKE_CONTRADITORIO` | `--sleep` com `--wake` numa ordem só. |
| `YOLO_EM_SONO` | `--yolo` com o projeto dormindo, sono vencido incluído. |
| `ROOT_NOT_ALLOWED` | Fora do git, a pasta não pode ter bandeira (veja "Onde vale"). |
| `DECISOES_AMBIGUO` | O projeto tem dois ou mais logs de decisões candidatos na mesma pasta. Fique com um e digite a ordem de novo. |
| `EXISTENTE_INVALIDO` | Já há um arquivo inválido no caminho da bandeira. Só o `--off` o remove, a menos que ele seja de outro projeto. |
| `DIR_UNSAFE` | A pasta das bandeiras é um link, não é uma pasta de verdade, não é sua ou não tem modo `0700`. |
| `ENTRADA_INVALIDA` | A pasta de config, a pasta pessoal ou o caminho da fila não é um caminho absoluto canônico. |
| `PLUGIN_NAO_RESOLVIDO` | Não dá para ler a identidade e a versão do plugin. |
| `PROJECT_UNRESOLVED` | Não dá para achar a raiz do projeto pelo git, ou o estado do git é desconhecido. |
| `VALIDACAO_ESCRITA` | O arquivo novo falhou na conferência antes de tomar o lugar. |
| `FALHA_IO` | Uma chamada de sistema falhou. Este código é de falha, não de recusa: a nota diz `Resultado: falhou (FALHA_IO). Nada foi confirmado no disco.` Confira com o `--status`. |

No Windows, o hook responde `Autopilot não suportado nesta plataforma; nada foi gravado.` em vez de um código.

### O banner

Enquanto uma bandeira vale para o projeto, o hook de prompt do plugin acrescenta à sessão uma linha a cada prompt seu:

```
Autopilot ligado há 5h. nível on. Regras: <caminho do protocolo.md>
Autopilot ligado há 5h. nível on. dormindo até 03:40. Regras: <caminho>
Autopilot ligado há 5h. nível yolo até 22:40. Regras: <caminho>
```

- A idade aparece como `há menos de 1h` na primeira hora, depois em horas inteiras, como `há 5h` ou `há 72h`; nunca passa para dias. Se a hora de início não puder ser lida, aparece `há tempo desconhecido`.
- Os horários são locais, `HH:MM`. Depois de uma janela vencida, a linha mostra `nível on` sem a parte do sono ou do yolo, e não diz que a fila espera o `--wake`.
- No teste ao vivo de 19/12/2026, a linha apareceu na tela em 3 de 3 prompts. O `--status` continua sendo a forma direta de ler o estado.
- O caminho da linha é o protocolo que a sessão segue em cada nível.

### Onde ficam os arquivos

| O quê | Onde |
|---|---|
| Bandeira | `${CLAUDE_CONFIG_DIR:-$HOME/.claude}/autonomo/<slug>.json`, pasta com modo `0700`, arquivo com modo `0600` |
| Log de decisões | O log do próprio projeto, ou `docs/decisoes_autopilot.md` |
| Fila | `${XDG_STATE_HOME:-$HOME/.local/state}/bigtech-eficacia/fila.md`, um arquivo só para a máquina inteira |

- **Slug.** O nome da pasta do projeto, com cada caractere fora de `A-Z`, `a-z`, `0-9`, `_` e `-` trocado por `-`, sem os hífens do começo e cortado nos primeiros 48 caracteres; se nada sobrar, o nome vira `proj`. Depois vêm um hífen e 8 dígitos hexadecimais do SHA-256 do caminho do projeto. Se o resultado começar com `oneshot-clean-`, ganha `p-` na frente, para que nenhuma bandeira tome o nome de um token de limpeza de uso único. Por exemplo, `/work/proj` dá `proj-277ae841`.
- **Conteúdo.** A bandeira guarda a ordem como você a digitou, o nível, os escopos, as janelas e os caminhos da fila e do log. Ela não sai da sua máquina.
- **Duração.** Sem prazo de idade: a bandeira vale até o `--off`. As atualizações do plugin a mantêm. Desabilitar o plugin a suspende; habilitá-lo de novo a revive, e o banner a mostra no prompt seguinte (caso ainda não testado ao vivo). Para encerrá-la de vez, use o `--off` ou, se ele for recusado, a saída pelo terminal da seção do `--off`. As bandeiras da versão 1 são ignoradas.
- **Log de decisões.** O log do próprio projeto conta quando o nome dele, em minúsculas, é `decisoes`, `decisões`, `decision` ou `decisions`, seguido ou não de `_` ou `-` e mais letras, dígitos, `_` ou `-`, e depois `.md`, sem uma sequência de quatro dígitos. Por exemplo: `decisoes.md`, `DECISOES.md`, `decisions.md` ou `docs/decisoes_autopilot.md`; não `decisoes_2026.md` nem `registro_decisoes.md`. Só a pasta `docs/` e a raiz do projeto entram na busca, e a `docs/` vence. Com dois candidatos na mesma pasta, a ordem é recusada (`DECISOES_AMBIGUO`). Sem nenhum, a primeira decisão cria o `docs/decisoes_autopilot.md`.
- O log só cresce. Uma entrada nunca é editada, e uma correção, ratificação ou revogação é uma entrada nova que cita a original. Uma sessão num worktree ligado anota no log do worktree principal.

Cada entrada tem esta forma:

```markdown
### 2026-12-18 14:32 -0300 | <título curto> | a ratificar
- Pergunta: <a pergunta que teria ido a você>
- Opções: (1) <...> (2) <...> (3) <...>
- Escolha: <a opção escolhida>
- Por quê: <uma ou duas frases>
- Porta: mão única | mão dupla
- Custo de reverter: <o que desfazer exige>
- Decidiu: <agente C-level>
- Fontes: <URL>, <URL>
```

No yolo, a entrada tem também `Classe`, `Ação exata` e `Plano de reversão`.

### Onde vale

- **Num repositório git,** a bandeira cobre o worktree principal, cada worktree ligado e cada subpasta. Não cobre um repositório aninhado, o repositório de fora nem um submódulo. Repositório bare e git dir separado não são suportados.
- **Fora do git,** a bandeira cobre a pasta onde você digitou a ordem e as subpastas que não estão dentro de um repositório. Ali só vale o `clean`, e no yolo saem `force-push`, `history-rewrite` e `merge-main`.
- **Pastas recusadas fora do git** (`ROOT_NOT_ALLOWED`): `/`; `HOME` e os ancestrais dele; a pasta de config `${CLAUDE_CONFIG_DIR:-$HOME/.claude}` e tudo dentro dela; e, fora de `HOME`, `/etc`, `/usr`, `/var`, `/boot`, `/bin`, `/sbin`, `/lib`, `/lib32`, `/lib64`, `/proc`, `/sys`, `/dev`, `/run`, `/tmp`, `/opt`, `/srv`, `/mnt` e `/media`, com tudo dentro delas.
- **Um repositório criado depois.** Se você rodar `git init` numa pasta com bandeira, a bandeira fica só com o que não precisa de repositório até você digitar `/bigtech:autopilot --on` de novo na raiz.
- **Plataformas.** Linux (WSL incluído) e macOS. No Windows, nativo ou por Cygwin ou MSYS, toda ordem é recusada, e nenhuma bandeira vale.
- **macOS.** Duas grafias da mesma pasta, com maiúsculas diferentes, dão duas bandeiras diferentes.

### O que protege você, e o que não protege

- **A bandeira não concede permissão sozinha.** Quem decide continua sendo o sistema de permissões do Claude Code. Sem gates que leiam a bandeira, toda ação que pede a sua permissão continua pedindo, e muda só como a sessão decide. Enquanto o projeto dorme, esses pedidos são negados e vão para a fila, em vez de aparecer. O plugin não traz nenhum gate que conceda pela bandeira, e o escopo `clean` depende de um utilitário de limpeza que também não faz parte dele.
- **A regra de negação sempre vence.** O allow de um hook nunca passa por cima de uma regra de negação que case, e uma regra de pergunta que case continua perguntando ([documentação de permissões](https://code.claude.com/docs/en/permissions)). Nenhuma bandeira, nível ou skill levanta uma regra de negação.
- **Nunca, em nenhum nível.** Gasto: toda ferramenta MCP fora de uma lista fechada de ferramentas gratuitas, que são as de leitura do GitHub e do PubMed, e a descoberta do Alexandria e a busca de governo do Firecrawl. Comandos perigosos: fork bomb, `kill -9 -1`, `pkill -f`, `shutdown`, `reboot`, `poweroff`, `halt`, qualquer escrita em `/etc` ou `/boot`, `sudo`, `su`, `doas`, `pkexec`, `run0`, `dd` em `/dev/`, `mkfs`, `wipefs` e a remoção recursiva (`rm -r` ou `find -delete`) de `/`, de `HOME`, de um ancestral de `HOME` ou da pasta de config. Um pipe para um shell, como `curl ... | sh`, não está nessa lista. Gasto por um comando do shell, como uma CLI de nuvem paga, não dá para reconhecer pelo nome.
- **A guarda.** Um hook do plugin, `hooks/autopilot_guarda.py`, roda antes de cada chamada de ferramenta, com um tempo limite de 10 s, e só nega. Com ou sem bandeira, nega: o comando enviado por ferramenta ou por agenda; o controle de terminal, como `tmux send-keys`, `xdotool` ou `/dev/tty`; um `claude` interativo aberto por um agente; rodar por fora os scripts que gravam bandeira; a escrita na pasta de bandeiras e no cache do plugin; a edição do seu `settings.json` ou `settings.local.json` (os do usuário; os do projeto não contam) que desligue o plugin ou tire o registro dos hooks; e, desde a versão 2.4.1 também com a bandeira desligada, as formas comuns do Bash que apagam, movem, sobrescrevem ou esvaziam esses dois arquivos, enquanto o `cp` e o `install` de um arquivo comum por cima deles, que restauram um backup, seguem livres com a bandeira desligada. Com a bandeira ativa, nega também as classes do "nunca" acima e todo comando que ela não consegue analisar. A análise dela é estática e tem limites declarados, como um caminho montado aos pedaços em vários comandos, um link ou outro processo do mesmo usuário; a seção "A guarda em detalhe", mais abaixo, lista o que ela nega, o que ela lê como dado ou como código e os limites declarados dela. Se a guarda estoura o tempo ou não consegue iniciar, o Claude Code deixa a chamada seguir. Veja o [SECURITY.md](https://github.com/petrinhu/bigtech_plugin/blob/main/SECURITY.md).
- **As janelas** (8 h no yolo, 10 h no sono) impedem que um nível de risco alto fique ligado por esquecimento. O `--on` não tem janela: lembre do `--off`.
- **A brecha aberta.** A conferência de origem é um esforço de defesa. Enquanto o teste medido não existir, um agente com shell pode obter o autopilot, yolo incluído: por um `claude -p` ou outra forma não interativa que a conferência deixe passar; por um `claude` com terminal, aberto por um caminho que a guarda não reconheça; ou gravando a bandeira por um caminho que escape da análise, porque o arquivo não é assinado. O autor aceitou esse risco. Mesmo assim, a guarda continua negando os comandos perigosos e o gasto, dentro dos limites dela, as suas regras de negação continuam valendo, e `legal` e `secret-key` continuam com você. Medição feita só de dentro do shell de um agente: 3 de 3 recusas (ORIGEM_NAO_HUMANA); ainda não repetida num terminal fora de agente. É proteção de melhor esforço, não prova.

### A guarda em detalhe

Esta seção detalha quatro pontos da guarda que mudaram na versão 2.4.1: o seu arquivo de settings, o que ela lê como dado, o que passa a contar como código e os limites declarados. A guarda só nega: o que ela deixa passar ainda depende das suas permissões.

**O seu arquivo de settings.** O `settings.json` da sua config do Claude Code, em `${CLAUDE_CONFIG_DIR:-$HOME/.claude}`, é onde a chave `enabledPlugins` liga os plugins para o seu usuário. Mesmo com a bandeira desligada, a guarda nega as formas do Bash abaixo, que apagam, movem, sobrescrevem ou esvaziam esse arquivo ou o `settings.local.json` ao lado dele, mesmo quando o comando não cita o `enabledPlugins`. Os settings de um projeto, como o `.claude/settings.json` dentro de um repositório, não contam. Com a bandeira ativa, a guarda já negava, na versão 2.4.0, a escrita nesses dois arquivos dentro dos limites da análise dela, e continua negando: as formas que ela não cobria, como o `perl -i`, o `jq` ligado por pipe ao `sponge`, o `open()` de um interpretador e o `env -u FOO rm`, seguem passando (veja "Limites declarados", mais abaixo).

Com a bandeira desligada, seguem livres:

- ler o arquivo, com `cat`, `jq .` ou `grep`;
- acrescentar a ele, com `>>` ou `tee -a`, salvo quando o texto cita o `enabledPlugins` ou o id do bigtech: `echo '{"enabledPlugins":{}}' >> ~/.claude/settings.json` segue negado;
- copiá-lo para um backup, inclusive com `-t`, como `cp -t ~/bk ~/.claude/settings.json`;
- restaurar um backup por cima dele com o `cp` ou o `install` de um arquivo comum, como `cp ~/backup.json ~/.claude/settings.json`;
- a edição comum pela ferramenta Edit.

Com a bandeira desligada, são negados:

- o `rm`, o `unlink`, o `shred`, o `truncate` e o `mv` com o arquivo em qualquer posição, então movê-lo, mesmo para um `.bak`, também conta;
- o `dd` com `of=` no arquivo, o `tee` sem `-a` e o `sed -i` (ou `--in-place`) sobre ele, qualquer que seja a expressão;
- o redirecionamento que grava por cima do arquivo, sem acrescentar (`>`, `>|`, `&>` ou `<>`), quando o comando não traz um texto que a guarda consiga conferir: a saída de outro programa (`jq . ~/backup.json >`), outro arquivo (`cat ~/backup.json >`), uma variável ou uma expansão (`echo $X >`) ou nada (`: >`, `echo >`, `echo -n >`);
- o texto que o próprio comando grava por cima do arquivo, por `echo`, `printf` ou o corpo de um heredoc de `cat`, quando é vazio ou só de chaves (`echo ''`, `echo '{}'`), um objeto JSON sem a chave do plugin (`echo '{"a":1}'`) ou um texto que a guarda não consegue conferir: no `echo` e no `printf`, o que tem `$`, crase, `*`, `?` ou `[`, como `echo '[]'`; no corpo do heredoc, o que tem `$` ou crase;
- o `cp` e o `install` por cima do arquivo com uma origem que pode ser vazia ou que a guarda não consegue nomear: um arquivo de `/dev` ou de `/proc`, como `/dev/null` ou `/proc/self/fd/0`; uma substituição de processo, como `<(true)`; ou um nome com `$`, crase ou glob, como `cp $SRC`, `cp "$HOME/bk.json"` ou `cp ~/bk*.json`;
- o corpo de um heredoc sem aspas no delimitador que apaga o arquivo por `$(...)` ou crase, porque o shell o roda ao ler o corpo: `cat > notas.md <<EOF` com `$(rm ~/.claude/settings.json)` no corpo. Sem `$` nem crase, o corpo de um `cat` sem opção nem argumento, sozinho na linha, é dado: `cat > notas.md <<EOF` com a linha `rm ~/.claude/settings.json` no corpo segue livre.

A regra vale também dentro de `$(...)`, de `{ ...; }` e de `( ... )`, depois de `nice`, `timeout` ou `command`, e com o arquivo escrito por `~`, `"$HOME"` ou `$CLAUDE_CONFIG_DIR`. Ela vale também no texto de um `bash -c`, de um `sh -c` ou de um `eval`, como em `bash -c 'rm ~/.claude/settings.json'`, e ali o redirecionamento por cima do arquivo é negado, como em `bash -c 'echo x > ~/.claude/settings.json'`, mesmo que o mesmo `echo x >` passe fora deles (veja "Limites declarados").

**Para restaurar um backup** com a bandeira desligada, use o `cp` de um arquivo comum, com o caminho escrito sem `$`, crase nem glob, ou rode o comando você mesmo num terminal, fora da sessão.

**O que ela lê como dado.** Com ou sem bandeira, a guarda lê estes casos como dado, e eles deixam de fazer um comando ser negado:

- o redirecionamento de descritor, como `2>&1`, `>&2`, `1>&2` ou `2>&-`, que não grava arquivo: `cd ~/.claude && ls 2>&1` segue livre, como já seguia o `2>/dev/null`;
- o `>` dentro de aspas simples ou duplas, como em `awk 'NR>2'` ou `grep "a>b"`, salvo quando o texto citado pode virar comando, como em `bash -c '...'`, `eval "..."`, `xargs`, `find -exec` ou `python3 -c`: ali o `>` segue contando, e por isso `bash -c 'echo x > ~/.claude/settings.json'` é negado mesmo com a bandeira desligada;
- num comando que grava algo e tem um `cd` que a guarda não consegue seguir, como `cd $W`, as palavras `.claude`, `plugins` ou `autonomo` como dado de `echo`, `printf` ou `grep`: a guarda passa a conferir pelo nome só as palavras com cara de caminho, com barra ou começadas por `~` ou `$`, e os argumentos de `cd`, `pushd` e `popd`; com `CDPATH` no comando, o texto inteiro ainda conta;
- o radical `autonom` ao lado de uma substituição que o shell nunca roda, entre aspas simples ou escapada por barra invertida, como `echo 'nota: $(autonom)' > notas.md`; a substituição real, como `echo "$(echo autonom)" > notas.md`, segue negada;
- as palavras de terminal, como `tmux send-keys`, dentro do corpo de um heredoc com aspas no delimitador (`<<'EOF'`) recebido por comandos que só consomem texto, como `cat > src/foo.test.ts <<'EOF'` ou `git commit -F - <<'EOF'`. O valor de `-m` ou `--message` de um `git commit` segue no texto que a regra de terminal lê, sem sair dele: uma mensagem que cita `tmux`, `screen` ou `/dev/pts/N` pode ser negada, limite aceito, como na 2.4.0. Uma fonte TypeScript (`.ts`, `.tsx`, `.mts` ou `.cts`) passa a contar como arquivo de dado, como já contavam o `.md`, o `.txt` e o `.json`, desde que nada no resto do comando rode um programa, como `npx vitest run` ou `node x.ts`. O alvo protegido nunca sai da análise, e o corpo de um heredoc sem aspas no delimitador segue analisado;
- um comando só de leitura sobre arquivos do cache do plugin (`plugins/cache/*/bigtech/`) com um padrão de busca entre aspas que traz `|`, `;`, `&` ou parênteses, como um `grep -n "^## \|^### "` seguido de `| head -40`, quando nada no comando executa código, como um shell, um `eval`, um interpretador ou uma substituição de comando; a escrita no cache segue negada, e o separador sem aspas segue partindo o comando;
- o corpo de uma mensagem para outra sessão, no `SendMessage` e no `CrossSessionMessage`: só as chaves `message`, `text`, `body` e `summary`, porque são texto entregue a outra sessão, que não roda nada nesta. A mensagem que só cita um caminho do cache do plugin segue livre; a forma do comando `/autopilot` no corpo segue negada, e o destinatário, os outros campos e as ferramentas de agenda (`CronCreate`, `ScheduleWakeup` e `RemoteTrigger`) seguem conferidos como antes;
- as chaves que são dado, no teto de 64 variantes: com ou sem bandeira, a guarda nega a expansão de chaves com mais de 64 variantes, e deixa de contar a chave entre aspas simples, como num programa `awk`, o `${` de `${x:-d}`, a chave seguida de espaço, que abre um grupo ou o corpo de uma função, e a chave com espaço sem aspas antes do `}`. Na dúvida, como com aspas simples ímpares, `$'...'` ou uma aspa que não fecha, toda chave segue contando, e uma bomba de chaves de verdade, feita para se multiplicar num número enorme de palavras, segue negada.

Quando as aspas são ambíguas, por exemplo com mais de uma linha, um `<<`, aspas `$'...'`, uma barra invertida antes de aspas ou um comentário, a guarda não esconde nada e lê o texto cru: na dúvida, vale a leitura mais estrita.

**O que passa a contar como código.** Na outra direção, a guarda passa a ler mais partes do comando como código:

- o argumento de um `eval`, que ela lê como o corpo de um `bash -c`, e as substituições de processo `<(...)` e `>(...)`, que ela lê como um `$(...)`: `eval 'cd ~ && cd .claude && echo x > f'` segue negado, como na 2.4.0, também com `2>&1` ou `| tee /dev/null` no fim;
- num comando que grava algo, com ou sem bandeira, a regra do `cd` para a config passa a olhar também dentro dos textos que o comando executa: o conteúdo de `$(...)` e de crases, o texto depois do `-c` de um shell ou de um interpretador, o argumento de `eval` e o corpo de heredoc lido por um interpretador, como `python3 - <<'EOF'`. Nessa regra, o corpo de heredoc de um consumidor de texto, como `cat` ou `tee`, e a mensagem de commit seguem como dado. Na dúvida, a regra nega: o `cd` aninhado que a guarda não consegue modelar, com variável, glob, `$(...)`, crase, `~usuário` ou `-`, como em `echo "$(cd $X; echo y > f)"`; o aninhamento mais fundo ou maior do que a análise dela permite; mais de 32 substituições num texto com `cd`; e os marcadores de substituição sem par, como uma crase ou um `$(` que não fecha. Sem texto aninhado, como em `cd src && cd .. && echo x > f`, a cadeia de `cd` segue julgada pelo destino, como na 2.4.0.

Com a bandeira ativa, a regra que nega a escrita na config passa a conferir também o comando com as chaves expandidas: o alvo escondido por chaves, como em `echo x > ~/.c{la,}ude/f`, passa a ser negado como o caminho escrito por inteiro; na 2.4.0, ele passava.

**Limites declarados.** A análise é estática. Com a bandeira desligada, ficam fora do alcance da regra do settings e passam:

- o texto comum que não é objeto JSON, como `echo x > ~/.claude/settings.json`, que deixa o arquivo sem JSON válido, porque o autor decidiu que a regra nega só o objeto JSON escrito no comando;
- o objeto escrito sem aspas em volta, como `echo {"a":1} > ~/.claude/settings.json`, que o shell entrega como `{a:1}`, um texto que não é JSON;
- o `echo` com opção e o `printf` com formato, como `echo -n '{}'` e `printf '%s' '{}'`;
- o `>&` seguido do nome do arquivo, como `: >& ~/.claude/settings.json`, que grava como o `&>`;
- o arquivo escrito por um padrão de glob, como `settings.js*`, ou guardado numa variável, como `F=~/.claude/settings.json; rm "$F"`;
- um prefixo que a guarda não desembrulha, como `sudo` ou `doas`, com ou sem opções, e uma opção com valor que não é número, como `env -u NOME` ou `timeout -s KILL`;
- outros programas que gravam ou apagam, como `find -delete`, `ln`, `rsync`, `perl -i`, o `sponge` no fim de um pipe (`jq ... | sponge`) e o `open()` de um interpretador, como o do Python;
- a operação sobre a pasta da config inteira, como `rm -r ~/.claude` ou `mv ~/.claude ~/.claude.old`;
- a ferramenta Write, que regrava o arquivo inteiro: com um conteúdo sem o `enabledPlugins` e sem o id do bigtech, como `{}`, ela só é negada quando o arquivo atual tem um bloco `hooks` e o conteúdo novo o tira.

Com a bandeira ativa, o `: >&` é negado, mas seguem passando o `perl -i`, o `sponge` no fim de um pipe, o `open()` de um interpretador e a opção com valor que não é número, como `env -u FOO rm` ou `timeout -s KILL`. Com ou sem bandeira, a expansão de chaves por intervalo, como `echo {1..99999999}`, não passa pelo teto de 64 variantes e não é negada; essa lacuna é anterior a esta versão, e um teste a registra.

**Falsos positivos conhecidos e atrito aceito.** Nesta versão, estes comandos comuns são negados:

- o comando que grava algo e tem um `cd` que a guarda não segue, como `cd $W`, quando cita um caminho com `.claude`, `plugins` ou `autonomo`, mesmo que só para lê-lo, como `cat ~/.claude/plugins/bigtech/README.md`;
- o `echo` ou a mensagem de `git commit` cujo texto traga ao mesmo tempo `.claude` e `autonomo`, como `git commit -m 'docs: a pasta .claude/autonomo guarda a bandeira'`, que a regra que protege a pasta de bandeiras nega;
- o heredoc sem aspas no delimitador lido por outro programa que não um `cat` sem opção nem argumento, cujo corpo só traz a linha `rm ~/.claude/settings.json`, como `tee notas.md <<EOF` ou `cat -n > notas.md <<EOF`;
- por desenho, num comando que grava algo e executa um texto aninhado, como `$(...)`, `bash -c` ou `eval`, dois ou mais `cd`, `pushd` ou `popd`, somados no comando e nos textos aninhados, com ao menos um argumento relativo, como `bash -c 'cd src; cd ..; echo x > f'` ou `cd src && echo "$(ls)" > f && cd ..`. Um só `cd` que a guarda modela fora da config, ou vários com caminhos absolutos fora dela, seguem livres, e também a cadeia sem escrita, como `bash -c 'cd src; cd ..; make'`.

Seguem valendo os limites gerais da guarda, como o caminho montado aos pedaços em vários comandos, o link e outro processo do mesmo usuário: o que o mesmo usuário faz para disfarçar um comando, incluídas as formas de aninhamento além das regras acima, é um risco residual que o autor aceitou.

---

Página da versão 2.4.1 do plugin. Revisada em 20/12/2026. Voltar para a [Home](Home).
