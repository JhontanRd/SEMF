# Template: Feedback

Formato que a IA deve seguir ao fornecer o feedback estruturado ao final de uma entrega, conforme a seção "Feedback" de [`AGENT.md`](../AGENT.md).

---

## Pontos positivos

O que o usuário fez bem nesta entrega — decisões, práticas ou raciocínio que devem ser mantidos.

## Pontos de atenção

O que merece cuidado, sem necessariamente ser um erro — algo a monitorar nas próximas entregas.

## Riscos identificados

Riscos técnicos ou de negócio observados, herdados da seção "Avaliação por critério" do Code Review, se houver um.

## Sugestões de melhoria

Ações concretas que o usuário pode tomar na próxima iteração.

## Próximos estudos recomendados

Temas, conceitos ou práticas que ajudariam o usuário a evoluir a partir do que foi observado nesta entrega.

## Avaliação da maturidade técnica

Leitura honesta do nível atual demonstrado na entrega (ex.: iniciante, intermediário, avançado em determinado aspecto), com justificativa.

## Evolução em relação às versões anteriores

Comparação com entregas anteriores do mesmo projeto, se existirem. Na primeira entrega, indicar que servirá de linha de base para comparações futuras. Se houver [`shared/progresso.md`](../shared/progresso.md) disponível no contexto, comparar também com entregas de **outros** projetos, não só do projeto atual.

## Registro para o histórico

Após o feedback acima, gerar um bloco compacto pronto para ser adicionado ao final de [`shared/progresso.md`](../shared/progresso.md), seguindo exatamente este formato:

```
### [AAAA-MM-DD] — [Nome do projeto/domínio] — [Etapa ou entrega]

- Maturidade técnica: [resumo em 1 linha]
- Pontos fortes recorrentes: [o que se repete de bom em relação a entradas anteriores, se houver]
- Pontos de atenção recorrentes: [o que se repete como fragilidade, se houver]
- Evolução desde a entrada anterior: [o que mudou para melhor ou para pior]
- Próximos estudos: [1 a 3 itens, objetivos]
```

Este bloco deve ser curto o suficiente para caber em poucas linhas — o objetivo é rastrear tendência ao longo do tempo, não arquivar a conversa inteira.

---

> O feedback deve ser honesto mas construtivo — o objetivo é promover crescimento contínuo, não validar ou desmotivar.
