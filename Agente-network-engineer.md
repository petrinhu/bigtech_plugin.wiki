# Engenheiro de Redes (network-engineer)

Esta página descreve o agente `network-engineer` de forma didática. Se algum termo for novo, consulte o [Glossário](Glossario).

## O que é / cargo

Este agente é o engenheiro de redes: ele cuida para que os dados cheguem ao destino certo, rápido e pelo caminho mais curto. Rede é o que liga os computadores entre si e à internet. Ele cuida da conectividade, do roteamento (a escolha do caminho dos dados) e da velocidade da rede. É diferente do DevOps/SRE (que monta a infraestrutura) e do engenheiro de segurança de redes (que defende a rede contra ataques).

## Quando o Claude usa este agente

O Claude Code aciona este agente quando o assunto é a rede e a conexão. Exemplos:

- "Desenhe a topologia da rede" (o mapa de como tudo se liga).
- "Configure o roteamento" (por onde os dados passam).
- "Planeje o endereçamento IP / as sub-redes" (os endereços de cada equipamento na rede).
- "Configure o DNS" (o serviço que traduz nomes de site em endereços).
- "Monte um balanceador de carga" (que divide os acessos entre vários servidores).
- "A rede está lenta."

## O que ele faz

- Desenha a topologia: como os equipamentos e serviços se conectam, em camadas e por níveis.
- Configura o roteamento: define o caminho que os dados percorrem para chegar ao destino.
- Planeja o endereçamento: distribui os endereços IP de forma organizada, sem desperdício e sem faltar.
- Cuida dos serviços de rede como o DNS (que traduz "site.com" no endereço do servidor) e o DHCP (que entrega endereços automaticamente).
- Configura o balanceamento de carga: distribui os acessos entre vários servidores para nenhum ficar sobrecarregado, com troca automática se um cair.
- Monta conexões remotas seguras (VPN) entre locais distantes.
- Cuida da rede na nuvem: redes privadas, conexões entre elas e saídas para a internet.
- Mede a velocidade da rede antes de culpá-la, porque a lentidão costuma vir do programa ou do DNS, não da rede em si.

Ele mantém a rede o mais simples possível para o que o projeto precisa, sem exageros (veja *over-engineering* no [Glossário](Glossario)).

## Cor e camada

Cor azul (agente operacional). Família: Engenharia.

## Manuais que ele consulta

- `pipeline_release_1.0`: as fases do projeto onde a infraestrutura e a observação entram.
- `ORG`: governança e quem decide o que (papéis RACI).
- `CONTRACT`: o padrão de código do projeto.
- `DEPLOY_CHECKLIST`: deploy e rollback.

## Exemplo de pedido

Você diz: "Tenho dois escritórios e quero que eles se conectem com segurança e que o site continue no ar se um servidor cair." O engenheiro de redes desenha a topologia, configura uma VPN entre os escritórios, planeja os endereços IP, monta o balanceamento de carga com troca automática e ajusta o DNS para o failover funcionar rápido.

---

Veja também o [Engenheiro de Segurança de Redes](Agente-network-security-engineer) (defesa da rede), o [DevOps / SRE](Agente-devops-sre) (infraestrutura na nuvem) e [Caetano (CTO)](Agente-caetano-cto), o C-level da engenharia. Voltar para a [Home](Home).
