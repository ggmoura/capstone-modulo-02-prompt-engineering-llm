## Aplicação do prompt `cot` v1 ao caso `caso-completo-01`

### 1. Consistência dos dados

- Unidades: ambos os itens em **peça**; consumo histórico em **30 dias** — unidade e período compatíveis, sem conversão necessária.
- Zeros de P-102 em pedidos em aberto/pendentes são **valores informados**, não ausências.
- Não há lacunas que impeçam o cálculo de posição, ponto de reposição, necessidade ou quantidade.
- Não há empate de prioridade: apenas um item é sinalizado.

### 2. Cálculos essenciais

**P-101**
- consumo médio diário = 60 / 30 = **2,0 peças/dia**
- posição = 8 + 2 − 1 = **9 peças**
- ponto de reposição = 2,0 × 5 + 3 = 10 + 3 = **13 peças**
- sinal: 9 ≤ 13 → **sim**
- necessidade bruta = max(0, 25 − 9) = **16 peças**
- restrições: lote mínimo 6 (não vincula, pois 16 > 6); embalagem 4 → ceil(16/4) × 4 = 4 × 4 = **16 peças** (16 já é múltiplo de 4)
- cobertura = 9 / 2,0 = **4,5 dias**; razão cobertura/prazo = 4,5 / 5 = **0,90**

**P-102**
- consumo médio diário = 24 / 30 = **0,8 peça/dia**
- posição = 12 + 0 − 0 = **12 peças**
- ponto de reposição = 0,8 × 7 + 2 = 5,6 + 2 = **7,6 peças**
- sinal: 12 ≤ 7,6 → **não**
- sem sinal, não se calcula necessidade nem quantidade; cobertura = 12 / 0,8 = **15 dias** (referência: 15 > 7)

### 3. Tabela-resumo

| Peça | Lacunas/conflitos | Posição | Ponto de reposição | Cobertura / prazo | Estado e prioridade | Necessidade bruta | Qtd. sugerida (efeito de lote/embalagem) | Custo |
|---|---|---:|---:|---:|---|---:|---|---:|
| P-101 | Nenhum | 9 peças | 13 peças | 4,5 d / 5 d = 0,90 | Sinalizado — prioridade 1 (único) | 16 peças | **16 peças** (lote mín. 6 não vincula; múltiplo de 4 já atendido) | 16 × R$ 12,50 = **R$ 200,00** |
| P-102 | Nenhum | 12 peças | 7,6 peças | 15 d / 7 d ≈ 2,14 | Sem sinal — sem reposição | Não aplicável | **0** (nenhuma compra) | R$ 0,00 |

### 4. Orçamento

- Total sugerido = R$ 200,00 + R$ 0,00 = **R$ 200,00**
- Limite do caso = R$ 250,00 → **não excede**; folga de **R$ 50,00**
- Como não há excesso, não é necessário aplicar (nem inventar) regra de alocação entre itens.

### 5. Verificação do resultado

- Após a reposição sugerida, P-101 ficaria com 9 + 16 = **25 peças**, igual ao estoque-alvo, e cobertura de 25 / 2,0 = **12,5 dias**, acima do prazo de 5 dias.
- P-102 permanece com 12 peças (cobertura de 15 dias, mais que o dobro do prazo de 7 dias), coerente com a ausência de sinal.

### 6. Conclusão

- **Priorizar P-101**, com **16 peças** sugeridas, custo de **R$ 200,00**, dentro do orçamento de R$ 250,00.
- **P-102 não requer reposição** com os dados fornecidos.
- Esta é apenas uma recomendação analítica: **nenhuma compra foi iniciada ou representada**; a execução depende de aprovação humana.
