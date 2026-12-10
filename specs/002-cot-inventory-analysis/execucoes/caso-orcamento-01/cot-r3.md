### Análise de Reposição — Caso `caso-orcamento-01`

Todos os dados necessários (unidades em `peça`, período histórico de `30 dias`, saldos de pedidos zerados explicitamente, prazos, estoques de segurança/alvo, restrições de pedido e preços em BRL) estão completos e consistentes. Não há empates.

#### Tabela Resumo por Peça

| Peça | Lacunas / Conflitos | Posição | Ponto de Reposição | Cobertura / Prazo (Razão) | Estado / Prioridade | Qtd. Sugerida | Efeito de Lote e Embalagem | Preço Unit. / Custo Total | Orçamento (R$ 450,00) |
|---|---|---:|---:|---:|---|---:|---|---:|---|
| **P-301** | Conflito de orçamento (item excede o limite sozinho) | 2 peças | 10 peças | 2,0 d / 7 d (**0,29**) | Sinalizado — **1ª prioridade** | 30 peças | Necessidade bruta: 28; lote mín. 10 atendido; embalagem 6 elevou para 30 (+2 peças) | R$ 20,00 / **R$ 600,00** | **Insuficiente** (excede em R$ 150,00 isoladamente) |
| **P-302** | Conflito de orçamento apenas no conjunto | 3 peças | 6 peças | 2,25 d / 3 d (**0,75**) | Sinalizado — **2ª prioridade** | 12 peças | Necessidade bruta: 12; atende lote mín. 6 e já é múltiplo de 6 (sem alteração) | R$ 20,00 / **R$ 240,00** | Cabe isoladamente, mas **insuficiente no conjunto** |

---

#### Cálculos Essenciais e Premissas

**P-301**
* **Posição:** `2 + 0 - 0 = 2` peças.
* **Consumo médio diário:** `30 / 30 = 1,0` peça/dia.
* **Ponto de reposição:** `1,0 × 7 + 3 = 10` peças. Como `2 <= 10`, há sinal de reposição.
* **Cobertura vs. Prazo:** `2 / 1,0 = 2,0` dias de cobertura; razão `2,0 / 7 ≈ 0,29`.
* **Necessidade bruta e quantidade sugerida:** `max(0, 30 - 2) = 28` peças. Aplicando lote mínimo (10) e múltiplo de embalagem (6): `ceil(max(28, 10) / 6) × 6 = ceil(4,67) × 6 = 5 × 6 = 30` peças.
* **Custo:** `30 × R$ 20,00 = R$ 600,00`.

**P-302**
* **Posição:** `3 + 0 - 0 = 3` peças.
* **Consumo médio diário:** `40 / 30 = 1,333...` peças/dia.
* **Ponto de reposição:** `(40 / 30) × 3 + 2 = 4 + 2 = 6` peças. Como `3 <= 6`, há sinal de reposição.
* **Cobertura vs. Prazo:** `3 / (40 / 30) = 2,25` dias de cobertura; razão `2,25 / 3 = 0,75`.
* **Necessidade bruta e quantidade sugerida:** `max(0, 15 - 3) = 12` peças. Aplicando lote mínimo (6) e múltiplo de embalagem (6): `ceil(max(12, 6) / 6) × 6 = 2 × 6 = 12` peças.
* **Custo:** `12 × R$ 20,00 = R$ 240,00`.

---

#### Priorização e Conflito de Orçamento

1. **Ordem de prioridade:** Ambos os itens estão abaixo do ponto de reposição e com cobertura inferior ao prazo do fornecedor. **P-301** tem prioridade sobre **P-302** por apresentar menor razão cobertura/prazo (`0,29` contra `0,75`).
2. **Comparação com o orçamento:** O custo total conjunto das quantidades sugeridas é de **R$ 840,00** (`R$ 600,00 + R$ 240,00`), excedendo o limite de **R$ 450,00** em **R$ 390,00**. Além disso, a quantidade sugerida para o item prioritário **P-301** (`R$ 600,00`) já ultrapassa sozinha o orçamento disponível em `R$ 150,00`.
3. **Encaminhamento:** Como não há regra informada de alocação ou corte orçamentário entre itens, o conflito impede o atendimento integral da reposição dentro do teto atual. Qualquer decisão de compra, suplementação de orçamento ou ajuste de quantidades depende de **aprovação humana**.