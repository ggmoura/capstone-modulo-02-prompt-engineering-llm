# Fixture de erro — extração

- Etapa: 2 — extração
- Tentativa: 1
- Estado: `correção_solicitada`
- Regra: os sete campos de `extracted` devem estar presentes; todo valor não nulo precisa de evidência; campos ausentes devem constar em `missing_fields`.

## Saída inicial inválida

```json
{
  "extracted": {
    "need": {"value": "Automatizar propostas", "evidence": "Precisamos automatizar propostas."},
    "solution_interest": {"value": null, "evidence": null},
    "intent": {"value": null, "evidence": null},
    "timeline": {"value": null, "evidence": null},
    "decision_authority": {"value": null, "evidence": null},
    "budget": {"value": null, "evidence": null}
  },
  "missing_fields": [],
  "conflicts": []
}
```

## Achado esperado

O campo obrigatório `constraints` foi omitido e não está declarado em `missing_fields`. Solicitar uma única correção; a resposta corrigida deve restaurar todos os campos e manter `null` para informação ausente.
