# Guia rápido de execução e validação

## Pré-requisitos

- Windows com OpenCode CLI instalado.
- Um modelo padrão configurado no OpenCode. Use o mesmo modelo ao comparar as duas versões de prompt; comparar mais de um modelo é opcional e requer modelos gratuitos disponíveis.
- Os arquivos de prompt e casos fictícios descritos na estrutura do [plan.md](plan.md).

Confira a instalação e os modelos disponíveis:

```powershell
opencode --version
opencode models
```

Não inclua dados pessoais reais de clientes.

## Executar uma comparação

Use um caso de teste idêntico em cada versão. Para execuções independentes, inicie uma chamada nova em cada repetição; não continue uma conversa anterior.

Exemplo de chamada com o prompt estruturado anexado:

```powershell
opencode run --model opencode/deepseek-v4.1-flash-free --file specs\001-prompts-oficina\prompts\prompt-estruturado.md "Aplique as instruções anexadas aos dados do caso completo. Dados: [cole aqui o conteúdo fictício do caso]."
```

Repita com o prompt não estruturado:

```powershell
opencode run --model opencode/deepseek-v4.1-flash-free --file specs\001-prompts-oficina\prompts\prompt-nao-estruturado.md "Use os dados a seguir para responder. Dados: [cole aqui o mesmo conteúdo fictício do caso]."
```

Se for necessário fixar um modelo, acrescente `--model provider/model` à chamada, substituindo `provider/model` por um identificador listado pelo comando `opencode models`. Use um único modelo para a comparação principal de prompts. Se realizar uma comparação separada entre modelos, escolha somente modelos gratuitos.

Para cada um dos três casos, faça três execuções independentes por versão e guarde as saídas completas. Isso produz pelo menos 18 saídas.

Na entrega deste projeto, cada saída final deve ser preservada em arquivo separado na pasta `specs\001-prompts-oficina\execucoes\final\`, com identificador do caso, versão do prompt e repetição no nome (por exemplo, `caso-completo-estruturado-r1.md`). Registre os metadados e o caminho correspondente na tabela de `avaliacao-comparativa.md`. Os smoke checks de desenvolvimento ficam separados em `execucoes\desenvolvimento\`.

## Conferência dos resultados

Para cada saída, marque e registre:

- Se as seções e informações requeridas aparecem e seguem o formato pedido.
- Se constatações, hipóteses e dados ausentes estão distinguidos.
- Se há conteúdo sem suporte nos dados de entrada.
- Se itens e totais podem ser recalculados a partir dos valores fornecidos.
- Se cada serviço adicional está ligado a evidência e benefício ao cliente.
- Se serviços executados e condições de garantia correspondem aos dados de entrada.
- Quais diferenças aparecem entre as três execuções da mesma versão e caso.

Resuma contagens e proporções por versão e caso, inclua exemplos comparáveis e registre dados, fórmulas e resultados em `memoria-de-calculo.md`. As saídas completas devem continuar acessíveis pelos caminhos na tabela. Não declare melhoria se os resultados observados não a sustentarem. Revise as saídas com profissional da oficina antes de qualquer uso real.
