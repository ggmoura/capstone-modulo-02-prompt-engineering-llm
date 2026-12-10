# Contrato de entrada e saída dos prompts

Este é um contrato textual para chamadas manuais pelo Google Antigravity; não é uma API nem um esquema de aplicação.

## Entrada

Cada execução recebe:

1. O conteúdo integral de um único caso sintético.
2. Exatamente um dos três arquivos de prompt.
3. O mesmo modelo (`gemini-4-hydrogen-medium`), o mesmo esforço de raciocínio e as mesmas configurações nas execuções comparadas.

O caso pode conter os campos descritos em [data-model.md](../data-model.md): identificador da peça e unidade, consumo e período, estoque atual, pedidos abertos e pendentes, prazo de reposição, estoque de segurança e estoque-alvo, lote mínimo, múltiplo de embalagem, preço, orçamento e outras restrições explícitas.

## Regras numéricas comuns

As três versões recebem as mesmas definições para evitar que uma diferença de interpretação seja confundida com efeito da técnica:

- Pedidos em aberto são compras confirmadas ainda não recebidas; somam à posição de estoque. Pedidos pendentes são demanda comprometida ainda não atendida; subtraem da posição.
- `posição = estoque_atual + pedidos_em_aberto - pedidos_pendentes`.
- `consumo_médio_diário = consumo_histórico / dias_de_histórico`, somente com período positivo e unidades compatíveis.
- `ponto_de_reposição = consumo_médio_diário × prazo_de_reposição + estoque_de_segurança`; comparar o valor exato, sem arredondá-lo antes de avaliar o sinal `posição <= ponto_de_reposição`.
- Com sinal e estoque-alvo informados: `necessidade_bruta = max(0, estoque_alvo - posição)`. Com embalagem `p` e lote mínimo, `quantidade = ceil(max(necessidade_bruta, lote_mínimo) / p) × p`; com apenas lote mínimo, usar `max(necessidade_bruta, lote_mínimo)`; com apenas embalagem, arredondar para cima ao múltiplo de `p`; sem restrições, manter a necessidade na unidade discreta do item.
- `dias_de_cobertura = posição / consumo_médio_diário`, somente quando o consumo for positivo. Entre candidatos sinalizados, priorizar a menor razão de cobertura para prazo.
- O orçamento é total para o conjunto de itens do caso. Se o custo total exceder o limite, reportar a incompatibilidade sem inventar uma política de alocação.

## Saída mínima comum

As três versões devem responder à mesma decisão e identificar, para cada item:

- prioridade ou estado de reposição, com critério explícito;
- dados fornecidos usados e dados ausentes/conflitantes;
- ponto de reposição e posição de estoque quando calculáveis;
- quantidade sugerida somente quando estoque-alvo e entradas necessárias estiverem disponíveis;
- aplicação de lote mínimo, múltiplo de embalagem, preço e orçamento quando informados;
- limitações, empates e necessidade de aprovação humana.

Pode-se usar tabela Markdown. Valores calculados devem ser identificados como cálculos, não como dados originais.

## Requisitos específicos por abordagem

- **Simples**: instrução direta e sucinta. Não pedir explicitamente Chain of Thought, Few-Shot ou decomposição; manter salvaguardas e campos mínimos comuns.
- **Chain of Thought (CoT)**: orientar análise em etapas e apresentar justificativa concisa, cálculos e premissas relevantes que possam ser verificados. Não solicitar transcrição irrestrita de raciocínio interno.
- **Decomposição**: separar explicitamente validação dos dados, estimativa, aplicação de restrições e priorização; indicar quando uma etapa não puder ser concluída.

## Invariantes

- Não inventar dados, políticas, estoque de segurança, custos ou prioridade operacional.
- Não tratar campo ausente como zero.
- Não apresentar quantidade numérica se o estoque-alvo ou as entradas necessárias estiverem ausentes.
- Não ocultar inconsistências, restrições de orçamento ou arredondamentos.
- Não executar nem simular uma compra real; recomendação exige aprovação humana.
- Não usar dados pessoais ou dados identificáveis de uma empresa.
