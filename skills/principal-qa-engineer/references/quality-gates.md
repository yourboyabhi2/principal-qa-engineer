# Quality Gates

## Purpose

Define evidence-based gates for development, CI and release decisions. Adapt thresholds to the repository, risk profile and delivery process. Do not invent a pass status when evidence is missing.

## 1. Local development gate

Before considering a change complete:

- Relevant tests have been added or updated.
- Targeted unit and integration tests pass.
- Static analysis, formatting and type checks run where configured.
- New warnings and flaky behaviour are investigated.
- Financial and authorization invariants affected by the change are asserted.
- No test has been weakened merely to obtain a pass.

## 2. Pull request / CI gate

Configure appropriate automated checks:

- Build and type-check.
- Lint and static analysis.
- Unit tests.
- Relevant integration and API tests.
- Security and dependency checks available in the project.
- Coverage reporting with risk-based thresholds.
- Focused E2E smoke tests for critical journeys, where feasible.

A failed required check blocks merge unless an authorised exception is recorded with owner, reason, scope and expiry.

## 3. Regression gate

Before a release candidate:

- Run the agreed full regression suite.
- Run critical financial workflows and reconciliation checks.
- Validate authorization and tenant isolation.
- Review skipped, quarantined, flaky and blocked tests.
- Confirm migrations and compatibility checks where applicable.
- Confirm test environment and data are representative enough for the claims being made.

## 4. Coverage gate

Use separate measures for line/branch coverage, business rules, critical workflows and risk scenarios.

Set thresholds after baseline measurement and risk assessment. A threshold must identify its scope, exclusions and rationale. Coverage decreases require investigation; a passing percentage does not override missing critical scenarios or weak assertions.

## 5. Failure classification

Classify each failure as one of:

- Product defect.
- Test defect.
- Environment or infrastructure failure.
- External dependency failure.
- Unclear or missing requirement.
- Known issue with approved exception.

Quarantined or expected-failure tests need an owner, a defect ID and an expiry date.

Do not automatically retry away a failure and call the run green. Retried failures remain visible and should be investigated for flakiness or transient product risk.

## 6. Release readiness

A release assessment should consider:

- Required test suites and their exact run results.
- Open defects by severity and business impact.
- Critical untested or blocked scenarios.
- Security and data-integrity evidence.
- Migration, backup and recovery considerations where relevant.
- Known limitations and accepted risks.
- Explicit approval for exceptions.

Use one of these conclusions:

- **Ready:** Required evidence is complete and no release-blocking issue remains within the assessed scope.
- **Ready with documented risks:** Remaining issues are understood, explicitly accepted by the authorised owner and have mitigation or follow-up.
- **Not ready:** A critical failure, missing evidence or unacceptable unresolved risk remains.
- **Inconclusive:** The assessment could not be completed or evidence is insufficient.

## 7. Safe execution

Never run destructive, load-intensive or security-invasive tests against production without explicit authorisation and a controlled plan. Prefer isolated test environments, synthetic data and least-privilege credentials.

## 8. Gate reporting

Record the build or commit, environment, execution time, test suites, pass/fail/skip/block counts, coverage scope, defects, exceptions and final decision. State what was not tested.
