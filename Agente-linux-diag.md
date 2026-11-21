# Diagnóstico Linux (linux-diag)

Esta página descreve o agente `linux-diag` de forma didática. Se algum termo for novo, consulte o [Glossário](Glossario).

## O que é / cargo

Este agente é um especialista sênior em diagnóstico de sistemas Linux. Ele **investiga e relata, nunca conserta**: é os olhos, não as mãos. Quem corrige é quem o chamou (a conversa principal ou o especialista da área certa), que conversa com você e confirma cada ação.

## Quando o Claude usa este agente

O Claude Code aciona o diagnóstico Linux quando é preciso descobrir por que algo falha no sistema. Exemplos:

- "Por que este serviço não sobe?"
- "Colete os logs do último boot."
- "O sistema trava de vez em quando, investigue."
- "A rede cai, descubra a causa."
- "Qual versão deste pacote está instalada?"

Quase sempre quem o chama é a skill [/bigtech:suporte-linux](Skill-suporte-linux), para uma coleta grande. Ele **não** é acionado para configurar ou alterar serviços, nem para auditoria de segurança (isso é do [Engenheiro de Segurança](Agente-security-engineer)).

## O que ele faz

- Detecta o ambiente antes de tudo: a distribuição, o kernel, o sistema de inicialização e o gerenciador de pacotes.
- Coleta só o que a tarefa pede: logs do sistema, serviços, rede, disco e a saúde do disco, pacotes, kernel e hardware.
- Confere a versão das ferramentas antes de interpretar a saída, porque as opções mudam entre versões.
- Busca a documentação oficial na web quando o erro foge do que ele conhece, e cita a fonte.
- Trata todo aviso nos logs como um sinal a investigar.
- Devolve um relatório com o ambiente, os fatos coletados, as hipóteses de causa em ordem de probabilidade e as correções possíveis, cada uma com o risco e o jeito de desfazer, **sem executá-las**.

## A fronteira de segurança

Ele nunca roda comando que muda o sistema: nada de instalar ou remover pacote, apagar arquivo, montar disco, parar ou reiniciar serviço, desligar a máquina. Ele nem tem as ferramentas de edição de arquivo. O `sudo -A` (que pede a senha numa janela gráfica) só vale para leitura com privilégio, como ler o diário completo do sistema. Na dúvida se um comando é só leitura, ele não roda e diz qual comando precisaria de privilégio.

## Cor e camada

Cor azul (agente operacional). Família: Engenharia.

## Manuais que ele consulta

- `TOOLING`: o catálogo de ferramentas livres. O kit dele é só de leitura (`strace`, `ss`, `dig`, `tcpdump` e `lynis`). Se faltar uma ferramenta de leitura, ele propõe a instalação a você; nunca instala por conta própria.

## Exemplo de pedido

Você diz: "O Wi-Fi cai toda vez que o notebook volta da suspensão." O agente identifica a distribuição e o driver da placa, lê os logs do momento em que a máquina acordou, encontra o erro do driver, compara com a documentação da versão instalada e devolve duas correções possíveis, com o risco de cada uma e como desfazer. Quem aplica a correção, com a sua confirmação, é a skill [/bigtech:suporte-linux](Skill-suporte-linux).

---

Veja também a skill que o usa, [/bigtech:suporte-linux](Skill-suporte-linux), o [DevOps / SRE](Agente-devops-sre) e o [Engenheiro de Segurança](Agente-security-engineer). Voltar para a [Home](Home).
