# Testing Strategy

## Purpose

This reference guides the Principal QA Engineer in selecting and maintaining a proportionate testing strategy for a commercial finance application. It is a decision framework, not a fixed checklist or a mandate to maximise test count.

## 1. Discover before deciding

Inspect the repository and establish:

- Application modules, user journeys and system boundaries.
- Architecture, frameworks, data stores and external integrations.
- Business rules and financial workflows.
- Existing unit, integration, API, E2E and manual tests.
- CI/CD workflows, environments and test data practices.
- Known defects, incidents and areas of frequent change.

Use code, schema, API contracts, product documentation and existing tests as evidence. Record uncertainty rather than inventing requirements.

## 2. Build a risk model

Assess each feature or workflow using:

- **Impact:** financial loss, incorrect records, security/privacy harm, operational disruption, compliance exposure and user impact.
- **Likelihood:** complexity, change frequency, dependency count, historical defects, concurrency and failure-prone boundaries.
- **Detectability:** likelihood that a defect escapes existing controls and is detected before harm.

A simple qualitative rating (Critical, High, Medium, Low) is often more useful than false numerical precision. If a numerical score is used, define the scale and weighting and explain its limitations.

## 3. Choose the right test level

| Test level | Primary purpose | Typical focus |
|---|---|---|
| Unit | Validate isolated logic quickly | Calculations, validation, rules, transformations |
| Integration | Validate collaborating components | Database behaviour, transactions, queues, service boundaries |
| API/contract | Validate externally observable service behaviour | Schemas, status codes, authorization, compatibility |
| E2E | Validate complete user journeys | High-value workflows across UI, services and persistence |
| Exploratory/manual | Investigate uncertain or usability-sensitive behaviour | Novel workflows, visual behaviour, ambiguous requirements |

Do not force every scenario into E2E tests. Put checks at the lowest level that can provide reliable evidence, and use E2E tests for a focused set of critical journeys.

## 4. Set defensible coverage targets

Set targets only after understanding the codebase and risk profile. Separate:

- Line and branch coverage.
- Business-rule and decision-table coverage.
- Critical workflow coverage.
- Negative and boundary scenario coverage.
- Authorization and tenant-isolation coverage.
- Integration contract coverage.

For high-risk logic, require explicit tests for important branches, invariants and failure modes. For low-risk or generated code, a lower coverage target may be reasonable. Explain exclusions and justify targets by risk. A percentage alone is not proof of quality.

## 5. Design reliable tests

- Keep tests independent and repeatable.
- Use deterministic, isolated test data.
- Reset or namespace state safely.
- Avoid test-order dependencies and shared mutable fixtures.
- Prefer stable selectors and explicit waits for UI tests.
- Avoid arbitrary sleeps.
- Mock external systems only when testing the local component; retain contract or integration tests for real boundaries.
- Assert outcomes and invariants, not just that a method was called.
- Capture logs, traces, screenshots or relevant diagnostics on failure.
- Keep runtime proportionate so tests can run frequently.

## 6. Test selection and prioritisation

Prioritise tests that protect:

1. Financial correctness and ledger/balance invariants.
2. Data ownership, authorization and tenant boundaries.
3. Transaction consistency and duplicate prevention.
4. Core customer and administrative workflows.
5. High-change or historically defect-prone modules.
6. Error handling, recovery and external integrations.

Use change impact to select focused tests during development, while retaining a dependable full regression run.

## 7. Evidence and reporting

For each material test area, record the risk, expected behaviour, test level, test cases, result, evidence and residual gap. Report test counts and measured coverage separately. Include environment, commit/build identifier and execution date where available.

## 8. Review cadence

Reassess the strategy when architecture, business rules, data model, dependencies, threat profile or production incidents change. Remove obsolete tests only with a documented reason. Add regression tests for confirmed defects where appropriate.
