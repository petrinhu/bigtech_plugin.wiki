# Hook: bigtech-reinforce

Esta página explica o hook `bigtech_reinforce.py` de forma didática. Se algum termo for novo, consulte o [Glossário](Glossario).

## O que é um hook

Um **hook** (gancho automático) é um pequeno programa que dispara sozinho em um momento específico, sem você pedir. O **bigtech** traz 11 hooks; este é um deles.

## O que o bigtech-reinforce faz

O `bigtech-reinforce` **mantém o plugin no modo correto** a cada mensagem que você envia. Ele faz uma de duas coisas, nunca as duas ao mesmo tempo:

1. **Reforço** (projeto já classificado): se o projeto já teve o porte medido, ele injeta a cada mensagem um lembrete curto do modo de operação do bigtech, para o assistente não "esquecer" e voltar a agir como um assistente genérico.
2. **Roteamento** (projeto ainda não classificado): se você escreve algo que pede a equipe de liderança (por exemplo, "montar o time", "organizar como bigtech", "quem cuida disso"), ele aponta para a skill [/bigtech:bigtech](Skill-bigtech), que aciona o agente Cosimo.

O nome significa "reforço do bigtech". "Reforço" no sentido de relembrar e firmar o modo de trabalho.

## Quando ele dispara

Ele dispara no evento **UserPromptSubmit**, ou seja, **toda vez que você envia uma mensagem** ao Claude Code. Por isso ele consegue manter o modo firme ao longo da conversa.

## Por que ele existe

Em uma conversa longa, ou com vários plugins e instruções concorrendo, o assistente pode aos poucos se desviar de volta para o comportamento genérico, esquecendo que deveria operar como a equipe de uma empresa. Esse hook resolve o problema de duas formas: relembra o modo a cada mensagem (quando o projeto já foi classificado) e captura os pedidos que deveriam acionar a skill `/bigtech:bigtech` (quando ainda não foi).

O segundo caso resolve uma frustração comum: você pede "a constelação" em palavras, mas ela não é usada. O roteamento garante que o pedido caia na skill certa.

Este hook só roteia para a `/bigtech:bigtech`. A maioria das outras skills, o Claude escolhe pela descrição de cada uma (veja o [Uso](Uso)). Cinco delas só rodam quando você digita o comando: `/bigtech:dr-advogado`, `/bigtech:dr-medico-perito`, `/bigtech:dr-medico-psiquiatra`, `/bigtech:dr-medico-trabalho` e `/bigtech:learning-designer`.

## Como o roteamento reconhece a intenção

Quando o projeto ainda não foi classificado, o hook examina a sua mensagem em busca de palavras que indicam o desejo de montar ou gerenciar a equipe. Ele reconhece termos em português e em inglês, como: "c-level", "bigtech", "constelação", "montar o time", "estruturar a empresa", "orquestrar", "gerente", "gestão", "Cosimo", "Cosmo", entre outros. Se a mensagem casar com algum desses, ele aponta para a `/bigtech:bigtech`.

## Anti-ruído: ele é discreto

O hook foi feito para não incomodar. Ele **nunca** faz as duas coisas (reforço e roteamento) ao mesmo tempo. E, em um projeto ainda não classificado, ele só age se a sua mensagem realmente pedir a equipe; se você está falando de outra coisa, ele fica calado. Esse cuidado evita poluir cada mensagem com lembretes desnecessários.

## Ele nunca trava o seu trabalho

Este hook foi feito para **nunca interromper** o turno. Ele sempre termina sem erro. Se algo der errado, ele simplesmente não injeta nada e segue. É um reforço, nunca um bloqueio.

## Relação com os outros hooks

- O [bigtech-session-init](Hook-bigtech-session-init) e o [bigtech-porte-reminder](Hook-bigtech-porte-reminder) rodam no início da sessão. Este aqui age a cada mensagem, complementando-os ao longo da conversa.

---

Veja também a [Skill: /bigtech:bigtech](Skill-bigtech) e o [Uso](Uso) no dia a dia. Voltar para a [Home](Home).
