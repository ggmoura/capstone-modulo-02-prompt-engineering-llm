Com base exclusivamente nos dados fornecidos no caso `caso-lacunas-01` e nas regras do prompt, **não é possível determinar quantidades sugeridas de compra nem confirmar prioridade formal de reposição para nenhum dos três itens**, devido a lacunas e conflitos críticos nos dados de entrada.

Qualquer decisão ou recomendação de reposição depende de validação e aprovação humana após o preenchimento ou correção dos dados ausentes/conflitantes.

---

### Tabela Resumo por Peça

| Peça | Lacunas / Conflitos Relevantes (Dados) | Posição de Estoque (Calculada) | Ponto de Reposição (Calculado) | Estado / Prioridade | Quantidade Sugerida | Efeito de Lote, Embalagem, Preço e Orçamento |
|---|---|---|---|---|---|---|
| **P-201** | **Conflito de unidade** no consumo (`30 kg` vs. item em `peça`) e **pedidos em aberto não informados**. Orçamento não informado. | **Não calculável** (falta `on_order_qty`) | **Não calculável** (unidade incompatível no consumo histórico) | **Bloqueado / Indeterminado** (sem posição e sem ponto de reposição) | **Não determinável** | Lote mínimo (`4 peças`), embalagem (`2 peças`) e preço (`R$ 9,00/peça`) informados, mas sem efeito aplicável por ausência de quantidade. Orçamento não informado. |
| **P-202** | **Duração do histórico não informada** (`20 peças` sem período). Orçamento não informado. | **5 peças** (`5 + 0 - 0`) | **Não calculável** (falta `history_days`) | **Bloqueado / Indeterminado** (sem ponto de reposição para verificar sinal) | **Não determinável** | Lote mínimo (`2 peças`), embalagem (`2 peças`) e preço (`R$ 7,00/peça`) informados, mas sem efeito aplicável por ausência de quantidade. Orçamento não informado. |
| **P-203** | **Estoque de segurança não informado** e **estoque-alvo não informado**. Orçamento não informado. | **3 peças** (`3 + 0 - 0`) | **Não calculável** (falta `safety_stock_qty`) | **Indeterminado** (sem ponto de reposição para confirmar sinal formal) | **Não determinável** | Lote mínimo (`2 peças`), embalagem (`2 peças`) e preço (`R$ 11,00/peça`) informados, mas sem efeito aplicável por ausência de estoque-alvo e sinal. Orçamento não informado. |

---

### Distinção entre Dados Fornecidos, Cálculos e Dependências Afetadas

1. **P-201**
   - **Dados fornecidos:** Unidade `peça`; estoque atual = `4 peças`; pedidos em aberto = `Não informado`; pedidos pendentes = `0 peças`; consumo histórico = `30 kg em 30 dias`; prazo = `5 dias`; estoque de segurança = `2 peças`; estoque-alvo = `15 peças`; lote mínimo = `4 peças`; embalagem = `2 peças`; preço unitário = `R$ 9,00`; orçamento = `Não informado`.
   - **Dependências afetadas e cálculos:**
     - A ausência de `Pedidos em aberto` impede o cálculo da `posição` (valores ausentes não podem ser tratados como zero).
     - O conflito de unidade (`kg` vs. `peça`) impede o cálculo de `consumo_médio_diário`, bloqueando em cadeia o `ponto_de_reposição`, os `dias_de_cobertura`, a verificação do sinal de reposição, a `necessidade_bruta` e a `quantidade` sugerida.

2. **P-202**
   - **Dados fornecidos:** Unidade `peça`; estoque atual = `5 peças`; pedidos em aberto = `0 peças`; pedidos pendentes = `0 peças`; consumo histórico = `20 peças` (sem duração informada); prazo = `4 dias`; estoque de segurança = `2 peças`; estoque-alvo = `12 peças`; lote mínimo = `2 peças`; embalagem = `2 peças`; preço unitário = `R$ 7,00`; orçamento = `Não informado`.
   - **Cálculos possíveis:**
     - `posição = 5 + 0 - 0 = 5 peças`.
   - **Dependências afetadas:**
     - A ausência da duração do período histórico impede o cálculo de `consumo_médio_diário`, bloqueando o `ponto_de_reposição`, os `dias_de_cobertura`, a verificação de sinal (`posição <= ponto_de_reposição`), a `necessidade_bruta` e a `quantidade` sugerida.

3. **P-203**
   - **Dados fornecidos:** Unidade `peça`; estoque atual = `3 peças`; pedidos em aberto = `0 peças`; pedidos pendentes = `0 peças`; consumo histórico = `30 peças em 30 dias`; prazo = `6 dias`; estoque de segurança = `Não informado`; estoque-alvo = `Não informado`; lote mínimo = `2 peças`; embalagem = `2 peças`; preço unitário = `R$ 11,00`; orçamento = `Não informado`.
   - **Cálculos possíveis:**
     - `posição = 3 + 0 - 0 = 3 peças`.
     - `consumo_médio_diário = 30 / 30 = 1 peça/dia` (unidades e período compatíveis).
     - `dias_de_cobertura = 3 / 1 = 3 dias` (razão cobertura/prazo = `3 / 6 = 0,5`).
   - **Dependências afetadas:**
     - A ausência de `Estoque de segurança` impede o cálculo do `ponto_de_reposição` e, consequentemente, a confirmação formal do sinal de reposição.
     - A ausência de `Estoque-alvo` (somada à falta do sinal) impede o cálculo da `necessidade_bruta` e da `quantidade` sugerida.

---

### Critério de Prioridade e Avaliação Orçamentária

- **Critério de prioridade:** Pela regra, devem ser priorizados os itens **sinalizados** (`posição <= ponto_de_reposição`) que apresentem a **menor razão entre `dias_de_cobertura` e `lead_time_days`**. Neste caso, o critério não pode ser aplicado para ordenar ou confirmar prioridades porque nenhum item possui `ponto_de_reposição` calculável para confirmar o sinal. (Observa-se apenas que **P-203** é o único item com cobertura calculável: `3 dias` de cobertura frente a `6 dias` de prazo de reposição, razão `0,5`, mas ainda sem ponto de reposição ou estoque-alvo definidos).
- **Orçamento:** O limite de orçamento não foi informado para nenhum dos itens e não há quantidades sugeridas calculáveis, portanto não é possível realizar comparação de custo total contra orçamento.

*(Nota: nenhuma compra foi iniciada ou representada; qualquer ação futura requer o saneamento dos dados ausentes/conflitantes e aprovação humana.)*