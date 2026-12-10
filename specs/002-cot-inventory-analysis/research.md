# Research: Comparação de prompts para reposição de estoque

## Decisões

### D1. Referência para o ponto de reposição

**Decision**: Usar `ponto_de_reposicao = consumo_medio_diario × prazo_de_reposicao + estoque_de_seguranca`.

**Rationale**: A orientação pública da Shopify apresenta o ponto de reposição como demanda durante o prazo de reposição acrescida do estoque de segurança, e explica que a taxa de consumo deve ser expressa em uma unidade temporal compatível com o prazo. Isso fornece uma regra simples, verificável e adequada aos casos sintéticos do micro-capstone.

**Aplicação e limites**:

- Calcular consumo médio diário somente quando quantidade consumida e duração do histórico forem informadas em unidades compatíveis.
- O estoque de segurança será um valor de entrada do caso. Não o derivar quando os dados necessários para uma política estatística, como variabilidade de demanda e nível de serviço, não estiverem definidos.
- Se o estoque de segurança estiver ausente, não o tratar silenciosamente como zero; marcar o ponto de reposição como incompleto.
- O sinal de reposição será acionado quando a posição de estoque for menor ou igual ao ponto de reposição.

**Alternatives considered**: Estimar estatisticamente o estoque de segurança ou criar uma previsão de demanda. Rejeitadas para este experimento porque exigiriam escolhas adicionais de nível de serviço, variabilidade, sazonalidade e método de previsão, dificultando a comparação isolada entre prompts.

### D2. Posição de estoque e quantidade sugerida

**Decision**: Definir para o experimento `posição_de_estoque = estoque_atual + pedidos_em_aberto - pedidos_pendentes`. Quando houver sinal de reposição, calcular a necessidade bruta como `máximo(0, estoque_alvo - posição_de_estoque)`. Se quantidade positiva e restrições forem fornecidas, arredondar para cima até satisfazer o lote mínimo e o múltiplo de embalagem.

**Rationale**: A regra torna os cálculos de cada item auditáveis e usa campos que a especificação prevê. O estoque-alvo é uma política informada no caso, não uma estimativa do modelo. As fórmulas de quantidade e arredondamento são convenções explícitas deste experimento, não uma afirmação de quantidade ótima para qualquer negócio.

**Aplicação e limites**:

- `posição_de_estoque = estoque_atual + pedidos_em_aberto - pedidos_pendentes`, com todas as quantidades na mesma unidade.
- `necessidade_bruta = máximo(0, estoque_alvo - posição_de_estoque)`.
- Se a necessidade for positiva e o tamanho de embalagem for `p`, a quantidade ajustada será `teto(máximo(necessidade_bruta, lote_mínimo) / p) × p`. Se não houver restrição de lote ou embalagem, manter a necessidade bruta, respeitando a unidade discreta do item.
- Se o estoque-alvo estiver ausente, pode-se reportar o sinal de reposição quando os dados permitirem, mas não inventar quantidade.
- Preço ou orçamento ausente não equivale a zero. Se o limite de orçamento impedir todas as compras e não houver regra de alocação definida, reportar a restrição e não inventar uma distribuição do orçamento.

**Alternatives considered**: Quantidade econômica de pedido (EOQ), previsão para um horizonte futuro ou nível máximo derivado automaticamente. Rejeitadas por exigir custos de pedido/armazenagem, previsões ou políticas adicionais que não são necessárias para a comparação acadêmica. A regra adotada é intencionalmente simples e limitada aos casos definidos.

### D3. Prioridade e empate

**Decision**: Mostrar a posição de estoque, o ponto de reposição e dias de cobertura (`posição_de_estoque / consumo_médio_diário`) quando calculáveis. Classificar itens abaixo ou no ponto de reposição como candidatos à reposição; entre eles, destacar primeiro os que têm menos dias de cobertura em relação ao prazo do fornecedor. Declarar empate quando os dados não sustentarem uma ordenação adicional.

**Rationale**: A comparação precisa avaliar se os prompts sustentam a priorização com dados observáveis. A regra mede exposição a falta durante o prazo sem alegar que custos, impacto operacional ou criticidade foram informados quando não foram.

**Alternatives considered**: Priorizar por preço, criticidade ou impacto em ordens de serviço. Esses fatores só serão usados quando constarem explicitamente no caso; não serão inferidos a partir do nome da peça.

### D4. Comparação experimental

**Decision**: Comparar as três versões previstas pela especificação — simples, Chain of Thought e decomposição — nos mesmos três ou mais casos. Executar cada combinação três vezes em processos independentes do Antigravity CLI, mantendo modelo, configurações e dados; mínimo de 27 saídas.

**Rationale**: Esse desenho cumpre FR-002, FR-003 e FR-009 a FR-013, reduzindo diferenças não atribuíveis ao prompt. O material didático do módulo fundamenta a seleção de Chain of Thought e decomposição. O exemplo PDF é referência de apresentação, não um dataset ou resultado a reproduzir.

**Alternatives considered**: Adicionar Few-Shot, self-consistency, ReAct, Meta Prompt ou vários modelos. Não adotados na comparação principal para manter três abordagens e isolar a variável do prompt; a especificação permite comparação de modelos como atividade opcional, não necessária.

### D5. Avaliação e estabilidade

**Decision**: Aplicar a cada saída a mesma rubrica, com os cinco critérios da especificação: correção numérica, fidelidade aos dados, completude, respeito às restrições e clareza da recomendação. Usar escala comum `0 = incorreto/ausente`, `1 = parcial ou ambíguo`, `2 = correto e sustentado`; manter as pontuações por execução e também agregadas. Medir estabilidade pela concordância das três repetições em decisões-chave que tenham resposta de referência.

**Rationale**: Uma escala ordinal simples é reprodutível, permite resultados desfavoráveis e não mascara diferenças entre casos. A memória de cálculo deve definir as respostas de referência antes de pontuar as saídas.

**Alternatives considered**: Uma pontuação subjetiva única ou comparar apenas a melhor resposta de cada prompt. Rejeitadas porque ocultariam variação entre repetições e dificultariam a auditoria.

### D6. Execução no Antigravity

**Decision**: Usar o Google Antigravity CLI (`agy.exe`) com o modelo `gemini-4-hydrogen-medium`, disponível na conta gratuita verificada. Cada repetição será um processo `agy --print` independente; executá-lo com `--mode plan --sandbox` em uma pasta temporária fora do repositório e esforço `medium`.

**Rationale**: O usuário esclareceu que OpenCode não é um requisito e informou que a CLI do Antigravity está instalada. A CLI usa o plano Individual gratuito e expôs `gemini-4-hydrogen-medium` no catálogo; uma pasta scratch temporária e o modo `plan` com sandbox evitam que a chamada use arquivos ou altere o repositório. A cota é limitada e renovada semanalmente, então a execução pode ser pausada e retomada sem mudar modelo, configurações ou entradas.

**Alternatives considered**: Usar modelos distintos entre prompts ou um modelo pago. Rejeitados para a comparação principal por confundirem o efeito da técnica com o efeito do modelo e contrariar o limite de custo adotado.

### D7. Isolamento das conversas do modelo

**Decision**: Iniciar cada execução em um processo `agy --print` novo, com CWD em uma pasta scratch temporária que não contém o repositório, `--mode plan --sandbox` e a mesma instrução de não usar ferramentas em todas as mensagens.

**Rationale**: A tarefa é apenas análise textual de casos sintéticos. O scratch evita contexto do repositório e o processo novo evita histórico anterior; modo plan e sandbox reduzem o risco de ações de agente alterarem arquivos da entrega.

**Alternatives considered**: Executar a CLI com o repositório como diretório de trabalho ou permitir alteração de arquivos. Rejeitadas por introduzirem contexto e capacidades diferentes entre execuções.

## Sources

- Shopify, [Reorder Point Formula: A Retailer’s Guide](https://www.shopify.com/blog/reorder-point) — referência para demanda durante o prazo de reposição acrescida do estoque de segurança.
- Shopify, [Safety Stock: What It Is and How to Calculate It](https://www.shopify.com/blog/safety-stock) — contexto para o papel do estoque de segurança e a dependência dos dados e da política escolhida.
- `content-base.txt` — material didático local que fundamenta as técnicas de prompt do experimento.
- `requirement.txt` — enunciado local da atividade.
- `Micro-capstone exemplo (1).pdf` — referência local de apresentação; não utilizado como fonte de dados ou resultado.
- Google Antigravity, [preços](https://antigravity.google/pricing/) e [seletor de modelos](https://antigravity.google/docs/models): plano Individual sem custo, cota base renovada semanalmente e Gemini 4 Hydrogen disponível no Free.
- Google Antigravity, [guia de início](https://antigravity.google/docs/getting-started/), [referência da CLI](https://antigravity.google/docs/cli/reference), [modelos](https://antigravity.google/docs/models) e [sandbox](https://antigravity.google/docs/sandbox): execução `agy --print`, `gemini-4-hydrogen-medium`, modo plan e isolamento de ferramentas.
- Verificação local em 2026-12-10: CLI `agy.exe` funcional, modelo `gemini-4-hydrogen-medium` listado e uso semanal em 100% restante antes das execuções.
