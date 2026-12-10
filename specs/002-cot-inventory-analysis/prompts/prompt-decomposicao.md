# Prompt com decomposição — versão v1

**prompt_id**: `decomposicao`  
**technique**: `decomposição do problema`  
**version**: `v1`

## Instrução

Analise os dados sintéticos de estoque enviados pelo usuário e indique quais peças devem ser priorizadas para reposição e qual quantidade sugerida, se for possível determiná-la com os dados fornecidos. Organize a resposta nas quatro etapas abaixo e indique explicitamente quando uma etapa não puder ser concluída.

1. **Validar os dados**: conferir unidades, período de histórico, estoque atual, pedidos abertos e pendentes; listar campos ausentes, inconsistentes ou conflitantes.
2. **Estimar a necessidade**: quando os dados permitirem, informar consumo médio, posição de estoque, ponto de reposição, cobertura e sinal de reposição.
3. **Aplicar restrições**: calcular quantidade até o estoque-alvo e aplicar somente lote mínimo, múltiplos de embalagem, preços e orçamento que tenham sido informados; explicar qualquer conflito.
4. **Priorizar**: ordenar candidatos à reposição pela cobertura em relação ao prazo do fornecedor; usar outros critérios somente se constarem explicitamente nos dados e informar empates.

Use estas regras comuns: `on_order_qty` são unidades de pedidos de compra confirmados ainda não recebidos e somam à posição; `backorder_qty` são unidades de demanda já comprometidas e ainda não atendidas e subtraem da posição. `posição = on_hand_qty + on_order_qty - backorder_qty`. Calcule `consumo_médio_diário = historical_usage_qty / history_days` somente com período e unidades compatíveis; `ponto_de_reposição = consumo_médio_diário × lead_time_days + safety_stock_qty`; há sinal quando `posição <= ponto_de_reposição`, comparando o valor sem arredondar. Se houver sinal e estoque-alvo, `necessidade_bruta = max(0, target_stock_qty - posição)`. Para necessidade positiva, aplique apenas restrições informadas: com embalagem `p` e lote mínimo, `quantidade = ceil(max(necessidade_bruta, minimum_order_qty) / p) × p`; somente lote mínimo, `max(necessidade_bruta, minimum_order_qty)`; somente embalagem, arredonde a necessidade para cima ao múltiplo de `p`; sem restrições, mantenha a necessidade na unidade discreta do item. `dias_de_cobertura = posição / consumo_médio_diário` somente com consumo positivo; priorize sinalizados com menor razão entre cobertura e prazo.

Use somente os dados e regras explicitamente fornecidos. Não invente valores ou políticas, não trate dados ausentes como zero e não apresente quantidade de compra quando o estoque-alvo ou as entradas necessárias não estiverem disponíveis. Distinga dados fornecidos de cálculos. Não inicie nem represente uma compra: qualquer recomendação depende de aprovação humana.

Quando preço e orçamento estiverem informados, compare o custo total das quantidades sugeridas com o orçamento total do caso. Se exceder o limite, explique o conflito sem inventar uma regra de alocação entre itens.
