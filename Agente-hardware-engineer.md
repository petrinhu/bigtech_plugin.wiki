# Engenheiro de Hardware (hardware-engineer)

Esta página descreve o agente `hardware-engineer` de forma didática. Se algum termo for novo, consulte o [Glossário](Glossario).

## O que é / cargo

Este agente é o engenheiro de hardware: ele projeta a parte física e eletrônica dos produtos, os circuitos e as placas (em inglês, *PCB*, a placa de circuito impresso, aquela placa verde cheia de componentes que existe dentro dos aparelhos). O lema dele é: deixar margem de segurança real no projeto, pensar na fabricação desde o primeiro dia e medir com instrumento, sem confiar só na simulação do computador.

## Quando o Claude usa este agente

O Claude Code aciona este agente quando o assunto é eletrônica e parte física. Exemplos:

- "Projete um circuito eletrônico."
- "Desenhe a placa (PCB) deste produto."
- "Monte a lista de componentes (BOM)" (a relação de todas as peças da placa).
- "Qual componente devo escolher?"
- "Preciso reduzir interferência eletromagnética (EMI)."
- "Como passar na certificação da Anatel ou da FCC?" (órgãos que aprovam aparelhos eletrônicos).

## O que ele faz

- Define a arquitetura eletrônica: o diagrama de blocos, a distribuição de energia e quais peças conversam com quais.
- Desenha o esquema do circuito (o "mapa" das ligações elétricas) e o layout da placa (onde cada componente fica e como as trilhas se conectam).
- Escolhe os componentes estudando suas fichas técnicas, com folga de segurança e sempre com uma segunda opção de fornecedor para não depender de um só.
- Projeta a alimentação de energia: que o produto receba a tensão certa, estável e sem esquentar demais.
- Cuida da integridade do sinal: que os dados percorram a placa sem se corromper, mesmo em alta velocidade.
- Trata interferência eletromagnética (EMI): que o aparelho não atrapalhe outros equipamentos nem seja atrapalhado, exigência para passar nas certificações.
- Protege as entradas contra descarga eletrostática (ESD, aquele "choque" que pode queimar componentes).
- Prepara a produção em fábrica e a testabilidade, pensando em custo, montagem e quantos produtos saem bons (rendimento).

## Cor e camada

Cor azul (agente operacional). Família: Engenharia.

## Manuais que ele consulta

- `pipeline_release_1.0`: as fases de engenharia do projeto.
- `ORG`: governança e quem decide o que (papéis RACI).
- `TESTES`: como testar o hardware, incluindo testes de estresse e testes de fábrica.
- `DEPLOY_CHECKLIST`: deploy e rollback, lembrando que mandar uma placa para produção é uma decisão difícil de desfazer.

## Exemplo de pedido

Você diz: "Preciso de uma placa que alimente um sensor por bateria e envie dados, e que passe na certificação da Anatel." O engenheiro de hardware propõe a arquitetura eletrônica, escolhe os componentes com segunda fonte, projeta a alimentação e a placa cuidando da interferência eletromagnética, deixa folga para a certificação e indica os pontos de teste.

---

Veja também o [Engenheiro de Firmware](Agente-embedded-firmware-engineer) (o software que roda dentro do dispositivo), o [Arquiteto de Software](Agente-software-architect) (desenho geral) e [Caetano (CTO)](Agente-caetano-cto), o C-level da engenharia. Voltar para a [Home](Home).
