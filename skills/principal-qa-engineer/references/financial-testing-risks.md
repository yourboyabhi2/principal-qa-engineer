# Financial Testing Risks

## Purpose

Use this reference to discover finance-specific failure modes and translate applicable risks into testable properties. It is not a substitute for the application's actual business requirements, accounting policy or legal obligations.

## 1. Monetary representation and calculations

Investigate:

- Decimal precision and use of decimal-safe arithmetic.
- Rounding mode, rounding stage and currency-specific precision.
- Currency conversion rates, rate timestamps and stale-rate handling.
- Tax, fee, interest, discount and allocation calculations where applicable.
- Large values, very small values and values at precision boundaries.
- Consistency between displayed, stored, exported and reported amounts.
- Splits and allocations: the parts add up to the original, and the remainder is assigned by a defined rule (100.00 split three ways).
- Serialisation: amounts keep their precision across JSON, JavaScript numbers, CSV, spreadsheets and database column types.
- Minor units differ by currency (JPY has 0 decimal places, INR 2, KWD 3).

Tests should use independently calculated expected results and explicit tolerances only where the domain permits them. Avoid binary floating-point for monetary calculations unless the design explicitly accounts for its limitations.

## 2. Balances and accounting invariants

Where the product maintains balances or accounting entries, verify applicable invariants such as:

- Opening balance plus movements reconciles to closing balance.
- Debit and credit totals balance where double-entry accounting applies.
- A transaction is reflected consistently in all related records.
- Reversals and adjustments preserve traceability.
- Reports and transaction histories agree with the underlying source records.

Derive the actual invariants from the product's accounting model. Do not assume every finance application uses double-entry accounting.

## 3. Transaction integrity

Test applicable behaviour for:

- Atomic commit or rollback.
- Duplicate submission and idempotency keys.
- Retries after timeouts or lost responses.
- Partial failures across dependent operations.
- Concurrent updates and race conditions.
- Lost updates, stale reads and isolation anomalies.
- Reversal, cancellation and correction workflows.
- Exactly-once business effects where the system promises them.
- Webhooks and messages that arrive twice, late or out of order, or carry an invalid signature.
- The same idempotency key reused with a different payload.

A timeout does not prove that a transaction failed. Verify the final persisted state and whether retrying can create a duplicate effect.

## 4. Input validation and boundaries

Consider:

- Missing, null, blank, malformed and unexpected values.
- Zero and negative amounts where relevant.
- Minimum and maximum permitted values.
- Excessive precision and rounding boundaries.
- Invalid or future dates, period boundaries and leap days.
- Invalid account, customer, entity or reference identifiers.
- Closed, frozen, inactive or otherwise restricted records.
- Duplicate references and repeated actions.

Expected outcomes must come from documented business rules.

## 5. Authorization and privacy

Test server-side enforcement, not just UI visibility:

- Users cannot access another user's or tenant's data.
- Role and permission changes take effect as expected.
- Direct API calls cannot bypass access checks.
- Object identifiers cannot be manipulated to access unauthorised records.
- Sensitive information is not exposed in responses, logs or exports.
- Session expiry and revocation are handled correctly.
- Segregation of duties: where maker-checker or approval limits apply, one user cannot both create and approve.
- Audit trail records who changed what and when, and ordinary users cannot alter it.
- Background jobs, caches, searches and exports respect tenant boundaries too.

Use synthetic accounts and data in approved test environments.

## 6. Dates, periods and reporting

Where relevant, test:

- Time zones and daylight-saving transitions.
- Date-only versus timestamp semantics.
- Month-end, quarter-end and year-end boundaries.
- Posting date versus transaction date.
- Backdated and future-dated entries.
- Consistency between reports, filters, exports and persisted data.

## 7. Resilience and recovery

Explore:

- Network loss during submission.
- Service timeout and dependency unavailability.
- Database errors and transaction rollback.
- Retry and backoff behaviour.
- Session expiry during a workflow.
- Reconciliation after interrupted processing.
- Safe recovery without duplicate or missing financial effects.
- Schema and data migrations preserve totals and record counts; rollback is rehearsed.

## 8. Risk-to-test mapping

For each applicable risk, document:

| Field | Required detail |
|---|---|
| Risk | What could go wrong? |
| Impact | Financial, operational, security or reporting consequence |
| Trigger | Input, state, timing or failure condition |
| Expected invariant | What must remain true? |
| Test level | Unit, integration, API, E2E or exploratory |
| Evidence | Assertion, persisted state, log or report |
| Residual risk | What remains unverified? |

Do not report a risk as covered merely because a similarly named test exists. Confirm that the test exercises the relevant failure mode and asserts the required outcome.
