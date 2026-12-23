# Product decision record: reliable corporate booking

**Classification:** Reconstructed portfolio exercise; not an employer decision or production result.

## Problem
An internally approved trip request is not necessarily a supplier-confirmed booking. If a supplier accepts a request but its response times out, blindly retrying can create duplicate bookings or charges. Travellers need accurate status; operations teams need a safe recovery path.

## Users
- Traveller: understand whether a trip is approved, booked or needs action.
- Arranger: manage requests and incomplete outcomes.
- Travel operations: resolve supplier exceptions without duplicate transactions.
- Finance: distinguish approved budget, committed spend and actual spend.

## Options considered
| Option | Benefit | Trade-off | Decision |
|---|---|---|---|
| Treat approval as confirmation | Simple UI | Misrepresents supplier state | Reject |
| Retry every timeout | May recover transient errors | Duplicate booking risk | Reject |
| Explicit lifecycle plus reconciliation | Accurate state and safer recovery | More orchestration work | Select |

## Proposed state model
`REQUESTED → POLICY_CHECKED → PENDING_APPROVAL → APPROVED → BOOKING_PENDING → CONFIRMED`

Exception states include `REJECTED`, `POLICY_EXCEPTION`, `BOOKING_FAILED`, `CONFIRMATION_UNKNOWN`, `CANCEL_PENDING` and `CANCELLED`. An uncertain supplier response enters reconciliation; it does not trigger a blind second create request.

## MVP boundary
**P0:** request and policy evaluation; approval routing; supplier booking with idempotency; separate approval/booking/ticketing states; reconciliation queue; traveller-facing status and timestamps.

**P1:** multi-city component status; provider polling/webhooks where supported; exception ageing dashboard; finance export separating committed and actual spend.

**Out of scope:** automatic policy changes, autonomous supplier switching and predictive/AI recommendations.

## Illustrative prioritisation
Scores below are assumptions for demonstrating RICE, not customer research.
| Feature | Reach | Impact | Confidence | Effort | RICE |
|---|---:|---:|---:|---:|---:|
| Explicit booking status | 800 | 3 | 0.85 | 4 | 510 |
| Reconciliation queue | 120 | 3 | 0.80 | 3 | 96 |
| Spend forecast dashboard | 60 | 1 | 0.65 | 5 | 7.8 |
| AI itinerary suggestions | 200 | 1 | 0.40 | 8 | 10 |

Formula: `Reach × Impact × Confidence ÷ Effort`.

## Success measures
| Metric | Definition | Baseline/target |
|---|---|---|
| Confirmed booking rate | Confirmed supplier bookings / eligible attempts | Measure baseline first |
| Unknown-outcome ageing | Median time to reconcile uncertain supplier outcome | Measure baseline first |
| Duplicate booking rate | Confirmed duplicate bookings / confirmed bookings | Establish baseline; target near zero |
| Booking support contact rate | Booking-related contacts / booking attempts | Measure baseline first |
| Status comprehension | Users correctly identifying state and next action | Validate through usability tests |

## Validation plan
Interview travellers, arrangers and operations; map current exceptions; review supplier API capabilities; prototype the state model; usability-test status comprehension; pilot with one supplier; compare operational measures with a pre-launch baseline.

## Risks
Supplier API inconsistency (provider adapters and contract tests); duplicate transactions (idempotency and reconciliation); stale status (last-updated time and ageing alerts); misleading finance figures (separate actual/committed/estimated/forecast); privacy (data minimisation and RBAC).

## Decision
Select explicit booking states with reconciliation. This prioritises transaction integrity and traveller trust over superficial workflow simplicity. Revisit if customer research, supplier capabilities or measured data change the assumptions.

**Portfolio integrity:** reconstructed workflow and decision exercise, not a shipped feature, employer artefact, customer interview or measured result.
