# Modelo de página de agente

Esta página é o **modelo** que toda página de agente da wiki segue. Ela serve a quem mantém a documentação (não é sobre um agente específico). O objetivo é que as 71 páginas de agentes tenham a mesma estrutura, o mesmo tom didático para iniciante e a mesma qualidade.

## Padrão de nome de arquivo

Cada agente tem uma página própria. O nome do arquivo (que vira o título da página na wiki do GitHub) segue o padrão:

```
Agente-<slug>.md
```

O `<slug>` é o identificador do agente, igual ao nome do arquivo dele na pasta `agents/` do repositório, sem a extensão `.md`. Exemplos:

- `Agente-celso-ceo.md` para o agente `celso-ceo`.
- `Agente-backend-engineer.md` para o agente `backend-engineer`.
- `Agente-cosimo-chief-of-staff.md` para o agente `cosimo-chief-of-staff`.

Dentro do Claude Code, o agente aparece com o prefixo do plugin (`bigtech:<slug>`, por exemplo `bigtech:celso-ceo`), mas o nome da página usa só o slug. Os links na [Home](Home) já usam esse padrão, então basta criar os arquivos com esses nomes para que os links funcionem.

## Regras de redação (válidas para todas as páginas de agente)

- **Público iniciante.** Escreva para quem nunca programou nem usou o Claude Code. Explique todo jargão ou aponte para o [Glossário](Glossario).
- **Português do Brasil.** Tom direto, frases curtas, voz ativa, com acentuação correta.
- **Sem travessão.** Nunca use o travessão longo nem o curto. Use vírgula, parênteses, dois-pontos ou ponto.
- **Sem dados pessoais.** Não inclua nomes de pessoas reais, e-mails, caminhos de pasta de usuário, nomes de máquina ou de provedor. O único autor público é `petrinhu`.
- **Derive, não copie.** Resuma o conteúdo do arquivo do agente (em `agents/<slug>.md`) com as suas palavras, de forma didática. Não cole o texto cru.
- **Fale com o leitor, não sobre o arquivo.** Escreva "ele faz", "ele consulta", e não "o arquivo do agente diz".
- **Hierarquia de títulos.** Um único título de primeiro nível (`#`) por página; depois `##` para as seções; sem pular níveis.
- **Sempre fechar com links.** Termine com um rodapé que aponta para páginas relacionadas e para a [Home](Home).

## Estrutura de seções

Toda página de agente deve ter, nesta ordem, as seções abaixo. O título de primeiro nível da página é o nome amigável do agente (por exemplo, `# Celso (CEO)` ou `# Engenheiro Backend (backend-engineer)`).

### 1. O que é / cargo
Uma a três frases dizendo, em linguagem simples, qual é o cargo do agente e o que ele representa na empresa. Comece pelo essencial: "Este agente é o [cargo]; ele cuida de [área]."

### 2. Quando o Claude usa este agente
Liste as situações e os pedidos típicos que fazem o Claude Code acionar este agente. Use exemplos de frases que o usuário poderia dizer (por exemplo, "implementar um endpoint", "revisar a segurança", "planejar o lançamento"). Diga também quando ele **não** é acionado e qual agente cuida disso. Isso ajuda o leitor a saber quando esperar este especialista.

### 3. O que ele faz
Explique, em bullets ou parágrafos curtos, as principais responsabilidades do agente, traduzindo o jargão. Foque no valor para o leitor, não numa lista exaustiva. De 4 a 8 pontos costuma bastar. Quando citar um termo técnico, explique-o na hora ou aponte para o [Glossário](Glossario).

### 4. Cor e camada
Diga a cor do agente e o que ela significa:

- **Laranja**: agente de liderança C-level (decide e coordena).
- **Azul**: agente operacional (executa o trabalho).

Indique também a família, quando for operacional. São oito, iguais às do README do plugin: Engenharia; Dados e IA; Produto, UX e Design; Gestão e Pessoas; Marketing, Crescimento e Receita; Suporte, Docs, Legal, Educação e i18n; Desenvolvimento de jogos; Perícia médica e jurídico.

### 5. Manuais que ele consulta
Liste os manuais de governança que este agente lê antes de decidir (eles ficam na pasta `docs/house/` do repositório). Explique em uma linha o que cada manual cobre. Exemplos comuns: `CONTRACT` (padrão de código), `TESTES` (qualidade e testes), `AGILE` (cadência ágil), `DEPLOY_CHECKLIST` (deploy e rollback), `AUDITORIAS` (checklists de revisão), `ORG` (governança e quem decide), `pipeline_release_1.0` (as 12 fases), `TOOLING` (ferramentas livres por agente). Inclua apenas os que aquele agente realmente usa, com base no arquivo dele. Se ele não usa nenhum, escreva "Ele não depende de um manual específico do plugin" e diga o que ele segue no lugar (por exemplo, o cânone do projeto ou as normas da área).

### 6. Exemplo de pedido
Dê um exemplo concreto e simples de algo que o usuário poderia pedir e que acionaria este agente, com uma frase sobre o que ele entregaria em resposta. Mantenha curto e realista.

### Rodapé
Feche com links para agentes relacionados (por exemplo, o C-level que coordena este operacional, ou os operacionais que este C-level aciona) e para a [Home](Home).

## Esqueleto pronto para copiar

```markdown
# <Nome amigável do agente> (<slug>)

Esta página descreve o agente `<slug>` de forma didática. Se algum termo for novo, consulte o [Glossário](Glossario).

## O que é / cargo

<Uma a três frases sobre o cargo e a área de atuação.>

## Quando o Claude usa este agente

<Situações e pedidos típicos, com exemplos de frases do usuário, e o que fica com outro agente.>

## O que ele faz

- <Responsabilidade 1, com jargão explicado.>
- <Responsabilidade 2.>
- <Responsabilidade 3.>
- <Responsabilidade 4.>

## Cor e camada

Cor <laranja|azul> (<liderança C-level|agente operacional>). <Se operacional, citar a família.>

## Manuais que ele consulta

- `<MANUAL>`: <o que cobre>.
- `<MANUAL>`: <o que cobre>.

## Exemplo de pedido

<Frase de exemplo do usuário.> <O que o agente entregaria em resposta.>

---

Veja também <links para agentes relacionados>. Voltar para a [Home](Home).
```

## Fonte do conteúdo

O conteúdo de cada página deriva do arquivo do agente em `agents/<slug>.md` do repositório (em especial o campo `description` do cabeçalho e as seções de mandato e de princípios), resumido em linguagem para iniciante. A cor sai do campo `color` do mesmo arquivo. As famílias seguem o README do plugin, e a relação de delegação entre C-levels e operacionais sai do manual `docs/house/ORG.md`.

---

Voltar para a [Home](Home).
