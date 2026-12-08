# Pesquisa e decisões: Kit de prompts para oficina mecânica

## Decisões

### D1. Entregar um pacote documental, não uma aplicação

- **Decisão**: Limitar o trabalho a prompts, dados de teste fictícios, resultados experimentais, análise e documentação.
- **Racional**: A spec atende a um micro-capstone de engenharia de prompts e explicitamente exclui criar ou integrar um sistema de oficina.
- **Alternativas consideradas**: Criar um aplicativo de orçamentos ou integrar com um sistema de gestão. Rejeitadas por excederem o objetivo acadêmico e o escopo declarado.

### D2. Usar dois prompts comparáveis em condições iguais

- **Decisão**: Preparar um prompt não estruturado e um estruturado; executar cada um três vezes em cada um de três casos, mantendo o mesmo modelo e os mesmos dados dentro da comparação.
- **Racional**: A comparação controla as entradas e permite observar variabilidade entre execuções sem atribuir diferenças à troca de modelo.
- **Alternativas consideradas**: Comparar somente uma resposta por prompt, ou mudar modelo e prompt ao mesmo tempo. Rejeitadas por oferecerem evidência insuficiente ou confundirem as causas das diferenças.

### D3. Usar três casos complementares

- **Decisão**: Usar um caso com dados completos, um caso com informação incompleta ou conflitante e um caso de recomendação adicional com evidência, incluindo a condição de não recomendar quando não houver justificativa.
- **Racional**: Esses casos cobrem os principais critérios da spec: completude, não fabricação de dados e recomendações alinhadas ao valor para o cliente.
- **Alternativas consideradas**: Usar somente exemplos completos. Rejeitada porque não testaria o comportamento com dados faltantes ou sem oportunidade de serviço adicional.

### D4. Formatar a saída como relatório em Markdown legível

- **Decisão**: Solicitar seções identificáveis, tabelas para itens de orçamento e separação explícita de fatos, hipóteses e lacunas.
- **Racional**: O material é destinado a leitura e comparação humana; a spec pede clareza, itens de orçamento e rastreabilidade, mas não exige integração que justifique saída serializada.
- **Alternativas consideradas**: Exigir JSON ou outro formato de integração. Rejeitada porque nenhuma API ou sistema consumidor faz parte do escopo.

### D5. Medir a consistência com critérios observáveis

- **Decisão**: Registrar por saída conformidade das seções solicitadas, presença de dados inventados, exatidão dos cálculos, evidência de recomendações e diferenças de conteúdo entre repetições; comparar contagens e proporções por versão e caso.
- **Racional**: Métricas observáveis permitem reproduzir a comparação e reportar resultados sem alegar que a estrutura sempre melhora todos os casos.
- **Alternativas consideradas**: Uma avaliação subjetiva geral sem exemplos ou contagens. Rejeitada porque não demonstraria variabilidade de forma verificável.

### D6. Usar OpenCode local e tratar comparação entre modelos como opcional

- **Decisão**: Executar os casos avaliados no OpenCode CLI instalado (versão observada: 2.4.4). Usar o mesmo modelo ao comparar as duas versões de prompt; se o estudo também comparar modelos, escolher apenas modelos gratuitos disponíveis.
- **Racional**: Cumpre a instrução do usuário e reduz variáveis na avaliação de prompts.
- **Alternativas consideradas**: Tornar a comparação entre modelos obrigatória. Rejeitada porque a spec a define como opcional e isso aumentaria o escopo sem necessidade.

### D7. Usar dados sintéticos e restringir conclusões

- **Decisão**: Criar dados fictícios ou anonimizados; registrar os valores fornecidos, fórmulas e resultados; identificar respostas como apoio sujeito a validação de profissional.
- **Racional**: Evita exposição de dados pessoais e evita que hipóteses geradas sejam confundidas com laudo, preço ou garantia confirmados.
- **Alternativas consideradas**: Usar registros reais de clientes ou apresentar saídas como conclusões profissionais. Rejeitadas por privacidade, confiabilidade e limites explícitos da spec.

## Fontes consideradas

- `specs/001-prompts-oficina/spec.md`: escopo, requisitos funcionais, cenários e critérios de sucesso.
- `content-base.txt`: quatro partes do prompt, role opcional, separação entre instrução e dados, reutilização de templates e refinamento iterativo.
- `Micro-capstone exemplo.pdf`: referência de estrutura de entrega, não de domínio de negócio.
- OpenCode CLI instalado: `opencode --version` confirmou v2.4.4; `opencode run --help` confirmou opções `--model` e `--file`; `opencode models --help` confirmou o comando para listar modelos disponíveis. A [documentação oficial do CLI](https://opencode.ai/docs/cli/) descreve `opencode run` como execução não interativa para automação.

## Questões em aberto

Nenhuma. A seleção de um modelo concreto será feita quando os casos forem executados; não é necessário comparar modelos para cumprir a spec.
