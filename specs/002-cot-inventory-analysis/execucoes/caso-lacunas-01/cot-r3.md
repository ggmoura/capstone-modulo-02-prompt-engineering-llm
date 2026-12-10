### Análise de Reposição — `caso-lacunas-01`

Não é possível determinar quantidades sugeridas de compra nem definir uma ordenação completa de prioridade de reposição para nenhum dos três itens com os dados fornecidos, pois todos apresentam lacunas ou conflitos críticos em variáveis obrigatórias.

#### Tabela Resumo por Peça

| Item | Lacunas / Conflitos | Posição de Estoque | Ponto de Reposição | Estado / Prioridade | Quantidade Sugerida | Lote / Embalagem / Preço / Orçamento |
|---|---|---|---|---|---|---|
| **P-201** | Consumo em unidade incompatível (`30 kg` vs. `peça`); `pedidos em aberto` ausente; orçamento ausente | **Não calculável** | **Não calculável** | **Bloqueado** (dados ausentes e conflito de unidade) | **Indeterminada** | Lote mín.: `4 peças`; Embalagem: `2 peças`; Preço: `R$ 9,00`; Orçamento: não informado (sem quantidade para avaliar) |
| **P-202** | Período do histórico (`history_days`) ausente; orçamento ausente | `5 peças` | **Não calculável** | **Bloqueado** (período histórico ausente) | **Indeterminada** | Lote mín.: `2 peças`; Embalagem: `2 peças`; Preço: `R$ 7,00`; Orçamento: não informado (sem quantidade para avaliar) |
| **P-203** | `Estoque de segurança` ausente; `estoque-alvo` ausente; orçamento ausente | `3 peças` | **Não calculável** | **Bloqueado** (parâmetros de estoque ausentes; atenção prioritária na regularização: cobertura de `3 dias` < prazo de `6 dias`) | **Indeterminada** | Lote mín.: `2 peças`; Embalagem: `2 peças`; Preço: `R$ 11,00`; Orçamento: não informado (sem quantidade para avaliar) |

---

#### Cálculos Verificáveis e Dependências Afetadas

1. **P-201**
   - **Lacunas/Conflitos**:
     - *Pedidos em aberto não informado* (não assumido como zero): bloqueia o cálculo da **posição de estoque** (`on_hand_qty + on_order_qty - backorder_qty`), a verificação do **sinal de reposição**, o cálculo da **necessidade bruta**, da **quantidade sugerida** e dos **dias de cobertura**.
     - *Unidade incompatível no consumo histórico* (`30 kg` para item em `peça`): bloqueia o cálculo do **consumo médio diário**, do **ponto de reposição**, da verificação do **sinal de reposição** e da **cobertura / razão cobertura-prazo**.
     - *Limite de orçamento não informado*: impede qualquer comparação entre custo total e orçamento.

2. **P-202**
   - **Cálculos possíveis**:
     - `posição = 5 + 0 - 0 = 5 peças`.
   - **Lacunas e dependências afetadas**:
     - *Duração do histórico (`history_days`) não informada*: bloqueia o cálculo do **consumo médio diário**, do **ponto de reposição**, da verificação do **sinal de reposição** (`posição <= ponto_de_reposição`), dos **dias de cobertura** e da **razão cobertura/prazo**, impedindo confirmar se há necessidade de reposição e definir **quantidade sugerida**.
     - *Limite de orçamento não informado*: impede validação orçamentária.

3. **P-203**
   - **Cálculos possíveis**:
     - `posição = 3 + 0 - 0 = 3 peças`.
     - `consumo_médio_diário = 30 peças / 30 dias = 1 peça/dia`.
     - `demanda durante o prazo = 1 peça/dia × 6 dias = 6 peças`.
     - `dias_de_cobertura = 3 / 1 = 3 dias` (razão cobertura/prazo = `3 / 6 = 0,5`).
   - **Lacunas e dependências afetadas**:
     - *Estoque de segurança não informado*: bloqueia o cálculo do **ponto de reposição** (`demanda no prazo + safety_stock_qty`) e a verificação formal do **sinal de reposição** (observa-se apenas que a posição de `3 peças` já é inferior à demanda no prazo de `6 peças`).
     - *Estoque-alvo não informado*: bloqueia o cálculo da **necessidade bruta** (`max(0, target_stock_qty - posição)`), da **quantidade sugerida**, da aplicação de **lote mínimo / múltiplo de embalagem** e do **custo total**.
     - *Limite de orçamento não informado*: impede validação orçamentária.

---

#### Observações sobre Orçamento, Priorização e Próximos Passos

- **Preços e orçamento**: Embora os preços unitários estejam informados (`R$ 9,00`, `R$ 7,00` e `R$ 11,00`), o limite de orçamento não foi informado em nenhum item e nenhuma quantidade sugerida pôde ser determinada; logo, não há custo total calculável nem verificação orçamentária possível.
- **Priorização**: Não é possível ranquear os itens para compra por razão cobertura/prazo devido às lacunas. Recomenda-se **priorizar a obtenção dos dados faltantes de P-203** (cuja cobertura calculada de `3 dias` já é metade do prazo de entrega de `6 dias`), além de informar os `pedidos em aberto` e corrigir a unidade do consumo histórico de **P-201**, e informar o período do histórico de **P-202**.
- **Aprovação humana**: Nenhuma recomendação ou ação de compra está sendo iniciada; qualquer decisão após a complementação dos dados depende de aprovação humana.