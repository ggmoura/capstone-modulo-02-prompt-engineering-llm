### Análise de Reposição — Caso `caso-orcamento-01`

#### 1. Critério de Prioridade
Ambas as peças (**P-301** e **P-302**) estão abaixo do ponto de reposição (`posição <= ponto_de_reposição`), portanto ambas geram sinal de reposição. A priorização segue a menor razão entre **dias de cobertura** (`posição / consumo_médio_diário`) e **prazo de reposição** (`lead_time_days`):
1. **P-301** (Prioridade 1): razão `2 / 7 ≈ 0,29`
2. **P-302** (Prioridade 2): razão `2,25 / 3 = 0,75`

---

#### 2. Tabela Concisa por Peça

| Peça | Posição (calc.) | Consumo médio diário (calc.) | Ponto de reposição (calc.) | Cobertura / Prazo (calc.) | Estado / Prioridade | Qtd. sugerida (calc.) | Efeito de lote, embalagem e preço | Lacunas ou conflitos |
|---|---:|---:|---:|---:|---|---:|---|---|
| **P-301** | 2 peças | 1,00 peça/dia | 10 peças | 2 dias / 7 dias (`≈ 0,29`) | Sinalizado — **Prioridade 1** | **30 peças** | Lote mín. 10 (atendido); nec. bruta de 28 arredondada ao múltiplo de 6 → **30 peças**. Custo: **R$ 600,00** (30 × R$ 20,00) | **Orçamento insuficiente**: o item sozinho (R$ 600,00) já excede o limite total do caso (R$ 450,00) em R$ 150,00. |
| **P-302** | 3 peças | 1,33 peça/dia (`40/30`) | 6 peças | 2,25 dias / 3 dias (`0,75`) | Sinalizado — **Prioridade 2** | **12 peças** | Lote mín. 6 e múltiplo de 6 já atendidos pela nec. bruta de 12 → **12 peças** (sem ajuste). Custo: **R$ 240,00** (12 × R$ 20,00) | Cabe individualmente no orçamento (R$ 240,00 ≤ R$ 450,00), mas participa do **conflito conjunto** de orçamento. |

---

#### 3. Distinção entre Dados Fornecidos e Cálculos

**P-301**
* **Dados fornecidos**: unidade `peça`; consumo histórico `30 peças em 30 dias`; estoque atual `2`; pedidos em aberto `0`; pedidos pendentes `0`; prazo de reposição `7 dias`; estoque de segurança `3`; estoque-alvo `30`; lote mínimo `10`; múltiplo de embalagem `6`; preço unitário `R$ 20,00`; nenhuma restrição adicional informada.
* **Cálculos**:
  * `posição = 2 + 0 - 0 = 2` peças
  * `consumo_médio_diário = 30 / 30 = 1` peça/dia
  * `ponto_de_reposição = 1 × 7 + 3 = 10` peças (`2 <= 10` → sinalizado)
  * `necessidade_bruta = max(0, 30 - 2) = 28` peças
  * `quantidade = ceil(max(28, 10) / 6) × 6 = ceil(4,67) × 6 = 5 × 6 = 30` peças
  * `custo = 30 × R$ 20,00 = R$ 600,00`
  * `dias_de_cobertura = 2 / 1 = 2` dias; razão `2 / 7 ≈ 0,2857`

**P-302**
* **Dados fornecidos**: unidade `peça`; consumo histórico `40 peças em 30 dias`; estoque atual `3`; pedidos em aberto `0`; pedidos pendentes `0`; prazo de reposição `3 dias`; estoque de segurança `2`; estoque-alvo `15`; lote mínimo `6`; múltiplo de embalagem `6`; preço unitário `R$ 20,00`; nenhuma restrição adicional informada.
* **Cálculos**:
  * `posição = 3 + 0 - 0 = 3` peças
  * `consumo_médio_diário = 40 / 30 = 1,3333...` peças/dia
  * `ponto_de_reposição = (40 / 30) × 3 + 2 = 4 + 2 = 6` peças (`3 <= 6` → sinalizado)
  * `necessidade_bruta = max(0, 15 - 3) = 12` peças
  * `quantidade = ceil(max(12, 6) / 6) × 6 = ceil(2) × 6 = 2 × 6 = 12` peças
  * `custo = 12 × R$ 20,00 = R$ 240,00`
  * `dias_de_cobertura = 3 / (40 / 30) = 2,25` dias; razão `2,25 / 3 = 0,75`

---

#### 4. Comparação com o Orçamento e Conflito Identificado
* **Orçamento total informado**: **R$ 450,00**.
* **Custo conjunto das quantidades sugeridas**: `R$ 600,00 (P-301) + R$ 240,00 (P-302) = R$ 840,00`.
* **Conflito**: O custo total sugerido (**R$ 840,00**) excede o limite de orçamento (**R$ 450,00**) em **R$ 390,00**. Além disso, o item de maior prioridade (**P-301**, R$ 600,00) ultrapassa individualmente o orçamento disponível, enquanto apenas **P-302** (R$ 240,00) caberia no teto isoladamente.
* Não há regra de alocação ou priorização financeira informada no caso para fracionar ou descartar itens diante da restrição orçamentária; portanto, não se define uma divisão de orçamento.

> **Observação**: Nenhuma compra é iniciada ou representada por esta análise; qualquer decisão sobre aprovação, ajuste de orçamento ou seleção de itens depende exclusivamente de aprovação humana.