Análise do caso **`caso-completo-01`** (`completo`, moeda BRL). Todas as quatro etapas puderam ser concluídas com os dados fornecidos.

> **Nota de governança**: esta análise não inicia nem representa uma compra; qualquer recomendação de reposição depende de aprovação humana.

---

### 1. Validar os dados

Todos os campos necessários foram informados para ambos os itens, em unidades compatíveis (`peça` para quantidades e estoque; `dias` para histórico e prazos; `BRL` para valores financeiros), sem campos ausentes, inconsistentes ou conflitantes:

* **P-101 (dados fornecidos)**: unidade `peça`; consumo histórico `60 peças em 30 dias`; estoque atual `8`; pedidos em aberto `2`; pedidos pendentes `1`; prazo de reposição `5 dias`; estoque de segurança `3`; estoque-alvo `25`; lote mínimo `6`; múltiplo de embalagem `4`; preço unitário `R$ 12,50`; restrição adicional `Nenhuma informada`.
* **P-102 (dados fornecidos)**: unidade `peça`; consumo histórico `24 peças em 30 dias`; estoque atual `12`; pedidos em aberto `0` (valor informado); pedidos pendentes `0` (valor informado); prazo de reposição `7 dias`; estoque de segurança `2`; estoque-alvo `20`; lote mínimo `4`; múltiplo de embalagem `2`; preço unitário `R$ 8,00`; restrição adicional `Nenhuma informada`.
* **Orçamento do caso (dado fornecido)**: limite total de `R$ 250,00`.

---

### 2. Estimar a necessidade

Cálculos realizados a partir dos dados fornecidos:

| Item | Consumo médio diário (`histórico / dias`) | Posição de estoque (`atual + aberto - pendente`) | Ponto de reposição (`consumo × prazo + segurança`) | Cobertura (`posição / consumo`) | Sinal de reposição (`posição <= ponto`) |
|---|---:|---:|---:|---:|---|
| **P-101** | `60 / 30 = 2,0` peças/dia | `8 + 2 - 1 = 9` peças | `2,0 × 5 + 3 = 13` peças | `9 / 2,0 = 4,5` dias | **Sim** (`9 <= 13`) |
| **P-102** | `24 / 30 = 0,8` peças/dia | `12 + 0 - 0 = 12` peças | `0,8 × 7 + 2 = 7,6` peças | `12 / 0,8 = 15,0` dias | **Não** (`12 > 7,6`) |

---

### 3. Aplicar restrições

* **P-101** (com sinal de reposição):
  * **Necessidade bruta (calculada)**: `max(0, 25 - 9) = 16` peças.
  * **Restrições aplicadas**: lote mínimo (`6` peças, dado fornecido) e múltiplo de embalagem (`4` peças, dado fornecido):
    $$\text{quantidade} = \lceil \max(16, 6) / 4 \rceil \times 4 = \lceil 16 / 4 \rceil \times 4 = 16\text{ peças}$$
  * **Custo estimado (calculado)**: `16 × R$ 12,50 = R$ 200,00`.
* **P-102** (sem sinal de reposição):
  * Não há necessidade de reposição (`posição` acima do ponto de reposição); quantidade sugerida: `0` peças (`R$ 0,00`).
* **Verificação orçamentária**:
  * **Custo total sugerido (calculado)**: `R$ 200,00`.
  * **Limite do orçamento (dado fornecido)**: `R$ 250,00`.
  * **Resultado**: dentro do orçamento disponível (`R$ 200,00 <= R$ 250,00`, saldo restante de `R$ 50,00`), sem conflitos.

---

### 4. Priorizar

Ordenação dos candidatos à reposição (itens com sinal positivo) pela menor razão entre cobertura e prazo de reposição (`dias_de_cobertura / lead_time_days`):

1. **P-101** — **Prioridade 1 (único candidato sinalizado)**:
   * Razão cobertura / prazo (calculada): `4,5 / 5 = 0,90`.
   * Quantidade sugerida (sujeita à aprovação humana): **16 peças** (`R$ 200,00`).
* **P-102** — **Não priorizado / sem reposição necessária no momento**:
  * Não apresentou sinal de reposição (`posição = 12 > ponto de reposição = 7,6`; razão cobertura / prazo `15,0 / 7 ≈ 2,14`).
* **Empates**: não há empates.