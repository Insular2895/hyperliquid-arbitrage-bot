# InfrastructureROI

## Purpose

Décider upgrades/downscales sur valeur économique marginale robuste.
## Responsibilities

Map latency to capture/PnL, full costs, LCB and decision report.
## Non-responsibilities

Ne confond pas correlation et causalité, ni efficiency ratio et objective.
## Inputs

Benchmarks, survival/opportunity universe, costs, strategy/capital assumptions.
## Outputs

Upgrade/keep/downscale recommendation with uncertainty.
## Dependencies

InfrastructureBenchmark, EdgeSurvivalEngine, AccountingEngine.
## State

Comparison study/version and assumptions.
## Algorithms / formulas

QF-085..093.

### Contrat challenger 2026-12-10
Estimate incremental capture via QF-085..093, same routes/capital/strategy/fidelity, account for feed quality, added CPU/network/storage, dependency/maintenance/license costs. Infrastructure upgrade → canonical QF-091 (LCB of gross PnL delta > SF * incremental cost) and robust NetPnL; cost-saving/downscale per existing QF-089/090 and NetPnL comparison. Software replacement engineering savings at measured safety/exactness/perf/total-cost and economic-envelope parity is a separate selection gate in research, not a bypass of QF-091. Quant models use QF-101; research tools use research fidelity/cost/time criteria. A technical KEEP is not a live permit. No microbench percentage alone, no promotion if tail risk worsens or support insufficient.

## Invariants

Same strategy/universe; no double costs; external prices dated.
## Failure modes

Selection bias, over-attribution, stale price, wide CI, regime dependence.
## Risk interactions

Security/reliability can veto positive ROI.
## Performance requirements

Offline analysis only.
## Metrics

ΔPnL/ΔCost/NetUpgrade/ROI/LCB/SF/capture and stability.
## Persistence

Study manifest/data/report/approval.
## Configuration

Horizon/confidence/SF/cost model versioned.
## Tests

Null/negative/zero-cost cases, bootstrap, sensitivity and double-count checks.

QVA-09 + FDO-12/NAP-14: paired conditions and attribution, no promotion from faster local sign/decode alone. Voir [protocole](../research/quantitative-validation/README.md). Tests non exécutés.

## Maturity requirement

M2 analysis; owner review before change.
## Open calibrated parameters

SF, confidence/horizon and causal attribution method.
