# Skill: /bigtech:visual-design-director

Esta página explica a skill `/bigtech:visual-design-director` de forma didática. Se algum termo for novo, consulte o [Glossário](Glossario).

## O que é uma skill

Uma **skill** é um atalho de fluxo pronto no Claude Code. Você digita uma barra, o prefixo `bigtech:` e o nome (`/bigtech:visual-design-director`), e ela executa vários passos automaticamente. Pense numa skill como um botão que dispara uma rotina inteira.

## O que a /bigtech:visual-design-director faz

A `/bigtech:visual-design-director` é o atalho que aciona o agente **`visual-design-director`** (o Diretor de Design Visual) para cuidar do **visual de um produto** em **alta fidelidade renderizada**.

Alta fidelidade renderizada quer dizer telas de verdade, escritas em HTML e CSS (as linguagens de página da web), e não apenas um rascunho ou uma descrição em texto. Cada tela é conferida por uma **captura de tela automática**, tirada por um programa sem abrir janela na sua área de trabalho (veja o [Glossário](Glossario)). Você recebe o caminho completo do arquivo de cada tela, para abrir quando e onde quiser.

Em uma frase: ela entrega o pedido de design ao agente especialista, que pesquisa tendências atuais, conversa as ideias com você, monta as telas de demonstração com o conteúdo verdadeiro do produto, confere cada uma pela captura automática e avança por partes até virar um documento de design pronto para programar.

## Quando usar

Use a `/bigtech:visual-design-director` quando pensar em frases como:

- "Quero o design visual desta tela."
- "Modernizar a interface, deixar bonito e moderno."
- "Fazer um redesign (refazer o visual) do meu produto."
- "Quero um mockup renderizado (uma tela de demonstração de verdade)."
- "Qual vai ser a paleta de cores da interface?"
- "Como vai ficar a tela?"
- "Quero o dark mode (modo de cores escuras)."
- "Preciso da spec de design (o documento com as decisões visuais)."

## Como invocar

Dentro do Claude Code, digite o comando com o seu pedido. Você pode acrescentar alguns ajustes opcionais:

```
/bigtech:visual-design-director "modernizar o painel de vendas"
/bigtech:visual-design-director "tela de login do app" --modo greenfield
/bigtech:visual-design-director "redesign do site" --escopo produto --stack web
```

O que os ajustes opcionais significam:

- `--modo redesign` ou `--modo greenfield`: se o produto já existe (redesign, refazer o visual) ou se ainda está no planejamento (greenfield, do zero).
- `--escopo tela|fluxo|produto`: o tamanho do trabalho, de uma única tela até o produto inteiro.
- `--stack web|qt|desktop`: a tecnologia alvo onde a interface será construída.

Você também pode dizer apenas, em português, "quero modernizar o visual deste app", e o Claude escolhe esta skill.

## Como ela funciona, passo a passo

Quando você aciona a skill, ela:

1. **Interpreta o pedido:** identifica o produto, o modo (redesign ou greenfield), o escopo e a tecnologia alvo, além de qualquer elemento fixo que não pode mudar (nome, ícone, marca).
2. **Faz um briefing relâmpago só se faltar o essencial:** pergunta de uma a três coisas críticas, sempre com opções concretas e uma recomendação, começando pela personalidade do produto (o tom, a "vibe"). Se o pedido já vier completo, ela pula a pergunta e parte para a produção.
3. **No modo redesign,** lê o código das telas atuais para entender o que existe hoje. Ela não captura a sua tela; se precisar ver como o produto está agora, roda uma cópia isolada e tira a captura automática dela.
4. **Entrega o trabalho ao agente** `visual-design-director`, que pesquisa tendências com fontes, monta os mockups em HTML e CSS e confere cada um pela captura automática.
5. **Conduz a iteração por seção:** avança em etapas, com a sua aprovação visual a cada uma (a paleta de cores, depois a tipografia, a navegação, os componentes, as tabelas, os gráficos, os estados e, enfim, tela a tela).

## O que você recebe no final

- Uma **síntese da pesquisa**, com as fontes citadas.
- Os **mockups** (telas de demonstração) em HTML, entregues pelo caminho completo de cada arquivo e organizados num índice dentro da pasta `docs/design/mockups/`.
- Uma **spec de design versionada** na pasta `docs/design/`: os tokens (as peças reutilizáveis de cor, espaço e tipo) no modo claro e no escuro com os códigos exatos, a navegação, os componentes e uma página por tela, mais o escopo da primeira versão.
- Um **plano de implementação em fases** e a recomendação de entregar a construção ao agente `frontend-engineer` (o engenheiro de interface).

## A regra de ouro: renderizar, não descrever

O ponto mais importante desta skill é que toda proposta visual **vira uma tela de verdade**, renderizada e conferida, nunca só uma descrição. "Imagine um azul moderno" não vale; o azul aparece na tela. O conteúdo é sempre o real do produto (nunca texto de enchimento), porque dados falsos escondem problemas de espaço e de organização. A personalidade do produto é decidida primeiro, porque ela orienta todo o resto. E dois cuidados são piso de qualidade desde o primeiro rascunho: a acessibilidade (contraste suficiente, cor nunca sozinha para dar significado) e o dark mode (o modo escuro, desenhado de propósito, não uma simples inversão de cores).

## Quando NÃO usar (a skill delega a outro)

Esta skill é só para o visual renderizado. Para outras necessidades, o trabalho é de outro agente:

- Jornada do usuário, organização da informação, fluxo ou rascunho em texto: o `ux-ui-designer`.
- Identidade visual da marca, painel de referências (mood board) ou guia de estilo: o `art-director`.
- Os textos da interface (botões, mensagens): o `ux-writer`.
- A revisão profunda de acessibilidade: o `accessibility-specialist`.
- **Construir** a interface na tecnologia real: o `frontend-engineer`.

## Integração com a equipe

Dentro da equipe montada pela [/bigtech:bigtech](Skill-bigtech), o agente produz na fase de design sob o **Capitolino (CPO)**, o diretor de produto, e alinha com o **Caetano (CTO)**, o diretor de tecnologia, na hora de passar o design para a implementação. A própria `/bigtech:bigtech` pode acionar este agente quando o tamanho do projeto pede design dedicado.

Quando esta skill roda na conversa principal, ela aproveita o plugin `superpowers` (brainstorming e plano escrito) e a skill `frontend-design`, que vêm no pacote completo. Sem eles, o design continua, mas perde essas referências (veja o aviso na [Instalação](Instalacao)).

## Relação com as outras skills

- A [/bigtech:bigtech](Skill-bigtech) monta a equipe e pode acionar este agente de design quando o porte do projeto pede.
- A [/bigtech:proj_software](Skill-proj_software) conduz a construção do software; o design feito aqui vira a base visual que o frontend implementa.

---

Veja também o agente que ela aciona: [Diretor de Design Visual (visual-design-director)](Agente-visual-design-director), e os outros agentes de design [ux-ui-designer](Agente-ux-ui-designer) e [art-director](Agente-art-director). Voltar para a [Home](Home).
