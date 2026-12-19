# Skill: /bigtech:bigtech

Esta página explica a skill `/bigtech:bigtech` de forma didática. Se algum termo for novo, consulte o [Glossário](Glossario).

## O que é uma skill

Uma **skill** é um atalho de fluxo pronto no Claude Code. Você digita uma barra, o prefixo `bigtech:` e o nome (`/bigtech:bigtech`), e ela executa vários passos automaticamente. Pense numa skill como um botão que dispara uma rotina inteira. O prefixo `bigtech:` é o nome do plugin; ele aparece antes do nome de todas as 16 skills.

## O que a /bigtech:bigtech faz

A `/bigtech:bigtech` monta a **equipe de especialistas** para o seu projeto, como se montasse o quadro de diretores de uma empresa.

Em uma frase: ela aciona o agente **Cosimo** (o Chief of Staff, ou chefe de gabinete), que **mede o tamanho do projeto** (o porte) e devolve um mapa dizendo quais líderes e quais especialistas entram em ação, e em quais fases.

Por que isso importa: construir um produto envolve mais do que programar. Tem produto, design, segurança, marketing, vendas, jurídico, finanças. A `/bigtech:bigtech` decide quem desse time precisa entrar, sem exagerar.

## Quando usar

Use a `/bigtech:bigtech` quando pensar em frases como:

- "Quero montar o time para este projeto."
- "Organizar isso como uma empresa (bigtech)."
- "Quem lidera este projeto? Quais especialistas chamar?"
- "Qual o porte (tamanho) deste projeto?"
- "Estruturar a empresa do projeto."

Ela cuida do lado de **negócio e liderança**. A parte de engenharia (programar, testar) ela passa para a skill [/bigtech:proj_software](Skill-proj_software).

## Como invocar

Dentro do Claude Code, digite uma das formas:

```
/bigtech:bigtech ./meu-projeto
/bigtech:bigtech "app de reservas para uma academia, com pagamento online"
/bigtech:bigtech ./meu-projeto --porte early
/bigtech:bigtech ./meu-projeto --dispatch
```

- Na primeira, você aponta para uma pasta de projeto que já existe; o plugin lê os arquivos para entender o contexto.
- Na segunda, você descreve a ideia em palavras, sem precisar de pasta.
- Na terceira, você passa uma dica de porte (`early | scale | bigtech`). O apelido antigo `--porte solo` é aceito e vira `early`, com aviso.
- Na quarta, `--dispatch` aciona os líderes logo depois do mapa, sem esperar a sua aprovação. Sem essa opção, a skill mostra o mapa e espera você aprovar.

Você também pode dizer apenas, em português, "quero montar o time para este projeto", e o Claude escolhe esta skill.

## A regra de ouro: nada de exagero

O ponto mais importante da `/bigtech:bigtech` é o **anti-over-engineering** (não complicar mais do que precisa). Um projeto pequeno **não** recebe 12 diretores. A maioria fica dormente (parada), e só os necessários entram. Quem decide isso é o Cosimo, calibrando sempre pelo porte:

| Porte | Quando usar (orientação) | Quem entra (visão geral) |
|---|---|---|
| **early** (piso) | Projeto pequeno, pessoal, MVP ou em estágio inicial; também o padrão quando há dúvida | Núcleo enxuto; a maioria dos C-levels fica dormente |
| **scale** | Produto em crescimento, vários times, processo formal | Equipe maior; mais líderes e especialistas |
| **bigtech** | Alta complexidade, vários produtos, conformidade pesada, organização grande | A equipe completa |

**Não existe porte `solo`.** Uma equipe de uma pessoa **não** rebaixa o porte: o piso é **early**. Se alguém digitar `--porte solo`, a skill aceita como **apelido antigo**, avisa e transforma em `early`. Marcadores `.bigtech-porte` novos gravam só `porte=early|scale|bigtech`.

Há uma regra extra de criticidade: um projeto early mas sensível (dinheiro, saúde ou dados pessoais) sobe a guarda de segurança e jurídico, mesmo com uma pessoa só na equipe.

## Exemplo simples, passo a passo

Imagine que você digita:

```
/bigtech:bigtech "app de reservas para uma academia, com pagamento online"
```

O que acontece:

1. A skill reúne sinais sobre o projeto (complexidade, se lida com dinheiro ou dados pessoais, modelo de negócio). Se faltar informação crítica, ela pergunta uma, duas ou três coisas.
2. Ela aciona o agente Cosimo, que classifica o porte (por exemplo, "early", com guarda extra por causa dos pagamentos e dos dados dos alunos).
3. O Cosimo devolve o **mapa de ativação**: quais líderes entram (por exemplo, produto, segurança e jurídico ganham peso por causa do pagamento) e em quais fases.
4. A skill mostra esse mapa para você, de forma legível, antes de acionar qualquer agente, e espera a sua aprovação.

## O que você recebe no final

Um mapa claro com:

- O **porte** classificado (`early`, `scale` ou `bigtech`).
- A **variante de pipeline** (o nível de processo, do mais leve ao mais completo).
- Quais líderes C-level entram e quais ficam dormentes.
- Quais especialistas operacionais são acionados.
- A justificativa de por que esse tamanho de equipe, e não mais.

A skill também grava um pequeno arquivo marcador (`.bigtech-porte`) na raiz do projeto, para registrar o porte e silenciar o lembrete automático (veja [Hook: bigtech-porte-reminder](Hook-bigtech-porte-reminder)). Se as suas regras reservarem a escrita no repositório, ela mostra o texto do marcador em vez de gravá-lo.

## Ela conhece os 71 agentes

Além dos líderes, a skill sabe para onde mandar cada tipo de pedido. O catálogo completo, com os 71 agentes por área e o gatilho de cada um, fica no agente Cosimo. Alguns exemplos de rota:

- Projeto de jogo: [/bigtech:proj_jogo](Skill-proj_jogo).
- Caso médico-jurídico: [/bigtech:pericia-medica](Skill-pericia-medica).
- Ensino e capacitação: [/bigtech:learning-designer](Skill-learning-designer).
- Diagnóstico Linux: [/bigtech:suporte-linux](Skill-suporte-linux).
- Design visual de alta fidelidade: [/bigtech:visual-design-director](Skill-visual-design-director).

## Relação com as outras skills

- A `/bigtech:bigtech` passa a construção de código para a [/bigtech:proj_software](Skill-proj_software).
- Para planejar as tarefas na melhor ordem, ela usa a [/bigtech:tab_pendencias](Skill-tab_pendencias).
- Quando o tamanho do projeto pede design dedicado, ela pode acionar a [/bigtech:visual-design-director](Skill-visual-design-director), que cuida do visual da interface em alta fidelidade.
- A cada marco (fim de fase, lançamento, mudança de complexidade), rode a `/bigtech:bigtech` de novo para conferir se o projeto subiu ou desceu de porte.

---

Veja também o agente que ela aciona: [Cosimo (Chief of Staff)](Agente-cosimo-chief-of-staff). Voltar para a [Home](Home).
