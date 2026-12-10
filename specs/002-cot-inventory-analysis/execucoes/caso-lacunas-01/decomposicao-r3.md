Abaixo está a análise do caso **`caso-lacunas-01`** organizada nas quatro etapas solicitadas, distinguindo **dados fornecidos** de **cálculos** e indicando explicitamente o que **não pode ser concluído** devido às lacunas e conflitos.

---

### 1. Validar os dados

Todos os itens têm unidade definida como `peça`, porém apresentam lacunas ou incompatibilidades que impedem o cálculo completo:

* **P-201**
  * **Dados fornecidos válidos**: unidade (`peça`), estoque atual (`4 peças`), pedidos pendentes (`0 peças`), prazo de reposição (`5 dias`), estoque de segurança (`2 peças`), estoque-alvo (`15 peças`), lote mínimo (`4 peças`), múltiplo de embalagem (`2 peças`), preço unitário (`R$ 9,00`).
  * **Conflitos e lacunas**:
    * **Conflito de unidade no consumo histórico**: informado `30 kg em 30 dias`, incompatível com a unidade do item (`peça`). **Dependência afetada**: impede o cálculo do `consumo_médio_diário` e, por consequência, do `ponto_de_reposição`, do `sinal de reposição` e dos `dias_de_cobertura`.
    * **Pedidos em aberto ausente** (`Não informado`): **Dependência afetada**: impede o cálculo da `posição` de estoque (`on_hand_qty + on_order_qty - backorder_qty`) e, por consequência, do `sinal de reposição`, dos `dias_de_cobertura` e da `necessidade_bruta`.
    * **Limite de orçamento ausente** (`Não informado`).

* **P-202**
  * **Dados fornecidos válidos**: unidade (`peça`), estoque atual (`5 peças`), pedidos em aberto (`0 peças`), pedidos pendentes (`0 peças`), prazo de reposição (`4 dias`), estoque de segurança (`2 peças`), estoque-alvo (`12 peças`), lote mínimo (`2 peças`), múltiplo de embalagem (`2 peças`), preço unitário (`R$ 7,00`).
  * **Lacunas**:
    * **Período do histórico ausente** (`20 peças; duração do histórico não informada`): **Dependência afetada**: impede o cálculo do `consumo_médio_diário` e, por consequência, do `ponto_de_reposição`, do `sinal de reposição` e dos `dias_de_cobertura`.
    * **Limite de orçamento ausente** (`Não informado`).

* **P-203**
  * **Dados fornecidos válidos**: unidade (`peça`), consumo histórico (`30 peças em 30 dias`), estoque atual (`3 peças`), pedidos em aberto (`0 peças`), pedidos pendentes (`0 peças`), prazo de reposição (`6 dias`), lote mínimo (`2 peças`), múltiplo de embalagem (`2 peças`), preço unitário (`R$ 11,00`).
  * **Lacunas**:
    * **Estoque de segurança ausente** (`Não informado`): **Dependência afetada**: impede o cálculo do `ponto_de_reposição` e, portanto, a confirmação formal do `sinal de reposição`.
    * **Estoque-alvo ausente** (`Não informado`): **Dependência afetada**: impede o cálculo da `necessidade_bruta` e de qualquer quantidade sugerida de compra.
    * **Limite de orçamento ausente** (`Não informado`).

---

### 2. Estimar a necessidade

**Conclusão da etapa:** **Não pode ser concluída** para nenhum dos três itens, pois nenhum deles possui todas as entradas necessárias para determinar o sinal de reposição.

* **P-201**:
  * **Consumo médio diário**: não calculado (conflito de unidade: `kg` vs. `peça`).
  * **Posição de estoque**: não calculada (`pedidos em aberto` não informado; não tratado como zero).
  * **Ponto de reposição, cobertura e sinal de reposição**: não podem ser determinados pelas lacunas acima.

* **P-202**:
  * **Posição de estoque (cálculo)**: `5 + 0 - 0 = 5 peças`.
  * **Consumo médio diário**: não calculado (`history_days` não informado).
  * **Ponto de reposição, cobertura e sinal de reposição**: não podem ser determinados sem o `consumo_médio_diário`.

* **P-203**:
  * **Consumo médio diário (cálculo)**: `30 peças / 30 dias = 1 peça/dia` (unidades e período compatíveis).
  * **Posição de estoque (cálculo)**: `3 + 0 - 0 = 3 peças`.
  * **Cobertura (cálculo)**: `3 peças / 1 peça/dia = 3 dias` (razão cobertura/prazo = `3 / 6 = 0,5`).
  * **Ponto de reposição e sinal de reposição**: não podem ser calculados porque o `estoque de segurança` não foi informado (não tratado como zero).

---

### 3. Aplicar restrições

**Conclusão da etapa:** **Não pode ser concluída** para nenhum dos itens.

* **P-201 e P-202**: embora possuam `estoque-alvo` informado (`15 peças` e `12 peças`), `lote mínimo` (`4` e `2 peças`) e `múltiplo de embalagem` (`2 peças`), não há `sinal de reposição` confirmado (e, no caso de P-201, nem `posição` calculável). Sem sinal e posição válidos, não é possível calcular `necessidade_bruta` nem quantidade sugerida.
* **P-203**: além de não haver `ponto_de_reposição` calculável, o `estoque-alvo` não foi informado, impossibilitando o cálculo da `necessidade_bruta` e a aplicação do `lote mínimo` (`2 peças`) e do `múltiplo de embalagem` (`2 peças`).
* **Orçamento**: o limite de orçamento não foi informado para o caso e não há quantidades sugeridas válidas para apuração de custo total.

---

### 4. Priorizar

**Conclusão da etapa:** **Não pode ser concluída** para gerar uma lista de reposição com quantidades sugeridas.

* Como nenhum item teve `sinal de reposição` confirmado nem `quantidade sugerida` calculável a partir dos dados fornecidos, **nenhuma peça pode ser recomendada para reposição neste momento**.
* Observação com base apenas nos dados parciais calculáveis: **P-203** é o único item com `dias_de_cobertura` (`3 dias`) e razão cobertura/prazo (`3 / 6 = 0,5`) calculáveis; para **P-201** e **P-202**, esses indicadores não puderam ser calculados. Ainda assim, P-203 não pode ter ponto de reposição nem quantidade de compra determinados sem o preenchimento do `estoque de segurança` e do `estoque-alvo`.

> **Ação necessária**: antes de qualquer decisão de reposição (que depende sempre de aprovação humana), é preciso informar/corrigir os dados ausentes e conflitantes: unidade de consumo e `pedidos em aberto` de **P-201**; duração do histórico de **P-202**; `estoque de segurança` e `estoque-alvo` de **P-203**; e o `limite de orçamento`, caso aplicável.