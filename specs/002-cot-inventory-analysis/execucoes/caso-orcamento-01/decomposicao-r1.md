### 1. Validar os dados

Todos os campos necessários para os cálculos estão presentes e consistentes para ambos os itens do caso `caso-orcamento-01` (moeda: **BRL**; orçamento do caso: **R$ 450,00**):

* **P-301**
  * **Dados fornecidos**: unidade em `peça`; consumo histórico de `30 peças` em `30 dias`; estoque atual de `2`; pedidos em aberto = `0` (informado explicitamente); pedidos pendentes = `0` (informado explicitamente); prazo de reposição = `7 dias`; estoque de segurança = `3`; estoque-alvo = `30`; lote mínimo = `10`; múltiplo de embalagem = `6`; preço unitário = `R$ 20,00`; restrição adicional = nenhuma informada.
  * **Consistência**: unidades (`peça`) e período (`30 dias`) são compatíveis. Não há campos ausentes, inconsistentes ou conflitantes nos dados de entrada.

* **P-302**
  * **Dados fornecidos**: unidade em `peça`; consumo histórico de `40 peças` em `30 dias`; estoque atual de `3`; pedidos em aberto = `0` (informado explicitamente); pedidos pendentes = `0` (informado explicitamente); prazo de reposição = `3 dias`; estoque de segurança = `2`; estoque-alvo = `15`; lote mínimo = `6`; múltiplo de embalagem = `6`; preço unitário = `R$ 20,00`; restrição adicional = nenhuma informada.
  * **Consistência**: unidades (`peça`) e período (`30 dias`) são compatíveis. Não há campos ausentes, inconsistentes ou conflitantes nos dados de entrada.

---

### 2. Estimar a necessidade

*(Distinção: valores de entrada são os informados nas tabelas acima; os resultados abaixo são **cálculos**.)*

* **P-301**
  * **Posição de estoque**: `2 + 0 - 0 = 2` peças
  * **Consumo médio diário**: `30 / 30 = 1` peça/dia
  * **Ponto de reposição**: `1 × 7 + 3 = 10` peças
  * **Dias de cobertura**: `2 / 1 = 2` dias
  * **Sinal de reposição**: **Sim**, pois `posição (2) <= ponto de reposição (10)`.

* **P-302**
  * **Posição de estoque**: `3 + 0 - 0 = 3` peças
  * **Consumo médio diário**: `40 / 30 = 4/3` (≈ `1,3333`) peças/dia
  * **Ponto de reposição**: `(40 / 30) × 3 + 2 = 4 + 2 = 6` peças
  * **Dias de cobertura**: `3 / (40 / 30) = 90 / 40 = 2,25` dias
  * **Sinal de reposição**: **Sim**, pois `posição (3) <= ponto de reposição (6)`.

---

### 3. Aplicar restrições

* **P-301**
  * **Necessidade bruta até o estoque-alvo (30)**: `max(0, 30 - 2) = 28` peças
  * **Aplicação de lote mínimo (10) e múltiplo de embalagem (6)**:
    * `ceil(max(28, 10) / 6) × 6 = ceil(28 / 6) × 6 = 5 × 6 = 30` peças
  * **Custo sugerido do item**: `30 × R$ 20,00 = R$ 600,00`

* **P-302**
  * **Necessidade bruta até o estoque-alvo (15)**: `max(0, 15 - 3) = 12` peças
  * **Aplicação de lote mínimo (6) e múltiplo de embalagem (6)**:
    * `ceil(max(12, 6) / 6) × 6 = ceil(12 / 6) × 6 = 2 × 6 = 12` peças
  * **Custo sugerido do item**: `12 × R$ 20,00 = R$ 240,00`

* **Verificação de orçamento e explicação do conflito**:
  * **Custo total conjunto calculado**: `R$ 600,00 + R$ 240,00 = R$ 840,00`.
  * **Limite de orçamento informado**: `R$ 450,00`.
  * **Conflito**: o custo conjunto das quantidades sugeridas (`R$ 840,00`) **excede** o orçamento total disponível (`R$ 450,00`) em `R$ 390,00`. Individualmente, a quantidade sugerida para **P-301** (`R$ 600,00`) já ultrapassa sozinha o teto de `R$ 450,00` (em `R$ 150,00`), enquanto a de **P-302** (`R$ 240,00`) cabe isoladamente no limite, mas não em conjunto com P-301.
  * Como os dados e regras não definem nenhuma política de rateio, redução abaixo do estoque-alvo ou quebra das restrições de fornecedor, não é possível resolver o conflito orçamentário automaticamente sem inventar uma regra de alocação.

---

### 4. Priorizar

Ordenação dos candidatos sinalizados pela menor razão entre **dias de cobertura** e **prazo de reposição** (sem empates):

1. **P-301** — razão cobertura/prazo: `2 / 7 ≈ 0,2857` (quantidade sugerida pelos parâmetros técnicos: `30 peças`, custo `R$ 600,00`).
2. **P-302** — razão cobertura/prazo: `2,25 / 3 = 0,75` (quantidade sugerida pelos parâmetros técnicos: `12 peças`, custo `R$ 240,00`).

**Nota de encaminhamento**: nenhuma compra foi iniciada ou representada. Diante do conflito entre os custos calculados (`R$ 840,00` no total; `R$ 600,00` apenas para o item mais prioritário P-301) e o limite de orçamento (`R$ 450,00`), qualquer decisão de alocação, ajuste de quantidades ou ampliação de verba depende de **aprovação humana**.