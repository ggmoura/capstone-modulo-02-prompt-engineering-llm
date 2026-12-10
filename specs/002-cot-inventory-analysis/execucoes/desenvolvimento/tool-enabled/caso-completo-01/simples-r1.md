# Análise de reposição — `caso-completo-01`

Aplicando apenas as regras do prompt `simples` v1 e os dados do caso. Nenhum campo está ausente; os zeros de P-102 são valores informados.

## 1. Dados fornecidos → cálculos

| Item | Fornecido (posição) | Fornecido (consumo) | Calculado: consumo médio/dia | Calculado: ponto de reposição | Calculado: posição |
|---|---|---:|---:|---:|---:|
| P-101 | on_hand 8 + on_order 2 − backorder 1 | 60 un / 30 d | 60 ÷ 30 = **2,0 un/dia** | 2,0 × 5 + 3 = **13,0 un** | **9 un** |
| P-102 | on_hand 12 + on_order 0 − backorder 0 | 24 un / 30 d | 24 ÷ 30 = **0,8 un/dia** | 0,8 × 7 + 2 = **7,6 un** | **12 un** |

Comparações feitas **sem arredondar**:
- P-101: 9 ≤ 13,0 → **há sinal** (déficit).
- P-102: 12 > 7,6 → **sem sinal**.

## 2. Resultado por peça

| Item | Lacunas/conflitos | Posição | Ponto de reposição | Estado / prioridade | Necessidade bruta | Efeito lote + embalagem | Quantidade sugerida | Custo | Cobertura (posição ÷ consumo) | Cobertura ÷ prazo |
|---|---|---:|---:|---|---:|---|---:|---:|---:|---:|
| **P-101** | Nenhum | 9 | 13,0 | **Sinalizado — prioridade alta** | 25 − 9 = 16 | max(16, lote mín. 6) = 16; ceil(16 ÷ 4) × 4 = **16** (sem alteração) | **16 peças** | 16 × R$ 12,50 = **R$ 200,00** | 9 ÷ 2,0 = **4,5 dias** | 4,5 ÷ 5 = **0,90** |
| **P-102** | Nenhum | 12 | 7,6 | **Sem sinal — sem ação** | Não aplicável (sem sinal) | Não aplicável | **Nenhuma** | R$ 0,00 | 12 ÷ 0,8 = **15 dias** | 15 ÷ 7 ≈ **2,14** |

## 3. Critério de prioridade

A regra é: priorizar os itens **sinalizados** pela menor razão `dias_de_cobertura ÷ prazo_de_reposição`. Só P-101 está sinalizado, portanto é o único prioritário (razão 0,90 — cobertura de 4,5 dias é **menor** que o prazo de 5 dias, o que reforça a urgência). P-102 não entra na fila por não ter sinal. **Não há empate** a desempatar.

## 4. Efeito de preço e orçamento

- Custo total das quantidades sugeridas: **R$ 200,00**.
- Limite do caso: **R$ 250,00** → **dentro do orçamento**, com margem de R$ 50,00. Não há conflito orçamentário nem necessidade de regra de alocação.
- A margem remanescente **não** é realocada: P-102 não tem sinal, e as regras não preveem compra sem sinal. Não se inventa política para usar a sobra.

## 5. Observações de conformidade

- Todos os dados necessários (consumo, período, lead time, segurança, alvo, lote, embalagem, preço) estão presentes e em unidades compatíveis (peça/dia) — sem lacunas ou conflitos a sinalizar.
- Distinção mantida: posição, ponto, necessidade, quantidade, custo e cobertura são **calculados**; os demais valores são **fornecidos**.
- **Nenhuma compra foi iniciada ou representada.** A sugestão de 16 peças de P-101 (R$ 200,00) depende de **aprovação humana**.
