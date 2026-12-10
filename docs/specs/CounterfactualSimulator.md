# CounterfactualSimulator

## Purpose

Produire des distributions de scénarios plausibles sous intervention.
## Responsibilities

F0–F4 orchestration, latency sampling, response coupling, outcome aggregation/confidence.
## Non-responsibilities

Ne prétend pas reconstruire le futur exact.
## Inputs

Replay state, plan, manifest, latency/models/fidelity.
## Outputs

OutcomeDistribution and calibration evidence.
## Dependencies

ExchangeEmulator, ShadowBook, response engines, ClockAndRng, AccountingEngine.
## State

Per-run branch state, seed and manifests.
## Algorithms / formulas

QF-048..063/075..080; exogenous vs interactive modes.

### Contrat challenger 2026-12-10
F0 canonical replay; F1 HFTBacktest partial/latency isolated; F2 pessimistic/probabilistic queue models after evidence; F3 proprietary response/ShadowBook; F4 ABIDES synthetic stress only (P5), not market truth. Shared comparison manifest and distinct run manifests; deterministic fixtures exact on supported fields, stochastic exogenous scenarios common where injectable (otherwise distribution comparisons with CI); same seed across packages not sufficient. Normalized outcomes/quality, unsupported cases explicit. Aucun external runtime, double depth ou maker promotion automatique. Hot path uses bounded approved summaries; F4 synthetic != observed proof.

## Invariants

Mechanical/response separation; no lookahead; fidelity honestly declared.
## Failure modes

Double consumption, branch inconsistency, model OOD, false certainty.
## Risk interactions

Provides EV/tails/confidence; cannot override hard gates.
## Performance requirements

Offline scalable; hot path uses precomputed summaries only.
## Metrics

Bias/calibration/tail coverage/runtime/scenario convergence.
## Persistence

RunManifest, scenarios/summaries and artifacts.
## Configuration

Fidelity, samples, horizon/rejoin and model versions.
## Tests

Determinism, golden F0/F1, decomposition, no-lookahead, convergence.

HBP-01..12, QVA-06/07 : mechanical/queue parity, OOS calibration, synthetic stress distinct. Voir [protocole](../research/hftbacktest-parity/README.md). Tests non exécutés.

## Maturity requirement

F0/F1 native M2; F2 M2/M3 no orders, bounded maker pilot Phase 22 for evidence only, then M4/Phase 23 after observed OOS calibration; F3 calibrated; F4 RESEARCH. HFTBacktest/ABIDES optional; no TT baseline dependency.
## Open calibrated parameters

Sample count, horizons, rejoin, response models/confidence.
