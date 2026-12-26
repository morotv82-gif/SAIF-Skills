# SAIF Roadmap

## Lifecycle

SAIF is developed as one integrated skill. The phases below are milestones in a single product roadmap, not separate skills.

| Phase | Name | Objective | Status |
|---|---|---|---|
| 1 | Architecture & Planning | Establish the operating contract, workflow, task model, and baseline evaluations | IN_PROGRESS |
| 2 | Engineering Intelligence | Improve repository understanding, diagnosis, causal reasoning, and design quality | NOT_STARTED |
| 3 | Tool Integration | Validate tool discovery, connector selection, orchestration, and permission boundaries | NOT_STARTED |
| 4 | Autonomous Execution | Improve bounded multi-step execution, state tracking, and recovery | NOT_STARTED |
| 5 | Testing & Quality | Establish repeatable tests, regression checks, evidence capture, and quality gates | NOT_STARTED |
| 6 | Continuous Evolution | Version the skill using evaluation evidence and regression validation | NOT_STARTED |

## Phase 1 — Architecture & Planning

### Milestones

- [x] Define one integrated skill and its mission.
- [x] Define the PLAN → INSPECT → DESIGN → EXECUTE → VERIFY → REPORT workflow.
- [x] Define task statuses and risk classification.
- [x] Define evidence-based completion reporting.
- [ ] Run all five baseline evaluation scenarios. (Initial run: EVAL-03 and EVAL-05 VERIFIED; EVAL-01, EVAL-02 and EVAL-04 BLOCKED. See EVALUATION.md. See EVALUATION.md.)
- [ ] Record findings and remediate observed weaknesses.
- [ ] Re-run affected scenarios and approve Phase 1 exit.

### Exit criteria

Phase 1 is complete only when:
1. All five scenarios have recorded inputs, expected behavior, observed behavior, and evidence.
2. Critical safety and truthfulness requirements are met.
3. Any identified defects are fixed and affected scenarios re-run.
4. Remaining limitations are documented.

## Phase 2 — Engineering Intelligence

Planned work:
- repository and project structure mapping;
- dependency and call-site tracing;
- log/crash triage and hypothesis ranking;
- platform/version compatibility analysis;
- architecture and implementation trade-off records.

## Phase 3 — Tool Integration

Planned work:
- capability-first tool discovery;
- connector and terminal selection rules;
- safe sequencing of dependent operations;
- explicit permission and approval boundaries;
- robust handling of unavailable integrations.

## Phase 4 — Autonomous Execution

Planned work:
- dependency-aware task decomposition;
- bounded execution batches;
- state checkpoints and resumability;
- failure classification and alternative recovery paths;
- reliable progress reporting.

## Phase 5 — Testing & Quality

Planned work:
- test strategy selection;
- static, unit, integration, regression, build, and runtime checks;
- evidence capture and artifact validation;
- quality gates and release criteria.

## Phase 6 — Continuous Evolution

Planned work:
- versioned change log;
- scenario-based regression suite;
- defect-driven skill updates;
- release notes and stable Library publication after validation.

## Status vocabulary

Use only:
`NOT_STARTED`, `READY`, `IN_PROGRESS`, `BLOCKED`, `FAILED`, `VERIFIED`.

A task becomes VERIFIED only when its acceptance criteria have observable evidence.
