# Caso de teste: Lead quente

**Case ID**: `lead-quente`  
**Dados**: sintéticos; empresa e contexto fictícios.

## Mensagem

> Somos a empresa fictícia Aurora Varejo e precisamos automatizar a criação de propostas, que hoje consome muitas horas da equipe. A proposta que vocês enviaram para a plataforma de automação custa R$ 2.000 por mês e nossa verba aprovada cobre até R$ 2.500. Eu lidero a decisão de compra. Queremos iniciar a contratação em até 20 dias; podemos agendar uma demonstração nesta semana?

## Referência para avaliação

- **Temperatura esperada**: `quente`
- **Evidências**: necessidade explícita de automatizar propostas; proposta específica em avaliação; verba aprovada acima do valor cotado; papel de liderança na decisão; início pretendido em até 20 dias e pedido de demonstração nesta semana.
- **Componentes esperados**:
  - `need_fit`: 2
  - `intent`: 2
  - `urgency`: 2
  - `authority`: 2
  - `budget_readiness`: 2
- **Score esperado**: 10
- **Campos ausentes**: nenhum dos cinco componentes da rubrica.
- **Conflitos conhecidos**: nenhum.

O score de referência é calculado a partir das evidências da mensagem segundo a rubrica em `data-model.md`; não representa probabilidade real de conversão.
