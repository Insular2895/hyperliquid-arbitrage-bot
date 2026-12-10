# ReconciliationEngine

## Purpose

Aligner état local avec vérité exchange avant nouveau risque.
## Responsibilities

Fetch/stream sync, compare orders/fills/balances/fees/reservations and resolve.
## Non-responsibilities

Ne restaure pas un checkpoint ancien comme vérité.
## Inputs

Local ledgers/checkpoints and exchange account/open-order/fill evidence.
## Outputs

ReconciliationState/events, verified snapshot or escalation.
## Dependencies

Typed query requests via read-only transport interface; Order/Fill/Inventory/Accounting/Reservation snapshots and events. Emits evidence/results to Coordinator and canonical reducers, no synchronous reverse calls.
## State

RECONCILE_REQUESTED/FETCHING/COMPARING/RESOLVING/CONSISTENT ou UNRESOLVED.
## Algorithms / formulas

Set/ledger comparison and idempotent missing-event application.

### Contrat challenger 2026-12-10
Nautilus execution.rs reports/reconnect (2322–2478,2629–2818,3517+) et SDK read-only références. Query adresse compte/subaccount réelle, pas agent; scope spot et pagination complète. Snapshot+late events jusqu'au cutoff; comparer CLOID/OID/fill keys, balances, fees, réservations, terminal proof. Duplicate identique no-op; conflit/page manquante non résolus => UNRESOLVED. Aucun rapport externe autoritaire sans application canonique.

## Invariants

Exchange truth wins; no new risk until VERIFIED.
## Failure modes

API unavailable/inconsistent, pagination gap, duplicate, unresolved balance.
## Risk interactions

Forces RECONCILING/RECOVERY_ONLY/HALTED; may trigger recovery.
## Performance requirements

Correctness over latency; bounded retries/backoff and operator visibility.
## Metrics

Duration/discrepancies/resolutions/failures/retries.
## Persistence

Queries/evidence/diffs/actions and final proof.
## Configuration

Sources/backoff/escalation; no automatic optimistic resolution.
## Tests

Restart, lost response, late/duplicate fills, partial pages, outage.

NAP-09..13: ACK perdu, partial/duplicate, cancel race, late fill/restart, wrong agent scope, pagination, rate limit. Voir [protocole](../research/nautilus-parity/README.md). Tests non exécutés.

## Maturity requirement

M2 emulator; M3 live account; M4 prerequisite.
## Open calibrated parameters

Retry/escalation time and evidence freshness.
