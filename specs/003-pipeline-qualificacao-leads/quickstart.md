# Guia rápido de execução e validação

## Pré-requisitos

- Windows PowerShell e Antigravity CLI instalado em `%LOCALAPPDATA%\agy\bin\agy.exe`.
- Autenticação ativa no Antigravity e um modelo gratuito disponível.
- Casos sintéticos, quatro prompts e contrato da pipeline preparados nesta pasta de feature.
- Não usar mensagens reais ou dados que identifiquem leads ou empresas.

Confirme o ambiente antes de executar:

```powershell
$Agy = Join-Path $env:LOCALAPPDATA 'agy\bin\agy.exe'
& $Agy --version
& $Agy models
& $Agy usage
```

Use `gemini-4-hydrogen-medium` se continuar disponível no plano gratuito. Registre o nome exato do modelo e o esforço utilizado. Se o modelo ou a cota não estiver disponível, interrompa e registre o bloqueio; não substitua modelo no meio da matriz.

**Limitação observada nesta entrega (2026-12-10)**: após as nove pipelines principais e os testes de correção, a cota consultada ficou em 0%; a renovação indicada pelo CLI é `2026-12-17T20:49:29Z`. Não é possível executar chamadas adicionais até a renovação ou liberação de cota.

## Executar uma pipeline

1. Abra um caso sintético e os quatro prompts, seguindo o [contrato](contracts/prompt-pipeline-contract.md) e as definições de campos e score no [modelo de dados](data-model.md).
2. Execute o prompt 1 com a mensagem original e salve a resposta bruta.
3. Valide todos os campos do resultado. Só então use mensagem original e classificação válida na entrada do prompt 2.
4. Repita validação e transferência para os prompts 3 e 4. Cada etapa é uma chamada CLI nova, sem `--continue`; encaminhe explicitamente as saídas anteriores necessárias.
5. Execute cada chamada em processo isolado, com modo plan e sandbox, a partir de uma pasta temporária fora do repositório. Para prompts multilinha, use `subprocess.run` com a mensagem como um único elemento de `argv`; isso evita que o PowerShell divida o prompt em vários argumentos:

```python
import os
import subprocess
import tempfile
from pathlib import Path

agy = Path(os.environ["LOCALAPPDATA"]) / "agy" / "bin" / "agy.exe"
model = "gemini-4-hydrogen-medium"
prompt = Path("prompts/prompt-01-classificacao.md").read_text(encoding="utf-8")
mensagem_original = "<mensagem do caso sintetico>"
message = f"{prompt}\n\n--- MENSAGEM ---\n{mensagem_original}"

with tempfile.TemporaryDirectory(prefix="lead-capstone-") as scratch:
    result = subprocess.run(
        [
            str(agy), "--model", model, "--effort", "medium",
            "--mode", "plan", "--sandbox", "--print", message,
        ],
        cwd=scratch,
        capture_output=True,
        text=True,
        encoding="utf-8",
        errors="replace",
        timeout=900,
    )
if result.returncode != 0:
    raise RuntimeError(f"Antigravity falhou: {result.stderr}")
response = result.stdout
```

Use uma mensagem equivalente para cada etapa, incluindo somente as entradas permitidas pelo contrato. O exemplo assume que `mensagem_original` contém o texto do caso. Não use ferramentas, arquivos do repositório, internet ou conversas anteriores durante a análise. Preserve a resposta CLI sem editar e salve uma saída individual para cada etapa e repetição, registrando também data/hora, modelo, esforço, caso, etapa e tentativa.

## Matriz principal

Use no mínimo três casos — um com sinais de lead quente, um morno com lacunas de informação e um frio com sinal fraco ou contraditório — e execute cada caso três vezes. Isso gera no mínimo nove pipelines completas e 36 saídas de etapa. Mantenha caso, prompts, modelo, esforço e instruções iguais entre repetições.

Organize as respostas brutas em `execucoes/final/<case-id>/<stage-id>-r<1|2|3>.md`. Registre eventuais correções em arquivo próprio ou junto à execução, sempre distinguindo tentativa inicial e correção. Execuções exploratórias ficam em `execucoes/desenvolvimento/` e não contam na matriz final.

## Verificar recuperação de erros

Para cada contrato de etapa, use a fixture correspondente em `casos-de-teste/erros/` para verificar campos ausentes, classificação fora do enum, extração sem evidência, score fora de faixa ou soma incorreta e ação sem sustentação. Em cada caso inválido, registre a validação e solicite exatamente uma correção. Se a saída corrigida continuar inválida, interrompa sem executar etapa posterior, preserve resultados anteriores como parciais e marque revisão humana. Identifique separadamente qualquer teste de fluxo simulado; não o contabilize como resposta real de modelo.

## Avaliar e registrar

1. Registre os casos de referência e os cinco componentes do score na [memória de cálculo](memoria-de-calculo.md) antes de pontuar respostas.
2. Use a mesma rubrica de cinco critérios e escala `0 = incorreto/ausente`, `1 = parcial/ambíguo`, `2 = correto e sustentado` para todas as saídas.
3. Mantenha as notas individuais, total de qualidade, classificação de referência, score esperado, score gerado, conflitos, tentativas de correção e limitações.
4. Compare concordância de classificação e variação dos scores nas três repetições. Apresente resultados individuais e agregados sem eliminar resultados desfavoráveis.
5. Se comparar outros modelos gratuitos, crie uma matriz separada e não misture suas saídas à comparação principal.

## Resultado esperado

A entrega contém quatro prompts separados, pelo menos três casos sintéticos, ao menos 36 saídas principais identificadas, documentação do caminho normal e dos erros, avaliação reproduzível e memória de cálculo separada. Toda classificação, score e próxima ação continua sujeita a revisão humana.
