## Análise — `caso-lacunas-01`

Aplicando apenas os dados e regras do prompt `simples v1`. Legenda: **(D)** = dado fornecido; **(C)** = cálculo; **indeterminado** = ausência/conflito impede o cálculo, não equivale a zero.

### Tabela por peça

| Peça | Lacunas / conflitos relevantes | Posição de estoque | Ponto de reposição | Estado / prioridade | Quantidade sugerida | Lote, embalagem, preço e orçamento |
|---|---|---|---|---|---|---|
| **P-201** | `on_order_qty` **não informado**; consumo histórico em **kg** incompatível com item em **peça** | **Indeterminada** — (C) `4 + ? − 0` não fecha | **Não calculável** — sem consumo diário válido | **Indeterminado**; não priorizável com os dados atuais | **Não determinável** | (D) mínimo 4 peças, múltiplo 2, R$ 9,00/peça. Efeito de arredondamento só seria aplicável a uma necessidade calculável. Orçamento **não informado** |
| **P-202** | Período do histórico (`history_days`) **não informado** | **5 peças** — (C) `5 + 0 − 0` | **Não calculável** — falta consumo médio diário | **Indeterminado**; sem sinal, não priorizável | **Não determinável** | (D) mínimo 2 peças, múltiplo 2, R$ 7,00/peça. Orçamento **não informado** |
| **P-203** | Estoque de segurança e estoque-alvo **não informados** | **3 peças** — (C) `3 + 0 − 0` | **Não calculável** — falta `safety_stock_qty`; não deve ser inventado | **Indeterminado**; não priorizável. Observação: (C) cobertura = `3 / 1 = 3 dias` contra prazo de 6 dias — alerta factual, **não** sinal formal | **Não determinável** — falta estoque-alvo | (D) mínimo 2 peças, múltiplo 2, R$ 11,00/peça. Orçamento **não informado** |

### Dados fornecidos × cálculos

- **P-201**: fornecidos estoque 4, pendentes 0, prazo 5, segurança 2, alvo 15, mínimo 4, múltiplo 2, preço R$ 9,00. Cálculo de posição bloqueado por pedidos em aberto ausente; consumo diário bloqueado pelo conflito kg/peça.
- **P-202**: fornecidos estoque 5, em aberto 0, pendentes 0, prazo 4, segurança 2, alvo 12, mínimo 2, múltiplo 2, preço R$ 7,00. Posição calculada em 5 peças; consumo diário bloqueado pela ausência do período.
- **P-203**: fornecidos estoque 3, em aberto 0, pendentes 0, prazo 6, mínimo 2, múltiplo 2, preço R$ 11,00. Consumo diário calculado em `30 / 30 = 1 peça/dia`; posição calculada em 3 peças; ponto de reposição bloqueado pela ausência de estoque de segurança.

### Dependências afetadas por cada lacuna/conflito

- **P-201 — pedidos em aberto ausente**: posição → sinal → necessidade bruta → quantidade.
- **P-201 — conflito de unidade (kg × peça)**: consumo médio diário → ponto de reposição → sinal → quantidade.
- **P-202 — período do histórico ausente**: consumo médio diário → ponto de reposição → sinal → quantidade.
- **P-203 — estoque de segurança ausente**: ponto de reposição → sinal.
- **P-203 — estoque-alvo ausente**: necessidade bruta → quantidade de compra.

### Critério de prioridade

O critério previsto é priorizar itens **com sinal** (`posição <= ponto de reposição`, sem arredondar), ordenando pela menor razão entre cobertura e prazo de reposição e sinalizando empates. Nenhum dos três itens teve sinal determinável, portanto **não há ranking de prioridade nem recomendação de compra** para este caso.

### Orçamento

Os três itens têm **limite de orçamento não informado**. Como não há quantidade determinável nem orçamento total do caso, não é possível comparar custo total das sugestões com limite algum; qualquer valor de compra seria inventado.

### Conclusão

Não é possível indicar peça prioritária nem quantidade sugerida com os dados atuais. Para destravar o caso seriam necessários, no mínimo: `on_order_qty` de P-201 e consumo em unidade compatível; `history_days` de P-202; `safety_stock_qty` e `target_stock_qty` de P-203 — além do limite de orçamento, se a intenção for validar custo. Nenhuma compra é iniciada; qualquer recomendação depende de aprovação humana.
