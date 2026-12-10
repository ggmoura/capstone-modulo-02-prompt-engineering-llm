Não é possível determinar quantidades sugeridas de reposição nem definir uma ordem de priorização completa para os itens do caso `caso-lacunas-01`, pois todos os três itens apresentam lacunas ou conflitos críticos em entradas obrigatórias. Nenhuma compra deve ser iniciada; qualquer ação depende de saneamento dos dados e aprovação humana.

### Tabela resumo por peça

| Peça | Lacunas / conflitos relevantes | Posição de estoque | Ponto de reposição | Cobertura / prazo | Estado / prioridade | Quantidade sugerida | Lote, embalagem, preço e orçamento |
|---|---|---|---|---|---|---|---|
| **P-201** | Consumo histórico em unidade incompatível (`30 kg` vs. `peça`) e `pedidos em aberto` não informado | Não calculável | Não calculável | Não calculável | Bloqueado / indeterminado (requer saneamento de dados) | Não determinável | Lote mín.: 4 peças; emb.: 2 peças; preço: R$ 9,00 (não aplicáveis sem quantidade). Orçamento: não informado. |
| **P-202** | Duração do histórico (`history_days`) não informada para o consumo de `20 peças` | 5 peças | Não calculável | Não calculável | Bloqueado / indeterminado (requer duração do histórico) | Não determinável | Lote mín.: 2 peças; emb.: 2 peças; preço: R$ 7,00 (não aplicáveis sem quantidade). Orçamento: não informado. |
| **P-203** | `Estoque de segurança` e `estoque-alvo` não informados | 3 peças | Não calculável | 3 dias / 6 dias (razão `0,5`) | Indeterminado para cálculo completo; **atenção prioritária na revisão humana** (cobertura < prazo) | Não determinável | Lote mín.: 2 peças; emb.: 2 peças; preço: R$ 11,00 (não aplicáveis sem quantidade). Orçamento: não informado. |

---

### Cálculos essenciais e dependências afetadas por lacuna/conflito

1. **P-201**
   - **Pedidos em aberto ausente (`on_order_qty` não informado):** impede o cálculo da `posição` (`4 + on_order_qty - 0`), bloqueando a verificação do sinal de reposição, o cálculo da `necessidade_bruta` (`15 - posição`), a aplicação de lote mínimo (`4 peças`) e múltiplo de embalagem (`2 peças`), a `quantidade sugerida` e o custo.
   - **Unidade incompatível (`30 kg` em 30 dias para item em `peça`):** impede o cálculo do `consumo_médio_diário`, bloqueando o cálculo do `ponto_de_reposição`, a verificação do sinal e o cálculo de `dias_de_cobertura` e da razão cobertura/prazo.
   - **Orçamento:** limite não informado.

2. **P-202**
   - **Posição de estoque:** `5 + 0 - 0 = 5 peças`.
   - **Período de histórico ausente (`history_days` não informado):** impede o cálculo do `consumo_médio_diário` (`20 peças / history_days`), bloqueando o `ponto_de_reposição`, a confirmação do sinal de reposição (`posição <= ponto_de_reposição`), o cálculo de `dias_de_cobertura` e da razão cobertura/prazo, além da definição da `quantidade sugerida` (mesmo havendo `estoque-alvo = 12 peças`, não é possível confirmar o sinal sem o ponto de reposição).
   - **Orçamento:** limite não informado.

3. **P-203**
   - **Posição de estoque:** `3 + 0 - 0 = 3 peças`.
   - **Consumo médio diário:** `30 peças / 30 dias = 1 peça/dia`.
   - **Cobertura vs. prazo:** `dias_de_cobertura = 3 / 1 = 3 dias`; razão cobertura/prazo = `3 / 6 = 0,5`. Mesmo sem o estoque de segurança, a posição atual (`3 peças`) é inferior à demanda durante o prazo (`1 peça/dia × 6 dias = 6 peças`).
   - **Estoque de segurança ausente:** impede o cálculo do `ponto_de_reposição` (`6 + safety_stock_qty`) e a avaliação formal da regra completa do sinal.
   - **Estoque-alvo ausente:** impede o cálculo da `necessidade_bruta` (`max(0, target_stock_qty - 3)`), a aplicação de lote mínimo (`2 peças`) e embalagem (`2 peças`), a definição da `quantidade sugerida` e o cálculo do custo unitário/total (`R$ 11,00/peça`).
   - **Orçamento:** limite não informado.

### Orçamento e próximos passos
Como nenhuma quantidade sugerida pôde ser determinada e o limite de orçamento não foi informado para nenhum dos itens, não há comparação orçamentária a realizar. Para avançar (mediante aprovação humana), é necessário informar: `on_order_qty` e consumo em `peças` para **P-201**; `history_days` para **P-202**; e `safety_stock_qty` e `target_stock_qty` para **P-203** (além do limite de orçamento, se aplicável).