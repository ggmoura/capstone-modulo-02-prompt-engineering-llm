Abaixo está a análise do caso **`caso-completo-01`**, organizada nas quatro etapas solicitadas, distinguindo os dados fornecidos dos cálculos realizados.

---

### 1. Validar os dados

**Status da etapa:** Concluída. Todos os campos necessários foram informados, sem valores ausentes, inconsistentes ou conflitantes.

* **Dados fornecidos do caso:**
  * Moeda: `BRL`
  * Limite de orçamento do caso: `R$ 250,00`
  * Observação explícita: zeros nos pedidos são valores informados, não campos ausentes.
* **P-101 (dados fornecidos):**
  * Unidade: `peça` (compatível com o consumo histórico em `peças`).
  * Período de histórico: `30 dias` (compatível com o prazo de reposição em `dias`).
  * Estoque atual (`on_hand_qty`): `8` | Pedidos em aberto (`on_order_qty`): `2` | Pedidos pendentes (`backorder_qty`): `1`.
  * Demais campos informados: consumo histórico (`60`), prazo de reposição (`5 dias`), estoque de segurança (`3`), estoque-alvo (`25`), lote mínimo (`6`), múltiplo de embalagem (`4`), preço unitário (`R$ 12,50`), restrição adicional (`Nenhuma informada`).
* **P-102 (dados fornecidos):**
  * Unidade: `peça` (compatível com o consumo histórico em `peças`).
  * Período de histórico: `30 dias` (compatível com o prazo de reposição em `dias`).
  * Estoque atual (`on_hand_qty`): `12` | Pedidos em aberto (`on_order_qty`): `0` | Pedidos pendentes (`backorder_qty`): `0`.
  * Demais campos informados: consumo histórico (`24`), prazo de reposição (`7 dias`), estoque de segurança (`2`), estoque-alvo (`20`), lote mínimo (`4`), múltiplo de embalagem (`2`), preço unitário (`R$ 8,00`), restrição adicional (`Nenhuma informada`).

---

### 2. Estimar a necessidade

**Status da etapa:** Concluída.

#### P-101
* **Dados fornecidos utilizados:** `historical_usage_qty = 60`, `history_days = 30`, `on_hand_qty = 8`, `on_order_qty = 2`, `backorder_qty = 1`, `lead_time_days = 5`, `safety_stock_qty = 3`.
* **Cálculos:**
  * `consumo_médio_diário` = `60 / 30` = **`2` peças/dia**
  * `posição` = `8 + 2 - 1` = **`9` peças**
  * `ponto_de_reposição` = `2 × 5 + 3` = **`13` peças**
  * `dias_de_cobertura` = `9 / 2` = **`4,5` dias**
  * `sinal_de_reposição` (`posição <= ponto_de_reposição`): `9 <= 13` → **Sim (há sinal de reposição)**

#### P-102
* **Dados fornecidos utilizados:** `historical_usage_qty = 24`, `history_days = 30`, `on_hand_qty = 12`, `on_order_qty = 0`, `backorder_qty = 0`, `lead_time_days = 7`, `safety_stock_qty = 2`.
* **Cálculos:**
  * `consumo_médio_diário` = `24 / 30` = **`0,8` peças/dia**
  * `posição` = `12 + 0 - 0` = **`12` peças**
  * `ponto_de_reposição` = `0,8 × 7 + 2` = **`7,6` peças**
  * `dias_de_cobertura` = `12 / 0,8` = **`15` dias**
  * `sinal_de_reposição` (`posição <= ponto_de_reposição`): `12 <= 7,6` → **Não (sem sinal de reposição)**

---

### 3. Aplicar restrições

**Status da etapa:** Concluída.

#### P-101 (item sinalizado)
* **Dados fornecidos utilizados:** `target_stock_qty = 25`, `minimum_order_qty = 6`, múltiplo de embalagem `p = 4`, preço unitário = `R$ 12,50`.
* **Cálculos:**
  * `necessidade_bruta` = `max(0, 25 - 9)` = **`16` peças**
  * Aplicação conjunta de lote mínimo e múltiplo de embalagem:
    `quantidade` = `ceil(max(16, 6) / 4) × 4` = `ceil(16 / 4) × 4` = `4 × 4` = **`16` peças**
  * Custo sugerido para P-101 = `16 × R$ 12,50` = **`R$ 200,00`**

#### P-102 (item não sinalizado)
* Como não há sinal de reposição (`posição = 12 > ponto_de_reposição = 7,6`), não há necessidade de reposição a calcular (**`0` peças**, custo **`R$ 0,00`**).

#### Verificação de orçamento
* **Dado fornecido:** limite de orçamento do caso = `R$ 250,00`.
* **Cálculo:** custo total das quantidades sugeridas = `R$ 200,00` (apenas P-101).
* **Resultado:** `R$ 200,00 <= R$ 250,00`. O total sugerido está **dentro do limite de orçamento** (sem conflito orçamentário).

---

### 4. Priorizar

**Status da etapa:** Concluída.

* **Candidatos à reposição (ordenados pela menor razão `dias_de_cobertura / lead_time_days`):**
  1. **P-101** — Prioridade 1
     * Razão cobertura/prazo (calculada): `4,5 / 5` = **`0,90`** (cobertura menor que o prazo do fornecedor).
     * Quantidade sugerida: **`16` peças** (custo estimado de **`R$ 200,00`**).
* **Itens não priorizados (sem sinal de reposição):**
  * **P-102** — Posição (`12`) acima do ponto de reposição (`7,6`); razão cobertura/prazo = `15 / 7` ≈ `2,14`. Nenhuma quantidade sugerida.
* **Empates:** Não há empates, pois apenas um item apresentou sinal de reposição.

> **Aviso:** Esta análise apresenta apenas uma recomendação baseada nos dados e regras fornecidos; nenhuma compra foi iniciada ou representada, e qualquer decisão de reposição depende de aprovação humana.