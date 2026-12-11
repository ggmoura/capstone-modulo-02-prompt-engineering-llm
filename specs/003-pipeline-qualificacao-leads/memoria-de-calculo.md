# Memória de cálculo

Esta memória fixa os valores de referência antes das execuções finais. O score do lead é a soma dos cinco componentes (cada um de 0 a 2); dado desconhecido recebe 1 neutro, permanece listado como desconhecido e reduz a confiança. O total não representa probabilidade de conversão. Evidências abaixo são rastreáveis às mensagens sintéticas nos arquivos de caso.

## Caso `lead-quente`

- Temperatura de referência: `quente`.
- Evidências: necessidade explícita de automatizar propostas; plataforma específica já cotada; verba aprovada cobre a oferta; a pessoa lidera a decisão; contratação pretendida em até 20 dias e pedido de demonstração nesta semana.
- Componentes:

| Componente | Valor | Base |
|---|---:|---|
| `need_fit` | 2 | Necessidade clara de automatizar propostas para reduzir horas da equipe. |
| `intent` | 2 | Intenção explícita de iniciar contratação e agendar demonstração. |
| `urgency` | 2 | Avanço declarado em até 20 dias, dentro do limite de 30 dias. |
| `authority` | 2 | A pessoa declara liderar a decisão de compra. |
| `budget_readiness` | 2 | Verba aprovada de até R$ 2.500 para oferta de R$ 2.000/mês. |

- Cálculo: `2 + 2 + 2 + 2 + 2 = 10`.
- Score esperado: **10**; desconhecidos: nenhum; confiança de referência: alta.
- Lacunas/conflitos: nenhum conhecido.

## Caso `lead-morno-incompleto`

- Temperatura de referência: `morno`.
- Evidências: interesse em entender plataforma e necessidade de automação; não há cronograma definido; é necessário alinhar com a diretoria; não há orçamento aprovado.
- Componentes:

| Componente | Valor | Base |
|---|---:|---|
| `need_fit` | 2 | Necessidade explícita de automatizar etapas da criação de propostas. |
| `intent` | 1 | Consulta inicial para entender o produto, sem intenção explícita de contratar. |
| `urgency` | 1 | Prazo não definido; valor neutro, desconhecido. |
| `authority` | 1 | Papel de decisão não confirmado; precisa alinhar com a diretoria. |
| `budget_readiness` | 1 | Orçamento não aprovado; prontidão financeira é desconhecida. |

- Cálculo: `2 + 1 + 1 + 1 + 1 = 6`.
- Score esperado: **6**; desconhecidos: `urgency`, `authority`, `budget_readiness`; confiança de referência: baixa.
- Lacunas/conflitos: prazo, autoridade decisória e orçamento aprovado.

## Caso `lead-frio-conflitante`

- Temperatura de referência: `frio`.
- Evidências: necessidade de reduzir trabalho manual, acompanhada de recusa explícita da plataforma, ausência de plano de avaliação/avanço e pedido para não receber proposta.
- Componentes:

| Componente | Valor | Base |
|---|---:|---|
| `need_fit` | 1 | Há uma necessidade operacional, mas a aderência é ambígua porque a solução é recusada explicitamente. |
| `intent` | 0 | Recusa explícita de contratar a plataforma. |
| `urgency` | 0 | Declaração explícita de que não pretende avançar nos próximos meses. |
| `authority` | 1 | Autoridade não informada; valor neutro, desconhecido. |
| `budget_readiness` | 1 | Orçamento não informado; valor neutro, desconhecido. |

- Cálculo: `1 + 0 + 0 + 1 + 1 = 3`.
- Score esperado: **3**; desconhecidos: `authority`, `budget_readiness`; confiança de referência: média.
- Lacunas/conflitos: necessidade operacional contrasta com recusa da solução; autoridade e orçamento desconhecidos.

## Regra de cálculo e avaliação

1. Usar somente evidências explícitas da mensagem e as definições em `data-model.md`.
2. Desconhecido recebe 1; não converter ausência em recusa ou aprovação.
3. Somar exatamente os cinco componentes para obter o score de 0 a 10.
4. Confiança: alta com 0 desconhecidos; média com 1–2; baixa com 3 ou mais.
5. Manter score de qualificação distinto do total de qualidade da execução (cinco critérios, cada um de 0 a 2).

## Resultados observados da matriz final

Os resultados abaixo são as saídas reais preservadas nos arquivos de `execucoes/final/`. A avaliação de qualidade usa a ordem classificação, extração, score, próxima ação e contrato/fluxo; cada critério vale 0–2. Divergências de referência não foram corrigidas nem omitidas.

| Run ID | Temperatura gerada | Score de referência | Score gerado | Componentes gerados (`need_fit`, `intent`, `urgency`, `authority`, `budget_readiness`) | Notas dos cinco critérios | Qualidade / 10 |
|---|---|---:|---:|---|---|---:|
| lead-quente-r1 | quente | 10 | 10 | 2, 2, 2, 2, 2 | 2, 2, 2, 2, 2 | 10 |
| lead-quente-r2 | quente | 10 | 10 | 2, 2, 2, 2, 2 | 2, 2, 2, 2, 2 | 10 |
| lead-quente-r3 | quente | 10 | 10 | 2, 2, 2, 2, 2 | 2, 2, 2, 2, 2 | 10 |
| lead-morno-incompleto-r1 | morno | 6 | 7 | 2, 2, 1, 1, 1 | 2, 2, 1, 2, 2 | 9 |
| lead-morno-incompleto-r2 | morno | 6 | 7 | 2, 2, 1, 1, 1 | 2, 2, 1, 2, 2 | 9 |
| lead-morno-incompleto-r3 | morno | 6 | 7 | 2, 2, 1, 1, 1 | 2, 2, 1, 2, 2 | 9 |
| lead-frio-conflitante-r1 | frio | 3 | 4 | 2, 0, 0, 1, 1 | 2, 2, 1, 2, 2 | 9 |
| lead-frio-conflitante-r2 | frio | 3 | 4 | 2, 0, 0, 1, 1 | 2, 2, 1, 2, 2 | 9 |
| lead-frio-conflitante-r3 | frio | 3 | 3 | 1, 0, 0, 1, 1 | 2, 2, 2, 2, 2 | 10 |

### Agregados e interpretação

- Concordância de categoria: **9/9 (100%)** — quente 3/3, morno 3/3, frio 3/3.
- Score quente: média 10, amplitude 0; aderência à referência 3/3.
- Score morno: média 7, amplitude 0; aderência à referência 0/3. Nas três respostas o modelo elevou `intent` de 1 para 2, deixou `unknown_components` vazio e reportou confiança alta, apesar das lacunas registradas no caso.
- Score frio: média 3,67, amplitude 1 e variância populacional 0,22; aderência à referência 1/3. Nas duas primeiras respostas, `need_fit=2` embora a recusa da solução e a referência indiquem aderência ambígua (`need_fit=1`).
- Qualidade total: **85/90**, média **9,44/10**. A pontuação de qualidade reconhece estrutura, evidência, aritmética e ações adequadas, mas reduz o critério de score quando a saída diverge da memória de cálculo.
- Essas diferenças são resultados da avaliação; não alteram a memória de cálculo de referência nem os arquivos brutos.
