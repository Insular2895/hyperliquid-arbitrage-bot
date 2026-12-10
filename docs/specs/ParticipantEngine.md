# ParticipantEngine

## Purpose

Fournir contexte de réponse agrégée et signatures pseudonymes validées.
## Responsibilities

Feature assembly, champion/challenger inference, OOD/agreement and artifact loading.
## Non-responsibilities

Ne revendique aucune identité et ne simule pas des agents comme vérité.
## Inputs

Point-in-time microstructure, trades, optional addresses, model artifact.
## Outputs

ParticipantResponseContext with confidence/provenance.
## Dependencies

OFIEngine, VolatilityEngine, Recorder, ClockAndRng.
## State

Approved model/version and bounded online summaries.
## Algorithms / formulas

Aggregate statistical inference; QF-102/103 confidence inputs.

### Contrat challenger 2026-12-10
HFTBacktest RiskAdverseQueueModel et ProbQueueModel (queue.rs 44–220) F2 research: front depth, trades decrement, depth clamp, no double trade/depth subtraction, finite probability, lot rounding and censor. L2 != exact queue/cancel; validate observed fills, uncertainty and adverse selection. ABIDES scheduler/exchange NASDAQ-like F4/P5 synthetic only, not Hyperliquid truth or identities. Alphalens methods offline vs empirical champion.

## Invariants

Address≠identity; no unsupported feature; fallback conservative.
## Failure modes

OOD, drift, model NaN, feature mismatch, privacy leakage.
## Risk interactions

LOW/REJECT blocks dependent capability, never hard safety.
## Performance requirements

Small bounded Rust inference; training offline.
## Metrics

Calibration/lift/OOD/disagreement/latency/feature coverage.
## Persistence

Model/feature/schema manifests and predictions.
## Configuration

Champion version, enabled feature groups, fallback.
## Tests

Feature parity, OOS, model corruption/NaN, latency and privacy.

HBP-07/08/12, QVA-02..07 : queue/partial calibration, no lookahead, no synthetic market proof. Voir [protocole](../research/README.md). Tests non exécutés.

## Maturity requirement

M2 offline; M3 observe; decision after lift; agents research only.
## Open calibrated parameters

Champion class, clusters, OOD and promotion gates.
