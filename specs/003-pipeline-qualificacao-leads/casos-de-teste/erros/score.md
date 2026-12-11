# Fixture de erro — score

- Etapa: 3 — score
- Tentativa: 1
- Estado: `correção_solicitada`
- Regra: cinco componentes inteiros entre 0 e 2; total inteiro de 0 a 10 igual à soma; desconhecidos identificados.

## Saída inicial inválida

```json
{
  "score": 10,
  "components": {
    "need_fit": {"value": 2, "evidence": "Necessidade clara."},
    "intent": {"value": 2, "evidence": "Intenção explícita."},
    "urgency": {"value": 2, "evidence": "Prazo de 20 dias."},
    "authority": {"value": 2, "evidence": "Lidera a decisão."},
    "budget_readiness": {"value": 1, "evidence": "Orçamento incerto."}
  },
  "unknown_components": [],
  "confidence": "alta"
}
```

## Achado esperado

A soma dos componentes é 9, mas `score` declara 10. Solicitar uma única correção e validar novamente a aritmética e a confiança.
