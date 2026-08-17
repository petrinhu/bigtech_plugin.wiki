# Skill: /bigtech

Esta página explica a skill `/bigtech` de forma didática. Se algum termo for novo, consulte o [Glossário](Glossario).

## O que é uma skill

Uma **skill** é um atalho de fluxo pronto no Claude Code. Você digita uma barra e o nome (`/bigtech`) e ela executa vários passos automaticamente. Pense numa skill como um botão que dispara uma rotina inteira.

## O que a /bigtech faz

A `/bigtech` monta a **equipe de especialistas** para o seu projeto, como se montasse o quadro de diretores de uma empresa de software.

Em uma frase: ela aciona o agente **Cosimo** (o Chief of Staff, ou chefe de gabinete), que **mede o tamanho do projeto** (o porte) e devolve um mapa dizendo quais líderes e quais especialistas entram em ação, e em quais fases.

Por que isso importa: construir um produto envolve mais do que programar. Tem produto, design, segurança, marketing, vendas, jurídico, finanças. A `/bigtech` decide quem desse time precisa entrar, sem exagerar.

## Quando usar

Use a `/bigtech` quando pensar em frases como:

- "Quero montar o time para este projeto."
- "Organizar isso como uma empresa (bigtech)."
- "Quem lidera este projeto? Quais especialistas chamar?"
- "Qual o porte (tamanho) deste projeto?"
- "Estruturar a empresa do projeto."

Ela cuida do lado de **negócio e liderança**. A parte de engenharia (programar, testar) ela delega para a skill [/proj_software](Skill-proj_software).

## Como invocar

Dentro do Claude Code, digite uma das formas:

```
/bigtech ./meu-projeto
/bigtech "app de agenda para clinicas"
/bigtech ./meu-projeto --porte early
```

- Na primeira, você aponta para uma pasta de projeto que já existe; o plugin lê os arquivos para entender o contexto.
- Na segunda, você descreve a ideia em palavras, sem precisar de pasta.
- Na terceira, você passa um hint de porte (`early | scale | bigtech`). O alias `--porte solo` é aceito e vira `early` com aviso.

Você também pode dizer apenas, em português, "quero montar o time para este projeto", e o plugin entende.

## A regra de ouro: nada de exagero

O ponto mais importante da `/bigtech` é o **anti-over-engineering** (não complicar mais do que precisa). Um projeto pessoal de uma pessoa **não** recebe 12 diretores. A maioria fica dormente (parada), e só os necessários entram. Quem decide isso é o Cosimo, calibrando sempre pelo porte:

| Porte | Quando usar (orientação) | Quem entra (visão grossa) |
|---|---|---|
| **early** (piso) | Projeto pequeno, pessoal, MVP ou early-stage; também o default quando há dúvida | Núcleo enxuto; a maioria dos C-levels fica dormente |
| **scale** | Produto em crescimento, multi-time, processo formal | Equipe maior; mais líderes e especialistas |
| **bigtech** | Alta complexidade, multi-produto, compliance pesado, org grande | Constelação completa |

**Não existe porte `solo`.** Headcount de 1 pessoa **não** rebaixa o porte: o piso é **early**. Se alguém digitar `--porte solo`, a skill aceita como **alias deprecado**, avisa e normaliza para `early`. Marcadores `.bigtech-porte` novos gravam só `porte=early|scale|bigtech`.

Há uma regra extra de criticidade: um projeto early mas sensível (dinheiro, saúde ou dados pessoais) sobe a guarda de segurança e jurídico mesmo com capacity humana 1.

## Exemplo simples, passo a passo

Imagine que você digita:

```
/bigtech "app de agenda para clinicas"
```

O que acontece:

1. A skill reúne sinais sobre o projeto (tamanho da equipe, se lida com dados sensíveis de pacientes, modelo de negócio). Se faltar informação crítica, ela pergunta uma ou duas coisas.
2. Ela aciona o agente Cosimo, que classifica o porte (por exemplo, "early" com guarda extra por causa de dados de saúde).
3. Cosimo devolve o **mapa de ativação**: quais líderes entram (por exemplo, produto, segurança e jurídico ganham peso por causa dos dados de paciente) e em quais fases.
4. A skill mostra esse mapa para você, de forma legível, antes de acionar qualquer agente, e espera sua aprovação.

## O que você recebe no final

Um mapa claro com:

- O **porte** classificado (`early`, `scale` ou `bigtech`).
- A **variante de pipeline** (o nível de processo, do mais leve ao mais completo).
- Quais líderes C-level entram e quais ficam dormentes.
- Quais especialistas operacionais são acionados.
- A justificativa de por que esse tamanho de equipe, e não mais.

A skill também grava um pequeno arquivo marcador (`.bigtech-porte`) na raiz do projeto, para registrar o porte e silenciar o lembrete automático (veja [Hook: bigtech-porte-reminder](Hook-bigtech-porte-reminder)).

## Relação com as outras skills

- A `/bigtech` delega a construção de código para a [/proj_software](Skill-proj_software).
- Para planejar as tarefas na melhor ordem, ela conversa com a [/tab_pendencias](Skill-tab_pendencias).
- Quando o tamanho do projeto pede design dedicado, ela pode acionar a [/visual-design-director](Skill-visual-design-director), que cuida do visual da interface em alta fidelidade.

---

Veja também o agente que ela aciona: [Cosimo (Chief of Staff)](Agente-cosimo-chief-of-staff). Voltar para a [Home](Home).
