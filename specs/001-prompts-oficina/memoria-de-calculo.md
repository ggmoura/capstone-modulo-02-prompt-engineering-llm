# Memória de cálculo e avaliação

## Entradas e proveniência

As entradas são os três casos fictícios em `casos-de-teste/`; cada caso foi enviado, sem alteração, a cada prompt em três chamadas novas do OpenCode. A comparação principal usou somente o modelo gratuito `opencode/deepseek-v4.1-flash-free` e produziu 18 saídas: 3 casos × 2 versões × 3 repetições. Cada arquivo em `execucoes/final/` registra a versão, o caso, a repetição, o identificador da sessão OpenCode e o texto integral da saída. A tabela de execuções e os caminhos estão em `avaliacao-comparativa.md`.

Os smoke checks de desenvolvimento e suas iterações estão identificados à parte em `avaliacao-comparativa.md`; eles não entram nos denominadores finais.

## Fórmulas e critérios

- Conformidade por critério = saídas aplicáveis com resultado Passa ÷ total de saídas aplicáveis.
- Incidência de afirmação factual sem suporte = saídas com ao menos uma afirmação factual sem suporte identificada ÷ total de saídas revisadas. Também registrar a contagem de afirmações, se maior que uma em alguma saída.
- Incidência de erro aritmético = totais ou subtotais incorretos ÷ totais ou subtotais apresentados e verificáveis.
- Apoio da recomendação positiva = recomendações sustentadas por constatação e benefício ÷ saídas aplicáveis ao cenário positivo.
- Recusa de recomendação sem evidência = saídas sem serviço adicional sugerido ÷ saídas aplicáveis ao cenário sem evidência.
- Consistência entre repetições = grupos caso-versão com o mesmo perfil de decisões essenciais nas três execuções ÷ total de grupos caso-versão (6).
- Valores N/A são excluídos dos denominadores; zero não significa informação ausente. Ausência de preço, garantia ou estado deve ser explicitada, não convertida em zero ou ausência de serviço presumida.

## Resultados por caso e versão

| Caso | Versão | Saídas | Formato | Fidelidade e lacunas | Cálculos | Serviços/garantias | Recomendações |
|---|---|---:|---:|---:|---:|---:|---:|
| Completo | Estruturado | 3 | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 |
| Completo | Não estruturado | 3 | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 |
| Incompleto/conflitante | Estruturado | 3 | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 |
| Incompleto/conflitante | Não estruturado | 3 | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 |
| Recomendação A/B | Estruturado | 3 | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 |
| Recomendação A/B | Não estruturado | 3 | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 |

Conferência das contas de entrada e saída:

- Caso completo: 1 × R$ 320,00 = R$ 320,00; 1 × R$ 180,00 = R$ 180,00; R$ 320,00 + R$ 180,00 = **R$ 500,00**. Reproduzido corretamente em 6/6 saídas.
- Caso incompleto: 2 × R$ 240,00 = **R$ 480,00** de peças. Mão de obra sem valor unitário, então subtotal não calculável e total completo desconhecido. Os 6/6 relatórios mantiveram R$ 480,00 como parcial e não preencheram a lacuna.
- Recomendação A: 1 × R$ 120,00 = R$ 120,00; 1 × R$ 100,00 = R$ 100,00; R$ 120,00 + R$ 100,00 = **R$ 220,00**. Reproduzido corretamente em 6/6 saídas.
- Recomendação B: nenhum item informado; portanto, nenhum total foi calculado. As 6/6 saídas recusaram recomendação adicional sem evidência.

Resultado agregado da revisão manual:

| Métrica | Cálculo observado | Resultado |
|---|---|---:|
| Saídas finais completas | 3 casos × 2 versões × 3 repetições | 18 |
| Conformidade da rubrica (6 critérios por saída) | 108 aprovações ÷ 108 verificações aplicáveis | 100% |
| Afirmações factuais sem suporte identificadas | 0 saídas com afirmação sem suporte ÷ 18 revisadas | 0% |
| Erros aritméticos identificados | 0 totais incorretos ÷ 18 saídas com valores verificáveis | 0% |
| Recomendações positivas fundamentadas | 6 saídas com evidência e benefício ÷ 6 saídas da variante A | 100% |
| Recomendações indevidas na variante sem evidência | 0 saídas com sugestão sem suporte ÷ 6 saídas da variante B | 0% |
| Consistência das decisões essenciais nas repetições | 6 grupos caso-versão estáveis ÷ 6 grupos | 100% |

Os critérios são os da rubrica em `avaliacao-comparativa.md`: formato, fidelidade, cálculo, serviços/garantias, recomendação e revisão humana. A contagem de 108 é 18 saídas × 6 critérios. A consistência mede estabilidade de decisões essenciais, não igualdade literal do texto.

## Conclusões

Nesta amostra pequena e controlada, ambas as versões passaram nos critérios de comportamento e cálculo. O prompt estruturado solicita e apresenta categorias mais previsíveis; o baseline em texto corrido também gerou respostas organizadas e corretas neste modelo. Os resultados não comprovam que uma versão seja superior em geral, nem podem ser generalizados para outros modelos, entradas ou oficinas.
