### Análise de Reposição — `caso-completo-01`

Apenas a peça **P-101** deve ser priorizada para reposição no momento, com sugestão de **16 peças** (custo estimado de **R$ 200,00**). A peça **P-102** está acima do ponto de reposição e não requer compra. O custo total sugerido (**R$ 200,00**) fica abaixo do limite de orçamento do caso (**R$ 250,00**).

> **Aviso:** Esta análise é apenas uma recomendação baseada nos dados e regras fornecidos; nenhuma compra foi iniciada ou representada, e qualquer pedido depende de aprovação humana.

---

### Tabela Resumo por Peça

| Peça | Lacunas / Conflitos | Posição (calculada) | Ponto de Reposição (calculado) | Estado / Prioridade | Quantidade Sugerida | Efeito de Lote, Embalagem, Preço e Orçamento |
|---|---|---|---|---|---|---|
| **P-101** | Nenhuma lacuna ou conflito | **9 peças** (`8 + 2 - 1`) | **13 peças** (`2 × 5 + 3`) | **Sinalizada — Prioridade 1** (razão cobertura/prazo: `0,90`) | **16 peças** | Necessidade bruta de `16` peças já atende ao lote mínimo (`6`) e é múltipla da embalagem (`4`), sem ajuste adicional. Custo: **R$ 200,00** (`16 × R$ 12,50`), dentro do orçamento de R$ 250,00. |
| **P-102** | Nenhuma lacuna ou conflito | **12 peças** (`12 + 0 - 0`) | **7,6 peças** (`0,8 × 7 + 2`) | **Sem sinal** (posição > ponto de reposição) | **0 peças** (não aplicável) | Lote mínimo (`4`), embalagem (`2`) e preço (`R$ 8,00`) não se aplicam porque não há necessidade de reposição. Custo: **R$ 0,00**. |

---

### Distinção entre Dados Fornecidos e Cálculos

#### **P-101**
* **Dados fornecidos:** unidade `peça`; consumo histórico `60 peças em 30 dias`; estoque atual `8`; pedidos em aberto `2`; pedidos pendentes `1`; prazo de reposição `5 dias`; estoque de segurança `3`; estoque-alvo `25`; lote mínimo `6`; múltiplo de embalagem `4`; preço unitário `R$ 12,50`; restrição adicional `Nenhuma informada`.
* **Cálculos:**
  * `posição` = `8 + 2 - 1` = **9 peças**
  * `consumo_médio_diário` = `60 / 30` = **2 peças/dia** (período e unidade compatíveis)
  * `ponto_de_reposição` = `2 × 5 + 3` = **13 peças**
  * Sinal: `9 <= 13` → **Sim**
  * `necessidade_bruta` = `max(0, 25 - 9)` = **16 peças**
  * Restrições (`lote mínimo = 6`, `embalagem = 4`): `ceil(max(16, 6) / 4) × 4` = `ceil(16 / 4) × 4` = **16 peças**
  * `dias_de_cobertura` = `9 / 2` = **4,5 dias**
  * Razão cobertura / prazo = `4,5 / 5` = **0,90**
  * Custo sugerido = `16 × R$ 12,50` = **R$ 200,00**

#### **P-102**
* **Dados fornecidos:** unidade `peça`; consumo histórico `24 peças em 30 dias`; estoque atual `12`; pedidos em aberto `0` (valor informado); pedidos pendentes `0` (valor informado); prazo de reposição `7 dias`; estoque de segurança `2`; estoque-alvo `20`; lote mínimo `4`; múltiplo de embalagem `2`; preço unitário `R$ 8,00`; restrição adicional `Nenhuma informada`.
* **Cálculos:**
  * `posição` = `12 + 0 - 0` = **12 peças**
  * `consumo_médio_diário` = `24 / 30` = **0,8 peças/dia** (período e unidade compatíveis)
  * `ponto_de_reposição` = `0,8 × 7 + 2` = **7,6 peças**
  * Sinal: `12 <= 7,6` → **Não** (não gera necessidade de reposição)
  * `dias_de_cobertura` = `12 / 0,8` = **15 dias** (razão cobertura / prazo = `15 / 7 ≈ 2,14`)

---

### Critério de Prioridade e Avaliação de Orçamento

* **Critério de prioridade:** Entre os itens com sinal de reposição (`posição <= ponto_de_reposição`), prioriza-se o item com menor razão `dias_de_cobertura / lead_time_days`. Como apenas **P-101** foi sinalizada (com cobertura de `4,5 dias` para um prazo de `5 dias`, razão `0,90`), ela ocupa a única posição prioritária. Não houve empates.
* **Comparação com o orçamento:** O custo total das quantidades sugeridas é **R$ 200,00** (`R$ 200,00` da P-101 + `R$ 0,00` da P-102), valor compatível com o limite informado de **R$ 250,00** (saldo remanescente de **R$ 50,00**).