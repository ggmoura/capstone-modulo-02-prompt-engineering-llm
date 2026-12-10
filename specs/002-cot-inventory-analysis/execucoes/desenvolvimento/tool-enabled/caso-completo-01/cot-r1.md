## Premissas verificadas

- Unidades e períodos são compatíveis: consumo em peças por 30 dias e prazos em dias.
- Os zeros de P-102 foram tratados como valores informados.
- Nenhuma lacuna, conflito de unidade ou empate relevante.
- A recomendação abaixo não inicia compra e depende de aprovação humana.

## Análise por peça

| Peça | Posição de estoque | Consumo médio diário | Ponto de reposição | Cobertura / prazo | Estado e prioridade | Cálculo da sugestão | Quantidade sugerida | Custo |
|---|---:|---:|---:|---:|---|---:|---:|---:|
| **P-101** | 8 + 2 − 1 = **9 peças** | 60 ÷ 30 = **2 peças/dia** | 2 × 5 + 3 = **13 peças** | 9 ÷ 2 = 4,5 dias; 4,5 ÷ 5 = **0,90** | **Sinalizado** — prioridade 1, único item sinalizado | 25 − 9 = 16; max(16, 6) = 16; ceil(16 ÷ 4) × 4 = **16** | **16 peças** | 16 × R$ 12,50 = **R$ 200,00** |
| **P-102** | 12 + 0 − 0 = **12 peças** | 24 ÷ 30 = **0,8 peça/dia** | 0,8 × 7 + 2 = **7,6 peças** | 12 ÷ 0,8 = 15 dias; 15 ÷ 7 ≈ **2,14** | **Sem sinal** — não priorizado | Não aplicável: 12 > 7,6 | **0** | **R$ 0,00** |

### Efeito das restrições em P-101

A necessidade bruta é de 16 peças. O lote mínimo é 6 e a embalagem é múltiplo de 4; como 16 já atende ao lote mínimo e é múltiplo de 4, **não há arredondamento adicional**.

### Orçamento

- Total sugerido: **R$ 200,00**
- Limite do caso: **R$ 250,00**
- Margem restante: **R$ 50,00**

O orçamento é suficiente; não há conflito de alocação.

## Conclusão

- **P-101:** repor **16 peças**, ao custo de **R$ 200,00**.
- **P-102:** **nenhuma compra sugerida**, pois sua posição está acima do ponto de reposição. O estoque-alvo de 20 peças não altera essa conclusão: ele apenas dimensionaria uma necessidade caso houvesse sinal.
- **Total do caso:** **R$ 200,00**, dentro do limite de R$ 250,00.
