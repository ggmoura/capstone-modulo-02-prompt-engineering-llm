Com os dados fornecidos no caso `caso-lacunas-01`, **não é possível determinar quantidade sugerida de compra para nenhuma das três peças (P-201, P-202 e P-203)**, pois todas apresentam lacunas ou conflitos que bloqueiam o cálculo do ponto de reposição, da necessidade bruta ou de ambos. Nenhuma compra deve ser iniciada; qualquer recomendação futura após o saneamento dos dados depende de aprovação humana.

### Tabela resumo por peça

| Peça | Lacunas / Conflitos relevantes | Posição de estoque | Ponto de reposição | Estado / Prioridade | Quantidade sugerida | Lote mínimo / Embalagem / Preço / Orçamento |
|---|---|---|---|---|---|---|
| **P-201** | Consumo em `kg` (incompatível com item em `peça`); `on_order_qty` não informado | Não calculável | Não calculável | Bloqueado por dados ausentes/conflitantes | Não determinável | Lote mín.: 4 peças; Emb.: 2 peças; Preço: R$ 9,00; Orçamento: não informado (restrições não aplicáveis sem necessidade bruta) |
| **P-202** | Duração do histórico (`history_days`) não informada | 5 peças | Não calculável | Bloqueado por período de histórico ausente | Não determinável | Lote mín.: 2 peças; Emb.: 2 peças; Preço: R$ 7,00; Orçamento: não informado (restrições não aplicáveis sem necessidade bruta) |
| **P-203** | `safety_stock_qty` e `target_stock_qty` não informados | 3 peças | Não calculável | Bloqueado para compra; **atenção prioritária na coleta de dados** (cobertura de 3 dias < prazo de 6 dias) | Não determinável | Lote mín.: 2 peças; Emb.: 2 peças; Preço: R$ 11,00; Orçamento: não informado (restrições não aplicáveis sem necessidade bruta) |

---

### Cálculos, premissas essenciais e dependências afetadas

* **Premissas aplicadas**: valores ausentes não foram tratados como zero; restrições de lote mínimo, múltiplo de embalagem e preço unitário não têm efeito calculável sem necessidade bruta; o limite de orçamento não foi informado para nenhum item, inviabilizando comparação de custo total com orçamento.

1. **P-201**
   * **Pedido em aberto (`on_order_qty`) ausente**: impede o cálculo da `posição` (`on_hand_qty + on_order_qty - backorder_qty`), o que também bloqueia a verificação do sinal de reposição (`posição <= ponto_de_reposição`), o cálculo de `dias_de_cobertura` e o cálculo de `necessidade_bruta` (mesmo com `target_stock_qty = 15 peças` informado).
   * **Unidade incompatível no consumo histórico (`30 kg` vs. item em `peça`)**: impede o cálculo de `consumo_médio_diário`, o que bloqueia o cálculo de `ponto_de_reposição` e de `dias_de_cobertura`.

2. **P-202**
   * **Posição calculável**: $\text{posição} = 5 + 0 - 0 = 5\text{ peças}$.
   * **Período de histórico (`history_days`) ausente**: impede o cálculo de `consumo_médio_diário` a partir de `20 peças`. Sem o consumo médio diário, ficam bloqueados o `ponto_de_reposição`, o teste de sinal de reposição (`posição <= ponto_de_reposição`), os `dias_de_cobertura`, a razão cobertura/prazo e, consequentemente, a determinação de `necessidade_bruta` e quantidade sugerida (mesmo com `target_stock_qty = 12 peças` informado).

3. **P-203**
   * **Posição e consumo calculáveis**: $\text{posição} = 3 + 0 - 0 = 3\text{ peças}$; $\text{consumo\_médio\_diário} = 30 / 30 = 1\text{ peça/dia}$.
   * **Cobertura vs. prazo**: $\text{dias\_de\_cobertura} = 3 / 1 = 3\text{ dias}$, para um prazo de reposição de $6\text{ dias}$ ($\text{razão cobertura/prazo} = 3 / 6 = 0{,}5$; demanda durante o prazo $= 1 \times 6 = 6\text{ peças}$).
   * **Estoque de segurança (`safety_stock_qty`) ausente**: impede o cálculo do `ponto_de_reposição` (`6 + safety_stock_qty`).
   * **Estoque-alvo (`target_stock_qty`) ausente**: impede o cálculo de `necessidade_bruta` e da quantidade sugerida de compra.

---

### Síntese de priorização e próximos dados necessários

* Não há empates ou conflitos de orçamento avaliáveis porque nenhum item possui quantidade sugerida calculável e nenhum limite de orçamento foi informado.
* **Priorização para saneamento**: **P-203** merece atenção imediata para obtenção dos parâmetros faltantes (`safety_stock_qty` e `target_stock_qty`), pois é o único item com cobertura verificável abaixo do prazo do fornecedor ($3\text{ dias} < 6\text{ dias}$). **P-201** requer informar `on_order_qty` e o consumo em `peças`; **P-202** requer informar `history_days`. Qualquer decisão de compra após a complementação dos dados depende de aprovação humana.