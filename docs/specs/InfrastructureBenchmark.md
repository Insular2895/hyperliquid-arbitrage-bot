# InfrastructureBenchmark

## Purpose

Comparer plateformes/réseaux/container avec une méthode reproductible.
## Responsibilities

Run manifest, controlled probes, first-arrival/RTT/jitter/CPU/disk/feed measurements.
## Non-responsibilities

Ne trade pas et ne choisit pas sur ping seul.
## Inputs

Candidate environment, identical probe/config/window definitions.
## Outputs

BenchmarkReport with raw distributions/confidence.
## Dependencies

InfrastructureMonitor, FeedAdapter, Recorder, ClockAndRng.
## State

Per-run samples and environment manifest.
## Algorithms / formulas

QF-084..087; paired/controlled comparisons when possible.

### Contrat challenger 2026-12-10
FDO/NAP/HBP/QVA manifests pin source/release, machine, clocks, toolchain, config, fixtures, run order/warmup/repeats. Godzilla methodology reference, strict causal trace IDs instead of nearest timestamp join; Nautilus published Criterion means not our P50. Local decode/book/sign/serialize/mock vs replay vs paired public shadow vs approved micro-live separate. Record p50/p95/p99/p99.9, sample count/uncertainty, alloc/CPU/RSS/disk/bytes/drops, first-arrival, feed age, recovery; no sum of unrelated percentiles, no network/matching claim from mock. Benchmark has no order permission or production signer; micro-live evidence produced only by separately approved canonical trading workflow, imported offline. Research runs isolated from production; paired read-only sessions use declared resource/rate-limit budgets and comparable host/clock; no resource contention with live. Evaluate precision+safety and class-specific gates (QF-091 for infra upgrade, technical parity/maintenance for component, QF-101 for model, research value for lab), not fastest alone. Attribute durable commit wait once in QF-084; compare safe persistence options and full tick-to-send separately from local mock.

## Invariants

Comparable universe/config; clock quality declared; no hidden tuning.
## Failure modes

Regime mismatch, insufficient sample, clock skew, provider throttling.
## Risk interactions

No live promotion without stability/security checks.
## Performance requirements

Must not share resources with live trading unless explicitly safe/read-only.
## Metrics

All latency tails, loss/reconnect, CPU/scheduler, disk/recorder/container overhead.
## Persistence

Raw samples/report/environment hashes.
## Configuration

Duration/warmup/probes/candidates versioned.
## Tests

Synthetic latency, reproducibility, clock failure and report integrity.

FDO-12, NAP-14, HBP-12, QVA-08/09: same conditions, causal trace, manifest, no order, confidence and negative trial. Voir [protocole](../research/README.md). Tests non exécutés.

## Maturity requirement

M2 tool; production decision needs repeated evidence.
## Open calibrated parameters

Duration/sample/support and candidate list.
