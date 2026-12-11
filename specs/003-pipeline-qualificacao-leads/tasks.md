---

description: "Task list for the lead qualification prompt pipeline"
---

# Tasks: Pipeline de qualificação de leads

**Input**: Design documents from `specs/003-pipeline-qualificacao-leads/`

**Prerequisites**: `plan.md`, `spec.md`, `research.md`, `data-model.md`, `contracts/`, `quickstart.md`

**Tests**: Tasks include manual prompt runs and error-path checks explicitly required by the specification; no software test framework is in scope.

**Organization**: Tasks are grouped by the three user stories in `spec.md`. The four prompt files and independent case/fixture files may be authored in parallel; Antigravity matrix runs remain serial to protect the shared free quota.

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Create the working folders and comparison register used by the stories.

- [X] T001 [P] Create `prompts/`, `casos-de-teste/`, `casos-de-teste/erros/`, `execucoes/desenvolvimento/`, and `execucoes/final/` under `specs/003-pipeline-qualificacao-leads/`.
- [X] T002 [P] Create the run-matrix and evaluation-register skeleton in `specs/003-pipeline-qualificacao-leads/avaliacao-comparativa.md`, with columns for run identity, case, repetition, timestamp, model/settings, stage outputs, validation state, criterion scores, and quality total; use `data-model.md` fields `Execução.run_id`, `Execução.case_id`, `Execução.repetition`, `Execução.model`, `Execução.effort_and_mode`, `Execução.stage_results`, `Execução.final_status`, `Execução.started_at`, `Avaliação.criterion_scores`, and `Avaliação.total_quality_score`.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Confirm the execution environment and freeze the comparison configuration before model runs.

- [X] T003 Confirm the Antigravity CLI version, free model availability, and quota with `agy.exe --version`, `agy.exe models`, and `agy.exe usage`; record the selected model, effort, mode, sandbox, timestamp, and quota note in `specs/003-pipeline-qualificacao-leads/avaliacao-comparativa.md`, following `data-model.md` fields `Execução.model`, `Execução.effort_and_mode`, and `Execução.started_at`. Keep the main model fixed at `gemini-4-hydrogen-medium`; if it is unavailable, record a blocker and stop before generating comparison results.

**Checkpoint**: The output folders, evaluation register, and fixed Antigravity configuration are ready before any user-story work.

---

## Phase 3: User Story 1 - Qualificar um lead em etapas (Priority: P1) — MVP

**Goal**: Produce four independent prompts that classify, extract, score, and suggest a next action, then demonstrate one complete pipeline run.

**Independent Test**: Run a complete synthetic hot-lead message through all four prompts; verify valid structured output at every stage, explicit evidence, a 0–10 score, and a supported next action.

### Prompt and case artifacts

- [X] T004 [P] [US1] Create the classification prompt in `specs/003-pipeline-qualificacao-leads/prompts/prompt-01-classificacao.md`; define only the cold/warm/hot decision, evidence, confidence, inputs, and validation, following `data-model.md` fields `Definição de prompt.stage_number`, `Definição de prompt.stage_name`, `Definição de prompt.single_responsibility`, `Definição de prompt.required_inputs`, `Definição de prompt.required_output_fields`, and `Definição de prompt.validation_rules`.
- [X] T005 [P] [US1] Create the extraction prompt in `specs/003-pipeline-qualificacao-leads/prompts/prompt-02-extracao.md`; extract only evidenced fields and mark missing/conflicting data, following `data-model.md` fields `Definição de prompt.stage_number`, `Definição de prompt.stage_name`, `Definição de prompt.single_responsibility`, `Definição de prompt.required_inputs`, `Definição de prompt.required_output_fields`, and `Definição de prompt.validation_rules`.
- [X] T006 [P] [US1] Create the score prompt in `specs/003-pipeline-qualificacao-leads/prompts/prompt-03-score.md`; calculate the sum of five 0–2 factors using only the validated extraction and the documented neutral value for unknowns, following `data-model.md` fields `Definição de prompt.stage_number`, `Definição de prompt.stage_name`, `Definição de prompt.single_responsibility`, `Definição de prompt.required_inputs`, `Definição de prompt.required_output_fields`, `Definição de prompt.validation_rules`, `Componentes de score.need_fit`, `Componentes de score.intent`, `Componentes de score.urgency`, `Componentes de score.authority`, and `Componentes de score.budget_readiness`.
- [X] T007 [P] [US1] Create the next-action prompt in `specs/003-pipeline-qualificacao-leads/prompts/prompt-04-proxima-acao.md`; suggest only a human-reviewed, evidence-based sales action from the three valid prior results, following `data-model.md` fields `Definição de prompt.stage_number`, `Definição de prompt.stage_name`, `Definição de prompt.single_responsibility`, `Definição de prompt.required_inputs`, `Definição de prompt.required_output_fields`, and `Definição de prompt.validation_rules`.
- [X] T008 [P] [US1] Create a complete fictional hot-lead case with reference category, evidence, score components, and any known gaps in `specs/003-pipeline-qualificacao-leads/casos-de-teste/lead-quente.md`; follow `data-model.md` fields `Caso de lead.case_id`, `Caso de lead.message`, `Caso de lead.expected_temperature`, `Caso de lead.expected_evidence`, `Caso de lead.expected_score_components`, and `Caso de lead.known_gaps_or_conflicts`.

### Independent execution

- [X] T009 [US1] Run one development pipeline on `lead-quente.md` with the four prompts in separate Antigravity CLI calls; validate each handoff and preserve the raw result and metadata in `execucoes/desenvolvimento/lead-quente-r1/01-classificacao.md`, `execucoes/desenvolvimento/lead-quente-r1/02-extracao.md`, `execucoes/desenvolvimento/lead-quente-r1/03-score.md`, and `execucoes/desenvolvimento/lead-quente-r1/04-proxima-acao.md`, following `data-model.md` fields `Saída de etapa.run_id`, `Saída de etapa.stage_number`, `Saída de etapa.attempt`, `Saída de etapa.status`, `Saída de etapa.raw_output`, `Saída de etapa.validation_findings`, `Saída de etapa.evidence`, `Saída de etapa.previous_stage_outputs`, `Execução.run_id`, `Execução.case_id`, `Execução.repetition`, `Execução.model`, `Execução.effort_and_mode`, `Execução.stage_results`, `Execução.final_status`, and `Execução.started_at`.

**Checkpoint**: User Story 1 is independently demonstrable with four prompt files and a complete development execution.

---

## Phase 4: User Story 2 - Recuperar-se de uma saída inválida (Priority: P1)

**Goal**: Verify that invalid outputs receive one correction attempt and that persistent failures stop the chain for human review.

**Independent Test**: Test an invalid output fixture for each stage, record one correction attempt, then simulate a still-invalid correction and verify that no later stage consumes it.

### Error fixtures

- [X] T010 [P] [US2] Create an invalid-category classification fixture and its expected validation finding in `specs/003-pipeline-qualificacao-leads/casos-de-teste/erros/classificacao.md`, following `data-model.md` fields `Definição de prompt.stage_number`, `Definição de prompt.validation_rules`, `Saída de etapa.stage_number`, `Saída de etapa.attempt`, `Saída de etapa.status`, `Saída de etapa.raw_output`, and `Saída de etapa.validation_findings`.
- [X] T011 [P] [US2] Create an extraction fixture with an omitted required field or unsupported fact and its expected validation finding in `specs/003-pipeline-qualificacao-leads/casos-de-teste/erros/extracao.md`, following `data-model.md` fields `Definição de prompt.stage_number`, `Definição de prompt.validation_rules`, `Saída de etapa.stage_number`, `Saída de etapa.attempt`, `Saída de etapa.status`, `Saída de etapa.raw_output`, and `Saída de etapa.validation_findings`.
- [X] T012 [P] [US2] Create a score fixture with an out-of-range value or component-sum mismatch and its expected validation finding in `specs/003-pipeline-qualificacao-leads/casos-de-teste/erros/score.md`, following `data-model.md` fields `Definição de prompt.stage_number`, `Definição de prompt.validation_rules`, `Saída de etapa.stage_number`, `Saída de etapa.attempt`, `Saída de etapa.status`, `Saída de etapa.raw_output`, and `Saída de etapa.validation_findings`.
- [X] T013 [P] [US2] Create valid prior-stage context plus a next-action fixture whose recommendation lacks support from those outputs, and record its expected validation finding in `specs/003-pipeline-qualificacao-leads/casos-de-teste/erros/proxima-acao.md`, following `data-model.md` fields `Definição de prompt.stage_number`, `Definição de prompt.validation_rules`, `Saída de etapa.stage_number`, `Saída de etapa.attempt`, `Saída de etapa.status`, `Saída de etapa.raw_output`, and `Saída de etapa.validation_findings`.

### Retry and stop behavior

- [X] T014 [US2] Exercise each stage fixture, request exactly one correction where appropriate, validate the response, and record the original output, correction, and outcome in `specs/003-pipeline-qualificacao-leads/execucoes/desenvolvimento/erros-por-etapa.md`; preserve `Saída de etapa.attempt`, `Saída de etapa.status`, `Saída de etapa.raw_output`, and `Saída de etapa.validation_findings` from `data-model.md`.
- [X] T015 [US2] Simulate a correction that remains invalid, verify that the pipeline stops before any downstream prompt runs and retains prior valid outputs as partial, and record this clearly labeled flow simulation in `specs/003-pipeline-qualificacao-leads/execucoes/desenvolvimento/falha-persistente.md`; follow `data-model.md` fields `Saída de etapa.status`, `Saída de etapa.validation_findings`, `Saída de etapa.previous_stage_outputs`, and `Execução.final_status`.

**Checkpoint**: User Stories 1 and 2 have an evidenced normal path, one-retry path, and persistent-failure stop path.

---

## Phase 5: User Story 3 - Avaliar e reproduzir o micro-capstone (Priority: P2)

**Goal**: Complete the synthetic case set, calculate reference values before evaluation, run the fixed matrix, and make all results auditable.

**Independent Test**: Recompute reference scores from the case data and memory of calculation, confirm at least 36 final stage outputs across three cases and three repetitions, and reproduce the per-run evaluation from the recorded rubric.

### Cases and reference calculations

- [X] T016 [P] [US3] Create a fictional warm-lead case with incomplete qualification information in `specs/003-pipeline-qualificacao-leads/casos-de-teste/lead-morno-incompleto.md`; follow `data-model.md` fields `Caso de lead.case_id`, `Caso de lead.message`, `Caso de lead.expected_temperature`, `Caso de lead.expected_evidence`, `Caso de lead.expected_score_components`, and `Caso de lead.known_gaps_or_conflicts`.
- [X] T017 [P] [US3] Create a fictional cold-lead case with an explicit weak or conflicting signal in `specs/003-pipeline-qualificacao-leads/casos-de-teste/lead-frio-conflitante.md`; follow `data-model.md` fields `Caso de lead.case_id`, `Caso de lead.message`, `Caso de lead.expected_temperature`, `Caso de lead.expected_evidence`, `Caso de lead.expected_score_components`, and `Caso de lead.known_gaps_or_conflicts`.
- [X] T018 [US3] Create `specs/003-pipeline-qualificacao-leads/memoria-de-calculo.md` before final model runs; record the reference category, evidence, all five score components, expected total, unknown fields, and calculation rule for each of the three cases, following `data-model.md` fields `Caso de lead.expected_temperature`, `Caso de lead.expected_evidence`, `Caso de lead.expected_score_components`, `Caso de lead.known_gaps_or_conflicts`, `Componentes de score.need_fit`, `Componentes de score.intent`, `Componentes de score.urgency`, `Componentes de score.authority`, and `Componentes de score.budget_readiness`.
- [X] T019 [US3] Complete the final run matrix and evaluation rubric in `specs/003-pipeline-qualificacao-leads/avaliacao-comparativa.md`, with three cases, three repetitions, four stage-output locations per pipeline, and fixed model/configuration metadata, following `data-model.md` fields `Execução.run_id`, `Execução.case_id`, `Execução.repetition`, `Execução.model`, `Execução.effort_and_mode`, `Execução.stage_results`, `Execução.final_status`, `Execução.started_at`, `Avaliação.criterion_scores`, and `Avaliação.total_quality_score`.

### Final Antigravity evaluation

- [X] T020 [US3] Run the hot-lead case three times using four separate Antigravity CLI calls per repetition; create 12 raw-output files under `specs/003-pipeline-qualificacao-leads/execucoes/final/lead-quente/`, named `{classificacao,extracao,score,proxima-acao}-r{1,2,3}.md`, following `data-model.md` fields `Execução.run_id`, `Execução.case_id`, `Execução.repetition`, `Execução.model`, `Execução.effort_and_mode`, `Execução.stage_results`, `Execução.final_status`, `Execução.started_at`, and `Saída de etapa.run_id`, `Saída de etapa.stage_number`, `Saída de etapa.attempt`, `Saída de etapa.status`, `Saída de etapa.raw_output`, `Saída de etapa.validation_findings`, `Saída de etapa.evidence`, and `Saída de etapa.previous_stage_outputs`.
- [X] T021 [US3] Run the warm incomplete case three times with the same model/configuration and save each raw stage output under `specs/003-pipeline-qualificacao-leads/execucoes/final/lead-morno-incompleto/`, using the stage/repetition filename pattern from `quickstart.md`; follow `data-model.md` fields `Execução.run_id`, `Execução.case_id`, `Execução.repetition`, `Execução.model`, `Execução.effort_and_mode`, `Execução.stage_results`, `Execução.final_status`, `Execução.started_at`, and `Saída de etapa.run_id`, `Saída de etapa.stage_number`, `Saída de etapa.attempt`, `Saída de etapa.status`, `Saída de etapa.raw_output`, `Saída de etapa.validation_findings`, `Saída de etapa.evidence`, and `Saída de etapa.previous_stage_outputs`.
- [X] T022 [US3] Run the cold conflicting case three times with the same model/configuration and save each raw stage output under `specs/003-pipeline-qualificacao-leads/execucoes/final/lead-frio-conflitante/`, using the stage/repetition filename pattern from `quickstart.md`; follow `data-model.md` fields `Execução.run_id`, `Execução.case_id`, `Execução.repetition`, `Execução.model`, `Execução.effort_and_mode`, `Execução.stage_results`, `Execução.final_status`, `Execução.started_at`, and `Saída de etapa.run_id`, `Saída de etapa.stage_number`, `Saída de etapa.attempt`, `Saída de etapa.status`, `Saída de etapa.raw_output`, `Saída de etapa.validation_findings`, `Saída de etapa.evidence`, and `Saída de etapa.previous_stage_outputs`.
- [X] T023 [US3] Score every final output with the same five-criterion rubric, calculate category agreement and score variation across repetitions, and add individual and aggregate results to `specs/003-pipeline-qualificacao-leads/avaliacao-comparativa.md` and `specs/003-pipeline-qualificacao-leads/memoria-de-calculo.md`; use `data-model.md` fields `Avaliação.criterion_scores`, `Avaliação.total_quality_score`, `Execução.stage_results`, and `Componentes de score.need_fit`, `Componentes de score.intent`, `Componentes de score.urgency`, `Componentes de score.authority`, and `Componentes de score.budget_readiness`.
- [X] T024 [US3] Audit all nine final runs and 36 stage outputs for unique run identity, consistent model/configuration, valid score arithmetic, evidence traceability, synthetic-only data, and honest reporting of failed or unfavorable outputs; record the audit result and any limitation in `specs/003-pipeline-qualificacao-leads/avaliacao-comparativa.md`, following `data-model.md` fields `Execução.run_id`, `Execução.case_id`, `Execução.repetition`, `Execução.model`, `Execução.effort_and_mode`, `Execução.stage_results`, `Execução.final_status`, `Execução.started_at`, `Avaliação.criterion_scores`, and `Avaliação.total_quality_score`.

**Checkpoint**: The evaluation can be reproduced from the three cases, run records, fixed settings, common rubric, and separate calculation memory.

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: Ensure the final guide and delivery references match the actual artifacts and run configuration.

- [X] T025 Review `specs/003-pipeline-qualificacao-leads/quickstart.md` against the generated prompts, contract, case files, execution paths, and actual Antigravity CLI settings; correct stale instructions and keep any model/quota limitations explicit.

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: T001 and T002 have no prerequisites and can run in parallel.
- **Foundational (Phase 2)**: T003 depends on T002 and blocks prompt authoring tests and model execution.
- **User Stories (Phase 3+)**: All story tasks follow the fixed setup and execution protocol.
- **Polish (Phase 6)**: T025 depends on the completed design, validation, and final evaluation artifacts.

### User Story Dependencies

- **User Story 1 (P1)**: Starts after T003; no dependency on another story.
- **User Story 2 (P1)**: Error fixtures can be authored after T003; retry execution depends on the four US1 prompts. US2 must pass before the complete capstone is considered ready.
- **User Story 3 (P2)**: Case preparation can proceed after T003; final matrix runs depend on the prompts and all three cases from US1/US3. It does not depend on US2's error-test records, although the final audit includes both paths.

### Within Each User Story

- **US1**: T004–T008 can run in parallel; T009 depends on all five artifacts.
- **US2**: T010–T013 can run in parallel because each fixture is a separate file; T014 and T015 run after fixture creation and use serial model calls.
- **US3**: T016 and T017 can run in parallel; T018 follows the three case files; T019 follows configuration and reference calculations; T020–T022 are executed serially because they share the same model quota; T023–T024 follow all final outputs.

### Dependency Graph

```text
T001 ─┐
      ├─> T003 ─┬─> T004..T008 ─> T009
T002 ┘          ├─> T004..T007 ─> T010..T013 ─> T014 ─> T015 ─┐
                ├─> T016,T017 ────────────┐                   │
                └─> T008 ─────────────────┴─> T018 -> T019 -> T020 -> T021 -> T022 -> T023 ─┤
                                                                                             └─> T024 -> T025
```

The final model-run tasks are kept sequential to avoid quota contention. US3 preparation is independent of US2's failure-path run after the US1 prompts and foundational model configuration are available.

### Parallel Opportunities

- **Setup**: T001 and T002 write separate folders/files and can start together.
- **US1**: Author the four prompt files (T004–T007) and hot-lead fixture (T008) in parallel against the existing contract and data model.
- **US2**: Prepare the four stage-specific invalid-output fixtures (T010–T013) in parallel; run model corrections sequentially afterward.
- **US3**: Prepare the warm and cold test cases (T016–T017) in parallel. Do not parallelize final Antigravity runs because they share a limited free quota.

---

## Parallel Examples

### User Story 1

```text
Run together after T003:
T004 Create classification prompt
T005 Create extraction prompt
T006 Create score prompt
T007 Create next-action prompt
T008 Create hot-lead test case
Then run T009 as a sequential four-stage chain.
```

### User Story 2

```text
Run together after T003:
T010 Create classification error fixture
T011 Create extraction error fixture
T012 Create score error fixture
T013 Create next-action error fixture
Then run T014 and T015 sequentially; do not parallelize Antigravity calls.
```

### User Story 3

```text
Run together after T003:
T016 Create warm incomplete case
T017 Create cold conflicting case
After T018 and T019, run T020, T021, and T022 sequentially because all use the same free model quota.
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete setup and model preflight (T001–T003).
2. Create the four prompts and one complete synthetic case (T004–T008).
3. Execute one full development pipeline (T009).
4. **STOP and VALIDATE**: confirm each stage has one responsibility, valid output, evidence, a 0–10 score, and a supported next action.

The MVP demonstrates the core chain; the full capstone additionally requires US2 error handling and US3 repeated evaluation.

### Incremental Delivery

1. Complete Setup + Foundational → output folders and a fixed Antigravity configuration.
2. Complete US1 → four prompts and one independently testable chain.
3. Complete US2 → one-retry handling, persistent-failure stop, and human-review evidence.
4. Complete US3 → three cases, 36 final outputs, calculation memory, and comparison results.
5. Complete Polish → quickstart matches the delivered records and execution environment.

---

## Notes

- Every task uses the required checkbox, sequential ID, optional `[P]`, story label only within user-story phases, and an explicit file or directory path.
- Data constraints are cited at the implementing tasks using `data-model.md` and the exact `Entity.field` names.
- Manual prompt/error evaluations are required by the specification; unit/integration test code is out of scope.
- Do not count development runs or simulated failure fixtures among the 36 final model outputs.
