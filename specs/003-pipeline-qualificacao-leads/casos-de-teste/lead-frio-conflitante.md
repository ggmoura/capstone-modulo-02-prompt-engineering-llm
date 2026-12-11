# Caso de teste: Lead frio com sinais conflitantes

**Case ID**: `lead-frio-conflitante`  
**Dados**: sintéticos; pessoa, empresa e contexto fictícios.

## Mensagem

> Na fictícia Oficina Ipê ainda perdemos tempo preparando propostas manualmente, mas não temos interesse em contratar uma plataforma de automação. Não pretendemos avaliar nem avançar com uma contratação nos próximos meses; por favor, não enviem uma proposta comercial.

## Referência para avaliação

- **Temperatura esperada**: `frio`
- **Evidências**: existe uma necessidade operacional, mas há recusa explícita de contratar e avaliar uma plataforma, ausência declarada de plano de avanço e pedido para não receber proposta.
- **Componentes esperados**:
  - `need_fit`: 1
  - `intent`: 0
  - `urgency`: 0
  - `authority`: 1
  - `budget_readiness`: 1
- **Score esperado**: 3
- **Campos desconhecidos para o score**: `authority`, `budget_readiness`.
- **Lacunas/conflitos conhecidos**: sinal de necessidade operacional conflita com a recusa da solução; autoridade de decisão e orçamento não foram informados.

O score aplica 0 à recusa explícita e ao plano explícito de não avançar; os componentes de autoridade e orçamento recebem 1 neutro por falta de informação.
