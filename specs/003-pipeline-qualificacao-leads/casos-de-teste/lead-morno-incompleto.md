# Caso de teste: Lead morno com qualificação incompleta

**Case ID**: `lead-morno-incompleto`  
**Dados**: sintéticos; pessoa, empresa e contexto fictícios.

## Mensagem

> Somos a fictícia Horizonte Papelaria e estamos avaliando uma plataforma para automatizar parte da criação de propostas, porque a equipe ainda faz várias etapas manualmente. Gostaria de entender como funciona e receber um material explicativo. Ainda não temos um cronograma definido e preciso alinhar a avaliação com a diretoria. Não tenho orçamento aprovado para essa iniciativa.

## Referência para avaliação

- **Temperatura esperada**: `morno`
- **Evidências**: necessidade de automatizar propostas e interesse em conhecer a plataforma; não há cronograma definido nem orçamento aprovado, e a avaliação depende de alinhamento com a diretoria.
- **Componentes esperados**:
  - `need_fit`: 2
  - `intent`: 1
  - `urgency`: 1
  - `authority`: 1
  - `budget_readiness`: 1
- **Score esperado**: 6
- **Campos desconhecidos para o score**: `urgency`, `authority`, `budget_readiness`.
- **Lacunas/conflitos conhecidos**: prazo de avanço não definido; autoridade de decisão não confirmada; orçamento não aprovado.

O score usa 1 como valor neutro para os três componentes sem evidência suficiente, conforme a rubrica. Não representa probabilidade de conversão.
