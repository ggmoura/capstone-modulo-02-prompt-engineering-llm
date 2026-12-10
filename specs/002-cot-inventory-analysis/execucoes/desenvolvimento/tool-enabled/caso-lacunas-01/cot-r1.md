## Aplicação ao caso `caso-lacunas-01`

**Premissas usadas:** dados ausentes não foram tratados como zero; não foi criado fator de conversão entre kg e peça; não foi assumido período de 30 dias para P-202; estoque de segurança e estoque-alvo ausentes não foram inferidos.

### Tabela de análise

| Peça | Lacuna ou conflito | Posição | Consumo diário | Ponto de reposição | Cobertura | Estado/prioridade | Quantidade sugerida | Lote, embalagem, preço e orçamento |
|---|---|---:|---|---|---|---|---|---|
| **P-201** | Pedidos em aberto ausentes; histórico em **kg** para item em **peça** | **Indeterminada**: `4 + ? − 0` | Não calculável: `30 kg / 30 dias` não é convertível para peças | Não calculável | Não calculável | Bloqueado; prioridade não determinável | **Nenhuma** | Lote mínimo 4 e múltiplo 2 não aplicáveis sem quantidade; preço R$ 9,00/peça; orçamento não informado |
| **P-202** | Duração do histórico ausente | **5 peças**: `5 + 0 − 0` | Não calculável: 20 peças sem período | Não calculável | Não calculável | Sem sinal calculável; prioridade não atribuída | **Nenhuma** | Lote mínimo 2 e múltiplo 2 não aplicáveis sem quantidade; preço R$ 7,00/peça; orçamento não informado |
| **P-203** | Estoque de segurança e estoque-alvo ausentes | **3 peças**: `3 + 0 − 0` | **1 peça/dia**: `30 / 30` | Não calculável: `1 × 6 + segurança ausente` | **3 dias**: `3 / 1` | Atenção operacional: cobertura de 3 dias é menor que o prazo de 6 dias, mas o sinal formal e a prioridade não são determináveis | **Nenhuma** | Lote mínimo 2 e múltiplo 2 não aplicáveis sem quantidade; preço R$ 11,00/peça; orçamento não informado |

### Dependências afetadas por cada lacuna ou conflito

- **P-201 — pedidos em aberto ausentes:** impede o cálculo da posição, do sinal, da necessidade até o alvo, da quantidade, da cobertura e do custo total.
- **P-201 — histórico em kg para item em peça:** impede o consumo médio diário, o ponto de reposição, o sinal, a cobertura, a prioridade e a quantidade. Não há fator de conversão informado.
- **P-202 — período do histórico ausente:** impede o consumo médio diário, o ponto de reposição, o sinal, a cobertura, a prioridade e a quantidade. A posição, isoladamente, é calculável.
- **P-203 — estoque de segurança ausente:** impede o ponto de reposição, o sinal e a prioridade.
- **P-203 — estoque-alvo ausente:** impede a necessidade bruta e a quantidade de compra; consequentemente, lote mínimo e múltiplo de embalagem não podem ser aplicados.
- **Orçamento não informado em todos os itens:** impede comparação entre custo total e limite orçamentário. Além disso, sem quantidade sugerida, o custo total também não é calculável.

### Conferência dos cálculos essenciais

- **P-201:** a posição não pode ser reduzida a 4 peças, pois há pedidos em aberto sem valor informado.
- **P-202:** a posição é exatamente 5 peças. A diferença nominal até o alvo seria `12 − 5 = 7 peças`, mas isso **não** foi tratado como necessidade confirmada nem como quantidade de compra, pois o sinal depende do consumo diário, que não pode ser calculado sem o período.
- **P-203:** o consumo diário é `30 / 30 = 1 peça/dia`; a cobertura é `3 / 1 = 3 dias`. O ponto de reposição não pode ser calculado sem o estoque de segurança, e a quantidade não pode ser calculada sem o estoque-alvo.

### Conclusão

Nenhuma peça pode ser priorizada formalmente pelas regras fornecidas, pois nenhum item possui sinal de reposição calculável. Não há quantidades de compra a sugerir, não há ranking entre itens e não há empates a resolver.

**P-203** apresenta o único indicador operacional objetivo — cobertura de 3 dias contra prazo de 6 dias —, mas permanece bloqueado por falta de estoque de segurança e estoque-alvo. Qualquer reposição depende de aprovação humana e da complementação dos dados ausentes; nenhuma compra foi iniciada ou representada.
