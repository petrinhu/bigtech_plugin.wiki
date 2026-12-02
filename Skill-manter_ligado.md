# Skill: /bigtech:manter_ligado

Esta página explica a skill `/bigtech:manter_ligado` de forma didática. Se algum termo for novo, consulte o [Glossário](Glossario).

## O que a /bigtech:manter_ligado faz

A `/bigtech:manter_ligado` serve para quando você fecha a tampa do notebook e o põe na mochila, mas quer que o trabalho continue. Ela faz duas coisas:

1. **Mantém a conexão de dados viva com a tampa fechada.** Fechar a tampa deixa de suspender a máquina, então a internet (inclusive a do celular roteado) continua ligada.
2. **Salva o estado das sessões quando a bateria fica baixa.** Com 5% de bateria ou menos, ela guarda uma cópia do estado de todas as sessões registradas. Ela **não desliga nem hiberna** a máquina; só garante que nada se perde.

Com 20% de bateria, ela manda um aviso, no celular (pelo KDE Connect, quando disponível) ou como notificação na área de trabalho.

**Só roda em Linux com systemd.** Em outro sistema, ela para com uma mensagem clara.

## Quando usar

- "Vou pôr o laptop na mochila."
- "Não deixa suspender com a tampa fechada."
- "Salva a sessão se a bateria acabar."

## Como invocar

Dentro do Claude Code:

```
/bigtech:manter_ligado --on
/bigtech:manter_ligado --status
/bigtech:manter_ligado --off
/bigtech:manter_ligado --limpar
```

- `--on`: registra a sessão atual e sobe um guardião único, que segura a suspensão e vigia a bateria.
- `--status`: mostra se está armado (é o padrão, se você não disser nada).
- `--off`: tira a sessão atual do registro. O guardião só cai no último `--off`, quando nenhuma sessão o usa mais, e então a energia volta ao normal.
- `--limpar`: apaga as cópias de sessão guardadas. Como isso apaga arquivos, a skill pede confirmação antes.

A forma antiga, sem `--` (por exemplo, `on`), continua aceita.

## Cuidados

- **Enquanto está ligada, a suspensão automática fica bloqueada.** A bateria descarrega mais rápido do que com a máquina suspensa. Use `--off` assim que não precisar mais.
- O guardião sobe como uma unidade temporária do `systemd --user`: nada fica instalado como serviço permanente.
- O estado fica numa pasta do seu usuário, e as cópias de sessão ficam dentro da sua configuração do Claude Code. O [SECURITY.md](https://github.com/petrinhu/bigtech_plugin/blob/main/SECURITY.md) traz os caminhos exatos.

---

Veja também as outras ferramentas operacionais: [/bigtech:watchcode](Skill-watchcode), [/bigtech:eficacia --sessao](Skill-eficacia) e [/bigtech:eficacia](Skill-eficacia). Voltar para a [Home](Home).
