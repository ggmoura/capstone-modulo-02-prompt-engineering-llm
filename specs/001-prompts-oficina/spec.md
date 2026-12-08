# Feature Specification: Kit de prompts para oficina mecânica

**Feature Branch**: `001-prompts-oficina`

**Created**: 2026-12-07

**Status**: Draft

**Input**: Criar um micro-capstone de engenharia de prompts para análise de diagnósticos e orçamentos de uma oficina mecânica, acompanhamento de serviços e garantias de peças e serviços, e recomendações honestas de serviços adicionais que agreguem valor ao cliente. Comparar um prompt não estruturado com um estruturado, justificar as decisões de design, avaliar a variabilidade dos resultados e guardar os prompts e a memória de cálculo em arquivos separados.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Gerar diagnóstico e orçamento claros (Priority: P1)

Um consultor de serviços fornece os dados disponíveis do veículo, os sintomas, as verificações realizadas, as peças e os serviços propostos e seus valores. O prompt estruturado orienta a geração de um relatório de diagnóstico e de um orçamento itemizado, distinguindo fatos fornecidos, hipóteses e informações que ainda precisam ser confirmadas.

**Why this priority**: Diagnóstico e orçamento são o núcleo do caso real e permitem avaliar diretamente se a estrutura do prompt melhora a clareza e a consistência.

**Independent Test**: Usar um conjunto representativo de dados de veículo e serviço e verificar se o resultado apresenta diagnóstico devidamente qualificado, itens e valores fornecidos, totais conferíveis e lacunas de informação explícitas.

**Acceptance Scenarios**:

1. **Given** dados completos de uma avaliação, **When** o usuário aplica o prompt estruturado, **Then** recebe um relatório com diagnóstico ou hipóteses claramente identificados e um orçamento itemizado com os valores e totais rastreáveis aos dados fornecidos.
2. **Given** dados incompletos ou contraditórios, **When** o usuário aplica o prompt estruturado, **Then** o resultado aponta o que falta ou diverge e não inventa diagnóstico, preço, prazo ou condição de garantia.

---

### User Story 2 - Acompanhar serviços e garantias (Priority: P2)

Um consultor registra o serviço executado e consulta um resumo para o cliente que identifica o que foi concluído, o que permanece pendente e as condições e os prazos de garantia informados para peças e serviços.

**Why this priority**: O acompanhamento dá continuidade ao orçamento aprovado e ajuda a oficina e o cliente a entenderem os serviços realizados e as garantias correspondentes.

**Independent Test**: Fornecer um registro com serviços concluídos e pendentes, uma peça e um serviço com garantias diferentes, e confirmar que o resumo preserva cada estado, prazo e condição sem misturar as garantias.

**Acceptance Scenarios**:

1. **Given** um registro com serviços concluídos e pendentes e condições de garantia distintas para peça e mão de obra, **When** o resumo é gerado, **Then** cada serviço, estado e garantia é apresentado separadamente conforme os dados de entrada.
2. **Given** que o prazo ou a condição de garantia não foi informado, **When** o acompanhamento é gerado, **Then** a informação aparece como não informada, sem prazo presumido.

---

### User Story 3 - Recomendar somente serviços que agreguem valor (Priority: P2)

Um consultor avalia se há serviços adicionais pertinentes à condição observada e às informações do veículo. O resultado explica o benefício e a evidência para cada recomendação, sem transformar a recomendação em venda automática ou sugerir trabalho sem justificativa.

**Why this priority**: A confiança do cliente depende de distinguir necessidades comprovadas de oportunidades sem evidência; recomendações devem priorizar o benefício do cliente.

**Independent Test**: Comparar uma situação com evidência para serviço adicional e outra sem evidência; confirmar que somente a primeira gera uma recomendação fundamentada e que ambas deixam claro quando não há serviço adicional indicado.

**Acceptance Scenarios**:

1. **Given** uma constatação fornecida que sustenta um serviço adicional, **When** o prompt é aplicado, **Then** a recomendação cita a constatação e explica o benefício ao cliente, indicando preço e urgência somente quando esses dados forem fornecidos.
2. **Given** nenhuma constatação que sustente serviços adicionais, **When** o prompt é aplicado, **Then** o resultado não inventa problemas, não cria recomendações para elevar o valor do orçamento e informa que não há serviço adicional justificado pelos dados apresentados.

---

### User Story 4 - Avaliar e reutilizar os prompts (Priority: P1)

O autor do micro-capstone compara um prompt não estruturado e um estruturado usando os mesmos casos de teste, explica as escolhas de design e mantém os prompts e a memória de cálculo em arquivos separados para revisão e reutilização.

**Why this priority**: A comparação documentada e reproduzível é o objetivo acadêmico central do micro-capstone e demonstra o valor da engenharia de prompts para além de uma resposta isolada.

**Independent Test**: Revisar os arquivos de entrega e executar ambos os prompts com os mesmos dados em três casos representativos; confirmar que os resultados, critérios de comparação, contagens e justificativas podem ser conferidos.

**Acceptance Scenarios**:

1. **Given** um caso de teste, **When** os prompts não estruturado e estruturado são executados com os mesmos dados, **Then** a comparação apresenta exemplos lado a lado e avalia qualidade e consistência com os mesmos critérios.
2. **Given** os arquivos finais do micro-capstone, **When** outro usuário consulta o material, **Then** encontra a instrução, o contexto, os dados e o formato de saída identificados explicitamente no prompt estruturado, a justificativa do papel escolhido e os prompts separados da memória de cálculo.
3. **Given** que o autor executará os testes de prompt, **When** realiza as execuções avaliadas, **Then** usa o OpenCode instalado e, se comparar modelos, limita a comparação a modelos gratuitos disponíveis nele.

### Edge Cases

- Dados de preço, mão de obra, quilometragem, data, estado do serviço ou garantia ausentes devem ser marcados como não informados, nunca tratados como zero ou preenchidos por suposição.
- Informações conflitantes sobre veículo, sintomas, serviços, valores ou garantia devem ser destacadas para conferência antes de apresentar uma conclusão.
- Um resultado de diagnóstico deve distinguir observações fornecidas de hipóteses e não pode ser apresentado como confirmação quando depender de inspeção adicional.
- Quando uma recomendação envolver segurança do veículo, o resultado deve indicar a necessidade de avaliação profissional e não substituir a inspeção ou aprovação humana.
- Variações entre execuções, inclusive quando não houver melhoria em todos os casos, devem ser registradas com os resultados observados, sem ocultar execuções desfavoráveis.
- Quando não houver oportunidade de serviço adicional sustentada pelos dados, o resultado deve dizer isso explicitamente em vez de sugerir itens genéricos.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: O micro-capstone MUST descrever a oficina mecânica e o uso pretendido dos prompts: apoiar a geração de relatórios de diagnóstico e orçamento, o acompanhamento de serviços executados e as informações de garantia.
- **FR-002**: O micro-capstone MUST apresentar um prompt não estruturado e um prompt estruturado que abordem o mesmo caso, com os textos completos salvos em arquivos distintos.
- **FR-003**: O prompt estruturado MUST separar e identificar explicitamente instrução, contexto, dados e formato de saída. Pode incluir um bloco adicional de papel (role).
- **FR-004**: A documentação MUST justificar o papel, o contexto e o formato de saída escolhidos e explicar como as quatro partes obrigatórias do prompt orientam o comportamento esperado.
- **FR-005**: O formato do relatório MUST distinguir informações fornecidas, hipóteses e dados ausentes; apresentar orçamento itemizado quando houver valores; e permitir conferir os totais a partir dos valores fornecidos.
- **FR-006**: O prompt MUST instruir o modelo a não inventar causas confirmadas, preços, prazos, estados de serviço ou termos de garantia que não estejam nos dados de entrada.
- **FR-007**: O prompt MUST representar separadamente o estado de cada serviço e as condições de garantia informadas para peças e serviços, identificando explicitamente os dados ausentes.
- **FR-008**: O prompt MUST recomendar um serviço adicional somente quando os dados fornecidos apresentarem uma justificativa pertinente; cada recomendação deve explicar a evidência e o benefício ao cliente. Na ausência de justificativa, deve informar que não há recomendação adicional sustentada pelos dados.
- **FR-009**: O micro-capstone MUST comparar as duas versões com os mesmos dados em pelo menos três casos representativos, incluindo dados completos, dados incompletos ou conflitantes e um caso de recomendação adicional justificada ou não justificada.
- **FR-010**: A avaliação MUST registrar ao menos três execuções por versão para cada caso representativo, usar critérios comuns para comparar qualidade e consistência e apresentar exemplos observados lado a lado.
- **FR-011**: A memória de cálculo MUST ser salva em arquivo separado dos dois arquivos de prompt e registrar entradas, fórmulas ou critérios usados, cálculos, resultados e métricas comparativas de modo que outra pessoa possa conferi-los.
- **FR-012**: Os prompts MUST poder ser reutilizados com dados de diferentes veículos e serviços por meio de campos de entrada claramente identificados, sem exigir informações específicas de um único exemplo.
- **FR-013**: As saídas MUST ser identificadas como apoio informativo sujeito à conferência e aprovação de um profissional da oficina antes de serem apresentadas como diagnóstico confirmado, orçamento aprovado ou garantia contratual.
- **FR-014**: As execuções e observações necessárias ao micro-capstone MUST ser realizadas com o OpenCode instalado pelo usuário; a comparação entre modelos é opcional e, se realizada, deve usar modelos gratuitos disponíveis no OpenCode.
- **FR-015**: Os dados usados nos exemplos de avaliação MUST ser fictícios ou anonimizados, sem expor dados pessoais de clientes.

### Key Entities *(include if data involved)*

- **Prompt não estruturado**: Texto de referência sem a separação explícita das partes do prompt; usado como baseline na comparação.
- **Prompt estruturado**: Prompt reutilizável com instrução, contexto, dados e formato de saída identificados, podendo também definir um papel.
- **Caso de avaliação**: Conjunto fictício ou anonimizado de dados do veículo, sintomas, constatações, itens de orçamento, serviços e garantias usado nas execuções.
- **Relatório de diagnóstico e orçamento**: Resultado que organiza constatações, hipóteses, lacunas, itens e valores informados e totais conferíveis.
- **Registro de serviço e garantia**: Dados de serviços concluídos ou pendentes e as condições de garantia específicas de peças e serviços.
- **Recomendação adicional**: Serviço opcional associado a uma evidência fornecida e a um benefício explícito para o cliente, ou a indicação de que não há recomendação sustentada.
- **Memória de cálculo e avaliação**: Registro independente que permite conferir os cálculos, critérios, resultados e variação entre as execuções dos dois prompts.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A entrega inclui os dois prompts completos em arquivos diferentes e um terceiro arquivo independente com a memória de cálculo.
- **SC-002**: A comparação documenta pelo menos três casos, três execuções de cada prompt por caso (pelo menos 18 saídas no total), exemplos lado a lado e os mesmos critérios de qualidade e consistência para ambas as versões.
- **SC-003**: Em 100% das saídas usadas na avaliação, valores e totais apresentados podem ser rastreados aos dados fornecidos e aos cálculos registrados; informação indisponível aparece como ausente, não como valor presumido.
- **SC-004**: Em todos os casos de avaliação, o material identifica as quatro partes obrigatórias do prompt estruturado e permite verificar se o formato de saída pedido foi seguido.
- **SC-005**: A comparação apresenta contagens ou proporções observadas de conformidade e variação para cada versão, explicita as diferenças encontradas e não declara uma melhoria que os resultados não sustentem.
- **SC-006**: Toda recomendação adicional nos casos avaliados está ligada a uma constatação fornecida e a um benefício explicado; quando não há evidência suficiente, não é apresentada recomendação de serviço.

## Assumptions

- O público do material inclui profissionais de atendimento ou serviço de uma oficina e avaliadores do micro-capstone; o texto deve ser claro para ambos.
- O PDF fornecido é uma referência de formato de entrega e não determina o domínio do projeto; o caso escolhido pelo usuário é a oficina mecânica.
- O conteúdo didático de `content-base.txt` fundamenta a separação das quatro partes, a inclusão opcional de role, a separação entre instruções e dados, a reutilização por templates e a comparação iterativa de resultados.
- Os exemplos de teste serão criados com dados fictícios ou anonimizados e não representam diagnósticos profissionais reais.
- O micro-capstone avalia e documenta prompts; não exige construir uma aplicação, integrar sistemas da oficina ou substituir a validação de profissionais.
- Se houver análise de mais de um modelo, serão usados somente modelos gratuitos disponíveis no OpenCode; a avaliação de múltiplos modelos não é necessária para concluir o trabalho.
- A memória de cálculo registra critérios, evidências e passos de cálculo verificáveis, não conteúdo privado de raciocínio interno do modelo.

## Out of Scope

- Criar ou integrar um sistema de gestão para a oficina, emissão fiscal, cobrança, agendamento ou cadastro de clientes.
- Confirmar mecanicamente um diagnóstico, aprovar reparos, definir preços ou estabelecer condições contratuais de garantia sem dados e validação profissional.
- Recomendar serviços com o objetivo de aumentar a venda sem evidência e benefício para o cliente.
- Comparar modelos pagos ou exigir uma avaliação entre múltiplos modelos.
