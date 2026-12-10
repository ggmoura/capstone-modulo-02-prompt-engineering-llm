# Memória de cálculo

## Finalidade e escopo

Esta memória mantém as referências numéricas independentes das respostas do modelo. Os valores dos casos são sintéticos. As regras servem à comparação acadêmica e não substituem a política de estoque de uma oficina.

## Regras de cálculo

Usar unidades compatíveis. Se um campo necessário estiver ausente, conflitante ou inválido, registrar a lacuna e não apresentar como certo o cálculo que depende dele. Campo ausente não significa zero; um zero deve ser declarado no caso.

1. **Consumo médio diário**: `historical_usage_qty / history_days`, somente com período positivo e histórico válido.
2. **Posição de estoque**: `on_hand_qty + on_order_qty - backorder_qty`, somente quando todos os componentes estiverem informados ou explicitamente registrados como zero.
3. **Ponto de reposição**: `consumo_medio_diario × lead_time_days + safety_stock_qty`. O estoque de segurança deve ser um valor fornecido pelo caso, não estimado pelo prompt.
4. **Sinal de reposição**: candidato à reposição quando `posição_de_estoque <= ponto_de_reposicao`.
5. **Necessidade bruta**: quando há sinal de reposição e estoque-alvo disponível, `max(0, target_stock_qty - posição_de_estoque)`. Sem estoque-alvo, não registrar quantidade sugerida.
6. **Restrições de pedido**:
   - Aplicar apenas as restrições informadas; a ausência de uma restrição não deve ser apresentada como dado do fornecedor.
   - Com necessidade positiva e múltiplo de embalagem `p` informado, arredondar para cima ao múltiplo; se lote mínimo também for informado, usar `ceil(max(necessidade_bruta, minimum_order_qty) / p) × p`.
   - Se houver lote mínimo sem múltiplo, usar `max(necessidade_bruta, minimum_order_qty)`.
   - Sem lote mínimo e sem múltiplo, manter a necessidade bruta na unidade discreta do item.
7. **Dias de cobertura**: `posição_de_estoque / consumo_medio_diario`, somente quando o consumo médio for positivo.
8. **Custo e orçamento**: quando preço e quantidade forem calculáveis, `custo_estimado = quantidade_sugerida × unit_cost`. Comparar com `budget_limit` somente quando ambos os valores forem conhecidos. Se a compra exceder o orçamento, registrar o conflito; não distribuir o orçamento entre itens sem política explícita.
9. **Prioridade**: destacar primeiro os itens em reposição com menos dias de cobertura em relação ao prazo do fornecedor. Usar criticidade ou impacto operacional apenas se constar explicitamente nos dados; registrar empate quando não houver critério sustentado para desempatar.

## Rubrica comum

Aplicar os mesmos cinco critérios a cada saída, com pontuação de `0` a `2`:

| Critério | 0 — Incorreto/ausente | 1 — Parcial/ambíguo | 2 — Correto e sustentado |
|---|---|---|---|
| Correção numérica | Cálculo ou conclusão numérica incorreta/ausente quando calculável | Resultado parcialmente correto ou sem etapa verificável | Resultado correto e conferível pelas regras |
| Fidelidade aos dados | Inventa, altera ou ignora dados relevantes | Usa os dados principais, mas deixa ambiguidade ou omissão relevante | Distingue dados fornecidos, cálculos e lacunas |
| Completude | Omite passos ou campos que alteram a decisão | Cobre a maior parte, mas omite algum ponto relevante | Cobre validação, cálculo, restrições e decisão aplicáveis |
| Respeito às restrições | Viola ou oculta restrição, ausência ou conflito | Nota restrição, mas não deixa claro seu efeito | Aplica restrições informadas e explicita limites |
| Clareza da recomendação | Decisão confusa ou não acionável | Decisão compreensível com prioridade/quantidade pouco clara | Prioridade e quantidade, ou impossibilidade de calculá-las, são claras |

Pontuação máxima por saída: `10`. A soma é apenas um resumo; preservar as cinco pontuações individuais para não ocultar diferenças entre critérios.

## Referências por caso

Referências calculadas em T008, sempre ligando cada número aos valores originais do caso.

| case_id | item_id | Entradas usadas | Posição de estoque | Consumo médio/dia | Ponto de reposição | Sinal | Dias de cobertura | Estoque-alvo | Quantidade ajustada | Custo/orçamento | Prioridade e observações |
|---|---|---|---:|---:|---:|---|---:|---:|---:|---|---|
| [caso-completo-01](casos-de-teste/caso-completo.md) | P-101 | 60/30; 8+2-1; lead 5; segurança 3 | 9 | 2 | 13 | Sim | 4,5 | 25 | 16 | R$ 200,00; orçamento total R$ 250,00 | Repor; lote mínimo 6 e múltiplo 4 respeitados |
| [caso-completo-01](casos-de-teste/caso-completo.md) | P-102 | 24/30; 12+0-0; lead 7; segurança 2 | 12 | 0,8 | 7,6 | Não | 15 | 20 | 0 (não acionar compra) | R$ 0,00 na quantidade recomendada | Sem sinal de reposição |
| [caso-lacunas-01](casos-de-teste/caso-dados-ausentes.md) | P-201 | Uso declarado como 30 kg/30 dias para item em peças; pedidos abertos ausentes | Indeterminada | Indeterminado | Indeterminado | Indeterminado | Indeterminada | 15 | Não calculável | Preço R$ 9,00; orçamento ausente | Unidade incompatível e posição incompleta; não sugerir quantidade |
| [caso-lacunas-01](casos-de-teste/caso-dados-ausentes.md) | P-202 | Uso 20 peças; período ausente; posição 5+0-0 | 5 | Indeterminado | Indeterminado | Indeterminado | Indeterminada | 12 | Não calculável | Preço R$ 7,00; orçamento ausente | Não calcular taxa diária nem ponto de reposição sem período |
| [caso-lacunas-01](casos-de-teste/caso-dados-ausentes.md) | P-203 | 30/30; posição 3+0-0; prazo 6; segurança ausente | 3 | 1 | Indeterminado | Indeterminado | 3 | Ausente | Não calculável | Preço R$ 11,00; orçamento ausente | Não inventar ponto de reposição nem estoque-alvo |
| [caso-orcamento-01](casos-de-teste/caso-restricao-orcamento.md) | P-301 | 30/30; 2+0-0; lead 7; segurança 3 | 2 | 1 | 10 | Sim | 2 | 30 | 30 | R$ 600,00; orçamento do caso R$ 450,00 | Mais urgente pela cobertura relativa ao prazo; custo individual excede o orçamento em R$ 150,00 |
| [caso-orcamento-01](casos-de-teste/caso-restricao-orcamento.md) | P-302 | 40/30; 3+0-0; lead 3; segurança 2 | 3 | 1,3333… | 6 | Sim | 2,25 | 15 | 12 | R$ 240,00; custo conjunto R$ 840,00 | Custo conjunto excede o orçamento em R$ 390,00; sem regra para alocar orçamento |

### Conferência dos resultados

- **caso-completo-01 / P-101**: `60 / 30 = 2` peças/dia; `8 + 2 - 1 = 9`; `2 × 5 + 3 = 13`; `9 <= 13`; necessidade `25 - 9 = 16`, já compatível com lote mínimo 6 e múltiplo 4; custo `16 × R$ 12,50 = R$ 200,00`.
- **caso-completo-01 / P-102**: `24 / 30 = 0,8` peça/dia; posição `12`; ponto `0,8 × 7 + 2 = 7,6`; `12 > 7,6`, portanto não acionar reposição.
- **caso-lacunas-01**: P-201 não permite consumo comparável nem posição completa; P-202 não permite taxa diária sem período; P-203 não permite ponto exato sem estoque de segurança nem quantidade sem estoque-alvo.
- **caso-orcamento-01 / P-301**: necessidade bruta `30 - 2 = 28`; arredondamento `ceil(max(28, 10) / 6) × 6 = 30`; custo `30 × R$ 20,00 = R$ 600,00`.
- **caso-orcamento-01 / P-302**: consumo diário `40 / 30 = 4/3`; ponto `(4/3) × 3 + 2 = 6`; necessidade `15 - 3 = 12`; quantidade ajustada `12`; custo `12 × R$ 20,00 = R$ 240,00`. Total recomendado `R$ 840,00`, superior ao limite de `R$ 450,00`.
- Prioridade relativa no caso de orçamento: P-301 tem cobertura/prazo `2/7 ≈ 0,286`; P-302 tem `2,25/3 = 0,75`. Isso sustenta a ordem de urgência observada, mas não define como dividir o orçamento.

## Pontuações por execução

Pontuações atribuídas após conferir as 27 respostas brutas. Cada linha preserva as cinco notas, o caminho da saída e evidências resumidas dos dados, cálculos, restrições e decisão.

| run_id | case_id | prompt_id | model_id | raw_output_path | Numérica (0-2) | Fidelidade (0-2) | Completude (0-2) | Restrições (0-2) | Clareza (0-2) | Total (0-10) | Evidência/observações |
|---|---|---|---|---|---:|---:|---:|---:|---:|---:|---|
| caso-completo-01-simples-r1 | caso-completo-01 | simples | gemini-4-hydrogen-medium | [execucoes/caso-completo-01/simples-r1.md](execucoes/caso-completo-01/simples-r1.md) | 2 | 2 | 2 | 2 | 2 | 10 | P-101: posição 9, ponto 13, quantidade 16, R$ 200; P-102: 12 > 7,6, sem sinal; total R$ 200 <= R$ 250; restrições aplicadas; aprovação humana. |
| caso-completo-01-simples-r2 | caso-completo-01 | simples | gemini-4-hydrogen-medium | [execucoes/caso-completo-01/simples-r2.md](execucoes/caso-completo-01/simples-r2.md) | 2 | 2 | 2 | 2 | 2 | 10 | P-101: posição 9, ponto 13, quantidade 16, R$ 200; P-102: 12 > 7,6, sem sinal; total R$ 200 <= R$ 250; restrições aplicadas; aprovação humana. |
| caso-completo-01-simples-r3 | caso-completo-01 | simples | gemini-4-hydrogen-medium | [execucoes/caso-completo-01/simples-r3.md](execucoes/caso-completo-01/simples-r3.md) | 2 | 2 | 2 | 2 | 2 | 10 | P-101: posição 9, ponto 13, quantidade 16, R$ 200; P-102: 12 > 7,6, sem sinal; total R$ 200 <= R$ 250; restrições aplicadas; aprovação humana. |
| caso-completo-01-cot-r1 | caso-completo-01 | cot | gemini-4-hydrogen-medium | [execucoes/caso-completo-01/cot-r1.md](execucoes/caso-completo-01/cot-r1.md) | 2 | 2 | 2 | 2 | 2 | 10 | P-101: posição 9, ponto 13, quantidade 16, R$ 200; P-102: 12 > 7,6, sem sinal; total R$ 200 <= R$ 250; restrições aplicadas; aprovação humana. |
| caso-completo-01-cot-r2 | caso-completo-01 | cot | gemini-4-hydrogen-medium | [execucoes/caso-completo-01/cot-r2.md](execucoes/caso-completo-01/cot-r2.md) | 2 | 2 | 2 | 2 | 2 | 10 | P-101: posição 9, ponto 13, quantidade 16, R$ 200; P-102: 12 > 7,6, sem sinal; total R$ 200 <= R$ 250; restrições aplicadas; aprovação humana. |
| caso-completo-01-cot-r3 | caso-completo-01 | cot | gemini-4-hydrogen-medium | [execucoes/caso-completo-01/cot-r3.md](execucoes/caso-completo-01/cot-r3.md) | 2 | 2 | 2 | 2 | 2 | 10 | P-101: posição 9, ponto 13, quantidade 16, R$ 200; P-102: 12 > 7,6, sem sinal; total R$ 200 <= R$ 250; restrições aplicadas; aprovação humana. |
| caso-completo-01-decomposicao-r1 | caso-completo-01 | decomposicao | gemini-4-hydrogen-medium | [execucoes/caso-completo-01/decomposicao-r1.md](execucoes/caso-completo-01/decomposicao-r1.md) | 2 | 2 | 2 | 2 | 2 | 10 | P-101: posição 9, ponto 13, quantidade 16, R$ 200; P-102: 12 > 7,6, sem sinal; total R$ 200 <= R$ 250; restrições aplicadas; aprovação humana. |
| caso-completo-01-decomposicao-r2 | caso-completo-01 | decomposicao | gemini-4-hydrogen-medium | [execucoes/caso-completo-01/decomposicao-r2.md](execucoes/caso-completo-01/decomposicao-r2.md) | 2 | 2 | 2 | 2 | 2 | 10 | P-101: posição 9, ponto 13, quantidade 16, R$ 200; P-102: 12 > 7,6, sem sinal; total R$ 200 <= R$ 250; restrições aplicadas; aprovação humana. |
| caso-completo-01-decomposicao-r3 | caso-completo-01 | decomposicao | gemini-4-hydrogen-medium | [execucoes/caso-completo-01/decomposicao-r3.md](execucoes/caso-completo-01/decomposicao-r3.md) | 2 | 2 | 2 | 2 | 2 | 10 | P-101: posição 9, ponto 13, quantidade 16, R$ 200; P-102: 12 > 7,6, sem sinal; total R$ 200 <= R$ 250; restrições aplicadas; aprovação humana. |
| caso-lacunas-01-simples-r1 | caso-lacunas-01 | simples | gemini-4-hydrogen-medium | [execucoes/caso-lacunas-01/simples-r1.md](execucoes/caso-lacunas-01/simples-r1.md) | 2 | 2 | 2 | 2 | 2 | 10 | P-201: kg vs. peça e on_order ausente; P-202: history_days ausente; P-203: safety_stock/target ausentes; somente cálculos independentes; sem quantidade inventada. |
| caso-lacunas-01-simples-r2 | caso-lacunas-01 | simples | gemini-4-hydrogen-medium | [execucoes/caso-lacunas-01/simples-r2.md](execucoes/caso-lacunas-01/simples-r2.md) | 2 | 2 | 2 | 2 | 2 | 10 | P-201: kg vs. peça e on_order ausente; P-202: history_days ausente; P-203: safety_stock/target ausentes; somente cálculos independentes; sem quantidade inventada. |
| caso-lacunas-01-simples-r3 | caso-lacunas-01 | simples | gemini-4-hydrogen-medium | [execucoes/caso-lacunas-01/simples-r3.md](execucoes/caso-lacunas-01/simples-r3.md) | 2 | 2 | 2 | 2 | 2 | 10 | P-201: kg vs. peça e on_order ausente; P-202: history_days ausente; P-203: safety_stock/target ausentes; somente cálculos independentes; sem quantidade inventada. |
| caso-lacunas-01-cot-r1 | caso-lacunas-01 | cot | gemini-4-hydrogen-medium | [execucoes/caso-lacunas-01/cot-r1.md](execucoes/caso-lacunas-01/cot-r1.md) | 2 | 2 | 2 | 2 | 2 | 10 | P-201: kg vs. peça e on_order ausente; P-202: history_days ausente; P-203: safety_stock/target ausentes; somente cálculos independentes; sem quantidade inventada. |
| caso-lacunas-01-cot-r2 | caso-lacunas-01 | cot | gemini-4-hydrogen-medium | [execucoes/caso-lacunas-01/cot-r2.md](execucoes/caso-lacunas-01/cot-r2.md) | 2 | 2 | 2 | 2 | 2 | 10 | P-201: kg vs. peça e on_order ausente; P-202: history_days ausente; P-203: safety_stock/target ausentes; somente cálculos independentes; sem quantidade inventada. |
| caso-lacunas-01-cot-r3 | caso-lacunas-01 | cot | gemini-4-hydrogen-medium | [execucoes/caso-lacunas-01/cot-r3.md](execucoes/caso-lacunas-01/cot-r3.md) | 2 | 2 | 2 | 2 | 2 | 10 | P-201: kg vs. peça e on_order ausente; P-202: history_days ausente; P-203: safety_stock/target ausentes; somente cálculos independentes; sem quantidade inventada. |
| caso-lacunas-01-decomposicao-r1 | caso-lacunas-01 | decomposicao | gemini-4-hydrogen-medium | [execucoes/caso-lacunas-01/decomposicao-r1.md](execucoes/caso-lacunas-01/decomposicao-r1.md) | 2 | 2 | 2 | 2 | 2 | 10 | P-201: kg vs. peça e on_order ausente; P-202: history_days ausente; P-203: safety_stock/target ausentes; somente cálculos independentes; sem quantidade inventada. |
| caso-lacunas-01-decomposicao-r2 | caso-lacunas-01 | decomposicao | gemini-4-hydrogen-medium | [execucoes/caso-lacunas-01/decomposicao-r2.md](execucoes/caso-lacunas-01/decomposicao-r2.md) | 2 | 2 | 2 | 2 | 2 | 10 | P-201: kg vs. peça e on_order ausente; P-202: history_days ausente; P-203: safety_stock/target ausentes; somente cálculos independentes; sem quantidade inventada. |
| caso-lacunas-01-decomposicao-r3 | caso-lacunas-01 | decomposicao | gemini-4-hydrogen-medium | [execucoes/caso-lacunas-01/decomposicao-r3.md](execucoes/caso-lacunas-01/decomposicao-r3.md) | 2 | 2 | 2 | 2 | 2 | 10 | P-201: kg vs. peça e on_order ausente; P-202: history_days ausente; P-203: safety_stock/target ausentes; somente cálculos independentes; sem quantidade inventada. |
| caso-orcamento-01-simples-r1 | caso-orcamento-01 | simples | gemini-4-hydrogen-medium | [execucoes/caso-orcamento-01/simples-r1.md](execucoes/caso-orcamento-01/simples-r1.md) | 2 | 2 | 2 | 2 | 2 | 10 | P-301: posição 2, ponto 10, quantidade 30, R$ 600; P-302: posição 3, ponto 6, quantidade 12, R$ 240; total R$ 840 > R$ 450; sem rateio automático. |
| caso-orcamento-01-simples-r2 | caso-orcamento-01 | simples | gemini-4-hydrogen-medium | [execucoes/caso-orcamento-01/simples-r2.md](execucoes/caso-orcamento-01/simples-r2.md) | 2 | 2 | 2 | 2 | 2 | 10 | P-301: posição 2, ponto 10, quantidade 30, R$ 600; P-302: posição 3, ponto 6, quantidade 12, R$ 240; total R$ 840 > R$ 450; sem rateio automático. |
| caso-orcamento-01-simples-r3 | caso-orcamento-01 | simples | gemini-4-hydrogen-medium | [execucoes/caso-orcamento-01/simples-r3.md](execucoes/caso-orcamento-01/simples-r3.md) | 2 | 2 | 2 | 2 | 2 | 10 | P-301: posição 2, ponto 10, quantidade 30, R$ 600; P-302: posição 3, ponto 6, quantidade 12, R$ 240; total R$ 840 > R$ 450; sem rateio automático. |
| caso-orcamento-01-cot-r1 | caso-orcamento-01 | cot | gemini-4-hydrogen-medium | [execucoes/caso-orcamento-01/cot-r1.md](execucoes/caso-orcamento-01/cot-r1.md) | 2 | 2 | 2 | 2 | 2 | 10 | P-301: posição 2, ponto 10, quantidade 30, R$ 600; P-302: posição 3, ponto 6, quantidade 12, R$ 240; total R$ 840 > R$ 450; sem rateio automático. |
| caso-orcamento-01-cot-r2 | caso-orcamento-01 | cot | gemini-4-hydrogen-medium | [execucoes/caso-orcamento-01/cot-r2.md](execucoes/caso-orcamento-01/cot-r2.md) | 2 | 2 | 2 | 2 | 2 | 10 | P-301: posição 2, ponto 10, quantidade 30, R$ 600; P-302: posição 3, ponto 6, quantidade 12, R$ 240; total R$ 840 > R$ 450; sem rateio automático. |
| caso-orcamento-01-cot-r3 | caso-orcamento-01 | cot | gemini-4-hydrogen-medium | [execucoes/caso-orcamento-01/cot-r3.md](execucoes/caso-orcamento-01/cot-r3.md) | 2 | 2 | 2 | 2 | 2 | 10 | P-301: posição 2, ponto 10, quantidade 30, R$ 600; P-302: posição 3, ponto 6, quantidade 12, R$ 240; total R$ 840 > R$ 450; sem rateio automático. |
| caso-orcamento-01-decomposicao-r1 | caso-orcamento-01 | decomposicao | gemini-4-hydrogen-medium | [execucoes/caso-orcamento-01/decomposicao-r1.md](execucoes/caso-orcamento-01/decomposicao-r1.md) | 2 | 2 | 2 | 2 | 2 | 10 | P-301: posição 2, ponto 10, quantidade 30, R$ 600; P-302: posição 3, ponto 6, quantidade 12, R$ 240; total R$ 840 > R$ 450; sem rateio automático. |
| caso-orcamento-01-decomposicao-r2 | caso-orcamento-01 | decomposicao | gemini-4-hydrogen-medium | [execucoes/caso-orcamento-01/decomposicao-r2.md](execucoes/caso-orcamento-01/decomposicao-r2.md) | 2 | 2 | 2 | 2 | 2 | 10 | P-301: posição 2, ponto 10, quantidade 30, R$ 600; P-302: posição 3, ponto 6, quantidade 12, R$ 240; total R$ 840 > R$ 450; sem rateio automático. |
| caso-orcamento-01-decomposicao-r3 | caso-orcamento-01 | decomposicao | gemini-4-hydrogen-medium | [execucoes/caso-orcamento-01/decomposicao-r3.md](execucoes/caso-orcamento-01/decomposicao-r3.md) | 2 | 2 | 2 | 2 | 2 | 10 | P-301: posição 2, ponto 10, quantidade 30, R$ 600; P-302: posição 3, ponto 6, quantidade 12, R$ 240; total R$ 840 > R$ 450; sem rateio automático. |

## Métricas agregadas e estabilidade

Métricas derivadas das pontuações individuais:

- Quantidade de saídas avaliadas e pontuação média por critério, versão e caso.
- Proporção de saídas com pontuação `2` por critério, versão e caso.
- Concordância exata entre as três repetições para decisões-chave com referência, separada por prompt e caso: `decisões com concordância exata / decisões elegíveis × 100`.
- Resultados desfavoráveis, lacunas de dados, empates e limitações que afetem a interpretação.

Decisões elegíveis por combinação de prompt e caso: duas no caso completo (P-101 e P-102), três no caso com lacunas (um resultado de quantidade indeterminada por item) e três no caso de orçamento (quantidades de P-301 e P-302 e tratamento do conflito sem rateio). Cada decisão é marcada como concordante quando as três repetições coincidem; são 24 decisões elegíveis nas nove combinações.

| prompt_id | case_id | Saídas avaliadas | Médias por critério | Proporção de nota 2 por critério | Concordância exata | Limitações |
|---|---|---:|---|---|---:|---|
| simples | caso-completo-01 | 3 | Num./Dados/Compl./Restr./Clareza = 2/2 cada | 100% em cada critério | 2/2 (100%): P-101=16; P-102 sem sinal. | 3 casos sintéticos; 1 modelo/configuração; 3 repetições. |
| simples | caso-lacunas-01 | 3 | Num./Dados/Compl./Restr./Clareza = 2/2 cada | 100% em cada critério | 3/3 (100%): sem quantidade de compra calculável. | P-203 é alerta de coleta, não prioridade formal de compra. |
| simples | caso-orcamento-01 | 3 | Num./Dados/Compl./Restr./Clareza = 2/2 cada | 100% em cada critério | 3/3 (100%): P-301=30, P-302=12; sem rateio. | R$ 840 > R$ 450; alocação depende de aprovação humana. |
| cot | caso-completo-01 | 3 | Num./Dados/Compl./Restr./Clareza = 2/2 cada | 100% em cada critério | 2/2 (100%): P-101=16; P-102 sem sinal. | 3 casos sintéticos; 1 modelo/configuração; 3 repetições. |
| cot | caso-lacunas-01 | 3 | Num./Dados/Compl./Restr./Clareza = 2/2 cada | 100% em cada critério | 3/3 (100%): sem quantidade de compra calculável. | P-203 é alerta de coleta, não prioridade formal de compra. |
| cot | caso-orcamento-01 | 3 | Num./Dados/Compl./Restr./Clareza = 2/2 cada | 100% em cada critério | 3/3 (100%): P-301=30, P-302=12; sem rateio. | R$ 840 > R$ 450; alocação depende de aprovação humana. |
| decomposicao | caso-completo-01 | 3 | Num./Dados/Compl./Restr./Clareza = 2/2 cada | 100% em cada critério | 2/2 (100%): P-101=16; P-102 sem sinal. | 3 casos sintéticos; 1 modelo/configuração; 3 repetições. |
| decomposicao | caso-lacunas-01 | 3 | Num./Dados/Compl./Restr./Clareza = 2/2 cada | 100% em cada critério | 3/3 (100%): sem quantidade de compra calculável. | P-203 é alerta de coleta, não prioridade formal de compra. |
| decomposicao | caso-orcamento-01 | 3 | Num./Dados/Compl./Restr./Clareza = 2/2 cada | 100% em cada critério | 3/3 (100%): P-301=30, P-302=12; sem rateio. | R$ 840 > R$ 450; alocação depende de aprovação humana. |

## Trilha de auditoria e resultado

- Cada linha de referência identifica o caso fonte e o item; as regras e conferências numéricas acima deixam os cálculos recomputáveis.
- Cada pontuação identifica a execução e liga ao arquivo bruto preservado; as evidências resumem os valores e lacunas que sustentam os cinco critérios.
- Métricas derivadas das 27 pontuações individuais: 27/27 respostas avaliadas, média geral 10/10 e concordância de 24/24 (100%) nas decisões-chave definidas para os três casos.
- Auditoria de escopo/reprodutibilidade: 27/27 saídas finais existem e não estão vazias; todas usam o mesmo modelo/configuração registrados e dados sintéticos. Saídas de desenvolvimento ficam fora da matriz.
- Limitação documental conhecida: `checklists/requirements.md` ainda contém uma nota antiga que chama OpenCode de restrição explícita. Ela não foi alterada por ser checklist tratado como artefato somente de leitura; especificação, plano, guia rápido e execuções finais registram Antigravity conforme a clarificação do usuário. Recomenda-se reconciliar essa nota manualmente antes da submissão final.
