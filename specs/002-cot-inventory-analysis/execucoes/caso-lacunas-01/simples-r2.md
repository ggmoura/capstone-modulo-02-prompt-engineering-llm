Com base exclusivamente nos dados fornecidos no caso `caso-lacunas-01` e nas regras do prompt, **não é possível determinar quantidades sugeridas de compra nem confirmar a priorização de reposição** para nenhuma das três peças, devido a lacunas e conflitos críticos nos dados de entrada.

Qualquer decisão ou eventual recomendação após o saneamento dos dados depende de aprovação humana; nenhuma compra é iniciada ou representada nesta análise.

---

### Tabela de análise por peça

| Peça | Lacunas ou conflitos relevantes (dados fornecidos) | Posição de estoque (cálculo) | Ponto de reposição (cálculo) | Estado / Prioridade | Quantidade sugerida (cálculo) | Efeito de lote, embalagem, preço e orçamento |
|---|---|---|---|---|---|---|
| **P-201** | **Conflito de unidade** no consumo (`30 kg` vs. item em `peça`); **pedidos em aberto** não informados; orçamento não informado. | **Não calculável** (depende de `on_order_qty` ausente; estoque atual = `4 peças`, pendentes = `0 peças`). | **Não calculável** (depende do consumo médio diário, bloqueado pela unidade incompatível `kg`). | **Indeterminado / Bloqueado por dados** (sem posição e sem ponto de reposição). | **Não determinável** (sem sinal e sem posição para comparar ao estoque-alvo de `15 peças`). | Lote mínimo (`4 peças`), embalagem (`2 peças`) e preço (`R$ 9,00`) informados, mas sem efeito aplicável pela ausência de quantidade sugerida. Orçamento não informado. |
| **P-202** | **Período do histórico ausente** (`20 peças` sem `history_days`); orçamento não informado. | **`5 peças`** (`5 + 0 - 0`). | **Não calculável** (depende do consumo médio diário, bloqueado pela ausência da duração do histórico). | **Indeterminado / Bloqueado por dados** (sem ponto de reposição e sem cobertura calculável). | **Não determinável** (sem confirmação de sinal para comparar ao estoque-alvo de `12 peças`). | Lote mínimo (`2 peças`), embalagem (`2 peças`) e preço (`R$ 7,00`) informados, mas sem efeito aplicável pela ausência de quantidade sugerida. Orçamento não informado. |
| **P-203** | **Estoque de segurança** e **estoque-alvo** não informados; orçamento não informado. | **`3 peças`** (`3 + 0 - 0`). | **Não calculável** (consumo médio diário = `1 peça/dia` [`30 / 30`], prazo = `6 dias`, mas `safety_stock_qty` está ausente). | **Indeterminado / Bloqueado por dados** (cobertura = `3 dias` [`3 / 1`], razão cobertura/prazo = `0,5` [`3 / 6`], porém sinal não confirmável sem ponto de reposição). | **Não determinável** (ausência de `target_stock_qty` e de confirmação do sinal). | Lote mínimo (`2 peças`), embalagem (`2 peças`) e preço (`R$ 11,00`) informados, mas sem efeito aplicável pela ausência de quantidade sugerida. Orçamento não informado. |

---

### Distinção entre dados fornecidos, cálculos e dependências afetadas

* **P-201**
  * **Dados fornecidos**: estoque atual (`4 peças`), pedidos pendentes (`0 peças`), prazo (`5 dias`), estoque de segurança (`2 peças`), estoque-alvo (`15 peças`), lote mínimo (`4 peças`), embalagem (`2 peças`), preço (`R$ 9,00`), consumo histórico (`30 kg` em `30 dias` — unidade incompatível), pedidos em aberto (ausente) e orçamento (ausente).
  * **Dependências afetadas**: a ausência de `on_order_qty` impede o cálculo da posição de estoque (não deve ser assumido como zero); a incompatibilidade de unidade (`kg` vs. `peça`) impede o cálculo do consumo médio diário, do ponto de reposição, dos dias de cobertura, da necessidade bruta e da quantidade sugerida.

* **P-202**
  * **Dados fornecidos**: estoque atual (`5 peças`), pedidos em aberto (`0 peças`), pedidos pendentes (`0 peças`), consumo histórico (`20 peças` sem período), prazo (`4 dias`), estoque de segurança (`2 peças`), estoque-alvo (`12 peças`), lote mínimo (`2 peças`), embalagem (`2 peças`), preço (`R$ 7,00`) e orçamento (ausente).
  * **Cálculo realizado**: posição = `5 + 0 - 0 = 5 peças`.
  * **Dependências afetadas**: a ausência de `history_days` impede o cálculo do consumo médio diário, do ponto de reposição, dos dias de cobertura, da verificação de sinal, da necessidade bruta e da quantidade sugerida.

* **P-203**
  * **Dados fornecidos**: estoque atual (`3 peças`), pedidos em aberto (`0 peças`), pedidos pendentes (`0 peças`), consumo histórico (`30 peças` em `30 dias`), prazo (`6 dias`), lote mínimo (`2 peças`), embalagem (`2 peças`), preço (`R$ 11,00`), estoque de segurança (ausente), estoque-alvo (ausente) e orçamento (ausente).
  * **Cálculos realizados**:
    * Posição = `3 + 0 - 0 = 3 peças`.
    * Consumo médio diário = `30 / 30 = 1 peça/dia`.
    * Dias de cobertura = `3 / 1 = 3 dias` (razão cobertura/prazo = `3 / 6 = 0,5`).
  * **Dependências afetadas**: a ausência de `safety_stock_qty` impede o cálculo do ponto de reposição e a confirmação do sinal de reposição; a ausência de `target_stock_qty` impede o cálculo da necessidade bruta e da quantidade sugerida.

---

### Critério de prioridade e restrições financeiras

* **Critério de prioridade**: pelas regras fornecidas, devem ser priorizados os itens **sinalizados** (`posição <= ponto_de_reposição`) que apresentem a **menor razão entre dias de cobertura e prazo de reposição** (`dias_de_cobertura / lead_time_days`). Como nenhum item possui ponto de reposição calculável, não há sinal confirmado nem ordenação válida de prioridade para reposição.
* **Orçamento**: embora os preços unitários tenham sido informados (`R$ 9,00`, `R$ 7,00` e `R$ 11,00`), o **limite de orçamento não foi informado** em nenhum dos itens e não há quantidades sugeridas válidas, impossibilitando qualquer verificação de custo total contra orçamento.