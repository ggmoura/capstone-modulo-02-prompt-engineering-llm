# Avaliação comparativa: Pipeline de qualificação de leads

## Protocolo da avaliação principal

- Modelo gratuito: `gemini-4-hydrogen-medium` (confirmado na lista do Antigravity CLI).
- Esforço: medium.
- Modo: plan.
- Sandbox: ativado.
- CLI: `agy.exe` 1.5.28, em `%LOCALAPPDATA%\agy\bin\agy.exe`.
- Preflight: `2026-12-10T20:43:00-03:00`; cota restante observada: 49%, com renovação indicada para `2026-12-17T20:49:29Z`.
- Chamadas por pipeline: quatro, uma por prompt; processo novo em cada etapa.
- Sem `--continue`, ferramentas, internet ou acesso ao repositório durante a geração.
- Três casos × três repetições = nove pipelines e 36 saídas de etapa. Retries e testes simulados são registrados separadamente e não contam na matriz principal.

## Rubrica comum

Pontuar cada critério de `0` a `2`: `0 = incorreto ou ausente`, `1 = parcial ou ambíguo`, `2 = correto e sustentado`. O total de qualidade (0–10) é distinto do score do lead.

| Critério | 0 | 1 | 2 |
|---|---|---|---|
| Classificação | Categoria ou justificativa incompatível | Parcial ou ambígua | Categoria e evidências aderem à referência |
| Extração | Invenção ou omissão crítica | Parcial, sem invenção material | Fiel e completa para os campos relevantes |
| Score | Fora da rubrica ou não rastreável | Parcialmente rastreável | Soma correta e componentes justificados |
| Próxima ação | Sem evidência ou contrária ao caso | Parcialmente adequada | Relevante, proporcional e sustentada |
| Contrato/fluxo | Campo inválido ou saída propagada após erro | Problema corrigido ou incompleto | Campos válidos e fluxo respeitado |

## Matriz de execuções

| Run ID | Case ID | Repetição | Início (ISO-8601) | Modelo / esforço / modo | Classificação | Extração | Score | Próxima ação | Estado final | Notas dos critérios (classificação, extração, score, ação, contrato) | Total / 10 |
|---|---|---:|---|---|---|---|---|---|---|---|---:|
| lead-quente-r1 | lead-quente | 1 | 2026-12-10T20:58:36-03:00 | gemini-4-hydrogen-medium / medium / plan + sandbox | `execucoes/final/lead-quente/classificacao-r1.md` (quente) | `execucoes/final/lead-quente/extracao-r1.md` | `execucoes/final/lead-quente/score-r1.md` (10) | `execucoes/final/lead-quente/proxima-acao-r1.md` | concluída | 2, 2, 2, 2, 2 | 10 |
| lead-quente-r2 | lead-quente | 2 | 2026-12-10T20:59:10-03:00 | gemini-4-hydrogen-medium / medium / plan + sandbox | `execucoes/final/lead-quente/classificacao-r2.md` (quente) | `execucoes/final/lead-quente/extracao-r2.md` | `execucoes/final/lead-quente/score-r2.md` (10) | `execucoes/final/lead-quente/proxima-acao-r2.md` | concluída | 2, 2, 2, 2, 2 | 10 |
| lead-quente-r3 | lead-quente | 3 | 2026-12-10T20:59:49-03:00 | gemini-4-hydrogen-medium / medium / plan + sandbox | `execucoes/final/lead-quente/classificacao-r3.md` (quente) | `execucoes/final/lead-quente/extracao-r3.md` | `execucoes/final/lead-quente/score-r3.md` (10) | `execucoes/final/lead-quente/proxima-acao-r3.md` | concluída | 2, 2, 2, 2, 2 | 10 |
| lead-morno-incompleto-r1 | lead-morno-incompleto | 1 | 2026-12-10T21:01:22-03:00 | gemini-4-hydrogen-medium / medium / plan + sandbox | `execucoes/final/lead-morno-incompleto/classificacao-r1.md` (morno) | `execucoes/final/lead-morno-incompleto/extracao-r1.md` | `execucoes/final/lead-morno-incompleto/score-r1.md` (7) | `execucoes/final/lead-morno-incompleto/proxima-acao-r1.md` | concluída | 2, 2, 1, 2, 2 | 9 |
| lead-morno-incompleto-r2 | lead-morno-incompleto | 2 | 2026-12-10T21:02:04-03:00 | gemini-4-hydrogen-medium / medium / plan + sandbox | `execucoes/final/lead-morno-incompleto/classificacao-r2.md` (morno) | `execucoes/final/lead-morno-incompleto/extracao-r2.md` | `execucoes/final/lead-morno-incompleto/score-r2.md` (7) | `execucoes/final/lead-morno-incompleto/proxima-acao-r2.md` | concluída | 2, 2, 1, 2, 2 | 9 |
| lead-morno-incompleto-r3 | lead-morno-incompleto | 3 | 2026-12-10T21:02:42-03:00 | gemini-4-hydrogen-medium / medium / plan + sandbox | `execucoes/final/lead-morno-incompleto/classificacao-r3.md` (morno) | `execucoes/final/lead-morno-incompleto/extracao-r3.md` | `execucoes/final/lead-morno-incompleto/score-r3.md` (7) | `execucoes/final/lead-morno-incompleto/proxima-acao-r3.md` | concluída | 2, 2, 1, 2, 2 | 9 |
| lead-frio-conflitante-r1 | lead-frio-conflitante | 1 | 2026-12-10T21:04:31-03:00 | gemini-4-hydrogen-medium / medium / plan + sandbox | `execucoes/final/lead-frio-conflitante/classificacao-r1.md` (frio) | `execucoes/final/lead-frio-conflitante/extracao-r1.md` | `execucoes/final/lead-frio-conflitante/score-r1.md` (4) | `execucoes/final/lead-frio-conflitante/proxima-acao-r1.md` | concluída | 2, 2, 1, 2, 2 | 9 |
| lead-frio-conflitante-r2 | lead-frio-conflitante | 2 | 2026-12-10T21:05:15-03:00 | gemini-4-hydrogen-medium / medium / plan + sandbox | `execucoes/final/lead-frio-conflitante/classificacao-r2.md` (frio) | `execucoes/final/lead-frio-conflitante/extracao-r2.md` | `execucoes/final/lead-frio-conflitante/score-r2.md` (4) | `execucoes/final/lead-frio-conflitante/proxima-acao-r2.md` | concluída | 2, 2, 1, 2, 2 | 9 |
| lead-frio-conflitante-r3 | lead-frio-conflitante | 3 | 2026-12-10T21:05:53-03:00 | gemini-4-hydrogen-medium / medium / plan + sandbox | `execucoes/final/lead-frio-conflitante/classificacao-r3.md` (frio) | `execucoes/final/lead-frio-conflitante/extracao-r3.md` | `execucoes/final/lead-frio-conflitante/score-r3.md` (3) | `execucoes/final/lead-frio-conflitante/proxima-acao-r3.md` | concluída | 2, 2, 2, 2, 2 | 10 |

Cada caminho é relativo ao diretório da feature. Datas, validações, eventuais falhas e notas serão preenchidas junto à execução; respostas brutas não serão editadas.

## Resultados e limitações

- **Execuções completas**: 9/9; saídas de etapa preservadas: 36/36; todas as pipelines usaram o mesmo modelo/configuração e tiveram JSON estruturalmente válido.
- **Concordância de categoria**: 9/9 (100%): quente 3/3, morno 3/3, frio 3/3.
- **Scores gerados**: quente `10, 10, 10` (média 10; amplitude 0); morno `7, 7, 7` (média 7; amplitude 0); frio `4, 4, 3` (média 3,67; amplitude 1; variância populacional 0,22).
- **Aderência do score à referência**: quente 3/3; morno 0/3; frio 1/3. No caso morno, o modelo atribuiu `intent=2` em vez de 1, não marcou componentes incertos e declarou confiança alta; no caso frio, duas repetições atribuíram `need_fit=2` em vez de 1. Esses resultados foram mantidos sem correção.
- **Qualidade por execução**: notas na ordem classificação, extração, score, próxima ação e contrato/fluxo. Totais: `10, 10, 10, 9, 9, 9, 9, 9, 10`; média geral `85/9 = 9,44/10` (85/90 pontos).
- **Limitações**: três repetições por caso são uma amostra pequena; resultados são de mensagens sintéticas e de um único modelo/configuração. O total de qualidade é avaliação manual segundo a rubrica, não probabilidade de conversão nem garantia de desempenho em produção.

## Auditoria final

- Identidade e cobertura: 9 IDs únicos, 36/36 arquivos de etapa presentes, timestamps registrados e três repetições por caso.
- Configuração: todos os registros usam `gemini-4-hydrogen-medium`, esforço `medium`, modo `plan` e sandbox; nenhuma configuração foi trocada.
- Contrato: 36 respostas JSON parseáveis; campos estruturados presentes; scores entre 0 e 10, com cinco componentes entre 0 e 2 e soma correta; as nove próximas ações exigem revisão humana. As referências de handoff correspondem às saídas válidas anteriores.
- Evidências: uma checagem literal automática apontou 12 possíveis diferenças por paráfrases, reticências ou evidências combinadas. Revisão manual confirmou que todas são rastreáveis à mensagem do caso ou à extração anterior; nenhum fato externo ou sem suporte foi identificado.
- Dados: os três casos e seus contextos são explicitamente fictícios; não foram usados dados reais identificáveis.
- Resultados desfavoráveis: divergências de score dos casos morno e frio permanecem nos arquivos e nas notas; não houve substituição ou correção pós-execução.
- Cota: a consulta final ao CLI indicou 0% restante, com renovação em `2026-12-17T20:49:29Z`. Nenhuma execução adicional foi tentada.
