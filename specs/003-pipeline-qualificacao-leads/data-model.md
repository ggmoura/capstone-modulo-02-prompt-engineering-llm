# Modelo de dados: Pipeline de qualificação de leads

Este modelo descreve os dados usados nos prompts e na avaliação documental. Não implica banco de dados ou aplicação.

## Entidades

### Caso de lead

Representa uma mensagem sintética e os dados de referência usados para verificar uma execução.

| Campo | Descrição | Validação |
|---|---|---|
| `case_id` | Identificador estável do caso | Único; sem dado pessoal |
| `message` | Mensagem original fictícia | Não deve conter lead ou empresa identificável real |
| `expected_temperature` | Categoria de referência | `frio`, `morno` ou `quente` |
| `expected_evidence` | Trechos e sinais que sustentam a referência | Deve ser rastreável à mensagem |
| `expected_score_components` | Valores de referência dos cinco fatores | Cada valor entre 0 e 2 |
| `known_gaps_or_conflicts` | Campos ausentes ou informações contraditórias preparadas no caso | Não preencher por inferência |

### Definição de prompt

Representa uma etapa da pipeline.

| Campo | Descrição | Validação |
|---|---|---|
| `stage_number` | Posição na sequência | Inteiro de 1 a 4 |
| `stage_name` | Classificação, extração, score ou próxima ação | Deve corresponder à posição |
| `single_responsibility` | A única tarefa da etapa | Não deve incluir responsabilidade de outra etapa |
| `required_inputs` | Mensagem e resultados anteriores necessários | Deve seguir o contrato da pipeline |
| `required_output_fields` | Campos que a resposta precisa apresentar | Todos presentes antes de encaminhar |
| `validation_rules` | Regras para aceitar a saída | Aplicadas antes da etapa seguinte |

### Saída de etapa

Representa a resposta bruta e seu estado de validação.

| Campo | Descrição | Validação |
|---|---|---|
| `run_id` | Execução da qual a saída faz parte | Liga ao caso e à configuração |
| `stage_number` | Etapa que produziu a saída | Inteiro de 1 a 4 |
| `attempt` | Número da geração | `1` ou `2` |
| `status` | Resultado de validação | `válida`, `correção_solicitada`, `interrompida` |
| `raw_output` | Resposta não editada do Antigravity | Preservada para auditoria |
| `validation_findings` | Campos ausentes, inválidos ou conflitantes | Obrigatório quando saída não é válida |
| `evidence` | Trechos da mensagem que sustentam a saída | Sem evidência inventada |
| `previous_stage_outputs` | Resultados válidos encaminhados como contexto | Apenas saídas já aprovadas |

### Componentes de score

Cada campo tem um valor de 0 a 2 e evidência ou estado desconhecido.

| Campo | 0 | 1 | 2 |
|---|---|---|---|
| `need_fit` | Necessidade explicitamente incompatível | Aderência parcial, ambígua ou desconhecida | Necessidade clara e compatível |
| `intent` | Recusa explícita | Consulta inicial, intenção parcial ou desconhecida | Intenção explícita de avaliar/avançar |
| `urgency` | Declaração explícita de que não há plano de avançar | Prazo posterior a 30 dias ou não informado | Prazo declarado de até 30 dias |
| `authority` | Declaração explícita de não participação na decisão | Papel parcial, compartilhado ou desconhecido | Autoridade de decisão explicitamente confirmada |
| `budget_readiness` | Orçamento explicitamente incompatível com a oferta descrita | Orçamento parcial, incerto ou desconhecido | Compatibilidade com a oferta explicitamente indicada |

**Cálculo**: `lead_score = soma dos cinco componentes`, resultando em inteiro de 0 a 10. Um dado desconhecido recebe 1 apenas como valor neutro de pontuação e permanece marcado como desconhecido. Confiança alta corresponde a zero fatores desconhecidos, média a um ou dois e baixa a três ou mais. O valor não é probabilidade de conversão.

### Execução da pipeline

Uma execução aplica quatro etapas a um caso e registra o modelo e a configuração.

| Campo | Descrição | Validação |
|---|---|---|
| `run_id` | Identificador da execução | Único por caso e repetição |
| `case_id` | Caso de entrada | Deve existir |
| `repetition` | Repetição da matriz principal | 1, 2 ou 3 |
| `model` | Modelo usado | Igual em todas as execuções principais |
| `effort_and_mode` | Esforço e modo do CLI | Constantes para a matriz |
| `stage_results` | Saídas e validações das quatro etapas | Ordem preservada |
| `final_status` | Estado final | `concluída` ou `interrompida_para_revisão` |
| `started_at` | Data/hora da execução | Registrada para reprodução |

### Avaliação

Registra o resultado de cada execução usando a mesma escala.

| Critério | 0 | 1 | 2 |
|---|---|---|---|
| Classificação | Categoria ou justificativa incompatível | Parcial/ambígua | Categoria e evidências aderem à referência |
| Extração | Invenção ou omissão crítica | Parcial, sem invenção material | Fiel e completa para os campos relevantes |
| Score | Fora da rubrica ou não rastreável | Parcialmente rastreável | Soma correta e componentes justificados |
| Próxima ação | Sem evidência ou contrária ao caso | Parcialmente adequada | Relevante, proporcional e sustentada |
| Contrato/fluxo | Campo inválido ou saída propagada após erro | Problema corrigido ou incompleto | Campos válidos e fluxo respeitado |

| Campo | Descrição | Validação |
|---|---|---|
| `criterion_scores` | Nota individual de classificação, extração, score, próxima ação e contrato/fluxo | Cada critério de 0 a 2 |
| `total_quality_score` | Soma das cinco notas de qualidade | Inteiro de 0 a 10; distinto do score do lead |

A avaliação deve manter as notas por critério e execução; agregados não substituem resultados individuais.

## Relacionamentos e estados

- Um caso de lead pode ter várias execuções e cada execução pertence a um único caso.
- Uma execução contém até quatro etapas válidas e, quando necessário, uma segunda tentativa de correção na etapa que falhou.
- O fluxo normal é `classificação → extração → score → próxima ação → concluída`.
- Uma saída inválida segue `validar → solicitar correção uma vez`; se válida, o fluxo continua; se inválida novamente, termina em `interrompida_para_revisão`.
- Nenhuma etapa posterior pode consumir uma saída inválida. Saídas válidas anteriores permanecem registradas como resultado parcial.
- A rubrica e a memória de cálculo referenciam os casos e execuções; as respostas brutas não devem ser reescritas para obter notas melhores.
