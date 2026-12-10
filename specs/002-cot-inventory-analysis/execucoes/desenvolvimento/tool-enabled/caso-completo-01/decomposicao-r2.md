# Análise — `caso-completo-01` (reposição sintética de oficina)

## 1. Validar os dados

| Verificação | P-101 | P-102 |
|---|---|---|
| Unidade × histórico | peça / 60 peças em 30 dias — compatível | peça / 24 peças em 30 dias — compatível |
| Período de histórico | 30 dias, informado | 30 dias, informado |
| Estoque atual | 8 (informado) | 12 (informado) |
| Pedidos em aberto | 2 (informado) | 0 (informado) |
| Pedidos pendentes | 1 (informado) | 0 (informado) |
| Prazo de reposição | 5 dias | 7 dias |
| Estoque de segurança / alvo | 3 / 25 | 2 / 20 |
| Lote mínimo / múltiplo | 6 / 4 | 4 / 2 |
| Preço unitário | R$ 12,50 | R$ 8,00 |
| Restrição adicional | Nenhuma informada | Nenhuma informada |

- **Campos ausentes**: nenhum.
- **Inconsistências ou conflitos**: nenhum identificado.
- **Observação de leitura**: os zeros em P-102 (pedidos em aberto e pendentes) são valores informados, não campos ausentes — foram tratados como zero real.

Etapa concluída sem pendências.

## 2. Estimar a necessidade

Dados fornecidos: consumo histórico, dias de histórico, estoque atual, pedidos, prazo, segurança e alvo. Cálculos abaixo (derivados, não fornecidos):

**P-101**
- Consumo médio diário = 60 / 30 = **2,0 peças/dia**
- Posição = 8 + 2 − 1 = **9 peças**
- Ponto de reposição = 2,0 × 5 + 3 = **13 peças**
- Sinal de reposição: 9 ≤ 13 → **sim**
- Cobertura = 9 / 2,0 = **4,5 dias**

**P-102**
- Consumo médio diário = 24 / 30 = **0,8 peça/dia**
- Posição = 12 + 0 − 0 = **12 peças**
- Ponto de reposição = 0,8 × 7 + 2 = **7,6 peças**
- Sinal de reposição: 12 ≤ 7,6 → **não**
- Cobertura = 12 / 0,8 = **15 dias**

Etapa concluída para os dois itens.

## 3. Aplicar restrições

**P-101** — há sinal e estoque-alvo informado:
- Necessidade bruta = máx(0; 25 − 9) = **16 peças**
- Restrições informadas: lote mínimo 6 e múltiplo de embalagem 4
- Quantidade = teto(máx(16; 6) / 4) × 4 = teto(4) × 4 = **16 peças**
- Custo = 16 × R$ 12,50 = **R$ 200,00**

**P-102** — sem sinal de reposição (posição 12 > ponto 7,6):
- Apesar de existir diferença até o alvo (20 − 12 = 8 peças), **não há sinal** e, pelas regras fornecidas, **não se apresenta quantidade de compra** para este item. Nenhuma restrição é aplicada.

**Confronto com o orçamento do caso**
- Total sugerido = R$ 200,00
- Limite = R$ 250,00
- Situação: **dentro do limite**, com folga de R$ 50,00. Não há conflito de orçamento e, portanto, não é necessária qualquer regra de alocação entre itens.

Etapa concluída.

## 4. Priorizar

Critério: cobertura em relação ao prazo do fornecedor (cobertura ÷ prazo), entre os itens sinalizados.

| Prioridade | Item | Cobertura | Prazo | Cobertura ÷ prazo | Situação |
|---|---|---|---|---|---|
| 1 | P-101 | 4,5 dias | 5 dias | **0,90** | Sinalizado — repor 16 peças |
| — | P-102 | 15 dias | 7 dias | 2,14 | Não sinalizado — sem sugestão |

- **Empates**: nenhum (apenas um item sinalizado).
- Critérios adicionais: não havia outros critérios explícitos nos dados, então não foram usados.

## Resumo da recomendação

| Item | Quantidade sugerida | Custo estimado | Justificativa |
|---|---:|---:|---|
| P-101 | 16 peças | R$ 200,00 | Posição (9) abaixo do ponto de reposição (13); necessidade de 16 até o alvo, já compatível com lote mínimo e múltiplo de 4 |
| P-102 | — | — | Sem sinal de reposição (posição 12 acima do ponto 7,6) |
| **Total** | | **R$ 200,00** | Dentro do orçamento de R$ 250,00 |

> Esta é apenas uma sugestão analítica baseada nos dados e regras fornecidos. Nenhuma compra foi iniciada ou representada; qualquer reposição depende de aprovação humana.
