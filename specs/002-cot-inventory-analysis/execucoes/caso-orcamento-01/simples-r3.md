Abaixo está a análise dos itens do caso **`caso-orcamento-01`**, distinguindo os **dados fornecidos** dos **cálculos** realizados conforme as regras estabelecidas.

---

### Tabela Resumo por Peça

| Peça | Dados fornecidos (principais) | Lacunas / Conflitos | Posição de estoque (calculada) | Ponto de reposição (calculado) | Estado / Prioridade | Quantidade sugerida e efeito de lote/embalagem (calculados) | Custo unitário (fornecido) e custo sugerido (calculado) |
|---|---|---|---|---|---|---|---|
| **P-301** | Atual: 2; Aberto: 0; Pendente: 0; Consumo: 30 peças/30 dias; Prazo: 7 dias; Seg.: 3; Alvo: 30; Lote mín.: 10; Emb.: 6; Preço: R$ 20,00 | **Conflito de orçamento:** custo individual (R$ 600,00) já supera o orçamento total do caso (R$ 450,00) | **2 peças** (`2 + 0 - 0`) | **10 peças** (`(30/30) × 7 + 3`) | **Sinalizado — 1ª prioridade** (razão cobertura/prazo ≈ `0,29`) | **30 peças** (necessidade bruta `28`; lote mín. `10` atendido; embalagem `6` arredondou de `28` para `30`) | R$ 20,00 / un. → **R$ 600,00** |
| **P-302** | Atual: 3; Aberto: 0; Pendente: 0; Consumo: 40 peças/30 dias; Prazo: 3 dias; Seg.: 2; Alvo: 15; Lote mín.: 6; Emb.: 6; Preço: R$ 20,00 | **Conflito de orçamento conjunto:** cabe isoladamente (R$ 240,00), mas soma com P-301 excede R$ 450,00 | **3 peças** (`3 + 0 - 0`) | **6 peças** (`(40/30) × 3 + 2`) | **Sinalizado — 2ª prioridade** (razão cobertura/prazo = `0,75`) | **12 peças** (necessidade bruta `12`; lote mín. `6` e embalagem `6` atendidos exatamente, sem acréscimo) | R$ 20,00 / un. → **R$ 240,00** |

*Nota: não foram identificadas lacunas de dados ou incompatibilidades de unidades/períodos em nenhum dos dois itens (todos os valores, inclusive os zeros nos pedidos, foram informados).*

---

### Detalhamento dos Cálculos e Critério de Prioridade

* **Critério de prioridade:** ambos os itens estão com sinal de reposição ativo (`posição <= ponto_de_reposição`). A priorização segue a menor razão entre `dias_de_cobertura` e `lead_time_days`:
  1. **P-301:** `consumo_médio_diário` = `30 / 30` = `1 peça/dia`; `dias_de_cobertura` = `2 / 1` = `2 dias`. Razão = `2 / 7` ≈ **`0,2857`** (menor razão → **1ª prioridade**).
  2. **P-302:** `consumo_médio_diário` = `40 / 30` = `4/3 peças/dia` (≈ `1,3333`); `dias_de_cobertura` = `3 / (4/3)` = `2,25 dias`. Razão = `2,25 / 3` = **`0,75`** (**2ª prioridade**).

* **Efeito de lote mínimo e embalagem:**
  * **P-301:** `necessidade_bruta` = `max(0, 30 - 2) = 28`. Aplicando `ceil(max(28, 10) / 6) × 6`, chega-se a `5 × 6 = 30 peças` (a embalagem acrescentou 2 peças à necessidade bruta).
  * **P-302:** `necessidade_bruta` = `max(0, 15 - 3) = 12`. Aplicando `ceil(max(12, 6) / 6) × 6`, chega-se a `2 × 6 = 12 peças` (sem alteração por lote mínimo ou embalagem).

---

### Análise de Orçamento e Conflito

* **Orçamento total informado para o caso:** **R$ 450,00**.
* **Custo total das quantidades sugeridas (calculado):**
  * **P-301:** `30 × R$ 20,00` = **R$ 600,00**
  * **P-302:** `12 × R$ 20,00` = **R$ 240,00**
  * **Custo conjunto:** `R$ 600,00 + R$ 240,00` = **R$ 840,00**
* **Conflito identificado:** o custo conjunto sugerido (**R$ 840,00**) excede o limite de orçamento do caso (**R$ 450,00**) em **R$ 390,00**. Além disso, mesmo considerando apenas o item de maior prioridade (**P-301**, R$ 600,00), o valor já ultrapassa o orçamento disponível em R$ 150,00, enquanto **P-302** (R$ 240,00) caberia isoladamente no limite.

Como não foi fornecida regra de alocação orçamentária entre itens ou autorização para redução abaixo do estoque-alvo/lote mínimo, não é definida nenhuma redistribuição automática do orçamento. Qualquer decisão de compra, priorização financeira ou ajuste de quantidades depende de **aprovação humana**.