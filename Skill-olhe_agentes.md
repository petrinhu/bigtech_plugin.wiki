# Skill: /bigtech:olhe_agentes

Esta página explica a skill `/bigtech:olhe_agentes` de forma didática. Se algum termo for novo, consulte o [Glossário](Glossario).

## O que a /bigtech:olhe_agentes faz

A `/bigtech:olhe_agentes` liga um **monitor dos agentes** da sessão. A cada 5 minutos, o monitor confere se a conversa principal e os agentes estão trabalhando ou se pararam, e por quê. Ele funciona por até 7 dias depois de ligado.

O que ele faz depende do modo autônomo, a autorização para os agentes seguirem sem perguntar dentro de um escopo:

- **Com o modo autônomo ligado:** se todos pararam, o monitor descobre o motivo (um relatório sem resposta, um agente aguardando, um teste vermelho, um build que falhou), resolve só o que o modo autônomo autoriza, registra cada decisão e manda o trabalho seguir. Trabalho de produto ele passa a um agente especialista.
- **Com o modo autônomo desligado:** se o trabalho acabou, ele escreve na tela "trabalho concluído", uma vez. Se não acabou e parou sem ordem sua, ele descobre o motivo, mostra a causa e as opções, e só retoma depois da sua escolha.

Uma parada que **você** ordenou nunca é retomada sem nova ordem sua.

## O que conta como "parado"

Um agente calado há 5 minutos ou mais **e** sem nenhum comando de trabalho rodando. Um agente calado no meio de um build ou de um teste longo está trabalhando, e o monitor não o interrompe.

## Como invocar

Dentro do Claude Code:

```
/bigtech:olhe_agentes --on
/bigtech:olhe_agentes --status
/bigtech:olhe_agentes --off
```

- `--on` (o padrão): liga o monitor e informa a hora do próximo tick, o prazo e se há uma parada sua ativa.
- `--status`: mostra o prazo restante, se há parada sua, o modo autônomo, os agentes em andamento e os comandos de trabalho rodando.
- `--off`: desliga o monitor.

A forma antiga, sem `--` (por exemplo, `on`), continua aceita.

Se o timer da skill [/bigtech:eficacia](Skill-eficacia) estiver ligado, o `--on` não arma o próprio ciclo de 5 minutos: o vigia do timer já cobre as sessões, sem gastar o uso da conta, e a skill sugere `/bigtech:eficacia --gerente`. Assim, não há dois ciclos ao mesmo tempo.

Você também pode dizer "ligue o monitor dos agentes" ou "vigie se os agentes pararam".

## Limite que você precisa conhecer

O monitor vive **dentro da sessão**. Se a janela fechar ou o Claude Code cair, os ticks param junto, e nada de fora retoma a sessão com segurança. Para um monitor que sobreviva a um reinício, a skill oferece um agendador local do seu sistema ou o `/schedule`; a escolha é sua.

## O que ele nunca faz

- Push, merge, tag ou qualquer ação irreversível sem a autorização que o projeto exige.
- Mandar seguir um agente que está trabalhando.
- Retomar uma parada que você ordenou.

O estado do monitor fica numa pasta por projeto, dentro de `~/.config/olhe_agentes/`.

---

Veja também as outras ferramentas operacionais: [/bigtech:watchcode](Skill-watchcode), [/bigtech:manter_ligado](Skill-manter_ligado) e [/bigtech:eficacia](Skill-eficacia). Voltar para a [Home](Home).
