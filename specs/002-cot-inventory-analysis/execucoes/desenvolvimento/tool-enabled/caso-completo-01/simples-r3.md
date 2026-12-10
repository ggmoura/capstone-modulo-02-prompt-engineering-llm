## Análise de reposição — caso `caso-completo-01`

Aplicando apenas os dados e as regras do prompt anexado. Cálculos derivados estão marcados como **(calc)**; o restante é dado fornecido.

### 1. Dados fornecidos e cálculos intermediários

| Peça | Consumo histórico | Consumo médio/dia (calc) | Estoque | Em aberto | Pendentes | Posição (calc) | Prazo | Seg. | Ponto de reposição (calc) | Estoque-alvo | Cobertura (calc) | Cobertura ÷ prazo (calc) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| P-101 | 60 / 30 d | 2,000 | 8 | 2 | 1 | **9** | 5 d | 3 | **13,0** | 25 | 4,5 d | **0,900** |
| P-102 | 24 / 30 d | 0,800 | 12 | 0 | 0 | **12** | 7 d | 2 | **7,6** | 20 | 15,0 d | 2,143 |

- P-101: `posição = 8 + 2 − 1 = 9`; `ponto = 2,000 × 5 + 3 = 13,0`; `9 ≤ 13,0` → **com sinal**.
- P-102: `posição = 12 + 0 − 0 = 12`; `ponto = 0,800 × 7 + 2 = 7,6`; `12 > 7,6` → **sem sinal**.

### 2. Recomendação por peça

| Peça | Estado / prioridade | Necessidade bruta (calc) | Lote mínimo | Embalagem | Qtd. sugerida (calc) | Preço unit. | Custo (calc) | Efeito de lote/embalagem |
|---|---|---:|---:|---:|---:|---:|---:|---|
| P-101 | **Sinalizada — prioridade 1 (alta)** | `25 − 9 = 16` | 6 | 4 | **16 peças** | R$ 12,50 | **R$ 200,00** | `max(16, 6) = 16`; `ceil(16 ÷ 4) × 4 = 16`. Já era múltiplo de 4 → **0 unidade adicionada** por embalagem; lote mínimo não vinculante |
| P-102 | **Sem sinal — prioridade 2 (monitorar)** | não aplicável (regra exige sinal) | 4 | 2 | **0 — nenhuma compra sugerida** | R$ 8,00 | R$ 0,00 | não aplicável (sem quantidade a arredondar) |

### 3. Critério de prioridade

A prioridade segue a regra fornecida: entre os itens **sinalizados**, ordenar pela menor razão `dias_de_cobertura ÷ prazo_de_reposição`. Apenas P-101 está sinalizada (0,900 — cobertura de 4,5 d para um prazo de 5 d), portanto ocupa a prioridade 1. P-102 tem razão 2,143 e não está sinalizada, ficando apenas em acompanhamento. **Não há empate** a desempatar.

### 4. Orçamento

| Item | Valor |
|---|---:|
| Total das compras sugeridas | **R$ 200,00** |
| Limite do caso | R$ 250,00 |
| Situação | **Dentro do limite** (folga de R$ 50,00) |

Não há conflito orçamentário neste caso, e nenhuma regra de alocação entre itens precisa ser aplicada.

### 5. Lacunas e conflitos relevantes

- **Dados ausentes:** nenhum. Os zeros de P-102 em pedidos em aberto e pendentes foram tratados como valores informados (não como ausência), conforme a observação do caso.
- **Unidades/períodos:** compatíveis (peças e dias em ambos os itens); nenhum ajuste necessário.
- **Nuance P-102:** a posição (12) está abaixo do estoque-alvo (20), mas **acima** do ponto de reposição (7,6). Pela regra, a necessidade bruta só é calculada quando há sinal — por isso **não se apresenta quantidade de compra** para esse item, ainda que exista diferença em relação ao alvo.
- **Restrições adicionais:** nenhuma informada para os dois itens; nada foi inventado.
- **Orçamento:** suficiente; sem necessidade de corte ou priorização forçada.

### 6. Ressalva

Esta é uma recomendação analítica baseada exclusivamente nos dados sintéticos fornecidos. **Nenhuma compra foi iniciada ou representada**; a execução de qualquer pedido depende de aprovação humana.
