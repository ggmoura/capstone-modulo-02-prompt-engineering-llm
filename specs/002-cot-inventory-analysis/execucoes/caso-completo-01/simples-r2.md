### Análise de Reposição — `caso-completo-01`

Apenas a peça **P-101** deve ser priorizada para reposição, com quantidade sugerida de **16 peças** (custo estimado de **R$ 200,00**), dentro do orçamento total informado de **R$ 250,00**. A peça **P-102** não atingiu o ponto de reposição.

> **Observação:** Esta análise é apenas uma recomendação baseada nos dados sintéticos fornecidos; nenhuma compra foi iniciada e qualquer decisão depende de aprovação humana.

---

### Tabela Resumo por Peça

| Peça | Posição (calc.) | Ponto de Reposição (calc.) | Estado / Prioridade | Qtd. Sugerida (calc.) | Efeito de Lote / Embalagem | Preço e Orçamento | Lacunas / Conflitos |
|---|---:|---:|---|---:|---|---|---|
| **P-101** | 9 peças | 13 peças | **Sinalizado — Prioridade 1** (razão cobertura/prazo = 0,90) | 16 peças | Lote mín. 6 e emb. 4 não alteram a necessidade bruta (16 já atende `>= 6` e é múltiplo de 4) | R$ 12,50/un.; subtotal R$ 200,00 (dentro do orçamento de R$ 250,00) | Nenhum |
| **P-102** | 12 peças | 7,6 peças | **Não sinalizado** (posição > ponto de reposição; razão = 2,14) | Nenhuma (0) | Lote mín. 4 e emb. 2 não aplicados (sem sinal) | R$ 8,00/un.; subtotal R$ 0,00 | Nenhum |

---

### Distinção entre Dados Fornecidos e Cálculos

#### **P-101**
* **Dados fornecidos:** estoque atual = `8`; pedidos em aberto = `2`; pedidos pendentes = `1`; consumo histórico = `60` peças em `30` dias; prazo de reposição = `5` dias; estoque de segurança = `3`; estoque-alvo = `25`; lote mínimo = `6`; múltiplo de embalagem = `4`; preço unitário = `R$ 12,50`.
* **Cálculos:**
  * `posição` = `8 + 2 - 1 = 9` peças.
  * `consumo_médio_diário` = `60 / 30 = 2` peças/dia.
  * `ponto_de_reposição` = `2 × 5 + 3 = 13` peças.
  * **Sinal:** `9 <= 13` (verdadeiro — item sinalizado).
  * `necessidade_bruta` = `max(0, 25 - 9) = 16` peças.
  * `quantidade` (lote mínimo 6 e embalagem 4) = `ceil(max(16, 6) / 4) × 4 = 16` peças.
  * `dias_de_cobertura` = `9 / 2 = 4,5` dias; razão cobertura/prazo = `4,5 / 5 = 0,90`.
  * **Custo estimado:** `16 × R$ 12,50 = R$ 200,00`.

#### **P-102**
* **Dados fornecidos:** estoque atual = `12`; pedidos em aberto = `0`; pedidos pendentes = `0`; consumo histórico = `24` peças em `30` dias; prazo de reposição = `7` dias; estoque de segurança = `2`; estoque-alvo = `20`; lote mínimo = `4`; múltiplo de embalagem = `2`; preço unitário = `R$ 8,00`.
* **Cálculos:**
  * `posição` = `12 + 0 - 0 = 12` peças.
  * `consumo_médio_diário` = `24 / 30 = 0,8` peças/dia.
  * `ponto_de_reposição` = `0,8 × 7 + 2 = 7,6` peças.
  * **Sinal:** `12 <= 7,6` (falso — não sinalizado; sem necessidade de compra).
  * `dias_de_cobertura` = `12 / 0,8 = 15` dias; razão cobertura/prazo = `15 / 7 ≈ 2,14`.

---

### Orçamento e Critério de Priorização

* **Comparação com o orçamento:** O custo total das quantidades sugeridas é de **R$ 200,00** (apenas P-101), valor inferior ao limite informado de **R$ 250,00** (saldo disponível de R$ 50,00). Não há conflito orçamentário.
* **Critério de prioridade:** Priorizam-se os itens sinalizados (`posição <= ponto_de_reposição`, sem arredondar) com a menor razão entre `dias_de_cobertura` e `lead_time_days`. Apenas **P-101** foi sinalizada (razão `0,90`, indicando cobertura inferior ao prazo de reposição).