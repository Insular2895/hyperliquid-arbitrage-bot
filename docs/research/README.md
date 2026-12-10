# External challengers — audit and benchmark index

2026-12-10 | Baseline documentaire Insular2895/hyperliquid-arbitrage-bot commit 8994edcc5264b1a6bd0652b7a4724488ccaac53b. Statut : M0 / PROPOSED FOR REVIEW. Ce document enregistre l'audit statique ciblé, pas un audit exhaustif de chaque ligne des packages, ni un benchmark exécuté. 46 modules, 110 QF, 30 INV, 26 phases conservés. Les dossiers sont des plans de recherche, pas des moteurs supplémentaires.

## Décisions et placement

| Candidat | Destination | Statut |
|---|---|---|
| Public compact l2 | FeedAdapter/Normalizer/BookEngine | PROTOTYPE PRIORITAIRE, l2Book baseline |
| Nautilus book sync/recovery | mêmes modules | ADAPT CANDIDATE |
| Nautilus precision/converters | PrecisionEngine | REFERENCE / correct protective rounding |
| Nautilus signing/nonce/transport/reports | Signer/NonceManager/ExecutionTransport/ReconciliationEngine | CHALLENGER isolé contre SDK Rust et baseline minimal |
| HFTBacktest IOC/latency | ExchangeEmulator/EdgeSurvivalEngine | CHALLENGER F1 |
| HFTBacktest queue models | CounterfactualSimulator/ParticipantEngine | CHALLENGER F2 après données et calibration |
| Godzilla benchmark | InfrastructureBenchmark | METHODOLOGY ONLY ; strict trace IDs |
| Alphalens Reloaded | QuantEngine/EdgeSurvival/ParticipantEngine | OFFLINE METHODS ONLY |
| ABIDES JPMC | Participant/CrossMarketResponse F4/P5 | FUTURE stress reference, archived |
| D-Tale | research artifacts | OPTIONAL isolated local, no credentials, review CVEs |
| GS Quant / Empyrical / QuantStats | Accounting/report metrics | REFERENCE/optional offline; no new runtime dependency |
| HeraclesQL / Notebooker / Gryphon | monitoring/research/infrastructure | SKIP V1; added systems not justified |
| Godzilla core / triangular strategy | none | SKIP production; no proven gain on our same-venue graph/recovery |
| ArcticDB | none initial | SKIP until measured Recorder/Parquet/DuckDB bottleneck |

## Four protocols

| Campaign | Folder | Test IDs | Phases |
|---|---|---|---|
| FDO | [feed-optimization](feed-optimization/README.md) | FDO-01..12 | 2–5,8,19 |
| NAP | [nautilus-parity](nautilus-parity/README.md) | NAP-01..14 | 2,5,12–14,19–20 |
| HBP | [hftbacktest-parity](hftbacktest-parity/README.md) | HBP-01..12 | 8,18,21–23 |
| QVA | [quantitative-validation](quantitative-validation/README.md) | QVA-01..10 | 15,21–22,26 |

## Shared protocol

[Coherence report and phase allocation of all 48 test IDs](COHERENCE_REPORT.md).

1. Baseline minimal Rust with same canonical contracts, no duplicate execution/ledger. Pin source commit/release/license, transitive lock, build mode, CPU/OS/arch/kernel, runtime, config_id, dataset/fixture checksums, RNG seed, timing/instrumentation, scope, capability, allowed time/compute budget. Tree hashes from audit are source-tree identifiers, not release approvals. Re-fetch exact source revision at implementation. Official exchange rules below were opened 10/12/2026; revalidate before phase.
2. Pre-register comparison_id, hypothesis, candidate, baseline, success metrics, non-critical tolerances/CI, minimum sample/support, regime coverage, max compute cost, stop condition. No threshold invented after seeing holdout. Results: NOT_RUN / PASS / FAIL / INCONCLUSIVE. Decisions: KEEP (only reviewed capability), ADAPT (specific repair and retest), SKIP (no material gain or incompatible), INCONCLUSIVE (insufficient evidence). Negative results retained. Native baseline DoD mandatory; challenger NOT_RUN/SKIP/INCONCLUSIVE cannot block independent baseline progression; the specific capability cannot be promoted. All hard baseline safety tests remain obligatory. No optional package installation required.
3. Separate local microbench, deterministic replay, read-only paired shadow and explicitly approved micro-live. Local reference fixtures are not real trading performance. Baseline and candidate share a comparison manifest (inputs, units, clock, fees, precision, market scope, size, route and F/P fidelity), but separate run manifests (candidate/version/RNG). Deterministic fixtures impose the same arrivals and exogenous events. Stochastic comparisons use pre-generated common exogenous scenarios/draws when supported; identical seeds alone do not ensure identical random sequences. If common draws cannot be injected, compare distributions with uncertainty, not per-fill equality. Feed comparisons use common price/quantity view, depth/aggregation/cutoff, and track unmatched coverage, not pretend timestamps identical. CPU/RSS/alloc/bytes/drop and p50/p95/p99/p99.9, sample counts/variability; record stage latency/trace ID, not sum unrelated percentile values. Repeat paired A/B order with warmup, disclose concurrency and clock accuracy. Benchmark CLI never submits, cancels or signs with production keys. Market writes for approved micro-live evidence occur only through the canonical trading workflow and separately scoped owner permission; the benchmark imports resulting evidence offline.
4. Hard gates non-compensatory: INV-001..030, actual fills, no unknown→zero, no duplicate order/fill/fees, no cap breach, no depth reuse, no unexpected signature/fee, no future data. All critical tests pass, no unexplained divergence. Then apply distinct decision classes: infrastructure upgrade → QF-091 and NetPnL (QF-085..093); software component → exact deterministic parity, reliability/security, performance/resource/cost non-regression and measured maintenance/development savings or material technical benefit; quantitative model → QF-101 positive robust OOS value after compute/operational cost, calibration and tail/confidence gates; research tool → improved fidelity/reproducibility or research cost/time at equivalent integrity. Risk reduction is an evaluation dimension, not permission to bypass QF-101. Classify before test; a technical KEEP is not a live approval. Include tails and recovery. No automatic import or promotion.
5. Produce manifest.json, raw_samples.parquet, parity_diffs.parquet, quality/coverage.json, gate_results.json, report.md, reviewer decision, rollback reference. Schema fields: comparison_id, run_id, candidate/baseline/version, evidence_type, trace_id, market/route, mode, size, state_cutoff, feed/metadata/fee/model versions, latency components, fills, residual/recovery, pnl breakdown, quality, reason, confidence. No secrets. Immutable artifacts.
6. Runtime consumption only approved versioned artifact through Capability Manifest; shadow outputs cannot affect live. Rollback first disables new risk; retains active reservations, freezes new intents, keeps account/order streams and current signer/transport/recovery available, resolves unknown/resting/partial orders and safely resolves existing route exposure; reconcile and prove quiescence. Then verify compatible target manifest/image/schema/nonce fence and acquire exclusive ownership, bootstrap new feed epoch, reconcile again before READY. No switch of authoritative feed/transport/signer mid-route under ordinary rollback. If old path unusable, remain risk-off, use only separately approved emergency recovery under exclusive ownership; unresolved exposure blocks ordinary switch. No automatic switching that hides a gap. If license/rights/correctness fail, stop before activation.

## Official exchange reference (opened 10 Dec 2026)
- [WebSocket subscriptions](https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api/websocket/subscriptions): WsBook, WsL2 snapshot/diffs and removed indices, p/s only on updates; no sequence guarantee claimed here.
- [Tick and lot size](https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api/tick-and-lot-size), [nonces/API wallets](https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api/nonces-and-api-wallets), [exchange endpoint](https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api/exchange-endpoint). Revalidate current rules, permissions, rate limits and data use at admission.
- Exact source line anchors in campaign docs are from inspected source snapshot; default branch may drift. 
No package compiled, no network/market capture, no live or backtest run by this revision. Published benchmark values are author-reported, not our measurements.
