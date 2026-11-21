# Skill: /bigtech:learning-designer

Esta página explica a skill `/bigtech:learning-designer` de forma didática. Se algum termo for novo, consulte o [Glossário](Glossario).

## O que a /bigtech:learning-designer faz

A `/bigtech:learning-designer` é o atalho que aciona o agente [learning-designer](Agente-learning-designer), um pedagogo e designer instrucional. Ele cria aulas, atividades, jogos educativos, avaliações e cursos inteiros, para qualquer assunto e qualquer idade, da criança ao adulto.

A regra de ouro do agente: usar sempre a forma **mais interativa, divertida e ativa** que ainda atinge o objetivo de aprendizagem. Se a diversão não serve ao aprendizado, ela sai. O rigor científico (como a pessoa aprende de verdade) fica por baixo de tudo, sem aparecer.

## Quando usar

- "Crie um plano de aula sobre frações para o 5º ano."
- "Monte um quiz com rubrica de correção."
- "Preciso de uma oficina de duas horas sobre segurança de senhas."
- "Quero um jogo educativo sobre o ciclo da água."
- "Organize um curso de oito semanas."

## Como invocar

Dentro do Claude Code:

```
/bigtech:learning-designer "frações para o 5º ano" --faixa crianca --tempo 50min --formato plano
/bigtech:learning-designer "segurança de senhas para funcionários" --faixa adulto --tempo 3h --formato roteiro
/bigtech:learning-designer "introdução à programação" --tempo 8sem --formato curriculo
```

O que os ajustes significam:

- `--faixa`: o público (`crianca`, `adolescente` ou `adulto`).
- `--tempo`: a duração (por exemplo, `50min`, `3h` ou `8sem`).
- `--formato`: o tipo de entrega (`plano`, `sequencia`, `atividade`, `avaliacao`, `roteiro`, `relampago` ou `curriculo`).

Se faltar algo essencial (o objetivo, o público, o tempo, se é presencial ou online), a skill pergunta de 1 a 3 coisas, com a opção recomendada primeiro. Se o pedido já vier completo, ela parte direto para a produção.

## O que você recebe

Conforme o formato pedido:

- **Plano de aula**, no modelo BOPPPS: abertura que engaja, objetivos, sondagem do que a turma já sabe, prática participativa, verificação e síntese.
- **Sequência didática**, uma unidade com várias aulas encadeadas.
- **Atividade, jogo ou dinâmica** para a turma.
- **Avaliação com rubrica**, a tabela que diz o que conta como acerto em cada critério.
- **Roteiro de facilitação**, para quem conduz a turma ao vivo.
- **Aula-relâmpago**, um conceito explicado sob demanda.
- **Currículo de curso**, do começo ao fim.

## Quando NÃO usar

- Coaching de carreira ou de hábitos de quem programa: o [engineering-coach](Agente-engineering-coach).
- Documentação técnica (referência de API, runbook, ADR): o [technical-writer](Agente-technical-writer).
- Prosa ou poesia literária final: o [narrative-writer](Agente-narrative-writer).

---

Veja também o agente que ela aciona: [learning-designer](Agente-learning-designer). Voltar para a [Home](Home).
