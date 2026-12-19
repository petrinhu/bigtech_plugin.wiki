# Installation

*English below · Português abaixo*

This page teaches you how to install the **bigtech** plugin (version 2.3.14) into Claude Code, step by step, without assuming prior knowledge. If a term does not make sense, check the [Glossary](Glossario).

## Before you start

You need to already have **Claude Code** installed and working on your computer. Claude Code runs in the **terminal** (the text command window).

There are two kinds of command on this page:

- The installation commands start with `claude plugin`. You type them in the **regular terminal**, outside Claude Code.
- The commands that start with a slash (`/`), such as `/bigtech:bigtech`, you type **inside** Claude Code, after the installation.

## Step 0: prerequisites per operating system

Before installing, the plugin needs one thing on your machine: **Python 3.11 or newer**, reachable by the name `python3`.

Why? The plugin uses small helper programs called **hooks** (they run automatically at moments like the start of a session). These hooks are written in the **Python** language, and the plugin starts them by calling the command `python3`. If your computer does not understand that command, the hooks do not run and the plugin stays inert (it installs, but does nothing). "Reachable on the PATH" means: when you type `python3` in the terminal, the system finds and runs it. The **PATH** is the list of folders the system searches for commands.

First, check whether you already have it. In the **regular terminal** (not inside Claude Code), type:

```bash
python3 --version
```

If it prints `Python 3.11` or newer, such as `Python 3.12.3`, you are done; skip to Step 1. Since version 2.3.14 the plugin needs Python 3.11 or newer. With an older one, such as the default `python3` of Ubuntu 22.04 (3.10) or Debian 11 (3.9), the `tab_pendencias` reminder stays off and tells the assistant `tab_pendencias: modulo de E/S ausente; hook inativo.`, and the optional dash check before a commit blocks every commit. If it says "command not found" (or similar), or shows a version older than 3.11, follow the part below for your system, and make sure that `python3 --version` shows 3.11 or newer at the end.

### Linux

Python 3 is almost always already installed. In the rare case it is missing, install it with your system's package manager (the program that installs software). Pick the line that matches your distribution:

```bash
sudo apt install python3      # Debian, Ubuntu, Mint
sudo dnf install python3      # Fedora, RHEL
sudo pacman -S python         # Arch, Manjaro
sudo zypper install python3   # openSUSE
```

`sudo` asks for your password because installing system software needs administrator permission. After it finishes, run `python3 --version` again: it must show 3.11 or newer. If it shows an older one, see [Python 3.11 or newer](#python-311-or-newer) below.

### macOS

macOS does not always ship a `python3`, and the one that comes with the Xcode Command Line Tools (Apple's developer toolkit) is still Python 3.9, older than the 3.11 the plugin needs. Get a newer one in one of two ways:

- **Homebrew** (a popular package manager for macOS). If you already have `brew`:
  ```bash
  brew install python
  ```
- **The installer from python.org.** Download the macOS installer from [python.org/downloads](https://www.python.org/downloads/) and run it.

Then open a **new** terminal and run `python3 --version`: it must show 3.11 or newer.

### Windows (native)

This is the case that needs the most attention. The plugin calls the command `python3`, and on Windows not every Python install creates that exact name. You have three options; pick one.

- **Option A (recommended): Python from the Microsoft Store.** Open the Microsoft Store, search for "Python 3", and install the latest version. The Store version automatically registers both the `python3` and `python` aliases, so the plugin finds it with no extra step. Then, in a **new** terminal window, confirm:
  ```
  python3 --version
  ```
- **Option B: the installer from python.org.** This installer gives you `python` and a launcher called `py`, but it does **not** guarantee the name `python3`. So `python3 --version` may fail even though Python is installed. To fix it, the plugin ships a tiny helper file at `bin/python3.cmd` that simply forwards `python3` to `py -3` (or to `python`). Copy that file into a folder that is on your PATH; an easy one that already exists is:
  ```
  %LOCALAPPDATA%\Microsoft\WindowsApps
  ```
  After copying, open a **new** terminal and check `python3 --version`. (If you prefer, you can instead create your own alias; the shim is just the simplest path.)
- **Option C: WSL (Windows Subsystem for Linux).** WSL runs a real Linux inside Windows. If you run Claude Code from WSL, follow the **Linux** instructions above; everything works exactly as on Linux. This is the smoothest option if you are comfortable with WSL.

Whichever option you choose, the goal is the same: `python3 --version` must print 3.11 or newer.

### Python 3.11 or newer

Since version 2.3.14, the plugin needs Python 3.11 or newer. Hooks spawn as `python3`, so the `python3` found on your PATH is the one that must be 3.11 or newer.

Check in the regular terminal (not inside Claude Code):

```bash
python3 --version
```

If it prints `Python 3.11` or newer, such as `Python 3.12.3`, you are done. If it prints an older version, as on Ubuntu 22.04 (3.10) or Debian 11 (3.9), install 3.11 alongside the system Python: on Ubuntu 22.04, through the deadsnakes PPA or uv; on Debian 11, through uv or pyenv.

Do not replace the system `/usr/bin/python3` (for example, with `update-alternatives`): Ubuntu's and Debian's own tools depend on the default Python. The routes below change `python3` for your user only.

#### Ubuntu 22.04 with the deadsnakes PPA

```bash
sudo add-apt-repository ppa:deadsnakes/ppa
sudo apt update
sudo apt install python3.11
```

The PPA installs the `python3.11` command and leaves `python3` alone, still at 3.10. For the hooks to find 3.11 under the name `python3`, create a link in your user's program folder (this step is not on the PPA page):

```bash
mkdir -p ~/.local/bin
ln -s /usr/bin/python3.11 ~/.local/bin/python3
```

Ubuntu's default `~/.profile` puts `~/.local/bin` at the front of the PATH when you log in, if the folder already exists. If you just created it, log out of Ubuntu and log back in.

#### Ubuntu 22.04 or Debian 11 with uv

uv downloads an already built Python, without `sudo`. Install uv:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Without `curl`, use `wget -qO- https://astral.sh/uv/install.sh | sh`. Then open a new terminal and install 3.11:

```bash
uv python install 3.11 --default
```

`--default` puts the `python3` and `python` commands in `~/.local/bin`, in addition to `python3.11`; without it, you only get `python3.11`. The uv documentation marks this option as experimental, and uv may show a warning about it. If `~/.local/bin` is not on your PATH, run `uv python update-shell` and open another terminal.

#### Debian 11 with pyenv

pyenv builds Python from source. First, install the build dependencies (the list already includes `curl` and `git`, which the pyenv installer uses):

```bash
sudo apt update; sudo apt install make build-essential libssl-dev zlib1g-dev \
libbz2-dev libreadline-dev libsqlite3-dev curl git \
libncursesw5-dev xz-utils tk-dev libxml2-dev libxmlsec1-dev libffi-dev liblzma-dev libzstd-dev
```

Install pyenv, set up your shell and restart it:

```bash
curl -fsSL https://pyenv.run | bash
~/.pyenv/bin/pyenv init --install
exec "$SHELL"
```

Install 3.11 and make it your user's default:

```bash
pyenv install 3.11
pyenv global 3.11
```

#### Final check

Open a new terminal and run `python3 --version` again: it should print something like `Python 3.11.18`. If Claude Code was open, close it and start it again from that terminal, so the hooks use the new `python3`.

#### Sources

Commands checked against the official pages on 2026-12-03.

- [deadsnakes PPA on Launchpad](https://launchpad.net/~deadsnakes/+archive/ubuntu/ppa)
- [Ubuntu 22.04 default `~/.profile`](https://git.launchpad.net/ubuntu/+source/bash/plain/debian/skel.profile?h=ubuntu/jammy)
- uv: [installation](https://docs.astral.sh/uv/getting-started/installation/), [installing Python](https://docs.astral.sh/uv/guides/install-python/) and [`python3` and `python` executables](https://docs.astral.sh/uv/concepts/python-versions/#installing-python-executables)
- pyenv: [installation and shell setup](https://github.com/pyenv/pyenv#installation), [version prefix](https://github.com/pyenv/pyenv#prefix-auto-resolution-to-the-latest-version) and [build dependencies](https://github.com/pyenv/pyenv/wiki#suggested-build-environment)

## Step 1: install the full bundle

The plugin lives on GitHub: [github.com/petrinhu/bigtech_plugin](https://github.com/petrinhu/bigtech_plugin). It comes in two forms: the full bundle, `bigtech-completo`, which brings bigtech plus the recommended plugins, and the core alone, `bigtech`. Read the note below before you choose.

**The recommended dependencies are not required:** bigtech works without them, but with fewer features. To get them all, install the full bundle, `bigtech-completo`, which brings everything at once. If you decline the dependencies, know what stops working:

- **Without `superpowers`:** `/bigtech:proj_software` and `visual-design-director`, when they run in the main conversation (not inside an agent), lose the brainstorming (a conversation to settle an unclear request), the written plan, and the test-first cycle (TDD). Engineering agents keep working, just without that reference.
- **Without `playwright`:** the session cannot control a browser (open a page, click, take a screenshot). `accessibility-specialist` loses browser checks. `playwright` downloads the `@playwright/mcp` package from the internet every time its server starts.
- **Without `frontend-design`:** interface design uses only the principles already built into the frontend and visual design agents. You lose the newer, canonical version of the skill. The impact is small.

**How to install.** First add the marketplaces (the catalogs where plugins come from), then install the bundle. If a marketplace is already added, skip its line:

```
claude plugin marketplace add anthropics/claude-plugins-official
claude plugin marketplace add https://github.com/petrinhu/bigtech_plugin
claude plugin install bigtech-completo@petrinhu
```

What each line does:

1. The **first line** adds Anthropic's official marketplace, `claude-plugins-official`. That is where `playwright`, `superpowers`, and `frontend-design` come from.
2. The **second line** adds the marketplace called `petrinhu`, where bigtech comes from. It is like adding an app source before downloading an app.
3. The **third line** installs the full bundle. The success message lists every plugin that came with it, so nothing is installed silently.

The bundle does not bring PubMed. The three medical agents use the PubMed connector from claude.ai when your session has it; without it, they search the official sources on the web.

### Or: decline the dependencies

**To decline the dependencies**, install only the core. No dependency comes with it:

```
claude plugin install bigtech@petrinhu
```

You still need the second line above (the `petrinhu` marketplace) before this command. With the core alone, you lose what the note above describes, and bigtech reminds you of the missing dependencies at the start of each session.

### Limits you should know

- If the full bundle is installed without the marketplaces above, it stays installed but does not load. bigtech warns about this at the start of each session.
- To decline ONE recommended plugin after installing the full bundle, you must uninstall the bundle: `claude plugin uninstall bigtech-completo@petrinhu`. The dependencies stay active after that.
- `claude plugin prune` removes the leftover dependencies, but it also removes `bigtech`, which then has to be installed again.
- `playwright` downloads the `@playwright/mcp` package from the internet at every start. Without network access, the session has no browser.

## Step 2: restart the session

After installing, **close and reopen Claude Code** (restart the session). This is necessary because the plugin has a hook called `bigtech-session-init` that only runs when the session starts. It loads the manuals, prepares the operating mode, and warns you if a recommended dependency is missing. Without restarting, the plugin is not fully active.

See what this hook does in [Hook: bigtech-session-init](Hook-bigtech-session-init).

## Step 3: check that it worked

Check three signs. If any of them fails, the plugin was not installed correctly.

1. **The counts match.** In the regular terminal, run:
   ```
   claude plugin details bigtech@petrinhu
   ```
   In the output, look for the lines `Skills (16)` and `Agents (71)`. The line `Hooks (6)` counts the six moments at which the hooks fire (the events), not the 11 hooks themselves.
2. **The names show up inside Claude Code.** Every agent and skill of the plugin carries the prefix `bigtech:`, the plugin name followed by a colon. Look for a few leadership agents (such as `bigtech:celso-ceo` and `bigtech:caetano-cto`) and for the skills `/bigtech:bigtech`, `/bigtech:proj_software`, and `/bigtech:tab_pendencias`.
3. **The hooks run.** When a new session starts, the plugin injects the path of the manuals into the context. If a recommended dependency is missing, the hook hands the assistant a warning that names it, right at the start of the session. Use the `/plugin` command inside Claude Code to confirm that `bigtech` is active.

## Important warning: name conflicts

This is the most delicate point of the installation. **Check before installing.**

If your Claude Code already has **global** agents, skills, or hooks (the ones in your configuration folder, `~/.claude`, outside any plugin) with the **same names** as the ones the plugin brings, both versions exist at the same time. Claude ends up with two identical specialists to choose from, and the hooks run twice. The most common collision cases:

- Agents with the same name, for example an existing `celso-ceo`.
- Skills with the same name, for example a global skill called `bigtech` or `tab_pendencias`.
- The most serious case: **test hooks with the same name would run twice** (the global version plus the plugin's), which can block or run the test suite in duplicate.

### How to check beforehand

Look for collisions in these three places of your global configuration (`~/.claude`):

1. The `agents` folder: files with the same names as the plugin's agents (the full list is on the [Home](Home) page).
2. The `skills` folder (or `commands`): folders with the names of the plugin's skills, such as `bigtech`, `proj_software`, and `tab_pendencias`.
3. The `hooks` folder: test or governance hooks with the same names (`tdd_guard`, `tdd_runner`, `bigtech_*`).

### If there is a conflict, choose a safe way out

Do not install on top. There are two ways out; the first is the recommended one.

#### Recommended option: isolated profile

Install the plugin in a clean profile, pointing Claude Code to another configuration folder. This is done with an environment variable called `CLAUDE_CONFIG_DIR`. In the terminal, set it before running the installation commands and before opening Claude Code:

```bash
export CLAUDE_CONFIG_DIR="$HOME/.claude-bigtech"
```

In plain words: you create a separate "profile" of Claude Code just for the plugin, without touching your usual profile. Each profile has its own agents, skills, and hooks, without mixing. Set the same variable every time you want to use that profile.

#### Alternative option: remove the globals with the same name

Carefully remove or rename the global agents, skills, and hooks that collide, before installing the plugin. Treat this as a change that deletes things: confirm item by item before removing, because it cannot be easily undone. Do not delete global items that do not collide.

## Alternative: install from inside Claude Code

You can also do Step 1 without leaving Claude Code, with the `/plugin` command. Unlike the commands in Step 1, you type these lines **inside** a Claude Code session, like the commands that start with a slash. They work only in an interactive session in the terminal. If a marketplace is already added, skip its line:

```
/plugin marketplace add anthropics/claude-plugins-official
/plugin marketplace add https://github.com/petrinhu/bigtech_plugin
/plugin install bigtech-completo@petrinhu
```

Inside a session, the last line does not install right away. It opens the `/plugin` panel (a screen inside Claude Code) on the plugin's details, so you can review it first. Then choose the **scope**, which says where the plugin is turned on. The usual choice is **Install for you (user scope)**, which turns it on in every project on your computer. After you choose, the install runs and a summary appears. For the core alone, use `bigtech@petrinhu` in the last line.

If you prefer to browse, type only `/plugin`: the panel opens on the **Discover** tab, which lists the plugins of your marketplaces. The **Marketplaces** tab shows the marketplaces you added.

Then follow Step 2 (restart the session) and Step 3 (check that it worked) as usual.

## Alternative: install from a local copy

Use this method if you have no internet, if the remote registry fails, or if you want to install from a copy you already downloaded.

First, in the regular terminal, clone the repository:

```bash
git clone https://github.com/petrinhu/bigtech_plugin
```

Then register the marketplace from the downloaded folder and install:

```
claude plugin marketplace add /absolute/path/to/bigtech_plugin
claude plugin install bigtech@petrinhu
```

Replace `/absolute/path/to/bigtech_plugin` with the full path of the folder where you downloaded the repository (the folder that contains the file `.claude-plugin/marketplace.json`). The local copy does not add the dependency marketplaces. For the full bundle, first add the official marketplace (the first line of Step 1) and then install `bigtech-completo@petrinhu` instead of `bigtech@petrinhu`.

## How to update

When a new version of bigtech comes out, your copy does not change by itself: by default, Claude Code leaves automatic updates off for third-party marketplaces (the ones that do not come from Anthropic), such as `petrinhu`. You can turn them on: type `/plugin` inside Claude Code, open the **Marketplaces** tab, select `petrinhu`, and turn on automatic updates in its menu. To update by hand, run in the **regular terminal**:

```
claude plugin marketplace update petrinhu
claude plugin update bigtech@petrinhu
claude plugin update bigtech-completo@petrinhu
```

What each line does:

1. The **first line** refreshes the catalog of the `petrinhu` marketplace, so Claude Code learns that a new version exists.
2. The **second line** updates the core, `bigtech`. You have it with either install, because the full bundle installs it too.
3. The **third line** updates the full bundle. Run it only if you installed `bigtech-completo`.

The new version loads when a new session starts. In a session that is already open, type `/reload-plugins` to load it now, or close and reopen Claude Code.

If you installed from a local copy, update the copy instead: run `git pull` inside the folder you downloaded, then `/reload-plugins`, or restart the session.

If you turned on the `eficacia` timer: after you update the plugin, the eficacia status (`/bigtech:eficacia --status`) warns you if the timer's copy is out of date; then run `vigia.sh instalar` again (see the next section).

If you copied the freshness hook of [/bigtech:tab_pendencias](Skill-tab_pendencias) into a project (the recipe that copies its files to the `.githooks/` folder), copy its files again after you update to 2.3.14 or newer. They are five now, and an old copy keeps running without the protections of 2.3.14.

## Optional: turn on the eficacia timer (Linux with systemd only)

The [eficacia](Skill-eficacia) skill has a **timer**: a small program that the system runs every 5 minutes, without any AI model, to check your Claude Code sessions. The timer needs Linux with `systemd --user` (the part of systemd that runs programs for your own user, without administrator permission). Turning it on is optional.

To turn it on, run in the **regular terminal**:

```bash
bash ~/.claude/plugins/cache/petrinhu/bigtech/<version>/skills/eficacia/bin/vigia.sh instalar --intervalo 5
```

`~/.claude/plugins/cache/` is the folder where Claude Code keeps a copy of each installed plugin, with one subfolder per version. Replace `<version>` with the version that `claude plugin list` shows for `bigtech@petrinhu`. To see the whole folder, run `claude plugin list --json` and look at the `installPath` field of `bigtech@petrinhu`. If you installed from a local copy, the plugin folder is the folder you downloaded.

Or let the skill do it: inside Claude Code, type `/bigtech:eficacia --gerente`. It checks whether the timer is on and offers to install it; nothing is installed without your yes. The [eficacia](Skill-eficacia) page explains what else this mode does.

Without the timer, the watch that alerts you when a session stalls stays off. The sleep that you turn on with `/bigtech:autopilot --sleep` and the queue of questions and permission requests do not need the timer and keep working.

After you update the plugin, the eficacia status (`/bigtech:eficacia --status`) warns you if the timer's copy is out of date; run `vigia.sh instalar` again. To turn the timer off, run the same command with `remover` in place of `instalar --intervalo 5`.

## Compatibility

- **Platform.** Works on Linux, macOS, and Windows (native or WSL), but the `autopilot` skill runs only on Linux (WSL included) and macOS: on Windows, native or through Cygwin or MSYS, it refuses every order and writes nothing. The hooks in Python, all but the three of the `eficacia` skill, run on any of them; for them, the one requirement is that `python3` is reachable, in version 3.11 or newer (see [Step 0](#step-0-prerequisites-per-operating-system)). The three hooks of the `eficacia` skill run with `bash` and also call `python3`.
- **Linux with systemd only.** Two skills, `watchcode` and `manter_ligado`, depend on systemd (the service manager of most Linux distributions) and run only on Linux with systemd. On another system, `manter_ligado` stops with a clear message. In the `eficacia` skill, the timer also needs Linux with systemd.
- **Agent tools.** When an agent needs an external tool that is missing (for a test, a scan, a diagram), it may install a general-use command-line tool on its own, and it tells you what it installed. Libraries, models, extensions, browsers, services, and anything that needs administrator rights are installed only with your permission, asked first. Nothing is installed silently.
- **Possible conflict with the `caveman` plugin.** `caveman` compresses communication and can interfere with this plugin's mode reinforcement and routing. The session hook warns you if it detects both active at the same time. Whether to keep `caveman` is your decision; if you keep both, make sure requests for the team still reach `/bigtech:bigtech`.
- **Built for Claude Code.** Other assistants or code CLIs (Gemini CLI, GitHub Copilot CLI, OpenAI Codex, Cursor, Aider, and others) are not supported without their own adaptation. If you are an AI agent installing on behalf of a user, follow [LLM.md](https://github.com/petrinhu/bigtech_plugin/blob/main/LLM.md).

## Security

The hooks in this plugin **run code on your computer**. In particular, the `tdd-runner` hook runs the test command declared by the project you open. This carries the same trust as running `make test` or `npm test` in a repository: the command comes from a file of the project itself.

Before using the plugin in third-party repositories you do not know, check which test command is configured in the project's `.claude/tdd-guard.json` file. Prefer pointing that command at an isolated executor (a container or a sandbox) with a process limit. To turn off TDD control during a session, set the environment variable `TDD_GUARD=off` in the terminal. The repository's [SECURITY.md](https://github.com/petrinhu/bigtech_plugin/blob/main/SECURITY.md) has the full detail.

---

Next step: learn the day-to-day [Usage](Uso). Back to the [Home](Home).

---

# Instalação

*English above · Português abaixo*

Esta página ensina a instalar o plugin **bigtech** (versão 2.3.14) no Claude Code, passo a passo, sem assumir conhecimento prévio. Se um termo não fizer sentido, consulte o [Glossário](Glossario).

## Antes de começar

Você precisa ter o **Claude Code** já instalado e funcionando no seu computador. O Claude Code roda no **terminal** (a janela de comandos de texto).

Há dois tipos de comando nesta página:

- Os comandos de instalação começam com `claude plugin`. Você os digita no **terminal comum**, fora do Claude Code.
- Os comandos que começam com uma barra (`/`), como `/bigtech:bigtech`, você digita **dentro** do Claude Code, depois da instalação.

## Passo 0: pré-requisitos por sistema operacional

Antes de instalar, o plugin precisa de uma coisa na sua máquina: o **Python 3.11 ou mais novo**, alcançável pelo nome `python3`.

Por quê? O plugin usa pequenos programas auxiliares chamados **hooks** (eles rodam sozinhos em momentos como o início de uma sessão). Esses hooks são escritos na linguagem **Python**, e o plugin os inicia chamando o comando `python3`. Se o seu computador não entende esse comando, os hooks não rodam e o plugin fica inerte (ele instala, mas não faz nada). "Alcançável no PATH" quer dizer: quando você digita `python3` no terminal, o sistema encontra e executa. O **PATH** é a lista de pastas onde o sistema procura os comandos.

Primeiro, confira se você já tem. No **terminal comum** (não dentro do Claude Code), digite:

```bash
python3 --version
```

Se aparecer `Python 3.11` ou mais novo, como `Python 3.12.3`, está pronto; pule para o Passo 1. Desde a versão 2.3.14, o plugin precisa do Python 3.11 ou mais novo. Com um mais antigo, como o `python3` padrão do Ubuntu 22.04 (3.10) ou do Debian 11 (3.9), o aviso do `tab_pendencias` fica desligado e diz ao assistente `tab_pendencias: modulo de E/S ausente; hook inativo.`, e a checagem opcional do travessão antes do commit barra todo commit. Se disser "command not found" (ou parecido), ou mostrar uma versão mais antiga que a 3.11, siga a parte abaixo do seu sistema e confira, no fim, se o `python3 --version` mostra 3.11 ou mais novo.

### Linux

O Python 3 quase sempre já vem instalado. No caso raro de faltar, instale com o gerenciador de pacotes do seu sistema (o programa que instala softwares). Escolha a linha que combina com a sua distribuição:

```bash
sudo apt install python3      # Debian, Ubuntu, Mint
sudo dnf install python3      # Fedora, RHEL
sudo pacman -S python         # Arch, Manjaro
sudo zypper install python3   # openSUSE
```

O `sudo` pede a sua senha porque instalar software de sistema precisa de permissão de administrador. Quando terminar, rode `python3 --version` de novo: ele precisa mostrar 3.11 ou mais novo. Se mostrar um mais antigo, veja [Python 3.11 ou mais novo](#python-311-ou-mais-novo), mais abaixo.

### macOS

O macOS nem sempre traz um `python3`, e o que vem com as Xcode Command Line Tools (o kit de desenvolvedor da Apple) ainda é o Python 3.9, mais antigo que o 3.11 de que o plugin precisa. Obtenha um mais novo de uma destas duas formas:

- **Homebrew** (um gerenciador de pacotes popular no macOS). Se você já tem o `brew`:
  ```bash
  brew install python
  ```
- **O instalador do python.org.** Baixe o instalador para macOS em [python.org/downloads](https://www.python.org/downloads/) e rode-o.

Depois abra um terminal **novo** e rode `python3 --version`: ele precisa mostrar 3.11 ou mais novo.

### Windows (nativo)

Este é o caso que mais pede atenção. O plugin chama o comando `python3`, e no Windows nem toda instalação de Python cria esse nome exato. Você tem três opções; escolha uma.

- **Opção A (recomendada): Python da Microsoft Store.** Abra a Microsoft Store, busque por "Python 3" e instale a versão mais recente. A versão da Store registra automaticamente os aliases `python3` e `python`, então o plugin a encontra sem passo extra. Depois, em uma **nova** janela de terminal, confirme:
  ```
  python3 --version
  ```
- **Opção B: o instalador do python.org.** Esse instalador te dá o `python` e um launcher chamado `py`, mas **não** garante o nome `python3`. Por isso `python3 --version` pode falhar mesmo com o Python instalado. Para resolver, o plugin traz um arquivinho auxiliar em `bin/python3.cmd` que simplesmente encaminha o `python3` para o `py -3` (ou para o `python`). Copie esse arquivo para uma pasta que esteja no seu PATH; uma fácil, que já existe, é:
  ```
  %LOCALAPPDATA%\Microsoft\WindowsApps
  ```
  Depois de copiar, abra um terminal **novo** e verifique `python3 --version`. (Se preferir, você pode em vez disso criar o seu próprio alias; o shim é só o caminho mais simples.)
- **Opção C: WSL (Subsistema do Windows para Linux).** O WSL roda um Linux de verdade dentro do Windows. Se você roda o Claude Code pelo WSL, siga as instruções de **Linux** acima; tudo funciona exatamente como no Linux. É a opção mais tranquila se você se sente à vontade com o WSL.

Qualquer que seja a opção, o objetivo é o mesmo: `python3 --version` precisa mostrar 3.11 ou mais novo.

### Python 3.11 ou mais novo

Desde a versão 2.3.14, o plugin precisa do Python 3.11 ou mais novo. Os hooks são invocados como `python3`, então é o `python3` encontrado no PATH que precisa ser 3.11 ou mais novo.

Confira no terminal comum (fora do Claude Code):

```bash
python3 --version
```

Se aparecer `Python 3.11` ou mais novo, como `Python 3.12.3`, está pronto. Se aparecer uma versão mais antiga, como no Ubuntu 22.04 (3.10) ou no Debian 11 (3.9), instale o 3.11 ao lado do Python do sistema: no Ubuntu 22.04, pelo PPA deadsnakes ou pelo uv; no Debian 11, pelo uv ou pelo pyenv.

Não troque o `/usr/bin/python3` do sistema (por exemplo, com `update-alternatives`): ferramentas do próprio Ubuntu e do Debian dependem do Python padrão. Os caminhos abaixo mudam o `python3` só para o seu usuário.

#### Ubuntu 22.04 com o PPA deadsnakes

```bash
sudo add-apt-repository ppa:deadsnakes/ppa
sudo apt update
sudo apt install python3.11
```

O PPA instala o comando `python3.11` e não mexe no `python3`, que continua no 3.10. Para os hooks acharem o 3.11 pelo nome `python3`, crie um link na pasta de programas do seu usuário (este passo não está na página do PPA):

```bash
mkdir -p ~/.local/bin
ln -s /usr/bin/python3.11 ~/.local/bin/python3
```

O `~/.profile` padrão do Ubuntu põe `~/.local/bin` no começo do PATH quando você entra na sessão, se a pasta já existir. Se você acabou de criá-la, encerre a sessão do Ubuntu e entre de novo.

#### Ubuntu 22.04 ou Debian 11 com o uv

O uv baixa um Python já compilado, sem `sudo`. Instale o uv:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Sem `curl`, use `wget -qO- https://astral.sh/uv/install.sh | sh`. Depois, abra um terminal novo e instale o 3.11:

```bash
uv python install 3.11 --default
```

O `--default` põe em `~/.local/bin` os comandos `python3` e `python`, além do `python3.11`; sem ele, você só ganha o `python3.11`. A documentação do uv marca essa opção como experimental, e o uv pode mostrar um aviso disso. Se `~/.local/bin` não estiver no PATH, rode `uv python update-shell` e abra outro terminal.

#### Debian 11 com o pyenv

O pyenv compila o Python a partir do código-fonte. Primeiro, instale as dependências de compilação (a lista já traz o `curl` e o `git`, que o instalador do pyenv usa):

```bash
sudo apt update; sudo apt install make build-essential libssl-dev zlib1g-dev \
libbz2-dev libreadline-dev libsqlite3-dev curl git \
libncursesw5-dev xz-utils tk-dev libxml2-dev libxmlsec1-dev libffi-dev liblzma-dev libzstd-dev
```

Instale o pyenv, configure o shell e reinicie-o:

```bash
curl -fsSL https://pyenv.run | bash
~/.pyenv/bin/pyenv init --install
exec "$SHELL"
```

Instale o 3.11 e deixe-o como padrão do seu usuário:

```bash
pyenv install 3.11
pyenv global 3.11
```

#### Conferir no fim

Abra um terminal novo e rode `python3 --version` de novo: deve aparecer algo como `Python 3.11.18`. Se o Claude Code estava aberto, feche-o e abra de novo a partir desse terminal, para os hooks usarem o `python3` novo.

#### Fontes

Comandos conferidos nas páginas oficiais em 03/12/2026.

- [PPA deadsnakes no Launchpad](https://launchpad.net/~deadsnakes/+archive/ubuntu/ppa)
- [`~/.profile` padrão do Ubuntu 22.04](https://git.launchpad.net/ubuntu/+source/bash/plain/debian/skel.profile?h=ubuntu/jammy)
- uv: [instalação](https://docs.astral.sh/uv/getting-started/installation/), [instalar Python](https://docs.astral.sh/uv/guides/install-python/) e [comandos `python3` e `python`](https://docs.astral.sh/uv/concepts/python-versions/#installing-python-executables)
- pyenv: [instalação e configuração do shell](https://github.com/pyenv/pyenv#installation), [versão pelo prefixo](https://github.com/pyenv/pyenv#prefix-auto-resolution-to-the-latest-version) e [dependências de compilação](https://github.com/pyenv/pyenv/wiki#suggested-build-environment)

## Passo 1: instalar o pacote completo

O plugin mora no GitHub: [github.com/petrinhu/bigtech_plugin](https://github.com/petrinhu/bigtech_plugin). Ele vem de duas formas: o pacote completo, `bigtech-completo`, que traz o bigtech mais os plugins recomendados, e o núcleo sozinho, `bigtech`. Leia o aviso abaixo antes de escolher.

**As dependências recomendadas não são obrigatórias:** o bigtech funciona sem elas, mas com menos recursos. Para ter todas, instale o pacote completo, `bigtech-completo`, que traz tudo de uma vez. Se você recusar as dependências, saiba o que deixa de funcionar:

- **Sem `superpowers`:** o `/bigtech:proj_software` e o `visual-design-director`, quando rodam na conversa principal (não num agent), perdem o brainstorming (a conversa para fechar um pedido ambíguo), o plano escrito e o ciclo de testes antes do código (TDD). Os agents de engenharia continuam funcionando, só sem essa referência.
- **Sem `playwright`:** a sessão não controla o navegador (abrir página, clicar, tirar captura de tela). O `accessibility-specialist` perde a verificação no navegador. O `playwright` baixa o pacote `@playwright/mcp` da internet toda vez que o servidor dele inicia.
- **Sem `frontend-design`:** o design de interface usa só os princípios já embutidos nos agents de frontend e de design visual. Perde-se a versão atualizada da skill. O impacto é pequeno.

**Como instalar.** Primeiro adicione os marketplaces (as lojas de onde os plugins vêm), depois instale o pacote. Se um marketplace já estiver adicionado, pule a linha dele:

```
claude plugin marketplace add anthropics/claude-plugins-official
claude plugin marketplace add https://github.com/petrinhu/bigtech_plugin
claude plugin install bigtech-completo@petrinhu
```

O que cada linha faz:

1. A **primeira linha** adiciona o marketplace oficial da Anthropic, o `claude-plugins-official`. É de lá que vêm o `playwright`, o `superpowers` e o `frontend-design`.
2. A **segunda linha** adiciona o marketplace chamado `petrinhu`, de onde vem o bigtech. É como adicionar uma fonte de aplicativos antes de baixar um app.
3. A **terceira linha** instala o pacote completo. A mensagem de sucesso lista cada plugin que veio junto, então nada é instalado em silêncio.

O pacote não traz o PubMed. Os três agentes médicos usam o conector PubMed do claude.ai quando a sua sessão tem esse conector; sem ele, pesquisam nas fontes oficiais pela web.

### Ou: recusar as dependências

**Para recusar as dependências**, instale só o núcleo. Nenhuma dependência vem junto:

```
claude plugin install bigtech@petrinhu
```

Você ainda precisa da segunda linha acima (o marketplace `petrinhu`) antes deste comando. Só com o núcleo, você perde o que o aviso acima descreve, e o bigtech lembra das dependências que faltam no início de cada sessão.

### Limites que você precisa conhecer

- Se o pacote completo for instalado sem os marketplaces acima, ele fica instalado mas não carrega. O bigtech avisa isso no início de cada sessão.
- Para recusar UM recomendado depois de instalar o pacote completo, é preciso desinstalar o pacote: `claude plugin uninstall bigtech-completo@petrinhu`. As dependências continuam ativas depois disso.
- `claude plugin prune` remove as dependências que sobraram, mas também remove o `bigtech`, que então precisa ser instalado de novo.
- O `playwright` baixa o pacote `@playwright/mcp` da internet a cada início. Se a rede não estiver disponível, a sessão fica sem navegador.

## Passo 2: reiniciar a sessão

Depois de instalar, **feche e abra o Claude Code de novo** (reinicie a sessão). Isso é necessário porque o plugin tem um hook chamado `bigtech-session-init` que só roda quando a sessão começa. Ele carrega os manuais, prepara o modo de operação e avisa se falta alguma dependência recomendada. Sem reiniciar, o plugin não fica plenamente ativo.

Veja o que esse hook faz em [Hook: bigtech-session-init](Hook-bigtech-session-init).

## Passo 3: conferir se deu certo

Confira três sinais. Se algum falhar, o plugin não foi instalado corretamente.

1. **As contagens batem.** No terminal comum, rode:
   ```
   claude plugin details bigtech@petrinhu
   ```
   Na saída, procure as linhas `Skills (16)` e `Agents (71)`. A linha `Hooks (6)` conta os seis momentos em que os hooks disparam (os eventos), não os 11 hooks em si.
2. **Os nomes aparecem dentro do Claude Code.** Todo agente e toda skill do plugin levam o prefixo `bigtech:`, o nome do plugin seguido de dois-pontos. Procure alguns agentes de liderança (como `bigtech:celso-ceo` e `bigtech:caetano-cto`) e as skills `/bigtech:bigtech`, `/bigtech:proj_software` e `/bigtech:tab_pendencias`.
3. **Os hooks rodam.** Ao iniciar uma sessão nova, o plugin injeta no contexto o caminho dos manuais. Se faltar uma dependência recomendada, o hook passa ao assistente um aviso com o nome dela, logo no início da sessão. Use o comando `/plugin` dentro do Claude Code para confirmar que o `bigtech` está ativo.

## Aviso importante: conflito de nomes

Este é o ponto mais delicado da instalação. **Verifique antes de instalar.**

Se o seu Claude Code já tiver agentes, skills ou hooks **globais** (os que ficam na sua pasta de configuração, `~/.claude`, fora de qualquer plugin) com os **mesmos nomes** dos que o plugin traz, as duas versões passam a existir ao mesmo tempo. O Claude fica com dois especialistas iguais para escolher, e os hooks rodam em dobro. Os casos mais comuns de colisão:

- Agentes com nome igual, por exemplo um `celso-ceo` já existente.
- Skills com nome igual, por exemplo uma skill global chamada `bigtech` ou `tab_pendencias`.
- O caso mais grave: **hooks de teste com o mesmo nome rodariam duas vezes** (a versão global mais a do plugin), o que pode bloquear ou rodar a suíte de testes em duplicidade.

### Como verificar antes

Procure colisões nestes três lugares da sua configuração global (`~/.claude`):

1. A pasta `agents`: arquivos com os mesmos nomes dos agentes do plugin (a lista completa está na [Home](Home)).
2. A pasta `skills` (ou `commands`): pastas com os nomes das skills do plugin, como `bigtech`, `proj_software` e `tab_pendencias`.
3. A pasta `hooks`: hooks de teste ou de governança com nomes iguais (`tdd_guard`, `tdd_runner`, `bigtech_*`).

### Se houver conflito, escolha uma saída segura

Não instale por cima. Há duas saídas; a primeira é a recomendada.

#### Opção recomendada: perfil isolado

Instale o plugin em um perfil limpo, apontando o Claude Code para outra pasta de configuração. Isso é feito com uma variável de ambiente chamada `CLAUDE_CONFIG_DIR`. No terminal, defina a variável antes de rodar os comandos de instalação e antes de abrir o Claude Code:

```bash
export CLAUDE_CONFIG_DIR="$HOME/.claude-bigtech"
```

A ideia em palavras simples: você cria um "perfil" separado do Claude Code só para o plugin, sem mexer no seu perfil de sempre. Cada perfil tem seus próprios agentes, skills e hooks, sem se misturar. Defina a mesma variável toda vez que quiser usar esse perfil.

#### Opção alternativa: remover os globais com mesmo nome

Com cuidado, remova ou renomeie os agentes, skills e hooks globais que colidem, antes de instalar o plugin. Trate isso como uma mudança que apaga coisas: confirme item por item antes de remover, porque não dá para desfazer com facilidade. Não apague itens globais que não colidem.

## Alternativa: instalar por dentro do Claude Code

Você também pode fazer o Passo 1 sem sair do Claude Code, com o comando `/plugin`. Ao contrário dos comandos do Passo 1, estas linhas você digita **dentro** de uma sessão do Claude Code, como os comandos que começam com barra. Elas só funcionam numa sessão interativa no terminal. Se um marketplace já estiver adicionado, pule a linha dele:

```
/plugin marketplace add anthropics/claude-plugins-official
/plugin marketplace add https://github.com/petrinhu/bigtech_plugin
/plugin install bigtech-completo@petrinhu
```

Dentro da sessão, a última linha não instala na hora. Ela abre o painel do `/plugin` (uma tela dentro do Claude Code) nos detalhes do plugin, para você revisar antes. Depois, escolha o **escopo**, que diz onde o plugin fica ligado. A escolha comum é **Install for you (user scope)**, que liga o plugin em todos os projetos do seu computador. Depois da escolha, a instalação roda e aparece um resumo. Para só o núcleo, use `bigtech@petrinhu` na última linha.

Se preferir procurar, digite só `/plugin`: o painel abre na aba **Discover**, que lista os plugins dos seus marketplaces. A aba **Marketplaces** mostra os marketplaces que você adicionou.

Depois, siga o Passo 2 (reiniciar a sessão) e o Passo 3 (conferir se deu certo), como sempre.

## Alternativa: instalar a partir de uma cópia local

Use esta forma se você não tem internet, se o registro remoto falhar, ou se quiser instalar de uma cópia que já baixou.

Primeiro, no terminal comum, baixe o repositório:

```bash
git clone https://github.com/petrinhu/bigtech_plugin
```

Depois, registre o marketplace a partir da pasta baixada e instale:

```
claude plugin marketplace add /caminho/absoluto/para/bigtech_plugin
claude plugin install bigtech@petrinhu
```

Troque `/caminho/absoluto/para/bigtech_plugin` pelo caminho completo da pasta onde você baixou o repositório (a pasta que contém o arquivo `.claude-plugin/marketplace.json`). A cópia local não adiciona os marketplaces das dependências. Para o pacote completo, adicione antes o marketplace oficial (a primeira linha do Passo 1) e depois instale `bigtech-completo@petrinhu` em vez de `bigtech@petrinhu`.

## Como atualizar

Quando sai uma versão nova do bigtech, a sua cópia não muda sozinha: por padrão, o Claude Code deixa a atualização automática desligada nos marketplaces de terceiros (os que não vêm da Anthropic), como o `petrinhu`. Você pode ligá-la: digite `/plugin` dentro do Claude Code, abra a aba **Marketplaces**, escolha `petrinhu` e ligue a atualização automática no menu dele. Para atualizar à mão, rode no **terminal comum**:

```
claude plugin marketplace update petrinhu
claude plugin update bigtech@petrinhu
claude plugin update bigtech-completo@petrinhu
```

O que cada linha faz:

1. A **primeira linha** atualiza o catálogo do marketplace `petrinhu`, para o Claude Code saber que existe uma versão nova.
2. A **segunda linha** atualiza o núcleo, o `bigtech`. Você o tem nas duas formas de instalação, porque o pacote completo também o instala.
3. A **terceira linha** atualiza o pacote completo. Rode-a só se você instalou o `bigtech-completo`.

A versão nova carrega quando uma sessão nova começa. Numa sessão que já está aberta, digite `/reload-plugins` para carregá-la agora, ou feche e abra o Claude Code de novo.

Se você instalou a partir de uma cópia local, atualize a cópia: rode `git pull` dentro da pasta que você baixou e depois `/reload-plugins`, ou reinicie a sessão.

Se você ligou o timer da `eficacia`: depois de atualizar o plugin, o status da eficacia (`/bigtech:eficacia --status`) avisa se a cópia do timer ficou velha; aí rode `vigia.sh instalar` de novo (veja a próxima seção).

Se você copiou o hook de frescor da [/bigtech:tab_pendencias](Skill-tab_pendencias) para um projeto (a receita que copia os arquivos dele para a pasta `.githooks/`), copie os arquivos de novo depois de atualizar para a 2.3.14 ou mais nova. Agora são cinco, e uma cópia antiga continua rodando sem as proteções da 2.3.14.

## Opcional: ligar o timer da eficacia (só Linux com systemd)

A skill [eficacia](Skill-eficacia) tem um **timer**: um pequeno programa que o sistema roda a cada 5 minutos, sem nenhum modelo de IA, para conferir as suas sessões do Claude Code. O timer exige Linux com `systemd --user` (a parte do systemd que roda programas para o seu próprio usuário, sem permissão de administrador). Ligá-lo é opcional.

Para ligá-lo, rode no **terminal comum**:

```bash
bash ~/.claude/plugins/cache/petrinhu/bigtech/<versão>/skills/eficacia/bin/vigia.sh instalar --intervalo 5
```

`~/.claude/plugins/cache/` é a pasta onde o Claude Code guarda uma cópia de cada plugin instalado, com uma subpasta por versão. Troque `<versão>` pela versão que o `claude plugin list` mostra para o `bigtech@petrinhu`. Para ver a pasta inteira, rode `claude plugin list --json` e olhe o campo `installPath` do `bigtech@petrinhu`. Se você instalou a partir de uma cópia local, a pasta do plugin é a própria pasta que você baixou.

Ou deixe a skill fazer isso: dentro do Claude Code, digite `/bigtech:eficacia --gerente`. Ela confere se o timer está ligado e oferece instalar; nada é instalado sem o seu sim. A página da [eficacia](Skill-eficacia) explica o que mais esse modo faz.

Sem o timer, a vigia, que avisa quando uma sessão empaca, fica desligada. O sono que você liga com `/bigtech:autopilot --sleep` e a fila de perguntas e de pedidos de permissão não dependem do timer e continuam funcionando.

Depois de atualizar o plugin, o status da eficacia (`/bigtech:eficacia --status`) avisa se a cópia do timer ficou velha; rode `vigia.sh instalar` de novo. Para desligar o timer, rode o mesmo comando com `remover` no lugar de `instalar --intervalo 5`.

## Compatibilidade

- **Plataforma.** Funciona em Linux, macOS e Windows (nativo ou WSL), mas a skill `autopilot` só roda no Linux (WSL incluído) e no macOS: no Windows, nativo ou por Cygwin ou MSYS, ela recusa toda ordem e não grava nada. Os hooks em Python, todos menos os três da skill `eficacia`, rodam em qualquer um deles; para eles, a única exigência é que o `python3` esteja alcançável, na versão 3.11 ou mais nova (veja o [Passo 0](#passo-0-pré-requisitos-por-sistema-operacional)). Os três hooks da skill `eficacia` rodam com `bash` e também chamam o `python3`.
- **Só Linux com systemd.** Duas skills, `watchcode` e `manter_ligado`, dependem do systemd (o gerenciador de serviços da maioria das distribuições Linux) e só rodam em Linux com systemd. Em outro sistema, o `manter_ligado` para com uma mensagem clara. Na skill `eficacia`, o timer também exige Linux com systemd.
- **Ferramentas dos agentes.** Quando um agente precisa de uma ferramenta externa que falta (para um teste, um scan, um diagrama), ele pode instalar sozinho uma ferramenta de linha de comando de uso geral, e avisa o que instalou. Bibliotecas, modelos, extensões, navegadores, serviços e tudo o que precisa de direitos de administrador só são instalados com a sua permissão, perguntada antes. Nada é instalado em silêncio.
- **Possível conflito com o plugin `caveman`.** O `caveman` comprime a comunicação e pode interferir no reforço de modo e no roteamento deste plugin. O hook de sessão avisa caso detecte os dois ativos ao mesmo tempo. Manter ou desativar o `caveman` é decisão sua; se mantiver os dois, garanta que os pedidos da equipe ainda cheguem à `/bigtech:bigtech`.
- **Feito para o Claude Code.** Outros assistentes ou CLIs de código (Gemini CLI, GitHub Copilot CLI, OpenAI Codex, Cursor, Aider e outros) não são suportados sem adaptação própria. Se você é um agente de IA instalando a pedido de um usuário, siga o [LLM.md](https://github.com/petrinhu/bigtech_plugin/blob/main/LLM.md).

## Segurança

Os hooks deste plugin **executam código no seu computador**. Em especial, o hook `tdd-runner` roda o comando de teste declarado pelo projeto que você abrir. Isso tem a mesma confiança de rodar `make test` ou `npm test` em um repositório: o comando vem de um arquivo do próprio projeto.

Antes de usar o plugin em repositórios de terceiros que você não conhece, confira qual comando de teste está configurado no arquivo `.claude/tdd-guard.json` do projeto. Prefira apontar esse comando para um executor isolado (um container ou uma sandbox) com limite de processos. Para desligar o controle de TDD durante uma sessão, defina a variável de ambiente `TDD_GUARD=off` no terminal. O [SECURITY.md](https://github.com/petrinhu/bigtech_plugin/blob/main/SECURITY.md) do repositório traz o detalhe completo.

---

Próximo passo: aprenda o [Uso](Uso) no dia a dia. Voltar para a [Home](Home).
