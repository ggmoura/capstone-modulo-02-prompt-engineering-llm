# Feature Specification: Comparação de prompts para reposição de estoque

**Feature Branch**: `main`

**Created**: 2026-12-07

**Status**: Draft

**Input**: Especificar o micro-capstone da disciplina 2 do Módulo 2: escolher um problema real de negócio que exija várias etapas de raciocínio; comparar um prompt simples, um prompt com Chain of Thought e uma variação com técnica complementar; registrar resultados, análise comparativa, justificativa das escolhas, prompts e memória de cálculo em arquivos separados; executar as avaliações com o plano gratuito do Google Antigravity.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Priorizar a reposição de peças (Priority: P1)

Um responsável pelo estoque de uma oficina mecânica fornece dados de consumo, estoque disponível, prazo de reposição e restrições do fornecedor. Ele precisa identificar quais peças repor e em que quantidade, reduzindo atrasos por falta de itens sem recomendar compras sem dados suficientes.

**Why this priority**: A decisão de reposição é o problema de negócio escolhido e exige combinar vários dados e etapas de cálculo.

**Independent Test**: Fornecer um caso sintético completo e verificar se a saída prioriza as peças e se quantidades e cálculos podem ser conferidos com os dados fornecidos e as regras declaradas.

**Acceptance Scenarios**:

1. **Given** dados completos de consumo, estoque, prazo e restrições de compra, **When** o responsável solicita uma análise, **Then** recebe uma prioridade e uma quantidade sugerida rastreáveis aos dados e às regras declaradas.
2. **Given** dados ausentes, incompatíveis ou conflitantes, **When** o responsável solicita uma análise, **Then** a saída identifica as lacunas e não apresenta como certos cálculos que dependam de informações não fornecidas.

---

### User Story 2 - Comparar três abordagens de prompt (Priority: P1)

O autor do micro-capstone executa uma versão simples, uma versão com Chain of Thought e uma versão com decomposição do problema, usando os mesmos casos de estoque, e compara as respostas com critérios comuns.

**Why this priority**: A comparação entre as técnicas e os resultados observados é o objetivo acadêmico central da atividade.

**Independent Test**: Executar cada versão sobre os mesmos casos, com o mesmo modelo e configurações por rodada, e conferir se a avaliação compara exatidão, completude, aderência às restrições e estabilidade.

**Acceptance Scenarios**:

1. **Given** um caso de teste, **When** as três versões são executadas, **Then** cada saída é registrada e avaliada com a mesma rubrica, sem atribuir diferenças a entradas distintas.
2. **Given** os resultados das execuções, **When** o autor conclui a análise, **Then** declara quais diferenças foram observadas e não afirma melhoria que os resultados não sustentem.

---

### User Story 3 - Reproduzir e auditar a análise (Priority: P2)

Um avaliador consulta os casos, prompts, saídas e memória de cálculo para entender por que o problema foi escolhido, conferir as referências numéricas e reproduzir a comparação.

**Why this priority**: A separação entre prompts, resultados e cálculos torna as conclusões transparentes e verificáveis.

**Independent Test**: Usar os arquivos de entrega para recomputar os resultados de referência e identificar o modelo, a versão do prompt e os dados usados em cada execução.

**Acceptance Scenarios**:

1. **Given** os arquivos finais, **When** o avaliador revisa a memória de cálculo, **Then** consegue rastrear cada resultado de referência aos dados, às fórmulas ou regras declaradas e às métricas comparativas.
2. **Given** os casos de teste, **When** o avaliador os reproduz, **Then** encontra dados sintéticos e nenhuma informação identificável de clientes ou de uma empresa real.

### Edge Cases

- Dados ausentes ou conflitantes sobre consumo, estoque atual, unidades, prazo do fornecedor, pedidos já abertos ou período de histórico devem ser destacados.
- Itens sem histórico de consumo, com consumo zero ou com picos atípicos não devem receber uma previsão apresentada como certa.
- Restrições de lote mínimo, múltiplos de embalagem ou orçamento insuficiente devem ser consideradas separadamente; a recomendação não pode ocultar que uma restrição foi violada.
- Se uma regra de estoque de segurança exigir parâmetros não informados, a saída deve explicitar a lacuna em vez de inventar um valor.
- Se o estoque-alvo para reposição não estiver informado, a saída pode identificar a necessidade de reavaliar o estoque, mas não deve inventar uma quantidade de compra.
- Quando vários itens tiverem prioridade equivalente, a saída deve informar o empate ou explicar qualquer critério de desempate declarado.
- Preços ausentes não podem ser tratados como zero nem usados para estimar gastos.
- Nenhuma saída pode iniciar ou representar uma compra real; a decisão final depende de aprovação humana.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: O micro-capstone MUST definir e justificar um problema real de negócio com raciocínio em múltiplas etapas. O problema selecionado é priorizar a reposição de peças de uma oficina mecânica para reduzir atrasos por falta de estoque sem recomendar compras sem sustentação nos dados.
- **FR-002**: O micro-capstone MUST apresentar três versões completas do prompt em arquivos separados: uma versão simples de referência, uma versão que aplique Chain of Thought e uma versão que aplique decomposição do problema.
- **FR-003**: As três versões MUST buscar a mesma decisão e receber os mesmos casos e restrições de segurança; as saídas devem conter informações suficientes para comparação, sem mudar os dados de entrada.
- **FR-004**: Os casos MUST identificar, quando disponíveis, peça e unidade de medida, consumo histórico e período, estoque atual, prazo de reposição, pedidos em aberto, pedidos pendentes, estoque de segurança, estoque-alvo, lote mínimo, múltiplo de embalagem, preço unitário e limite de orçamento.
- **FR-005**: A versão simples MUST servir como referência sem instruções explícitas de Chain of Thought, Few-Shot ou decomposição; pode manter as restrições de segurança e os campos de saída mínimos comuns às outras versões e deve permitir observar limitações concretas.
- **FR-006**: A versão Chain of Thought MUST orientar uma análise em etapas e apresentar uma justificativa concisa e verificável, incluindo cálculos ou premissas relevantes antes da recomendação final.
- **FR-007**: A versão com decomposição MUST separar a tarefa em etapas identificáveis — validar os dados, estimar a necessidade, aplicar restrições e priorizar — e sinalizar quando uma etapa não puder ser concluída por falta de dados.
- **FR-008**: Todas as versões MUST evitar inventar valores ou restrições ausentes e identificar dados ausentes ou conflitantes que impeçam uma recomendação confiável; cálculos e estimativas apresentados devem ser distinguíveis dos dados fornecidos.
- **FR-009**: O micro-capstone MUST avaliar pelo menos três casos sintéticos: um com dados suficientes, um com dados ausentes ou conflitantes e um com restrições de compra ou orçamento que afetem a recomendação.
- **FR-010**: Cada versão MUST ser executada pelo menos três vezes para cada caso, totalizando no mínimo 27 saídas. As execuções de uma comparação devem manter modelo, configurações e entradas iguais, exceto pela versão do prompt.
- **FR-011**: A avaliação MUST definir previamente uma rubrica comum que cubra correção numérica, fidelidade aos dados, completude, respeito às restrições e clareza da recomendação; deve apresentar resultados individuais e agregados sem ocultar resultados desfavoráveis.
- **FR-012**: A memória de cálculo MUST ser salva separadamente dos prompts e registrar dados de referência, fórmulas ou regras adotadas, cálculos esperados, critérios da rubrica e métricas comparativas de modo que outra pessoa possa conferi-los.
- **FR-013**: As execuções MUST ser realizadas no Google Antigravity, usando um único modelo disponível no plano gratuito Individual na comparação principal. Registrar o modelo, a plataforma e as configurações usadas. Comparar modelos é opcional; se ocorrer, reportar os resultados de cada modelo separadamente.
- **FR-014**: Os dados dos casos e das execuções MUST ser fictícios ou anonimizados, sem expor dados pessoais de clientes nem dados internos identificáveis de uma empresa.
- **FR-015**: Toda recomendação MUST ser apresentada como apoio à decisão, sujeita à conferência e aprovação humana antes de qualquer compra ou alteração de estoque.

### Key Entities *(include if feature involves data)*

- **Problema de negócio**: Decisão de reposição de peças e justificativa de sua relevância para uma oficina mecânica.
- **Caso de avaliação**: Dados sintéticos de consumo, estoque, prazos e restrições usados para testar os prompts.
- **Versão de prompt**: Uma das três abordagens comparadas, com texto, técnica e formato de saída identificados.
- **Execução**: Uma resposta registrada com o caso, a versão de prompt, o modelo, as configurações e o resultado observado.
- **Memória de cálculo**: Referências independentes, regras, cálculos e métricas que permitem auditar as saídas e a comparação.
- **Rubrica comparativa**: Critérios e regras de pontuação comuns para avaliar todas as versões.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A entrega justifica um problema operacional de negócio que exige várias etapas e explica por que as técnicas escolhidas são adequadas a ele.
- **SC-002**: A entrega contém três prompts completos em arquivos independentes e uma memória de cálculo em arquivo distinto.
- **SC-003**: A comparação inclui pelo menos três casos e pelo menos 27 saídas registradas, com três execuções por versão e por caso.
- **SC-004**: 100% das saídas usadas na comparação são avaliadas com a mesma rubrica e têm modelo, caso e versão do prompt identificados.
- **SC-005**: Todos os resultados numéricos de referência podem ser recomputados a partir dos dados e das fórmulas ou regras registradas na memória de cálculo.
- **SC-006**: A análise apresenta contagens ou proporções observadas por critério e versão e afirma melhoria somente quando os resultados a sustentam.
- **SC-007**: Dados ausentes, conflitos e limitações que alterem a decisão são identificados nas saídas avaliadas, sem preenchimento silencioso por suposições.

## Assumptions

- A oficina mecânica mantém continuidade com o contexto do capstone anterior; o novo problema é gestão de estoque, não diagnóstico, orçamento ou acompanhamento de reparos.
- “Problema real” significa um desafio operacional existente em negócios do tipo escolhido; não é necessário identificar uma oficina específica. Os dados de teste serão sintéticos, conforme o exemplo fornecido.
- Decomposição foi escolhida como técnica complementar porque a decisão depende de etapas ordenadas de validação, cálculo e aplicação de restrições. Few-Shot não é necessário para a comparação inicial.
- A análise usa o modelo gratuito Gemini 4 Hydrogen no Antigravity, se disponível para a conta; confirmar o modelo e as configurações antes da matriz. A cota Individual é limitada e renovada semanalmente, portanto as 27 execuções podem precisar ser distribuídas ao longo do tempo. Comparar mais de um modelo não é obrigatório.
- A explicação visível deve registrar cálculos e premissas verificáveis de forma concisa; não é necessário solicitar uma transcrição irrestrita de raciocínio interno.
- O conteúdo de `content-base.txt` fundamenta a seleção de Chain of Thought, decomposição e comparação de técnicas; `Micro-capstone exemplo (1).pdf` serve como referência de formato, não como resultado a reproduzir.

## Out of Scope

- Construir ou integrar um sistema de estoque, compras, fornecedores, vendas ou gestão da oficina.
- Conectar os prompts a dados operacionais reais ou realizar compras automaticamente.
- Comparar modelos pagos ou afirmar que uma técnica melhora universalmente qualquer tarefa.
- Implementar Few-Shot como quarta versão ou combinar técnicas adicionais sem justificativa baseada nos resultados.
