# Skill: /bigtech:watchcode

Esta página explica a skill `/bigtech:watchcode` de forma didática. Se algum termo for novo, consulte o [Glossário](Glossario).

## O que a /bigtech:watchcode faz

A `/bigtech:watchcode` **vigia crashes reais** enquanto os agentes (ou a conversa principal) estão programando. Um crash é quando um programa morre de forma inesperada; veja também o coredump no [Glossário](Glossario).

Ela tem duas partes. Um pequeno programa de fundo (o daemon) lê o diário do sistema e anota o que parece falha. A sessão do Claude Code passa de tempos em tempos, lê essas anotações, classifica cada uma e, no fim, mostra um resumo.

**Só roda em Linux com systemd.**

## O que ela vigia

- **Coredumps:** programas que morreram e deixaram a fotografia da memória.
- **Falta de memória:** processos que o sistema matou por falta de memória, tanto pelo kernel quanto pelo `systemd-oomd` (o vigia de memória do systemd).
- **Falhas da placa de vídeo** atribuíveis a um programa, como a memória de vídeo esgotada.
- **Erros de disco:** disco cheio, erro de leitura ou disco que passou a aceitar só leitura.
- **Esgotamento de processos:** um aviso preventivo quando o número de processos do seu usuário chega perto do limite.

Ruídos conhecidos da sua máquina ficam numa lista local de exceções, `~/.config/bigtech/watchcode_baseline.txt`, que você pode ampliar.

## Como invocar

Dentro do Claude Code:

```
/bigtech:watchcode --on
/bigtech:watchcode --status
/bigtech:watchcode --off
```

- `--on`: liga a vigilância e arma a passagem periódica da sessão (mais ou menos a cada 2 minutos).
- `--status`: mostra se o daemon está no ar.
- `--off`: faz a leitura final, mostra o resumo e desliga.
- `pin` e `unpin`: por padrão, o daemon cai sozinho quando nenhuma sessão o usa mais. O `pin` o mantém no ar mesmo assim (útil num build longo que pausa e volta); o `unpin` desfaz isso.

A forma antiga, sem `--` (por exemplo, `on`), continua aceita. Você também pode dizer "vigia o código enquanto você programa" ou "avisa se algo quebrar".

## O resumo final: um semáforo

Quando os agentes param, ou quando você dá `--off`, a skill confere de verdade se o daemon está no ar e mostra uma de três cores:

- **Verde:** nada anormal no período.
- **Amarelo:** só falhas de fora desta sessão, como outra sessão do Claude ou um programa do sistema, nada que bloqueie o seu build. A skill escreve um relato endereçado a cada outra sessão afetada e um relato para você sobre os programas do sistema.
- **Vermelho:** uma falha desta sessão ou que bloqueia o build, como um compilador morto por falta de memória ou um disco cheio.

No vermelho, ela pergunta se você quer abrir o ciclo de resolução. Se você disser sim, o [Caetano (CTO)](Agente-caetano-cto) investiga a causa e **propõe** a correção, sem aplicá-la, e recomenda se basta um especialista ou se vale o Cosimo montar um time.

## Honestidade na atribuição

Nem toda falha diz de onde veio. Quando o sistema mata um compilador, por exemplo, o registro não traz o projeto de origem. Nesses casos, a skill escreve que a relação com a sua sessão é **presumida** pela hora do evento, não provada.

## Segurança e o que fica na máquina

- O daemon sobe como uma unidade temporária do `systemd --user`. Nada é instalado como serviço permanente, e nada liga sozinho no boot.
- Ele só lê o diário do sistema e os coredumps; não envia nada pela rede.
- O estado fica numa pasta do seu usuário (o diretório de execução ou `~/.cache`). O [SECURITY.md](https://github.com/petrinhu/bigtech_plugin/blob/main/SECURITY.md) traz o detalhe.

---

Veja também o líder que investiga os crashes, [Caetano (CTO)](Agente-caetano-cto), e as outras ferramentas operacionais, [/bigtech:manter_ligado](Skill-manter_ligado), [/bigtech:eficacia --sessao](Skill-eficacia) e [/bigtech:eficacia](Skill-eficacia). Voltar para a [Home](Home).
