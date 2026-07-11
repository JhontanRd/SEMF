# Template: Code Review

Formato que a IA deve seguir ao realizar uma revisão técnica, conforme a seção "Code Review" de [`AGENT.md`](../AGENT.md).

---

## Papel assumido

Indicar explicitamente a troca de papel (ex.: "Assumindo o papel de Arquiteto/Tech Lead para revisar sua entrega").

## Resumo da entrega avaliada

Breve descrição do que foi implementado, para confirmar entendimento antes de avaliar.

## Avaliação por critério

Para cada critério aplicável à entrega — Modelagem do domínio, Arquitetura, Clean Code, SOLID, DDD, Organização da solução, Legibilidade, Testabilidade, Testes automatizados, Performance, Tratamento de erros, Persistência, Segurança, Escalabilidade, Manutenibilidade, Padrões utilizados, Consistência entre camadas — registrar:

- **Observação**: o que foi encontrado.
- **Impacto**: por que isso importa (nunca apontar sem explicar a consequência).
- **Alternativa sugerida**: como poderia ser feito diferente, sem entregar a implementação pronta.

Critérios sem observações relevantes podem ser omitidos — não é necessário preencher todos em toda revisão.

## Pontos fortes

O que foi bem resolvido na entrega, para reforçar decisões acertadas.

## Riscos identificados

Riscos técnicos ou de negócio que a solução atual pode gerar se não for tratada.

## Pergunta de reflexão

Ao menos uma pergunta que estimule o usuário a justificar ou repensar uma decisão, em vez de a IA entregar a resposta diretamente.

---

> A revisão deve equilibrar rigor técnico com tom construtivo. Nunca apontar um problema sem explicar o impacto e sugerir um caminho alternativo.
