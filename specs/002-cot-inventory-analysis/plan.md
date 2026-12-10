# Implementation Plan: Comparação de prompts para reposição de estoque

**Branch**: `002-cot-inventory-analysis` (feature metadata; current checkout: `main`) | **Date**: 2026-12-07 | **Spec**: [spec.md](spec.md)

## Summary

Criar uma entrega documental de micro-capstone que compare um prompt simples, um prompt Chain of Thought e um prompt com decomposição para priorizar a reposição de peças de uma oficina. A comparação usará pelo menos três casos sintéticos, três execuções independentes por prompt e caso (mínimo de 27 saídas), o mesmo modelo gratuito do Antigravity e uma rubrica comum. Prompts, casos, respostas brutas e memória de cálculo ficarão em arquivos separados para permitir auditoria e reprodução.

## Technical Context

**Language/Version**: Português (Brasil), Markdown; sem código de aplicação.  
**Primary Dependencies**: Google Antigravity CLI `agy.exe`; `gemini-4-hydrogen-medium` aparece no catálogo da conta gratuita. A cota de agentes é renovada semanalmente e pode limitar o ritmo das execuções. Nenhuma dependência de software adicional.  
**Storage**: Arquivos Markdown no repositório; sem banco de dados.  
**Testing**: Conferência independente dos cálculos de referência, aplicação da mesma rubrica em cada saída e validação da matriz mínima de 3 prompts × 3 casos × 3 repetições.  
**Target Platform**: Windows PowerShell e Google Antigravity CLI; captura das respostas em Markdown no repositório.  
**Project Type**: Micro-capstone documental e experimento comparativo de prompts.  
**Performance Goals**: Não aplicável; não há serviço ou aplicação em produção.  
**Constraints**: Dados de teste sintéticos; plano gratuito do Antigravity; um modelo/configuração por comparação principal; cada CLI run usa `--mode plan --sandbox` em uma pasta temporária fora do repositório; nenhuma compra real; decisões sujeitas a revisão humana; registrar justificativas concisas e verificáveis, sem solicitar transcrição irrestrita de raciocínio interno.  
**Scale/Scope**: Um problema de negócio, três versões de prompt, pelo menos três casos e 27 ou mais saídas identificadas.

## Constitution Check

O arquivo `.specify/memory/constitution.md` contém somente texto de template e marcadores, sem princípios ratificados ou regras de projeto acionáveis.

**Gate: PASS** — Não há princípio constitucional aplicável que conflite com a especificação. A solução permanece documental, sem infraestrutura ou dependências adicionais, usa dados sintéticos e mantém aprovação humana antes de qualquer decisão operacional. A ausência de princípios ratificados foi registrada, sem inventar regras para a constituição.

## Project Structure

```text
repository-root/
└── specs/002-cot-inventory-analysis/
   ├── spec.md
   ├── plan.md
   ├── research.md
   ├── data-model.md
   ├── quickstart.md
   ├── contracts/
   │   └── prompt-evaluation-contract.md
   ├── prompts/
   │   ├── prompt-simples.md
   │   ├── prompt-cot.md
   │   └── prompt-decomposicao.md
   ├── casos-de-teste/
   │   ├── caso-completo.md
   │   ├── caso-dados-ausentes.md
   │   └── caso-restricao-orcamento.md
   ├── execucoes/
   │   └── <caso>/<versao>-r<repeticao>.md
   ├── avaliacao-comparativa.md
   └── memoria-de-calculo.md
```

**Structure Decision**: Manter a entrega dentro da pasta da feature, em documentos Markdown. Prompts, casos, saídas completas e memória de cálculo são artefatos distintos para cumprir os requisitos de comparação e auditoria. Cada chamada independente do Antigravity CLI roda em uma pasta temporária sem os arquivos do repositório, com modo `plan` e sandbox habilitado; as respostas são salvas sem edição nos arquivos de saída. Não há `src/`, API ou testes automatizados de software, pois o escopo não inclui a construção de uma aplicação.

## Design Decisions

- Usar o ponto de reposição como referência numérica: consumo médio diário × prazo de reposição + estoque de segurança explicitamente fornecido.
- Tratar estoque-alvo como dado de política do caso, não inferi-lo. Sem estoque-alvo, não apresentar quantidade numérica de compra.
- Usar `gemini-4-hydrogen-medium` no plano gratuito, com o mesmo esforço de raciocínio, dados e instruções comuns em todas as versões da comparação principal; iniciar um processo `agy --print` novo para cada repetição. Se indisponível, interromper a matriz e atualizar o protocolo antes de trocar modelo.
- Pontuar cada saída com uma rubrica comum de cinco critérios e registrar resultados individuais e agregados, inclusive resultados desfavoráveis.
- Registrar resultados esperados e regras de arredondamento na memória de cálculo antes de avaliar as saídas do modelo.

## Complexity Tracking

Não há violações de princípios constitucionais a justificar. Não se propõe código de aplicação, integração externa, serviço, armazenamento adicional ou ferramenta nova.
