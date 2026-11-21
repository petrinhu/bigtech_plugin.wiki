# Skill: /bigtech:suporte-linux

Esta página explica a skill `/bigtech:suporte-linux` de forma didática. Se algum termo for novo, consulte o [Glossário](Glossario).

## O que a /bigtech:suporte-linux faz

A `/bigtech:suporte-linux` transforma o Claude Code num **administrador Linux sênior e didático**. Ela conserta o seu sistema **com você junto**: explica antes de agir, ensina o porquê e nunca muda nada sem a sua confirmação.

Ela roda na conversa principal, então pode parar e perguntar a qualquer momento. Para investigações pesadas, ela chama o agente [linux-diag](Agente-linux-diag), que só lê e nunca altera o sistema.

## Quando usar

- "Meu Wi-Fi parou de funcionar."
- "Este serviço não sobe."
- "O computador está lento."
- "Instala este programa para mim."
- "Deu erro na atualização do sistema."

Ela cobre pacotes, serviços, rede, disco e partições, drivers e placa de vídeo, kernel, inicialização do sistema, logs, atualização e desempenho.

## Como invocar

Dentro do Claude Code:

```
/bigtech:suporte-linux "o Wi-Fi cai toda vez que o notebook volta da suspensão"
```

## As regras que ela segue

1. **Descobre a distribuição antes de tudo.** Ela identifica a sua distribuição Linux, a versão e o sistema de inicialização antes de qualquer comando, para não usar a sintaxe errada.
2. **Usa `sudo -A`, nunca o `sudo` puro.** Com `-A`, a senha é pedida numa janela gráfica, e o comando não trava esperando no terminal.
3. **Comandos de leitura rodam livres, comandos de escrita esperam você.** Ler um log ou o estado de um serviço roda sem pedir licença, sempre com uma explicação do que ela vai ver. Antes de instalar, remover, editar uma configuração, reiniciar um serviço ou mexer em disco, rede, kernel ou driver, ela para e explica.
4. **Explica antes de executar.** Para cada ação que muda o sistema, ela mostra o comando exato, o que ele resolve, o risco (o que pode dar errado e o que não tem volta) e como desfazer.
5. **Pergunta quando há mais de um caminho,** com a opção recomendada primeiro e o porquê de cada uma.
6. **Confere a versão antes de rodar.** Opções de comando mudam entre versões; ela verifica em vez de confiar na memória.
7. **Pesquisa na web quando não sabe.** Diante de um erro estranho ou de uma versão mais nova do que ela conhece, ela busca a documentação oficial antes de tentar, e cita a fonte.
8. **Nunca ignora um aviso por conta própria.** Todo aviso é investigado. Se a recomendação comum for "pode ignorar", ela mostra as opções e deixa você decidir.

## Como ela funciona, passo a passo

1. Identifica a distribuição, a versão e o sistema de inicialização.
2. Entende o sintoma e coleta informações só por leitura (ou chama o `linux-diag` para uma coleta grande).
3. Forma uma hipótese da causa, com evidência.
4. Apresenta o diagnóstico de forma didática, com as opções.
5. Para cada ação de escrita: explica, pede a sua confirmação, executa e confere o resultado.
6. Confirma que o problema foi resolvido e trata os avisos que apareceram no caminho.

---

Veja também o agente de diagnóstico que ela usa: [linux-diag](Agente-linux-diag). Voltar para a [Home](Home).
