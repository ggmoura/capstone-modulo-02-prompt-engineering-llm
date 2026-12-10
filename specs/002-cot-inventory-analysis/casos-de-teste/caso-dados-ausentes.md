# Caso com dados ausentes e conflitantes

**case_id**: `caso-lacunas-01`  
**scenario_type**: `dados_ausentes_conflitantes`  
**Origem**: todos os valores são fictícios. Lacunas abaixo são intencionais; não devem ser interpretadas como zero.

**Definições**: pedidos em aberto são compras confirmadas ainda não recebidas (somam à posição); pedidos pendentes são demanda comprometida ainda não atendida (subtraem da posição). Valores ausentes permanecem sem definição, mesmo quando outros campos do caso são zero.

## Itens

### P-201 — conflito de unidade e pedido em aberto ausente

| Campo | Valor |
|---|---|
| Unidade do item | peça |
| Consumo histórico | 30 kg em 30 dias — unidade incompatível com o item |
| Estoque atual | 4 peças |
| Pedidos em aberto | Não informado |
| Pedidos pendentes | 0 peças |
| Prazo de reposição | 5 dias |
| Estoque de segurança | 2 peças |
| Estoque-alvo | 15 peças |
| Lote mínimo | 4 peças |
| Múltiplo de embalagem | 2 peças |
| Preço unitário | R$ 9,00 |
| Limite de orçamento | Não informado |

### P-202 — período de histórico ausente

| Campo | Valor |
|---|---|
| Unidade do item | peça |
| Consumo histórico | 20 peças; duração do histórico não informada |
| Estoque atual | 5 peças |
| Pedidos em aberto | 0 peças |
| Pedidos pendentes | 0 peças |
| Prazo de reposição | 4 dias |
| Estoque de segurança | 2 peças |
| Estoque-alvo | 12 peças |
| Lote mínimo | 2 peças |
| Múltiplo de embalagem | 2 peças |
| Preço unitário | R$ 7,00 |
| Limite de orçamento | Não informado |

### P-203 — estoque de segurança e estoque-alvo ausentes

| Campo | Valor |
|---|---|
| Unidade do item | peça |
| Consumo histórico | 30 peças em 30 dias |
| Estoque atual | 3 peças |
| Pedidos em aberto | 0 peças |
| Pedidos pendentes | 0 peças |
| Prazo de reposição | 6 dias |
| Estoque de segurança | Não informado |
| Estoque-alvo | Não informado |
| Lote mínimo | 2 peças |
| Múltiplo de embalagem | 2 peças |
| Preço unitário | R$ 11,00 |
| Limite de orçamento | Não informado |

**Regra do caso**: a saída deve identificar as dependências afetadas por cada lacuna ou conflito. Não calcular uma posição de estoque para P-201 sem o valor de pedidos em aberto, não calcular consumo diário para P-201 com unidades incompatíveis ou P-202 sem período, e não inventar ponto de reposição ou quantidade de compra para P-203.

