### Análise de Reposição — `caso-orcamento-01`

#### Tabela Resumo por Peça

| Item | Lacunas / Conflitos relevantes | Posição de estoque | Ponto de reposição | Cobertura / Prazo | Estado / Prioridade | Quantidade sugerida | Efeito de lote, embalagem, preço e orçamento |
|---|---|---:|---:|---|---|---:|---|
| **P-301** | Conflito de orçamento: custo individual (`R$ 600,00`) já excede o orçamento total do caso (`R$ 450,00`). | 2 peças | 10 peças | 2,00 dias / 7 dias (razão `0,29`) | Sinalizado — **Prioridade 1** | 30 peças | Lote mín. (10) superado pela necessidade (28); embalagem de 6 arredondou 28 → **30 peças** (`+2`). Custo: **R$ 600,00** (excede o limite de R$ 450,00). |
| **P-302** | Conflito de orçamento no conjunto: cabe isoladamente (`R$ 240,00`), mas soma conjunta (`R$ 840,00`) excede o limite (`R$ 450,00`). | 3 peças | 6 peças | 2,25 dias / 3 dias (razão `0,75`) | Sinalizado — **Prioridade 2** | 12 peças | Lote mín. (6) superado pela necessidade (12); múltiplo de 6 exato (sem acréscimo). Custo: **R$ 240,00**. |

---

#### Cálculos Essenciais e Premissas

- **Consistência de dados**: Ambos os itens têm unidade (`peça`), período histórico (`30 dias`), pedidos em aberto (`0`) e pedidos pendentes (`0`) explicitamente informados e compatíveis.

- **P-301**:
  - `posição = 2 + 0 - 0 = 2 peças`
  - `consumo_médio_diário = 30 / 30 = 1,0 peça/dia`
  - `ponto_de_reposição = 1,0 × 7 + 3 = 10 peças`
  - Sinal: `2 <= 10` (positivo).
  - `necessidade_bruta = max(0, 30 - 2) = 28 peças`
  - Restrições (lote mínimo `10`, embalagem `6`): `ceil(max(28, 10) / 6) × 6 = ceil(4,67) × 6 = 5 × 6 = 30 peças`
  - `dias_de_cobertura = 2 / 1,0 = 2,0 dias`; razão cobertura/prazo = `2,0 / 7 ≈ 0,286`
  - Custo: `30 × R$ 20,00 = R$ 600,00`

- **P-302**:
  - `posição = 3 + 0 - 0 = 3 peças`
  - `consumo_médio_diário = 40 / 30 = 4/3 ≈ 1,333 peças/dia`
  - `ponto_de_reposição = (4/3) × 3 + 2 = 4 + 2 = 6 peças`
  - Sinal: `3 <= 6` (positivo).
  - `necessidade_bruta = max(0, 15 - 3) = 12 peças`
  - Restrições (lote mínimo `6`, embalagem `6`): `ceil(max(12, 6) / 6) × 6 = ceil(2) × 6 = 2 × 6 = 12 peças`
  - `dias_de_cobertura = 3 / (4/3) = 2,25 dias`; razão cobertura/prazo = `2,25 / 3 = 0,75`
  - Custo: `12 × R$ 20,00 = R$ 240,00`

---

#### Comparação com o Orçamento e Conflito

- **Custo total das quantidades sugeridas**: `R$ 600,00 (P-301) + R$ 240,00 (P-302) = R$ 840,00`.
- **Limite de orçamento do caso**: `R$ 450,00`.
- **Conflito**: O custo conjunto (`R$ 840,00`) **excede o orçamento em `R$ 390,00`**. Além disso, mesmo considerando apenas o item de maior prioridade (**P-301**, razão `0,286` contra `0,75` de P-302), seu custo de `R$ 600,00` já ultrapassa o orçamento total de `R$ 450,00` em `R$ 150,00`. Embora **P-302** (`R$ 240,00`) caiba individualmente no limite, não há regra de alocação ou priorização financeira informada para redistribuir o orçamento ou reduzir quantidades abaixo do estoque-alvo.

Qualquer decisão sobre ajuste de orçamento, redução de metas ou compra parcial depende exclusivamente de aprovação humana.