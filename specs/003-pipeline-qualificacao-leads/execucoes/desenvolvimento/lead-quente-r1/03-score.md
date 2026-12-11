# Execucao de desenvolvimento - Score

- Run ID: lead-quente-dev-r1
- Case ID: lead-quente
- Etapa: 3 - score
- Tentativa: 1
- Modelo: gemini-4-hydrogen-medium
- Esforco: medium
- Modo: plan; sandbox: ativado
- Repeticao: desenvolvimento 1 (fora da matriz final)
- Achados de validacao: nenhum; cinco componentes inteiros entre 0 e 2, soma 10, componentes desconhecidos e confianca coerentes.
- Saidas anteriores encaminhadas: `01-classificacao.md`, `02-extracao.md`.
- Evidencias: registradas nos campos `evidence` da resposta bruta.
- Inicio: 2026-12-10T20:52:11-03:00
- Validacao: valida

## Resposta bruta

{
  "score": 10,
  "components": {
    "need_fit": {
      "value": 2,
      "evidence": "precisamos automatizar a criação de propostas, que hoje consome muitas horas da equipe"
    },
    "intent": {
      "value": 2,
      "evidence": "Queremos iniciar a contratação em até 20 dias; podemos agendar uma demonstração nesta semana?"
    },
    "urgency": {
      "value": 2,
      "evidence": "Queremos iniciar a contratação em até 20 dias; podemos agendar uma demonstração nesta semana?"
    },
    "authority": {
      "value": 2,
      "evidence": "Eu lidero a decisão de compra."
    },
    "budget_readiness": {
      "value": 2,
      "evidence": "A proposta que vocês enviaram para a plataforma de automação custa R$ 2.000 por mês e nossa verba aprovada cobre até R$ 2.500."
    }
  },
  "unknown_components": [],
  "confidence": "alta"
}
