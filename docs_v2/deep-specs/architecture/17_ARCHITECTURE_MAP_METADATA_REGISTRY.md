# Architecture Map Metadata Registry

`DOCUMENTATION STATUS: AWAITING HUMAN REVIEW`

This registry normalizes the mandatory Prompt 4 metadata for the legacy maintained maps
`ARCH-MAP-001..050`. It is a navigation/metadata companion to the
[Architecture Visual Atlas](15_ARCHITECTURE_VISUAL_ATLAS.md), not a new semantic authority.
`ARCH-MAP-051..060` carry the same complete fields locally in the atlas. If a row and an owning
contract disagree, the owning contract wins and the registry must be corrected.

No field is inferred as implementation evidence. `UNSPECIFIED` means that the source does not
define an additional map-local value.

## 1. Identity, hierarchy, status and open questions

| Map ID / Title | Domain | Depth | Parent Map ID | Status | Open questions |
|---|---|---|---|---|---|
| [`ARCH-MAP-001` — Global system](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-001) | Whole system | L0 | `UNSPECIFIED` — root | `LOGICAL_SPEC` | Child-map `OPEN` boundaries remain |
| [`ARCH-MAP-002` — Functional domains/state ownership](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-002) | Cross-domain ownership | L1 | `001` | `LOGICAL_SPEC` | Implementation single-writer proof absent |
| [`ARCH-MAP-003` — C0–C5 temporal boundaries](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-003) | Async/concurrency | L1 | `001` | `LOGICAL_SPEC` | Capacities/deadlines and fanout selection remain open |
| [`ARCH-MAP-004` — Failure propagation](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-004) | Cross-domain failure | L1 | `001` | `LOGICAL_SPEC` | Runtime/fault evidence absent |
| [`ARCH-MAP-005` — Scientific maturity/authorization](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-005) | Validation/governance | L1 | `001` | `LOGICAL_SPEC` | Future approvals/capital remain `UNSPECIFIED` |
| [`ARCH-MAP-006` — Book reconnect](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-006) | Data/Book/readiness | L3 walkthrough | `004`, `015`, `050` | `LOGICAL_SPEC` | External reconnect semantics need dated revalidation |
| [`ARCH-MAP-007` — Graph generation change](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-007) | Metadata/Graph/Routes | L3 walkthrough | `016`, `043` | `LOGICAL_SPEC` | Atomic publication implementation unverified |
| [`ARCH-MAP-008` — Recorder P0 failure](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-008) | Recorder/Risk/Reconciliation | L3 walkthrough | `004`, `023`, `054` | `LOGICAL_SPEC` | `ARCH-019` physical durability boundary open |
| [`ARCH-MAP-009` — Partial TT execution](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-009) | Execution/Inventory/claims | L3 walkthrough | `021`, `045`, `053` | `LOGICAL_SPEC` | Runtime partial-fill evidence absent |
| [`ARCH-MAP-010` — Scientific candidate](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-010) | Research/Validation/Capability | L3 walkthrough | `005`, `056`, `059` | `RESEARCH` / `LOGICAL_SPEC` | Promotion scope remains human-owned |
| [`ARCH-MAP-011` — Risk/Execution pipeline](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-011) | Sizing/Risk/Reservation/Execution | L2 walkthrough | `020`, `055` | `LOGICAL_SPEC` | `ARCH-026/027` open |
| [`ARCH-MAP-012` — Shared L2 capacity](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-012) | Book/Sizing/Allocation/claims | L3 walkthrough | `019`, `020`, `033` | `LOGICAL_SPEC` | Capacity/property evidence absent |
| [`ARCH-MAP-013` — Simulator refused by Risk](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-013) | Simulator/Risk/Capability | L3 walkthrough | `018`, `020`, `055` | `LOGICAL_SPEC` | Model calibration/support evidence absent |
| [`ARCH-MAP-014` — RAW identity/order](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-014) | Data/Recorder/Replay | L3 walkthrough | `015`, `023`, `039` | `LOGICAL_SPEC` | `ARCH-016/019` remain open |
| [`ARCH-MAP-015` — Feed/Normalizer/Book](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-015) | Ingress/Book | L2 function | `002` | `LOGICAL_SPEC` | External/source arbitration details remain open |
| [`ARCH-MAP-016` — Metadata/Graph/Routes](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-016) | Rules/Graph/Routes | L2 function | `002` | `LOGICAL_SPEC` | Fanout selection and publication evidence open |
| [`ARCH-MAP-017` — NetConvert/Formula/Opportunity](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-017) | Formula/economics | L2 function | `002` | `LOGICAL_SPEC` | Implementation parity unverified |
| [`ARCH-MAP-018` — Features/Participants/Simulator](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-018) | Quant/models/simulation | L2 function | `002` | `LOGICAL_SPEC` with optional `RESEARCH` | Calibration/support scope open |
| [`ARCH-MAP-019` — Inventory/Capital/Sizing](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-019) | Inventory/capital | L2 function | `002` | `LOGICAL_SPEC` | q-search/calibration and Later-V1 scope open |
| [`ARCH-MAP-020` — Risk/Reservation/Execution](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-020) | Permission/claims/effects | L2 function | `002` | `LOGICAL_SPEC` | `ARCH-026/027` open |
| [`ARCH-MAP-021` — Fill/Recovery/Reconciliation](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-021) | Execution truth restoration | L2 function | `002` | `LOGICAL_SPEC` | External query/runtime proof absent |
| [`ARCH-MAP-022` — Accounting/economic truth](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-022) | Accounting | L2 function | `002` | `LOGICAL_SPEC` | Serialized Accounting identity/version open |
| [`ARCH-MAP-023` — Recorder/Replay/DecisionTrace](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-023) | Evidence/Replay | L2 function | `002` | `LOGICAL_SPEC` | `ARCH-019` and calibrated queues open |
| [`ARCH-MAP-024` — Capability/Validation/Deployment](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-024) | Governance/runtime readiness | L2 function | `002`, `005` | `LOGICAL_SPEC` | Approvals, implementation and capital absent |
| [`ARCH-MAP-025` — Ordered commit](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-025) | Ordered Core | L3 operation | `015` | `LOGICAL_SPEC` | Pre-assignment arbitration/implementation open |
| [`ARCH-MAP-026` — Recorder persistence/durability](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-026) | Recorder | L3 operation | `023` | `LOGICAL_SPEC` | Physical durability ACK/capacities open |
| [`ARCH-MAP-027` — Replay determinism](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-027) | Replay | L3 operation | `023` | `LOGICAL_SPEC` | Runtime equivalence evidence absent |
| [`ARCH-MAP-028` — Book reducer/readiness](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-028) | Book | L3 operation | `015` | `LOGICAL_SPEC` | Adapter conformance/runtime tests absent |
| [`ARCH-MAP-029` — Graph atomic publication](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-029) | Graph/Routes/index | L3 operation | `016` | `LOGICAL_SPEC` | Implementation atomicity unverified |
| [`ARCH-MAP-030` — NetConvert exact economics](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-030) | Formula | L3 algorithm | `017` | `LOGICAL_SPEC` | Implementation parity unverified |
| [`ARCH-MAP-031` — Sizer validated-set search](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-031) | Sizing/capital | L3 algorithm | `019` | `LOGICAL_SPEC` | Search/calibration/proof boundary open |
| [`ARCH-MAP-032` — Risk decision](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-032) | Risk | L3 operation | `020` | `LOGICAL_SPEC` | `ARCH-026` mapping open |
| [`ARCH-MAP-033` — Reservation lifecycle](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-033) | Reservations | L3 operation | `020` | `LOGICAL_SPEC` | `ARCH-027` field schema open |
| [`ARCH-MAP-034` — Execution transition](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-034) | Execution | L3 operation | `020` | `LOGICAL_SPEC` | Runtime five-machine evidence absent |
| [`ARCH-MAP-035` — Transport effect/response](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-035) | Execution Transport | L3 operation | `020` | `LOGICAL_SPEC` | External semantics require dated validation |
| [`ARCH-MAP-036` — Recovery planning](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-036) | Recovery | L3 operation | `021` | `LOGICAL_SPEC` | Attempt/time policy and runtime proof open |
| [`ARCH-MAP-037` — Reconciliation proof](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-037) | Reconciliation | L3 operation | `021` | `LOGICAL_SPEC` | Query budgets/API proof open |
| [`ARCH-MAP-038` — End-to-end temporal](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-038) | Cross-domain temporal | L2 temporal root | `003`, `015..024` | `LOGICAL_SPEC` | Runtime ordering evidence absent |
| [`ARCH-MAP-039` — Multi-source RAW ordering](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-039) | Ingress/order | L3 temporal | `015`, `038` | `LOGICAL_SPEC` | `ARCH-016` arbitration open |
| [`ARCH-MAP-040` — Worker stale rejection](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-040) | C2/C0 lifecycle | L3 temporal | `016`, `018`, `019`, `038` | `LOGICAL_SPEC` | Deadlines/capacities calibrated later |
| [`ARCH-MAP-041` — BATCH_SELECT](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-041) | Route fanout | L3 temporal candidate | `017..020`, `038` | `LOGICAL_SPEC`; `CALIBRATION_REQUIRED` | Policy winner `NONE` |
| [`ARCH-MAP-042` — EARLY_COMMIT](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-042) | Route fanout | L3 temporal candidate | `017..020`, `038` | `LOGICAL_SPEC`; `CALIBRATION_REQUIRED` | Policy winner `NONE` |
| [`ARCH-MAP-043` — Graph publication](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-043) | Graph/Routes | L3 temporal | `016`, `038` | `LOGICAL_SPEC` | Atomic implementation unverified |
| [`ARCH-MAP-044` — Risk to pre-send](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-044) | Risk/Sizing/claims/Execution | L3 temporal | `018..020`, `038` | `LOGICAL_SPEC` | `ARCH-026/027`, TTL calibration open |
| [`ARCH-MAP-045` — TT partial-fill continuation](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-045) | Fill/Inventory/Risk/Execution | L3 temporal | `021`, `038` | `LOGICAL_SPEC` | Runtime/property evidence absent |
| [`ARCH-MAP-046` — UNKNOWN/cancel race](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-046) | Execution uncertainty | L3 temporal | `020`, `021`, `038` | `LOGICAL_SPEC` | External/runtime evidence absent |
| [`ARCH-MAP-047` — Recorder crash recovery](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-047) | Recorder/restart | L3 temporal | `023`, `038` | `LOGICAL_SPEC` | `ARCH-019` durability proof open |
| [`ARCH-MAP-048` — Queue saturation](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-048) | Async/backpressure | L3 temporal | `015`, `020`, `023`, `038` | `LOGICAL_SPEC` | Capacity/deadline calibration open |
| [`ARCH-MAP-049` — Isolated Replay](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-049) | Replay determinism | L3 temporal | `023`, `038` | `LOGICAL_SPEC` | Runtime trace comparison absent |
| [`ARCH-MAP-050` — Lifecycle startup/shutdown](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-050) | Lifecycle/readiness | L3 temporal | `024`, `038` | `LOGICAL_SPEC` | Drain/restart budgets open |

## 2. Owners, inputs, outputs, states, dependencies, versions and C-classes

| Map ID | Canonical owner | Inputs | Outputs | States read/modified | Dependencies | Relevant versions | Class C0–C5 |
|---|---|---|---|---|---|---|---|
| `001` | Named domain owners | External observations, config/artifacts, health | Live/Replay states, proposals, effects, evidence | All families by sole owner | Full architecture | Complete run/state tuple | C0–C5 |
| `002` | Named state writers | Ordered events/snapshots | One version per owner | Book/Account/Inventory/claims/Risk/Execution/Accounting/Recorder | Ordered boundary/ownership | Domain state versions | C0 commits; C4 Recorder |
| `003` | C0 domain owners | Events, snapshots, jobs, effects, artifacts | Commits/proposals/results/evidence | Canonical state only in C0 | Queues/deadlines/promotion | Job/input/policy/capability | C0–C5 |
| `004` | Affected state owner | Gap/stale/timeout/durability failure | Non-ready/UNKNOWN/recovery evidence | Book/Risk/Execution/claims/health | Query/recovery paths | State/effect/evidence versions | C0/C3/C4 |
| `005` | Validation/Capability/Risk respective owners | Hypothesis/evidence/approval/runtime operands | Candidate/manifest/ineligibility | Evidence/capability/Risk only by owner | Validation and authority intersection | Evidence/manifest/release/readiness | C5→governance→C0 |
| `006` | Feed/Book/readiness owners | Reconnect/snapshot/gap | Non-ready or restored Book | Connection/Book/readiness | Data continuity/reconciliation | Source/Book/metadata/time | C3→C0/C1 |
| `007` | Metadata/Graph/Route owner | Material rule change | Coherent generation or withheld candidate | Metadata/Graph/Route/index | Off-side build/currentness | Metadata/Graph/Route/index | C2→C0 |
| `008` | Domain reducer, Recorder, Risk, Reconciliation | P0 evidence/storage threat | Canonical fact plus degraded health/reconcile | Domain fact/Recorder/Risk/readiness | Bounded handoff/storage | Sequence/chunk/health/account | C0→C4; C3 queries |
| `009` | Fill, Inventory, Reservation, Execution owners | Unique partial fill | Actual exposure/claims/next action | Separate owner states | T3/T4/current sizing | Fill/account/claim/plan/Risk | C0/C1/C3 |
| `010` | Research/Validation/Capability | Candidate evidence | reject/inconclusive/admitted artifact | Research/evidence/capability | Falsifier/holdout/review | Dataset/model/config/evidence | C5/C4/governance |
| `011` | Risk/Reservation/Execution owners | Opportunity, supported q, current snapshots | rejection/claim/plan/intent | Risk/claims/Execution by owner | Sizing/readiness/transport | Full decision/claim/plan tuple | C1→C0→C3 |
| `012` | Book, Allocator, Reservation owners | Shared L2/candidate dependencies | compatible claims or reject | Book read; allocation proposal; claims commit | Depth/resource identity | Book/route/capacity/claim | C1/C2→C0 |
| `013` | Simulator then Risk owner | Forecast/support/hard gates | evidence or Risk reject | Forecast/Risk only by owner | Capability/OOD/constitution | Model/support/q/Risk | C2→C0 |
| `014` | Data orderer/domain owners/Recorder/Replay | RAW capture + normalization outcome | ordered valid/rejected evidence | Cursor/domain/Recorder/Replay separate | Ordering/durability/determinism | RAW/schema/source/run | C0/C4/isolated C0 |
| `015` | Data/Book | Payload/cursor/schema/metadata | typed event/reject/BookSnapshot | Connection and Book | Normalizer/order/readiness | RAW/schema/Book/metadata | C0/C1 |
| `016` | Metadata/Graph/Route | Metadata/rules/Book generation | coherent graph/route/index generation | Rule/Graph/Route/index | Atomic generation/currentness | Metadata/Graph/Route/index | C2→C0 |
| `017` | Formula pure; Opportunity evidence owner | q/books/routes/rules | economics/opportunity/reject | No canonical economic mutation | QF/fees/precision/depth | Book/route/rules/Formula/q | C1, optional C2 |
| `018` | Feature/forecast/simulator owners | Books/trades/features/artifacts/q/seed | features/forecasts/synthetic branches | Feature/model/branch only | Support/OOD/capability | Feature/model/fidelity/seed | C1/C2/C5 |
| `019` | Inventory owner; capital functions propose | Fills/balances/claims/economics/exits | exposure/viability/q/allocation proposal | Inventory only canonical mutation | Reachability/terminal/Risk domain | Account/inventory/book/model/q | C0 plus C1/C2 |
| `020` | Risk/Reservation/Execution | q proposal/current snapshots | decision/claim/plan/intent | Separate Risk/claim/Execution states | Capability/readiness/T2/RunMode | Risk/account/book/claim/plan | C0/C1/C3 |
| `021` | Fill/Inventory/Reservation/Execution/Recovery/Reconciliation | fill or ambiguous observation | actual state/continuation/recovery/proof | Separate named states | Dedup/current Risk/external truth | Fill/account/claim/plan/reconcile | C0/C2/C3 |
| `022` | Accounting | Unique fill/fee/value/capital flow | disjoint accounting record | Accounting only; Inventory read | Classification/valuation | Entry/action/ledger/valuation | C0 handoff→C4/read model |
| `023` | Recorder and isolated Replay owners | P0–P3 evidence/run inputs | chunks/health/DecisionTrace/report | Recorder or Replay-only state | Priority/durability/manifest/clock | Sequence/chunk/run/config/seed | C4 plus isolated C0 |
| `024` | Validation/Capability/Ops/Deployment respective owners | Evidence/scope/build/license/health | manifest/health/readiness/ineligibility | Governance/lifecycle states | Maturity/authority intersection | Evidence/build/config/license/readiness | Governance/C4/C0 reads |
| `025` | Ordered cursor plus named reducer | Event/result identity and versions | commit/reject/effect request | Cursor plus owner state | Invariants/currentness | Sequence/generation/dependencies | C0 |
| `026` | Recorder | Prioritized evidence | custody/write/chunk/manifest/health result | RecorderState only | Bounded queues/storage/checksums | Sequence/priority/chunk/schema | C1→C4 |
| `027` | Isolated Replay owners | Dataset/manifest/config/artifacts/seed | Replay states/trace/hash/report | Replay-only states | ReplayClock/shared semantics | Dataset/build/config/model/formula/seed | isolated C0/C4 |
| `028` | Book | Ordered market event | BookState/Snapshot/readiness | Book only | Source continuity/metadata | Source/Book/metadata/time | C0 |
| `029` | Graph/Route publication owner | Coherent rules/generation candidate | atomic generation or reject | Graph/Route/index | Off-side build/compatibility | Metadata/Graph/Route/index | C2→C0 |
| `030` | Formula semantics; operation pure | q/side/L2/fee/precision | exact deltas/result or reject | None | QF-007–016 | Book/rules/Formula/q | C1, optional parity C2 |
| `031` | Sizer proposal owner | Curves/support/capacities/terminal domain | q curve/proposal or reject | Proposal evidence only | Exact-q gates/currentness | q/state/model/formula/Risk config | C1/C2→C0 disposition |
| `032` | Risk | Immutable RiskSnapshot/action/q | decision/reject/halt | Risk state/decision | Constitution/capability/health | Snapshot/config/model/TTL | C0/C1 |
| `033` | Reservation | Current RiskDecision/capacities | atomic claim/version or reject | ReservationState | Account/book/Risk capacity | Account/book/Risk/claim lifecycle | C0 |
| `034` | Execution | Reserved plan/ordered observations | state transition/intent/effect request | Execution family only | Five machines/current facts | Plan/order/fill/timer | C0 |
| `035` | Transport owns connection only | Authorized mode-correct effect request | external effect + normalized observation | No economic state | RunMode/signing/request identity | Request/intent/mode/external ID | C3→C0 |
| `036` | Recovery | Actual exposure/current market/Risk | bounded recovery proposal/state | Recovery only | Risk/Reservation/Execution | Exposure/attempt/plan/dependencies | C2 proposal→C0/C3 |
| `037` | Reconciliation | Local journal/claims/external orders/fills/balances | consistent/unresolved proof | Reconciliation; facts applied by owners | Query/dedup/readiness | Account/order/fill/balance/journal | C0 orchestration+C3 |
| `038` | Named C0 owners | External event through worker/effect/evidence | ordered end-to-end transitions | Cross-domain by sole owner | Full temporal DAG | Complete input fingerprint | C0–C5 |
| `039` | Ordering cursor/domain reducer | Concurrent source captures/outcomes | one seq + admit/reject | Cursor and named state owner | Capture/normalization/join | Source/schema/order policy | C3→C0→C4 |
| `040` | C0 owner | Versioned job/result/deadline | accept/discard/fallback | Canonical state only on C0 accept | Bounded request/result queues | Job/generation/full fingerprint | C2→C0 |
| `041` | C0 selector; Reservation owner | Deterministic population/results | batch selection/claim or reject | Decision/claim by owners | Closure/deadline/capacity | Policy/population/generation | C2→C0 |
| `042` | C0 closure; Reservation owner | Priority population/results | early closure/claim or fallback | Decision/claim by owners | Admissibility/deadline/capacity | Policy/priority/generation | C2→C0 |
| `043` | Graph publication owner | Complete generation proposal | atomic generation switch or reject | Graph/Route/index | Compatibility/currentness | Metadata/Graph/Route/index | C2→C0 |
| `044` | Risk/Reservation/Execution owners | Candidate/q/current dependencies | T1 claim plan T2 intent or reject | Risk/claim/Execution | Sizing/capability/currentness | Full decision/claim/plan tuple | C1/C2→C0→C3 |
| `045` | Fill/Inventory/Reservation/Execution/Risk | Unique partial fill | actual updates + continuation/recovery | Separate owner states | Actual-fill dedup/T3/T4 | Fill/account/inventory/claim/Risk | C0/C2/C3 |
| `046` | Execution plus fact owners/Reconciliation | Submit/cancel and reordered observations | UNKNOWN/fact commit/proof | Separate named states | Timers/query/dedup | Request/CLOID/OID/FillId/claim | C3→C0 |
| `047` | Domain owner then Recorder/restart owners | Evidence handoff/write/crash | fact + durable/incomplete artifact/recovery | Domain/Recorder/restart separate | Durability/checkpoint/journal | Sequence/chunk/manifest/checkpoint | C0→C4; restart C0/C3 |
| `048` | Queue health + affected owner | Saturation/fill/safety events | shed/invalidate/degrade/continue safely | Queue health/Book/Risk/Recorder | Priority/bounds/fallback | Queue/policy/health/input | C0/C2/C4 |
| `049` | Isolated Replay owners | Pinned run + varied scheduler | same trace or divergence | Replay-only | Deterministic ordering/clock/RNG | Run/dataset/config/seed/scheduler | isolated C0/C2/C4 |
| `050` | Lifecycle/readiness owner | Boot/reconnect/stop/health/evidence | READY/NON_READY/DRAINING/STOP | Lifecycle/readiness | Reconcile/Recorder/ownership fence | Build/config/schema/feed/account/health | C0/C3/C4 |

## 3. Transitions/errors, trace identifiers and exact sources

| Map ID | Transitions / errors | QF / SI / ARCH | Scenario/Test IDs | Exact source |
|---|---|---|---|---|
| `001` | Invalid/stale/unknown → scoped fail-closed; effects re-enter as events | QF-001..110; SI-001..029; ARCH-001..029 | All published architecture/function/temporal registers | [Master](../../00_MASTER_ARCHITECTURE.md) |
| `002` | Event → sole owner commit; ownership violation rejected | SI-010/027/029; ARCH-012/028/029 | A-02/A-04/A-06/A-11/A-22 | [Ownership matrix](../../_analysis/pass13_master_architecture/STATE_OWNERSHIP_MATRIX.md) |
| `003` | Dispatch → current accept or stale/late reject; C5 never commits | SI-016/017/027..029; ARCH-003/010/011/016/018/020/022 | CT-001..015; TEMP-004..009/022/023/027..029 | [Async spec](14_ASYNC_CONCURRENCY_AND_ORDERED_COMMIT.md) |
| `004` | Failure → owner containment → proof-based resume | SI-002/006..014/028; ARCH-001/009/015/019..021/025..029 | FUNC-001/015..019/021/028/032 | [Failure spec](11_FAILURE_CONTAINMENT_AND_DEGRADATION_ARCHITECTURE.md) |
| `005` | Evidence fail/missing approval → no activation | SI-015..017/022..029; ARCH-005/024 | A-10/A-20/A-23/A-24; FUNC-023/024/026 | [Validation](../../16_VALIDATION_MATRIX.md) |
| `006` | Disconnect/gap → NON_READY → resync proof | SI-002/014/025; ARCH-013/015 | A-01/A-07/A-15/A-17; FUNC-004 | [Data](../../11_DATA_CONTRACTS.md) |
| `007` | Change → off-side build → atomic publish or withhold | SI-002/017/027; ARCH-009/022 | A-03/A-07/A-16/A-17; FUNC-005/029/031 | [Graph](../../03_MARKET_GRAPH_AND_ROUTES.md) |
| `008` | P0 threat → health degradation → stop new risk/reconcile | SI-001/014/016/028; ARCH-001/019..021 | A-15/A-24; FUNC-021/028; RAW-ORDER-07 | [Recorder](../../12_RECORDER_AND_REPLAY.md) |
| `009` | Partial fill → actual updates → T3/T4 continuation/recovery | SI-010..012/021; ARCH-009/012/028 | A-11/A-17; FUNC-017/018; TEMP-016 | [Execution](../../10_EXECUTION_STATE_MACHINE.md) |
| `010` | Candidate → falsifier/validation → reject or reviewed admission | SI-015..017/023/028/029; ARCH-002/024/025 | A-08..A-14/A-20/A-23/A-24 | [Validation](../../16_VALIDATION_MATRIX.md) |
| `011` | Preliminary Risk → Sizing → full Risk → claim → T2/effect | SI-004/005/015/018/022/028; ARCH-006/009/024/026/027 | A-05/A-07/A-16..A-18/A-23 | [Risk](../../09_RISK_CONSTITUTION.md), [Execution](../../10_EXECUTION_STATE_MACHINE.md) |
| `012` | Shared depth → joint allocation → atomic all-or-none claim | SI-004/005/018/022; ARCH-012/014/023/027 | A-18/A-19; FUNC-008/012 | [Inventory/Capital](../../08_INVENTORY_AND_CAPITAL.md) |
| `013` | Forecast → support/hard gates → Risk reject or scoped continuation | SI-015/023/028/029; ARCH-002/025/026 | A-08/A-11/A-12/A-14/A-20; FUNC-010/013/030 | [Simulator](../../07_COUNTERFACTUAL_SIMULATOR.md), [Risk](../../09_RISK_CONSTITUTION.md) |
| `014` | Capture → one seq → valid/reject evidence → Replay | SI-016/017/027; ARCH-016..021 | RAW-ORDER-01..07; REPLAY-ISO-01..04 | [Data](../../11_DATA_CONTRACTS.md), [Recorder](../../12_RECORDER_AND_REPLAY.md) |
| `015` | Validate/admit → Book reduce or reject/non-ready | SI-002/025; ARCH-013/015..018 | FUNC-001/004/008/025/028 | [Data](../../11_DATA_CONTRACTS.md) |
| `016` | Rule change → generation candidate → atomic current publish | SI-002/003/017/027; ARCH-009/011/022 | FUNC-003/005/029/031; TEMP-010 | [Graph](../../03_MARKET_GRAPH_AND_ROUTES.md) |
| `017` | Domain/side/depth/rule checks → exact economics or typed reject | QF-007..016; SI-003/019; ARCH-007/008/014 | FUNC-006..009 | [Formula](../../04_FORMULA_BOOK.md) |
| `018` | Support/OOD → forecast/simulation or scoped reject/fallback | SI-015..017/023/028/029; ARCH-002/009/010/025 | FUNC-003/010/013/030/031 | [Participants](../../06_MARKET_PARTICIPANTS.md), [Simulator](../../07_COUNTERFACTUAL_SIMULATOR.md) |
| `019` | Actual state → terminal/q gates → proposal or q=0 | QF-027/073..077; SI-005/018/020..022; ARCH-009/012/023..025 | FUNC-011/012/017/020/024/030/031 | [Inventory/Capital](../../08_INVENTORY_AND_CAPITAL.md) |
| `020` | Full Risk → atomic claim → plan/T2 → mode effect or reject | SI-004..009/015/024; ARCH-006/009/012/024/026/027 | FUNC-012..016/026/030 | [Risk](../../09_RISK_CONSTITUTION.md), [Execution](../../10_EXECUTION_STATE_MACHINE.md) |
| `021` | Fill/ambiguity → actual owners → continue/recover/reconcile | SI-006..014/021/026; ARCH-009/012/015/019/021/027..029 | FUNC-015..019/027/032 | [Execution](../../10_EXECUTION_STATE_MACHINE.md) |
| `022` | Unique fact → classify/record or hold/reconcile conflict | QF-106..108; SI-010/021; ARCH-007/012/028/029 | FUNC-020/027 | [Formula](../../04_FORMULA_BOOK.md), [Inventory](../../08_INVENTORY_AND_CAPITAL.md) |
| `023` | Handoff → persist/health; Replay → deterministic trace/divergence | SI-016/017/023/025/028; ARCH-001/003/018..021 | FUNC-021/022/025/028; RAW/Replay suites | [Recorder](../../12_RECORDER_AND_REPLAY.md) |
| `024` | Evidence/readiness intersection → admitted scope or no activation | SI-015/023..029; ARCH-002/005/024/025 | FUNC-010/023/024/026/030/032 | [Validation](../../16_VALIDATION_MATRIX.md), [Deployment](../../14_DEPLOYMENT_AND_DOCKER.md) |
| `025` | Identity/currentness/invariants → commit/effect or typed reject | SI-027/028; ARCH-009/012/016 | FUNC-002/025/031; TEMP-001..009/027..029 | [Async spec](14_ASYNC_CONCURRENCY_AND_ORDERED_COMMIT.md) |
| `026` | Priority handoff → custody/write/manifest or explicit gap/health | SI-016/017/028; ARCH-001/018..021 | FUNC-021/028; RAW-ORDER-05/07 | [Recorder](../../12_RECORDER_AND_REPLAY.md) |
| `027` | Validate run → isolated replay → equal hash or divergence | SI-016/017/027; ARCH-003/009/018/021 | FUNC-022/025; REPLAY-ISO-01..04 | [Recorder](../../12_RECORDER_AND_REPLAY.md) |
| `028` | Snapshot/delta/gap → ready snapshot or invalidate/resync | SI-002/025; ARCH-009/013/015/017 | FUNC-001/004/008; TEMP-017 | [Data](../../11_DATA_CONTRACTS.md) |
| `029` | Build/validate → atomic coherent generation or discard | SI-017/027; ARCH-009/022 | FUNC-005/029/031; TEMP-010 | [Graph](../../03_MARKET_GRAPH_AND_ROUTES.md) |
| `030` | Direction/depth/fees/precision/numeric gates → result/reject | QF-007..016; SI-003; ARCH-007/014 | FUNC-006/008/009 | [Formula](../../04_FORMULA_BOOK.md) |
| `031` | Per-q exact gates → q curve/proposal or zero/stale reject | QF-027/073..077; SI-018/022; ARCH-009/023..025 | FUNC-011/012/030/031 | [Sizing](../inventory-capital/06_POSITION_SIZING_VALIDATED_CAPACITY_AND_SEARCH.md) |
| `032` | Preliminary/full gates → action/bounds or fail closed | QF-056..078; SI-001/015/022/028; ARCH-006/009/025/026 | FUNC-003/013/030 | [Risk](../../09_RISK_CONSTITUTION.md) |
| `033` | Current capacities → atomic all-or-none claim/reject/release proof | QF-073/074; SI-004/005/008/009; ARCH-006/009/027 | FUNC-012/015/017; TEMP-011/013/016 | [Execution](../../10_EXECUTION_STATE_MACHINE.md) |
| `034` | Event/command → valid five-machine transition or typed failure | SI-006..012; ARCH-009/012/026..028 | FUNC-003/014..018/026 | [Execution](../../10_EXECUTION_STATE_MACHINE.md) |
| `035` | Authorized request → possible effect → normalized observation/UNKNOWN | SI-006/007/009/024; ARCH-003/009/013/026/027 | FUNC-014..016/026; CT-006..009 | [Execution](../../10_EXECUTION_STATE_MACHINE.md) |
| `036` | Current exposure → bounded safe proposal or escalate | SI-012/013/015; ARCH-006/009/012/026..028 | FUNC-017/018 | [Execution](../../10_EXECUTION_STATE_MACHINE.md) |
| `037` | Freeze → orders→fills→balances → consistent/unresolved | SI-006..014/025/026; ARCH-009/012/015/019/021/027..029 | FUNC-015/019/032 | [Execution](../../10_EXECUTION_STATE_MACHINE.md) |
| `038` | Ingress → owner commits → Risk/claim/effect → evidence | SI-001..017/027..029; ARCH-009/012/016/019/026/027 | FUNC-001..032; CT-001..015; TEMP-001..029 | [Async spec](14_ASYNC_CONCURRENCY_AND_ORDERED_COMMIT.md) |
| `039` | Concurrent capture → one seq/outcome join → admit/reject | SI-016/017/027; ARCH-013/015/016/018 | FUNC-001/004/025/028; TEMP-001..003/017/018 | [Data](../../11_DATA_CONTRACTS.md) |
| `040` | Job dispatch → accept current result or discard/fallback | SI-017/027/028; ARCH-009/010/011/020/022 | FUNC-005/010/012/017/025/031; TEMP-004..009/027..029 | [Stale-result contract](../../_analysis/async_concurrency_architecture/STALE_RESULT_AND_VERSIONING_CONTRACT.md) |
| `041` | Population → bounded closure → selection → current claim | SI-004/005/017/022; ARCH-011/020/023 | FUNC-005..013/030/031; TEMP-004/005/009/011/029 | [Fanout contract](../../_analysis/async_concurrency_architecture/ROUTE_FANOUT_DECISION_POLICY_CONTRACT.md) |
| `042` | Priority → admissible deterministic closure or fallback | SI-004/005/017/022; ARCH-011/020/023 | FUNC-005..013/030/031; TEMP-004/005/009/011/029 | [Fanout contract](../../_analysis/async_concurrency_architecture/ROUTE_FANOUT_DECISION_POLICY_CONTRACT.md) |
| `043` | Build → validate complete generation → atomic swap/withhold | SI-017/027; ARCH-009/022 | FUNC-005/029/031; TEMP-010 | [Graph](../../03_MARKET_GRAPH_AND_ROUTES.md) |
| `044` | Candidate/q → T1/claim/plan/T2 → intent or reject | SI-004/005/015/022/028; ARCH-006/009/024/026/027 | FUNC-003/011..015/030; TEMP-011/012 | [Risk](../../09_RISK_CONSTITUTION.md) |
| `045` | Partial fill → actual updates → T3/T4 → continuation/recovery | SI-008/010..012; ARCH-009/012/026..028 | FUNC-015/017/018/020/027; TEMP-014..016 | [Execution](../../10_EXECUTION_STATE_MACHINE.md) |
| `046` | Submit/cancel race → ordered facts or UNKNOWN/reconcile | SI-006..010/014; ARCH-003/009/012/026..029 | FUNC-014..019/026/027; TEMP-013..015 | [Execution](../../10_EXECUTION_STATE_MACHINE.md) |
| `047` | Handoff/write/crash → durable or explicit incomplete/restart proof | SI-014/016/017/025/028; ARCH-001/018..021 | FUNC-019/021/022/028/032; TEMP-019..021/024/025 | [Recorder](../../12_RECORDER_AND_REPLAY.md) |
| `048` | Saturation → priority process/shed/invalidate/degrade | SI-001/002/010/028; ARCH-001/019/020 | FUNC-001/015/019/021/028/031/032; TEMP-017..022/028 | [Queue matrix](../../_analysis/async_concurrency_architecture/ASYNC_QUEUE_AND_BACKPRESSURE_MATRIX.md) |
| `049` | Pinned run + varied scheduler → equal trace or divergence | SI-016/017/027; ARCH-003/009/018/021 | FUNC-022/025; CT-001..015; TEMP-023/026 | [Replay contract](../../_analysis/async_concurrency_architecture/CONCURRENCY_REPLAY_DETERMINISM_CONTRACT.md) |
| `050` | Boot/reconnect/stop → reconcile/readiness/drain/explicit close | SI-014/025..028; ARCH-003/009/015/019/021 | FUNC-001/019/021/023/026/032; TEMP-024/025 | [Lifecycle contract](../../_analysis/async_concurrency_architecture/STARTUP_SHUTDOWN_CONCURRENCY_CONTRACT.md) |

## 4. Scope of normalization

- Maps `001..050`: all mandatory fields are normalized in this registry.
- Maps `051..060`: all mandatory fields are present beside their Mermaid source in the atlas.
- Actual implementation symbols remain `UNSPECIFIED`; no production code was inspected or claimed.
- The registry records documentary contracts only. Runtime/property/fault evidence remains governed
  by the linked scenario and validation sources.
