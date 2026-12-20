# bigtech: the wiki

*English below · Português abaixo*

> **Current version: 2.4.1.** The release notes are in the [CHANGELOG](https://github.com/petrinhu/bigtech_plugin/blob/main/CHANGELOG.md). The plugin lives only on GitHub: [github.com/petrinhu/bigtech_plugin](https://github.com/petrinhu/bigtech_plugin). The project **porte** (size band) is `early | scale | bigtech`, with `early` as the floor; the word "solo" is an old alias that becomes `early`.

Welcome to the wiki of **bigtech**, a plugin for Claude Code. This page is the entry point. If you have never used Claude Code, start with the section "What this is, in plain words" and follow the links in the index.

## What this is, in plain words

**Claude Code** is a programming assistant that runs in your terminal (the text command window of the computer). You talk to it in plain language, and it reads files, writes code, and carries out tasks in your project.

A **plugin** is a package that adds new capabilities to Claude Code, much like installing an app on a phone. The **bigtech** plugin turns Claude Code into something larger: instead of a single generic assistant, it gains **an entire company inside it**, with 71 specialists (called *agents*), each holding a role.

The core idea: to build a real product, knowing how to program is not enough. A technology company has people for product, design, engineering, security, marketing, sales, legal, finance, and operations. The **bigtech** plugin brings all of those roles together as agents that Claude Code can call on as needed. It also brings specialist teams for game development, for medical-expert and legal work, and for teaching.

And there is an important safeguard: the plugin **measures the size of your project** and only turns on the specialists that are needed. A small 200-line program does not need a whole company; it needs one or two specialists. This avoids what we call *over-engineering* (making things more complicated than the problem requires). See the term in the [Glossary](Glossario).

> **You are in charge.** Whoever installs and operates the plugin is the supreme leader of this company: the "CEO of your bigtech". The agents propose and execute, but the final word on important decisions (what to build, how, how much to spend, what to publish) is always yours. When in doubt, they ask before acting.

## What comes inside the plugin

The plugin bundles three kinds of piece. Each one has its own term, explained in the [Glossary](Glossario):

- **71 agents**: specialists with one role each. 12 are leadership (the "C" level, the *C-level*) and 59 are operational (they do the hands-on work). Inside Claude Code, each one shows up with the prefix `bigtech:`, for example `bigtech:celso-ceo`.
- **16 skills** (command skills): shortcuts that you type inside Claude Code to trigger ready-made flows. Every one starts with `/bigtech:` and the skill name, for example `/bigtech:bigtech` or `/bigtech:tab_pendencias`.
- **11 hooks** (automatic hooks): small programs that fire on their own at certain moments (for example, when a session starts or when a file is saved) to enforce quality rules.

The plugin also carries its governance manuals in the `docs/house/` folder of the repository. They hold the rules of who decides what, the code standard, tests, deploy, and audits.

## What changed in version 2.4.1

A small fix version: only the last number of the version goes up. The number of agents, skills, and hooks, the moments when the hooks fire, the commands, and the phrases that call the skills stay the same. Update the plugin; the details are in the [CHANGELOG](https://github.com/petrinhu/bigtech_plugin/blob/main/CHANGELOG.md).

- **The guard also protects your settings file:** with the flag off, the autopilot guard now also denies the common Bash forms that delete, move, overwrite, or empty the `settings.json` and `settings.local.json` of your configuration, where `enabledPlugins` keeps the plugin id, even when the command never names `enabledPlugins`: `rm`, `unlink`, `shred`, `mv`, or `truncate` on the file; `dd` with `of=` on it; `tee` without `-a`; `sed -i`; a redirect that writes over it (`>`, `>|`, `&>`, or `<>`) when the command carries no text the guard can check, such as `cat ~/backup.json >`; and a non-empty JSON object without the plugin key written over it, such as `echo '{"a":1}' >`. By the author's decision, `cp` and `install` of an ordinary file onto it stay free, because restoring a backup is legitimate; from a source that can be empty or that the guard cannot resolve, such as a file in `/dev` or `/proc`, a process substitution `<(...)`, or a name with `$`, a backtick, or a glob, both are denied. Plain text that is not a JSON object, such as `echo x >`, still passes, by the author's decision to deny only a JSON object written in the command. The analysis is static, and its limits are listed on the [Commands and parameters](Comandos#the-guard-in-detail) page and in the CHANGELOG, under Security.
- **Fewer ordinary commands denied:** some of these were denied in 2.4.0 even with the flag off. The guard no longer denies a descriptor redirect, such as `2>&1` or `>&2` (it points one output of a command at another and writes no file); a `>` inside quotes, as in `awk 'NR>2'`; the words `.claude`, `plugins`, or `autonomo` in data next to a `cd` it cannot follow; the stem `autonom` in quoted or escaped text; a heredoc body (the block of text that a command receives between `<<'EOF'` and `EOF`) that only cites terminal words; a read-only command over the plugin's cache; the body of a message to another session; and braces that are data, such as the body of a function, an `awk` program in single quotes, or `${x:-d}`. When the quoting is ambiguous, the guard hides nothing and reads the raw text: in doubt, the stricter reading wins.
- **More of a command read as code:** in the other direction, `eval`, `<(...)`, and `>(...)` now count as code, and a `cd` into the config is also analyzed inside nested texts, such as `$(...)` or `bash -c`; when the guard cannot model that `cd`, it denies. In a command that writes something and runs a nested text, two or more `cd` with at least one relative argument are denied, such as `bash -c 'cd src; cd ..; echo x > f'`, a small cost in ordinary use; without a write, as in `bash -c 'cd src; cd ..; make'`, the command stays free.
- **Upgrade note:** with the flag off, restoring the file from the shell changes: `cp ~/backup.json ~/.claude/settings.json` stays free, while `cat ~/backup.json > ~/.claude/settings.json`, an `mv` of a `.bak` over it, and any `sed -i` on it are now denied. With the flag on, the guard already denied writes to these two files, within the limits of its analysis, and still does. Restore with `cp` from an ordinary file, with the path written without `$`, a backtick, or a glob, or run the command yourself in a terminal, outside the session.
- **A green CI gate:** the 2.4.0 tag was published before a green run of the CI gate (the CI is the automatic check that runs the tests of the plugin at each change): its four test jobs went past the 25-minute limit and were canceled; 2.4.1 is the first 2.4 version with a green CI gate. For those who maintain the plugin: the child processes of the tests now have a time limit and, when it runs out, are killed with their process group, and the CI runs pytest with `pytest-timeout`; the sabotage matrix, a slow test that breaks the code of the flag on purpose in 57 ways and checks that the tests catch each break, now runs in a job of its own, `sabotagem`, only on pushes to `main` and on tags, and only when the change is not only documentation; and a test job that hangs now leaves evidence in its log.
- **A correction to the 2.4.0 notes:** the sleep of [/bigtech:eficacia](Skill-eficacia) holds per project, as this wiki already said, and not per repository, as the 2.4.0 release notes said. The README and SECURITY no longer say that the eficacia hooks call the `flock` program: they do not call it, so it does not need to be installed.

## What changed in version 2.4.0

A version with new features: the middle number of the version goes up, because it brings a new skill and two new hooks. Update the plugin; the details are in the [CHANGELOG](https://github.com/petrinhu/bigtech_plugin/blob/main/CHANGELOG.md).

- **A new skill, `/bigtech:autopilot`:** a switch for autonomous work in the current project, with or without git, that only you turn on, by typing the command at the start of a prompt (`/bigtech:autopilot` or `/autopilot`). Claude never triggers it on its own. Its options are `--on` (on with no time limit, until `--off`), `--sleep` (asleep for 10 hours: the session does not stop to ask you, and its questions wait in a queue), `--wake` or `--awake` (back to on, with the queue delivered), `--yolo` (8 hours with six irreversible classes; highly NOT recommended), `--off`, and `--status`. While the flag is active, a banner line shows its state at every prompt. It runs only on Linux, WSL included, and macOS. See [Commands and parameters](Comandos).
- **A guard that only denies:** a new hook runs before every tool call and only denies. It blocks what an agent could use to turn the flag on by itself, change the plugin, or switch it off, and it grants nothing: without gates that read the flag (hooks of your own, outside the plugin, that grant permissions), every permission prompt still appears. Even with no flag, it denies terminal control, such as `tmux send-keys`, an interactive `claude` started by an agent, and a Bash command over 64 KiB that carries a protected name or runs a shell, an interpreter, or a similar program. The check that the order came from you, typed, is a best effort, not a proof; the risk that remains is declared in the CHANGELOG, under Security.
- **The due-queue notice:** when `--wake`, or `--on` from sleep, wakes the project, the hook's note brings the line `Fila devida` (queue due), and the skill delivers the queue before it moves on.
- **The sleep now comes from the autopilot:** the sleep of [/bigtech:eficacia](Skill-eficacia) now comes from `/bigtech:autopilot --sleep` and holds only for the sessions of that project. `vigia.sh dormir`, `vigia.sh acordar`, and the automatic flag that turned the sleep on when the screen stayed locked are gone, and the eficacia skill no longer answers to the phrases "going to sleep" ("vou dormir") and "queue the questions and keep going" ("enfileire as perguntas e siga"). The timer stays, for the watch on the sessions.
- **Upgrade note:** a sleep turned on with the old `vigia.sh dormir` stops counting, so type `/bigtech:autopilot --sleep`; the items already in the queue come out at `/bigtech:autopilot --wake`. If you use the eficacia timer, run `vigia.sh instalar` again from the new version's folder, because the old copy still follows the locked screen and can archive the queue when you unlock it.

## What changed in version 2.3.15

A small fix version: only the last number of the version goes up. The moments when the hooks fire, the commands, and the phrases that call the skills stay the same. Three of the four fixes are to `--drain` in [/bigtech:tab_pendencias](Skill-tab_pendencias), the option that handles the INBOX section of `TODO.md`, the list of findings that are not in the table yet. Update the plugin; the details are in the [CHANGELOG](https://github.com/petrinhu/bigtech_plugin/blob/main/CHANGELOG.md).

- **Mixed judgments in one file now go through:** with `--drain --apply`, you pass in the `--judgments-json` option a JSON file (a text format that a script reads directly) with one decision, called a judgment, for each INBOX line that has none yet: `integrate` or `split` turn the line into one or more tasks of the table, and `keep` leaves it in the INBOX, marked with a `[triage ...]` block. When the same file had `integrate` or `split` and also `keep`, the drain always failed with `classifiable_inbox_present`; now it goes through.
- **INBOX lines read the right way, and the new `judgment_keys` line:** the `[triage ...]` block now also counts at the start of the line. A line without an ID (the short code that names each task, such as `LEG-9` in `LEG-9: text`) that is kept with `keep` no longer loses the text before its first `:`. In a line without an ID that has a `:` in its text, the judgment key, the name that points to the line in the JSON file, is now the whole text of the line, no longer the part before the `:`. Copy the key from the new `judgment_keys:` line of the drain report, which lists all the keys in full, as a JSON list.
- **`todo_audit.py --todo` without a traceback:** in a repository that exists but that the plugin cannot check safely (see 2.3.14 below), `todo_audit.py` called with `--todo` used to end with a Python traceback (the long list of error lines that Python prints when a program crashes). Now it shows the same short line as without `--todo`, `Repositorio git nao pode ser verificado com seguranca: <motivo>.`, and ends with the same exit code 1 (the number that signals an error).

## What changed in version 2.3.14

A security fix version: only the last number of the version goes up. The number of agents, skills, and hooks, the moments when the hooks fire, the commands, and the phrases that call the skills stay the same. The details are in the pages linked below.

- **Upgrade note:** the plugin now needs Python 3.11 or newer; check with `python3 --version` (see [Installation](Instalacao)). If you copied the freshness hook of [/bigtech:tab_pendencias](Skill-tab_pendencias) into a project, copy its files again: there are five now.
- **Safe with a project folder from someone else:** a project that arrives as a zip, a tar, or a copied folder brings the `.git` folder of whoever prepared it. The tools of [/bigtech:tab_pendencias](Skill-tab_pendencias) no longer follow a link (a file that only points to another) planted there, and git runs in a temporary folder of the plugin, without the settings and hooks of that repository. A repository that the plugin cannot read safely is reported as not verifiable: the tools stop, say why, and change nothing.
- **What you may notice:** `--audit` no longer checks the copy of the project on the remote server; the optional long-dash check blocks the commit when it cannot find git (before, it let the commit through) or cannot read the repository safely; and, on Windows, the tools use only folders inside your user profile. The [/bigtech:tab_pendencias](Skill-tab_pendencias) page explains each message and what to do.

## What changed in version 2.3.12

A small fix version: only the last number of the version goes up. The number of agents, skills, and hooks, the moments when the hooks fire, the commands, and the phrases that call the skills stay the same. The details are in the pages linked below.

- **Two new TDD presets, Rust and npm:** the TDD hooks now come with 9 presets (ready-made settings) instead of 7. With a `Cargo.toml` file at the root of the project, [/bigtech:proj_software](Skill-proj_software) and [/bigtech:proj_jogo](Skill-proj_jogo) use the Rust preset, `rust-cargo`, which runs `cargo test` through the `pesado` queue, as in C and C++: without the queue or with the queue busy, the command runs no test, and when the tests go past the time limit, it stops them; in both cases, the guard only warns you. With a `package.json` file that declares a real `test` script (not the stand-in text that `npm init` writes) and uses neither Vitest nor Jest, they use the npm preset, `node-npm`, which runs `npm test`; Vitest and Jest keep their priority. In Rust, only the files under `tests/` and the files whose names end in `_test.rs` count as tests: a test module written inside a file of `src/` (the `#[cfg(test)]` module) counts as product code, so the guard may block an edit it should allow, but it never allows an edit it should block. See the [presets of tdd-runner](Hook-tdd-runner#presets-prontos-por-tecnologia).
- **More than one stack at the root: the skill asks you:** a stack is the language of a project together with its test tool. When the root of the project has the marks of more than one stack with a preset (for example, a `Cargo.toml` file and a `package.json` file with a real test script), the plugin no longer picks the first one it finds, because the wrong test runner would show a false green. It creates no settings file, and [/bigtech:proj_software](Skill-proj_software) and [/bigtech:proj_jogo](Skill-proj_jogo) ask you which stack runs the tests, whether you write the test command by hand (the recommended option), or whether the project stays without the guard. A mark with no test runner, such as the stand-in test script of `npm init` or a `composer.json` file without PHPUnit, does not count.
- **A Python file of tools only gives way to the real test stack:** a `pyproject.toml`, `setup.py`, or `requirements*.txt` file now makes the project a Python test stack only when it names `pytest` or when the repository has Python tests. When the project has another stack with a preset, such as CMake, Jest, Go, or Cargo, a file that lists only tools or libraries, such as ruff or black, gives way to it; before, it gave the Python preset to a Jest or Cargo project, which then ran the wrong test runner. Alone, with no other stack, it still gives the Python preset, as in 2.3.11, so that a new Python project turns on the guard before its first test.
- **C and C++ without tests in CTest: the plugin stops and tells you:** a CMake project (CMake is the build tool of most C and C++ projects) that registers no test in CTest (the test runner of CMake) no longer gets the C and C++ preset, because `ctest` with no tests always passes, and the guard would guard nothing. The plugin creates no settings file and shows a message that asks you to register the tests, with `enable_testing()` and `add_test()` or with the test discovery command of your test framework, such as `gtest_discover_tests()`. **Upgrade note:** in 2.3.11, such a project got the preset. Now, register the tests and run `tdd_init` again, the program that the skills use to create the settings file of the guard. This updates the 2.3.11 note below. See [how the skills pick the preset](Hook-tdd-runner#como-as-skills-escolhem-o-preset).
- **The eficacia queue, written without following a link:** while you are away, the two hooks of [/bigtech:eficacia](Skill-eficacia) that write to the queue (the one for questions and the one for permission requests) now hand the writing to a small shared helper. Before, the lock file (the file that stops two sessions from writing at the same time) was opened in a way that followed a symbolic link (a file that only points to another file) and emptied the file it pointed to, and the queue file was checked before it was opened, which left a short gap to swap it for a link. Now the helper checks that the state folder is yours and that only you can open it, opens the lock file and the queue file without following a symbolic link and without emptying the lock, and writes only when both are regular files of yours. When a check fails, nothing is written, the file that a link points to stays untouched, and a short warning goes to the error output; the hook still turns down the question or the request as before.

## What changed in version 2.3.11

A small fix version: only the last number of the version goes up. The number of agents, skills, and hooks, the moments when the hooks fire, the commands, and the phrases that call the skills stay the same. The details are in the pages linked below.

- **The TDD guard, armed by the plugin:** [/bigtech:proj_software](Skill-proj_software) and [/bigtech:proj_jogo](Skill-proj_jogo) now create the settings file of the [tdd-guard](Hook-tdd-guard) hook once the project has product code, never in an empty folder. The file gets the preset of the language they detect, an explicit test command, and the list of paths the guard leaves out for that kind of project, and a file that already exists is never overwritten. The guard acts only after you approve the settings, once, in a terminal; the skill does not approve them for you, it shows you the line to run. When the language has no preset, the skill asks whether you write the test command by hand or leave the project without the guard.
- **C and C++ tests, built in a safe place:** for C and C++, the test command that the plugin writes builds the project before it runs the tests. The build goes through the `pesado` queue (see the next item) and happens only in a private folder of your user. Before building, the command checks that its folders are real folders (not symbolic links), belong to you, and cannot be changed by other users, so that another user of the same computer cannot plant a build file there to run code in your name. Without the queue, with the queue busy, when the build goes past the time limit of the queue, or when a folder check fails, the command builds nothing and runs no test, and the guard only warns you. See [tdd-runner](Hook-tdd-runner).
- **Heavy work, one job at a time:** the skills and the agents now send heavy work (builds, test suites, browser tests, and containers) through the `pesado` queue, where it exists. The queue runs one heavy job at a time on the computer, for every project and session. It does not come with the plugin: it comes from your own Claude Code configuration. Without it, each job only gets a time limit and the lowest priority, and nothing stops the heavy jobs of different sessions from running at the same time. See [/bigtech:proj_software](Skill-proj_software).
- **A milder dependency warning:** when a recommended plugin is missing, the [bigtech-session-init](Hook-bigtech-session-init) hook now says that the recommended plugins are not required: bigtech works without them, with fewer features, and the full bundle, `bigtech-completo`, brings them all. The [Installation](Instalacao) page now says the same. This softens the 2.0.0 note below.
- **The tests of the task table tools, inside the plugin:** the tests of the tools of [/bigtech:tab_pendencias](Skill-tab_pendencias) now come inside the plugin, and the CI runs them on Linux and on Windows and, at each release, also on Debian, Fedora, and Arch. A test whose tool did not come into the plugin shows as skipped, with the reason in sight.
- **Other fixes:** [/bigtech:watchcode](Skill-watchcode) cuts the free text of a kernel message at 300 characters without splitting an escape (the code that JSON uses to write a special character), so it no longer writes an invalid line in its findings file; its test suite now runs in the CI, on Linux only. In the English text of the [dr-medico-perito](Agente-dr-medico-perito) agent, "imprudência" is now "imprudence", the faithful cognate; the Portuguese text does not change.

## What changed in version 2.3.10

A small fix version: only the last number of the version goes up. The number of agents, skills, and hooks, and the moments when the hooks fire, stay the same. The details are in the pages linked below.

- **The ANPD deadline, narrowed:** the [compliance-legal](Agente-compliance-legal), [Cláudio (CLO)](Agente-claudio-clo), and [Narciso (CISO)](Agente-narciso-ciso) agents, and the release pipeline manual in `docs/house/`, now say that the 3 business days for telling the ANPD (the Brazilian data protection authority) about a security incident apply only when the incident may cause relevant risk or damage to the people the data belongs to, the data subjects (Resolution CD/ANPD 15/2024, articles 4 to 6). In that case, the data subjects are also told within the same 3 business days (article 9). This narrows the 2.3.9 note below.
- **The watcher reads more session states:** the watcher of [/bigtech:eficacia](Skill-eficacia) has two new states: Executando, for a session that is running a command, and Desconhecida (unknown), for a busy session that has no conversation file and no recent status change. It also warns you when a date it reads is in the future, or when it cannot use its own records.
- **A queue with less in it:** while you are away, the queue of [/bigtech:eficacia](Skill-eficacia) keeps only a summary of each blocked command (the program, a simple subcommand, how many arguments follow, and whether it chains several commands), never the text of its arguments. The full command stays in the session's conversation.
- **Task table signals in English:** the signals of the [tab-pendencias-reminder](Hook-tab-pendencias-reminder) hook reach the assistant in English and state, as an order, the action it must take.
- **TDD warnings in English for the assistant:** the warnings of the [tdd-guard](Hook-tdd-guard) and [tdd-runner](Hook-tdd-runner) hooks that do not block still show on your screen in Portuguese, and the copy the assistant gets now comes in English, with the same meaning. The technical detail the plugin writes in parentheses is in English on both.
- **TDD tests run only after your approval:** the [tdd-runner](Hook-tdd-runner) hook runs a project's test command only after you approve that project's TDD settings, once, in a terminal; until then it runs nothing and the [tdd-guard](Hook-tdd-guard) hook stays inactive. A change to any setting, or to the command they run, asks for a new approval, and a test run now lasts 170 seconds at most.
- **The long-dash check says what it left out:** when the check scans no file in a commit, it now lists the files it left out and the reason for each, up to 20 lines and then a count of the rest (+N). It shows only names and reasons, never the content of the files, and its result and its count line do not change. The check is part of the tools of [/bigtech:tab_pendencias](Skill-tab_pendencias).

## What changed from version 2.3.4 to 2.3.9

These are small fix versions: only the last number of the version goes up. The number of agents, skills, and hooks, the moments when the hooks fire, the commands, and the phrases that call the skills stay the same. The versions between 2.1.0 and 2.3.4 are described in the [CHANGELOG](https://github.com/petrinhu/bigtech_plugin/blob/main/CHANGELOG.md).

- **Instructions in English (2.3.4 to 2.3.7):** the text that tells each agent how to work (its "body") moved to English. Since 2.3.5, the agents, the skills, and the manuals are all written in English inside the plugin. The agents and the skills still answer you in Brazilian Portuguese, and you can keep writing to them in Portuguese.
- **The long-dash check (2.3.8):** an optional check, part of the tools of [/bigtech:tab_pendencias](Skill-tab_pendencias), runs before each commit (each saved point in the history of the project) and blocks the long dashes (the em dash and the en dash) in text made for readers, such as pages and README files. Each project can now add files to that rule in a `.no_mdash.json` file at its root. The check also comes inside the plugin, so it no longer depends on a file from outside it.
- **The long-dash check on Windows (2.3.9):** on Windows, the long-dash check now finds git (the program that keeps the history of the project), so it works there as well.
- **Automatic checks green in every part (2.3.9):** the CI (the automatic check that runs the tests of the plugin at each change) passes in every one of its parts, including ruff (a tool that checks the Python code), gitleaks (a tool that looks for passwords and keys left by mistake in the files), and the tests on Windows and on Ubuntu Linux. When version 2.3.9 was released, the tests also passed on Debian, Arch, and Fedora, three other Linux distributions that the CI checks only at each release.
- **A safer task table (2.3.9):** these fixes are for [/bigtech:tab_pendencias](Skill-tab_pendencias) when a line in the INBOX (the section of the task table where tasks wait to be sorted) has the same ID (the short code that names each task) as the task the skill is working on. When the skill empties the INBOX, its final check now looks at the line it has just written. When it adds a task, it keeps the valid INBOX lines with that ID and refuses the invalid ones: when in doubt, it says no.
- **Other fixes (2.3.9):** the [tdd-guard](Hook-tdd-guard) hook warns you when its settings file has a value of the wrong kind, such as text where a number goes; [Caio (CAIO)](Agente-caio-caio) and [software-architect](Agente-software-architect) now say which requests are not theirs and which agent takes them; the deadline for telling the ANPD (the Brazilian data protection authority) about a security incident is now 3 business days, following article 6 of Resolution CD/ANPD 15/2024; and broken links in the documentation were fixed.

## What changed in version 2.1.0

- **A new skill, `/bigtech:eficacia`:** more useful work for less spend when several sessions run at the same time. A watcher with no AI model, started by a system timer, checks the sessions every 5 minutes and warns you only when one goes off track. See [Skill: /bigtech:eficacia](Skill-eficacia).
- **Three new hooks, the "leader asleep" lock:** while you are away, questions and permission requests go to a queue instead of leaving a session waiting, and the session moves on to work that does not depend on you. Without the flag, the three stay silent.
- **Options with `--`:** the operational tools take their options with two dashes, for example `/bigtech:watchcode --on` or `/bigtech:eficacia --gerente`. The old form, without the dashes, still works.
- **The `olhe_agentes` monitor steps aside** when the eficacia timer is on, so two cycles do not spend at the same time.
- **Lighter rules for the agents:** tests only for the logic of the product, with the CI (the automatic check of the repository) as the single gate; one heavy job at a time on the machine; the leaders write a closed work order, and the operational agents deliver the commit and stop; the merge into the main branch is done by an operational agent; and a safe deploy, with a short check after publishing and an automatic return to the previous version if it fails twice.
- **A shorter reminder on every message:** the mode reminder now fits in 2 lines.

## What changed in version 2.0.0

- **20 new agents:** the game-development team (narrative included), the medical-expert and legal team, the educator, the copy editor, Linux diagnosis, engineering coaching, and product marketing.
- **11 new skills:** game development, the medical-legal case, shortcuts for the new agents, Linux support, and three operational tools (`watchcode`, `manter_ligado`, and `olhe_agentes`).
- **A full bundle with a warning:** `bigtech-completo` installs bigtech together with the recommended plugins. Without them, the plugin is heavily compromised. See [Installation](Instalacao).
- **The prefix is part of the name:** every skill is typed as `/bigtech:<name>`.
- **What is not in the plugin:** `github-gossips` left the plugin and stays available outside it. PubMed is not part of the full bundle.
- **A guide for AI agents:** an AI agent that installs the plugin for someone follows [LLM.md](https://github.com/petrinhu/bigtech_plugin/blob/main/LLM.md).

## Where to start

1. Read the [Glossary](Glossario) to understand the terms (agent, skill, hook, C-level, and others).
2. Follow the [Installation](Instalacao) step by step.
3. Learn the day-to-day [Usage](Uso), with simple examples.

## Index

### Teaching pages (start here)

- [Glossary](Glossario): the meaning of each technical term, explained from scratch.
- [Installation](Instalacao): how to install the plugin, step by step.
- [Usage](Uso): how to use it day to day, with examples.
- [Commands and parameters](Comandos): every command of the plugin, with its parameters and examples.
- [Agent page template](_TEMPLATE-agente): the format every agent page follows (reference for those who maintain the wiki).

### The 16 skills (commands)

**Orchestration (they coordinate many agents)**

- [Skill: /bigtech:bigtech](Skill-bigtech): assembles the team of specialists and measures the size of the project.
- [Skill: /bigtech:proj_software](Skill-proj_software): drives the building of the software from start to finish.
- [Skill: /bigtech:proj_jogo](Skill-proj_jogo): drives the making of a game, from a game jam to a large studio.
- [Skill: /bigtech:tab_pendencias](Skill-tab_pendencias): organizes the task list in the best order.

**Agent shortcuts (they call one specialist)**

- [Skill: /bigtech:visual-design-director](Skill-visual-design-director): high-fidelity visual design, in rendered screens.
- [Skill: /bigtech:dr-advogado](Skill-dr-advogado): Brazilian legal work.
- [Skill: /bigtech:dr-medico-perito](Skill-dr-medico-perito): general medical-expert work.
- [Skill: /bigtech:dr-medico-psiquiatra](Skill-dr-medico-psiquiatra): forensic psychiatry.
- [Skill: /bigtech:dr-medico-trabalho](Skill-dr-medico-trabalho): occupational medicine.
- [Skill: /bigtech:learning-designer](Skill-learning-designer): lessons, activities, and assessments.
- [Skill: /bigtech:suporte-linux](Skill-suporte-linux): Linux support, step by step, with you.

**Case orchestrator**

- [Skill: /bigtech:pericia-medica](Skill-pericia-medica): runs a medical-legal case with the four specialists.

**Operational tools**

- [Skill: /bigtech:watchcode](Skill-watchcode): watches for real crashes while the agents write code (Linux with systemd only).
- [Skill: /bigtech:manter_ligado](Skill-manter_ligado): keeps the connection alive with the lid closed and saves the sessions at 5% battery (Linux with systemd only).
- [Skill: /bigtech:eficacia](Skill-eficacia): more useful work for less spend: a watcher with no AI model checks the sessions, and questions go to a queue while you are away (the timer runs only on Linux with systemd).
- [Skill: /bigtech:autopilot](Comandos): a switch for autonomous work in the current project, which only you turn on, by typing the command; it is described on the commands page (Linux, WSL included, and macOS only).

### The 11 hooks (automatic hooks)

- [Hook: tdd-guard](Hook-tdd-guard): prevents writing production code without first having a failing test.
- [Hook: tdd-runner](Hook-tdd-runner): runs the tests on its own after each change.
- [Hook: bigtech-session-init](Hook-bigtech-session-init): prepares the session, loads the manuals, and warns about missing dependencies.
- [Hook: bigtech-porte-reminder](Hook-bigtech-porte-reminder): reminds you to measure the size of the project.
- [Hook: tab-pendencias-reminder](Hook-tab-pendencias-reminder): reminds you to create the task table and to keep it up to date.
- [Hook: bigtech-reinforce](Hook-bigtech-reinforce): keeps the plugin in the correct mode on every message.
- [Hook: autopilot-cmd](Comandos): reads the `/bigtech:autopilot` command that you type, writes the autopilot flag after the origin check, and adds a banner line to each prompt while the flag is on.
- [Hook: autopilot-guarda](Comandos): runs before every tool call and only denies: it blocks what an agent could use to set the autopilot flag by itself, change the plugin or switch it off.
- [Hook: lider-dormindo](Skill-eficacia): while you are away, turns a question to you into an entry in a queue, so the session does not stop and wait.
- [Hook: permissao](Skill-eficacia): while you are away, writes a permission request into the same queue and lets the session move on to other work.
- [Hook: fim-turno](Skill-eficacia): while you are away, keeps the session working on the next task that does not depend on you, instead of stopping.

The task-table reminder has two parts, so inside the plugin there are 12 hook scripts. The last three are the "leader asleep" lock, explained on the page of the [/bigtech:eficacia](Skill-eficacia) skill; without the lock, they stay silent. In the file `hooks/hooks.json`, where the plugin tells Claude Code which script to run at each moment, the 12 scripts take up 14 entries, because each part of the task-table reminder runs at two moments: when a session starts and when you send a message.

### The 71 agents

The agents come in two categories. The **C-level leadership** (12) decides and coordinates; each one has its own name and the color orange. The **operational** ones (59) carry out the work and have the color blue. The colors and layers are explained in the [Glossary](Glossario).

> **Pre-flight of the pending-tasks table.** Most agents (63 of the 71), when called on a project, run a quick start-up check (a "pre-flight"): they check whether the `TODO.md` file (the task table from the [/bigtech:tab_pendencias](Skill-tab_pendencias) skill) exists at the root. If it does not exist, the agent warns that it recommends generating it before proceeding (without creating it on its own) and goes on with the requested task. If it exists, it aligns the work with the table (waves, IDs, and prerequisites). Eight agents skip this check: the four medical-expert and legal agents, the educator, the narrative writer, the copy editor, and Linux diagnosis. See more in [Usage](Uso).

#### C-level leadership (12)

| Agent | Role | What it handles |
|---|---|---|
| [Celso (CEO)](Agente-celso-ceo) | CEO | Strategy and final decision across areas |
| [Capitolino (CPO)](Agente-capitolino-cpo) | CPO | Product and design |
| [Caetano (CTO)](Agente-caetano-cto) | CTO | Product engineering |
| [Camilo (CMO)](Agente-camilo-cmo) | CMO | Marketing and launch |
| [Cosmo (COO)](Agente-cosmo-coo) | COO | Day-to-day execution across areas |
| [Narciso (CISO)](Agente-narciso-ciso) | CISO | Security |
| [Cândido (CDO)](Agente-candido-cdo) | CDO | Data and analytics |
| [Caio (CAIO)](Agente-caio-caio) | CAIO | Artificial intelligence as a capability |
| [Confúcio (CFO)](Agente-confucio-cfo) | CFO | Finance and budget |
| [Cícero (CRO)](Agente-cicero-cro) | CRO | Revenue and sales |
| [Cláudio (CLO)](Agente-claudio-clo) | CLO | Legal |
| [Cosimo (Chief of Staff)](Agente-cosimo-chief-of-staff) | Chief of Staff | Measures the size of the project and assembles the team |

#### Operational, by family (59)

**Engineering (15)**

- [software-architect](Agente-software-architect): software architect (overall system design).
- [tech-lead](Agente-tech-lead): technical lead of a team.
- [backend-engineer](Agente-backend-engineer): server-side engineer.
- [frontend-engineer](Agente-frontend-engineer): interface engineer (screens).
- [mobile-engineer](Agente-mobile-engineer): mobile app engineer.
- [embedded-firmware-engineer](Agente-embedded-firmware-engineer): firmware engineer (software inside devices).
- [hardware-engineer](Agente-hardware-engineer): hardware engineer (the physical part).
- [linux-diag](Agente-linux-diag): read-only Linux diagnosis (it investigates, it does not fix).
- [devops-sre](Agente-devops-sre): operations, automation, and reliability.
- [performance-engineer](Agente-performance-engineer): performance engineer (speed).
- [network-engineer](Agente-network-engineer): network engineer.
- [network-security-engineer](Agente-network-security-engineer): network security.
- [security-engineer](Agente-security-engineer): application security engineer.
- [qa-engineer](Agente-qa-engineer): quality and testing.
- [release-manager](Agente-release-manager): version release manager.

**Data and AI (4)**

- [data-engineer](Agente-data-engineer): data engineer (data pipelines).
- [data-scientist](Agente-data-scientist): data scientist (statistics and models).
- [ml-engineer](Agente-ml-engineer): machine learning engineer in production.
- [applied-ai-engineer](Agente-applied-ai-engineer): engineer of AI applied to the product.

**Product, UX, and Design (8)**

- [product-manager](Agente-product-manager): product manager.
- [business-analyst](Agente-business-analyst): business analyst.
- [ux-researcher](Agente-ux-researcher): user experience researcher.
- [ux-ui-designer](Agente-ux-ui-designer): interface and experience designer.
- [visual-design-director](Agente-visual-design-director): visual design director (high-fidelity mockups, rendered and checked by screenshot).
- [ux-writer](Agente-ux-writer): interface writer (the text of buttons and screens).
- [accessibility-specialist](Agente-accessibility-specialist): accessibility specialist.
- [art-director](Agente-art-director): art director (game art and brand identity).

**Management and People (3)**

- [engineering-manager](Agente-engineering-manager): engineering manager (takes care of the people).
- [scrum-master](Agente-scrum-master): agile method facilitator.
- [engineering-coach](Agente-engineering-coach): engineering coach (grows the skills of developers, with no management authority).

**Marketing, Growth, and Revenue (7)**

- [content-seo](Agente-content-seo): content and search engine optimization.
- [pr-comms](Agente-pr-comms): public relations and communication.
- [growth-engineer](Agente-growth-engineer): growth engineer.
- [community-manager](Agente-community-manager): community manager.
- [customer-success](Agente-customer-success): customer success.
- [revenue-ops](Agente-revenue-ops): revenue operations.
- [product-marketing-manager](Agente-product-marketing-manager): product marketing (messaging, launch, and sales material), the CMO's operational arm.

**Support, Docs, Legal, Education, and i18n (7)**

- [support-engineer](Agente-support-engineer): support engineer.
- [technical-writer](Agente-technical-writer): technical writer (documentation).
- [compliance-legal](Agente-compliance-legal): compliance and operational legal work.
- [internal-auditor](Agente-internal-auditor): internal auditor.
- [i18n-l10n-specialist](Agente-i18n-l10n-specialist): internationalization and translation specialist.
- [revisor-textual](Agente-revisor-textual): copy editor (spelling, grammar, and consistency with the project's canon).
- [learning-designer](Agente-learning-designer): educator and instructional designer (lessons, activities, and assessments).

**Game development (11)**

- [game-producer](Agente-game-producer): game producer (schedule, milestones, and risks).
- [lead-game-designer](Agente-lead-game-designer): creative director (pillars, core loop, and the rules of the game).
- [economy-designer](Agente-economy-designer): economy designer (currencies, rewards, and progression).
- [level-designer](Agente-level-designer): level designer (the space and the pacing of each level).
- [narrative-designer](Agente-narrative-designer): narrative designer (the structure of the story).
- [narrative-writer](Agente-narrative-writer): narrative writer (the final prose).
- [gameplay-engineer](Agente-gameplay-engineer): gameplay engineer (the code of the mechanics).
- [engine-graphics-programmer](Agente-engine-graphics-programmer): engine and graphics programmer (rendering, shaders, and performance).
- [game-animator](Agente-game-animator): game animator (movement and game feel).
- [3d-artist-rigger](Agente-3d-artist-rigger): 3D artist and rigger (models and the skeletons that animate them).
- [audio-designer-composer](Agente-audio-designer-composer): audio designer and composer (music, sound effects, and mix).

**Medical-expert and legal (4)**

- [dr-advogado](Agente-dr-advogado): Brazilian lawyer (lawsuits, legal theses, and filings).
- [dr-medico-perito](Agente-dr-medico-perito): court medical expert (reports, causal link, and damage).
- [dr-medico-psiquiatra](Agente-dr-medico-psiquiatra): forensic psychiatrist (criminal responsibility, civil capacity, and psychological damage).
- [dr-medico-trabalho](Agente-dr-medico-trabalho): occupational physician (work-related causal link, unhealthy and hazardous working conditions).

---

## More information

- Plugin source code: [github.com/petrinhu/bigtech_plugin](https://github.com/petrinhu/bigtech_plugin)
- Wiki: [github.com/petrinhu/bigtech_plugin/wiki](https://github.com/petrinhu/bigtech_plugin/wiki)
- Release notes: [CHANGELOG](https://github.com/petrinhu/bigtech_plugin/blob/main/CHANGELOG.md)
- Guide for AI agents that install the plugin: [LLM.md](https://github.com/petrinhu/bigtech_plugin/blob/main/LLM.md)
- Security and trust model: [SECURITY.md](https://github.com/petrinhu/bigtech_plugin/blob/main/SECURITY.md)
- Project porte values: **`early | scale | bigtech`** (floor **early**; "solo" is an old alias that becomes `early`)
- The full governance manuals live in the `docs/house/` folder of the repository.
- License: Apache-2.0.

---

# bigtech: a wiki

*English above · Português abaixo*

> **Versão atual: 2.4.1.** As notas da versão estão no [CHANGELOG](https://github.com/petrinhu/bigtech_plugin/blob/main/CHANGELOG.md). O plugin mora só no GitHub: [github.com/petrinhu/bigtech_plugin](https://github.com/petrinhu/bigtech_plugin). O **porte** do projeto é `early | scale | bigtech`, com piso `early`; a palavra "solo" é um apelido antigo que vira `early`.

Bem-vindo à wiki do **bigtech**, um plugin para o Claude Code. Esta página é a porta de entrada. Se você nunca usou o Claude Code, comece pela seção "O que é isto, em palavras simples" e siga pelos links do índice.

## O que é isto, em palavras simples

O **Claude Code** é um assistente de programação que roda no seu terminal (a janela de comandos de texto do computador). Você conversa com ele em português, e ele lê arquivos, escreve código e executa tarefas no seu projeto.

Um **plugin** é um pacote que adiciona capacidades novas ao Claude Code, parecido com instalar um aplicativo no celular. O plugin **bigtech** transforma o Claude Code em algo maior: em vez de um único assistente genérico, ele passa a ter uma **empresa inteira dentro dele**, com 71 especialistas (chamados de *agentes*), cada um com um cargo.

A ideia central: para construir um produto de verdade não basta saber programar. Uma empresa de tecnologia tem gente de produto, design, engenharia, segurança, marketing, vendas, jurídico, finanças e operações. O plugin **bigtech** reúne todos esses papéis em forma de agentes que o Claude Code pode acionar conforme a necessidade. Ele traz também times especialistas para desenvolvimento de jogos, para perícia médica e jurídico, e para ensino.

E tem um cuidado importante: o plugin **mede o tamanho do seu projeto** e só liga os especialistas necessários. Um programa pequeno de 200 linhas não precisa de uma empresa inteira; precisa de um ou dois especialistas. Isso evita o que chamamos de *over-engineering* (complicar mais do que o problema pede). Veja o termo no [Glossário](Glossario).

> **Você manda.** Quem instala e opera o plugin é o líder supremo desta empresa: o "CEO da sua bigtech". Os agentes propõem e executam, mas a palavra final em decisões importantes (o que construir, como, quanto gastar, o que publicar) é sempre sua. Diante de dúvida, eles perguntam antes de agir.

## O que vem dentro do plugin

O plugin junta três tipos de peça. Cada uma tem um termo próprio, explicado no [Glossário](Glossario):

- **71 agentes** (em inglês, *agents*): especialistas com um cargo cada. 12 são da liderança (nível "C", os *C-level*) e 59 são operacionais (fazem o trabalho de mão na massa). Dentro do Claude Code, cada um aparece com o prefixo `bigtech:`, por exemplo `bigtech:celso-ceo`.
- **16 skills** (habilidades de comando): atalhos que você digita dentro do Claude Code para acionar fluxos prontos. Todas começam com `/bigtech:` e o nome da skill, por exemplo `/bigtech:bigtech` ou `/bigtech:tab_pendencias`.
- **11 hooks** (ganchos automáticos): pequenos programas que disparam sozinhos em certos momentos (por exemplo, ao iniciar uma sessão ou ao salvar um arquivo) para aplicar regras de qualidade.

O plugin traz também os seus manuais de governança, na pasta `docs/house/` do repositório. Eles guardam as regras de quem decide o quê, o padrão de código, os testes, o deploy e as auditorias.

## O que mudou na versão 2.4.1

Uma versão pequena de correção: só o último número da versão sobe. O número de agentes, de skills e de hooks, os momentos em que os hooks disparam, os comandos e as frases que acionam as skills continuam iguais. Atualize o plugin; o detalhe está no [CHANGELOG](https://github.com/petrinhu/bigtech_plugin/blob/main/CHANGELOG.md).

- **A guarda protege também o seu arquivo de settings:** com a bandeira desligada, a guarda do autopilot passa a negar também as formas comuns do Bash que apagam, movem, sobrescrevem ou esvaziam os `settings.json` e `settings.local.json` da sua config, onde o `enabledPlugins` guarda o id do plugin, mesmo quando o comando não cita o `enabledPlugins`: o `rm`, o `unlink`, o `shred`, o `mv` ou o `truncate` sobre o arquivo; o `dd` com `of=` nele; o `tee` sem `-a`; o `sed -i`; um redirecionamento que grava por cima dele (`>`, `>|`, `&>` ou `<>`) quando o comando não traz um texto que a guarda consiga conferir, como `cat ~/backup.json >`; e um objeto JSON não vazio e sem a chave do plugin gravado por cima dele, como `echo '{"a":1}' >`. Por decisão do autor, o `cp` e o `install` de um arquivo comum por cima dele seguem livres, porque restaurar um backup é legítimo; com uma origem que pode ser vazia ou que a guarda não resolve, como um arquivo de `/dev` ou de `/proc`, uma substituição de processo `<(...)` ou um nome com `$`, crase ou glob, os dois são negados. O texto comum que não é objeto JSON, como `echo x >`, continua passando, por decisão do autor de negar só o objeto JSON escrito no comando. A análise é estática, e os limites dela estão na página [Comandos e parâmetros](Comandos#a-guarda-em-detalhe) e no CHANGELOG, em Security.
- **Menos comandos comuns negados:** alguns destes eram negados na 2.4.0 mesmo com a bandeira desligada. A guarda deixa de negar o redirecionamento de descritor, como `2>&1` ou `>&2` (ele aponta uma saída do comando para outra e não grava arquivo nenhum); um `>` dentro de aspas, como em `awk 'NR>2'`; as palavras `.claude`, `plugins` ou `autonomo` em dado ao lado de um `cd` que ela não consegue seguir; o radical `autonom` em texto citado ou escapado; o corpo de heredoc (o bloco de texto que um comando recebe entre `<<'EOF'` e `EOF`) que só cita palavras de terminal; um comando só de leitura sobre o cache do plugin; o corpo de uma mensagem para outra sessão; e as chaves que são dado, como o corpo de uma função, um programa `awk` entre aspas simples ou o `${x:-d}`. Quando as aspas são ambíguas, a guarda não esconde nada e lê o texto cru: na dúvida, vale a leitura mais estrita.
- **Mais partes do comando lidas como código:** na outra direção, o `eval`, o `<(...)` e o `>(...)` passam a contar como código, e o `cd` para a config passa a ser analisado também dentro dos textos aninhados, como `$(...)` ou `bash -c`; quando a guarda não consegue modelar esse `cd`, ela nega. Num comando que grava algo e executa um texto aninhado, dois ou mais `cd` com ao menos um argumento relativo são negados, como `bash -c 'cd src; cd ..; echo x > f'`, um atrito pequeno no uso comum; sem escrita, como em `bash -c 'cd src; cd ..; make'`, o comando segue livre.
- **Nota de atualização:** com a bandeira desligada, restaurar o arquivo pelo shell muda: o `cp ~/backup.json ~/.claude/settings.json` segue livre, enquanto o `cat ~/backup.json > ~/.claude/settings.json`, o `mv` de um `.bak` por cima dele e qualquer `sed -i` nele passam a ser negados. Com a bandeira ativa, a guarda já negava a escrita nesses dois arquivos, dentro dos limites da análise dela, e continua negando. Restaure com o `cp` de um arquivo comum, com o caminho escrito sem `$`, crase nem glob, ou rode o comando você mesmo num terminal, fora da sessão.
- **O portão de CI verde:** a tag 2.4.0 foi publicada antes de uma rodada verde do portão de CI (o CI é a verificação automática que roda os testes do plugin a cada mudança): os quatro jobs de teste passaram do prazo de 25 minutos e foram cancelados; a 2.4.1 é a primeira versão da série 2.4 com o portão de CI verde. Para quem mantém o plugin: os processos filhos dos testes passam a ter prazo e, quando ele estoura, são mortos pelo grupo de processos, e o CI roda o pytest com o `pytest-timeout`; a matriz de sabotagem, um teste lento que quebra de propósito o código da bandeira de 57 jeitos e confere que os testes pegam cada quebra, passa a rodar num job próprio, o `sabotagem`, só em push na `main` e em tags, e só quando a mudança não é só de documentação; e um job de teste que trava passa a deixar evidência no log.
- **Uma correção das notas da 2.4.0:** o sono da [/bigtech:eficacia](Skill-eficacia) vale por projeto, como esta wiki já dizia, e não por repositório, como diziam as notas da 2.4.0. O README e o SECURITY deixam de dizer que os hooks da eficacia chamam o programa `flock`: eles não o chamam, então ele não precisa estar instalado.

## O que mudou na versão 2.4.0

Uma versão com novidades: o número do meio da versão sobe, porque ela traz uma skill nova e dois hooks novos. Atualize o plugin; o detalhe está no [CHANGELOG](https://github.com/petrinhu/bigtech_plugin/blob/main/CHANGELOG.md).

- **Uma skill nova, `/bigtech:autopilot`:** uma chave de trabalho autônomo no projeto atual, com ou sem git, que só você liga, digitando o comando no começo de um prompt (`/bigtech:autopilot` ou `/autopilot`). O Claude nunca a aciona sozinho. As opções são `--on` (ligado sem prazo, até o `--off`), `--sleep` (dormindo por 10 horas: a sessão não para para perguntar, e as perguntas esperam numa fila), `--wake` ou `--awake` (volta ao on, com a fila entregue), `--yolo` (8 horas com seis classes irreversíveis; altamente NÃO recomendado), `--off` e `--status`. Enquanto a bandeira vale, uma linha de banner mostra o estado dela a cada prompt. Roda só no Linux, WSL incluído, e no macOS. Veja [Comandos e parâmetros](Comandos).
- **Uma guarda que só nega:** um hook novo roda antes de cada chamada de ferramenta e só nega. Ele barra o que um agente usaria para ligar a bandeira sozinho, alterar o plugin ou desligá-lo, e não concede nada: sem gates que leiam a bandeira (hooks seus, fora do plugin, que concedem permissões), todo pedido de permissão continua aparecendo. Mesmo sem bandeira, ele nega o controle de terminal, como o `tmux send-keys`, um `claude` interativo aberto por um agente e um comando do Bash com mais de 64 KiB que traga um nome protegido ou rode um shell, um interpretador ou um programa parecido. A conferência de que a ordem veio de você, digitada, é um esforço de defesa, não uma prova; o risco que sobra está declarado no CHANGELOG, em Security.
- **O aviso de fila devida:** quando o `--wake`, ou o `--on` a partir do sono, acorda o projeto, a nota do hook traz a linha `Fila devida`, e a skill entrega a fila antes de seguir.
- **O sono passa a vir do autopilot:** o sono da [/bigtech:eficacia](Skill-eficacia) passa a vir do `/bigtech:autopilot --sleep` e vale só para as sessões daquele projeto. Saem o `vigia.sh dormir`, o `vigia.sh acordar` e a bandeira automática, que ligava o sono quando a tela ficava bloqueada, e a skill eficacia deixa de responder às frases "vou dormir" e "enfileire as perguntas e siga". O timer continua, para a vigia das sessões.
- **Nota de atualização:** um sono ligado pelo antigo `vigia.sh dormir` deixa de valer, então digite `/bigtech:autopilot --sleep`; os itens que já estão na fila saem no `/bigtech:autopilot --wake`. Se você usa o timer da eficacia, rode o `vigia.sh instalar` de novo a partir da pasta da versão nova, porque a cópia antiga ainda segue a tela bloqueada e pode arquivar a fila quando você a desbloqueia.

## O que mudou na versão 2.3.15

Uma versão pequena de correção: só o último número da versão sobe. Os momentos em que os hooks disparam, os comandos e as frases que acionam as skills continuam iguais. Três das quatro correções estão no `--drain` da [/bigtech:tab_pendencias](Skill-tab_pendencias), a opção que trata a seção INBOX do `TODO.md`, a lista de descobertas que ainda não entraram na tabela. Atualize o plugin; o detalhe está no [CHANGELOG](https://github.com/petrinhu/bigtech_plugin/blob/main/CHANGELOG.md).

- **Julgamentos misturados no mesmo arquivo passam:** com `--drain --apply`, você passa na opção `--judgments-json` um arquivo JSON (um formato de texto que um script lê direto) com uma decisão, chamada julgamento, para cada linha da INBOX que ainda não tem uma: `integrate` ou `split` transformam a linha em uma ou mais tarefas da tabela, e `keep` a deixa na INBOX, marcada com um bloco `[triage ...]`. Quando o mesmo arquivo tinha `integrate` ou `split` e também `keep`, o drain falhava sempre com `classifiable_inbox_present`; agora passa.
- **Linhas da INBOX lidas do jeito certo e a nova linha `judgment_keys`:** o bloco `[triage ...]` passa a valer também no começo da linha. Uma linha sem ID (o código curto que identifica cada tarefa, como `LEG-9` em `LEG-9: texto`) mantida com `keep` não perde mais o texto antes do primeiro `:`. Numa linha sem ID que tem `:` no texto, a chave do julgamento, que é o nome que aponta a linha no arquivo JSON, passa a ser o texto inteiro da linha, e não mais o trecho antes do `:`. Copie a chave da nova linha `judgment_keys:` do relatório do drain, que traz todas as chaves completas numa lista em JSON.
- **`todo_audit.py --todo` sem traceback:** num repositório que existe, mas que o plugin não consegue verificar com segurança (veja a 2.3.14, mais abaixo), o `todo_audit.py` chamado com `--todo` terminava com um traceback do Python (a lista longa de linhas de erro que o Python mostra quando um programa quebra). Agora ele mostra a mesma linha curta do caso sem `--todo`, `Repositorio git nao pode ser verificado com seguranca: <motivo>.`, e sai com o mesmo código 1 (o número que indica erro).

## O que mudou na versão 2.3.14

Uma versão de correção de segurança: só o último número da versão sobe. O número de agentes, de skills e de hooks, os momentos em que os hooks disparam, os comandos e as frases que acionam as skills continuam iguais. O detalhe está nas páginas indicadas abaixo.

- **Nota de atualização:** o plugin passa a precisar do Python 3.11 ou mais novo; confira com `python3 --version` (veja a [Instalação](Instalacao)). Se você copiou o hook de frescor da [/bigtech:tab_pendencias](Skill-tab_pendencias) para um projeto, copie os arquivos dele de novo: agora são cinco.
- **Seguro com pasta de projeto vinda de outra pessoa:** um projeto que chega como zip, tar ou pasta copiada traz a pasta `.git` de quem o preparou. As ferramentas da [/bigtech:tab_pendencias](Skill-tab_pendencias) não seguem mais um link (um arquivo que só aponta para outro) plantado ali, e o git roda numa pasta temporária do plugin, sem a configuração e os hooks daquele repositório. Um repositório que o plugin não lê com segurança passa a ser dito não verificável: as ferramentas param, dizem o motivo e não mudam nada.
- **O que você pode notar:** o `--audit` não confere mais a cópia do projeto no servidor remoto; a checagem opcional do travessão barra o commit quando não acha o git (antes, deixava passar) ou não consegue ler o repositório com segurança; e, no Windows, as ferramentas só usam pastas dentro do seu perfil de usuário. A página da [/bigtech:tab_pendencias](Skill-tab_pendencias) explica cada mensagem e o que fazer.

## O que mudou na versão 2.3.12

Uma versão pequena de correção: só o último número da versão sobe. O número de agentes, de skills e de hooks, os momentos em que os hooks disparam, os comandos e as frases que acionam as skills continuam iguais. O detalhe está nas páginas indicadas abaixo.

- **Dois presets novos de TDD, Rust e npm:** os hooks de TDD passam a ter 9 presets (configurações prontas) em vez de 7. Com um arquivo `Cargo.toml` na raiz do projeto, a [/bigtech:proj_software](Skill-proj_software) e a [/bigtech:proj_jogo](Skill-proj_jogo) usam o preset de Rust, `rust-cargo`, que roda o `cargo test` pela fila `pesado`, como em C e C++: sem a fila ou com a fila ocupada, o comando não roda teste, e quando os testes passam do tempo máximo, ele os interrompe; nos dois casos, o guarda só avisa você. Com um arquivo `package.json` que declara um script `test` de verdade (não o texto provisório que o `npm init` grava) e não usa Vitest nem Jest, elas usam o preset de npm, `node-npm`, que roda o `npm test`; Vitest e Jest continuam com prioridade. Em Rust, só contam como teste os arquivos sob `tests/` e os arquivos cujo nome termina em `_test.rs`: um módulo de teste escrito dentro de um arquivo de `src/` (o módulo `#[cfg(test)]`) conta como código de produto, então o guarda pode bloquear uma edição que devia liberar, mas nunca libera uma edição que devia bloquear. Veja os [presets do tdd-runner](Hook-tdd-runner#presets-prontos-por-tecnologia).
- **Mais de uma stack na raiz: a skill pergunta a você:** a stack é a linguagem do projeto junto com a sua ferramenta de teste. Quando a raiz do projeto tem marcas de mais de uma stack com preset (por exemplo, um arquivo `Cargo.toml` e um `package.json` com script de teste de verdade), o plugin não escolhe mais a primeira que encontra, porque o executor de testes errado daria um verde falso. Ele não cria o arquivo de configuração, e a [/bigtech:proj_software](Skill-proj_software) e a [/bigtech:proj_jogo](Skill-proj_jogo) perguntam a você qual stack roda os testes, ou se você escreve o comando de teste à mão (a opção recomendada), ou se o projeto fica sem o guarda. Uma marca sem executor de testes, como o script de teste provisório do `npm init` ou um `composer.json` sem PHPUnit, não conta.
- **Arquivo Python só de ferramentas cede à stack de teste real:** um `pyproject.toml`, `setup.py` ou `requirements*.txt` só faz do projeto uma stack Python de teste quando cita o `pytest` ou quando o repositório tem testes Python. Quando o projeto tem outra stack com preset, como CMake, Jest, Go ou Cargo, um arquivo que só lista ferramentas ou bibliotecas, como ruff ou black, cede a ela; antes, ele dava o preset de Python a um projeto Jest ou Cargo, que então rodava o executor de testes errado. Sozinho, sem outra stack, ele continua dando o preset de Python, como na 2.3.11, para que um projeto Python novo ligue o guarda antes do primeiro teste.
- **C e C++ sem testes no CTest: o plugin para e avisa:** um projeto CMake (o CMake é a ferramenta de build da maioria dos projetos de C e C++) que não registra nenhum teste no CTest (o executor de testes do CMake) não recebe mais o preset de C e C++, porque um `ctest` sem teste passa sempre, e o guarda não guardaria nada. O plugin não cria o arquivo de configuração e mostra uma mensagem que pede para registrar os testes, com `enable_testing()` e `add_test()` ou com o comando de descoberta de testes do seu framework de teste, como o `gtest_discover_tests()`. **Nota de atualização:** na 2.3.11, um projeto assim recebia o preset. Agora, registre os testes e rode de novo o `tdd_init`, o programa que as skills usam para criar o arquivo de configuração do guarda. Isso atualiza a nota da 2.3.11, mais abaixo. Veja [como as skills escolhem o preset](Hook-tdd-runner#como-as-skills-escolhem-o-preset).
- **A fila da eficacia, gravada sem seguir link:** enquanto você está fora, os dois hooks da [/bigtech:eficacia](Skill-eficacia) que gravam na fila (o das perguntas e o dos pedidos de permissão) passam a entregar a gravação a um pequeno ajudante comum. Antes, o arquivo de trava (o que impede duas sessões de gravarem ao mesmo tempo) era aberto de um jeito que seguia um link simbólico (um arquivo que só aponta para outro) e esvaziava o arquivo apontado, e o arquivo da fila era conferido antes de ser aberto, o que deixava um intervalo para trocá-lo por um link. Agora o ajudante confere que a pasta de estado é sua e que só você pode abri-la, abre o arquivo de trava e o da fila sem seguir link simbólico e sem esvaziar a trava, e só grava quando os dois são arquivos comuns seus. Quando uma conferência falha, nada é gravado, o arquivo para onde o link aponta fica intacto e um aviso curto vai para a saída de erro; o hook continua recusando a pergunta ou o pedido como antes.

## O que mudou na versão 2.3.11

Uma versão pequena de correção: só o último número da versão sobe. O número de agentes, de skills e de hooks, os momentos em que os hooks disparam, os comandos e as frases que acionam as skills continuam iguais. O detalhe está nas páginas indicadas abaixo.

- **O guarda de TDD, armado pelo plugin:** a [/bigtech:proj_software](Skill-proj_software) e a [/bigtech:proj_jogo](Skill-proj_jogo) passam a criar o arquivo de configuração do hook [tdd-guard](Hook-tdd-guard) quando o projeto já tem código de produto, nunca numa pasta vazia. O arquivo traz o preset da linguagem detectada, um comando de teste explícito e a lista do que o guarda deixa de fora naquele tipo de projeto, e um arquivo que já existe nunca é sobrescrito. O guarda só passa a agir depois que você aprova a configuração, uma vez, num terminal; a skill não aprova por você, e sim mostra a linha para você rodar. Quando a linguagem não tem preset, a skill pergunta se você escreve o comando de teste à mão ou deixa o projeto sem o guarda.
- **Testes de C e C++ compilados num lugar seguro:** em C e C++, o comando de teste que o plugin escreve compila o projeto antes de rodar os testes. A compilação passa pela fila `pesado` (veja o item seguinte) e acontece só numa pasta privada do seu usuário. Antes de compilar, o comando confere que as pastas dele são pastas de verdade (não links simbólicos), são suas e não podem ser alteradas por outros usuários, para que outro usuário do mesmo computador não consiga plantar ali um arquivo de build que rode código em seu nome. Sem a fila, com a fila ocupada, quando a compilação passa do tempo máximo da fila ou quando a conferência de uma pasta falha, o comando não compila nem roda teste, e o guarda só avisa você. Veja o [tdd-runner](Hook-tdd-runner).
- **Trabalho pesado, um de cada vez:** as skills e os agentes passam a mandar o trabalho pesado (compilação, suíte de testes, teste no navegador e container) pela fila `pesado`, onde ela existe. A fila roda um trabalho pesado por vez no computador, para todos os projetos e sessões. Ela não vem com o plugin: vem da sua própria configuração do Claude Code. Sem ela, cada trabalho só ganha um tempo máximo e a menor prioridade, e nada impede que os trabalhos pesados de sessões diferentes rodem ao mesmo tempo. Veja a [/bigtech:proj_software](Skill-proj_software).
- **Um aviso de dependências mais brando:** quando falta um plugin recomendado, o hook [bigtech-session-init](Hook-bigtech-session-init) passa a dizer que os plugins recomendados não são obrigatórios: o bigtech funciona sem eles, com menos recursos, e o pacote completo, `bigtech-completo`, traz todos. A página de [Instalação](Instalacao) passa a dizer o mesmo. Isso abranda a nota da 2.0.0, mais abaixo.
- **Os testes das ferramentas da tabela, dentro do plugin:** os testes das ferramentas da [/bigtech:tab_pendencias](Skill-tab_pendencias) passam a vir dentro do plugin, e o CI os roda no Linux e no Windows e, a cada lançamento, também no Debian, no Fedora e no Arch. O teste de uma ferramenta que não veio para o plugin aparece como pulado, com o motivo à vista.
- **Outras correções:** a [/bigtech:watchcode](Skill-watchcode) corta em 300 caracteres o texto livre de uma mensagem do kernel sem partir um escape (o código que o JSON usa para escrever um caractere especial), então não grava mais uma linha inválida no arquivo de achados; a suíte de testes dela passa a rodar no CI, só no Linux. No texto em inglês do agente [dr-medico-perito](Agente-dr-medico-perito), "imprudência" passa a "imprudence", o cognato fiel; o texto em português não muda.

## O que mudou na versão 2.3.10

Uma versão pequena de correção: só o último número da versão sobe. O número de agentes, de skills e de hooks e os momentos em que os hooks disparam continuam iguais. O detalhe está nas páginas indicadas abaixo.

- **O prazo da ANPD, delimitado:** os agentes [compliance-legal](Agente-compliance-legal), [Cláudio (CLO)](Agente-claudio-clo) e [Narciso (CISO)](Agente-narciso-ciso), e o manual do pipeline de lançamento, em `docs/house/`, passam a dizer que os 3 dias úteis para comunicar um incidente de segurança à ANPD (a autoridade brasileira de proteção de dados) valem só quando o incidente pode trazer risco ou dano relevante aos titulares, as pessoas a quem os dados pertencem (Resolução CD/ANPD 15/2024, arts. 4 a 6). Nesse caso, os titulares também são avisados no mesmo prazo de 3 dias úteis (art. 9). Isso delimita a nota da 2.3.9, mais abaixo.
- **O vigia lê mais estados da sessão:** o vigia da [/bigtech:eficacia](Skill-eficacia) ganha dois estados novos: Executando, para a sessão que está rodando um comando, e Desconhecida, para a sessão ocupada que não tem o arquivo da conversa nem mudança recente de status. Ele também avisa você quando uma data que ele lê está no futuro, ou quando não consegue usar o próprio registro.
- **Uma fila com menos dados:** enquanto você está fora, a fila da [/bigtech:eficacia](Skill-eficacia) guarda só um resumo de cada comando barrado (o programa, um subcomando simples, quantos argumentos vêm depois e se ele junta vários comandos), nunca o texto dos argumentos. O comando inteiro fica na conversa da sessão.
- **Sinais da tabela em inglês:** os sinais do hook [tab-pendencias-reminder](Hook-tab-pendencias-reminder) chegam ao assistente em inglês e dizem, em forma de ordem, a ação que ele deve tomar.
- **Avisos de TDD em inglês para o assistente:** os avisos dos hooks [tdd-guard](Hook-tdd-guard) e [tdd-runner](Hook-tdd-runner) que não bloqueiam continuam aparecendo na sua tela em português, e a cópia que o assistente recebe passa a vir em inglês, com o mesmo sentido. O detalhe técnico que o plugin escreve entre parênteses sai em inglês nos dois.
- **Testes de TDD só depois da sua aprovação:** o hook [tdd-runner](Hook-tdd-runner) só roda o comando de teste de um projeto depois que você aprova a configuração de TDD dele, uma vez, num terminal; até lá, ele não roda nada e o hook [tdd-guard](Hook-tdd-guard) fica inativo. Uma mudança em qualquer campo da configuração, ou no comando que ela manda rodar, pede uma aprovação nova, e a suíte passa a rodar por no máximo 170 segundos.
- **A checagem do travessão diz o que deixou de fora:** quando a checagem não examina nenhum arquivo do commit, ela passa a listar os arquivos que deixou de fora e o motivo de cada um, até 20 linhas e depois a contagem do resto (+N). Ela mostra só os nomes e os motivos, nunca o conteúdo dos arquivos, e o resultado dela e a linha de contagem não mudam. A checagem faz parte das ferramentas da [/bigtech:tab_pendencias](Skill-tab_pendencias).

## O que mudou da versão 2.3.4 à 2.3.9

São versões pequenas de correção: só o último número da versão sobe. O número de agentes, de skills e de hooks, os momentos em que os hooks disparam, os comandos e as frases que acionam as skills continuam iguais. As versões entre a 2.1.0 e a 2.3.4 estão descritas no [CHANGELOG](https://github.com/petrinhu/bigtech_plugin/blob/main/CHANGELOG.md).

- **Instruções em inglês (2.3.4 a 2.3.7):** o texto que diz a cada agente como trabalhar (o "corpo" dele) passou para inglês. Desde a 2.3.5, os agentes, as skills e os manuais estão todos escritos em inglês dentro do plugin. Os agentes e as skills continuam respondendo a você em português, e você pode seguir escrevendo para eles em português.
- **A checagem do travessão (2.3.8):** uma checagem opcional, parte das ferramentas da [/bigtech:tab_pendencias](Skill-tab_pendencias), roda antes de cada commit (cada ponto salvo na história do projeto) e barra os travessões (o longo e o curto) em texto feito para leitores, como páginas e arquivos README. Agora cada projeto pode incluir mais arquivos nessa regra num arquivo `.no_mdash.json` na raiz. A checagem também passa a vir dentro do plugin, então não depende mais de um arquivo de fora dele.
- **A checagem do travessão no Windows (2.3.9):** no Windows, a checagem do travessão agora acha o git (o programa que guarda a história do projeto), então ela funciona lá também.
- **Verificação automática verde em todas as partes (2.3.9):** o CI (a verificação automática que roda os testes do plugin a cada mudança) passa em todas as suas partes, inclusive o ruff (uma ferramenta que confere o código em Python), o gitleaks (uma ferramenta que procura senhas e chaves esquecidas por engano nos arquivos) e os testes no Windows e no Ubuntu Linux. No lançamento da versão 2.3.9, os testes passaram também no Debian, no Arch e no Fedora, três outras distribuições Linux que o CI só confere a cada lançamento.
- **Uma tabela de tarefas mais segura (2.3.9):** estas correções valem para a [/bigtech:tab_pendencias](Skill-tab_pendencias) quando uma linha da INBOX (a caixa de entrada da tabela, onde as tarefas esperam para ser classificadas) tem o mesmo ID (o código curto que identifica cada tarefa) da tarefa que a skill está tratando. Quando a skill esvazia a INBOX, a conferência final dela agora olha a linha que acabou de gravar. Quando ela acrescenta uma tarefa, mantém as linhas válidas da INBOX com esse ID e recusa as inválidas: na dúvida, ela diz não.
- **Outras correções (2.3.9):** o hook [tdd-guard](Hook-tdd-guard) avisa quando o arquivo de configuração dele tem um valor do tipo errado, como texto onde vai um número; o [Caio (CAIO)](Agente-caio-caio) e o [software-architect](Agente-software-architect) passam a dizer quais pedidos não são deles e qual agente os assume; o prazo para comunicar um incidente de segurança à ANPD (a autoridade brasileira de proteção de dados) passa a ser de 3 dias úteis, conforme o art. 6 da Resolução CD/ANPD 15/2024; e links quebrados da documentação foram corrigidos.

## O que mudou na versão 2.1.0

- **Uma skill nova, `/bigtech:eficacia`:** mais trabalho útil pelo menor gasto quando várias sessões rodam ao mesmo tempo. Um vigia sem modelo de IA, disparado por um timer do sistema, confere as sessões a cada 5 minutos e só avisa você quando uma sai do normal. Veja a [Skill: /bigtech:eficacia](Skill-eficacia).
- **Três hooks novos, a trava "líder dormindo":** enquanto você está fora, perguntas e pedidos de permissão vão para uma fila em vez de deixar a sessão parada, e a sessão segue com o trabalho que não depende de você. Sem a bandeira, os três ficam em silêncio.
- **Opções com `--`:** as ferramentas operacionais recebem as opções com dois traços, por exemplo `/bigtech:watchcode --on` ou `/bigtech:eficacia --gerente`. A forma antiga, sem os traços, continua aceita.
- **O monitor `olhe_agentes` cede a vez** quando o timer da eficácia está ligado, para não haver dois ciclos gastando ao mesmo tempo.
- **Regras mais leves para os agentes:** testes só para a lógica do produto, com o CI (a verificação automática do repositório) como única barreira; um trabalho pesado por vez na máquina; os líderes escrevem uma ordem de serviço fechada, e os agentes operacionais entregam o commit e param; o merge no ramo principal é feito por um agente operacional; e deploy seguro, com uma conferência curta depois de publicar e volta automática à versão anterior se ela falhar duas vezes.
- **Um lembrete mais curto a cada mensagem:** o lembrete do modo agora cabe em 2 linhas.

## O que mudou na versão 2.0.0

- **20 agentes novos:** o time de desenvolvimento de jogos (narrativa incluída), o time de perícia médica e jurídico, o pedagogo, o revisor textual, o diagnóstico Linux, o coach de engenharia e o marketing de produto.
- **11 skills novas:** desenvolvimento de jogo, o caso médico-jurídico, atalhos para os agentes novos, o suporte Linux e três ferramentas operacionais (`watchcode`, `manter_ligado` e `olhe_agentes`).
- **Um pacote completo, com aviso:** o `bigtech-completo` instala o bigtech junto com os plugins recomendados. Sem eles, o plugin fica muito comprometido. Veja a [Instalação](Instalacao).
- **O prefixo faz parte do nome:** toda skill se digita como `/bigtech:<nome>`.
- **O que não faz parte do plugin:** o `github-gossips` saiu do plugin e continua disponível fora dele. O PubMed não faz parte do pacote completo.
- **Um guia para agentes de IA:** um agente de IA que instala o plugin para alguém segue o [LLM.md](https://github.com/petrinhu/bigtech_plugin/blob/main/LLM.md).

## Por onde começar

1. Leia o [Glossário](Glossario) para entender os termos (agente, skill, hook, C-level e outros).
2. Siga a [Instalação](Instalacao) passo a passo.
3. Aprenda o [Uso](Uso) no dia a dia, com exemplos simples.

## Índice

### Páginas didáticas (comece por aqui)

- [Glossário](Glossario): o significado de cada termo técnico, explicado do zero.
- [Instalação](Instalacao): como instalar o plugin, passo a passo.
- [Uso](Uso): como usar no dia a dia, com exemplos.
- [Comandos e parâmetros](Comandos): todos os comandos do plugin, com os parâmetros e exemplos.
- [Modelo de página de agente](_TEMPLATE-agente): o formato que toda página de agente segue (referência para quem mantém a wiki).

### As 16 skills (comandos)

**Orquestração (coordenam vários agentes)**

- [Skill: /bigtech:bigtech](Skill-bigtech): monta a equipe de especialistas e mede o tamanho do projeto.
- [Skill: /bigtech:proj_software](Skill-proj_software): conduz a construção do software do início ao fim.
- [Skill: /bigtech:proj_jogo](Skill-proj_jogo): conduz a criação de um jogo, da game jam ao grande estúdio.
- [Skill: /bigtech:tab_pendencias](Skill-tab_pendencias): organiza a lista de tarefas na melhor ordem.

**Atalhos de agente (chamam um especialista)**

- [Skill: /bigtech:visual-design-director](Skill-visual-design-director): design visual de alta fidelidade, em telas renderizadas.
- [Skill: /bigtech:dr-advogado](Skill-dr-advogado): trabalho jurídico brasileiro.
- [Skill: /bigtech:dr-medico-perito](Skill-dr-medico-perito): perícia médica geral.
- [Skill: /bigtech:dr-medico-psiquiatra](Skill-dr-medico-psiquiatra): psiquiatria forense.
- [Skill: /bigtech:dr-medico-trabalho](Skill-dr-medico-trabalho): medicina do trabalho.
- [Skill: /bigtech:learning-designer](Skill-learning-designer): aulas, atividades e avaliações.
- [Skill: /bigtech:suporte-linux](Skill-suporte-linux): suporte Linux passo a passo, com você junto.

**Orquestrador de caso**

- [Skill: /bigtech:pericia-medica](Skill-pericia-medica): conduz um caso médico-jurídico com os quatro especialistas.

**Ferramentas operacionais**

- [Skill: /bigtech:watchcode](Skill-watchcode): vigia crashes reais enquanto os agentes programam (só Linux com systemd).
- [Skill: /bigtech:manter_ligado](Skill-manter_ligado): mantém a conexão viva com a tampa fechada e salva as sessões com 5% de bateria (só Linux com systemd).
- [Skill: /bigtech:eficacia](Skill-eficacia): mais trabalho útil pelo menor gasto: um vigia sem IA confere as sessões, e as perguntas vão para uma fila enquanto você está fora (o timer só roda em Linux com systemd).
- [Skill: /bigtech:autopilot](Comandos): uma chave de trabalho autônomo no projeto atual, que só você liga, digitando o comando; está descrita na página de comandos (só Linux, WSL incluído, e macOS).

### Os 11 hooks (ganchos automáticos)

- [Hook: tdd-guard](Hook-tdd-guard): impede escrever código de produção sem antes ter um teste que falha.
- [Hook: tdd-runner](Hook-tdd-runner): roda os testes sozinho depois de cada alteração.
- [Hook: bigtech-session-init](Hook-bigtech-session-init): prepara a sessão, carrega os manuais e avisa das dependências que faltam.
- [Hook: bigtech-porte-reminder](Hook-bigtech-porte-reminder): lembra de medir o tamanho do projeto.
- [Hook: tab-pendencias-reminder](Hook-tab-pendencias-reminder): lembra de criar a tabela de tarefas e de mantê-la em dia.
- [Hook: bigtech-reinforce](Hook-bigtech-reinforce): mantém o plugin no modo correto a cada mensagem.
- [Hook: autopilot-cmd](Comandos): lê o comando `/bigtech:autopilot` que você digita, grava a bandeira do autopilot depois da conferência de origem e acrescenta uma linha de banner a cada prompt enquanto a bandeira vale.
- [Hook: autopilot-guarda](Comandos): roda antes de cada chamada de ferramenta e só nega: barra o que um agente usaria para ligar a bandeira do autopilot sozinho, alterar o plugin ou desligá-lo.
- [Hook: lider-dormindo](Skill-eficacia): enquanto você está fora, transforma uma pergunta a você num item de uma fila, para a sessão não parar esperando.
- [Hook: permissao](Skill-eficacia): enquanto você está fora, anota um pedido de permissão na mesma fila e deixa a sessão seguir com outro trabalho.
- [Hook: fim-turno](Skill-eficacia): enquanto você está fora, mantém a sessão trabalhando na próxima tarefa que não depende de você, em vez de parar.

O lembrete da tabela de tarefas tem duas partes, então, por dentro do plugin, são 12 scripts de hook. Os três últimos são a trava "líder dormindo", explicada na página da skill [/bigtech:eficacia](Skill-eficacia); sem a trava, eles ficam em silêncio. No arquivo `hooks/hooks.json`, onde o plugin diz ao Claude Code qual script rodar em cada momento, os 12 scripts ocupam 14 entradas, porque cada parte do lembrete da tabela de tarefas roda em dois momentos: quando a sessão começa e quando você envia uma mensagem.

### Os 71 agentes

Os agentes vêm em duas categorias. A **liderança C-level** (12) decide e coordena; cada um tem nome próprio e cor laranja. Os **operacionais** (59) executam o trabalho e têm cor azul. As cores e camadas estão explicadas no [Glossário](Glossario).

> **Pre-flight da tabela de pendências.** A maioria dos agentes (63 dos 71), ao ser acionada em um projeto, faz uma checagem rápida de início (um "pre-flight"): confere se existe o arquivo `TODO.md` (a tabela de tarefas da skill [/bigtech:tab_pendencias](Skill-tab_pendencias)) na raiz. Se não existir, o agente avisa que recomenda gerá-la antes de prosseguir (sem criá-la sozinho) e segue com a tarefa pedida. Se existir, ele alinha o trabalho à tabela (ondas, IDs e pré-requisitos). Oito agentes não fazem essa checagem: os quatro de perícia médica e jurídico, o pedagogo, o escritor de narrativa, o revisor textual e o diagnóstico Linux. Veja mais em [Uso](Uso).

#### Liderança C-level (12)

| Agente | Cargo | O que cuida |
|---|---|---|
| [Celso (CEO)](Agente-celso-ceo) | CEO | Estratégia e decisão final entre áreas |
| [Capitolino (CPO)](Agente-capitolino-cpo) | CPO | Produto e design |
| [Caetano (CTO)](Agente-caetano-cto) | CTO | Engenharia do produto |
| [Camilo (CMO)](Agente-camilo-cmo) | CMO | Marketing e lançamento |
| [Cosmo (COO)](Agente-cosmo-coo) | COO | Execução no dia a dia entre áreas |
| [Narciso (CISO)](Agente-narciso-ciso) | CISO | Segurança |
| [Cândido (CDO)](Agente-candido-cdo) | CDO | Dados e analytics |
| [Caio (CAIO)](Agente-caio-caio) | CAIO | Inteligência artificial como capacidade |
| [Confúcio (CFO)](Agente-confucio-cfo) | CFO | Finanças e orçamento |
| [Cícero (CRO)](Agente-cicero-cro) | CRO | Receita e vendas |
| [Cláudio (CLO)](Agente-claudio-clo) | CLO | Jurídico |
| [Cosimo (Chief of Staff)](Agente-cosimo-chief-of-staff) | Chief of Staff | Mede o tamanho do projeto e monta a equipe |

#### Operacionais por família (59)

**Engenharia (15)**

- [software-architect](Agente-software-architect): arquiteto de software (desenho geral do sistema).
- [tech-lead](Agente-tech-lead): líder técnico de uma equipe.
- [backend-engineer](Agente-backend-engineer): engenheiro do lado do servidor.
- [frontend-engineer](Agente-frontend-engineer): engenheiro da interface (telas).
- [mobile-engineer](Agente-mobile-engineer): engenheiro de aplicativos de celular.
- [embedded-firmware-engineer](Agente-embedded-firmware-engineer): engenheiro de firmware (software dentro de dispositivos).
- [hardware-engineer](Agente-hardware-engineer): engenheiro de hardware (parte física).
- [linux-diag](Agente-linux-diag): diagnóstico de Linux em modo somente leitura (investiga, não conserta).
- [devops-sre](Agente-devops-sre): operações, automação e confiabilidade.
- [performance-engineer](Agente-performance-engineer): engenheiro de desempenho (velocidade).
- [network-engineer](Agente-network-engineer): engenheiro de redes.
- [network-security-engineer](Agente-network-security-engineer): segurança de redes.
- [security-engineer](Agente-security-engineer): engenheiro de segurança da aplicação.
- [qa-engineer](Agente-qa-engineer): qualidade e testes.
- [release-manager](Agente-release-manager): gerente de lançamentos de versão.

**Dados e IA (4)**

- [data-engineer](Agente-data-engineer): engenheiro de dados (pipelines de dados).
- [data-scientist](Agente-data-scientist): cientista de dados (estatística e modelos).
- [ml-engineer](Agente-ml-engineer): engenheiro de aprendizado de máquina em produção.
- [applied-ai-engineer](Agente-applied-ai-engineer): engenheiro de IA aplicada ao produto.

**Produto, UX e Design (8)**

- [product-manager](Agente-product-manager): gerente de produto.
- [business-analyst](Agente-business-analyst): analista de negócio.
- [ux-researcher](Agente-ux-researcher): pesquisador de experiência do usuário.
- [ux-ui-designer](Agente-ux-ui-designer): designer de interface e experiência.
- [visual-design-director](Agente-visual-design-director): diretor de design visual (mockups de alta fidelidade, renderizados e conferidos por captura de tela automática).
- [ux-writer](Agente-ux-writer): redator de interface (textos dos botões e telas).
- [accessibility-specialist](Agente-accessibility-specialist): especialista em acessibilidade.
- [art-director](Agente-art-director): diretor de arte (arte de jogo e identidade visual da marca).

**Gestão e Pessoas (3)**

- [engineering-manager](Agente-engineering-manager): gerente de engenharia (cuida das pessoas).
- [scrum-master](Agente-scrum-master): facilitador do método ágil.
- [engineering-coach](Agente-engineering-coach): coach de engenharia (desenvolve as habilidades de quem programa, sem cargo de chefia).

**Marketing, Crescimento e Receita (7)**

- [content-seo](Agente-content-seo): conteúdo e otimização para buscadores.
- [pr-comms](Agente-pr-comms): relações públicas e comunicação.
- [growth-engineer](Agente-growth-engineer): engenheiro de crescimento.
- [community-manager](Agente-community-manager): gestor de comunidade.
- [customer-success](Agente-customer-success): sucesso do cliente.
- [revenue-ops](Agente-revenue-ops): operações de receita.
- [product-marketing-manager](Agente-product-marketing-manager): marketing de produto (mensagem, lançamento e material de vendas), o braço operacional do CMO.

**Suporte, Docs, Legal, Educação e i18n (7)**

- [support-engineer](Agente-support-engineer): engenheiro de suporte.
- [technical-writer](Agente-technical-writer): redator técnico (documentação).
- [compliance-legal](Agente-compliance-legal): conformidade e jurídico operacional.
- [internal-auditor](Agente-internal-auditor): auditor interno.
- [i18n-l10n-specialist](Agente-i18n-l10n-specialist): especialista em internacionalização e tradução.
- [revisor-textual](Agente-revisor-textual): revisor de texto (ortografia, gramática e coerência com o cânone do projeto).
- [learning-designer](Agente-learning-designer): pedagogo e designer instrucional (aulas, atividades e avaliações).

**Desenvolvimento de jogos (11)**

- [game-producer](Agente-game-producer): produtor de jogos (cronograma, marcos e riscos).
- [lead-game-designer](Agente-lead-game-designer): diretor de criação (pilares, ciclo central e regras do jogo).
- [economy-designer](Agente-economy-designer): designer de economia (moedas, recompensas e progressão).
- [level-designer](Agente-level-designer): designer de níveis (o espaço e o ritmo de cada fase).
- [narrative-designer](Agente-narrative-designer): designer de narrativa (a estrutura da história).
- [narrative-writer](Agente-narrative-writer): escritor de narrativa (a prosa final).
- [gameplay-engineer](Agente-gameplay-engineer): engenheiro de gameplay (o código das mecânicas).
- [engine-graphics-programmer](Agente-engine-graphics-programmer): programador de engine e gráficos (desenho da tela, shaders e desempenho).
- [game-animator](Agente-game-animator): animador de jogos (movimento e sensação de resposta).
- [3d-artist-rigger](Agente-3d-artist-rigger): artista 3D e rigger (modelos e o esqueleto que os anima).
- [audio-designer-composer](Agente-audio-designer-composer): designer de áudio e compositor (trilha, efeitos e mixagem).

**Perícia médica e jurídico (4)**

- [dr-advogado](Agente-dr-advogado): advogado brasileiro (processos, teses e peças).
- [dr-medico-perito](Agente-dr-medico-perito): médico-perito judicial (laudos, nexo causal e dano).
- [dr-medico-psiquiatra](Agente-dr-medico-psiquiatra): psiquiatra forense (imputabilidade, capacidade civil e dano psíquico).
- [dr-medico-trabalho](Agente-dr-medico-trabalho): médico do trabalho (nexo ocupacional, insalubridade e periculosidade).

---

## Mais informações

- Código-fonte do plugin: [github.com/petrinhu/bigtech_plugin](https://github.com/petrinhu/bigtech_plugin)
- Wiki: [github.com/petrinhu/bigtech_plugin/wiki](https://github.com/petrinhu/bigtech_plugin/wiki)
- Notas da versão: [CHANGELOG](https://github.com/petrinhu/bigtech_plugin/blob/main/CHANGELOG.md)
- Guia para agentes de IA que instalam o plugin: [LLM.md](https://github.com/petrinhu/bigtech_plugin/blob/main/LLM.md)
- Segurança e modelo de confiança: [SECURITY.md](https://github.com/petrinhu/bigtech_plugin/blob/main/SECURITY.md)
- Valores de porte: **`early | scale | bigtech`** (piso **early**; "solo" é um apelido antigo que vira `early`)
- Os manuais de governança completos ficam na pasta `docs/house/` do repositório.
- Licença: Apache-2.0.
