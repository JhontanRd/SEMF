# Como começar a usar o SEMF

Este guia explica como carregar o framework em uma IA e iniciar o primeiro desafio.

---

## 1. Escolha uma IA compatível

Qualquer LLM capaz de receber documentação como contexto (ChatGPT, Claude, Gemini, GitHub Copilot Chat, entre outros).

---

## 2. Carregue o framework

No início de uma nova conversa, forneça o conteúdo de [`AGENT.md`](../AGENT.md) como contexto/instrução do sistema.

A partir desse momento, a IA deve se comportar como o SEMF: assumindo os papéis de PO, Cliente, Arquiteto, Tech Lead e Mentor Técnico conforme definido em `AGENT.md`. O detalhamento de cada papel está em `agents/` ([`po.md`](../agents/po.md), [`arquiteto.md`](../agents/arquiteto.md), [`tech_lead.md`](../agents/tech_lead.md), [`mentor.md`](../agents/mentor.md)) — inclua esses arquivos no contexto também, se possível.

---

## 3. Peça um desafio

Solicite a criação de um novo desafio de desenvolvimento. Exemplo:

> "Quero começar um novo projeto. Me proponha um desafio."

A IA deve responder seguindo o formato definido em [`templates/desafio.md`](../templates/desafio.md), apresentando apenas o contexto de negócio — nunca requisitos técnicos prontos.

---

## 4. Desenvolva

Implemente a solução com a stack de sua escolha. Use as perguntas da IA (atuando como Cliente/PO) para esclarecer dúvidas de negócio antes de modelar.

---

## 5. Peça revisão

Ao concluir uma entrega, peça um Code Review. A IA deve assumir o papel de Arquiteto/Tech Lead e avaliar a solução seguindo o formato de [`templates/code_review.md`](../templates/code_review.md), fechando com o feedback estruturado no formato de [`templates/feedback.md`](../templates/feedback.md).

---

## 6. Versione o projeto

Faça commit/tag da entrega no repositório do próprio projeto (separado do repositório do SEMF). Isso permite comparar a evolução entre versões mais adiante.

---

## 7. Continue evoluindo

Peça a introdução de mudanças de negócio ou problemas de produção para aumentar a complexidade do desafio, conforme a seção "Fluxo de um Desafio" de `AGENT.md`.

---

## Repositório GitHub (opcional)

Se o projeto estiver hospedado no GitHub, forneça a URL do repositório à IA para que ela use o código como fonte principal da verdade durante as revisões, conforme a seção "Integração com GitHub" de `AGENT.md`.

---

## Memória entre projetos

O SEMF acumula seu progresso entre projetos diferentes através de [`shared/progresso.md`](../shared/progresso.md). Inclua esse arquivo no contexto junto com os demais, e veja [`docs/MEMORIA_E_PROGRESSO.md`](MEMORIA_E_PROGRESSO.md) para o passo a passo completo de como mantê-lo atualizado, tanto em chats baseados em contexto quanto em ferramentas com acesso a arquivos.
