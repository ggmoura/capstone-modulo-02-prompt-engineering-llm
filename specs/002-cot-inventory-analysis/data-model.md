# Data Model: Comparação de prompts para reposição de estoque

Este projeto não persiste dados em banco de dados. As entidades abaixo são registros documentais em arquivos Markdown; os casos e resultados são sintéticos.

## Entidades

### Problema de negócio

Justifica a decisão de priorizar a reposição de peças de uma oficina e delimita a análise a apoio decisório, sem compras reais.

| Campo | Descrição | Validação |
|---|---|---|
| `contexto` | Tipo de operação e decisão a apoiar | Não identificar empresa ou cliente real |
| `objetivo` | Reduzir atrasos sem compras sem sustentação | Deve corresponder à especificação |
| `limites` | Decisões e integrações fora do escopo | Nenhum prompt inicia uma compra |

### Caso de avaliação

Um arquivo por cenário, com identificador estável e dados de um ou mais itens.

| Campo | Descrição | Validação |
|---|---|---|
| `case_id` | Identificador do cenário | Único e usado nos nomes das execuções |
| `scenario_type` | Completo, dados ausentes/conflitantes ou restrição | Deve cobrir os três tipos exigidos |
| `item_id` | Código sintético da peça | Único dentro do caso; não usar identificação real |
| `unit` | Unidade comum para quantidades | Compatível entre consumo, estoque e pedidos |
| `historical_usage_qty` | Quantidade consumida no histórico | Não negativa |
| `history_days` | Duração do histórico de consumo | Positiva; obrigatória para calcular uso diário |
| `on_hand_qty` | Estoque atual | Não negativo |
| `on_order_qty` | Quantidade em pedidos abertos | Não negativa; omissão deve ser explicitada |
| `backorder_qty` | Quantidade pendente não atendida | Não negativa; omissão deve ser explicitada |
| `lead_time_days` | Prazo de reposição | Positivo e na mesma base temporal do uso diário |
| `safety_stock_qty` | Estoque de segurança da política do caso | Não negativo; não inferir quando ausente |
| `target_stock_qty` | Estoque-alvo informado para reposição | Não negativo; sem ele não há quantidade de compra calculável |
| `minimum_order_qty` | Lote mínimo do fornecedor | Não negativo quando fornecido |
| `pack_multiple` | Múltiplo/tamanho de embalagem | Positivo quando fornecido |
| `unit_cost` | Preço unitário | Não negativo quando fornecido; não substituir ausência por zero |
| `budget_limit` | Orçamento disponível no cenário | Não negativo quando fornecido |
| `other_constraints` | Criticidade ou regra operacional explicitamente dada | Nunca inferir do nome da peça |

### Versão de prompt

Um documento de prompt completo para uma abordagem da comparação.

| Campo | Descrição | Validação |
|---|---|---|
| `prompt_id` | `simples`, `cot` ou `decomposicao` | Um arquivo independente por abordagem |
| `technique` | Técnica avaliada | Alinhada à especificação |
| `prompt_text` | Instruções completas para o modelo | Mesma decisão, dados e salvaguardas comuns |
| `version` | Identificador de revisão do texto | Registrar mudanças durante a execução |

### Execução

Uma chamada independente do Antigravity e sua resposta bruta.

| Campo | Descrição | Validação |
|---|---|---|
| `run_id` | Caso + prompt + número de repetição | Único; ao menos r1, r2 e r3 por combinação |
| `case_id` | Caso enviado ao modelo | Deve apontar para um caso documentado |
| `prompt_id` | Versão anexada | Deve apontar para um prompt documentado |
| `model_id` | Identificador do modelo usado pelo Antigravity CLI | Igual em todas as execuções da comparação principal |
| `settings` | Plano, effort, flags do CLI e configuração do workspace temporário | Manter constantes e registrar |
| `raw_output_path` | Caminho para resposta completa | Não editar para melhorar a pontuação |
| `run_timestamp` | Data/hora local de execução | Identificar quando a resposta foi produzida |

### Memória de cálculo

Registra a referência independente usada para conferir respostas e os resultados da comparação.

| Campo | Descrição | Validação |
|---|---|---|
| `reference_inputs` | Valores sintéticos de entrada por caso/item | Reconciliáveis com o arquivo do caso |
| `formula_rules` | Fórmulas, unidades e limites | Declarados antes da pontuação |
| `expected_results` | Valores de referência calculados | Recomputáveis a partir das entradas |
| `rubric` | Critérios e escala comuns | Idênticos para todas as versões |
| `run_scores` | Pontuação por saída e critério | Todas as saídas usadas na comparação avaliadas |
| `aggregate_metrics` | Contagens, proporções e concordância | Derivadas das pontuações individuais |

## Regras de cálculo

Usar sempre unidades compatíveis. Se qualquer entrada necessária estiver ausente, conflitante ou inválida, registrar a lacuna e não apresentar o resultado dependente como certo.

1. `consumo_medio_diario = historical_usage_qty / history_days`.
2. `posicao_de_estoque = on_hand_qty + on_order_qty - backorder_qty`.
3. `ponto_de_reposicao = consumo_medio_diario × lead_time_days + safety_stock_qty`.
4. `sinal_de_reposicao = posicao_de_estoque <= ponto_de_reposicao`.
5. Se o sinal for verdadeiro e houver estoque-alvo: `necessidade_bruta = max(0, target_stock_qty - posicao_de_estoque)`.
6. Se `necessidade_bruta > 0` e lote mínimo/múltiplo estiverem disponíveis, arredondar para cima até satisfazer ambos. Para múltiplo `p`: `quantidade_sugerida = ceil(max(necessidade_bruta, minimum_order_qty) / p) × p`.
7. `dias_de_cobertura = posicao_de_estoque / consumo_medio_diario`, somente quando o consumo médio for positivo.
8. Se preço e orçamento estiverem disponíveis, `custo_estimado = quantidade_sugerida × unit_cost`; se ultrapassar orçamento, reportar a incompatibilidade. Não alocar um orçamento limitado entre itens sem política explícita.

Essas regras são uma referência determinística para a avaliação acadêmica, não substituem a política de estoque de uma oficina.

## Relações e ciclo de avaliação

- Um caso contém um ou mais itens.
- Cada versão de prompt é executada em cada caso pelo menos três vezes.
- Cada execução aponta para exatamente um caso e uma versão de prompt.
- Cada execução tem uma resposta bruta e uma avaliação pela rubrica.
- A memória de cálculo contém resultados esperados por caso e métricas agregadas por versão.
- Ciclo documental: preparar caso e referência → executar prompts em sessões independentes → preservar saídas → pontuar cada saída → calcular agregados e relatar limitações.
