## Resultado da análise — `caso-lacunas-01`

Regras aplicadas: `posição = on_hand + on_order − backorder`; `consumo_diário = consumo_histórico / dias_do_histórico` (somente com período e unidades compatíveis); `ponto = consumo_diário × prazo + estoque_segurança`; há sinal quando `posição ≤ ponto`. Nenhum valor ausente foi tratado como zero e nenhuma conversão de unidade foi presumida.

### 1. Situação por peça

| Peça | Posição | Consumo diário | Ponto de reposição | Sinal | Prioridade | Quantidade sugerida |
|---|---|---|---|---|---|---|
| **P-201** | **Não calculável** — pedidos em aberto ausentes | **Não calculável** — unidade incompatível (kg × peça) | Não calculável | Indeterminado | Não priorizável | Não determinável |
| **P-202** | **5 peças** (5 + 0 − 0) | **Não calculável** — período do histórico ausente | Não calculável | Indeterminado | Não priorizável | Não determinável |
| **P-203** | **3 peças** (3 + 0 − 0) | **1 peça/dia** (30 ÷ 30) | Não calculável — estoque de segurança ausente | Indeterminado | Não priorizável | Não determinável |

> Valores em negrito na coluna de posição/consumo são **calculados**; os demais campos da tabela são **dados fornecidos** ou resultado de bloqueio.

### 2. Dependências afetadas por lacuna/conflito

**P-201**
- **Pedidos em aberto ausentes** → bloqueia a posição. Sem posição, não há como comparar com ponto de reposição.
- **Conflito de unidade** (consumo em “kg” × item em “peça”) → bloqueia o consumo diário. Sem fator de conversão fornecido, não é possível converter kg em peças.
- Consumo diário bloqueado → bloqueia o ponto de reposição → bloqueia a determinação de sinal, mesmo com estoque de segurança (2) e prazo (5) informados.
- **Estoque-alvo informado (15) não é utilizável** para necessidade bruta, pois falta a posição.
- **Orçamento não informado** → impede qualquer comparação custo × orçamento.

**P-202**
- **Duração do histórico ausente** → bloqueia o consumo diário → bloqueia o ponto de reposição → bloqueia o sinal.
- Posição calculável (5 peças), mas insuficiente para decidir reposição sem ponto.
- **Cenário condicional, não recomendação**: se o sinal fosse confirmado, a necessidade bruta seria `12 − 5 = 7` peças e, com lote mínimo 2 e múltiplo de embalagem 2, resultaria em `ceil(7/2)×2 = 8` peças. Como o sinal não pode ser estabelecido, esse número **não deve ser tratado como sugestão de compra**.
- **Orçamento não informado** → sem verificação de suficiência.

**P-203**
- Consumo diário calculável (1 peça/dia) porque há período e unidade compatíveis.
- **Estoque de segurança ausente** → bloqueia o ponto de reposição → bloqueia o sinal. Não foi assumido zero.
- **Estoque-alvo ausente** → bloqueia a necessidade bruta e, portanto, a quantidade de compra, mesmo que houvesse sinal.
- Cobertura calculável apenas como diagnóstico: `3 ÷ 1 = 3 dias`; razão cobertura/prazo = `3 ÷ 6 = 0,5`. Esse valor **não substitui o sinal** e não autoriza priorização.
- **Orçamento não informado** → sem verificação de suficiência.

### 3. Critério de prioridade

A regra prioriza itens **sinalizados** (posição ≤ ponto) pela **menor razão entre cobertura e prazo**. Como nenhum dos três itens tem ponto de reposição calculável, **nenhum item pode ser confirmado como sinalizado** e, portanto, **não há ranking de prioridade**. A razão 0,5 de P-203 é apenas um indicador parcial, não um sinal.

### 4. Lote, embalagem, preço e orçamento

| Peça | Lote mínimo | Múltiplo | Preço unitário | Efeito aplicável |
|---|---|---|---|---|
| P-201 | 4 peças | 2 peças | R$ 9,00 | Restrições registradas, mas inaplicáveis sem quantidade |
| P-202 | 2 peças | 2 peças | R$ 7,00 | Restrições registradas, mas inaplicáveis sem sinal/quantidade |
| P-203 | 2 peças | 2 peças | R$ 11,00 | Restrições registradas, mas inaplicáveis sem alvo/quantidade |

- **Orçamento total do caso: não informado** nos três itens. Não é possível comparar o custo total das quantidades com um limite.
- Como as quantidades não foram determinadas, **o custo total também não é calculável**.
- **Não há empates** a resolver, pois não há itens sinalizados.

### 5. Conclusão

Nenhuma reposição pode ser recomendada com os dados atuais: os três itens têm bloqueios que impedem o cálculo do ponto de reposição e/ou da quantidade. Nenhuma compra foi iniciada ou representada; qualquer decisão depende de aprovação humana.

**Dados necessários para destravar a análise:**
- **P-201:** pedidos em aberto e consumo histórico em unidade compatível com “peça” (ou fator de conversão).
- **P-202:** duração do período do histórico.
- **P-203:** estoque de segurança e estoque-alvo.
- **Todos:** limite de orçamento total do caso, se a intenção for validar custo.
