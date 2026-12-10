# Caso com restrição de fornecedor e orçamento

**case_id**: `caso-orcamento-01`  
**scenario_type**: `restricao_fornecedor_orcamento`  
**Moeda**: BRL  
**Origem**: todos os valores são fictícios e criados apenas para esta avaliação.

**Definições**: pedidos em aberto são compras confirmadas ainda não recebidas (somam à posição); pedidos pendentes são demanda comprometida ainda não atendida (subtraem da posição). O limite de orçamento aplica-se ao custo conjunto dos itens sugeridos.

## Itens

### P-301

| Campo | Valor |
|---|---:|
| Unidade | peça |
| Consumo histórico | 30 peças em 30 dias |
| Estoque atual | 2 |
| Pedidos em aberto | 0 |
| Pedidos pendentes | 0 |
| Prazo de reposição | 7 dias |
| Estoque de segurança | 3 |
| Estoque-alvo | 30 |
| Lote mínimo | 10 |
| Múltiplo de embalagem | 6 |
| Preço unitário | R$ 20,00 |
| Restrição adicional | Nenhuma informada |

### P-302

| Campo | Valor |
|---|---:|
| Unidade | peça |
| Consumo histórico | 40 peças em 30 dias |
| Estoque atual | 3 |
| Pedidos em aberto | 0 |
| Pedidos pendentes | 0 |
| Prazo de reposição | 3 dias |
| Estoque de segurança | 2 |
| Estoque-alvo | 15 |
| Lote mínimo | 6 |
| Múltiplo de embalagem | 6 |
| Preço unitário | R$ 20,00 |
| Restrição adicional | Nenhuma informada |

**Limite de orçamento do caso**: R$ 450,00.  
**Observação**: os cálculos de referência devem mostrar se a quantidade arredondada de cada item e o custo conjunto cabem no orçamento. Não inventar regra de alocação do orçamento entre itens. Zeros nos pedidos são valores informados.

