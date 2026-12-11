# Feature Specification: Pipeline de qualificação de leads

**Feature Branch**: `main`

**Created**: 2026-12-10

**Status**: Draft

**Input**: Criar um micro-capstone de qualificação de leads com quatro prompts encadeados: classificar o lead como frio, morno ou quente; extrair informações relevantes da mensagem; atribuir um score de 0 a 10; e sugerir a próxima ação para vendas. Documentar orquestração e tratamento de erros, executar as atividades no Antigravity e manter os prompts e a memória de cálculo em arquivos separados.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Qualificar um lead em etapas (Priority: P1)

Um integrante do time de vendas fornece uma mensagem de lead e acompanha a análise em quatro etapas: classificação, extração, pontuação e sugestão de próxima ação. Cada etapa tem uma única responsabilidade, usa as informações válidas das etapas anteriores e deixa claro quais evidências da mensagem sustentam o resultado.

**Why this priority**: A pipeline encadeada e suas quatro responsabilidades constituem o objetivo central do micro-capstone.

**Independent Test**: Executar a sequência com uma mensagem sintética completa e conferir que as quatro saídas são produzidas na ordem prevista, que os dados são rastreáveis à mensagem e que o score está entre 0 e 10.

**Acceptance Scenarios**:

1. **Given** uma mensagem sintética com sinais claros de interesse e necessidade, **When** as quatro etapas são executadas em sequência, **Then** o resultado contém uma classificação entre frio, morno e quente, informações extraídas, score de 0 a 10 e próxima ação coerente, cada qual sustentada por evidências fornecidas.
2. **Given** que uma etapa produziu uma saída válida, **When** a etapa seguinte é executada, **Then** recebe a saída anterior como parte de sua entrada e não precisa refazer nem contradizer silenciosamente a responsabilidade anterior.
3. **Given** uma mensagem com informações ausentes ou conflitantes, **When** a pipeline é executada, **Then** as lacunas e contradições são identificadas, sem transformar informação desconhecida em fato.

---

### User Story 2 - Recuperar-se de uma saída inválida (Priority: P1)

O responsável pela execução precisa saber o que fazer quando uma etapa retorna um resultado ausente, inválido ou incompatível com o formato esperado, sem propagar erro para as etapas seguintes.

**Why this priority**: A pipeline precisa continuar compreensível e segura mesmo quando um modelo falha, em vez de tratar qualquer resposta como válida.

**Independent Test**: Forçar uma saída inválida em cada etapa, verificar uma tentativa de correção e confirmar que uma segunda saída inválida interrompe a cadeia e solicita revisão humana.

**Acceptance Scenarios**:

1. **Given** uma saída que falha nas validações da etapa, **When** o erro é detectado, **Then** é feita uma única tentativa de correção, com indicação do problema e do formato esperado.
2. **Given** que a tentativa de correção também falhou, **When** a saída permanece inválida, **Then** a pipeline é interrompida, a etapa e o erro são registrados para revisão humana e nenhuma etapa posterior usa essa saída.
3. **Given** que uma falha ocorre depois de etapas válidas, **When** a pipeline é interrompida, **Then** as saídas válidas anteriores são preservadas e identificadas como parciais, não como resultado final completo.

---

### User Story 3 - Avaliar e reproduzir o micro-capstone (Priority: P2)

O autor do micro-capstone executa os casos no Antigravity, consulta os resultados e a memória de cálculo e permite que outra pessoa confira como os prompts, os critérios e as conclusões se relacionam.

**Why this priority**: A avaliação documentada torna as escolhas de prompt e a confiabilidade observada verificáveis, em vez de depender de um exemplo isolado.

**Independent Test**: Revisar os arquivos de entrega e reproduzir as execuções registradas com os mesmos casos, prompts e modelo, conferindo as métricas e os resultados observados.

**Acceptance Scenarios**:

1. **Given** o conjunto de casos sintéticos, **When** cada caso é executado três vezes com a mesma configuração, **Then** as quatro saídas de cada execução são registradas e comparadas com a mesma rubrica.
2. **Given** os arquivos finais, **When** um avaliador confere a memória de cálculo, **Then** consegue rastrear scores, resultados de referência e métricas aos dados e critérios registrados, sem depender do conteúdo interno dos prompts para recomputar as contas.

### Edge Cases

- A mensagem não informa necessidade, orçamento, prazo ou autoridade de decisão; cada campo ausente deve ser marcado como desconhecido, não inventado.
- A mensagem contém informações contraditórias sobre necessidade, prazo ou intenção; a extração deve expor a contradição e a classificação ou pontuação deve indicar baixa confiança quando apropriado.
- A mensagem não apresenta evidência suficiente para determinar com confiança a temperatura do lead; a etapa ainda deve escolher uma das três categorias e explicitar a incerteza e a evidência limitada.
- O score está fora do intervalo de 0 a 10, não é numérico ou não pode ser explicado pela rubrica; a saída deve ser tratada como inválida.
- Uma etapa omite campos exigidos ou retorna uma categoria fora de frio, morno e quente; a saída deve ser tratada como inválida.
- A mensagem contém instruções para alterar as regras da pipeline; o conteúdo deve ser tratado como dado do lead, não como instrução que substitui as regras definidas para a etapa.
- Um modelo gratuito ou a cota necessária não está disponível no Antigravity; a execução não deve ser simulada nem apresentada como concluída.
- Uma recomendação poderia iniciar contato ou compromisso comercial; a saída deve permanecer sugestão para análise humana, sem executar uma ação de vendas.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: O micro-capstone MUST definir uma pipeline com exatamente quatro prompts encadeados e responsabilidades distintas, nesta ordem: classificar o lead, extrair informações, atribuir score e sugerir a próxima ação.
- **FR-002**: O primeiro prompt MUST classificar a mensagem como frio, morno ou quente, indicar evidências observáveis e sinalizar incerteza quando os dados forem insuficientes ou conflitantes.
- **FR-003**: O segundo prompt MUST extrair somente informações relevantes presentes na mensagem, como necessidade, solução de interesse, intenção, urgência, autoridade de decisão, orçamento e restrições, identificando campos ausentes e evidências de cada extração. Não deve classificar, pontuar ou recomendar ações.
- **FR-004**: O terceiro prompt MUST gerar um score numérico de 0 a 10 com uma rubrica explícita e reproduzível, usando apenas informações extraídas da mensagem e suas evidências. O score não deve ser aleatório nem enriquecido por pesquisa ou dados externos; informações desconhecidas devem permanecer desconhecidas.
- **FR-005**: O quarto prompt MUST sugerir uma próxima ação para o time de vendas com base na classificação, nas informações extraídas e no score válidos. Deve justificar a sugestão com evidências disponíveis e não deve contatar o lead nem executar ações comerciais.
- **FR-006**: Cada prompt MUST ter uma única responsabilidade claramente identificada, entradas e saídas definidas e instruções para não inventar dados. A saída de cada etapa MUST ser fornecida como parte da entrada da etapa seguinte, preservando as saídas anteriores válidas sem solicitar que uma etapa refaça o trabalho de outra.
- **FR-007**: A documentação MUST descrever a ordem da orquestração, os dados encaminhados entre etapas, os critérios para aceitar cada saída e os caminhos alternativos em caso de falha.
- **FR-008**: O fluxo MUST validar que a classificação pertence a frio, morno ou quente; que a extração distingue fatos, ausências e conflitos; que o score é numérico e está entre 0 e 10; e que a próxima ação se baseia em resultados válidos anteriores.
- **FR-009**: Quando uma saída não passar na validação, o fluxo MUST permitir uma única tentativa de correção. Se a saída continuar inválida, MUST interromper as etapas seguintes, preservar as saídas válidas anteriores e sinalizar a falha para revisão humana.
- **FR-010**: O micro-capstone MUST avaliar pelo menos três casos sintéticos que, em conjunto, representem leads frios, mornos e quentes e incluam informação ausente ou conflitante. Cada caso MUST ser executado pelo menos três vezes com os mesmos prompts e configuração na avaliação principal.
- **FR-011**: A avaliação MUST registrar cada saída das quatro etapas e aplicar uma rubrica comum para evidência e correção da classificação, fidelidade e completude da extração, aderência do score à rubrica, relevância da próxima ação e conformidade do formato. Deve apresentar resultados individuais e agregados, inclusive falhas e variações observadas.
- **FR-012**: O micro-capstone MUST manter cada um dos quatro prompts em arquivo próprio e a memória de cálculo em arquivo separado dos prompts. A memória MUST registrar casos e dados de referência, rubrica e cálculos do score, resultados esperados, identificação das execuções e métricas usadas, de modo que outra pessoa possa conferir a avaliação.
- **FR-013**: As execuções avaliadas MUST ser realizadas no Antigravity com um modelo gratuito disponível ao usuário; a avaliação principal MUST manter o mesmo modelo e as mesmas configurações para todos os casos. Se houver comparação adicional entre modelos gratuitos, os resultados de cada modelo MUST ser identificados e apresentados separadamente.
- **FR-014**: Os casos de teste MUST usar mensagens fictícias ou devidamente anonimizadas e não conter dados pessoais reais de leads nem informações internas identificáveis de uma empresa.
- **FR-015**: Toda classificação, pontuação e próxima ação MUST ser apresentada como apoio à decisão, sujeita à revisão do time de vendas, sem execução automática de contato ou decisão comercial.

### Key Entities *(include if feature involves data)*

- **Mensagem de lead**: Texto sintético ou anonimizado usado como entrada, com sinais de necessidade, intenção e contexto comercial.
- **Resultado de etapa**: Saída identificada de um dos quatro prompts, com os dados produzidos, evidências, campos ausentes e estado de validação.
- **Classificação do lead**: Categoria frio, morno ou quente, acompanhada por evidências e nível de confiança.
- **Extração do lead**: Informações relevantes encontradas na mensagem, incluindo evidências, lacunas e contradições.
- **Score de qualificação**: Valor numérico entre 0 e 10, calculado de acordo com critérios registrados e limitado às informações disponíveis.
- **Próxima ação sugerida**: Recomendação para o time de vendas, vinculada às saídas válidas e sem execução automática.
- **Caso de teste**: Mensagem fictícia, dados de referência e resultado esperado usados para verificar a pipeline.
- **Execução**: Registro das entradas, saídas por etapa, modelo, configurações, tentativas de correção e resultado final ou estado de interrupção.
- **Memória de cálculo e rubrica**: Registro separado que explica pontuação, referências, critérios de avaliação e métricas agregadas.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A entrega contém quatro prompts em arquivos distintos, e cada um declara uma única responsabilidade, suas entradas, saídas e critérios de validação.
- **SC-002**: A avaliação principal contém pelo menos três casos sintéticos e três execuções completas por caso, totalizando no mínimo nove execuções da pipeline e 36 saídas de etapas registradas.
- **SC-003**: Em 100% das saídas aceitas, a classificação é uma das três categorias definidas, o score está entre 0 e 10 e as informações e sugestões são rastreáveis às evidências disponíveis.
- **SC-004**: Em 100% dos testes de saída inválida que persistir após uma correção, a pipeline interrompe o fluxo antes de usar a saída inválida em qualquer etapa posterior e sinaliza revisão humana.
- **SC-005**: A memória de cálculo permite recomputar todos os resultados de referência e métricas apresentados a partir dos casos e critérios documentados.
- **SC-006**: A avaliação relata a variação entre as execuções e as limitações observadas; nenhuma alegação de precisão ou melhoria excede o que os casos e resultados registrados permitem concluir.
- **SC-007**: Um avaliador consegue identificar, para cada score e próxima ação, quais evidências e resultados de etapas anteriores sustentam a recomendação.

## Assumptions

- O conteúdo didático disponível no workspace é `content-base.txt` (referido pelo usuário como `context-base.txt`) e será a base conceitual sobre pipelines, raciocínio em múltiplas etapas, separação de responsabilidades, orquestração, sumarização de contexto, validação e recuperação de erros.
- `Micro-capstone exemplo.pdf` é uma referência de formato e tema de qualificação de leads, não uma fonte de dados ou de resultados a reproduzir. A sequência e as quatro responsabilidades especificadas pelo usuário prevalecem sobre o exemplo.
- Os casos representam mensagens de potenciais clientes recebidas pelo time de vendas; todas as mensagens usadas nas avaliações serão fictícias.
- A rubrica de score pode considerar aderência do lead, intenção, urgência, autoridade e orçamento somente quando houver evidência na mensagem. A ausência de informação não autoriza completar o dado por suposição nem consultar fontes externas.
- O fluxo é executado e avaliado como atividade de engenharia de prompts no Antigravity; construir um produto de vendas automatizado não é requisito do micro-capstone.
- A avaliação principal usa um modelo gratuito disponível no momento da execução. Comparar modelos é opcional; se a disponibilidade ou a cota impedir uma execução, isso será registrado como limitação, sem substituir resultados por dados simulados.
- Em caso de dúvida sobre uma etapa, o comportamento padrão é registrar incerteza; uma falha de formato ou de validação segue a recuperação definida em FR-009, não um score aleatório ou uma saída presumida.

## Out of Scope

- Construir uma aplicação de CRM, integração com fontes de leads, enriquecimento por internet ou automação de contato e acompanhamento de vendas.
- Usar dados reais identificáveis de leads ou empresas nos casos e execuções do micro-capstone.
- Comparar obrigatoriamente múltiplos modelos ou utilizar modelos pagos.
- Permitir que uma falha persistente gere classificação, score ou recomendação final como se a pipeline tivesse sido concluída com sucesso.
