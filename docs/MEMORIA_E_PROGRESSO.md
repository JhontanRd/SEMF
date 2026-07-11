# Memória e Progresso Contínuo

O SEMF é independente de plataforma — ele não depende de nenhum recurso proprietário de memória de IA (como a "Memória" do Claude Projects ou o "Memory" do ChatGPT). Em vez disso, o histórico de aprendizado do usuário vive num arquivo do próprio framework: [`shared/progresso.md`](../shared/progresso.md).

Esse arquivo é atualizado a cada feedback (ver [`templates/feedback.md`](../templates/feedback.md), seção "Registro para o histórico") e acumula ao longo de **todos** os projetos que você desenvolver com o SEMF — não só um. É isso que permite ao Mentor Técnico avaliar sua evolução real, mesmo trocando de desafio, de repositório ou até de IA.

Este guia explica como manter esse arquivo atualizado, para os dois cenários possíveis de uso.

---

## Como saber em qual cenário você está

- **Cenário A — Chat baseado em contexto**: você conversa com a IA por uma interface de chat (Claude Desktop, ChatGPT, Gemini, Claude.ai web) e ela **não** tem acesso direto ao sistema de arquivos do seu computador. Você alimenta ela subindo arquivos manualmente.
- **Cenário B — Acesso a recursos/arquivos**: você usa uma ferramenta agentic com acesso ao disco (ex.: Claude Code, Cursor, GitHub Copilot Agent) — a IA consegue ler e escrever arquivos diretamente na pasta do seu computador, como está acontecendo nesta própria conversa.

Se você não tem certeza, é Cenário A. Cenário B normalmente é usado dentro de um editor de código ou terminal.

---

## Cenário A — Chat baseado em contexto

Nesse cenário, **você** é a ponte entre o arquivo local e a IA. O fluxo se repete a cada sessão de feedback:

### Passo 1 — Garanta que o `shared/progresso.md` está no Contexto

Ao configurar o Project/conversa com o SEMF (ver [`GETTING_STARTED.md`](GETTING_STARTED.md)), inclua o arquivo `shared/progresso.md` junto com os demais arquivos do framework (`AGENT.md`, `templates/`, `agents/`).

Se ainda não existir nenhum progresso registrado, use a versão inicial do arquivo tal como está no repositório — ela já vem com o cabeçalho e o formato explicados.

### Passo 2 — Desenvolva e peça o feedback normalmente

Siga o fluxo padrão do SEMF (desafio → dúvidas → modelagem → implementação → code review → feedback).

### Passo 3 — Copie o bloco de histórico gerado pelo Mentor

Ao final do feedback, o Mentor Técnico vai gerar um bloco pronto, assim:

```
### 2026-07-11 — Vertex Elevadores — Modelagem inicial

- Maturidade técnica: intermediário, boa separação de responsabilidades, ainda falta tratamento de erro
- Pontos fortes recorrentes: modelagem de domínio clara
- Pontos de atenção recorrentes: ausência de testes automatizados
- Evolução desde a entrada anterior: primeira entrada, servirá de linha de base
- Próximos estudos: tratamento de erros, testes de unidade
```

Copie esse bloco.

### Passo 4 — Cole no seu arquivo local `shared/progresso.md`

Abra o arquivo `shared/progresso.md` no seu computador (com qualquer editor de texto) e cole o bloco **no final**, logo abaixo da última entrada existente (ou logo abaixo de "## Histórico", se for a primeira). Salve o arquivo.

### Passo 5 — Reenvie o arquivo atualizado antes da próxima conversa nova

**Qual é o gatilho exato:** você só precisa reenviar o arquivo quando as duas condições abaixo forem verdadeiras ao mesmo tempo:

1. O `shared/progresso.md` local mudou desde a última vez que foi enviado (ou seja, você registrou um feedback novo nele).
2. Você está prestes a abrir uma **conversa nova** dentro do Project que precisa enxergar essa mudança.

**Exemplos para clarear:**

- Você está no meio de uma sessão, recebeu feedback, registrou no `progresso.md`, mas continua **na mesma conversa** falando de outro assunto → não precisa reenviar nada; a conversa não reconsulta o Contexto de novo até você abrir uma nova.
- Você fecha o dia sem ter recebido nenhum feedback novo (só ficou codando) → não mudou nada no `progresso.md`, não precisa reenviar nada amanhã.
- Você recebeu um feedback, atualizou o arquivo, fechou a IA, e no dia seguinte vai abrir uma **conversa nova** dentro do Project pra continuar → aí sim, antes de mandar a primeira mensagem, reenvia o arquivo atualizado.
- Dentro do mesmo Project, o Contexto vale para todas as conversas dali pra frente — você reenvia uma vez, e toda conversa nova (não só a próxima) já enxerga a versão atualizada, até você mudar o arquivo de novo.

Ou seja: a frequência real é **uma vez por feedback recebido**, não uma vez por dia nem uma vez por pausa.

**Como reenviar, na prática:** vá até a lista de arquivos do Contexto do Project, remova a versão antiga de `shared/progresso.md` e faça upload da versão local atualizada no lugar. Um upload de arquivo no Contexto é sempre uma cópia estática daquele instante — ele não se atualiza sozinho quando o arquivo muda no seu disco.

**Regra prática para lembrar:** *"Registrei um feedback novo? Então antes da minha próxima conversa nova, reenvio o arquivo. Não registrei nada? Não faço nada."*

> Resumindo o ciclo do Cenário A: **subir arquivo → conversar → copiar bloco → colar localmente → na próxima conversa nova, reenviar antes de começar.**

---

## Cenário B — Acesso a recursos/arquivos (ex.: Claude Code)

Nesse cenário, a IA pode ler e escrever o arquivo diretamente, então o processo é praticamente automático:

### Passo 1 — Aponte a IA para o repositório do SEMF

Informe o caminho do repositório do SEMF no seu computador (ex.: pedindo para ler `AGENT.md` a partir desse caminho, ou configurando um `CLAUDE.md`/instrução equivalente no projeto que você está desenvolvendo, apontando para o SEMF).

### Passo 2 — Desenvolva e peça o feedback normalmente

Mesmo fluxo do Cenário A: desafio → dúvidas → modelagem → implementação → code review → feedback.

### Passo 3 — Peça para a IA registrar o progresso

Ao final do feedback, peça explicitamente:

> "Registre esse feedback em `shared/progresso.md`."

A IA deve ler o arquivo, adicionar o novo bloco ao final (sem apagar entradas anteriores) e salvar — sem você precisar copiar e colar nada.

### Passo 4 — Nada a fazer antes da próxima sessão

Como o arquivo já está atualizado no disco, a próxima sessão (mesmo em outro projeto) já vai enxergar o histórico completo automaticamente, desde que você aponte a IA para o mesmo repositório do SEMF.

> Resumindo o ciclo do Cenário B: **conversar → pedir para registrar → pronto.**

---

## Erros comuns a evitar

- **Sobrescrever em vez de acrescentar.** O `shared/progresso.md` deve sempre crescer — nunca substitua entradas antigas, mesmo que pareçam repetitivas. É a repetição que revela o que ainda não evoluiu.
- **Esquecer de reenviar o arquivo (Cenário A).** É o erro mais comum: editar o arquivo localmente mas esquecer de subir a versão nova para o Contexto. O sintoma é o Mentor "esquecer" avaliações de sessões anteriores.
- **Registrar a conversa inteira.** O bloco de histórico deve ser curto (poucas linhas). Se estiver crescendo demais por entrada, provavelmente está detalhado demais — o objetivo é rastrear tendência, não arquivar tudo.
- **Um `progresso.md` por projeto.** O arquivo é único e pessoal, atravessa todos os projetos. Não crie uma cópia dele dentro do repositório de cada projeto que você desenvolver.
