Abaixo está a análise do caso **`caso-orcamento-01`** organizada nas quatro etapas solicitadas, distinguindo os **dados fornecidos** dos **cálculos realizados**. Todas as quatro etapas puderam ser concluídas com os dados informados, com o registro explícito do conflito orçamentário na Etapa 3.

---

### 1. Validar os dados

**Status da etapa:** Concluída.

* **P-301**
  * **Dados fornecidos:** Unidade em `peça`; consumo histórico de `30 peças em 30 dias`; estoque atual de `2` peças; pedidos em aberto `0` (valor informado); pedidos pendentes `0` (valor informado); prazo de reposição `7 dias`; estoque de segurança `3`; estoque-alvo `30`; lote mínimo `10`; múltiplo de embalagem `6`; preço unitário `R$ 20,00`; restrição adicional: nenhuma informada.
  * **Validação:** Unidade (`peça`) e período de histórico (`30 dias`, positivo) compatíveis. Não há campos ausentes, inconsistentes ou conflitantes.
* **P-302**
  * **Dados fornecidos:** Unidade em `peça`; consumo histórico de `40 peças em 30 dias`; estoque atual de `3` peças; pedidos em aberto `0` (valor informado); pedidos pendentes `0` (valor informado); prazo de reposição `3 dias`; estoque de segurança `2`; estoque-alvo `15`; lote mínimo `6`; múltiplo de embalagem `6`; preço unitário `R$ 20,00`; restrição adicional: nenhuma informada.
  * **Validação:** Unidade (`peça`) e período de histórico (`30 dias`, positivo) compatíveis. Não há campos ausentes, inconsistentes ou conflitantes.
* **Orçamento do caso**
  * **Dados fornecidos:** Limite de orçamento de `R$ 450,00` (BRL), aplicável ao custo conjunto dos itens sugeridos.

---

### 2. Estimar a necessidade

**Status da etapa:** Concluída.

Aplicando as regras:
* $\text{posição} = \text{estoque atual} + \text{pedidos em aberto} - \text{pedidos pendentes}$
* $\text{consumo\_médio\_diário} = \text{consumo histórico} / \text{dias de histórico}$
* $\text{ponto\_de\_reposição} = (\text{consumo\_médio\_diário} \times \text{prazo de reposição}) + \text{estoque de segurança}$
* $\text{sinal de reposição}$: ocorre quando $\text{posição} \le \text{ponto\_de\_reposição}$ (sem arredondar)
* $\text{dias\_de\_cobertura} = \text{posição} / \text{consumo\_médio\_diário}$

| Item | Posição (cálculo) | Consumo médio diário (cálculo) | Ponto de reposição (cálculo) | Cobertura em dias (cálculo) | Sinal de reposição |
|---|---:|---:|---:|---:|---|
| **P-301** | $2 + 0 - 0 = \mathbf{2\text{ peças}}$ | $30 / 30 = \mathbf{1{,}00\text{ peça/dia}}$ | $(1{,}00 \times 7) + 3 = \mathbf{10\text{ peças}}$ | $2 / 1{,}00 = \mathbf{2{,}00\text{ dias}}$ | **Sim** ($2 \le 10$) |
| **P-302** | $3 + 0 - 0 = \mathbf{3\text{ peças}}$ | $40 / 30 = 4/3 \approx \mathbf{1{,}3333\text{ peças/dia}}$ | $(4/3 \times 3) + 2 = \mathbf{6\text{ peças}}$ | $3 / (4/3) = \mathbf{2{,}25\text{ dias}}$ | **Sim** ($3 \le 6$) |

---

### 3. Aplicar restrições

**Status da etapa:** Concluída quanto ao cálculo das quantidades e custos, com **conflito explícito de orçamento**.

Aplicando as regras para necessidade até o estoque-alvo, lote mínimo (`minimum_order_qty`) e múltiplo de embalagem ($p$):
* $\text{necessidade\_bruta} = \max(0,\ \text{estoque-alvo} - \text{posição})$
* $\text{quantidade} = \lceil \max(\text{necessidade\_bruta},\ \text{lote mínimo}) / p \rceil \times p$

* **P-301:**
  * Necessidade bruta (cálculo): $\max(0,\ 30 - 2) = \mathbf{28\text{ peças}}$.
  * Aplicação de lote mínimo ($10$) e múltiplo de embalagem ($p = 6$): $\max(28,\ 10) = 28$; $\lceil 28 / 6 \rceil \times 6 = 5 \times 6 = \mathbf{30\text{ peças}}$.
  * Custo calculado (preço fornecido $\text{R\$ } 20{,}00$): $30 \times \text{R\$ } 20{,}00 = \mathbf{\text{R\$ } 600{,}00}$.

* **P-302:**
  * Necessidade bruta (cálculo): $\max(0,\ 15 - 3) = \mathbf{12\text{ peças}}$.
  * Aplicação de lote mínimo ($6$) e múltiplo de embalagem ($p = 6$): $\max(12,\ 6) = 12$; $\lceil 12 / 6 \rceil \times 6 = 2 \times 6 = \mathbf{12\text{ peças}}$.
  * Custo calculado (preço fornecido $\text{R\$ } 20{,}00$): $12 \times \text{R\$ } 20{,}00 = \mathbf{\text{R\$ } 240{,}00}$.

* **Comparação com o orçamento do caso (`R$ 450,00`):**
  * **Custo conjunto calculado:** $\text{R\$ } 600{,}00 + \text{R\$ } 240{,}00 = \mathbf{\text{R\$ } 840{,}00}$.
  * **Excesso sobre o orçamento:** $\text{R\$ } 840{,}00 - \text{R\$ } 450{,}00 = \mathbf{\text{R\$ } 390{,}00}$.
  * **Explicação do conflito:** O custo total das quantidades sugeridas ($\text{R\$ } 840{,}00$) excede o orçamento total do caso ($\text{R\$ } 450{,}00$). Individualmente, a quantidade sugerida de **P-301** ($30\text{ peças} = \text{R\$ } 600{,}00$) já ultrapassa sozinha o limite de $\text{R\$ } 450{,}00$, enquanto **P-302** ($12\text{ peças} = \text{R\$ } 240{,}00$) cabe individualmente no orçamento, mas não em conjunto com P-301. Como não há nenhuma regra informada para alocação do orçamento entre os itens ou autorização para reduzir as quantidades abaixo do estoque-alvo, o conflito não pode ser resolvido automaticamente sem inventar uma política.

---

### 4. Priorizar

**Status da etapa:** Concluída.

Ordenando os candidatos sinalizados pela menor razão entre cobertura e prazo do fornecedor ($\text{dias\_de\_cobertura} / \text{prazo de reposição}$):

1. **1º — P-301**
   * Cálculo da razão: $2{,}00\text{ dias} / 7\text{ dias} = 2/7 \approx \mathbf{0{,}2857}$ ($28{,}57\%$ do prazo).
   * Quantidade sugerida pelas regras de estoque e embalagem (antes da restrição orçamentária): **30 peças** ($\text{R\$ } 600{,}00$).
2. **2º — P-302**
   * Cálculo da razão: $2{,}25\text{ dias} / 3\text{ dias} = \mathbf{0{,}7500}$ ($75{,}00\%$ do prazo).
   * Quantidade sugerida pelas regras de estoque e embalagem (antes da restrição orçamentária): **12 peças** ($\text{R\$ } 240{,}00$).

* **Empates:** Não há empates.

---

**Observação final:** Nenhuma compra foi iniciada ou representada. Diante do conflito entre o custo conjunto ($\text{R\$ } 840{,}00$) e o orçamento disponível ($\text{R\$ } 450{,}00$), qualquer decisão de compra, ajuste de quantidade ou alocação de verba depende de **aprovação humana**.