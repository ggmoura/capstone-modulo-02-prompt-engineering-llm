# Análise de reposição — `caso-completo-01`

> Resultado analítico para decisão humana. Nenhuma compra foi iniciada, reservada ou representada.

## 1. Lacunas e conflitos identificados (antes dos números)

| # | Ponto | Efeito |
|---|---|---|
| L1 | **Semântica de "pedidos em aberto" (2) × "pedidos pendentes" (1) do P-101 não foi definida.** Não há regra dizendo se "aberto" é suprimento a caminho e "pendente" é demanda já comprometida. | A posição de estoque do P-101 varia de **5 a 9** e a quantidade sugerida de **16 a 20**. Quantidade final fica **condicional**. |
| L2 | **Regra de disparo não foi fornecida.** Adotei a convenção usual "repor quando posição ≤ ponto de reposição", calculado como demanda no prazo + estoque de segurança. É convenção declarada, **não política validada** pelo caso. | Se a regra real for "repor sempre até o alvo", o P-102 também entraria. |
| L3 | **Escopo do orçamento (R$ 250,00) não definido**: por pedido, por peça, por período? | O teste de suficiência é feito para o conjunto do caso. |
| L4 | Consumo tratado como **uniforme** no período (60/30 e 24/30). Sazonalidade e variabilidade não informadas. | Demanda diária é média, não previsão. |
| L5 | Unidades e período | **Sem conflito**: ambas as peças em "peça" e com janela de 30 dias informada. |

Nenhum campo obrigatório está ausente; os zeros do P-102 são valores informados e foram tratados como zero, não como lacuna.

## 2. Tabela-resumo por peça

Valores marcados **(c)** são calculados; os demais são dados fornecidos.

| Peça | Posição de estoque (c) | Ponto de reposição (c) | Estado / prioridade | Qtd. sugerida | Lote mín. / múltiplo | Custo (c) | Orçamento |
|---|---:|---:|---|---:|---|---:|---|
| **P-101** | **9** (base: 8 + 2 − 1) — faixa 5 a 9 conforme L1 | **13** (2,0/dia × 5 + 3) | **Abaixo do ponto → prioridade ALTA** | **16** (base) — faixa condicional 16 a 20 | 6 / 4 → 16 atende; 18 exigiria 20 | R$ 200,00 (base) a R$ 250,00 | Cabe no limite (base); consome 80% a 100% |
| **P-102** | **12** (12 + 0 − 0) | **8** (0,8/dia × 7 = 5,6 + 2 = 7,6 → 8) | **Acima do ponto → sem disparo; prioridade BAIXA (monitorar)** | **0** (não repor agora) | 4 / 2 | R$ 0,00 | Sem consumo |

## 3. Memória de cálculo

**P-101**
- Demanda diária = 60 ÷ 30 = **2,0 peça/dia**
- Demanda no prazo de reposição = 2,0 × 5 = **10 peças**
- Ponto de reposição = 10 + 3 = **13 peças**
- Cobertura do estoque atual = 8 ÷ 2,0 = **4 dias** → **menor que o prazo de 5 dias** (risco de ruptura antes da entrega)
- Posição e quantidade, por interpretação de L1:
  - **Base** (abertos = entrada, pendentes = saída): 8 + 2 − 1 = 9 → 25 − 9 = **16** → múltiplo de 4 e ≥ 6 → **16 peças → R$ 200,00**
  - Só pendentes como saída: 8 − 1 = 7 → 18 → arredonda para **20 peças → R$ 250,00**
  - Ambos como saída: 8 − 2 − 1 = 5 → **20 peças → R$ 250,00**

**P-102**
- Demanda diária = 24 ÷ 30 = **0,8 peça/dia**
- Demanda no prazo = 0,8 × 7 = **5,6 peças**
- Ponto de reposição = 5,6 + 2 = 7,6 → **8 peças** (arredondamento para cima, unidade inteira)
- Posição = 12 + 0 − 0 = **12** → 12 > 8 → **não dispara reposição**
- Cobertura = 12 ÷ 0,8 = **15 dias** (folga confortável sobre o prazo de 7 dias)
- Lacuna até o alvo (20 − 12 = 8) existe, mas **sem gatilho** pela convenção L2; se fosse repor: 8 peças (múltiplo 2, ≥ 4) = R$ 64,00.

## 4. Critério de prioridade

Ordem por **risco de ruptura**, comparando posição de estoque com o ponto de reposição e a cobertura com o prazo:
1. **P-101** — posição (9, ou até 5) **abaixo** do ponto (13) e cobertura de 4 dias **inferior** ao prazo de 5 dias.
2. **P-102** — posição (12) **acima** do ponto (8) e cobertura de 15 dias **superior** ao prazo de 7 dias.

Não há empate: a diferença é de sinal (abaixo × acima do ponto), não de magnitude.

## 5. Efeito de orçamento (R$ 250,00)

| Cenário | P-101 | P-102 | Total | Situação |
|---|---:|---:|---:|---|
| Base (P-101 = 16) | R$ 200,00 | R$ 0,00 | **R$ 200,00** | Dentro do limite; sobra R$ 50,00 |
| Conservador (P-101 = 20) | R$ 250,00 | R$ 0,00 | **R$ 250,00** | No limite exato; sem verba para o P-102 |
| Se P-102 também fosse reposto (8 un.) | R$ 200,00 | R$ 64,00 | **R$ 264,00** | **Insuficiente em R$ 14,00** |

Observações: no cenário base, a sobra de R$ 50,00 **não** cobre as 8 peças do P-102 (R$ 64,00); uma compra parcial de 6 peças (R$ 48,00) atenderia lote/múltiplo, mas deixaria o P-102 abaixo do alvo e não é justificada por gatilho. O arredondamento de lote/embalagem já está embutido nos valores acima (P-101: 16 é múltiplo de 4; P-102: 8 é múltiplo de 2).

## 6. Conclusão condicionada

- **P-101: repor 16 peças (R$ 200,00)** como recomendação base, **sujeita à confirmação da semântica de L1**; se "abertos" não forem suprimento confirmado, a necessidade sobe para 20 peças (R$ 250,00).
- **P-102: não repor agora**; manter monitoramento (folga de 15 dias).
- Antes de qualquer ação: esclarecer **L1** (abertos/pendentes), **L2** (regra de disparo) e **L3** (escopo do orçamento).
- Toda recomendação acima é **proposta para aprovação humana**; nenhuma compra foi iniciada.
