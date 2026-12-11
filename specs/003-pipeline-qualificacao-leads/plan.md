# Implementation Plan: Pipeline de qualificação de leads

**Branch**: `003-pipeline-qualificacao-leads` (feature metadata; current checkout: `main`) | **Date**: 2026-12-10 | **Spec**: [spec.md](spec.md)

## Summary

Criar uma entrega documental de micro-capstone com quatro prompts independentes, encadeados por resultados validados: classificação frio/morno/quente, extração de dados da mensagem, score de 0 a 10 e sugestão de próxima ação. A avaliação será executada no Antigravity com um modelo gratuito fixo, usando pelo menos três casos sintéticos em três repetições, e registrará cada saída, a variação e a memória de cálculo. Uma saída inválida recebe uma tentativa de correção; se continuar inválida, a sequência para e solicita revisão humana.

## Technical Context

- **Language/Version**: Português (Brasil) e Markdown; sem código de aplicação.
- **Primary Dependencies**: Google Antigravity CLI `agy.exe` 1.5.28, disponível em `%LOCALAPPDATA%\agy\bin\agy.exe`; modelo gratuito `gemini-4-hydrogen-medium` para a comparação principal.
- **Storage**: Arquivos Markdown no repositório; sem banco de dados.
- **Testing**: Execução manual dos quatro prompts em sequência, conferência das saídas com o contrato e avaliação comum das repetições; sem framework de testes de software.
- **Target Platform**: Windows PowerShell e Google Antigravity CLI.
- **Project Type**: Micro-capstone documental e experimento reproduzível de prompt pipeline.
- **Performance Goals**: Não aplicável; não há aplicação ou serviço em produção.
- **Constraints**: Quatro prompts com uma responsabilidade cada; entradas sintéticas; score baseado somente em informações extraídas; um retry por saída inválida e interrupção com revisão humana após falha persistente; modelo e configurações constantes na avaliação principal; sem contato automático com leads. A cota do Antigravity pode exigir que a avaliação seja pausada e retomada sem mudar o protocolo.
- **Scale/Scope**: Um pipeline, quatro prompts, pelo menos três casos e três repetições por caso: nove execuções completas, no mínimo 36 saídas de etapa, mais verificações documentadas de recuperação de erro.

## Constitution Check

`.specify/memory/constitution.md` contém somente placeholders de template; não há princípios ratificados ou regras de projeto acionáveis.

**Gate: PASS** — Não há regra constitucional aplicável que conflite com a especificação. A solução é documental, não introduz dependências de aplicação, usa dados sintéticos e mantém revisão humana nas decisões de vendas. A ausência de princípios ratificados é registrada sem inventar governança.

**Post-design re-check: PASS** — O desenho continua limitado a arquivos documentais e execuções isoladas de prompts. Não adiciona integração, persistência de aplicação ou automação de contato que exija uma exceção de governança.

## Project Structure

### Documentation (this feature)

```text
specs/003-pipeline-qualificacao-leads/
├── spec.md
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/
│   └── prompt-pipeline-contract.md
├── prompts/
│   ├── prompt-01-classificacao.md
│   ├── prompt-02-extracao.md
│   ├── prompt-03-score.md
│   └── prompt-04-proxima-acao.md
├── casos-de-teste/
│   ├── lead-quente.md
│   ├── lead-morno-incompleto.md
│   ├── lead-frio-conflitante.md
│   └── erros/
│       ├── classificacao.md
│       ├── extracao.md
│       ├── score.md
│       └── proxima-acao.md
├── execucoes/
│   ├── desenvolvimento/
│   └── final/
├── avaliacao-comparativa.md
└── memoria-de-calculo.md
```

**Structure Decision**: Manter todos os materiais na pasta da feature. Os quatro prompts, casos sintéticos, saídas brutas, avaliação e memória de cálculo ficam em arquivos separados para facilitar uso, auditoria e reprodução. O contrato descreve o formato de entrada/saída e as regras de transição entre prompts. Não haverá `src/`, serviço, integração ou testes automatizados de aplicação; os testes deste escopo são execuções documentadas dos prompts e verificações de seus resultados.

## Design Decisions

- **Orquestração manual e explícita**: Cada etapa será uma chamada independente do Antigravity CLI. A chamada seguinte recebe o texto da mensagem e os resultados anteriores que forem necessários; não usar continuação implícita de conversa. Isso deixa cada transferência de contexto visível e reproduzível.
- **Saída estruturada**: Cada prompt produzirá campos rotulados em JSON estrito para validação manual consistente. O contrato definirá campos requeridos, enums, limites numéricos e os campos anteriores que devem ser encaminhados.
- **Classificação contextual**: As definições de frio, morno e quente serão convenções documentadas para os casos do micro-capstone, não regras universais de vendas. A classificação citará evidências e indicará confiança baixa quando a mensagem não sustentar uma conclusão.
- **Rubrica do score**: Usar cinco fatores com valores de 0 a 2: clareza/aderência da necessidade, intenção expressa, urgência/prazo, autoridade de decisão e prontidão de orçamento. Somar os fatores para obter 0–10; evidência explicitamente negativa vale 0, parcial vale 1, positiva e explícita vale 2, e informação desconhecida recebe 1 neutro e é marcada como desconhecida. O resultado também informa a quantidade de fatores desconhecidos, para não confundir dado ausente com evidência negativa.
- **Recuperação**: Validar a resposta antes de encaminhá-la. Em caso de formato ou conteúdo inválido, fazer uma única chamada de correção; se persistir, registrar estado interrompido, preservar os resultados válidos e encaminhar para revisão humana. Não há score de fallback nem preenchimento aleatório.
- **Avaliação**: Fixar os mesmos casos, prompts, modelo e configurações nas três repetições principais. A rubrica comparativa registrará resultados por etapa, concordância da classificação e variação do score, além de desvios, falhas e limites. Os testes de erro ficam identificados separadamente da matriz principal.
- **Modelo**: Usar `gemini-4-hydrogen-medium`, listado pela CLI no ambiente e previamente utilizado no capstone anterior. A comparação com outros modelos gratuitos é opcional; se o modelo escolhido deixar de estar disponível, registrar o bloqueio e atualizar o protocolo antes de trocar modelo.
- **Execução isolada**: Usar `agy.exe --print` em processo novo para cada etapa, com `--mode plan --sandbox`, sem `--continue`, sem ferramentas e com diretório de trabalho temporário fora do repositório. Isso evita incluir contexto não previsto ou alterar arquivos do projeto.

## Complexity Tracking

Não há violações constitucionais a justificar. Não se propõe código de aplicação, serviço, armazenamento adicional, integração externa ou ferramenta nova.
