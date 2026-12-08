---

description: "Task list for the Oficina prompt engineering capstone"
---

# Tasks: Kit de prompts para oficina mecânica

**Input**: Design documents in `specs/001-prompts-oficina/`

**Prerequisites**: `plan.md`, `spec.md`, `research.md`, `data-model.md`, `contracts/prompt-contract.md`, and `quickstart.md`

**Tests**: The specification explicitly requires OpenCode prompt executions and a comparison. No software unit or integration tests are required for this documentation-only project.

**Organization**: Tasks are grouped by user story. Final comparison depends on the prompts and test cases produced by the preceding stories.

## Format: `- [ ] [TaskID] [P?] [Story?] Description with file path`

- **[P]**: Tasks can run in parallel because they edit different files and have no incomplete dependencies.
- **[Story]**: User-story label for story-phase tasks; setup, foundational, and polish tasks do not carry a story label.
- Each task names the exact project-relative file path to create, update, or validate.

## Phase 1: Setup

**Purpose**: Create the planned deliverable files and headings before content is added.

- [X] T001 Create the document skeletons at `specs/001-prompts-oficina/prompts/prompt-nao-estruturado.md`, `specs/001-prompts-oficina/prompts/prompt-estruturado.md`, `specs/001-prompts-oficina/casos-de-teste/caso-completo.md`, `specs/001-prompts-oficina/casos-de-teste/caso-incompleto.md`, `specs/001-prompts-oficina/casos-de-teste/caso-recomendacao.md`, `specs/001-prompts-oficina/avaliacao-comparativa.md`, and `specs/001-prompts-oficina/memoria-de-calculo.md`, using headings that match the contract and plan without adding invented case results.

---

## Phase 2: Foundational

**Purpose**: Establish one shared evaluation rubric and run ledger used by every story.

- [X] T002 Define the shared output-compliance rubric, run identifiers, and blank per-case/per-version result tables in `specs/001-prompts-oficina/avaliacao-comparativa.md`, referencing the criteria in `specs/001-prompts-oficina/contracts/prompt-contract.md`.

**Checkpoint**: The document structure and shared evaluation criteria are ready before story-specific prompt and case content is written.

---

## Phase 3: User Story 1 - Gerar diagnóstico e orçamento claros (Priority: P1)

**Goal**: Produce a reusable structured prompt and a complete synthetic diagnostic-and-estimate case.

**Independent Test**: In OpenCode, run the structured prompt with the complete and incomplete/conflicting cases; verify that supplied findings are distinguished from hypotheses, the estimate is itemized, totals are reproducible, and absent or conflicting values are not invented or silently resolved.

### Implementation for User Story 1

- [X] T003 [P] [US1] Create complete and incomplete/conflicting synthetic diagnostic-and-estimate cases in `specs/001-prompts-oficina/casos-de-teste/caso-completo.md` and `specs/001-prompts-oficina/casos-de-teste/caso-incompleto.md`, applying the canonical definitions and validations in `specs/001-prompts-oficina/data-model.md` for `Caso de avaliação.identificador`, `Caso de avaliação.descrição`, `Caso de avaliação.dados do veículo`, `Caso de avaliação.data`, `Caso de avaliação.quilometragem`, `Caso de avaliação.sintomas`, `Caso de avaliação.observações de inspeção`, `Caso de avaliação.dados ausentes ou conflitantes`, `Item de orçamento.descrição`, `Item de orçamento.categoria`, `Item de orçamento.quantidade`, `Item de orçamento.valor unitário`, `Item de orçamento.subtotal`, and `Item de orçamento.origem do valor`.
- [X] T004 [P] [US1] Write the first complete version of the structured prompt in `specs/001-prompts-oficina/prompts/prompt-estruturado.md`, separating instruction, context, data, and output format and using the diagnosis-and-estimate requirements in `specs/001-prompts-oficina/contracts/prompt-contract.md`; follow the canonical definitions for `Prompt.versão`, `Prompt.texto`, `Prompt.objetivo`, `Prompt.papel`, `Prompt.campos de entrada`, and `Prompt.formato de saída esperado` in `specs/001-prompts-oficina/data-model.md`.
- [X] T005 [US1] Run the structured prompt in OpenCode with `specs/001-prompts-oficina/casos-de-teste/caso-completo.md` and `specs/001-prompts-oficina/casos-de-teste/caso-incompleto.md`, verify that the diagnosis separates supplied findings from hypotheses and that estimate totals are reproducible without inventing or silently resolving missing/conflicting data, then record these development smoke checks in `specs/001-prompts-oficina/avaliacao-comparativa.md` separately from the final repeated comparison.

**Checkpoint**: User Story 1 can be tested using only the structured prompt and the complete or incomplete case.

---

## Phase 4: User Story 2 - Acompanhar serviços e garantias (Priority: P2)

**Goal**: Keep each reported service state and each part/service warranty distinct and traceable to input data.

**Independent Test**: Run the structured prompt with completed and pending services and different piece/service warranty terms; verify states, terms, and missing values are represented separately without assumptions.

### Implementation for User Story 2

- [X] T006 [P] [US2] Extend `specs/001-prompts-oficina/casos-de-teste/caso-completo.md` with synthetic completed and pending services and distinct piece/service warranty terms, following `specs/001-prompts-oficina/data-model.md` for `Registro de serviço.descrição`, `Registro de serviço.estado informado`, `Registro de serviço.data`, `Registro de serviço.observação relacionada`, `Registro de serviço.vínculo com itens do orçamento`, `Termo de garantia.item coberto`, `Termo de garantia.prazo`, `Termo de garantia.início ou data de referência`, `Termo de garantia.condições`, and `Termo de garantia.fonte da informação`.
- [X] T007 [P] [US2] Extend `specs/001-prompts-oficina/prompts/prompt-estruturado.md` with the service-status and separate warranty output rules from `specs/001-prompts-oficina/contracts/prompt-contract.md`, applying the canonical field constraints for `Registro de serviço.descrição`, `Registro de serviço.estado informado`, `Registro de serviço.data`, `Registro de serviço.observação relacionada`, `Registro de serviço.vínculo com itens do orçamento`, `Termo de garantia.item coberto`, `Termo de garantia.prazo`, `Termo de garantia.início ou data de referência`, `Termo de garantia.condições`, and `Termo de garantia.fonte da informação` in `specs/001-prompts-oficina/data-model.md`.
- [X] T008 [US2] Run the structured prompt in OpenCode with `specs/001-prompts-oficina/casos-de-teste/caso-completo.md`, verify that the output preserves service states and keeps piece and service warranties distinct, and record this smoke-check result separately from the final repeated comparison in `specs/001-prompts-oficina/avaliacao-comparativa.md`.

**Checkpoint**: User Story 2 can be tested using the complete case without requiring a comparison to the unstructured baseline.

---

## Phase 5: User Story 3 - Recomendar somente serviços que agreguem valor (Priority: P2)

**Goal**: Make additional-service recommendations evidence-based and explicitly decline unsupported recommendations.

**Independent Test**: Run the prompt with one synthetic case variant that supports an additional service and one that does not; verify that only the supported case produces a recommendation with evidence and customer benefit.

### Implementation for User Story 3

- [X] T009 [P] [US3] Create two synthetic variants (evidence supports a recommendation / no evidence supports one) in `specs/001-prompts-oficina/casos-de-teste/caso-recomendacao.md`, applying `specs/001-prompts-oficina/data-model.md` definitions for `Caso de avaliação.cenário de recomendação`, `Recomendação adicional.serviço sugerido`, `Recomendação adicional.constatação`, `Recomendação adicional.benefício ao cliente`, `Recomendação adicional.preço`, `Recomendação adicional.urgência`, and `Recomendação adicional.decisão de recomendar ou não recomendar`.
- [X] T010 [US3] Add evidence, customer-benefit, and no-recommendation rules to `specs/001-prompts-oficina/prompts/prompt-estruturado.md`, following the contract and the canonical constraints for `Recomendação adicional.serviço sugerido`, `Recomendação adicional.constatação`, `Recomendação adicional.benefício ao cliente`, `Recomendação adicional.preço`, `Recomendação adicional.urgência`, and `Recomendação adicional.decisão de recomendar ou não recomendar` in `specs/001-prompts-oficina/data-model.md`.
- [X] T011 [US3] Run the structured prompt in OpenCode against both variants in `specs/001-prompts-oficina/casos-de-teste/caso-recomendacao.md`, check that unsupported services are not suggested, and record the smoke-check results separately from the final repeated comparison in `specs/001-prompts-oficina/avaliacao-comparativa.md`.

**Checkpoint**: User Story 3 can be tested without comparison to the unstructured baseline.

---

## Phase 6: User Story 4 - Avaliar e reutilizar os prompts (Priority: P1)

**Goal**: Compare both reusable prompt versions under equal conditions, document design rationale, and preserve verifiable calculations and outputs.

**Independent Test**: Review the two prompt files, the rationale, the complete result set, and the calculation record; verify that the same three cases were run three times per prompt in OpenCode and that the comparison uses common criteria.

### Implementation for User Story 4

- [X] T012 [US4] Write the reusable unstructured baseline prompt in `specs/001-prompts-oficina/prompts/prompt-nao-estruturado.md`, covering the same diagnosis, estimate, service-follow-up, warranty, and recommendation goals as `specs/001-prompts-oficina/prompts/prompt-estruturado.md` without explicit instruction/context/data/output-format blocks.
- [X] T013 [US4] Document the baseline-versus-structured examples, rationale for the role/context/output format, and final comparison method in `specs/001-prompts-oficina/avaliacao-comparativa.md`, keeping the inputs and common criteria aligned with `specs/001-prompts-oficina/contracts/prompt-contract.md`.
- [X] T014 [US4] Execute three independent runs per prompt for each case in OpenCode, using the same model and identical case data for each paired comparison, and preserve every full output plus its run metadata as one file under `specs/001-prompts-oficina/execucoes/final/`, with each path and run record indexed in `specs/001-prompts-oficina/avaliacao-comparativa.md`; apply the canonical definitions for `Execução de prompt.identificador`, `Execução de prompt.caso`, `Execução de prompt.versão de prompt`, `Execução de prompt.repetição`, `Execução de prompt.modelo usado`, `Execução de prompt.texto integral da saída`, `Execução de prompt.métricas de conformidade`, `Execução de prompt.observações`, and `Execução de prompt.cálculos verificados` in `specs/001-prompts-oficina/data-model.md`.
- [X] T015 [US4] Calculate per-case and per-version compliance, unsupported-claim, arithmetic, recommendation, and repeat-consistency results in `specs/001-prompts-oficina/memoria-de-calculo.md`, tracing each metric to the run records and applying `Execução de prompt.métricas de conformidade`, `Execução de prompt.observações`, and `Execução de prompt.cálculos verificados` from `specs/001-prompts-oficina/data-model.md`.
- [X] T016 [US4] Complete the side-by-side findings and conclusions in `specs/001-prompts-oficina/avaliacao-comparativa.md` using results from `specs/001-prompts-oficina/memoria-de-calculo.md`; report observed differences without claiming improvement where the recorded results do not support it.

**Checkpoint**: User Story 4 is complete when the comparison includes at least 18 final outputs, calculation records, design rationale, and reusable prompts stored separately from the calculation file.

---

## Phase 7: Polish & Cross-Cutting Concerns

**Purpose**: Verify the complete documentation package against the specification and run guide.

- [X] T017 Validate every command and referenced deliverable in `specs/001-prompts-oficina/quickstart.md` against the generated files, then resolve any mismatches in the relevant prompt, case, comparison, or calculation document.

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: T001 creates the planned document skeletons; no prior task dependency.
- **Foundational (Phase 2)**: T002 depends on T001 and blocks story work because it defines the shared evaluation rubric and result tables.
- **User Story 1 (Phase 3)**: T003 and T004 depend on T002 and can run in parallel because they create different files.
- **User Story 2 (Phase 4)**: T006 and T007 depend on US1 smoke-check T005 and can run in parallel because they edit different files. T008 depends on both.
- **User Story 3 (Phase 5)**: T009 and T010 can run in parallel after US2 because they edit different files. T011 depends on both.
- **User Story 4 (Phase 6)**: T012 depends on the structured prompt being finalized in US3; T013 depends on both prompt versions and the rubric; T014 depends on both prompts, all three cases, and the comparison method; T015 depends on T014; T016 depends on T014 and T015.
- **Polish (Phase 7)**: T017 depends on the completed deliverables and results.

### User Story Dependencies

- **US1 (P1)**: Can start after the foundational rubric; no dependency on another user story.
- **US2 (P2)**: Extends the US1 structured prompt and complete case.
- **US3 (P2)**: Extends the structured prompt with recommendation behavior and adds its own two-variant case.
- **US4 (P1)**: Depends on US1, US2, and US3 because the final comparison must evaluate the completed prompt against all required scenarios. This dependency takes precedence over its nominal priority.

### Parallel Opportunities

- **US1**: T003 and T004 can run in parallel.
- **US2**: T006 and T007 can run in parallel after US1.
- **US3**: T009 and T010 can run in parallel after US2.
- **US4**: No implementation tasks are independent after the prompt/case prerequisites; baseline, comparison, runs, calculations, and findings are sequential.

### Dependency Graph

```text
T001 -> T002
         └─> T003 ─┐
             T004 ─┴─> T005 -> T006 + T007 -> T008
                                     └────────> T009 + T010 -> T011
                                                            └─> T012 -> T013 -> T014 -> T015 -> T016 -> T017
```

## Parallel Execution Examples

```text
After T002:
  T003: Create the complete synthetic estimate case.
  T004: Create the initial structured prompt.

After US1:
  T006: Add service and warranty data to the complete case.
  T007: Add service and warranty output rules to the structured prompt.

After US2:
  T009: Create recommendation test variants.
  T010: Add recommendation rules to the structured prompt.
```

## Implementation Strategy

### MVP

The smallest useful demonstration is **US1**: one complete synthetic diagnostic-and-estimate case and the structured prompt that can produce and verify an itemized estimate. This MVP is not the completed capstone; final capstone acceptance also requires US2, US3, and the US4 comparison.

### Incremental Delivery

1. Complete setup and the shared evaluation rubric.
2. Deliver US1 and validate structured diagnosis and estimates independently.
3. Add US2 service tracking and warranty handling, then validate independently.
4. Add US3 evidence-based recommendation behavior, then validate both recommendation variants independently.
5. Complete US4 by adding the unstructured baseline, running the 18-output comparison, and recording the calculations and conclusions.
6. Validate the complete package with `quickstart.md`.

## Format Validation

- All tasks use the required checkbox, sequential task ID, optional `[P]`, required `[US#]` for story-phase tasks, and an exact file path.
- Setup, foundational, and polish tasks have no story label.
- No conventional software test tasks are included; the prompt executions explicitly required by the spec are included.
