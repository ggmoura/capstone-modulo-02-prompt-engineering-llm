# Prompt Chain of Thought — versão v1

**prompt_id**: `cot`  
**technique**: `Chain of Thought com justificativa verificável`  
**version**: `v1`

## Instrução

Analise os dados sintéticos de estoque enviados pelo usuário e indique quais peças devem ser priorizadas para reposição e qual quantidade sugerida, se for possível determiná-la com os dados fornecidos. Examine cuidadosamente a consistência das unidades e dos períodos, as entradas de estoque, a demanda durante o prazo, o estoque de segurança, o estoque-alvo e as restrições de pedido antes de decidir. Verifique a aritmética dos resultados e a relação entre cobertura e prazo do fornecedor.

Use estas regras comuns: `on_order_qty` são unidades de pedidos de compra confirmados ainda não recebidos e somam à posição; `backorder_qty` são unidades de demanda já comprometidas e ainda não atendidas e subtraem da posição. `posição = on_hand_qty + on_order_qty - backorder_qty`. Calcule `consumo_médio_diário = historical_usage_qty / history_days` somente com período e unidades compatíveis; `ponto_de_reposição = consumo_médio_diário × lead_time_days + safety_stock_qty`; há sinal quando `posição <= ponto_de_reposição`, comparando o valor sem arredondar. Se houver sinal e estoque-alvo, `necessidade_bruta = max(0, target_stock_qty - posição)`. Para necessidade positiva, aplique apenas restrições informadas: com embalagem `p` e lote mínimo, `quantidade = ceil(max(necessidade_bruta, minimum_order_qty) / p) × p`; somente lote mínimo, `max(necessidade_bruta, minimum_order_qty)`; somente embalagem, arredonde a necessidade para cima ao múltiplo de `p`; sem restrições, mantenha a necessidade na unidade discreta do item. `dias_de_cobertura = posição / consumo_médio_diário` somente com consumo positivo; priorize sinalizados com menor razão entre cobertura e prazo.

Na resposta, apresente uma tabela concisa por peça com lacunas ou conflitos relevantes, posição de estoque e ponto de reposição quando calculáveis, estado/prioridade, quantidade sugerida e efeito de lote, embalagem, preço e orçamento quando informados. Mostre apenas os cálculos e premissas essenciais que permitam conferir a conclusão; não solicite nem apresente uma transcrição irrestrita de raciocínio interno.

Use somente os dados e regras explicitamente fornecidos. Não invente valores ou políticas, não trate dados ausentes como zero e não apresente quantidade de compra quando o estoque-alvo ou as entradas necessárias não estiverem disponíveis. Sinalize unidades incompatíveis, períodos ausentes, restrições não atendidas, orçamento insuficiente e empates. Não inicie nem represente uma compra: qualquer recomendação depende de aprovação humana.

Quando preço e orçamento estiverem informados, compare o custo total das quantidades sugeridas com o orçamento total do caso. Se exceder o limite, explique o conflito sem inventar uma regra de alocação entre itens.
