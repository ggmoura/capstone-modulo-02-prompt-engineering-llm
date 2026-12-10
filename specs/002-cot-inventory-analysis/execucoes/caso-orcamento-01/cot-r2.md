### Análise de Reposição — Caso `caso-orcamento-01`

#### Tabela Resumo por Peça

| Peça | Posição | Ponto de Reposição | Estado / Prioridade | Cobertura / Prazo | Qtd. Sugerida | Efeito Lote / Embalagem | Custo Estimado | Lacunas / Conflitos |
|---|---:|---:|---|---:|---:|---|---:|---|
| **P-301** | 2 peças | 10 peças | Sinalizado — **1ª prioridade** | 2,00 dias / 7 dias (razão **0,29**) | 30 peças | Necessidade bruta 28; lote mín. 10 não limita; múltiplo de 6 eleva para 30 | R$ 600,00 | **Orçamento insuficiente**: excede sozinho o limite de R$ 450,00 (+R$ 150,00) e contribui para o estouro conjunto |
| **P-302** | 3 peças | 6 peças | Sinalizado — **2ª prioridade** | 2,25 dias / 3 dias (razão **0,75**) | 12 peças | Necessidade bruta 12; atende lote mín. 6 e já é múltiplo de 6 | R$ 240,00 | **Conflito de orçamento conjunto**: cabe isoladamente no limite de R$ 450,00, mas o total dos dois itens excede o orçamento |

---

#### Cálculos e Premissas Essenciais

- **Consistência dos dados**: Ambos os itens possuem unidades compatíveis (`peça`), histórico de 30 dias informado e valores explícitos (incluindo `0` para pedidos em aberto e pendentes).
- **P-301**:
  - $\text{Posição} = 2 + 0 - 0 = 2\text{ peças}$
  - $\text{Consumo médio diário} = 30 / 30 = 1\text{ peça/dia}$
  - $\text{Ponto de reposição} = (1 \times 7) + 3 = 10\text{ peças}$ ($2 \le 10 \rightarrow$ sinalizado)
  - $\text{Necessidade bruta} = \max(0, 30 - 2) = 28\text{ peças}$
  - $\text{Quantidade sugerida} = \lceil \max(28, 10) / 6 \rceil \times 6 = \lceil 28 / 6 \rceil \times 6 = 5 \times 6 = 30\text{ peças}$
  - $\text{Custo} = 30 \times \text{R\$ } 20,00 = \text{R\$ } 600,00$
  - $\text{Cobertura} = 2 / 1 = 2\text{ dias}$; razão $\text{cobertura / prazo} = 2 / 7 \approx 0,2857$
- **P-302**:
  - $\text{Posição} = 3 + 0 - 0 = 3\text{ peças}$
  - $\text{Consumo médio diário} = 40 / 30 = 4/3 \approx 1,3333\text{ peças/dia}$
  - $\text{Ponto de reposição} = (4/3 \times 3) + 2 = 4 + 2 = 6\text{ peças}$ ($3 \le 6 \rightarrow$ sinalizado)
  - $\text{Necessidade bruta} = \max(0, 15 - 3) = 12\text{ peças}$
  - $\text{Quantidade sugerida} = \lceil \max(12, 6) / 6 \rceil \times 6 = \lceil 12 / 6 \rceil \times 6 = 2 \times 6 = 12\text{ peças}$
  - $\text{Custo} = 12 \times \text{R\$ } 20,00 = \text{R\$ } 240,00$
  - $\text{Cobertura} = 3 / (4/3) = 2,25\text{ dias}$; razão $\text{cobertura / prazo} = 2,25 / 3 = 0,75$
- **Priorização**: P-301 tem prioridade sobre P-302 por apresentar menor razão entre cobertura e prazo ($0,2857 < 0,75$).

---

#### Comparação com o Orçamento e Conflito

- **Custo total das quantidades sugeridas**: $\text{R\$ } 600,00 + \text{R\$ } 240,00 = \text{R\$ } 840,00$.
- **Orçamento disponível**: $\text{R\$ } 450,00$.
- **Conflito**: O custo conjunto excede o orçamento do caso em **R$ 390,00**. Além disso, o item de maior prioridade (**P-301**, R$ 600,00) já ultrapassa sozinho o limite de R$ 450,00 devido ao estoque-alvo e à restrição de múltiplo de embalagem (6 peças). Como não há regra de alocação orçamentária ou permissão para alterar metas/restrições nos dados fornecidos, não é possível definir um corte ou rateio automático entre os itens.

*Nota: Nenhuma compra foi iniciada; qualquer decisão de reposição, ajuste de orçamento ou revisão de quantidades depende de aprovação humana.*