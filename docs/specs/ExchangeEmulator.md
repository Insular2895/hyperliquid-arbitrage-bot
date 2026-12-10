# ExchangeEmulator

## Purpose

Émuler réception, validation, ordre, fill, partial, cancel et unknown.
## Responsibilities

Arrival timing, precision/rules, order lifecycle and account effects.
## Non-responsibilities

Ne génère pas la réponse générale du marché.
## Inputs

ExecutionPlan, ShadowBook, latency distributions, exchange rules.
## Outputs

Order/Fill/Account events identiques aux contrats live.
## Dependencies

PrecisionEngine, FeeEngine, OrderStateMachine, ClockAndRng.
## State

Per-run orders, fills, nonces and account ledger.
## Algorithms / formulas

QF-084 arrival; fill mechanics by declared fidelity.

### Contrat challenger 2026-12-10
HFTBacktest partialfillexchange.rs ack_new 387–653 parcourt niveaux et partial IOC; GTX crossing candidat ALO à vérifier. Même snapshot à arrival, qty/limit, precision, fees et latence imposée en parité déterministe. Stochastique : scénario/tirages exogènes communs si injectables, sinon distributions et CI ; seed identique ne garantit pas mêmes tirages entre moteurs. ShadowBook déduit profondeur; external replay ne consomme pas depth entre ordres, donc isolated intent only si unsupported joint. Map status/reject/cancel/partial et fees aux contrats core, no atomic batch, no external lifecycle authority. Negative latency code = rejet technique typé + délai positif; pas de temps négatif. Future oracle hors décision.

## Invariants

No atomic batch assumption; fills dedupable; cancel sent≠cancelled.
## Failure modes

Lost response, duplicate/partial fill, reject, timeout, disconnect.
## Risk interactions

Scenarios exercise recovery/reconciliation and reservations.
## Performance requirements

Deterministic per run manifest/RNG/seed; cross-engine exact parity only deterministic supported fields; calibration distributions separately; accelerated replay capable.
## Metrics

Outcome rates, timing, rule rejects, parity error.
## Persistence

Emulated events and rule/model versions.
## Configuration

Latency/failure distributions and external rules verified.
## Tests

All state transitions, races, restart, property and live calibration.

HBP-01..06/08/11/12 : buy4 asks100x2,101x3 cap101=>4 VWAP100.5; cap100=>2; shared depth, partials et latency. Voir [protocole](../research/hftbacktest-parity/README.md). Tests non exécutés.

## Maturity requirement

M2 before execution core; actual parity improves at M4.
## Open calibrated parameters

Latency/failure/fill distributions and exchange mechanics.
