Apliquei o prompt `simples` v1 exclusivamente aos dados de `caso-lacunas-01`. A saída também foi registrada em `specs/002-cot-inventory-analysis/execucoes/caso-lacunas-01/simples-r1.md`.

# Análise de reposição — `caso-lacunas-01`

Valores marcados como **(calc.)** são calculados; os demais são fornecidos. Lacunas e conflitos **não** foram substituídos por zero.

## 1. Resultado por peça

| Item | Lacunas / conflitos relevantes | Posição (calc.) | Consumo médio/dia (calc.) | Ponto de reposição (calc.) | Sinal | Estado / prioridade | Necessidade bruta | Quantidade sugerida | Lote mín. / embalagem | Preço / orçamento | Cobertura (calc.) |
|---|---|---|---:|---|---|---|---:|---|---|---|---:|
| **P-201** | Consumo histórico em **kg** para item em **peça** (unidade incompatível); **pedidos em aberto não informados**. Alvo, segurança, prazo, lote, embalagem e preço informados; orçamento ausente. | **Indeterminada** — 4 + (on_order ausente) − 0 | **Indeterminado** — 30 kg / 30 d não é convertível em peças/dia | **Indeterminado** | **Indeterminado** | **Sem prioridade atribuível** (posição e sinal desconhecidos) | **Não calculável** | **Não calculável** | 4 peças / 2 peças — informados, mas não aplicáveis sem necessidade | Preço R$ 9,00; orçamento **não informado**; custo não calculável | **Indeterminada** |
| **P-202** | **Duração do histórico não informada**. Posição completa (on_order 0 e backorder 0 explícitos). Alvo, segurança, prazo, lote, embalagem e preço informados; orçamento ausente. | **5** — 5 + 0 − 0 | **Indeterminado** — 20 peças sem período | **Indeterminado** | **Indeterminado** | **Sem prioridade atribuível** (sinal desconhecido) | **Não calculável** | **Não calculável** | 2 peças / 2 peças — informados, mas não aplicáveis sem necessidade | Preço R$ 7,00; orçamento **não informado**; custo não calculável | **Indeterminada** |
| **P-203** | **Estoque de segurança não informado** e **estoque-alvo não informado**. Consumo, posição, prazo, lote, embalagem e preço informados; orçamento ausente. | **3** — 3 + 0 − 0 | **1,0 peça/dia** — 30 ÷ 30 | **Indeterminado** — parte conhecida: 1 × 6 = 6 peças + segurança ausente | **Indeterminado** | **Sem prioridade atribuível**; cobertura de 3 dias é o único dado parcial | **Não calculável** (alvo ausente) | **Não calculável** | 2 peças / 2 peças — informados, mas não aplicáveis sem necessidade | Preço R$ 11,00; orçamento **não informado**; custo não calculável | **3 dias** — 3 ÷ 1 |

## 2. Dependências afetadas por cada lacuna ou conflito

| Item | Lacuna / conflito | Cálculos bloqueados em cadeia | Cálculos ainda possíveis |
|---|---|---|---|
| **P-201** | Unidade do consumo (`kg`) incompatível com a unidade do item (`peça`) | consumo médio/dia → ponto de reposição → sinal → necessidade → quantidade → custo | Nenhum cálculo de reposição; apenas leitura dos dados fornecidos |
| **P-201** | Pedidos em aberto não informados | posição → sinal → necessidade → quantidade → custo | Consumo também não é calculável por causa do conflito de unidade |
| **P-202** | Duração do histórico não informada | consumo médio/dia → ponto de reposição → sinal → necessidade → quantidade → custo | Posição: 5 + 0 − 0 = **5 peças** |
| **P-203** | Estoque de segurança não informado | ponto de reposição → sinal | Posição: **3 peças**; consumo: **1,0 peça/dia**; cobertura: **3 dias** |
| **P-203** | Estoque-alvo não informado | necessidade bruta → quantidade → custo | Posição, consumo e cobertura continuam calculáveis |

Cálculos indevidos evitados:

- **P-201:** não se calcula posição como `4` nem necessidade como `15 − 4 = 11`. Pedidos em aberto são desconhecidos, e a necessidade bruta só existe após um sinal válido.
- **P-201:** o período de 30 dias existe, mas `kg` não permite convertê-lo em peças/dia. Não se usa `30 ÷ 30 = 1` como consumo do item.
- **P-202:** não se assume período de 30 dias por analogia com outros itens. Sem `history_days`, a taxa diária e o ponto permanecem indeterminados.
- **P-202:** não se calcula `12 − 5 = 7` como necessidade, pois o sinal não pode ser avaliado sem consumo e ponto.
- **P-203:** não se apresenta ponto de reposição numérico. A parcela `1 × 6 = 6` é conhecida, mas falta a segurança; apresentar `6` como ponto inventaria o valor ausente.
- **P-203:** não se calcula quantidade de compra, pois o estoque-alvo não foi informado.

## 3. Critério de prioridade

A regra é priorizar os itens **sinalizados** pela menor razão entre `dias_de_cobertura` e `prazo_de_reposição`. Neste caso, **nenhum item tem sinal estabelecido**:

- **P-201:** posição e consumo indeterminados ⇒ ponto e sinal indeterminados.
- **P-202:** consumo e ponto indeterminados ⇒ sinal indeterminado.
- **P-203:** posição e consumo calculáveis, mas ponto indeterminado pela falta de estoque de segurança ⇒ sinal indeterminado.

Portanto, **não é possível atribuir prioridade válida a nenhum item**. P-203 tem cobertura de **3 dias**, menor que o prazo de **6 dias**, mas isso é apenas um **indício**; não substitui o teste formal `posição <= ponto_de_reposição`, impossível sem a segurança. Não há empate a desempatar — há ausência de sinal calculável.

## 4. Preço e orçamento

- Preços unitários: P-201 **R$ 9,00**, P-202 **R$ 7,00**, P-203 **R$ 11,00**.
- Como nenhuma quantidade é calculável, **o custo total também não é calculável**.
- O **limite de orçamento não foi informado** para nenhum item; não é tratado como zero nem como ilimitado.
- Sem quantidades e sem orçamento, não há comparação de custo total nem conflito orçamentário a resolver. Nenhuma regra de alocação entre itens é inventada.

## 5. Conclusão e limites

- **Nenhuma peça pode ser priorizada nem ter quantidade de compra sugerida** com os dados disponíveis.
- **P-202** é o único item com posição totalmente calculável: **5 peças**.
- **P-203** permite calcular consumo (**1,0 peça/dia**), posição (**3 peças**) e cobertura (**3 dias**), mas não ponto, sinal ou quantidade.
- **P-201** não permite sequer calcular a posição, por falta de pedidos em aberto, nem o consumo, por conflito de unidade.
- Lote mínimo e múltiplo de embalagem estão informados, mas **não foram aplicados** por não haver necessidade calculável.
- **Nenhuma compra foi iniciada ou representada.** Qualquer decisão depende de completar os dados ausentes e de **aprovação humana**.
