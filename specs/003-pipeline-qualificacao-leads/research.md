# Pesquisa: Pipeline de qualificação de leads

## Decisões

### D1. Entrega documental, sem aplicação de vendas

**Decision**: Implementar o micro-capstone como um pacote de prompts, casos fictícios, protocolo de orquestração, registros de execução e avaliação.

**Rationale**: O enunciado pede quatro prompts encadeados e documentação do fluxo e dos erros. O material didático enfatiza decomposição de responsabilidades, conexão entre saídas e entradas, validação intermediária e recuperação. Não há requisito para construir CRM, API ou automação de vendas.

**Alternatives considered**: Construir uma aplicação para executar a cadeia automaticamente. Rejeitada por ampliar o escopo além do micro-capstone e exigir integrações que não são necessárias para avaliar os prompts.

### D2. Quatro etapas com transferências explícitas

**Decision**: Executar classificação → extração → score → próxima ação. A classificação recebe a mensagem; a extração recebe a mensagem e a classificação; o score recebe apenas a classificação, a extração e a rubrica; a ação recebe os três resultados anteriores. Cada saída válida é conferida e registrada antes de ser encaminhada.

**Rationale**: A ordem e as responsabilidades vêm do enunciado. O conteúdo de `content-base.txt` define pipeline como sequência na qual a saída de uma etapa se torna entrada da seguinte e recomenda contexto selecionado para não carregar informação irrelevante. Limitar o score aos dados já extraídos impede a terceira etapa de repetir a extração.

**Alternatives considered**: Um único prompt que faz todas as tarefas ou prompts que repetem as responsabilidades anteriores. Rejeitadas porque dificultam validação, aumentam ambiguidade e contrariam o critério de responsabilidade única.

### D3. Saídas estruturadas para validação

**Decision**: Definir um contrato JSON estrito, legível e com campos obrigatórios para cada etapa; validar enumeração, presença dos campos, score e evidências antes de continuar.

**Rationale**: O exercício exige que falhas de formato e saídas inválidas tenham caminhos definidos. Um contrato único permite verificar e transportar resultados de forma consistente, sem criar uma API ou sistema de software.

**Alternatives considered**: Prosa livre ou tabelas sem campos invariantes. Rejeitadas porque tornam a validação e a comparação entre execuções mais subjetivas.

### D4. Categorias de lead limitadas aos casos do exercício

**Decision**: Usar critérios explícitos nos prompts, somente como convenção do exercício: quente exige necessidade clara e intenção explícita com prazo de avanço em até 30 dias ou etapa de compra ativa; morno indica necessidade ou interesse relevante sem prazo próximo ou com uma lacuna de qualificação; frio indica recusa explícita ou ausência de sinal de compra. Se a mensagem for escassa, a categoria deve ser de baixa confiança e a ausência de dados não pode ser chamada de recusa.

**Rationale**: O enunciado determina as três categorias, mas não define um padrão comercial universal. Critérios internos claros tornam os casos de referência verificáveis sem afirmar que as categorias são regras universais de vendas.

**Alternatives considered**: Consultar dados externos ou atribuir significados universais às categorias. Rejeitadas porque a spec restringe a análise à mensagem e aos dados de teste.

### D5. Score reproduzível de 0 a 10

**Decision**: Somar cinco fatores independentes, cada um pontuado de 0 a 2: necessidade/aderência, intenção expressa, urgência/prazo, autoridade e prontidão de orçamento. Necessidade incompatível ou recusa explícita vale 0, parcial vale 1 e evidência positiva explícita vale 2; informação ausente vale 1 neutro e permanece marcada como desconhecida. Para urgência, prazo até 30 dias vale 2; prazo posterior ou não informado vale 1; declaração explícita de que não há plano de avançar vale 0. O score não representa probabilidade de conversão. Confiança alta corresponde a zero fatores desconhecidos, média a um ou dois e baixa a três ou mais.

**Rationale**: A soma gera o intervalo solicitado, permite calcular resultado esperado antes das execuções e distingue falta de informação de evidência negativa. Registrar desconhecidos e confiança reduz o risco de interpretar dados incompletos como certeza.

**Alternatives considered**: Score livre do modelo, score aleatório ou consulta/enriquecimento por internet. Rejeitados porque não seriam reproduzíveis e violariam o limite de usar apenas os dados extraídos.

### D6. Uma correção e interrupção após falha persistente

**Decision**: Validar cada saída; solicitar uma única correção quando inválida; se a segunda resposta também falhar, interromper a cadeia, preservar resultados anteriores e sinalizar revisão humana.

**Rationale**: É o comportamento esclarecido pelo usuário e está alinhado à aula sobre projetar para falhas, validar respostas e usar recuperação sem propagar resultados ruins.

**Alternatives considered**: Gerar score padrão, completar dados por suposição ou repetir indefinidamente. Rejeitados por mascarar falhas, contrariar a orientação do usuário e impedir revisão.

### D7. Avaliação repetida no Antigravity

**Decision**: Usar `gemini-4-hydrogen-medium` em três casos sintéticos, três repetições por caso e quatro etapas, mantendo modelo e configurações constantes. Registrar as 36 saídas mínimas. Comparar outros modelos gratuitos somente como análise separada e opcional.

**Rationale**: Três casos permitem cobrir as três categorias e informação incompleta/conflitante; três repetições revelam variação. A CLI local (`agy.exe` 1.5.28) lista o modelo e oferece modo de execução não interativo, modo plan e sandbox. A cota é limitada, então execuções podem ser retomadas mais tarde sem trocar os parâmetros.

**Alternatives considered**: Usar modelos diferentes na matriz principal, comparar somente uma resposta ou exigir comparação entre modelos. Rejeitadas porque confundiriam fatores ou não permitiriam observar variabilidade.

### D8. Avaliação e métricas separadas do score do lead

**Decision**: Avaliar cada saída com cinco critérios de qualidade, cada um com escala ordinal de 0–2: aderência à categoria de referência, fidelidade/completude da extração, conformidade do score com a rubrica, relevância da próxima ação e conformidade do contrato. Reportar notas por critério, total, concordância de classificação e variação do score nas repetições.

**Rationale**: Uma escala comum permite comparar todas as execuções, inclusive as desfavoráveis, sem confundir a pontuação de qualidade do prompt com o score comercial do lead.

**Alternatives considered**: Selecionar apenas a melhor resposta ou apresentar uma nota sem evidências. Rejeitadas por ocultar variação e reduzir a auditabilidade.

## Fontes

- `requirement.txt` — enunciado do micro-capstone: quatro etapas, responsabilidade única, encadeamento e fallback.
- `content-base.txt` — material didático local sobre pipelines, multi-step reasoning, separação de responsabilidades, orquestração, validação e tratamento de erros.
- `Micro-capstone exemplo.pdf` — exemplo de entrega sobre qualificação de leads; usado como referência de formato, não como resultado de teste.
- `specs/003-pipeline-qualificacao-leads/spec.md` — limites, categorias, critérios de sucesso, uso do Antigravity e comportamento de fallback acordado.
- `specs/002-cot-inventory-analysis/research.md` e `quickstart.md` — padrão local prévio de execuções independentes e registro das respostas no Antigravity CLI.
- Verificação local em 2026-12-10: `%LOCALAPPDATA%\agy\bin\agy.exe --version` retornou `1.5.28`; `agy models` listou `gemini-4-hydrogen-medium`; `agy --help` confirmou `--print`, `--model`, `--effort`, `--mode plan` e `--sandbox`.
