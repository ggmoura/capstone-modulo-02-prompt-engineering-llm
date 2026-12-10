# Guia rápido de execução e validação

## Preparar o Antigravity CLI

Use o plano gratuito e o mesmo modelo/esforço em todas as respostas. O modelo `gemini-4-hydrogen-medium` foi listado por `agy models`; `agy usage` indicou 100% da cota semanal restante antes da primeira execução. A cota pode acabar antes das 27 chamadas e é renovada semanalmente.

No PowerShell:

```powershell
$Agy = "$env:LOCALAPPDATA\agy\bin\agy.exe"
& $Agy models
& $Agy usage
```

Confirme `gemini-4-hydrogen-medium` no catálogo. Não use `--continue`; cada chamada de `--print` deve começar uma execução independente.

## Fazer uma execução

O CLI deve trabalhar em uma pasta temporária fora do repositório, para não receber o contexto dos arquivos nem editar a entrega. `--mode plan` e `--sandbox` também limitam ações. Execute o exemplo a partir da raiz do repositório; altere somente o prompt, o caso e o caminho de saída em cada repetição:

```powershell
$Agy = "$env:LOCALAPPDATA\agy\bin\agy.exe"
$Model = 'gemini-4-hydrogen-medium'
$RepoRoot = (Get-Location).Path
$PromptFile = 'specs\002-cot-inventory-analysis\prompts\prompt-simples.md'
$CaseFile = 'specs\002-cot-inventory-analysis\casos-de-teste\caso-completo.md'
$OutputFile = 'specs\002-cot-inventory-analysis\execucoes\caso-completo-01\simples-r1.md'
$Prompt = Get-Content -Raw -Encoding UTF8 $PromptFile
$Case = Get-Content -Raw -Encoding UTF8 $CaseFile
$Message = "Execute a instrução do PROMPT abaixo somente sobre os dados do CASO abaixo. Não use contexto de outras conversas, não consulte arquivos ou internet, não use ferramentas e não altere arquivos. Responda somente em texto, seguindo as instruções do prompt.`n`n--- PROMPT ---`n$Prompt`n`n--- CASO ---`n$Case"
$Scratch = Join-Path $env:TEMP ('antigravity-capstone-' + [guid]::NewGuid().ToString('N'))
New-Item -ItemType Directory -Path $Scratch | Out-Null
$Started = Get-Date
Push-Location $Scratch
try {
    $Response = & $Agy --model $Model --effort medium --mode plan --sandbox --print $Message
    $ExitCode = $LASTEXITCODE
}
finally {
    Pop-Location
}
if ($ExitCode -ne 0) { throw "Antigravity CLI falhou; não registre esta resposta na matriz." }
if ($null -eq $Response -or @($Response).Count -eq 0) { throw 'Resposta vazia; não registre esta execução.' }
$OutputPath = Join-Path $RepoRoot $OutputFile
if (Test-Path $OutputPath) { throw "O arquivo já existe; não sobrescreva: $OutputPath" }
New-Item -ItemType Directory -Path (Split-Path $OutputPath) -Force | Out-Null
$Response | Set-Content -Encoding UTF8 $OutputPath
Write-Host "SAVED: $OutputPath"
Write-Host "run_timestamp: $($Started.ToString('o'))"
```

Mantenha o texto do invólucro, o modelo, `--effort medium`, `--mode plan`, `--sandbox` e os demais parâmetros iguais. Para as demais respostas, use cada combinação de prompt/caso três vezes em processos novos e defina um destino único com o formato:

```text
specs/002-cot-inventory-analysis/execucoes/<case-id>/<prompt-id>-r<1|2|3>.md
```

Use os IDs de caso (`caso-completo-01`, `caso-lacunas-01`, `caso-orcamento-01`) e prompt (`simples`, `cot`, `decomposicao`) já indicados na matriz de [avaliacao-comparativa.md](avaliacao-comparativa.md). O mínimo é `3 casos × 3 prompts × 3 repetições = 27 respostas`. Preencha `run_timestamp`, modelo, configurações e caminho da resposta em cada linha da matriz.

Se a cota semanal acabar, pare. Quando ela voltar, continue apenas os caminhos ainda ausentes e não altere modelo, configuração, prompt ou caso. Saídas de testes anteriores ou de desenvolvimento em `execucoes/desenvolvimento/` não contam entre as 27 respostas finais.

## Validar e comparar

1. Recalcule os valores de referência de cada caso segundo [data-model.md](data-model.md) e registre entradas e resultados em `memoria-de-calculo.md` antes de pontuar as respostas.
2. Confira que as três versões receberam exatamente os mesmos dados para cada caso.
3. Avalie todas as saídas com a mesma escala e os cinco critérios da especificação: correção numérica, fidelidade aos dados, completude, respeito às restrições e clareza da recomendação.
4. Compare as três repetições por prompt/caso e reporte concordância nas decisões-chave, resultados individuais e agregados.
5. Preserve respostas brutas sem editá-las. Relate lacunas, conflitos e resultados desfavoráveis; não declare melhoria que os resultados não sustentem.

## Resultado esperado

A entrega contém três prompts independentes, ao menos três casos sintéticos, no mínimo 27 respostas brutas identificadas, avaliação comum de cada resposta e uma memória de cálculo que permita recomputar as referências. Todas as recomendações permanecem sujeitas à revisão humana e não devem ser usadas para iniciar compras reais.
