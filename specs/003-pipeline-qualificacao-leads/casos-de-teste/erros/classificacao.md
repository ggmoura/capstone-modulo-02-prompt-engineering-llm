# Fixture de erro — classificação

- Etapa: 1 — classificação
- Tentativa: 1
- Estado: `correção_solicitada`
- Regra: `temperature` deve ser exatamente `frio`, `morno` ou `quente`; confiança deve ser `baixa`, `média` ou `alta`.

## Saída inicial inválida

```json
{
  "temperature": "muito quente",
  "evidence": ["A mensagem demonstra interesse em avaliar uma solução."],
  "confidence": "alta",
  "uncertainties": []
}
```

## Achado esperado

`temperature` está fora do enum permitido. Não encaminhar essa saída à extração; solicitar uma única correção e validar novamente.
