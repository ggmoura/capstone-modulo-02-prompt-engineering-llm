A análise abaixo considera exclusivamente os dados fornecidos no caso `caso-lacunas-01` e as regras do prompt, distinguindo **dados fornecidos** de **cálculos** e sem atribuir valor zero a campos ausentes. Nenhuma compra é iniciada ou representada; qualquer eventual recomendação futura dependerá de aprovação humana após o preenchimento dos dados faltantes.

---

### 1. Validar os dados

#### P-201 — Conflito de unidade e pedido em aberto ausente
* **Dados fornecidos válidos**: unidade do item (`peça`), estoque atual (`4 peças`), pedidos pendentes (`0 peças`), prazo de reposição (`5 dias`), estoque de segurança (`2 peças`), estoque-alvo (`15 peças`), lote mínimo (`4 peças`), múltiplo de embalagem (`2 peças`), preço unitário (`R$ 9,00`).
* **Campos conflitantes**:
  * **Consumo histórico**: informado como `30 kg em 30 dias`, unidade (`kg`) incompatível com a unidade do item (`peça`).
* **Campos ausentes**:
  * **Pedidos em aberto (`on_order_qty`)**: não informado.
  * **Limite de orçamento**: não informado.
* **Dependências afetadas**:
  * A ausência de `pedidos em aberto` impede o cálculo da **posição de estoque** (`on_hand_qty + on_order_qty - backorder_qty`).
  * A incompatibilidade de unidades no consumo histórico impede o cálculo do **consumo médio diário**.
  * Em cadeia, ficam bloqueados o **ponto de reposição**, os **dias de cobertura**, a verificação do **sinal de reposição**, a **necessidade bruta** e a **quantidade sugerida**.

#### P-202 — Período de histórico ausente
* **Dados fornecidos válidos**: unidade do item (`peça`), estoque atual (`5 peças`), pedidos em aberto (`0 peças`), pedidos pendentes (`0 peças`), prazo de reposição (`4 dias`), estoque de segurança (`2 peças`), estoque-alvo (`12 peças`), lote mínimo (`2 peças`), múltiplo de embalagem (`2 peças`), preço unitário (`R$ 7,00`).
* **Campos incompletos / ausentes**:
  * **Consumo histórico**: quantidade informada (`20 peças`), porém a **duração do histórico (`history_days`)** não foi informada.
  * **Limite de orçamento**: não informado.
* **Dependências afetadas**:
  * A ausência da duração do histórico impede o cálculo do **consumo médio diário**, o que bloqueia o **ponto de reposição**, os **dias de cobertura**, a verificação do **sinal de reposição** e a definição de **quantidade sugerida**.

#### P-203 — Estoque de segurança e estoque-alvo ausentes
* **Dados fornecidos válidos**: unidade do item (`peça`), consumo histórico (`30 peças em 30 dias`, com unidade e período compatíveis), estoque atual (`3 peças`), pedidos em aberto (`0 peças`), pedidos pendentes (`0 peças`), prazo de reposição (`6 dias`), lote mínimo (`2 peças`), múltiplo de embalagem (`2 peças`), preço unitário (`R$ 11,00`).
* **Campos ausentes**:
  * **Estoque de segurança (`safety_stock_qty`)**: não informado.
  * **Estoque-alvo (`target_stock_qty`)**: não informado.
  * **Limite de orçamento**: não informado.
* **Dependências afetadas**:
  * A ausência do `estoque de segurança` impede calcular o **ponto de reposição** e, consequentemente, confirmar o **sinal de reposição**.
  * A ausência do `estoque-alvo` impede calcular a **necessidade bruta** e definir qualquer **quantidade de compra**.

---

### 2. Estimar a necessidade

**Status da etapa**: **não pode ser concluída integralmente** para nenhum dos três itens devido às lacunas e conflitos identificados na Etapa 1. Abaixo estão apenas os cálculos válidos com os dados disponíveis:

* **P-201**:
  * **Consumo médio diário**: não calculado (conflito entre `30 kg` e item em `peça`).
  * **Posição de estoque**: não calculada (`pedidos em aberto` ausente).
  * **Ponto de reposição, cobertura e sinal de reposição**: não podem ser determinados.

* **P-202**:
  * **Consumo médio diário**: não calculado (`duração do histórico` ausente).
  * **Posição de estoque** (calculado): `5 + 0 - 0 = 5 peças`.
  * **Ponto de reposição, cobertura e sinal de reposição**: não podem ser determinados sem o consumo médio diário.

* **P-203**:
  * **Consumo médio diário** (calculado): `30 peças / 30 dias = 1 peça/dia`.
  * **Posição de estoque** (calculado): `3 + 0 - 0 = 3 peças`.
  * **Dias de cobertura** (calculado, pois o consumo é positivo): `3 peças / 1 peça/dia = 3 dias`.
  * **Ponto de reposição e sinal de reposição**: não podem ser determinados porque `estoque de segurança` não foi informado (não é permitido assumir zero nem inventar ponto de reposição).

---

### 3. Aplicar restrições

**Status da etapa**: **não pode ser concluída** para nenhum dos itens.

* **P-201**: não há sinal de reposição nem posição de estoque calculável; portanto, não é possível apurar `necessidade_bruta` nem aplicar o lote mínimo (`4 peças`) e o múltiplo de embalagem (`2 peças`).
* **P-202**: embora possua posição de estoque calculada (`5 peças`) e estoque-alvo informado (`12 peças`), não há sinal de reposição confirmado (por falta do período de histórico), impedindo o cálculo de quantidade sugerida e a aplicação de lote mínimo (`2 peças`) e múltiplo de embalagem (`2 peças`).
* **P-203**: não possui sinal de reposição confirmado (falta `estoque de segurança`) nem `estoque-alvo` informado; assim, não é possível calcular `necessidade_bruta` nem aplicar lote mínimo (`2 peças`) e múltiplo de embalagem (`2 peças`).
* **Preços e orçamento**: os preços unitários foram informados (`R$ 9,00`, `R$ 7,00` e `R$ 11,00`), mas não há quantidades sugeridas válidas e o **limite de orçamento não foi informado** para o caso, impossibilitando qualquer comparação orçamentária.

---

### 4. Priorizar

**Status da etapa**: **não pode ser concluída**.

* A priorização exige ordenar os itens **sinalizados** para reposição pela menor razão `dias_de_cobertura / lead_time_days`.
* Nenhum dos três itens tem sinal de reposição confirmado:
  * **P-201**: sem posição de estoque e sem consumo médio diário.
  * **P-202**: sem consumo médio diário e sem ponto de reposição.
  * **P-203**: possui cobertura calculada (`3 dias`) frente ao prazo de reposição (`6 dias`), resultando em razão `3 / 6 = 0,5`, mas não tem `ponto de reposição` nem sinal de reposição confirmado por ausência do estoque de segurança.
* Dessa forma, **não é possível indicar quais peças devem ser priorizadas nem sugerir quantidades de compra** até que os dados ausentes e conflitantes sejam corrigidos e validados por um responsável humano.