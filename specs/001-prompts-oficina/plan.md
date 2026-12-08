# Implementation Plan: Kit de prompts para oficina mecânica

**Branch**: `001-prompts-oficina` | **Date**: 2026-12-07 | **Spec**: [spec.md](spec.md)

**Input**: Especificação da feature em `specs/001-prompts-oficina/spec.md`

## Summary

Produzir um pacote documental de micro-capstone para oficina mecânica: dois prompts independentes (baseline não estruturado e versão estruturada), casos de teste fictícios, avaliação comparativa de três execuções por prompt e caso, justificativas das decisões de design e memória de cálculo separada. O uso do OpenCode é obrigatório para as execuções avaliadas; comparação entre modelos é opcional e, se realizada, usa apenas modelos gratuitos disponíveis.

## Technical Context

**Language/Version**: N/A — conteúdo e prompts em português, sem código de aplicação

**Primary Dependencies**: OpenCode CLI v2.4.4 para executar e registrar as avaliações; sem bibliotecas de software

**Storage**: Arquivos Markdown no diretório da feature

**Testing**: Avaliação manual de prompts em três casos fictícios, com três execuções independentes de cada versão por caso (18 saídas no mínimo); conferência de estrutura, fatos, cálculos, recomendações e variabilidade

**Target Platform**: Ambiente local Windows com OpenCode instalado

**Project Type**: Pacote documental de engenharia de prompts

**Performance Goals**: N/A — não há serviço ou processamento de produção

**Constraints**: Não usar dados pessoais reais; não inventar dados ausentes; exigir validação profissional antes de usar saídas como diagnóstico, orçamento aprovado ou garantia; manter cada prompt separado da memória de cálculo; manter as duas versões sob as mesmas condições de teste

**Scale/Scope**: Dois prompts, três casos representativos, três execuções por versão e caso, registro das 18 ou mais saídas; sem aplicação ou integração com sistemas da oficina

## Constitution Check

**GATE**: PASS WITH NOTE — `.specify/memory/constitution.md` contém somente placeholders de template e não estabelece princípios ou regras ratificados que possam ser avaliados como gates. O plano segue os limites e requisitos explícitos da spec: documentação apenas, exemplos fictícios/anonimizados, rastreabilidade de valores e validação humana.

## Phase 0 Research

Decisões e fundamentação estão em [research.md](research.md). Não há dependências de código, integrações externas obrigatórias ou decisões técnicas em aberto. A interface de execução local do OpenCode foi verificada na versão disponível; os comandos necessários estão documentados em [quickstart.md](quickstart.md).

## Phase 1 Design

- Modelo de dados e validações: [data-model.md](data-model.md)
- Contrato de entrada e saída dos prompts: [contracts/prompt-contract.md](contracts/prompt-contract.md)
- Guia de execução e validação: [quickstart.md](quickstart.md)

### Project Structure

```text
specs/001-prompts-oficina/
├── spec.md
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/
│   └── prompt-contract.md
├── prompts/
│   ├── prompt-nao-estruturado.md
│   └── prompt-estruturado.md
├── casos-de-teste/
│   ├── caso-completo.md
│   ├── caso-incompleto.md
│   └── caso-recomendacao.md
├── execucoes/
│   ├── desenvolvimento/
│   └── final/
├── avaliacao-comparativa.md
└── memoria-de-calculo.md
```

**Structure Decision**: O projeto é composto somente por documentos de entrega e validação. Os dois prompts ficam em arquivos próprios; os casos de avaliação são reutilizáveis; a comparação e a memória de cálculo permanecem separadas dos textos dos prompts. Não há diretórios de código-fonte ou testes automatizados.

## Constitution Check — Post-Design

**GATE**: PASS WITH NOTE — o design permanece documental, não introduz sistemas ou dependências além do OpenCode exigido para execução e não contradiz princípios ratificados (nenhum foi definido no arquivo de constituição). Dados fictícios/anonimizados, validação profissional e rastreabilidade dos cálculos são critérios de aceitação do pacote.

## Complexity Tracking

Não há violações de gates que exijam justificativa.
