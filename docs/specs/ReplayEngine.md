# ReplayEngine

## Purpose

Rejouer les événements historiques dans le même core de façon reproductible.
## Responsibilities

Manifest validation, ordering, Clock/RNG, checkpoint restore, exact/fast modes.
## Non-responsibilities

Ne réécrit pas l'historique et ne garantit pas un contrefactuel exact.
## Inputs

Dataset/chunks/checkpoints and RunManifest.
## Outputs

Normalized events, deterministic run outputs and data-quality report.
## Dependencies

Recorder contracts, ClockAndRng, all core consumers.
## State

Cursor/cutoff/simulated clock/seed/checkpoint.
## Algorithms / formulas

Recorder order and timing; no-lookahead; optional simulator integration.

### Contrat challenger 2026-12-10
RunManifest inclut comparison/baseline/candidate IDs, code/dependency versions, source/protocol/metadata/fees, dataset checksums, config, clock/seed, F/P fidelity, environment, latency source (synthetic/measured/oracle) et conversion loss. Same normalized events vers core. Reproducibility hash uses complete individual run manifest; comparison_id references common inputs/scenarios and separate candidate/baseline run IDs; common scenario table keyed by event/intent, seed alone not cross-engine equivalence. HBT DERIVED par instrument/version, aucune correction de timestamp ne remplace canonical recorder order. Future interpolation oracle descriptif seulement. F0 hashes, F1 isolated, F2 calibrated et F4 synthetic distincts.

## Invariants

Same manifest→same output; future invisible; gaps declared.
## Failure modes

Corrupt/missing chunk, incompatible schema, bad checkpoint, clock leakage.
## Risk interactions

Invalid fidelity blocks promotion evidence.
## Performance requirements

Exact and accelerated; deterministic before speed.
## Metrics

Events/s, determinism hashes, gaps, checkpoint speed, parity.
## Persistence

RunManifest/results/logical output hashes.
## Configuration

Mode/speed/fidelity/dataset/config/model/seed explicit.
## Tests

Repeat hashes, checkpoint equivalence, no-lookahead, schema/gap failures.

FDO-09/10, HBP-05/09/10/12, QVA-02/04 : repeat hashes, no-lookahead, scope/time/grid, cutoff. Voir [protocole](../research/hftbacktest-parity/README.md). Tests non exécutés.

## Maturity requirement

M2 foundation before advanced strategy.
## Open calibrated parameters

Checkpoint cadence/cache and acceptable data quality by experiment.
