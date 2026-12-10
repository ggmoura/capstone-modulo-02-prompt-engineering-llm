---
description: "Task list for the inventory-replenishment prompt comparison"
---

# Tasks: Comparação de prompts para reposição de estoque

**Input**: Design documents from `specs/002-cot-inventory-analysis/`

**Prerequisites**: `plan.md`, `spec.md`, `research.md`, `data-model.md`, `contracts/prompt-evaluation-contract.md`, `quickstart.md`

**Tests**: No software test suite is requested. Validation is performed through the independent case calculations, the required Antigravity runs, the common evaluation rubric, and the reproducibility checks below.

**Organization**: Tasks are grouped by the three user stories in `spec.md`. The project is document-only; no application source code or infrastructure is created.

## Phase 1: Setup

**Purpose**: Prepare the deliverable folders and verify free Antigravity access and the selected model.

- [X] T001 Create the `prompts/`, `casos-de-teste/`, and `execucoes/` folders under `specs/002-cot-inventory-analysis/` according to `plan.md`
- [X] T002 [P] Verify Antigravity CLI availability, free-plan quota, and `gemini-4-hydrogen-medium` model availability, then record the model and fixed `medium` effort in `specs/002-cot-inventory-analysis/avaliacao-comparativa.md`

---

## Phase 2: Foundational

**Purpose**: Establish the shared reference-calculation and scoring worksheet before creating case results or evaluating model outputs.

- [X] T003 Create `specs/002-cot-inventory-analysis/memoria-de-calculo.md` with sections for reference inputs, formula rules, expected results, rubric, per-run scores, and aggregate metrics; use the canonical definitions in `data-model.md`: Memória de cálculo.reference_inputs, Memória de cálculo.formula_rules, Memória de cálculo.expected_results, Memória de cálculo.rubric, Memória de cálculo.run_scores, and Memória de cálculo.aggregate_metrics

**Checkpoint**: Shared calculation and evaluation structure is ready; user-story work can begin.

---

## Phase 3: User Story 1 - Priorizar a reposição de peças (Priority: P1) - MVP

**Goal**: Produce synthetic, auditable inventory cases and correct reference decisions without inventing missing inputs.

**Independent Test**: Recompute the complete case's inventory position, reorder point, trigger, and suggested quantity from its inputs. Confirm the incomplete/conflicting case withholds dependent calculations and the constrained-budget case explicitly reports the budget conflict.

### Implementation for User Story 1

- [X] T004 [P] [US1] Add the business context, explain why the replenishment decision is multi-step, justify Chain of Thought and decomposition using `content-base.txt`, and state scope boundaries in `specs/002-cot-inventory-analysis/avaliacao-comparativa.md`; treat `Micro-capstone exemplo (1).pdf` only as a presentation reference and follow `data-model.md`: Problema de negócio.contexto, Problema de negócio.objetivo, and Problema de negócio.limites
- [X] T005 [P] [US1] Create a complete synthetic inventory case in `specs/002-cot-inventory-analysis/casos-de-teste/caso-completo.md`; use the canonical definitions in `data-model.md`: Caso de avaliação.case_id, Caso de avaliação.scenario_type, Caso de avaliação.item_id, Caso de avaliação.unit, Caso de avaliação.historical_usage_qty, Caso de avaliação.history_days, Caso de avaliação.on_hand_qty, Caso de avaliação.on_order_qty, Caso de avaliação.backorder_qty, Caso de avaliação.lead_time_days, Caso de avaliação.safety_stock_qty, Caso de avaliação.target_stock_qty, Caso de avaliação.minimum_order_qty, Caso de avaliação.pack_multiple, Caso de avaliação.unit_cost, Caso de avaliação.budget_limit, and Caso de avaliação.other_constraints
- [X] T006 [P] [US1] Create a synthetic missing/conflicting-data case in `specs/002-cot-inventory-analysis/casos-de-teste/caso-dados-ausentes.md`; exercise missing or incompatible values for Caso de avaliação.unit, Caso de avaliação.historical_usage_qty, Caso de avaliação.history_days, Caso de avaliação.on_order_qty, Caso de avaliação.backorder_qty, Caso de avaliação.lead_time_days, Caso de avaliação.safety_stock_qty, and Caso de avaliação.target_stock_qty as defined in `data-model.md`, and label every omission or conflict without substituting zero
- [X] T007 [P] [US1] Create a synthetic supplier/budget-constraint case in `specs/002-cot-inventory-analysis/casos-de-teste/caso-restricao-orcamento.md` with values that make the rounded suggested order exceed the stated budget; use the canonical definitions in `data-model.md`: Caso de avaliação.case_id, Caso de avaliação.scenario_type, Caso de avaliação.item_id, Caso de avaliação.unit, Caso de avaliação.on_hand_qty, Caso de avaliação.on_order_qty, Caso de avaliação.backorder_qty, Caso de avaliação.lead_time_days, Caso de avaliação.safety_stock_qty, Caso de avaliação.target_stock_qty, Caso de avaliação.minimum_order_qty, Caso de avaliação.pack_multiple, Caso de avaliação.unit_cost, Caso de avaliação.budget_limit, and Caso de avaliação.other_constraints
- [X] T008 [US1] Calculate and record the per-item reference inputs, inventory positions, reorder points, reorder triggers, suggested quantities, packaging adjustments, and any budget conflicts for all three cases in `specs/002-cot-inventory-analysis/memoria-de-calculo.md`; use the rules in `data-model.md` and populate Memória de cálculo.reference_inputs, Memória de cálculo.formula_rules, and Memória de cálculo.expected_results

**Checkpoint**: The business decision and all three synthetic cases have independently checkable reference outcomes.

---

## Phase 4: User Story 2 - Comparar três abordagens de prompt (Priority: P1)

**Goal**: Compare three prompt techniques with identical case data, a single free model, and at least 27 independently recorded outputs.

**Independent Test**: For each case, verify that all three prompt versions use identical inputs and settings, that three independent outputs exist per prompt/case, and that every output receives the same five-criterion rubric.

### Implementation for User Story 2

- [X] T009 [P] [US2] Write the direct baseline prompt in `specs/002-cot-inventory-analysis/prompts/prompt-simples.md`; implement the common input/output contract and the canonical fields in `data-model.md`: Versão de prompt.prompt_id, Versão de prompt.technique, Versão de prompt.prompt_text, and Versão de prompt.version
- [X] T010 [P] [US2] Write the Chain of Thought prompt with concise, verifiable calculations and assumptions in `specs/002-cot-inventory-analysis/prompts/prompt-cot.md`; implement the common input/output contract and the canonical fields in `data-model.md`: Versão de prompt.prompt_id, Versão de prompt.technique, Versão de prompt.prompt_text, and Versão de prompt.version
- [X] T011 [P] [US2] Write the stepwise decomposition prompt in `specs/002-cot-inventory-analysis/prompts/prompt-decomposicao.md`; implement the common input/output contract and the canonical fields in `data-model.md`: Versão de prompt.prompt_id, Versão de prompt.technique, Versão de prompt.prompt_text, and Versão de prompt.version
- [X] T012 [US2] Create the predeclared five-criterion, 0-1-2 scoring rubric (0 = incorrect/absent, 1 = partial/ambiguous, 2 = correct and supported) and a per-output evaluation matrix in `specs/002-cot-inventory-analysis/avaliacao-comparativa.md`, following `research.md`; use `data-model.md`: Memória de cálculo.rubric, Memória de cálculo.run_scores, and Memória de cálculo.aggregate_metrics
- [X] T013 [US2] Run every prompt against every case three times using independent `agy --print` processes with `gemini-4-hydrogen-medium`, `--effort medium`, `--mode plan`, and `--sandbox` from a temporary workspace outside the repository; save all 27 or more complete responses under `specs/002-cot-inventory-analysis/execucoes/<case-id>/<prompt-id>-r<1|2|3>.md` and record the canonical execution fields from `data-model.md`: Execução.run_id, Execução.case_id, Execução.prompt_id, Execução.model_id, Execução.settings, Execução.raw_output_path, and Execução.run_timestamp
- [X] T014 [US2] Score every saved response using the predeclared rubric and record each criterion score, supporting evidence, and output path in `specs/002-cot-inventory-analysis/avaliacao-comparativa.md` and `specs/002-cot-inventory-analysis/memoria-de-calculo.md`; populate Memória de cálculo.rubric and Memória de cálculo.run_scores as defined in `data-model.md`
- [X] T015 [US2] Calculate per-version/per-case counts, proportions, key-decision agreement across repetitions, observed differences, limitations, and evidence-bounded conclusions in `specs/002-cot-inventory-analysis/avaliacao-comparativa.md`; populate Memória de cálculo.aggregate_metrics in `specs/002-cot-inventory-analysis/memoria-de-calculo.md` according to `data-model.md`

**Checkpoint**: The prompt comparison includes the complete run matrix, individual scoring, and aggregate findings without unsupported improvement claims.

---

## Phase 5: User Story 3 - Reproduzir e auditar a análise (Priority: P2)

**Goal**: Make the case data, calculation references, prompt versions, model runs, and conclusions traceable and reproducible by a reviewer.

**Independent Test**: Starting from the case files, independently recompute the reference results and trace a sampled run from its case and prompt through its model/settings metadata, raw output, score, and aggregate result. Confirm all test data are synthetic.

### Implementation for User Story 3

- [X] T016 [P] [US3] Complete the audit trail in `specs/002-cot-inventory-analysis/memoria-de-calculo.md` by linking each reference input and expected result to its case/item, formula, run scores, and aggregate; use the canonical fields in `data-model.md`: Memória de cálculo.reference_inputs, Memória de cálculo.formula_rules, Memória de cálculo.expected_results, Memória de cálculo.rubric, Memória de cálculo.run_scores, and Memória de cálculo.aggregate_metrics
- [X] T017 [P] [US3] Finalize `specs/002-cot-inventory-analysis/quickstart.md` with Antigravity setup, free model, fixed thinking level, independent-run procedure, output naming, and expected validation results; ensure the paths identify the canonical Execução.case_id, Execução.prompt_id, Execução.model_id, Execução.settings, and Execução.raw_output_path fields from `data-model.md`
- [X] T018 [US3] Audit the completed cases, prompt files, 27 or more raw outputs, calculation references, run metadata, and links for reproducibility and synthetic-only data; record the audit outcome and any corrected traceability gaps in `specs/002-cot-inventory-analysis/memoria-de-calculo.md`

**Checkpoint**: A reviewer can reproduce the reference calculations and identify the complete provenance of each evaluated output.

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: Verify the finished deliverables against the specification and remove unsupported conclusions or broken references.

- [X] T019 Review `specs/002-cot-inventory-analysis/avaliacao-comparativa.md`, `specs/002-cot-inventory-analysis/memoria-de-calculo.md`, and `specs/002-cot-inventory-analysis/quickstart.md` against SC-001 through SC-007 in `specs/002-cot-inventory-analysis/spec.md`; correct broken links, missing run metadata, untraceable calculations, or claims not supported by the recorded results

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: T001 and T002 are independent and can start immediately.
- **Foundational (Phase 2)**: T003 follows setup and creates the shared calculation/scoring worksheet; it blocks user-story implementation.
- **User Story 1 (Phase 3)**: T004-T007 follow T003 and can run in parallel because they create distinct files. T008 depends on T005-T007.
- **User Story 2 (Phase 4)**: Follows User Story 1 so the prompts use frozen cases and reference calculations. T009-T012 can run in parallel; T013 depends on T002, T009-T012, and the cases from User Story 1; T014 depends on T013; T015 depends on T014.
- **User Story 3 (Phase 5)**: Follows User Stories 1 and 2. T016 and T017 can run in parallel; T018 depends on both.
- **Polish (Phase 6)**: T019 follows all desired user stories.

### User Story Dependencies

- **User Story 1 (P1)**: Depends only on Setup and Foundational phases.
- **User Story 2 (P1)**: Depends on User Story 1 because all prompt versions must use the same cases and reference calculations.
- **User Story 3 (P2)**: Depends on User Stories 1 and 2 because its audit must trace actual cases, runs, scores, and conclusions.

### Dependency Graph

```text
T001, T002
    └── T003
        ├── T004, T005, T006, T007
        │       └── T008
        │           └── T009, T010, T011, T012
        │                   └── T013
        │                       └── T014
        │                           └── T015
        │                               └── T016, T017
        │                                       └── T018
        │                                           └── T019
```

### Parallel Opportunities

- **User Story 1**: T004, T005, T006, and T007 write separate files and can be worked on concurrently; T008 starts after the cases are complete.
- **User Story 2**: T009, T010, and T011 each write a separate prompt file; T012 prepares the evaluation matrix. T013 starts only after these deliverables and the User Story 1 cases are ready.
- **User Story 3**: T016 and T017 update different files and can be done concurrently; T018 then verifies the complete package.

## Parallel Example: User Story 1

```text
Task T004: Write the business justification section in avaliacao-comparativa.md
Task T005: Create the complete synthetic case in casos-de-teste/caso-completo.md
Task T006: Create the missing/conflicting-data case in casos-de-teste/caso-dados-ausentes.md
Task T007: Create the supplier/budget case in casos-de-teste/caso-restricao-orcamento.md
```

## Parallel Example: User Story 2

```text
Task T009: Write prompts/prompt-simples.md
Task T010: Write prompts/prompt-cot.md
Task T011: Write prompts/prompt-decomposicao.md
Task T012: Prepare the rubric and matrix in avaliacao-comparativa.md
```

## Parallel Example: User Story 3

```text
Task T016: Complete the audit trail in memoria-de-calculo.md
Task T017: Finalize the reproduction guide in quickstart.md
```

## Implementation Strategy

### MVP First (User Story 1)

1. Complete Setup and Foundational tasks.
2. Complete User Story 1: justify the decision, create the three synthetic cases, and record independently verifiable reference calculations.
3. **Stop and validate** the complete, incomplete/conflicting, and budget-constrained scenarios against the independent test criteria.
4. Proceed to the prompt experiment only after the reference cases and calculations are stable.

### Incremental Delivery

1. Setup and shared calculation/scoring worksheet.
2. User Story 1: synthetic cases and reference outcomes (business-decision MVP).
3. User Story 2: three prompt versions, at least 27 Antigravity runs, common rubric, and comparative results.
4. User Story 3: traceability, reproduction guide, and audit.
5. Polish against all measurable success criteria.

## Notes

- Every task uses the required checkbox, sequential ID, optional `[P]`, story label for story-phase tasks, and an explicit file path.
- `[P]` is used only when tasks touch distinct files and have no dependency on unfinished work.
- Field constraints are referenced through `data-model.md` and the exact `Entity.field` names rather than redefined in task prose.
- The experiment uses synthetic data and one free Antigravity model for the primary prompt comparison.
