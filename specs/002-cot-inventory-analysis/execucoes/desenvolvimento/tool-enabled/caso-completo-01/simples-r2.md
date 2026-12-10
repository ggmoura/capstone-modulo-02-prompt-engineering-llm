Segui exclusivamente as regras do anexo. Todos os valores são fictícios. **Nenhuma compra foi iniciada ou representada**; as sugestões abaixo dependem de aprovação humana.

## 1. Dados fornecidos

| Peça | Consumo histórico | Estoque atual | Pedidos em aberto | Pedidos pendentes | Prazo | Estoque de segurança | Estoque-alvo | Lote mínimo | Múltiplo de embalagem | Preço unitário |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| P-101 | 60 peças/30 dias | 8 | 2 | 1 | 5 dias | 3 | 25 | 6 | 4 | R$ 12,50 |
| P-102 | 24 peças/30 dias | 12 | 0 | 0 | 7 dias | 2 | 20 | 4 | 2 | R$ 8,00 |

## 2. Cálculos e diagnóstico

| Peça | Lacunas/conflitos | Consumo médio diário | Posição | Ponto de reposição | Sinal | Cobertura / prazo | Estado/prioridade |
|---|---|---:|---:|---:|---|---:|---|
| P-101 | Nenhum. | 60 ÷ 30 = **2,00/dia** | 8 + 2 − 1 = **9** | 2,00 × 5 + 3 = **13,00** | **Sim** (9 ≤ 13) | 9 ÷ 2 = **4,50 dias**; 4,50 ÷ 5 = **0,90** | Abaixo do ponto — reposição sugerida; **prioridade 1** (único sinalizado) |
| P-102 | Nenhum. O estoque-alvo 20 é maior que a posição 12, mas **não há sinal**, então não gera necessidade pela regra. | 24 ÷ 30 = **0,80/dia** | 12 + 0 − 0 = **12** | 0,80 × 7 + 2 = **7,60** | **Não** (12 > 7,6) | 12 ÷ 0,8 = **15,00 dias**; 15 ÷ 7 ≈ **2,14** | Acima do ponto — **sem reposição**; fora do ranking de prioridade |

## 3. Sugestão de quantidade e efeitos

| Peça | Necessidade bruta | Quantidade sugerida | Custo calculado | Efeito de lote, embalagem, preço e orçamento |
|---|---:|---:|---:|---|
| P-101 | 25 − 9 = **16 peças** | **16 peças** | 16 × R$ 12,50 = **R$ 200,00** | Lote mínimo 6 não eleva a quantidade; múltiplo 4 mantém 16, pois 16 já é múltiplo de 4. Consome R$ 200,00 do limite de R$ 250,00. |
| P-102 | **Não aplicável** — não há sinal, conforme a regra | **—** | **R$ 0,00** | Sem quantidade a sugerir; o estoque-alvo não aciona reposição sem sinal. Nenhum efeito de lote, embalagem ou preço. |

## 4. Orçamento e critério de prioridade

- **Custo total sugerido:** R$ 200,00.
- **Limite do caso:** R$ 250,00.
- **Situação:** dentro do orçamento, com folga de **R$ 50,00**. Não há conflito orçamentário nem necessidade de rateio; o saldo não foi realocado por nenhuma regra não fornecida.

**Critério de prioridade:** entre os itens sinalizados, prioriza-se o de menor razão entre cobertura e prazo. Apenas **P-101** foi sinalizado, com razão **0,90**, portanto é o item de prioridade 1. **P-102** não entra no ranking porque sua posição está acima do ponto de reposição.

**Lacunas e conflitos:** não há dados ausentes; os zeros de P-102 são valores informados. Unidades e períodos são compatíveis, não há empate e as restrições adicionais não foram informadas. A recomendação permanece condicionada à aprovação humana.
