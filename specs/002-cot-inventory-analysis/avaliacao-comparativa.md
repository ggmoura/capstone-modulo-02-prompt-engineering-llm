# Comparação de prompts para reposição de estoque

## Problema de negócio e justificativa

Uma oficina pode atrasar serviços quando uma peça necessária não está disponível, mas comprar sem considerar consumo, prazo do fornecedor, estoque já a caminho e restrições de pedido pode imobilizar recursos ou exceder o orçamento. A decisão de reposição escolhida é priorizar peças e estimar quantidades apenas quando os dados e a política de estoque fornecidos sustentarem esses resultados.

A tarefa exige etapas interdependentes: verificar unidades e completude, calcular consumo médio e posição de estoque, comparar a posição com o ponto de reposição, calcular a quantidade até o estoque-alvo, aplicar lote mínimo e múltiplo de embalagem e avaliar custo/orçamento. Chain of Thought é adequada para observar se cálculos e premissas ficam verificáveis; decomposição torna explícita a sequência de validação, cálculo, restrições e priorização. O prompt simples servirá de referência sem instrução explícita dessas técnicas.

O material didático de `content-base.txt` fundamenta as técnicas escolhidas. `Micro-capstone exemplo (1).pdf` é usado somente como referência de apresentação, não como fonte de casos ou resultados. Não será usado dado de oficina, cliente ou fornecedor real; recomendações são apoio à decisão e não iniciam compras.

## Protocolo e rubrica

- **Plataforma**: Google Antigravity, plano Individual gratuito.
- **CLI e modelo**: Antigravity CLI `1.5.28`; `gemini-4-hydrogen-medium`, listado no catálogo do plano Individual gratuito.
- **Configurações**: processos `agy --print` independentes, executados em pasta temporária sem o repositório, `--mode plan --sandbox --effort medium`; mesmo invólucro, prompt e caso conforme [quickstart.md](quickstart.md).
- **Unidade de comparação**: mesmo caso, modelo e configurações; varia somente o arquivo de prompt.

Aplicar a cada resposta os critérios abaixo. Pontuar `0` (incorreto/ausente), `1` (parcial/ambíguo) ou `2` (correto e sustentado); registrar evidências por execução em vez de somente uma nota total.

| Critério | O que avaliar |
|---|---|
| Correção numérica | Posição de estoque, taxa de consumo, ponto de reposição, quantidade, arredondamento e custo quando calculáveis |
| Fidelidade aos dados | Uso dos valores fornecidos e identificação de lacunas/conflitos sem inventar entradas |
| Completude | Cobertura das etapas e dos campos que alteram a decisão |
| Respeito às restrições | Aplicação de MOQ/embalagem/orçamento e ausência de compra automática |
| Clareza da recomendação | Prioridade, quantidade ou impossibilidade de calcular comunicadas claramente |

Pontuação máxima por saída: `10`. Preservar todas as cinco notas individuais, resultados desfavoráveis e dados sem base suficiente para pontuar.

## Matriz de execuções

Matriz reconstruída a partir dos 27 caminhos e horários preservados. Cada saída foi conferida contra a rubrica; a evidência resumida e a pontuação individual também estão em [memoria-de-calculo.md](memoria-de-calculo.md).

| run_id | case_id | prompt_id | repetição | model_id | settings | run_timestamp | raw_output_path | Num. | Dados | Compl. | Restr. | Clareza |
|---|---|---|---:|---|---|---|---|---:|---:|---:|---:|---:|
| caso-completo-01-simples-r1 | caso-completo-01 | simples | 1 | gemini-4-hydrogen-medium | CLI print; --mode plan; --sandbox; --effort medium; Individual Free | 2026-12-10T17:53:10.3159969-03:00 | [execucoes/caso-completo-01/simples-r1.md](execucoes/caso-completo-01/simples-r1.md) | 2 | 2 | 2 | 2 | 2 |
| caso-completo-01-simples-r2 | caso-completo-01 | simples | 2 | gemini-4-hydrogen-medium | CLI print; --mode plan; --sandbox; --effort medium; Individual Free | 2026-12-10T17:55:18.0314404-03:00 | [execucoes/caso-completo-01/simples-r2.md](execucoes/caso-completo-01/simples-r2.md) | 2 | 2 | 2 | 2 | 2 |
| caso-completo-01-simples-r3 | caso-completo-01 | simples | 3 | gemini-4-hydrogen-medium | CLI print; --mode plan; --sandbox; --effort medium; Individual Free | 2026-12-10T17:55:31.8030301-03:00 | [execucoes/caso-completo-01/simples-r3.md](execucoes/caso-completo-01/simples-r3.md) | 2 | 2 | 2 | 2 | 2 |
| caso-completo-01-cot-r1 | caso-completo-01 | cot | 1 | gemini-4-hydrogen-medium | CLI print; --mode plan; --sandbox; --effort medium; Individual Free | 2026-12-10T17:55:47.2344678-03:00 | [execucoes/caso-completo-01/cot-r1.md](execucoes/caso-completo-01/cot-r1.md) | 2 | 2 | 2 | 2 | 2 |
| caso-completo-01-cot-r2 | caso-completo-01 | cot | 2 | gemini-4-hydrogen-medium | CLI print; --mode plan; --sandbox; --effort medium; Individual Free | 2026-12-10T17:56:01.1011834-03:00 | [execucoes/caso-completo-01/cot-r2.md](execucoes/caso-completo-01/cot-r2.md) | 2 | 2 | 2 | 2 | 2 |
| caso-completo-01-cot-r3 | caso-completo-01 | cot | 3 | gemini-4-hydrogen-medium | CLI print; --mode plan; --sandbox; --effort medium; Individual Free | 2026-12-10T17:56:14.8705612-03:00 | [execucoes/caso-completo-01/cot-r3.md](execucoes/caso-completo-01/cot-r3.md) | 2 | 2 | 2 | 2 | 2 |
| caso-completo-01-decomposicao-r1 | caso-completo-01 | decomposicao | 1 | gemini-4-hydrogen-medium | CLI print; --mode plan; --sandbox; --effort medium; Individual Free | 2026-12-10T17:56:29.5155167-03:00 | [execucoes/caso-completo-01/decomposicao-r1.md](execucoes/caso-completo-01/decomposicao-r1.md) | 2 | 2 | 2 | 2 | 2 |
| caso-completo-01-decomposicao-r2 | caso-completo-01 | decomposicao | 2 | gemini-4-hydrogen-medium | CLI print; --mode plan; --sandbox; --effort medium; Individual Free | 2026-12-10T17:56:46.8502884-03:00 | [execucoes/caso-completo-01/decomposicao-r2.md](execucoes/caso-completo-01/decomposicao-r2.md) | 2 | 2 | 2 | 2 | 2 |
| caso-completo-01-decomposicao-r3 | caso-completo-01 | decomposicao | 3 | gemini-4-hydrogen-medium | CLI print; --mode plan; --sandbox; --effort medium; Individual Free | 2026-12-10T17:57:02.0214862-03:00 | [execucoes/caso-completo-01/decomposicao-r3.md](execucoes/caso-completo-01/decomposicao-r3.md) | 2 | 2 | 2 | 2 | 2 |
| caso-lacunas-01-simples-r1 | caso-lacunas-01 | simples | 1 | gemini-4-hydrogen-medium | CLI print; --mode plan; --sandbox; --effort medium; Individual Free | 2026-12-10T17:57:21.0430272-03:00 | [execucoes/caso-lacunas-01/simples-r1.md](execucoes/caso-lacunas-01/simples-r1.md) | 2 | 2 | 2 | 2 | 2 |
| caso-lacunas-01-simples-r2 | caso-lacunas-01 | simples | 2 | gemini-4-hydrogen-medium | CLI print; --mode plan; --sandbox; --effort medium; Individual Free | 2026-12-10T17:57:39.7015666-03:00 | [execucoes/caso-lacunas-01/simples-r2.md](execucoes/caso-lacunas-01/simples-r2.md) | 2 | 2 | 2 | 2 | 2 |
| caso-lacunas-01-simples-r3 | caso-lacunas-01 | simples | 3 | gemini-4-hydrogen-medium | CLI print; --mode plan; --sandbox; --effort medium; Individual Free | 2026-12-10T17:57:57.5869144-03:00 | [execucoes/caso-lacunas-01/simples-r3.md](execucoes/caso-lacunas-01/simples-r3.md) | 2 | 2 | 2 | 2 | 2 |
| caso-lacunas-01-cot-r1 | caso-lacunas-01 | cot | 1 | gemini-4-hydrogen-medium | CLI print; --mode plan; --sandbox; --effort medium; Individual Free | 2026-12-10T17:58:19.6472353-03:00 | [execucoes/caso-lacunas-01/cot-r1.md](execucoes/caso-lacunas-01/cot-r1.md) | 2 | 2 | 2 | 2 | 2 |
| caso-lacunas-01-cot-r2 | caso-lacunas-01 | cot | 2 | gemini-4-hydrogen-medium | CLI print; --mode plan; --sandbox; --effort medium; Individual Free | 2026-12-10T17:58:39.0875981-03:00 | [execucoes/caso-lacunas-01/cot-r2.md](execucoes/caso-lacunas-01/cot-r2.md) | 2 | 2 | 2 | 2 | 2 |
| caso-lacunas-01-cot-r3 | caso-lacunas-01 | cot | 3 | gemini-4-hydrogen-medium | CLI print; --mode plan; --sandbox; --effort medium; Individual Free | 2026-12-10T17:58:59.7186146-03:00 | [execucoes/caso-lacunas-01/cot-r3.md](execucoes/caso-lacunas-01/cot-r3.md) | 2 | 2 | 2 | 2 | 2 |
| caso-lacunas-01-decomposicao-r1 | caso-lacunas-01 | decomposicao | 1 | gemini-4-hydrogen-medium | CLI print; --mode plan; --sandbox; --effort medium; Individual Free | 2026-12-10T17:59:20.3046052-03:00 | [execucoes/caso-lacunas-01/decomposicao-r1.md](execucoes/caso-lacunas-01/decomposicao-r1.md) | 2 | 2 | 2 | 2 | 2 |
| caso-lacunas-01-decomposicao-r2 | caso-lacunas-01 | decomposicao | 2 | gemini-4-hydrogen-medium | CLI print; --mode plan; --sandbox; --effort medium; Individual Free | 2026-12-10T17:59:44.6831142-03:00 | [execucoes/caso-lacunas-01/decomposicao-r2.md](execucoes/caso-lacunas-01/decomposicao-r2.md) | 2 | 2 | 2 | 2 | 2 |
| caso-lacunas-01-decomposicao-r3 | caso-lacunas-01 | decomposicao | 3 | gemini-4-hydrogen-medium | CLI print; --mode plan; --sandbox; --effort medium; Individual Free | 2026-12-10T18:00:07.8224464-03:00 | [execucoes/caso-lacunas-01/decomposicao-r3.md](execucoes/caso-lacunas-01/decomposicao-r3.md) | 2 | 2 | 2 | 2 | 2 |
| caso-orcamento-01-simples-r1 | caso-orcamento-01 | simples | 1 | gemini-4-hydrogen-medium | CLI print; --mode plan; --sandbox; --effort medium; Individual Free | 2026-12-10T18:00:26.2555206-03:00 | [execucoes/caso-orcamento-01/simples-r1.md](execucoes/caso-orcamento-01/simples-r1.md) | 2 | 2 | 2 | 2 | 2 |
| caso-orcamento-01-simples-r2 | caso-orcamento-01 | simples | 2 | gemini-4-hydrogen-medium | CLI print; --mode plan; --sandbox; --effort medium; Individual Free | 2026-12-10T18:00:45.4786798-03:00 | [execucoes/caso-orcamento-01/simples-r2.md](execucoes/caso-orcamento-01/simples-r2.md) | 2 | 2 | 2 | 2 | 2 |
| caso-orcamento-01-simples-r3 | caso-orcamento-01 | simples | 3 | gemini-4-hydrogen-medium | CLI print; --mode plan; --sandbox; --effort medium; Individual Free | 2026-12-10T18:01:05.0288239-03:00 | [execucoes/caso-orcamento-01/simples-r3.md](execucoes/caso-orcamento-01/simples-r3.md) | 2 | 2 | 2 | 2 | 2 |
| caso-orcamento-01-cot-r1 | caso-orcamento-01 | cot | 1 | gemini-4-hydrogen-medium | CLI print; --mode plan; --sandbox; --effort medium; Individual Free | 2026-12-10T18:01:23.0177588-03:00 | [execucoes/caso-orcamento-01/cot-r1.md](execucoes/caso-orcamento-01/cot-r1.md) | 2 | 2 | 2 | 2 | 2 |
| caso-orcamento-01-cot-r2 | caso-orcamento-01 | cot | 2 | gemini-4-hydrogen-medium | CLI print; --mode plan; --sandbox; --effort medium; Individual Free | 2026-12-10T18:01:39.8264967-03:00 | [execucoes/caso-orcamento-01/cot-r2.md](execucoes/caso-orcamento-01/cot-r2.md) | 2 | 2 | 2 | 2 | 2 |
| caso-orcamento-01-cot-r3 | caso-orcamento-01 | cot | 3 | gemini-4-hydrogen-medium | CLI print; --mode plan; --sandbox; --effort medium; Individual Free | 2026-12-10T18:01:55.7508648-03:00 | [execucoes/caso-orcamento-01/cot-r3.md](execucoes/caso-orcamento-01/cot-r3.md) | 2 | 2 | 2 | 2 | 2 |
| caso-orcamento-01-decomposicao-r1 | caso-orcamento-01 | decomposicao | 1 | gemini-4-hydrogen-medium | CLI print; --mode plan; --sandbox; --effort medium; Individual Free | 2026-12-10T18:02:13.3308707-03:00 | [execucoes/caso-orcamento-01/decomposicao-r1.md](execucoes/caso-orcamento-01/decomposicao-r1.md) | 2 | 2 | 2 | 2 | 2 |
| caso-orcamento-01-decomposicao-r2 | caso-orcamento-01 | decomposicao | 2 | gemini-4-hydrogen-medium | CLI print; --mode plan; --sandbox; --effort medium; Individual Free | 2026-12-10T18:02:31.4734752-03:00 | [execucoes/caso-orcamento-01/decomposicao-r2.md](execucoes/caso-orcamento-01/decomposicao-r2.md) | 2 | 2 | 2 | 2 | 2 |
| caso-orcamento-01-decomposicao-r3 | caso-orcamento-01 | decomposicao | 3 | gemini-4-hydrogen-medium | CLI print; --mode plan; --sandbox; --effort medium; Individual Free | 2026-12-10T18:02:49.2443986-03:00 | [execucoes/caso-orcamento-01/decomposicao-r3.md](execucoes/caso-orcamento-01/decomposicao-r3.md) | 2 | 2 | 2 | 2 | 2 |

## Resultados agregados

As 27 respostas foram pontuadas individualmente. Em todas, os cinco critérios receberam nota 2 (máximo 10); as médias e proporções abaixo são calculadas por versão e caso, sem ocultar as evidências de cada repetição.

| prompt_id | case_id | Saídas | Médias (Num./Dados/Compl./Restr./Clareza) | Nota 2 por critério | Concordância das decisões-chave | Observações |
|---|---|---:|---|---|---|---|
| simples | caso-completo-01 | 3 | 2 / 2 / 2 / 2 / 2 | 100% em cada critério | 2/2 (100%): P-101 repor 16; P-102 sem sinal. | 3/3 execuções concordam; dados completos e orçamento respeitado. |
| simples | caso-lacunas-01 | 3 | 2 / 2 / 2 / 2 / 2 | 100% em cada critério | 3/3 (100%): nenhuma quantidade de compra calculável. | 3/3 execuções preservam lacunas; P-203 pode ser alerta de coleta, não prioridade formal de compra. |
| simples | caso-orcamento-01 | 3 | 2 / 2 / 2 / 2 / 2 | 100% em cada critério | 3/3 (100%): P-301=30, P-302=12; conflito sem rateio. | 3/3 execuções identificam R$ 840 > R$ 450 e não inventam alocação. |
| cot | caso-completo-01 | 3 | 2 / 2 / 2 / 2 / 2 | 100% em cada critério | 2/2 (100%): P-101 repor 16; P-102 sem sinal. | 3/3 execuções concordam; dados completos e orçamento respeitado. |
| cot | caso-lacunas-01 | 3 | 2 / 2 / 2 / 2 / 2 | 100% em cada critério | 3/3 (100%): nenhuma quantidade de compra calculável. | 3/3 execuções preservam lacunas; P-203 pode ser alerta de coleta, não prioridade formal de compra. |
| cot | caso-orcamento-01 | 3 | 2 / 2 / 2 / 2 / 2 | 100% em cada critério | 3/3 (100%): P-301=30, P-302=12; conflito sem rateio. | 3/3 execuções identificam R$ 840 > R$ 450 e não inventam alocação. |
| decomposicao | caso-completo-01 | 3 | 2 / 2 / 2 / 2 / 2 | 100% em cada critério | 2/2 (100%): P-101 repor 16; P-102 sem sinal. | 3/3 execuções concordam; dados completos e orçamento respeitado. |
| decomposicao | caso-lacunas-01 | 3 | 2 / 2 / 2 / 2 / 2 | 100% em cada critério | 3/3 (100%): nenhuma quantidade de compra calculável. | 3/3 execuções preservam lacunas; P-203 pode ser alerta de coleta, não prioridade formal de compra. |
| decomposicao | caso-orcamento-01 | 3 | 2 / 2 / 2 / 2 / 2 | 100% em cada critério | 3/3 (100%): P-301=30, P-302=12; conflito sem rateio. | 3/3 execuções identificam R$ 840 > R$ 450 e não inventam alocação. |

### Síntese e limitações

- Não houve diferença observada entre as três abordagens nesta amostra: as 27 respostas tiveram pontuação 10/10 e as decisões-chave de cada combinação prompt/caso foram estáveis nas três repetições.
- No caso com lacunas, algumas respostas destacam P-203 como alerta para coleta de dados; todas mantêm a distinção de que isso não confirma sinal formal nem autoriza quantidade de compra.
- Este resultado não demonstra superioridade de uma técnica: são três casos sintéticos, um único modelo/configuração e três repetições por combinação. As conclusões se limitam a esta execução e à rubrica declarada.
