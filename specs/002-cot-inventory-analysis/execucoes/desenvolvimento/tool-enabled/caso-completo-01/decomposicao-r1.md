# Análise de reposição — `caso-completo-01`

## 1. Validar os dados

| Verificação | P-101 | P-102 |
|---|---|---|
| Unidade | peça | peça |
| Período de histórico | 30 dias | 30 dias |
| Estoque atual | 8 | 12 |
| Pedidos em aberto | 2 (informado) | 0 (informado) |
| Pedidos pendentes | 1 (informado) | 0 (informado) |
| Prazo de reposição | 5 dias | 7 dias |
| Estoque de segurança | 3 | 2 |
| Estoque-alvo | 25 | 20 |
| Lote mínimo | 6 | 4 |
| Múltiplo de embalagem | 4 | 2 |
| Preço unitário | R$ 12,50 | R$ 8,00 |
| Restrição adicional | Nenhuma informada | Nenhuma informada |

**Resultado da validação:** todos os campos necessários estão presentes e nenhum está ausente, inconsistente ou conflitante. As unidades (peça) e os períodos de histórico (30 dias) são compatíveis entre os itens, permitindo o cálculo de consumo médio. Os zeros em pedidos do P-102 são **valores informados**, não campos ausentes, e foram tratados como zero conforme fornecido.

## 2. Estimar a necessidade

Cálculos (a partir dos dados fornecidos):

**P-101**
- Consumo médio diário = 60 ÷ 30 = **2,00 peças/dia**
- Posição = 8 + 2 − 1 = **9 peças**
- Ponto de reposição = (2,00 × 5) + 3 = **13 peças**
- Sinal de reposição: 9 ≤ 13 → **SIM**
- Cobertura = 9 ÷ 2,00 = **4,5 dias**

**P-102**
- Consumo médio diário = 24 ÷ 30 = **0,80 peça/dia**
- Posição = 12 + 0 − 0 = **12 peças**
- Ponto de reposição = (0,80 × 7) + 2 = **7,6 peças**
- Sinal de reposição: 12 ≤ 7,6 → **NÃO**
- Cobertura = 12 ÷ 0,80 = **15,0 dias**

## 3. Aplicar restrições

**P-101** (com sinal e estoque-alvo disponível)
- Necessidade bruta = max(0; 25 − 9) = **16 peças**
- Restrições informadas: lote mínimo 6 e múltiplo de embalagem 4
- Quantidade = ceil(max(16; 6) ÷ 4) × 4 = ceil(4) × 4 = **16 peças**
- Custo = 16 × R$ 12,50 = **R$ 200,00**

**P-102** (sem sinal de reposição)
- Não há sinal (posição 12 > ponto 7,6), portanto **não se sugere quantidade de compra** para este item. Nenhuma restrição de lote/embalagem precisa ser aplicada.

**Verificação de orçamento**
- Custo total sugerido = **R$ 200,00**
- Limite do caso = **R$ 250,00**
- Situação: **dentro do limite**, com folga de R$ 50,00. Não há conflito de orçamento a resolver.

Nenhum conflito entre lote mínimo, múltiplo de embalagem, preço e orçamento foi identificado.

## 4. Priorizar

Critério da instrução: ordem pela razão cobertura ÷ prazo do fornecedor, entre os itens sinalizados.

| Prioridade | Item | Cobertura | Prazo | Cobertura ÷ prazo | Sinal |
|---|---|---|---:|---:|---|
| 1 | P-101 | 4,5 dias | 5 dias | **0,90** | Sim |
| — | P-102 | 15,0 dias | 7 dias | 2,14 | Não |

- **P-101** é o único item sinalizado e, portanto, o único candidato à reposição: **16 peças**, custo de **R$ 200,00**.
- **P-102** não entra na priorização de compra por não apresentar sinal de reposição.
- **Empates:** não há (apenas um item sinalizado).

## Resumo

| Item | Posição | Ponto de reposição | Sinal | Quantidade sugerida | Custo |
|---|---:|---:|---|---:|---:|
| P-101 | 9 | 13 | Sim | 16 peças | R$ 200,00 |
| P-102 | 12 | 7,6 | Não | — | — |
| **Total** | | | | | **R$ 200,00** (limite R$ 250,00) |

**Observação:** esta é uma recomendação analítica baseada apenas nos dados e regras fornecidos. Nenhuma compra foi iniciada ou representada; qualquer reposição depende de aprovação humana.
