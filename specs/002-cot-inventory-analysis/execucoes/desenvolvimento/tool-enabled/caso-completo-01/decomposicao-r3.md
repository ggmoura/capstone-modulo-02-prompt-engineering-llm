# Análise de reposição — `caso-completo-01`

Aplicando o prompt `decomposicao` v1 aos dados do caso. Todos os valores abaixo são fictícios, conforme informado. Separarei **dados fornecidos** de **cálculos derivados**.

---

## 1. Validar os dados

| Item | Unidade | Histórico | Estoque | Em aberto | Pendente | Prazo | Seg. | Alvo | Lote mín. | Embalagem | Preço |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| P-101 | peça | 60 / 30 dias | 8 | 2 | 1 | 5 d | 3 | 25 | 6 | 4 | R$ 12,50 |
| P-102 | peça | 24 / 30 dias | 12 | 0 | 0 | 7 d | 2 | 20 | 4 | 2 | R$ 8,00 |

- **Unidades**: ambos em peça, compatíveis com o histórico em peças. ✔
- **Período**: ambos com 30 dias, compatível com o cálculo de consumo médio diário. ✔
- **Zeros informados**: `on_order_qty` e `backorder_qty` de P-102 são zero declarados, **não campos ausentes** — tratados como zero legítimo. ✔
- **Campos ausentes**: nenhum. Todos os campos exigidos pelas regras estão preenchidos nos dois itens. ✔
- **Inconsistências/Conflitos**: nenhum identificado. Não há conflito entre unidade, período, prazo, lote e embalagem. ✔

**Etapa 1 concluída sem pendências.**

---

## 2. Estimar a necessidade

Fórmulas aplicadas: `posição = on_hand + on_order − backorder`; `consumo_médio_diário = histórico / dias`; `ponto_de_reposição = consumo_médio_diário × prazo + estoque_de_segurança`; sinal quando `posição ≤ ponto_de_reposição` (sem arredondar).

| Item | Posição (cálculo) | Consumo médio/dia (cálculo) | Ponto de reposição (cálculo) | Sinal? | Cobertura (dias) |
|---|---:|---:|---:|:--:|---:|
| **P-101** | 8 + 2 − 1 = **9** | 60 / 30 = **2,0** | 2,0 × 5 + 3 = **13** | **Sim** (9 ≤ 13) | 9 / 2,0 = **4,5** |
| **P-102** | 12 + 0 − 0 = **12** | 24 / 30 = **0,8** | 0,8 × 7 + 2 = **7,6** | **Não** (12 > 7,6) | 12 / 0,8 = **15,0** |

- **P-101**: sinalizado. Posição 9 está 4 unidades abaixo do ponto de reposição (13).
- **P-102**: **sem sinal** de reposição. Posição 12 está acima do ponto 7,6, com cobertura de 15 dias contra prazo de 7 dias. Não há necessidade de compra pelos dados e regras fornecidos.

**Etapa 2 concluída.**

---

## 3. Aplicar restrições

Somente para o item **com sinal** e com estoque-alvo disponível: `necessidade_bruta = max(0, alvo − posição)`.

**P-101**
- Necessidade bruta = max(0, 25 − 9) = **16 peças**
- Restrições informadas: lote mínimo 6 e múltiplo de embalagem 4
- Aplicação: `ceil(max(16, 6) / 4) × 4 = ceil(4) × 4 =` **16 peças**
- Observação: a necessidade bruta (16) já é múltipla de 4 e supera o lote mínimo (6), então as restrições não alteram a quantidade.
- Custo: 16 × R$ 12,50 = **R$ 200,00**

**P-102**
- Sem sinal → **nenhuma quantidade de compra é sugerida**. O estoque-alvo existe, mas a regra só gera necessidade bruta quando há sinal. Não aplico lote/embalagem porque não há necessidade a atender.

**Orçamento do caso: R$ 250,00**
- Custo total das quantidades sugeridas = R$ 200,00 (apenas P-101)
- R$ 200,00 ≤ R$ 250,00 → **dentro do limite**, sem conflito orçamentário.
- Saldo residual: R$ 50,00. **Não há regra de alocação** entre itens nos dados; o saldo não é automaticamente destinado a P-102 (que, de todo modo, não está sinalizado).

**Etapa 3 concluída sem conflito.**

---

## 4. Priorizar

Critério exigido: ordenar **apenas os sinalizados** pela razão `cobertura / prazo` (menor primeiro).

| Ordem | Item | Cobertura | Prazo | Razão cobertura/prazo | Quantidade sugerida | Custo |
|---:|---|---:|---:|---:|---:|---:|
| 1º | **P-101** | 4,5 d | 5 d | **0,90** | 16 peças | R$ 200,00 |
| — | P-102 | 15,0 d | 7 d | — (sem sinal) | — | — |

- **P-101 é o único candidato sinalizado** e, portanto, o prioritário. A razão 0,90 (< 1) indica cobertura menor que o prazo de reposição.
- **Empates**: não há (apenas um item sinalizado).
- **P-102**: não priorizado por ausência de sinal; registrado apenas para transparência.

**Etapa 4 concluída.**

---

## Resumo final

| Item | Situação | Quantidade sugerida | Custo estimado |
|---|---|---:|---:|
| P-101 | **Priorizar** (sinalizado, cobertura 4,5 d) | **16 peças** | **R$ 200,00** |
| P-102 | Sem reposição (posição acima do ponto) | 0 | R$ 0,00 |
| **Total** | — | — | **R$ 200,00** (limite R$ 250,00) |

**Nenhuma etapa ficou inconclusiva.** A recomendação é apenas analítica e **depende de aprovação humana**; nenhuma compra foi iniciada ou representada.
