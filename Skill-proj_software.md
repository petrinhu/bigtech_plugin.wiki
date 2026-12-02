# Skill: /bigtech:proj_software

Esta página explica a skill `/bigtech:proj_software` de forma didática. Se algum termo for novo, consulte o [Glossário](Glossario).

## O que a /bigtech:proj_software faz

A `/bigtech:proj_software` conduz a **construção de um software do início ao fim**. Ela organiza o trabalho em 5 grandes fases e aciona, em cada uma, os especialistas certos. É o motor de engenharia do plugin.

O nome vem de "projeto de software". Ela aplica um conceito chamado **SDLC** (ciclo de vida de desenvolvimento de software, veja o [Glossário](Glossario)): as etapas para criar um software, do pensar ao manter.

## Quando usar

Use a `/bigtech:proj_software` quando estiver começando ou tocando a parte técnica de um projeto. Frases típicas:

- "Vou criar um software."
- "Começar um projeto novo."
- "Construir esta funcionalidade."
- "Novo sistema."
- "Qual fluxo seguir para colocar isso em produção."

Se você só descreve a intenção em português ("vou criar um app de cadastro"), o Claude já escolhe esta skill, mesmo sem você digitar o comando.

Ela não é a rota para tudo. Para um jogo, use a [/bigtech:proj_jogo](Skill-proj_jogo); para manutenção de um sistema Linux, a [/bigtech:suporte-linux](Skill-suporte-linux); para planejar as tarefas, a [/bigtech:tab_pendencias](Skill-tab_pendencias).

## Como invocar

Dentro do Claude Code:

```
/bigtech:proj_software
/bigtech:proj_software "API de pagamentos com idempotência"
```

Na segunda forma, você descreve o que quer construir; a skill usa isso para calibrar o tamanho e o time.

## As 5 fases

A skill conduz o software por cinco grandes etapas. O nível de detalhe se ajusta ao tamanho do projeto.

1. **Concepção e desenho:** entender o problema, definir o escopo, projetar a estrutura. Em projeto pequeno, isso é rápido; em projeto grande, é formal.
2. **Implementação:** programar o código. Aqui entram os engenheiros (backend, frontend, mobile, conforme o caso).
3. **Dados e IA:** se o projeto tiver análise de dados ou inteligência artificial, esta fase ativa os especialistas de dados.
4. **Qualidade, segurança e documentação:** testar, revisar a segurança e escrever a documentação.
5. **Operação e sustentação:** colocar no ar, monitorar e manter funcionando.

## A regra de ouro: usar o mínimo necessário

Assim como a [/bigtech:bigtech](Skill-bigtech), a `/bigtech:proj_software` evita exagero. Ela mede o tamanho do projeto em uma escala chamada **níveis S0 a S4** (veja o [Glossário](Glossario)):

| Nível | Tamanho | Quem trabalha |
|---|---|---|
| S0 | script ou protótipo, 1 pessoa | um único agente especialista, o mais próximo da tecnologia do projeto |
| S1 | app pessoal ou MVP | um agente que implementa, mais 2 ou 3 especialistas sob demanda |
| S2 | produto pequeno, equipe inicial | núcleo de engenharia |
| S3 | produto médio, várias equipes | equipe maior, com líderes técnicos |
| S4 | grande, regulado | time completo, processo robusto |

Em todos os níveis, inclusive no S0, quem escreve o código é um agente especialista. A conversa principal (o assistente com quem você fala) só confere: lê, mede, verifica, despacha os agentes e relata a você. Time enxuto continua sendo o objetivo: no S0, é um agente só, não uma equipe.

A skill não chama o time inteiro para um programa de 200 linhas. Ela pergunta de 1 a 3 coisas essenciais (tamanho, criticidade, se há dados sensíveis) e calibra a partir daí.

## Segurança presente desde o início (shift-left)

Um cuidado especial: a skill aplica segurança em **todas as fases**, não só no final. Esse princípio se chama **shift-left** (em português, "puxar para a esquerda", ou seja, antecipar a segurança para o começo). A intensidade se ajusta ao tamanho: um script pessoal quase não precisa; uma API pública precisa de cuidado em cada etapa.

## Testes antes do código

O código de comportamento segue o TDD: primeiro um teste que falha, depois o código que o faz passar (veja o [Glossário](Glossario)). A exceção precisa ser declarada, como num protótipo que será jogado fora. A cobertura de testes é consequência desse hábito, não uma meta numérica.

### O guarda de TDD, armado pela skill

Desde a versão 2.3.11, a skill arma o [guarda de TDD](Hook-tdd-guard) quando o projeto já tem código de produto: por exemplo, no fim da montagem inicial, depois que existem o primeiro código de produção e o teste dele. Nunca numa pasta vazia.

1. Ela cria o arquivo `.claude/tdd-guard.json` com o preset da linguagem detectada (são 9; veja os [presets do tdd-runner](Hook-tdd-runner#presets-prontos-por-tecnologia)), um comando de teste explícito e a lista do que o guarda deixa de fora naquele tipo de projeto: interface declarativa, adaptadores que só repassam chamadas ao sistema operacional, protótipos descartáveis, scripts avulsos, configuração e build, e assets. Um arquivo que já existe nunca é sobrescrito.
2. Se a linguagem ainda não foi detectada porque o projeto não tem código de produto, ela tenta de novo mais tarde, sem perguntar. Se o projeto já tem código de produto e a linguagem não tem preset, ela pergunta se você escreve o comando de teste à mão (a opção recomendada) ou deixa o projeto sem o guarda. Desde a versão 2.3.12, quando a raiz tem mais de uma stack (a linguagem com a sua ferramenta de teste) com preset, por exemplo um `Cargo.toml` e um `package.json` com script de teste de verdade, ela também pergunta: qual stack roda os testes, ou se você escreve o comando de teste à mão (a opção recomendada), ou se o projeto fica sem o guarda. Ela não inventa um preset nem escolhe uma stack pela ordem. Num projeto CMake sem nenhum teste registrado no CTest, o arquivo também não é criado: a mensagem pede para registrar os testes primeiro (veja [como as skills escolhem o preset](Hook-tdd-runner#como-as-skills-escolhem-o-preset)).
3. Ela não aprova a configuração por você: mostra a linha exata para você rodar no seu próprio terminal. Até a sua aprovação, o guarda fica inativo (veja o [passo 4 da página do tdd-runner](Hook-tdd-runner#como-ele-funciona-em-palavras-simples)).
4. O arquivo entra no primeiro commit do projeto.

Aqui, TDD quer dizer comportamento primeiro, em ciclos curtos de red, green, refactor, só para a lógica do produto: regras do domínio, endpoints e correção de bugs. Os caminhos deixados de fora ficam escritos no arquivo; para ampliar essa lista, o motivo vai escrito junto. Em C e C++, o comando de teste compila numa pasta privada e passa pela fila de trabalho pesado; veja os [presets do tdd-runner](Hook-tdd-runner#presets-prontos-por-tecnologia).

## Trabalho pesado, um de cada vez

Compilação, suíte de testes, teste no navegador e container são **trabalho pesado**: disputam o processador e a memória do computador. Desde a versão 2.3.11, onde existe a fila `pesado`, todo trabalho pesado passa por ela, um por vez no computador, na ordem de chegada, para todos os projetos e sessões. A fila não vem com o plugin: ela vem da sua própria configuração do Claude Code. Ela já deixa núcleos do processador livres para o sistema e aplica o teto de memória e de processos e a menor prioridade, então nada é somado por cima. A exceção é a publicação de uma versão: ela roda fora da fila, com prioridade normal, para não esperar atrás dos trabalhos que chegaram antes.

Sem a fila, nada põe em fila os trabalhos pesados de agentes e sessões diferentes. O que sobra é limitar cada trabalho, com um tempo máximo (`timeout`) e a menor prioridade (`nice`). Cada agente roda os próprios trabalhos pesados um depois do outro, e quem orquestra dá trabalho pesado a um agente por vez.

Nos dois casos, a publicação de uma versão vem primeiro; a espera é sem laço (o agente espera o fim do trabalho, sem perguntar a cada instante se acabou); o teste sem janela roda no próprio computador, dentro desses limites; e o teste que abre janela roda isolado, sem mexer na sua tela, no teclado ou no foco. A skill passa essa regra na ordem de serviço de quem roda trabalho pesado.

## Exemplo simples, passo a passo

Você digita:

```
/bigtech:proj_software "API de pagamentos com idempotência"
```

O que acontece:

1. A skill identifica que pagamento é algo crítico (lida com dinheiro), então sobe o nível de cuidado.
2. Pergunta o essencial: tamanho da equipe, se há regulação (como o PCI, as normas de cartão) e onde o sistema vai rodar.
3. Define o nível (por exemplo, S2 ou S3) e quais especialistas entram.
4. Conduz as fases: desenho da API, implementação com testes, revisão de segurança, operação.
5. Em cada decisão importante e difícil de reverter, registra o porquê e pergunta a você quando há mais de um caminho viável.

## O que a skill evita (sinais de exagero)

A skill bloqueia padrões de over-engineering, por exemplo: usar tecnologia pesada demais (como dividir tudo em microsserviços cedo demais), criar abstrações para uma única situação, ou planejar para um futuro sem evidência de que ele vem. A regra: construir para hoje, melhorar quando o futuro chegar.

## Relação com as outras skills

- A [/bigtech:bigtech](Skill-bigtech) cuida do lado de negócio e **passa a engenharia para esta skill**. Os níveis daqui se ligam aos portes de lá: S0 e S1 cobrem o porte **early** mais enxuto; S2, o early em busca de mercado; S3, o **scale**; S4, o **bigtech**. Não há porte "solo".
- Para jogos, a [/bigtech:proj_jogo](Skill-proj_jogo) faz o mesmo papel, com o time de jogos.
- Para planejar as tarefas na melhor ordem, use a [/bigtech:tab_pendencias](Skill-tab_pendencias).

---

Veja também o líder de engenharia: [Caetano (CTO)](Agente-caetano-cto). Voltar para a [Home](Home).
