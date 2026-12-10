### Análise de Reposição — `caso-completo-01`

Apenas a peça **P-101** deve ser priorizada para reposição no momento, com sugestão de **16 peças** (custo estimado de **R$ 200,00**), ficando dentro do limite de orçamento do caso (**R$ 250,00**). A peça **P-102** não atingiu o ponto de reposição.

> **Aviso:** Esta análise é apenas uma recomendação técnica baseada nos dados fornecidos e não inicia nem representa uma compra; qualquer decisão depende de aprovação humana.

---

### Tabela Resumo por Peça

| Peça | Lacunas / Conflitos | Posição (calc.) | Ponto de Reposição (calc.) | Estado / Prioridade | Qtd. Sugerida (calc.) | Efeito de Lote, Embalagem, Preço e Orçamento |
|---|---|---:|---:|---|---|---|
| **P-101** | Nenhuma lacuna ou conflito | 9 peças | 13 peças | **Sinalizado — Prioridade 1** (razão cobertura/prazo = 0,90) | 16 peças | Necessidade bruta (16) já atende ao lote mínimo (6) e é múltipla da embalagem (4); sem ajuste adicional. Custo: R$ 200,00 (dentro do orçamento de R$ 250,00). |
| **P-102** | Nenhuma lacuna ou conflito | 12 peças | 7,6 peças | **Não sinalizado** (sem necessidade de compra) | 0 peças | Não aplicável (sem sinal de reposição). Preço unitário informado: R$ 8,00; custo sugerido: R$ 0,00. |

---

### Distinção entre Dados Fornecidos e Cálculos

#### 1. P-101
* **Dados fornecidos:** unidade `peça`; consumo histórico `60 peças` em `30 dias`; estoque atual `8`; pedidos em aberto `2`; pedidos pendentes `1`; prazo de reposição `5 dias`; estoque de segurança `3`; estoque-alvo `25`; lote mínimo `6`; múltiplo de embalagem `4`; preço unitário `R$ 12,50`; nenhuma restrição adicional.
* **Cálculos:**
  * `posição` = $8 + 2 - 1 = 9$ peças
  * `consumo_médio_diário` = $60 / 30 = 2$ peças/dia (unidades e período compatíveis)
  * `ponto_de_reposição` = $(2 \times 5) + 3 = 13$ peças
  * Sinal de reposição: $9 \le 13$ → **Sim (sinalizado)**
  * `necessidade_bruta` = $\max(0, 25 - 9) = 16$ peças
  * `quantidade` = $\lceil \max(16, 6) / 4 \rceil \times 4 = 4 \times 4 = 16$ peças
  * `dias_de_cobertura` = $9 / 2 = 4,5$ dias
  * Razão cobertura / prazo = $4,5 / 5 = 0,90$
  * Custo estimado = $16 \times \text{R\$ } 12,50 = \text{R\$ } 200,00$

#### 2. P-102
* **Dados fornecidos:** unidade `peça`; consumo histórico `24 peças` em `30 dias`; estoque atual `12`; pedidos em aberto `0` (valor informado); pedidos pendentes `0` (valor informado); prazo de reposição `7 dias`; estoque de segurança `2`; estoque-alvo `20`; lote mínimo `4`; múltiplo de embalagem `2`; preço unitário `R$ 8,00`; nenhuma restrição adicional.
* **Cálculos:**
  * `posição` = $12 + 0 - 0 = 12$ peças
  * `consumo_médio_diário` = $24 / 30 = 0,8$ peças/dia (unidades e período compatíveis)
  * `ponto_de_reposição` = $(0,8 \times 7) + 2 = 7,6$ peças
  * Sinal de reposição: $12 \le 7,6$ → **Não (não sinalizado)**
  * `dias_de_cobertura` = $12 / 0,8 = 15$ dias
  * Razão cobertura / prazo = $15 / 7 \approx 2,14$

---

### Critério de Prioridade e Verificação de Orçamento / Restrições

* **Critério de prioridade:** Entre os itens sinalizados ($\text{posição} \le \text{ponto\_de\_reposição}$ sem arredondamento), prioriza-se aquele com menor razão entre `dias_de_cobertura` e `lead_time_days`. Apenas **P-101** está sinalizada (razão $0,90$), ocupando a prioridade 1.
* **Orçamento:** O custo total das quantidades sugeridas é de **R$ 200,00** (P-101: R$ 200,00; P-102: R$ 0,00), inferior ao limite de **R$ 250,00** do caso (saldo restante de R$ 50,00).
* **Alertas de integridade:** Não foram identificadas unidades incompatíveis, períodos ausentes, restrições não atendidas, orçamento insuficiente ou empates.