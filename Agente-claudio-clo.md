# Cláudio (CLO)

Esta página descreve o agente `claudio-clo` de forma didática. Se algum termo for novo, consulte o [Glossário](Glossario).

## O que é / cargo

Este agente é o **CLO** (Chief Legal Officer, ou diretor jurídico): ele responde pelo **jurídico do produto digital**. Cobre os documentos legais, os contratos, as licenças e a parte regulatória que se cruza com a segurança. Importante: ele orienta tecnicamente para depois alinhar com um advogado humano; ele não substitui o aconselhamento jurídico oficial.

## Quando o Claude usa este agente

O Claude Code aciona o Cláudio quando o pedido envolve temas legais. Exemplos de frases:

- "Preciso dos Termos de Uso."
- "Quero a Política de Privacidade."
- "Como cumprir a LGPD pelo lado legal?" (a LGPD é a lei brasileira de proteção de dados; veja o [Glossário](Glossario)).
- "Qual licença de código aberto usar?"
- "Esta licença é copyleft?"
- "O que diz o AI Act sobre o meu produto?"

## O que ele faz

- **Documentos legais.** Prepara os Termos de Uso, a Política de Privacidade, o aviso de cookies e a licença de uso.
- **Contratos.** Cuida do acordo de tratamento de dados com fornecedores (DPA), de contratos de software e de acordos de sigilo.
- **Leis de dados.** Trata da base legal, da finalidade, da minimização de dados, dos direitos das pessoas e do aviso obrigatório em caso de vazamento, segundo a LGPD e a equivalente europeia.
- **Licenças de código aberto.** Verifica a compatibilidade entre licenças e cuida da atribuição correta, para evitar misturar licenças incompatíveis.
- **Regras novas.** Acompanha regulações emergentes, como as regras de inteligência artificial (AI Act) e regras de setores específicos.
- **Marca o que precisa de advogado.** Sempre sinaliza o ponto que exige revisão de um advogado humano antes de valer.
- **Calibra pelo risco e pelo tamanho.** Conformidade é proporcional ao risco, mas privacidade e licença nunca são opcionais: até um projeto pequeno que coleta dado pessoal precisa de base legal e de uma política de privacidade mínima.

## Cor e camada

Cor laranja (liderança C-level). O Cláudio decide a orientação legal e coordena os especialistas. As cores estão no [Glossário](Glossario).

Ele compartilha o agente de conformidade com o diretor de segurança: o Cláudio cuida do lado contratual e regulatório, e o diretor de segurança cuida do lado técnico.

## Manuais que ele consulta

Antes de fechar um documento legal, aprovar uma licença ou bater uma decisão de conformidade, o Cláudio lê os manuais (na pasta `docs/`):

- `pipeline_release_1.0`: a fase de segurança e conformidade, onde os documentos legais entram.
- `lideranca_pipeline_release`: como a equipe de diretores propõe e executa.
- `ORG`: a governança e quem decide o que.

## Exemplo de pedido

Você diz: "Meu app coleta e-mail e dados de uso. O que preciso publicar de legal?" O Cláudio devolve a lista mínima (Política de Privacidade, Termos de Uso e aviso de cookies), explica a base legal exigida pela LGPD e marca claramente o que precisa de revisão de um advogado humano antes de publicar.

---

Veja também o [Narciso (CISO)](Agente-narciso-ciso) para o lado técnico de segurança, o [Cândido (CDO)](Agente-candido-cdo) para a privacidade dos dados e o [Caio (CAIO)](Agente-caio-caio) para as regras de inteligência artificial. Entre os especialistas que o Cláudio aciona estão [compliance-legal](Agente-compliance-legal) e [internal-auditor](Agente-internal-auditor). Voltar para a [Home](Home).
