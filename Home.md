# bigtech: the wiki

*English below · Português abaixo*

> **Campaign status (2026-08-16): CLOSED.** Dual-host improvement campaign (Claude + Grok) finished and audited. Product baseline **v0.2.0**. Closing release: [`campanha/2026-08-16-fechada`](https://github.com/petrinhu/bigtech_plugin/releases/tag/campanha/2026-08-16-fechada) (SHA `6a7b212`). Official host: [github.com/petrinhu/bigtech_plugin](https://github.com/petrinhu/bigtech_plugin) only (no Codeberg/Forgejo). Project **porte** (size band) is **`early | scale | bigtech`** — floor is **early**; the word "solo" is only an informal/deprecated alias that normalizes to `early`, not a porte category.

Welcome to the wiki of **bigtech**, a plugin for Claude Code. This page is the entry point. If you have never used Claude Code, start with the section "What this is, in plain words" and follow the links in the index.

## What this is, in plain words

**Claude Code** is a programming assistant that runs in your terminal (the black command screen of the computer). You talk to it in plain language, and it reads files, writes code, and carries out tasks in your project.

A **plugin** is a package that adds new capabilities to Claude Code, much like installing an app on a phone. The **bigtech** plugin turns Claude Code into something larger: instead of a single generic assistant, it gains **an entire software company inside it**, with 51 specialists (called *agents*), each holding a role.

The core idea: to build real software, knowing how to program is not enough. A technology company has people for product, design, engineering, security, marketing, sales, legal, finance, and operations. The **bigtech** plugin brings all of those roles together as agents that Claude Code can call on as needed.

And there is an important safeguard: the plugin **measures the size of your project** and only turns on the specialists that are needed. A small 200-line program does not need a whole company; it needs one or two people. This avoids what we call *over-engineering* (making things more complicated than the problem requires). See the term in the [Glossary](Glossario).

> **You are in charge.** Whoever installs and operates the plugin is the supreme leader of this company: the "CEO of your bigtech". The agents propose and execute, but the final word on important decisions (what to build, how, how much to spend, what to publish) is always yours. When in doubt, they ask before acting.

## What comes inside the plugin

The plugin bundles three kinds of piece. Each one has its own term, explained in the [Glossary](Glossario):

- **51 agents**: specialists with one role each. 12 are leadership (the "C" level, the *C-level*) and 39 are operational (they do the hands-on work).
- **4 skills** (command skills): shortcuts that you type starting with `/` to trigger ready-made flows. They are `/bigtech`, `/proj_software`, `/tab_pendencias`, and `/visual-design-director`.
- **6 hooks** (automatic hooks): small programs that fire on their own at certain moments (for example, when a session starts or when a file is saved) to enforce quality rules.

## Where to start

1. Read the [Glossary](Glossario) to understand the terms (agent, skill, hook, C-level, and others).
2. Follow the [Installation](Instalacao) step by step.
3. Learn the day-to-day [Usage](Uso), with simple examples.

## Index

### Didactic pages (start here)

- [Glossary](Glossario): the meaning of each technical term, explained from scratch.
- [Installation](Instalacao): how to install the plugin, step by step.
- [Usage](Uso): how to use it day to day, with examples.
- [Agent page template](_TEMPLATE-agente): the format every agent page follows (reference for wiki maintainers).

### The 4 skills (commands)

- [Skill: /bigtech](Skill-bigtech): assembles the team of specialists and measures the size of the project.
- [Skill: /proj_software](Skill-proj_software): drives the building of the software from start to finish.
- [Skill: /tab_pendencias](Skill-tab_pendencias): organizes the task list in the best order.
- [Skill: /visual-design-director](Skill-visual-design-director): drives the high-fidelity visual design of a product, rendered in the browser.

### The 6 hooks (automatic hooks)

- [Hook: tdd-guard](Hook-tdd-guard): prevents writing code without first having a test.
- [Hook: tdd-runner](Hook-tdd-runner): runs the tests on its own after each change.
- [Hook: bigtech-session-init](Hook-bigtech-session-init): prepares the session and loads the manuals.
- [Hook: bigtech-porte-reminder](Hook-bigtech-porte-reminder): reminds you to measure the size of the project.
- [Hook: tab-pendencias-reminder](Hook-tab-pendencias-reminder): reminds you to create the task table once the size has been measured.
- [Hook: bigtech-reinforce](Hook-bigtech-reinforce): keeps the plugin in the correct mode on every message.

### The 51 agents

The agents come in two categories. The **C-level leadership** (12) decides and coordinates; each one has its own name and the color orange. The **operational** ones (39) carry out the work and have the color blue. The colors and layers are explained in the [Glossary](Glossario).

> **Pre-flight of the pending-tasks table.** All 51 agents, when called on a project, run a quick start-up check (a "pre-flight"): they check whether the `TODO.md` file (the task table from the [/tab_pendencias](Skill-tab_pendencias) skill) exists at the root. If it does not exist, the agent warns that it recommends generating it before proceeding (without creating it on its own) and goes on with the requested task. If it exists, it aligns the work with the table (waves, IDs, and prerequisites). See more in [Usage](Uso).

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

#### Operational, by family (39)

**Engineering (14)**

- [software-architect](Agente-software-architect): software architect (overall system design).
- [tech-lead](Agente-tech-lead): technical lead of a team.
- [backend-engineer](Agente-backend-engineer): server-side engineer.
- [frontend-engineer](Agente-frontend-engineer): interface engineer (screens).
- [mobile-engineer](Agente-mobile-engineer): mobile app engineer.
- [embedded-firmware-engineer](Agente-embedded-firmware-engineer): firmware engineer (software inside devices).
- [hardware-engineer](Agente-hardware-engineer): hardware engineer (the physical part).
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
- [applied-ai-engineer](Agente-applied-ai-engineer): applied AI engineer for the product.

**Product, UX, and Design (8)**

- [product-manager](Agente-product-manager): product manager.
- [business-analyst](Agente-business-analyst): business analyst.
- [ux-researcher](Agente-ux-researcher): user experience researcher.
- [ux-ui-designer](Agente-ux-ui-designer): interface and experience designer.
- [ux-writer](Agente-ux-writer): interface writer (button and screen texts).
- [accessibility-specialist](Agente-accessibility-specialist): accessibility specialist.
- [art-director](Agente-art-director): art director.
- [visual-design-director](Agente-visual-design-director): visual design director (high-fidelity mockups rendered in the browser).

**Management and People (2)**

- [engineering-manager](Agente-engineering-manager): engineering manager (looks after the people).
- [scrum-master](Agente-scrum-master): agile method facilitator.

**Marketing, Growth, and Revenue (6)**

- [content-seo](Agente-content-seo): content and search engine optimization.
- [pr-comms](Agente-pr-comms): public relations and communication.
- [growth-engineer](Agente-growth-engineer): growth engineer.
- [community-manager](Agente-community-manager): community manager.
- [customer-success](Agente-customer-success): customer success.
- [revenue-ops](Agente-revenue-ops): revenue operations.

**Support, Docs, Legal, and Languages (5)**

- [support-engineer](Agente-support-engineer): support engineer.
- [technical-writer](Agente-technical-writer): technical writer (documentation).
- [compliance-legal](Agente-compliance-legal): operational compliance and legal.
- [internal-auditor](Agente-internal-auditor): internal auditor.
- [i18n-l10n-specialist](Agente-i18n-l10n-specialist): internationalization and translation specialist.

---

## More information

- Plugin source code: [github.com/petrinhu/bigtech_plugin](https://github.com/petrinhu/bigtech_plugin)
- Wiki: [github.com/petrinhu/bigtech_plugin/wiki](https://github.com/petrinhu/bigtech_plugin/wiki)
- Campaign closing release: [`campanha/2026-08-16-fechada`](https://github.com/petrinhu/bigtech_plugin/releases/tag/campanha/2026-08-16-fechada)
- Product baseline: **v0.2.0** (tag `bigtech--v0.2.0`)
- Project porte values: **`early | scale | bigtech`** (floor **early**; "solo" is a deprecated alias → `early`)
- The full governance manuals live in the `docs/` folder of the repository.
- License: Apache-2.0.

---

# bigtech: a wiki

*English above · Português abaixo*

> **Status da campanha (2026-08-16): FECHADA.** Campanha de melhoria dual-host (Claude + Grok) concluída e auditada. Baseline do produto **v0.2.0**. Release de fechamento: [`campanha/2026-08-16-fechada`](https://github.com/petrinhu/bigtech_plugin/releases/tag/campanha/2026-08-16-fechada) (SHA `6a7b212`). Host oficial: só [github.com/petrinhu/bigtech_plugin](https://github.com/petrinhu/bigtech_plugin) (sem Codeberg/Forgejo). **Porte** do projeto = **`early | scale | bigtech`** — piso **early**; a palavra "solo" é alias informal/deprecado que normaliza para `early`, **não** é categoria de porte.

Bem-vindo à wiki do **bigtech**, um plugin para o Claude Code. Esta página é a porta de entrada. Se você nunca usou o Claude Code, comece pela seção "O que é isto, em palavras simples" e siga pelos links do índice.

## O que é isto, em palavras simples

O **Claude Code** é um assistente de programação que roda no seu terminal (a tela preta de comandos do computador). Você conversa com ele em português, e ele lê arquivos, escreve código e executa tarefas no seu projeto.

Um **plugin** é um pacote que adiciona capacidades novas ao Claude Code, parecido com instalar um aplicativo no celular. O plugin **bigtech** transforma o Claude Code em algo maior: em vez de um único assistente genérico, ele passa a ter uma **empresa de software inteira dentro dele**, com 51 especialistas (chamados de *agentes*), cada um com um cargo.

A ideia central: para construir um produto de software de verdade não basta saber programar. Uma empresa de tecnologia tem gente de produto, design, engenharia, segurança, marketing, vendas, jurídico, finanças e operações. O plugin **bigtech** reúne todos esses papéis em forma de agentes que o Claude Code pode acionar conforme a necessidade.

E tem um cuidado importante: o plugin **mede o tamanho do seu projeto** e só liga os especialistas necessários. Um programa pequeno de 200 linhas não precisa de uma empresa inteira; precisa de uma ou duas pessoas. Isso evita o que chamamos de *over-engineering* (complicar mais do que o problema pede). Veja o termo no [Glossário](Glossario).

> **Você manda.** Quem instala e opera o plugin é o líder supremo desta empresa: o "CEO da sua bigtech". Os agentes propõem e executam, mas a palavra final em decisões importantes (o que construir, como, quanto gastar, o que publicar) é sempre sua. Diante de dúvida, eles perguntam antes de agir.

## O que vem dentro do plugin

O plugin junta três tipos de peça. Cada uma tem um termo próprio, explicado no [Glossário](Glossario):

- **51 agentes** (em inglês, *agents*): especialistas com um cargo cada. 12 são da liderança (nível "C", os *C-level*) e 39 são operacionais (fazem o trabalho de mão na massa).
- **4 skills** (habilidades de comando): atalhos que você digita começando com `/` para acionar fluxos prontos. São `/bigtech`, `/proj_software`, `/tab_pendencias` e `/visual-design-director`.
- **6 hooks** (ganchos automáticos): pequenos programas que disparam sozinhos em certos momentos (por exemplo, ao iniciar uma sessão ou ao salvar um arquivo) para aplicar regras de qualidade.

## Por onde começar

1. Leia o [Glossário](Glossario) para entender os termos (agente, skill, hook, C-level, e outros).
2. Siga a [Instalação](Instalacao) passo a passo.
3. Aprenda o [Uso](Uso) no dia a dia, com exemplos simples.

## Índice

### Páginas didáticas (comece por aqui)

- [Glossário](Glossario): o significado de cada termo técnico, explicado do zero.
- [Instalação](Instalacao): como instalar o plugin, passo a passo.
- [Uso](Uso): como usar no dia a dia, com exemplos.
- [Modelo de página de agente](_TEMPLATE-agente): o formato que toda página de agente segue (referência para quem mantém a wiki).

### As 4 skills (comandos)

- [Skill: /bigtech](Skill-bigtech): monta a equipe de especialistas e mede o tamanho do projeto.
- [Skill: /proj_software](Skill-proj_software): conduz a construção do software do início ao fim.
- [Skill: /tab_pendencias](Skill-tab_pendencias): organiza a lista de tarefas na melhor ordem.
- [Skill: /visual-design-director](Skill-visual-design-director): conduz o design visual de alta fidelidade de um produto, renderizado no navegador.

### Os 6 hooks (ganchos automáticos)

- [Hook: tdd-guard](Hook-tdd-guard): impede escrever código sem antes ter um teste.
- [Hook: tdd-runner](Hook-tdd-runner): roda os testes sozinho depois de cada alteração.
- [Hook: bigtech-session-init](Hook-bigtech-session-init): prepara a sessão e carrega os manuais.
- [Hook: bigtech-porte-reminder](Hook-bigtech-porte-reminder): lembra de medir o tamanho do projeto.
- [Hook: tab-pendencias-reminder](Hook-tab-pendencias-reminder): lembra de criar a tabela de tarefas quando o porte já foi medido.
- [Hook: bigtech-reinforce](Hook-bigtech-reinforce): mantém o plugin no modo correto a cada mensagem.

### Os 51 agentes

Os agentes vêm em duas categorias. A **liderança C-level** (12) decide e coordena; cada um tem nome próprio e cor laranja. Os **operacionais** (39) executam o trabalho e têm cor azul. As cores e camadas estão explicadas no [Glossário](Glossario).

> **Pre-flight da tabela de pendências.** Todos os 51 agentes, ao serem acionados em um projeto, fazem uma checagem rápida de início (um "pre-flight"): conferem se existe o arquivo `TODO.md` (a tabela de tarefas da skill [/tab_pendencias](Skill-tab_pendencias)) na raiz. Se não existir, o agente avisa que recomenda gerá-la antes de prosseguir (sem criá-la sozinho) e segue com a tarefa pedida. Se existir, ele alinha o trabalho à tabela (ondas, IDs e pré-requisitos). Veja mais em [Uso](Uso).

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

#### Operacionais por família (39)

**Engenharia (14)**

- [software-architect](Agente-software-architect): arquiteto de software (desenho geral do sistema).
- [tech-lead](Agente-tech-lead): líder técnico de uma equipe.
- [backend-engineer](Agente-backend-engineer): engenheiro do lado do servidor.
- [frontend-engineer](Agente-frontend-engineer): engenheiro da interface (telas).
- [mobile-engineer](Agente-mobile-engineer): engenheiro de aplicativos de celular.
- [embedded-firmware-engineer](Agente-embedded-firmware-engineer): engenheiro de firmware (software dentro de dispositivos).
- [hardware-engineer](Agente-hardware-engineer): engenheiro de hardware (parte física).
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
- [ux-writer](Agente-ux-writer): redator de interface (textos dos botões e telas).
- [accessibility-specialist](Agente-accessibility-specialist): especialista em acessibilidade.
- [art-director](Agente-art-director): diretor de arte.
- [visual-design-director](Agente-visual-design-director): diretor de design visual (mockups de alta fidelidade renderizados no navegador).

**Gestão e Pessoas (2)**

- [engineering-manager](Agente-engineering-manager): gerente de engenharia (cuida das pessoas).
- [scrum-master](Agente-scrum-master): facilitador do método ágil.

**Marketing, Crescimento e Receita (6)**

- [content-seo](Agente-content-seo): conteúdo e otimização para buscadores.
- [pr-comms](Agente-pr-comms): relações públicas e comunicação.
- [growth-engineer](Agente-growth-engineer): engenheiro de crescimento.
- [community-manager](Agente-community-manager): gestor de comunidade.
- [customer-success](Agente-customer-success): sucesso do cliente.
- [revenue-ops](Agente-revenue-ops): operações de receita.

**Suporte, Docs, Legal e Idiomas (5)**

- [support-engineer](Agente-support-engineer): engenheiro de suporte.
- [technical-writer](Agente-technical-writer): redator técnico (documentação).
- [compliance-legal](Agente-compliance-legal): conformidade e jurídico operacional.
- [internal-auditor](Agente-internal-auditor): auditor interno.
- [i18n-l10n-specialist](Agente-i18n-l10n-specialist): especialista em internacionalização e tradução.

---

## Mais informações

- Código-fonte do plugin: [github.com/petrinhu/bigtech_plugin](https://github.com/petrinhu/bigtech_plugin)
- Wiki: [github.com/petrinhu/bigtech_plugin/wiki](https://github.com/petrinhu/bigtech_plugin/wiki)
- Release de fechamento da campanha: [`campanha/2026-08-16-fechada`](https://github.com/petrinhu/bigtech_plugin/releases/tag/campanha/2026-08-16-fechada)
- Baseline do produto: **v0.2.0** (tag `bigtech--v0.2.0`)
- Valores de porte: **`early | scale | bigtech`** (piso **early**; "solo" é alias deprecado → `early`)
- Os manuais de governança completos ficam na pasta `docs/` do repositório.
- Licença: Apache-2.0.
