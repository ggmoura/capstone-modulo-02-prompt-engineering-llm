# Simulacao de falha persistente

- Run ID: `lead-quente-falha-sim-01`
- Case ID: `lead-quente`
- Tipo: simulacao documental; nao e uma resposta real do modelo e nao integra a matriz final.
- Estado final: `interrompida_para_revisao`

## Resultados validos parciais

- Etapa 1: valida; resposta preservada em `lead-quente-r1/01-classificacao.md`.
- Etapa 2: valida; resposta preservada em `lead-quente-r1/02-extracao.md`.
- Estas duas saidas permanecem como contexto parcial do fluxo simulado.

## Etapa 3 — tentativas

### Tentativa 1

- Estado: `correcao_solicitada`.
- Saida bruta: fixture de score em `casos-de-teste/erros/score.md`, com total declarado 10 e soma dos componentes igual a 9.
- Achado: `score` nao corresponde a soma dos cinco componentes.

### Tentativa 2 (simulada, continua invalida)

```json
{
  "score": 8,
  "components": {
    "need_fit": {"value": 2, "evidence": "Necessidade clara."},
    "intent": {"value": 2, "evidence": "Intencao explicita."},
    "urgency": {"value": 2, "evidence": "Prazo de 20 dias."},
    "authority": {"value": 2, "evidence": "Lidera a decisao."},
    "budget_readiness": {"value": 1, "evidence": "Orcamento incerto."}
  },
  "unknown_components": [],
  "confidence": "alta"
}
```

- Estado: `interrompida`.
- Achado: a soma permanece 9, diferente do total declarado 8.
- `previous_stage_outputs`: `01-classificacao.md`, `02-extracao.md` (ambas validas).

## Parada obrigatoria

A etapa 4 nao foi executada. Nenhuma saida invalida foi encaminhada; as etapas 1 e 2 permanecem parciais e disponiveis para revisao humana. A simulacao demonstra exatamente uma tentativa de correcao e a interrupcao imediata quando a segunda saida ainda viola o contrato.
