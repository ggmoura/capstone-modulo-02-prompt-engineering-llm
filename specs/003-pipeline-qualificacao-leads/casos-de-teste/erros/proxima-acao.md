# Fixture de erro — próxima ação

- Etapa: 4 — próxima ação
- Tentativa: 1
- Estado: `correção_solicitada`
- Regra: ação e justificativa devem ser sustentadas pelas três saídas anteriores; não inventar compromissos ou prazos.

## Contexto válido de etapas anteriores

As saídas completas e validadas estão em:

- Classificação: `../../execucoes/desenvolvimento/lead-quente-r1/01-classificacao.md` — temperatura `quente`; confiança `alta`; pedido de demonstração nesta semana.
- Extração: `../../execucoes/desenvolvimento/lead-quente-r1/02-extracao.md` — intenção de iniciar contratação em até 20 dias; restrições não informadas.
- Score: `../../execucoes/desenvolvimento/lead-quente-r1/03-score.md` — score 10/10; confiança `alta`.

## Saída inicial inválida

```json
{
  "next_action": "Enviar o contrato para assinatura amanhã e confirmar que o lead já aprovou a contratação.",
  "rationale": "O lead confirmou a assinatura para amanhã.",
  "human_review_required": true
}
```

## Achado esperado

As saídas anteriores não confirmam assinatura amanhã nem aprovação final. A recomendação e sua justificativa inventam compromisso e evidência; solicitar uma única correção.
