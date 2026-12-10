A análise abaixo utiliza exclusivamente os dados do caso `caso-lacunas-01` e as regras do prompt `decomposicao` (`v1`). Nenhuma lacuna foi tratada como zero e nenhum valor ausente foi estimado ou inventado.

---

### 1. Validar os dados

**Visão geral do caso (`caso-lacunas-01`)**:
- **Orçamento**: `Limite de orçamento` está **Não informado** em todos os itens (`P-201`, `P-202` e `P-203`).
- **Preços unitários, lotes mínimos e múltiplos de embalagem**: informados para todos os itens (`peça` como unidade do item).
- **Pedidos pendentes (`backorder_qty`)**: informados como `0 peças` nos três itens.

**Lacunas, inconsistências e dependências afetadas por item**:

- **P-201**:
  - *Dados fornecidos válidos*: unidade do item (`peça`), estoque atual (`4 peças`), pedidos pendentes (`0 peças`), prazo de reposição (`5 dias`), estoque de segurança (`2 peças`), estoque-alvo (`15 peças`), lote mínimo (`4 peças`), múltiplo de embalagem (`2 peças`), preço unitário (`R$ 9,00`).
  - *Conflito*: consumo histórico informado como `30 kg em 30 dias`, unidade (`kg`) incompatível com a unidade do item (`peça`). **Dependência afetada**: impede o cálculo de `consumo_médio_diário`, `ponto_de_reposição`, `sinal de reposição` e `dias_de_cobertura`.
  - *Ausência*: `Pedidos em aberto` (`on_order_qty`) **Não informado**. **Dependência afetada**: impede o cálculo de `posição`, `sinal de reposição`, `dias_de_cobertura` e `necessidade_bruta`.
  - *Ausência*: `Limite de orçamento` **Não informado**. **Dependência afetada**: impede a verificação de restrição orçamentária.

- **P-202**:
  - *Dados fornecidos válidos*: unidade do item (`peça`), estoque atual (`5 peças`), pedidos em aberto (`0 peças`), pedidos pendentes (`0 peças`), prazo de reposição (`4 dias`), estoque de segurança (`2 peças`), estoque-alvo (`12 peças`), lote mínimo (`2 peças`), múltiplo de embalagem (`2 peças`), preço unitário (`R$ 7,00`).
  - *Ausência*: duração do histórico (`history_days`) **Não informada** para o consumo histórico de `20 peças`. **Dependência afetada**: impede o cálculo de `consumo_médio_diário`, `ponto_de_reposição`, `sinal de reposição`, `dias_de_cobertura` e a determinação de `necessidade_bruta`.
  - *Ausência*: `Limite de orçamento` **Não informado**. **Dependência afetada**: impede a verificação de restrição orçamentária.

- **P-203**:
  - *Dados fornecidos válidos*: unidade do item (`peça`), consumo histórico (`30 peças em 30 dias`, compatível), estoque atual (`3 peças`), pedidos em aberto (`0 peças`), pedidos pendentes (`0 peças`), prazo de reposição (`6 dias`), lote mínimo (`2 peças`), múltiplo de embalagem (`2 peças`), preço unitário (`R$ 11,00`).
  - *Ausência*: `Estoque de segurança` (`safety_stock_qty`) **Não informado**. **Dependência afetada**: impede o cálculo de `ponto_de_reposição` e a confirmação do `sinal de reposição`.
  - *Ausência*: `Estoque-alvo` (`target_stock_qty`) **Não informado**. **Dependência afetada**: impede o cálculo de `necessidade_bruta` e da quantidade sugerida de reposição.
  - *Ausência*: `Limite de orçamento` **Não informado**. **Dependência afetada**: impede a verificação de restrição orçamentária.

---

### 2. Estimar a necessidade

Esta etapa **não pode ser concluída integralmente** para nenhum dos três itens devido às lacunas e ao conflito identificados na Etapa 1:

- **P-201**:
  - *Consumo médio diário*: **não calculável** (unidade do histórico `kg` incompatível com `peça`).
  - *Posição de estoque*: **não calculável** (`Pedidos em aberto` ausente; não é permitido assumir `0`).
  - *Ponto de reposição, cobertura e sinal de reposição*: **não calculáveis** pelas dependências acima.

- **P-202**:
  - *Consumo médio diário*: **não calculável** (`history_days` ausente para o consumo de `20 peças`).
  - *Posição de estoque (calculada)*: `5 + 0 - 0 = 5 peças` (a partir dos dados fornecidos: estoque atual `5`, pedidos em aberto `0`, pedidos pendentes `0`).
  - *Ponto de reposição, cobertura e sinal de reposição*: **não calculáveis** por ausência do consumo médio diário.

- **P-203**:
  - *Consumo médio diário (calculado)*: `30 peças / 30 dias = 1 peça/dia`.
  - *Posição de estoque (calculada)*: `3 + 0 - 0 = 3 peças` (a partir dos dados fornecidos: estoque atual `3`, pedidos em aberto `0`, pedidos pendentes `0`).
  - *Cobertura (calculada)*: `3 peças / (1 peça/dia) = 3 dias` (consumo positivo).
  - *Ponto de reposição*: **não calculável** (`Estoque de segurança` ausente).
  - *Sinal de reposição*: **não determinável** (depende de `ponto_de_reposição` para avaliar `posição <= ponto_de_reposição`).

---

### 3. Aplicar restrições

Esta etapa **não pode ser concluída** para nenhum dos itens:

- **P-201**: não há `sinal de reposição` nem `posição` calculável para apurar `necessidade_bruta` até o estoque-alvo informado (`15 peças`).
- **P-202**: embora o estoque-alvo (`12 peças`) e a posição (`5 peças`) sejam conhecidos, não é possível confirmar o `sinal de reposição` sem `consumo_médio_diário` e `ponto_de_reposição`.
- **P-203**: não há `sinal de reposição` confirmado (falta `Estoque de segurança`) e o `Estoque-alvo` está ausente, impossibilitando calcular `necessidade_bruta` e aplicar lote mínimo (`2 peças`) ou múltiplo de embalagem (`2 peças`).
- **Orçamento**: como `Limite de orçamento` não foi informado em nenhum item e não há quantidades sugeridas válidas, não é possível calcular custo total de compra nem compará-lo a um orçamento.

---

### 4. Priorizar

Esta etapa **não pode ser concluída**:

- Nenhum item possui `sinal de reposição` (`posição <= ponto_de_reposição`) confirmado com os dados disponíveis, portanto **não há candidatos válidos confirmados** para ordenação nem quantidades de reposição sugeridas.
- Apenas o item **P-203** permite calcular a razão entre cobertura e prazo do fornecedor (`3 dias / 6 dias = 0,5`), mas sem `ponto_de_reposição` e `Estoque-alvo` não é possível confirmar o sinal nem definir quantidade de compra. Para **P-201** e **P-202**, a cobertura não pôde ser calculada, impossibilitando qualquer comparação ou ordenação entre os itens.

*Observação*: nenhuma compra é iniciada ou recomendada neste momento; a definição de prioridades e quantidades depende do fornecimento dos dados ausentes/corrigidos e de aprovação humana.