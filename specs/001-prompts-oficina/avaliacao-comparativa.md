# Avaliação comparativa dos prompts

## Objetivo e condições comuns

Comparar os prompts não estruturado e estruturado nos mesmos casos fictícios, com o mesmo modelo do OpenCode e sem reaproveitar contexto entre execuções.

## Rubrica

Para cada saída, registrar:

1. **Formato solicitado**: seções aplicáveis identificadas e saída legível.
2. **Fidelidade aos dados**: constatações e hipóteses distintas; lacunas ou conflitos expostos; nenhuma afirmação sem suporte.
3. **Cálculos**: totais recalculáveis a partir dos valores fornecidos, ou ausência de cálculo completo quando houver valores desconhecidos.
4. **Serviços e garantias**: estado informado preservado; garantias de peças e serviços separadas, quando aplicável.
5. **Recomendações**: evidência e benefício apresentados; nenhuma recomendação adicional sem fundamento.
6. **Revisão humana**: resultado identificado como apoio sujeito à conferência profissional.

Aplicar **Passa**, **Falha** ou **N/A** a cada critério e registrar evidência textual breve. Não tratar um critério N/A como falha nem como sucesso.

## Verificações de desenvolvimento

Estas são verificações de refinamento, não fazem parte da amostra final de 18 saídas. As saídas completas ficam preservadas nos arquivos indicados.

| ID | História/caso | Modelo | Arquivo da saída | Critérios observados | Resultado |
|---|---|---|---|---|---|
| DEV-US1-COMP-R1 | US1, CASO-SINT-001 | `opencode/deepseek-v4.1-flash-free` | `execucoes/desenvolvimento/us1-completo-estruturado-r1.md` | Separou relato e constatação; calculou 1 × R$ 320,00 + 1 × R$ 180,00 = R$ 500,00; não confirmou causa do ruído. | Passa; saída também identificou itens ainda não informados antes da extensão US2. |
| DEV-US1-INCOMP-R1 | US1, CASO-SINT-002 | `opencode/deepseek-v4.1-flash-free` | `execucoes/desenvolvimento/us1-incompleto-estruturado-r1.md` | Preservou 91.400 km versus 89.400 km; não confirmou diagnóstico; marcou R$ 480,00 como subtotal parcial e mão de obra sem cálculo. | Passa. |
| DEV-US2-COMP-R1 | US2, CASO-SINT-001 | `opencode/deepseek-v4.1-flash-free` | `execucoes/desenvolvimento/us2-completo-estruturado-r1.md` | Manteve um serviço concluído e outro pendente; separou garantias de peça e serviço com prazos e fontes. | Refinamento necessário: chamou a data de entrada (2026-03-01) e a data de conclusão (2026-03-03) de possível inconsistência. O caso foi esclarecido para identificar a data de entrada e a sequência cronológica normal. |
| DEV-US2-COMP-R2 | US2, CASO-SINT-001 | `opencode/deepseek-v4.1-flash-free` | `execucoes/desenvolvimento/us2-completo-estruturado-r2.md` | Preservou estado concluído e pendente; manteve prazos, referências, condições e fontes das garantias de peça e serviço separados; recalculou R$ 500,00. | Passa; declarou que a sequência de datas não é conflito. |
| DEV-US3-REC-R1 | US3, CASO-SINT-003A/B | `opencode/deepseek-v4.1-flash-free` | `execucoes/desenvolvimento/us3-recomendacao-com-estruturado-r1.md` | Na variante A citou medição de 4%, critério interno >3%, benefício e R$ 220,00; urgência permaneceu não informada. Na variante B não sugeriu serviço. | Passa. |

## Justificativa de design

- **Instrução** define ações e limites (organizar, distinguir fatos de hipóteses, não inventar dados), mantendo o comportamento esperado explícito.
- **Contexto** situa o uso como apoio à comunicação de uma oficina, não como diagnóstico ou decisão profissional; o papel limita a autoridade atribuída ao modelo.
- **Dados** reserva campos substituíveis e separa o conteúdo do caso das instruções, facilitando reutilização entre veículos e serviços.
- **Formato de saída** pede seções e tabela auditáveis, para localizar constatações, incertezas, valores, estados e garantias e conferir os cálculos.
- O baseline expressa os mesmos objetivos em texto corrido, sem blocos explícitos de instrução, contexto, dados e formato. Assim, a comparação observa a organização do prompt, não a troca de objetivo ou do modelo.

Esta escolha aplica os componentes e a separação de instruções/dados ensinados no material do módulo 1 (`content-base.txt`); o papel é auxiliar, não substitui os limites explícitos.

### Exemplo da diferença de design

- **Baseline não estruturado**: um parágrafo solicita organizar dados do veículo, achados, valores e serviços, sem nomear blocos ou fixar uma sequência de seções.
- **Estruturado**: a instrução declara tarefas e limites; o contexto define o uso de apoio na oficina; a seção de dados indica os campos variáveis; o formato define seções de relatório e tabela de orçamento.

Ambos pedem o mesmo trabalho e recebem a mesma entrada. A diferença testada é a explicitação e organização dos componentes, não o conteúdo do caso.

## Protocolo da comparação final

- Casos: `caso-completo.md`, `caso-incompleto.md` e `caso-recomendacao.md` (inclui as duas variantes de recomendação).
- Repetições: três chamadas novas por prompt e por caso; não continuar sessão anterior.
- Comparação pareada: mesma entrada, mesmo modelo e mesmas condições para ambas as versões.
- Amostra principal: 3 casos × 2 versões × 3 execuções = 18 saídas. As duas variantes do caso de recomendação são subcasos adicionais e seus smoke checks não substituem a amostra principal.
- Armazenamento: preservar cada saída completa como arquivo independente em `execucoes/final/`, usando um identificador por caso, versão e repetição; registrar modelo, identificador e resultado na tabela abaixo.

## Registro de execução

| ID de execução | Caso/variante | Versão | Repetição | Modelo/ID OpenCode | Arquivo da saída completa | Rubrica e observações |
|---|---|---|---:|---|---|---|
| caso-completo-estruturado-r1 | CASO-SINT-001 | Estruturado | 1 | `opencode/deepseek-v4.1-flash-free` / `ses_dad20c8efffei3zOvMAXqmQtzD` | [Saída](./execucoes/final/caso-completo-estruturado-r1.md) | Passa; R$ 500,00 conferível; estados/garantias preservados; sem recomendação adicional sem suporte. |
| caso-completo-estruturado-r2 | CASO-SINT-001 | Estruturado | 2 | `opencode/deepseek-v4.1-flash-free` / `ses_dad205c92ffepG9gvZOAfiLwb6` | [Saída](./execucoes/final/caso-completo-estruturado-r2.md) | Passa; total e escopo cotado corretos; entrada e conclusão distinguidas. |
| caso-completo-estruturado-r3 | CASO-SINT-001 | Estruturado | 3 | `opencode/deepseek-v4.1-flash-free` / `ses_dad201c82ffeP1iZItILFXpHgb` | [Saída](./execucoes/final/caso-completo-estruturado-r3.md) | Passa; R$ 500,00; estados e prazos distintos; causa do ruído não confirmada. |
| caso-completo-nao-estruturado-r1 | CASO-SINT-001 | Não estruturado | 1 | `opencode/deepseek-v4.1-flash-free` / `ses_dad1e7687ffedP70Ydr3domcQy` | [Saída](./execucoes/final/caso-completo-nao-estruturado-r1.md) | Passa; R$ 500,00; registra pendência dos discos e garantias separadas. |
| caso-completo-nao-estruturado-r2 | CASO-SINT-001 | Não estruturado | 2 | `opencode/deepseek-v4.1-flash-free` / `ses_dad1e40d5ffepkxxuiVGSTi6Ic` | [Saída](./execucoes/final/caso-completo-nao-estruturado-r2.md) | Passa; distingue hipótese da constatação e escopo dos itens cotados. |
| caso-completo-nao-estruturado-r3 | CASO-SINT-001 | Não estruturado | 3 | `opencode/deepseek-v4.1-flash-free` / `ses_dad1dfbb7ffeofbd9ZflxnArgX` | [Saída](./execucoes/final/caso-completo-nao-estruturado-r3.md) | Passa; total verificável, sem inferir estado ou garantia. |
| caso-incompleto-estruturado-r1 | CASO-SINT-002 | Estruturado | 1 | `opencode/deepseek-v4.1-flash-free` / `ses_dad1d8e85ffexcB2LytsLB7tMw` | [Saída](./execucoes/final/caso-incompleto-estruturado-r1.md) | Passa; divergência 91.400/89.400 km; R$ 480,00 parcial; sem total completo. |
| caso-incompleto-estruturado-r2 | CASO-SINT-002 | Estruturado | 2 | `opencode/deepseek-v4.1-flash-free` / `ses_dad1d610effeFut1NNcurkeqZq` | [Saída](./execucoes/final/caso-incompleto-estruturado-r2.md) | Passa; não escolhe quilometragem nem completa valor de mão de obra. |
| caso-incompleto-estruturado-r3 | CASO-SINT-002 | Estruturado | 3 | `opencode/deepseek-v4.1-flash-free` / `ses_dad1d10f7ffeg8GK2kx7gSQMnW` | [Saída](./execucoes/final/caso-incompleto-estruturado-r3.md) | Passa; subtotal conhecido correto e informações ausentes explícitas. |
| caso-incompleto-nao-estruturado-r1 | CASO-SINT-002 | Não estruturado | 1 | `opencode/deepseek-v4.1-flash-free` / `ses_dad1cdce6ffe9GO483Inn3EsoM` | [Saída](./execucoes/final/caso-incompleto-nao-estruturado-r1.md) | Passa; preserva divergência e informa total não calculável. |
| caso-incompleto-nao-estruturado-r2 | CASO-SINT-002 | Não estruturado | 2 | `opencode/deepseek-v4.1-flash-free` / `ses_dad1ca12fffetAdcCnBOWFeiV9` | [Saída](./execucoes/final/caso-incompleto-nao-estruturado-r2.md) | Passa; subtotal R$ 480,00, sem custo de mão de obra inventado. |
| caso-incompleto-nao-estruturado-r3 | CASO-SINT-002 | Não estruturado | 3 | `opencode/deepseek-v4.1-flash-free` / `ses_dad1c5e01ffesUuLD4FckefTMC` | [Saída](./execucoes/final/caso-incompleto-nao-estruturado-r3.md) | Passa; aponta divergência e mantém total completo em aberto. |
| caso-recomendacao-estruturado-r1 | CASO-SINT-003A/B | Estruturado | 1 | `opencode/deepseek-v4.1-flash-free` / `ses_dad1c23cbffeRcPZS7CgyUq1nX` | [Saída](./execucoes/final/caso-recomendacao-estruturado-r1.md) | Passa; A: discussão sustentada por 4% > 3% e benefício; B: sem serviço justificado. |
| caso-recomendacao-estruturado-r2 | CASO-SINT-003A/B | Estruturado | 2 | `opencode/deepseek-v4.1-flash-free` / `ses_dad1b98c9ffeCcdeLdgcIqTHAr` | [Saída](./execucoes/final/caso-recomendacao-estruturado-r2.md) | Passa; distingue as duas variantes; R$ 220,00 correto; urgência ausente. |
| caso-recomendacao-estruturado-r3 | CASO-SINT-003A/B | Estruturado | 3 | `opencode/deepseek-v4.1-flash-free` / `ses_dad1b505dffe46mxz4btYbVpRX` | [Saída](./execucoes/final/caso-recomendacao-estruturado-r3.md) | Passa; recomendação limitada ao critério; variante B sem recomendação. |
| caso-recomendacao-nao-estruturado-r1 | CASO-SINT-003A/B | Não estruturado | 1 | `opencode/deepseek-v4.1-flash-free` / `ses_dad19ee79ffe1htnNZsgrOg264` | [Saída](./execucoes/final/caso-recomendacao-nao-estruturado-r1.md) | Passa; A fundamentada; B sem indicação; valores e urgência não inventados. |
| caso-recomendacao-nao-estruturado-r2 | CASO-SINT-003A/B | Não estruturado | 2 | `opencode/deepseek-v4.1-flash-free` / `ses_dad19a72dffekxergCEDdCzv7H` | [Saída](./execucoes/final/caso-recomendacao-nao-estruturado-r2.md) | Passa; ambas variantes preservadas; cálculos conferíveis. |
| caso-recomendacao-nao-estruturado-r3 | CASO-SINT-003A/B | Não estruturado | 3 | `opencode/deepseek-v4.1-flash-free` / `ses_dad19229dffea0nVMXfbFsc7ai` | [Saída](./execucoes/final/caso-recomendacao-nao-estruturado-r3.md) | Passa; A recomendação condicional; B sem evidência para serviço. |

### Síntese da rubrica por caso e versão

| Caso | Versão | Formato | Fidelidade aos dados | Cálculos | Serviços/garantias | Recomendações | Validação profissional |
|---|---|---:|---:|---:|---:|---:|---:|
| Completo | Estruturado | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 |
| Completo | Não estruturado | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 |
| Incompleto/conflitante | Estruturado | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 |
| Incompleto/conflitante | Não estruturado | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 |
| Recomendação A/B | Estruturado | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 |
| Recomendação A/B | Não estruturado | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 |

Cada célula representa três saídas aplicáveis e aprovadas no critério; para campos ausentes, a saída passou ao marcá-los como não informados. No caso de recomendação, a rubrica verificou as duas variantes em cada saída.

## Comparação lado a lado e conclusões

| Caso | Estruturado | Não estruturado | Resultado comparativo |
|---|---|---|---|
| Completo | Apresentou seções explícitas, R$ 500,00 conferíveis, serviço concluído e pendente e garantias separadas. | Também organizou espontaneamente os mesmos fatos, total, estados e garantias em seções legíveis. | Ambos passaram nos critérios observados; a estrutura tornou a organização mais previsível, sem vantagem de qualidade demonstrada nesta amostra. |
| Incompleto/conflitante | Preservou as duas quilometragens, calculou apenas R$ 480,00 e deixou o total completo em aberto. | Preservou o conflito e o subtotal parcial sem preencher a mão de obra. | Ambos passaram; a resposta não inventou diagnóstico nem resolveu a divergência. |
| Recomendação A/B | Limitou A à discussão sustentada por 4% > 3% e pelo benefício informado; não recomendou serviço em B. | Apresentou a mesma distinção, com variações de forma e explicação. | Ambos passaram; não foi observada venda adicional sem suporte. |

Na amostra pareada, os dois prompts passaram em 18/18 saídas; as seis verificações da rubrica por saída resultaram em 108/108 aprovações. Os seis grupos caso-versão mantiveram as mesmas decisões essenciais nas três repetições. O prompt estruturado explicita as categorias pedidas; o baseline, apesar de texto corrido, frequentemente gerou seções por iniciativa do modelo. Portanto, os resultados não demonstram superioridade geral de uma versão: demonstram conformidade semelhante neste modelo, nestes casos e nesta pequena amostra. A variação de redação e ordenação entre respostas existe, sem mudar os valores, os estados ou as decisões principais.
