# Codex Implementation Plan — Existing Technical Phases 1–26

`DOCUMENTATION STATUS: PREPARED FOR HUMAN REVIEW — NO PHASE AUTHORIZED`

## 1. How to use this plan

This is a development view of the existing
[Technical Implementation Roadmap](docs_v2/17_IMPLEMENTATION_ROADMAP.md). It preserves exactly its
26 phases, dependency order and meanings. The roadmap and owning masters remain authoritative; this
plan neither creates Phase 27 nor turns logical `FOP-*` operations into presumed Rust symbols.

For every phase, resolve exact interfaces and state writers through the
[Canonical Source Index](docs_v2/CANONICAL_SOURCE_INDEX.md),
[Domain Interface Catalog](docs_v2/_analysis/pass13_master_architecture/DOMAIN_INTERFACE_CATALOG.md),
[State Ownership Matrix](docs_v2/_analysis/pass13_master_architecture/STATE_OWNERSHIP_MATRIX.md) and
[scenario catalogue](docs_v2/CANONICAL_SOURCE_INDEX.md#6-scenario-catalogue). QF/SI/scenario lists
below are principal routes, not replacement definitions. The exact per-phase master, deep-spec,
interface and state-effect locators are fixed in
[Phase Contract Test Matrix §2.1](PHASE_CONTRACT_TEST_MATRIX.md#21-exact-contract-interface-and-state-resolution);
they are part of every phase section rather than optional supplementary reading.

For scope-polymorphic phases (Replay, Shadow, Micro-live and Scaling), a single global QF/SI list
would be false precision. Their phase row therefore gives the mandatory core set and requires the
exact additional producer QF/SI IDs to be enumerated in the reviewed `RunManifest` or
`CapabilityManifest`. “Applicable” without that retained resolved set is nonconforming.

Three dispositions are always separate:

1. **technical exit** — the phase DoD has attributable evidence;
2. **maturity** — M0–M5 for the exact capability/scope;
3. **authorization** — a human record permits the next exact phase/scope.

No row currently has implementation authorization. Every phase requires a non-stale, exact-commit,
exact-tree, exact-scope AuthorizationRecord. Capital/effect permission is always separate.

## 2. Common entry, work and exit rules

- Entry: upstream technical exits/maturity required by the
  [dependency matrix](docs_v2/_analysis/pass12_build_validate_scale/TECHNICAL_PHASE_DEPENDENCY_MATRIX.md),
  current contracts, open-item disposition, external freshness and exact human authorization.
- Work: implement only named logical responsibilities; preserve one canonical owner, immutable
  dependency snapshots, ordered single-writer commits and typed fail-closed outcomes.
- Tests: reuse the existing 111 scenario IDs and owning golden/property/fault/load/Replay families.
  `SPECIFIED` is not `PASS`.
- Exit: satisfy the owning
  [DoD row](docs_v2/_analysis/pass12_build_validate_scale/TECHNICAL_PHASE_DOD_MATRIX.md), retain a
  versioned evidence report and obtain human exit disposition.
- Next phase: remains unauthorized until a new record is approved. No phase exit grants deployment,
  trading, capital or expansion.

## 3. Phase plans

### Phase 1 — Domain Types / Schemas

- **Objective / owner:** establish unambiguous domain/evidence identities, units, envelopes,
  versions and deterministic dependencies. Data owns schemas/provenance; Formula owns units; no
  type becomes a canonical economic-state owner.
- **Dependencies / entry / authorization:** approved exact documentation only; accepted canonical
  switchover and Phase-1 AuthorizationRecord. See [Phase 1 readiness](PHASE1_READINESS.md).
- **Contracts / inputs:** Data, Formula units, ownership/interface catalogs, Recorder/Replay
  manifest constraints. Strong IDs, typed units, event envelopes, schema/snapshot versions,
  `Clock`, `RngProvider`, `RunManifest` foundations. Principal ARCH `003/005/009/012/016/018`;
  scenarios `A-01/02/07/09/22`, `FUNC-002/003/025`, `RAW-ORDER-01/04/06` and
  `REPLAY-ISO-01..04`; no QF implementation; principal SI `016/017/027/028`. ARCH-016 policy must
  not be invented.
- **Work / failures / performance:** serialization compatibility, deterministic ordering helpers,
  explicit overflow/invalid/version failures, misuse/property tests; no network, books, formulas,
  Risk, orders or capital. Portable deterministic baseline, no ambient time/randomness.
- **Outputs / DoD:** versioned domain contract, fixtures, compatibility/property/misuse results and
  M1 evidence report. Mixed units/IDs, incompatible schemas and hidden time/randomness must fail.
  Human Phase-1 exit review is required; Phase 2 remains separately unauthorized.

### Phase 2 — Hyperliquid Adapters

- **Objective / owner:** translate current external payloads into typed observations/errors at the
  only external-to-domain boundary. Adapters own connection/cache state, never Core state.
- **Dependencies / entry / authorization:** Phase 1 accepted exit; current API/feed facts and
  sanitized fixtures revalidated; separate Phase-2 authorization.
- **Contracts / inputs:** Data Contracts/deep data, Infrastructure transport boundary, `RawEvent`
  and typed event/error interfaces. ARCH `004/013/015/016/017`; scenarios `A-01/04/13/15/17`,
  `FUNC-001/004`, `TEMP-001..003/017/018`; no owned QF; SI `002/003/014/016/025/028`; EXT feed,
  payload, timestamp, sequence, reconnect and authentication facts.
- **Work / failures / performance:** connection/subscribe/reconnect and deterministic parsing/error
  mapping from real fixtures. Unknown/malformed input remains RAW/rejection evidence and cannot
  mutate Book/account/economics. Do not calculate edge or submit orders.
- **Outputs / DoD:** adapter fixture/conformance report proving valid, missing, extra, malformed,
  unknown and reconnect cases. Any unverified external semantic or mutation from malformed data
  fails exit. Phase 3 requires a new authorization.

### Phase 3 — Recorder

- **Objective / owner:** preserve ordered immutable evidence with observable quality and bounded
  non-blocking handoff. Recorder coordinator is the sole Recorder-state owner.
- **Dependencies / entry / authorization:** Phases 1–2 exit; P0–P3 contract frozen; ARCH-019
  durability design/evidence scoped before claiming physical completeness; Phase-3 authorization.
- **Contracts / inputs:** Data, Recorder/Replay, authoritative priority/backpressure and async queue
  matrices; ordered RAW/Core evidence to chunks/manifests/health/gaps. ARCH `001/016/018..021`;
  `A-03/15/16/24`, `FUNC-021/028`, `RAW-ORDER-01..07`, `TEMP-019..021`; SI
  `014/016/017/028`; no QF. Capacities/codec/chunks/retention are calibrated, not invented.
- **Work / failures / performance:** bounded queue, sequence custody, checksums, priorities,
  backpressure, crash/close/torn-write/disk-full and throughput/soak measurement. Core never waits
  indefinitely for ordinary disk; P0 threat is explicit and stops affected new risk.
- **Outputs / DoD:** valid `RawChunkManifest`, quality/gap evidence, throughput/backlog/crash report
  and M1+soak disposition. Silent loss, rewritten order or false durability claim fails. Phase 4
  remains separately authorized.

### Phase 4 — Book Engine

- **Objective / owner:** reconstruct coherent tradable L2 state. Book Engine is the only BookState
  writer.
- **Dependencies / entry / authorization:** Phases 1–3 exits; current snapshot/diff/sequence
  semantics verified; Phase-4 authorization.
- **Contracts / inputs:** Data and Graph consumer contracts; ordered snapshot/diff/heartbeat plus
  metadata to versioned freshness/validity BookState. ARCH `009/013..015/017`; scenarios
  `A-01/07/15/17`, `FUNC-001/004/008`, `TEMP-017`; inputs to QF `001..016`; SI `002/003/027`.
- **Work / failures / performance:** ordering, side sorting, gap/cross/stale detection, resync and
  immutable snapshots; one/many-market load and memory tests. Never infer missing diffs or use a
  midpoint substitute.
- **Outputs / DoD:** golden reconstruction and load report. Snapshot+diff must equal expected book;
  unexplained divergence/gap/cross invalidates the market until resync. Phase 5 needs separate
  authorization.

### Phase 5 — Metadata / Fee / Precision

- **Objective / owner:** provide point-in-time market rules, fees and conservative quantization.
  Metadata, Fee and Precision owners retain their respective states.
- **Dependencies / entry / authorization:** Phases 1–3; compatible Book work may overlap only via
  frozen interfaces; current rule facts revalidated; Phase-5 authorization.
- **Contracts / inputs:** Graph, Formula and Data contracts; metadata/fee/account context to versioned
  rules and invalidations. ARCH `007/009/013..015/022`; `A-07/20/23`, `FUNC-003/009/029`; QF
  `007..008/014..015`; SI `003/017`; EXT fees, precision, minimums, statuses.
- **Work / failures / performance:** base/quote/status, tick/lot/decimal/minimum and actual fee
  context, historical versions, quantizers, boundary/golden/parity and rule-change invalidation.
  Unknown rules reject rather than guess.
- **Outputs / DoD:** exchange-boundary golden report with point-in-time parity. Static examples,
  illegal rounding or stale dependent caches fail. Phase 6 remains separately authorized.

### Phase 6 — Graph / Routes

- **Objective / owner:** deterministically enumerate legal venue-aware structural routes and reverse
  indexes. Graph/Route/index owners publish one coherent generation.
- **Dependencies / entry / authorization:** Phases 1, 4–5; topology/rule versions coherent;
  Phase-6 authorization.
- **Contracts / inputs:** Graph master/deep specs and atomic generation publication. ARCH
  `002/009/011/014/022/024`; `A-03/07/16/17/20`, `FUNC-003/005/007/029/031`, `TEMP-010`; QF
  `017..023`; SI `002/019/027`. ARCH-011 selection policy remains open; metadata facts are external.
- **Work / failures / performance:** Direct/Route2/Cycle3 continuity, direction, exact cycle closure,
  comparator structure, adjacency/`pair_to_routes`, deterministic off-side build and atomic publish.
  No hot-path unbounded graph search or economic/execution label by shape.
- **Outputs / DoD:** route-generation report and deterministic fixtures. Mixed generations,
  duplicates, invalid topology or missing comparator fail. Phase 7 needs separate authorization.

### Phase 7 — NetConvert / Formula Core

- **Objective / owner:** implement one exact versioned mathematical core; Formula operations are
  pure and own no permission/state.
- **Dependencies / entry / authorization:** Phases 1, 4–6 and approved Formula Book; current
  fee/precision facts; Phase-7 authorization.
- **Contracts / inputs:** Formula Book/deep specs and unit/failure matrices. ARCH `007/008/014/023`;
  `A-07/20/22/23`, `FUNC-006..009`; QF `001..027`; SI `003/017/019`.
- **Work / failures / performance:** canonical side-correct L2 walk, fees, rounding, direct/indirect/
  cycle economics, typed numeric/depth/domain failures and Rust/reference parity. Optimized paths
  require exact fallback/parity. No equation fork, double counting or Risk authority.
- **Outputs / DoD:** FormulaVersion, golden vectors and parity report. Unit/sign/rounding/non-finite/
  insufficient-depth disagreement stops all consumers. Phase 8 needs separate authorization.

### Phase 8 — Replay Engine

- **Objective / owner:** execute the same authoritative semantics deterministically in an isolated
  Replay instance. Each run owns its state; no Live state/effect path exists.
- **Dependencies / entry / authorization:** Phases 1, 3–7 and valid datasets/manifests; Phase-8
  authorization.
- **Contracts / inputs:** Recorder/Replay, Data, run-mode isolation and deterministic temporal
  contracts. ARCH `003/009/016/018/021`; `A-03/09/10/24`, `FUNC-022/025/026`,
  `REPLAY-ISO-01..04`, `CT-001..015`, `TEMP-023/026`; consumes the exact QF IDs enumerated by the
  `RunManifest` and no implicit formula set; SI `010/016/017/023/027/028`.
- **Work / failures / performance:** ReplayClock, injected RNG, manifest, exact/accelerated/
  counterfactual scheduling, checkpoints, no-lookahead and DecisionTrace/hash comparison. No
  simplified backtest engine; divergence reports first mismatch with provenance.
- **Outputs / DoD:** DatasetId, ReplayReport and identical repeated trace/hash, plus checkpoint/full
  parity. Hidden time/randomness, invalid region or Live mutation fails. Phase 9 needs authorization.

### Phase 9 — Basic Opportunity Engine

- **Objective / owner:** emit deterministic exact opportunities or machine-readable rejection
  episodes; never permission.
- **Dependencies / entry / authorization:** Phases 4–8 exits; coherent active routes/books/rules;
  Phase-9 authorization.
- **Contracts / inputs:** Graph, Formula, Microstructure baseline and affected-route interfaces.
  ARCH `008/009/014/024`; `A-05/07/16/20`, `FUNC-005..009/013`; QF `016..027`; SI
  `002/015/019`.
- **Work / failures / performance:** affected-only lookup, BBO C1–C4 proof boundaries, FastL1/full-L2
  parity/fallback, direct comparator, exact fees/precision/economics and route classification.
  Stale/incoherent/invalid inputs reject; no unproved permanent BBO reject or live submit.
- **Outputs / DoD:** reproducible opportunity/reject episode dataset and affected-only equivalence
  evidence. False acceptance or C2 false negative fails. Phase 10 needs separate authorization.

### Phase 10 — Account / Inventory / Reservations

- **Objective / owner:** maintain actual account/exposure facts and atomic resource claims. Account,
  Inventory and Reservation states retain distinct sole owners.
- **Dependencies / entry / authorization:** Phases 1–3, 8–9; current account semantics; unresolved
  ARCH-027 blocks serialized Reservation implementation that would require invented fields;
  Phase-10 authorization.
- **Contracts / inputs:** Inventory/Capital, Execution reservation, Data account schemas. ARCH
  `006/009/012/027..029`; `A-02/11/18/19`, `FUNC-002/012/015/017/019/020/027`,
  `TEMP-011/013/016`; QF `064..069/073..074`; SI `004/005/008..011/020..022`.
- **Work / failures / performance:** fill dedupe, proven balance/inventory updates, reservation
  create/hold/release, shared-capacity atomicity, UNKNOWN retention, restart/mismatch paths. Planned
  fills never mutate actual state; no Bridge optimizer.
- **Outputs / DoD:** account/inventory replay report proving exact-once fills and no overspend/double
  claim/premature release. Unresolved exchange truth blocks affected new risk. Phase 11 separately
  authorized.

### Phase 11 — Risk Core

- **Objective / owner:** define deterministic constitutional safe actions. Risk Engine is the sole
  Risk state/decision owner.
- **Dependencies / entry / authorization:** Phases 1, 4–10 and Risk contracts; required calibrated
  limits/evidence; ARCH-026 exact mapping before frozen transport use; Phase-11 authorization.
- **Contracts / inputs:** Risk master/deep specs; immutable snapshots, forecasts, inventory,
  capability, infra and config. ARCH `006/009/024..026`; `A-05/07/12/16/17/23`,
  `FUNC-003/013/030`, `TEMP-012/016`; consumes, but does not own, QF
  `002..006/027/038..042/056..069/073..080/109..110`; SI
  `001..005/008/014/015/022/028/029`; OPEN thresholds/TTL.
- **Work / failures / performance:** ordered hard gates, kills, action classes/bounds/reasons/TTL,
  revalidation, conservative fallback and risk-reducing exception. No profit bypass or invented
  limit; mixed/stale/OOD/unsafe inputs fail closed for new risk.
- **Outputs / DoD:** Risk validation report with deterministic unit/property/fault/Replay evidence.
  Any invariant or action-compatibility ambiguity blocks its consumer. Phase 12 needs authorization.

### Phase 12 — Execution State Machine

- **Objective / owner:** deterministically govern intent/order/fill/partial/UNKNOWN lifecycles across
  the five canonical machines. Execution owners commit their own state only.
- **Dependencies / entry / authorization:** Phases 1, 7–11 and Execution contracts; timer/dust
  policies evidenced; ARCH-026/027 resolved where consumed; Phase-12 authorization.
- **Contracts / inputs:** Execution master/deep specs, current Risk/claim/plan and ordered events.
  ARCH `003/006/009/012/026..028`; `A-05/11/17`, `FUNC-003/014..018/026`, `CT-006..009`,
  `TEMP-013..016/026`; QF `079/080` interfaces; SI `004/006..011/014/015/018/025..028`.
- **Work / failures / performance:** CLOID lifecycle, actual-output propagation, partials, timeout,
  cancel races, UNKNOWN, dust/intermediate exposure, reservations, restart/permutation tests. No
  network/signing ownership, blind retry or planned-fill continuation.
- **Outputs / DoD:** five-machine trace suite covering zero/full/partial/failure/cancel/UNKNOWN/
  restart. Corrupt state or unbounded Recovery fails. Phase 13 separately authorized.

### Phase 13 — Hyperliquid Execution Transport

- **Objective / owner:** translate already-authorized effects to/from the exchange. Transport owns
  connection/request custody, never business permission or canonical economic state.
- **Dependencies / entry / authorization:** Phases 2, 5, 11–12; current order/signing/nonce/query
  facts; separate Phase-13 authorization. No capital permission.
- **Contracts / inputs:** Execution/Data/Infrastructure transport contracts; `OrderIntent`, cancel,
  query to typed ACK/reject/order/fill/account observations. ARCH `004/006/009/012/013/026/027`;
  `A-04/05/17`, `FUNC-014..016/026`, `CT-006..009`, `TEMP-013..015`; pinned QF outputs only;
  SI execution set `004/006..011/014/015/018/025..028`; EXT order/protection/signing/nonce/batching.
- **Work / failures / performance:** protected IOC/permitted forms, signing scope, nonce, CLOID/OID
  lookup, deterministic translation, timeout/ambiguity/idempotence and duplicate prevention. No
  direct state shortcut or retry after possible send.
- **Outputs / DoD:** M2 conformance/replay report; Shadow later supplies M3 evidence. Any ambiguous
  submit that can duplicate or unverified API fact blocks exit. Phase 14 needs authorization.

### Phase 14 — Recovery / Reconciliation

- **Objective / owner:** prove actual state and reduce actual exposure safely. Recovery proposes
  bounded current-state actions; Reconciliation owns proof/readiness state and returns facts to
  named owners.
- **Dependencies / entry / authorization:** Phases 6–13; current query/account semantics; bounded
  attempt/time/loss policies evidenced; Phase-14 authorization.
- **Contracts / inputs:** Execution Recovery/Reconciliation and Risk Recovery specs; exchange
  orders→fills→balances, journal/checkpoint, current routes/Risk. ARCH `006/009/012/015/019/021/
  026..029`; `A-01/11/15/17/24`, `FUNC-015/017..019/032`, `CT-006/009`,
  `TEMP-013/016/018/024/025`; QF `068/073/074/079/080/105..110`; SI
  `006..015/021/025..028`.
- **Work / failures / performance:** startup/runtime proof order, unique fills, residual exposure,
  current best exit, validated split only, crash/missing/unexpected/mismatch/replan/exhaustion tests.
  No route loyalty, optimistic READY or Risk bypass.
- **Outputs / DoD:** M2 Recovery/Reconciliation report; unresolved exposure/mismatch stays halted.
  Shadow must later prove M3 live-input behavior. Phase 15 separately authorized.

### Phase 15 — Quant Microstructure

- **Objective / owner:** produce point-in-time immutable features without decision authority.
  Feature owner publishes versioned supported snapshots.
- **Dependencies / entry / authorization:** Phases 3–8; observation may overlap later work only via
  frozen contracts; windows/weights/support remain calibrated; Phase-15 authorization.
- **Contracts / inputs:** Microstructure/Participants/Data/Formula; valid book/trade/time state.
  ARCH `002/009/010/025`; `A-08/12/14/20`, `FUNC-003/010/024/030/031`; QF `028..043`; SI
  `015..017/023/028/029`.
- **Work / failures / performance:** imbalance, OFI/MLOFI, microprice, returns, volatility, jumps,
  participation, impact/resilience interfaces; incremental/offline golden parity, drift/load and
  point-in-time tests. Invalid/stale/non-finite is not zero/confident.
- **Outputs / DoD:** feature parity report within governed tolerance and explicit support/provenance.
  Feature authority for decisions requires later promotion. Phase 16 needs authorization.

### Phase 16 — Market Atlas

- **Objective / owner:** create a versioned structural/empirical support map; component owners keep
  source truth and Atlas owns derived fields only.
- **Dependencies / entry / authorization:** Phases 3, 6–9, 15; sufficient point-in-time evidence;
  Phase-16 authorization.
- **Contracts / inputs:** Graph, Inventory/Capital, Participants/Microstructure, Validation. ARCH
  `002/009/024/025`; `A-07/08/11/14/20`, `FUNC-003/010/024/030`; consumes, but does not own, QF
  `002..006/019/022/026/027/036..039/043/048/068..070/072/076/082/083`; principal SI
  `002/010/015..017/019/022/023/027..029`; OPEN-016 windows/HWC/thresholds.
- **Work / failures / performance:** structural/liquidity/opportunity/support/exit/reachability fields,
  simple baselines first, point-in-time rebuild, missing→UNKNOWN/LOW, no lookahead. Do not require
  every learned future field or permanent hand ranking.
- **Outputs / DoD:** Atlas evidence report with version/provenance/support slices. Unsupported fields
  cannot raise capability. Phase 17 separately authorized.

### Phase 17 — Sizing

- **Objective / owner:** propose total q within exact economics, capacity and support; proposal has
  no permission. Sizing owner emits evidence, while Inventory/Risk/Reservation retain state.
- **Dependencies / entry / authorization:** Phases 7–11, 14–16; Phase-17 authorization. Phase 18 is
  required before q-dependent distribution gates can become authoritative.
- **Contracts / inputs:** Inventory/Capital sizing deep spec and Formula/Risk constraints. ARCH
  `006/009/023..025`; `A-16/18/19/23`, `FUNC-011/012/030/031`, `TEMP-011/014`; QF
  `056..063/073..077`; SI `018/022`; OPEN grid/bands/tails/support.
- **Work / failures / performance:** grid/refinement/quantization, exhaustive-small-case oracle,
  discontinuities, shared capacity, deterministic constraints and typed unresolved distribution
  gates. No invented probability/tail, missing-as-pass, capital-based q or capacity by slicing.
- **Outputs / DoD:** provisional sizing-mechanics report; unsupported q returns zero/reject.
  Authoritative all-gates curve waits for Phase-18 feedback. Phase 18 needs authorization.

### Phase 18 — Simulator F0 / F1

- **Objective / owner:** return reproducible q-dependent F0/F1 outcome distributions to the same
  Sizer. Simulator owns branch/result state, never actual truth.
- **Dependencies / entry / authorization:** Phases 4–17; valid Replay data and calibrated mechanics;
  Phase-18 authorization.
- **Contracts / inputs:** Simulator master/deep specs, Replay/Formula/Sizing. ARCH `002/009/024/025`;
  `A-08/11/12/14/16/18/19/23`, `FUNC-006/010..013/030/031`; QF
  `009..016/026..027/040..043/056..063/076/079..080/084..085/095..104`; SI
  `010/015..018/022/023/028/029`.
- **Work / failures / performance:** F0 history, F1 arrival/latency/mechanical impact/partials,
  determinism, distributions/tails/coverage, failure/recovery and OOD reporting; then mandatory
  Phase-17 re-evaluation. No deterministic single-PnL or unsupported fidelity claim.
- **Outputs / DoD:** F0/F1 report plus authoritative sizing re-evaluation for supported slices.
  Bias/unsupported mechanics cannot authorize capital. Phase 19 separately authorized.

### Phase 19 — Shadow

- **Objective / owner:** exercise the complete same-Core chain on live inputs with zero strategy
  order/balance effect. Each named owner remains sovereign; Shadow transport is no-effect.
- **Dependencies / entry / authorization:** Phases 2–18 at required exits/maturity plus deployment,
  operations, security, rollback and exact external freshness; explicit Phase-19 authorization.
- **Contracts / inputs:** Master, run-mode/capability, Validation, Deployment/Ops and all configured
  domain contracts. ARCH `002/003/009/015/019/024..026`; `A-08/10/14/15/17/23/24`,
  `FUNC-023/024/026/032`, `CT-001..015`, `TEMP-017/022..026`; the `ShadowRun` manifest must
  enumerate every consumed QF ID and its exact FormulaVersion; mandatory SI scope is
  `SI-001..029`, with any non-applicable invariant explicitly justified rather than silently
  omitted; no capital permission.
- **Work / failures / performance:** sustained live input, full decision/would-submit trace,
  reconciliation/readiness, alerts, safe shutdown/rollback and zero-effect spy. Measure
  end-to-end/tail/state age/Recorder interference. No production transport reachability.
- **Outputs / DoD:** `ShadowRun` and M3 report. Any leak, account mutation, instability, stale state,
  incomplete evidence or security/owner failure blocks exit. Phase 20 requires separate capital-
  probe authorization.

### Phase 20 — Micro-live TT

- **Objective / owner:** use minimal bounded TT effects as a measurement instrument. Existing Risk,
  Reservation, Execution, Recovery, Reconciliation and Accounting owners remain unchanged.
- **Dependencies / entry / authorization:** Recorder, Phases 10–14 and 17–19, current exchange facts,
  operations/rollback, validated probe q and explicit human capital-probe authorization.
- **Contracts / inputs:** exact TT opportunity, current Risk/capability, claims and protected
  transport. ARCH `006/009/013/019/024..029`; execution/recovery/accounting scenarios including
  `A-01/02/04/05/07/10/11/15..20/22..24`, `FUNC-003/012..023/026..030/032`,
  `CT-001..015`, `TEMP-011..026`; QF `016..027/056..063/073..080/095..110` plus any exact
  upstream QF IDs retained by the TT `CapabilityManifest`; SI `001..029`, with explicit
  `NOT_APPLICABLE` justification for any invariant outside the exact TT scope.
- **Work / failures / performance:** bounded frequency/notional/q, intent→send→ACK→unique fills→
  fees/slippage→remaining→Recovery→PnL joins, predicted-vs-actual and pre-probe fault drills. No
  automatic Live/scaling and no illustrative monetary value as a rule.
- **Outputs / DoD:** `MicroLiveRun` and scoped M4 TT report. Any safety/UNKNOWN/recovery/
  reconciliation/evidence/security/accounting issue stops. Phase 21 separately authorized; the TT
  capability remains only its approved scope.

### Phase 21 — Survival / Participant Models

- **Objective / owner:** produce supported, calibrated forecasts from labeled point-in-time episodes;
  model artifacts/forecasts own no action or permission.
- **Dependencies / entry / authorization:** Phases 3, 8–9, 15–16 and available Shadow/Micro-live
  data; separate Phase-21 authorization. Initial TT path need not consume these models.
- **Contracts / inputs:** Participants/Microstructure/Validation, feature/artifact/support contracts.
  ARCH `002/009/010/025`; `A-08/12/14/20`, `FUNC-003/010/024/030/031`; QF
  `044..055/081..083/095..104`; SI `015..017/023/028/029`; OPEN-008/010 horizons/models.
- **Work / failures / performance:** naive baseline, simplest empirical Champion, governed
  challengers, temporal OOS/right-censoring, calibration, EconomicLift, ablation, OOD/drift/fallback
  and runtime. No fictional identity or mandatory complex agent.
- **Outputs / DoD:** ModelReport showing supported OOS calibration/lift. No lift or support retains
  baseline/reject. A consuming capability needs separate promotion; Phase 22 separately authorized.

### Phase 22 — Advanced Simulator

- **Objective / owner:** add only calibrated F2 queue and F3 response mechanisms; keep F4 isolated
  Research.
- **Dependencies / entry / authorization:** Phases 18 and 21 plus Micro-live calibration where
  required; Phase-22 authorization. Research approval is separate from production capability.
- **Contracts / inputs:** Simulator, Participants and Validation fidelity/support contracts. ARCH
  `002/009/025`; `A-08/11/12/14/20`, `FUNC-010/024/030`; QF `040..063/079..085/095..104`;
  SI simulator/support/OOD/no-lookahead set; current queue/L4 facts external.
- **Work / failures / performance:** pessimistic/optimistic/probabilistic queue bounds, calibrated
  local/sparse response, coverage/live contradiction, rejoin and OOD tests. F4 cannot become
  production truth; higher complexity cannot increase confidence without evidence.
- **Outputs / DoD:** fidelity validation report with F2/F3 maturity per supported slice and F4
  `RESEARCH`. Phase 23 needs separate maker-mode authorization and HPD-01 disposition.

### Phase 23 — MT / MTT

- **Objective / owner:** validate MT and MTT independently after actual maker fill, then propagate
  actual output into taker continuation or bounded Recovery.
- **Dependencies / entry / authorization:** Phases 12–14, 17, 19–22; current ALO/queue/order facts,
  maker fill/adverse evidence, HPD-01 and explicit per-mode capital-probe authorization.
- **Contracts / inputs:** Execution maker-mode, Participants/Simulator/Sizing/Risk. ARCH
  `002/006/009/013/024..027`; `A-05/07/08/11/12/14/16/17/20/23`,
  `FUNC-003/010/013..018/024/026/030/031`, `CT-006..009`, `TEMP-012..016/026`; QF
  `025/044..063/073..080/095..104`; SI `001..018/022/023/025..029`. TM/MM remain Future and
  outside this roadmap.
- **Work / failures / performance:** MT and MTT separate, maker fill/time/adverse calibration,
  cancel/expiry/no-fill/partial, actual-output continuation and Recovery. ALO availability alone is
  insufficient; no mode inheritance.
- **Outputs / DoD:** separate scoped M4 reports. Unsupported fill/adverse/queue or unsafe recovery
  blocks only affected mode. Phase 24 needs separate authorization.

### Phase 24 — Opportunity Portfolio

- **Objective / owner:** allocate shared resources among individually valid opportunities.
  Allocator proposes; Reservations own claims and Risk owns permission.
- **Dependencies / entry / authorization:** Phases 10–11, 16–18 and validated single-opportunity
  behavior; Phase-24 authorization.
- **Contracts / inputs:** Inventory/Capital portfolio allocation, shared dependency map. ARCH
  `006/009/012/024/027`; `A-18/19`, `FUNC-012/024/030`, `TEMP-011`; QF `073..078`; SI
  `005/022`; calibrated solver/limits.
- **Work / failures / performance:** constrained allocation, brute-force small-case oracle, simple
  greedy Champion, determinism/load/EconomicLift and shared balance/depth/inventory/Risk races. No
  complex optimizer without lift; no direct claim mutation.
- **Outputs / DoD:** Portfolio ModelReport. Double allocation, constraint violation or no robust
  lift rejects complexity. Any M4 use needs separate promotion; Phase 25 separately authorized.

### Phase 25 — Bridge / Capital Relocation

- **Objective / owner:** compare STAY with permitted capital destinations using supported future
  utilization/exit/relocation evidence. Capital functions propose; Inventory/Risk/Execution retain
  their authority.
- **Dependencies / entry / authorization:** Phases 6–8, 10–11, 14, 16–17 and 24; reliable history,
  viable terminals and separate Phase-25 research/probe/promotion authorization.
- **Contracts / inputs:** Inventory/Capital Bridge, Atlas, terminal, sizing, Risk and Accounting.
  ARCH `009/012/024/025/028/029`; `A-07/11/18/22`, `FUNC-003/017/019/020/027/030`; QF
  `068..078/105..108`; SI `005/010/011/020..022`; calibrated hysteresis/cooldown/support.
- **Work / failures / performance:** BridgeCost, exit cost, destination/STAY EV, relocation risk,
  break-even, hysteresis/cooldown and point-in-time realized evaluation. No transient-edge move,
  OWA without comparator or unsafe terminal.
- **Outputs / DoD:** Bridge validation report; STAY superiority, flip-flop, unsupported future EV or
  unsafe exit rejects. Phase 26 separately authorized.

### Phase 26 — Scaling

- **Objective / owner:** promote, hold, shrink, demote or revert exact scopes based on current
  capability/economic/operational evidence. Human approval and named owners retain authority.
- **Dependencies / entry / authorization:** target capability's complete producer chain, current
  `CapabilityManifest`, `Q_validated`, Risk/operations/security/economic evidence and explicit
  per-scope promotion authorization.
- **Contracts / inputs:** Validation, Operations, Risk, Capability and Roadmaps. ARCH
  `002/005/009/019/020/023..027`; the exact target-scope test manifest is a reviewed subset of
  `A-01..24`, `RAW-ORDER-01..07`, `REPLAY-ISO-01..04`,
  `FUNC-001..032`, `CT-001..015` and `TEMP-001..029`; the `CapabilityManifest` records the exact
  selected IDs and an explicit reason for every `NOT_APPLICABLE` family. QF
  `056..063/073..078/084..110` plus every producer QF used by the target scope; SI `001..029`,
  resolved and retained in the exact target manifest.
- **Work / failures / performance:** horizontal/vertical/market/strategy/maker/relocation/infra
  expansion governance, next-scope Replay/Shadow/Micro-live, shared constraints, distributions/
  tails, drift/incidents and rollback. No compounding, balance-based q or prestige upgrade.
- **Outputs / DoD:** scoped reversible M5 ValidationReport. Lost support, OOD, capacity, incident,
  security or infra failure immediately shrinks/demotes/reverts. Continuous operation remains
  governed; there is no automatic terminal “finished bot” or Phase 27.

## 4. Cross-phase open decisions and external gates

| Boundary | Smallest affected scope | Safe disposition until closure |
|---|---|---|
| ARCH-011 route fanout policy | Phase 6/9 and consumers requiring a production selection policy | winner `NONE`; benchmark both under common cohort/order/capacity semantics |
| ARCH-016 pre-sequence arbitration | Phase 2/3 exact multi-source ordering implementation | preserve one immutable post-assignment order; do not invent source priority |
| ARCH-019 P0 durability boundary | Phase 3 physical completeness and downstream recovery claims | explicit gap/health; stop affected new risk; reconcile |
| ARCH-020 capacities/deadlines/workers/batching | async consumers in all relevant phases | bounded semantics; calibrate before use |
| ARCH-023 generalized q-search/proof | Phase 17 and dependent scale | every selected q passes independently; finite grid is not global proof |
| ARCH-026 Risk `allowed/action` mapping | Phase 11–14 transport validation and effects | contradictory/unresolved pair cannot authorize |
| ARCH-027 Reservation schema | Phase 10–14 serialization/persistence/wire behavior | preserve owner/lifecycle semantics; do not invent fields |
| EXT-001..023 | exact consuming adapter/rule/transport/infra scope | revalidate current primary source or disable/exclude smallest scope |
| CALIBRATED/LEARNED items | exact model/threshold/runtime consumer | retain conservative baseline/reject; evidence never self-promotes |

## 5. Documentary handoff

The complete phase/ARCH/scenario crosswalk is in
[PHASE_CONTRACT_TEST_MATRIX.md](PHASE_CONTRACT_TEST_MATRIX.md). Future work must follow
[CODEX_WORKFLOW.md](CODEX_WORKFLOW.md), record actual test status and stop after the authorized
gate. This plan itself authorizes nothing.
