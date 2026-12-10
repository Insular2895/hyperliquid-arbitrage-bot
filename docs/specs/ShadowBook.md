# ShadowBook

## Purpose

Représenter le carnet alternatif après nos ordres simulés.
## Responsibilities

Clone/overlay, mechanical consumption, reservations and branch/rejoin.
## Non-responsibilities

Ne simule pas participant/cross-market response lui-même.
## Inputs

Historical BookState, shadow actions/fills, branch policy.
## Outputs

Counterfactual BookState and mechanical impact trace.
## Dependencies

BookEngine, NetConvert, ClockAndRng.
## State

Per-branch overlays and consumed levels.
## Algorithms / formulas

QF-009..013/042; deterministic level depletion.

### Contrat challenger 2026-12-10
Core propriétaire overlay par branch/marché. Deux buy4 sur ask5 avant replenishment => total≤5, second≤1 après premier fill4, jamais 8. Déduire mécanique une fois; séparer historical updates et rejoin explicite, pas de restauration par snapshot sans policy. HFTBacktest isolated reference ne valide pas joint route si depth réutilisée. NetConvert et reservations canoniques.

## Invariants

No negative depth; no double consumption; base history immutable.
## Failure modes

Historical conflict after intervention, invalid rejoin, memory explosion.
## Risk interactions

Constrains capacity/recovery scenarios.
## Performance requirements

Copy-on-write/overlay may be optimized after benchmark; bounded horizon.
## Metrics

Levels/bytes per branch, impact, conflicts/rejoins.
## Persistence

Branch manifest and impact trace, not rewritten RAW.
## Configuration

Branch horizon/rejoin policy/fidelity.
## Tests

Golden walks, concurrent routes, branch determinism, conflict policies.

HBP-03/11 : shared depth, branch/rejoin, no negative qty, no depth creation by slices. QF-009..013/042 unchanged. Voir [protocole](../research/hftbacktest-parity/README.md). Tests non exécutés.

## Maturity requirement

M2 F1; advanced response later.
## Open calibrated parameters

Horizon/rejoin and data structure performance.
