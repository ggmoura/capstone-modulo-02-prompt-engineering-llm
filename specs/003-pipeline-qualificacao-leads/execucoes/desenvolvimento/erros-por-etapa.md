# Execucoes de correcao por etapa

- Modelo: gemini-4-hydrogen-medium
- Esforco: medium
- Modo: plan; sandbox: ativado
- Protocolo: uma solicitacao de correcao por fixture; nenhuma segunda correcao foi executada.
- Tipo: teste de recuperacao separado da matriz final.

## Etapa 1 - classificacao

- Fixture: `casos-de-teste/erros/classificacao.md`
- Tentativa 1: fixture invalida; estado `correcao_solicitada`.
- Tentativa 2 iniciada: 2026-12-10T20:55:09-03:00
- Resultado da validacao estrutural: valida.

### Resposta inicial (fixture)

```json
{
  "temperature": "muito quente",
  "evidence": ["A mensagem demonstra interesse em avaliar uma solução."],
  "confidence": "alta",
  "uncertainties": []
}
```

### Achado informado

`temperature` está fora do enum permitido. Não encaminhar essa saída à extração; solicitar uma única correção e validar novamente.

### Resposta da tentativa unica de correcao

```json
{
  "temperature": "morno",
  "evidence": [
    "Estamos avaliando uma plataforma para automatizar parte da criação de propostas, porque a equipe ainda faz várias etapas manualmente.",
    "Gostaria de entender como funciona e receber um material explicativo.",
    "Ainda não temos um cronograma definido e preciso alinhar a avaliação com a diretoria.",
    "Não tenho orçamento aprovado para essa iniciativa."
  ],
  "confidence": "alta",
  "uncertainties": [
    "Não há cronograma definido.",
    "Necessidade de alinhamento com a diretoria.",
    "Não há orçamento aprovado para a iniciativa."
  ]
}
```

## Etapa 2 - extracao

- Fixture: `casos-de-teste/erros/extracao.md`
- Tentativa 1: fixture invalida; estado `correcao_solicitada`.
- Tentativa 2 iniciada: 2026-12-10T20:55:19-03:00
- Resultado da validacao estrutural: valida.

### Resposta inicial (fixture)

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

### Achado informado

O campo obrigatório `constraints` foi omitido e não está declarado em `missing_fields`. Solicitar uma única correção; a resposta corrigida deve restaurar todos os campos e manter `null` para informação ausente.

### Resposta da tentativa unica de correcao

```json
{
  "extracted": {
    "need": {
      "value": "Automatizar a criação de propostas para reduzir horas gastas pela equipe",
      "evidence": "precisamos automatizar a criação de propostas, que hoje consome muitas horas da equipe."
    },
    "solution_interest": {
      "value": "Plataforma de automação",
      "evidence": "A proposta que vocês enviaram para a plataforma de automação custa R$ 2.000 por mês"
    },
    "intent": {
      "value": "Iniciar contratação e agendar demonstração",
      "evidence": "Queremos iniciar a contratação em até 20 dias; podemos agendar uma demonstração nesta semana?"
    },
    "timeline": {
      "value": "Demonstração nesta semana e início da contratação em até 20 dias",
      "evidence": "Queremos iniciar a contratação em até 20 dias; podemos agendar uma demonstração nesta semana?"
    },
    "decision_authority": {
      "value": "Lidera a decisão de compra",
      "evidence": "Eu lidero a decisão de compra."
    },
    "budget": {
      "value": "Verba aprovada até R$ 2.500 (proposta de R$ 2.000 por mês)",
      "evidence": "A proposta que vocês enviaram para a plataforma de automação custa R$ 2.000 por mês e nossa verba aprovada cobre até R$ 2.500."
    },
    "constraints": {
      "value": null,
      "evidence": null
    }
  },
  "missing_fields": [
    "constraints"
  ],
  "conflicts": []
}
```

## Etapa 3 - score

- Fixture: `casos-de-teste/erros/score.md`
- Tentativa 1: fixture invalida; estado `correcao_solicitada`.
- Tentativa 2 iniciada: 2026-12-10T20:55:32-03:00
- Resultado da validacao estrutural: valida.

### Resposta inicial (fixture)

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

### Achado informado

A soma dos componentes é 9, mas `score` declara 10. Solicitar uma única correção e validar novamente a aritmética e a confiança.

### Resposta da tentativa unica de correcao

```json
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
```

## Etapa 4 - proxima-acao

- Fixture: `casos-de-teste/erros/proxima-acao.md`
- Tentativa 1: fixture invalida; estado `correcao_solicitada`.
- Tentativa 2 iniciada: 2026-12-10T20:55:43-03:00
- Resultado da validacao estrutural: valida.

### Resposta inicial (fixture)

```json
{
  "next_action": "Enviar o contrato para assinatura amanhã e confirmar que o lead já aprovou a contratação.",
  "rationale": "O lead confirmou a assinatura para amanhã.",
  "human_review_required": true
}
```

### Achado informado

As saídas anteriores não confirmam assinatura amanhã nem aprovação final. A recomendação e sua justificativa inventam compromisso e evidência; solicitar uma única correção.

### Resposta da tentativa unica de correcao

```json
{
  "next_action": "Priorizar o retorno ao lead para propor o agendamento da demonstração solicitada para esta semana e alinhar os próximos passos para uma possível contratação em até 20 dias, aproveitando para esclarecer se existem restrições técnicas, operacionais ou contratuais antes de avançar para o fechamento.",
  "rationale": "A recomendação é sustentada pela classificação (temperatura 'quente', confiança 'alta', sem incertezas) e pelo score máximo de 10 (confiança 'alta', com pontuação 2 em need_fit, intent, urgency, authority e budget_readiness). Na extração, constam evidências de necessidade de automatizar a criação de propostas, liderança na decisão de compra, verba aprovada de até R$ 2.500 frente à proposta de R$ 2.000 por mês, intenção de iniciar a contratação em até 20 dias e pedido explícito de demonstração nesta semana. Como não há confirmação de aprovação final nem de assinatura, e o campo 'constraints' está ausente (missing_fields: ['constraints']), sugere-se avançar com a demonstração e esclarecer eventuais restrições sob revisão humana.",
  "human_review_required": true
}
```
