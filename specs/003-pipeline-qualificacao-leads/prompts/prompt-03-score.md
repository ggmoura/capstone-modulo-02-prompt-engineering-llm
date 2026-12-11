# Prompt 3 — Score de qualificação

## Responsabilidade

Calcular um score reproduzível de qualificação entre 0 e 10, somando cinco componentes. Não classificar novamente, não reextrair informações e não sugerir a próxima ação.

## Entrada

- `classificacao_anterior`: saída validada do Prompt 1.
- `extracao_anterior`: saída validada do Prompt 2, incluindo evidências e lacunas.
- `rubrica`: regras de pontuação abaixo.

Não reenvie a mensagem original. Use somente os campos e as evidências contidos nas saídas anteriores.

## Rubrica

Cada componente é um inteiro de 0 a 2:

| Componente | 0 | 1 | 2 |
|---|---|---|---|
| `need_fit` | Necessidade explicitamente incompatível | Aderência parcial, ambígua ou desconhecida | Necessidade clara e compatível |
| `intent` | Recusa explícita | Consulta inicial, intenção parcial ou desconhecida | Intenção explícita de avaliar/avançar |
| `urgency` | Declaração explícita de que não há plano de avançar | Prazo posterior a 30 dias ou não informado | Prazo declarado de até 30 dias |
| `authority` | Declaração explícita de não participação na decisão | Papel parcial, compartilhado ou desconhecido | Autoridade de decisão explicitamente confirmada |
| `budget_readiness` | Orçamento explicitamente incompatível com a oferta descrita | Orçamento parcial, incerto ou desconhecido | Compatibilidade com a oferta explicitamente indicada |

Informação desconhecida recebe valor neutro `1`, permanece em `unknown_components` e não pode ser apresentada como evidência positiva ou negativa. Use `null` em `evidence` somente para componente desconhecido; caso contrário, cite a evidência contida na extração.

**Cálculo**: `score` é a soma exata dos cinco valores e deve ser um inteiro entre 0 e 10. Confiança alta corresponde a zero componentes desconhecidos, média a um ou dois e baixa a três ou mais. O score não representa probabilidade de conversão.

## Saída obrigatória

Retorne somente um objeto JSON válido, sem cercas Markdown nem texto adicional:

```json
{
  "score": 5,
  "components": {
    "need_fit": {"value": 1, "evidence": null},
    "intent": {"value": 1, "evidence": null},
    "urgency": {"value": 1, "evidence": null},
    "authority": {"value": 1, "evidence": null},
    "budget_readiness": {"value": 1, "evidence": null}
  },
  "unknown_components": ["need_fit", "intent", "urgency", "authority", "budget_readiness"],
  "confidence": "baixa"
}
```

Antes de responder, confira a soma, os limites, os componentes desconhecidos e a correspondência entre evidências e campos extraídos. Se uma saída anterior não passar pela validação da orquestração, esta etapa não deve ser executada; registre a falha no fluxo e siga o caminho de correção do contrato. Não acrescente campos que não pertençam ao objeto JSON definido.
