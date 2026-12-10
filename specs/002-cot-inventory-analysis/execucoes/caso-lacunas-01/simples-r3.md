Com base exclusivamente nos dados do caso `caso-lacunas-01` e nas regras fornecidas, **nenhum dos três itens (P-201, P-202 e P-203) permite determinar quantidade sugerida de reposição ou priorização conclusiva** no momento, pois todos possuem lacunas ou conflitos em entradas obrigatórias.

---

### Tabela resumo por peça

| Item | Lacunas / conflitos relevantes | Posição de estoque (cálculo) | Ponto de reposição (cálculo) | Estado / Prioridade | Quantidade sugerida | Efeito de lote, embalagem, preço e orçamento |
|---|---|---|---|---|---|---|
| **P-201** | Conflito de unidade no consumo (`30 kg` vs. item em `peça`); `pedidos em aberto` ausente; orçamento ausente | Não calculável (falta `on_order_qty`) | Não calculável (unidades incompatíveis impedem consumo diário) | **Bloqueado / Indeterminado** | Não determinável | Lote mín. (`4 peças`), embalagem (`2 peças`) e preço (`R$ 9,00`) informados, mas inaplicáveis; orçamento não informado |
| **P-202** | Duração do histórico (`history_days`) ausente; orçamento ausente | **5 peças** (`5 + 0 - 0`) | Não calculável (falta período para consumo diário) | **Bloqueado / Indeterminado** | Não determinável | Lote mín. (`2 peças`), embalagem (`2 peças`) e preço (`R$ 7,00`) informados, mas inaplicáveis; orçamento não informado |
| **P-203** | `estoque de segurança` ausente; `estoque-alvo` ausente; orçamento ausente | **3 peças** (`3 + 0 - 0`) | Não calculável (falta `safety_stock_qty`) | **Bloqueado / Indeterminado** *(cobertura calculada de 3 dias < prazo de 6 dias)* | Não determinável | Lote mín. (`2 peças`), embalagem (`2 peças`) e preço (`R$ 11,00`) informados, mas inaplicáveis; orçamento não informado |

---

### Distinção entre dados fornecidos, cálculos e dependências afetadas

1. **P-201**
   - **Dados fornecidos**: unidade `peça`; estoque atual `4 peças`; pedidos pendentes `0 peças`; prazo `5 dias`; estoque de segurança `2 peças`; estoque-alvo `15 peças`; lote mínimo `4 peças`; embalagem `2 peças`; preço `R$ 9,00`; consumo histórico `30 kg em 30 dias`; pedidos em aberto e orçamento `Não informado`.
   - **Cálculos possíveis**: nenhum.
   - **Dependências afetadas**:
     - A ausência de `on_order_qty` (pedidos em aberto) impede calcular `posição`, verificar sinal de reposição, calcular `dias_de_cobertura` e calcular `necessidade_bruta`.
     - O conflito de unidade (`kg` vs. `peça`) impede calcular `consumo_médio_diário`, `ponto_de_reposição`, `dias_de_cobertura` e verificar o sinal de reposição.

2. **P-202**
   - **Dados fornecidos**: unidade `peça`; consumo histórico `20 peças` (duração não informada); estoque atual `5 peças`; pedidos em aberto `0 peças`; pedidos pendentes `0 peças`; prazo `4 dias`; estoque de segurança `2 peças`; estoque-alvo `12 peças`; lote mínimo `2 peças`; embalagem `2 peças`; preço `R$ 7,00`; orçamento `Não informado`.
   - **Cálculos possíveis**: `posição = 5 + 0 - 0 = 5 peças`.
   - **Dependências afetadas**:
     - A ausência de `history_days` impede calcular `consumo_médio_diário`, `ponto_de_reposição`, `dias_de_cobertura`, a confirmação de sinal (`posição <= ponto_de_reposição`) e, consequentemente, a `necessidade_bruta` e a quantidade sugerida.

3. **P-203**
   - **Dados fornecidos**: unidade `peça`; consumo histórico `30 peças em 30 dias`; estoque atual `3 peças`; pedidos em aberto `0 peças`; pedidos pendentes `0 peças`; prazo `6 dias`; lote mínimo `2 peças`; embalagem `2 peças`; preço `R$ 11,00`; estoque de segurança, estoque-alvo e orçamento `Não informado`.
   - **Cálculos possíveis**:
     - `posição = 3 + 0 - 0 = 3 peças`
     - `consumo_médio_diário = 30 / 30 = 1 peça/dia`
     - `dias_de_cobertura = 3 / 1 = 3 dias` (razão cobertura/prazo = `3 / 6 = 0,5`)
   - **Dependências afetadas**:
     - A ausência de `safety_stock_qty` impede calcular o `ponto_de_reposição` e confirmar formalmente o sinal de reposição (mesmo observando que `dias_de_cobertura = 3 dias` já é menor que `lead_time_days = 6 dias`).
     - A ausência de `target_stock_qty` impede calcular `necessidade_bruta` e a quantidade sugerida de compra.

---

### Critério de prioridade, orçamento e próximos passos

- **Critério de prioridade**: pelas regras fornecidas, itens sinalizados (`posição <= ponto_de_reposição`) são priorizados pela **menor razão `dias_de_cobertura / lead_time_days`**. Como nenhum item tem `ponto_de_reposição` calculável, não há fila de prioridade confirmada nem empates a reportar; apenas P-203 apresenta cobertura calculável (`0,5` do prazo de reposição), servindo como alerta para coleta urgente dos parâmetros faltantes.
- **Orçamento**: não há quantidade sugerida calculável nem limite de orçamento informado no caso, portanto não é possível apurar custo total ou verificar suficiência orçamentária.
- **Governança**: nenhuma compra é iniciada ou representada nesta análise; qualquer ação ou recomendação futura depende de regularização dos dados ausentes/conflitantes e de **aprovação humana**.