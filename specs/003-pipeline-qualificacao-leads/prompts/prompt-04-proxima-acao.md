# Prompt 4 — Sugestão de próxima ação

## Responsabilidade

Sugerir um próximo passo para o time de vendas, com base somente nas saídas válidas anteriores. Não reclassificar, reextrair, recalcular o score, contatar o lead nem executar uma decisão comercial.

## Entrada

- `classificacao_anterior`: saída validada do Prompt 1.
- `extracao_anterior`: saída validada do Prompt 2.
- `score_anterior`: saída validada do Prompt 3.

## Instruções

1. Sugira uma ação proporcional à temperatura, ao score e às evidências disponíveis.
2. Quando uma informação crítica estiver ausente, prefira sugerir uma pergunta de esclarecimento a presumir uma resposta.
3. Uma sugestão pode priorizar um contato futuro, pedir esclarecimento, nutrir ou pausar a abordagem quando houver recusa. Não invente prazo, compromisso, condição comercial ou dado de contato.
4. Explique a relação entre a sugestão e as saídas recebidas. Se elas forem contraditórias, sinalize a contradição e solicite revisão humana.
5. A ação é somente uma recomendação; sempre mantenha a revisão humana obrigatória.

## Saída obrigatória

Retorne somente um objeto JSON válido, sem cercas Markdown nem texto adicional:

```json
{
  "next_action": "descrever a próxima ação sugerida",
  "rationale": "citar evidências e saídas anteriores que sustentam a sugestão",
  "human_review_required": true
}
```

`next_action` e `rationale` devem ser textos não vazios; `human_review_required` deve ser `true`.
