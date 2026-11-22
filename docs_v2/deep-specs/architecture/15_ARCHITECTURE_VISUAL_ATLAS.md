# Architecture Visual Atlas

`DOCUMENTATION STATUS: AWAITING HUMAN REVIEW`

This atlas is the maintained visual entry point for understanding how the system is intended to
work across domain, temporal, failure, evidence and operational boundaries. It supplements the
[Master Architecture](../../00_MASTER_ARCHITECTURE.md) and the owning domain contracts; it never
overrides them.

The diagrams describe documentary contracts. They are not implementation evidence, passed tests,
capability activation, Live permission or capital authorization.

## Atlas authority boundary

This is the sole **maintained cross-domain visual catalog**. It owns stable `ARCH-MAP-*`
identifiers, navigation and current explanatory renderings, but never the underlying domain
semantics. Masters and owning deep contracts remain authoritative. The F2 five-map atlas is a
candidate-specific review snapshot: it may link here for drill-down, but future diagrams are not
duplicated there and changes here do not retroactively certify or rewrite a selected F2 snapshot.
Mandatory metadata for legacy maps `ARCH-MAP-001..050` is normalized once in the
[Architecture Map Metadata Registry](17_ARCHITECTURE_MAP_METADATA_REGISTRY.md); maps
`ARCH-MAP-051..060` keep the same fields locally beside their Mermaid source.

## 1. How to extend this atlas

Future architecture diagrams belong here when they explain a cross-domain flow or provide a
navigation view that is useful beyond one analysis pass.

1. Give each diagram a stable `ARCH-MAP-NNN` identifier and never renumber an existing map.
2. Add it to the catalog before adding the Mermaid source.
3. State its inputs, outputs, owner, dependencies, exceptional paths, authority and status.
4. Link to the owning contract instead of restating or silently changing domain truth.
5. Keep every arrow meaningful: data, event, command, effect, proposal, evidence or permission.
6. Keep optional, Later V1, Future and Research paths visually distinct from current V1.
7. Validate Mermaid syntax before merge when a compiler is available.

If a diagram and an owning contract disagree, the contract wins and the diagram must be corrected.
A semantic change to ownership, ordering, Risk, Execution truth or authorization still requires the
normal architecture and human-review process.

## 2. Map catalog

| Map ID | View | Primary authority | Scope |
|---|---|---|---|
| `ARCH-MAP-001` | Global system | Master Architecture; PASS 13 ownership contracts | Current V1 orientation |
| `ARCH-MAP-002` | Functional domains and state ownership | State and component ownership matrices | Current V1 orientation |
| `ARCH-MAP-003` | C0-C5 temporal architecture | Async concurrency and ordered commit | Current V1 plus isolated Research |
| `ARCH-MAP-004` | Failure propagation and containment | Risk, Recorder, Execution, Recovery/Reconciliation | Current V1 safety behavior |
| `ARCH-MAP-005` | Scientific maturity and operational authorization | Validation, Capability and F2 contracts | Evidence and permission boundary |
| `ARCH-MAP-006` | Book reconnect walkthrough | Data, Book, Graph, Capability and Risk | Operational walkthrough |
| `ARCH-MAP-007` | Graph generation change walkthrough | Graph/Routes and stale-result contracts | Operational walkthrough |
| `ARCH-MAP-008` | Recorder P0 failure walkthrough | Recorder, Risk and Reconciliation | Operational walkthrough |
| `ARCH-MAP-009` | Partial TT execution walkthrough | Execution, Inventory, Reservations and Accounting | Operational walkthrough |
| `ARCH-MAP-010` | Scientific candidate walkthrough | Falsifier, Validation and Capability | Scientific walkthrough |
| `ARCH-MAP-011` | Risk and Execution pipeline | Risk, Sizing, Reservations and Execution | Operational walkthrough |
| `ARCH-MAP-012` | Shared L2 liquidity and atomic capacity | Book, Sizing, Allocation and Reservations | Capacity walkthrough |
| `ARCH-MAP-013` | Favorable Simulator output refused by Risk | Simulator, Risk and Execution | Authorization walkthrough |
| `ARCH-MAP-014` | RAW identity, normalization outcome and ordered evidence | Data, Recorder, Async and Replay | Ingestion/evidence walkthrough |
| `ARCH-MAP-015` | Feed Adapter, Normalizer and Book functions | Data, Book and readiness contracts | Functional drill-down |
| `ARCH-MAP-016` | Metadata, Graph, Routes and reverse indexes | Graph/Routes and generation contracts | Functional drill-down |
| `ARCH-MAP-017` | NetConvert, Formula and Opportunity functions | Formula Book and Opportunity contracts | Functional drill-down |
| `ARCH-MAP-018` | Features, Participants and Simulator functions | Quant, Participants and Simulator contracts | Functional drill-down |
| `ARCH-MAP-019` | Inventory, Reachability, Terminal and Sizing functions | Inventory/Capital and Risk contracts | Functional drill-down |
| `ARCH-MAP-020` | Risk, Reservation and Execution functions | Risk and Execution contracts | Functional drill-down |
| `ARCH-MAP-021` | Partial fill, Recovery and Reconciliation functions | Execution, Inventory and Risk contracts | Functional drill-down |
| `ARCH-MAP-022` | Accounting functions and economic truth | Accounting, Formula and Data contracts | Functional drill-down |
| `ARCH-MAP-023` | Recorder, Replay and DecisionTrace functions | Data, Recorder and Replay contracts | Functional drill-down |
| `ARCH-MAP-024` | Capability, Validation and Deployment functions | Validation, Deployment and Risk contracts | Functional drill-down |
| `ARCH-MAP-025` | Ordered Event Coordinator commit decision | Async/Data ordered-commit contracts | Detailed operation; parent `ARCH-MAP-015` |
| `ARCH-MAP-026` | Recorder priority, persistence and durability | Recorder/Data/Infra contracts | Detailed operation; parent `ARCH-MAP-023` |
| `ARCH-MAP-027` | Replay reconstruction and determinism | Recorder/Replay/Data contracts | Detailed operation; parent `ARCH-MAP-023` |
| `ARCH-MAP-028` | Book reducer and readiness publication | Book/Data/Graph contracts | Detailed operation; parent `ARCH-MAP-015` |
| `ARCH-MAP-029` | Graph generation atomic publication | Graph/Route/index contracts | Detailed operation; parent `ARCH-MAP-016` |
| `ARCH-MAP-030` | NetConvert exact economic computation | Formula QF-007–016 contracts | Detailed operation; parent `ARCH-MAP-017` |
| `ARCH-MAP-031` | Position Sizer validated-set search | Inventory/Capital/Risk contracts | Detailed operation; parent `ARCH-MAP-019` |
| `ARCH-MAP-032` | Risk snapshot and action decision | Risk/Data contracts | Detailed operation; parent `ARCH-MAP-020` |
| `ARCH-MAP-033` | Atomic Reservation lifecycle | Execution/Inventory/Risk contracts | Detailed operation; parent `ARCH-MAP-020` |
| `ARCH-MAP-034` | Execution Coordinator state transition | Execution five-machine contracts | Detailed operation; parent `ARCH-MAP-020` |
| `ARCH-MAP-035` | Execution Transport effect and response | Execution/Data/RunMode contracts | Detailed operation; parent `ARCH-MAP-020` |
| `ARCH-MAP-036` | Recovery planning and bounded execution | Recovery/Risk/Inventory contracts | Detailed operation; parent `ARCH-MAP-021` |
| `ARCH-MAP-037` | Reconciliation proof and readiness | Reconciliation/Account/Data contracts | Detailed operation; parent `ARCH-MAP-021` |
| `ARCH-MAP-038` | End-to-end temporal architecture | Async ordered-commit and functional contracts | Temporal sequence; parents `ARCH-MAP-015..024` |
| `ARCH-MAP-039` | Multi-source ingress and RAW ordering | Data/Recorder ordering contracts | Temporal sequence; parent `ARCH-MAP-015` |
| `ARCH-MAP-040` | Worker lifecycle and stale-result rejection | Async stale-result contract | Temporal sequence; parents `ARCH-MAP-016/018/019` |
| `ARCH-MAP-041` | Route fanout `BATCH_SELECT` | Route decision-policy contract | Temporal sequence; parents `ARCH-MAP-017..020` |
| `ARCH-MAP-042` | Route fanout deterministic `EARLY_COMMIT` | Route decision-policy contract | Temporal sequence; parents `ARCH-MAP-017..020` |
| `ARCH-MAP-043` | Graph generation publication | Graph/Route/index contracts | Temporal sequence; parent `ARCH-MAP-016` |
| `ARCH-MAP-044` | Preliminary Risk through pre-send authorization | Risk/Sizing/Reservation/Execution contracts | Temporal sequence; parents `ARCH-MAP-018..020` |
| `ARCH-MAP-045` | TT partial-fill continuation | Execution/Inventory/Reservation/Risk contracts | Temporal sequence; parent `ARCH-MAP-021` |
| `ARCH-MAP-046` | UNKNOWN, delayed ACK and cancel/fill race | Execution/Transport/Reconciliation contracts | Temporal sequence; parents `ARCH-MAP-020/021` |
| `ARCH-MAP-047` | Recorder durability and crash recovery | Recorder/Data/Reconciliation contracts | Temporal sequence; parent `ARCH-MAP-023` |
| `ARCH-MAP-048` | Queue saturation and safety priority | Async queues/Risk/Recorder contracts | Temporal sequence; parents `ARCH-MAP-015/020/023` |
| `ARCH-MAP-049` | Scheduler-independent isolated Replay | Replay/Data/RunMode contracts | Temporal sequence; parent `ARCH-MAP-023` |
| `ARCH-MAP-050` | Startup, reconnect, drain and shutdown | Lifecycle/Book/Reconciliation contracts | Temporal sequence; parent `ARCH-MAP-024` |
| `ARCH-MAP-051` | Failure containment router | Risk/Execution/Data/Recorder failure contracts | Failure family overview; parent `ARCH-MAP-004` |
| `ARCH-MAP-052` | Market, data, graph and model degradation | Data/Graph/Formula/Model/Capability contracts | Failure drill-down; parents `ARCH-MAP-015..018/024` |
| `ARCH-MAP-053` | Execution uncertainty and Recovery containment | Execution/Reservation/Recovery/Reconciliation contracts | Failure drill-down; parents `ARCH-MAP-020/021` |
| `ARCH-MAP-054` | Recorder, infrastructure and crash/restart containment | Recorder/Infrastructure/Lifecycle contracts | Failure drill-down; parents `ARCH-MAP-023/024` |
| `ARCH-MAP-055` | Risk T0–T5, kill and degraded-mode gates | Risk/Execution/Capability contracts | Risk temporal/failure drill-down; parents `ARCH-MAP-020/044` |
| `ARCH-MAP-056` | Evidence-to-capability governance | Validation/Capability/Deployment contracts | Governance overview; parent `ARCH-MAP-005` |
| `ARCH-MAP-057` | M0–M5, RunMode and capital separation | Validation/RunMode/Capital-permission contracts | Governance drill-down; parents `ARCH-MAP-005/024` |
| `ARCH-MAP-058` | Contract-to-test-to-evidence trace | Source authority/ARCH/scenario/test contracts | Traceability drill-down; parents `ARCH-MAP-005/056` |
| `ARCH-MAP-059` | Research, Future and disabled-capability isolation | Master/Validation/Research contracts | Scope/governance drill-down; parents `ARCH-MAP-005/010/024` |
| `ARCH-MAP-060` | Technical phase, evidence stage and maturity dependency | Roadmaps/Validation/Capability contracts | Governance phase crosswalk; parents `ARCH-MAP-005/056/057/058` |

<a id="arch-map-001"></a>
## 3. `ARCH-MAP-001` — Global system

```mermaid
flowchart TB
    subgraph SOURCE["Hyperliquid and typed ingress"]
        HX["Hyperliquid APIs and WebSockets"] -->|external observations| FA["Public Feed Adapter"]
        HX -->|authenticated observations| AA["Account Adapter"]
        HX -->|point-in-time rules| MA["Metadata Adapter"]
        FA -->|data| DN["Capture RAW Normalizer"]
        AA -->|order fill balance events| DN
        MA -->|metadata events| DN
        DN -->|valid event or typed rejection| OC["Ordered Event Coordinator C0"]
    end

    subgraph MARKET["Canonical market state and pure economics"]
        OC -->|canonical Book mutation| BK["Book Engine"]
        OC -->|canonical rule mutation| MD["Metadata Engine"]
        MD -->|versioned rules| FP["Fee Engine and Precision Engine"]
        BK -->|immutable snapshots| GR["Graph RouteEngine pair_to_routes Watcher Activation"]
        MD -->|structural generation input| GR
        BK -->|point-in-time inputs| QF["Feature Engine Formula Core NetConvert Opportunity"]
        FP -->|fee precision contracts| QF
        GR -->|route definitions and affected routes| QF
        QF -->|versioned features only| PS["Participants and Simulator optional scoped forecasts"]
    end

    subgraph DECISION["Capital, permission and ordered commitment"]
        OC -->|unique actual facts| IV["Inventory Engine"]
        QF -->|pure candidate economics| CP["Capital Reachability Terminal Viability Sizing Portfolio"]
        IV -->|actual exposure| CP
        PS -.->|optional proposal evidence| CP
        CP -->|bounded proposal only| RK["Risk T0 to T5 and kill/degraded gates"]
        RK -->|authorized bounded command| RS["Reservation Engine atomic claims"]
        RS -->|reserved immutable basis| EC["Execution Coordinator five state machines"]
        EC -->|effect request| TR["Mode-correct Execution Transport C3"]
        TR -->|external order cancel query effect| HX
        TR -->|ACK status fill error timeout event| DN
        EC -->|current exposure needs containment| RC["Recovery Engine and Reconciliation Engine"]
        RC -->|query command| TR
        RC -->|proven facts through ordered ingress| OC
        IV -->|unique actual economic event| AC["Accounting"]
        BR["Bridge Relocation Later V1 proposal"] -.->|capability-gated proposal only| CP
    end

    subgraph EVIDENCE["Evidence and isolated Replay"]
        DN -.->|bounded RAW evidence handoff| REC["Recorder C4"]
        OC -.->|bounded canonical evidence handoff| REC
        REC -->|chunks checksums gaps RunManifest| DS["Immutable Dataset"]
        DS -->|recorded order and ReplayClock| RIN["Replay ordered ingress"]
        RIN --> RC0["Isolated Replay C0 and Replay-owned state"]
        RC0 -->|simulated intent only| RTX["ReplayTransport emulator or disabled effects"]
        RTX -->|Replay-only events| RIN
    end

    subgraph GOVERNANCE["Validation, operations and non-production research"]
        OPS["Operations Health and Infrastructure Monitor"] -->|health event; no trade command| OC
        OPS -->|health/readiness input| RK
        VAL["Validation Capability Deployment Licensing"] -->|exact admitted permission operand| RK
        C5["C5 Research Falsifier Strategy Research Future models"] -->|evidence or immutable artifact candidate only| VAL
        DS -->|offline evidence input| C5
    end

    SH["Shared contracts reducers formulas versions and transitions"] -.->|same semantics no shared mutable state| OC
    SH -.->|same semantics| RC0
```

| Field | Contract |
|---|---|
| Map ID | `ARCH-MAP-001` |
| Title | Global system |
| Family | A — Global architecture |
| Domain | Hyperliquid ingress, Core, economics, capital, Risk, Execution, evidence, Replay, governance, operations and Research boundary |
| Depth | L0 system root |
| Parent Map ID | `UNSPECIFIED` — root map |
| Canonical owner | Named domain reducers; the Ordered Event Coordinator owns sequencing, not every domain state |
| Inputs | Hyperliquid market/metadata/account observations, timers/controls, exact approved artifacts/configuration and health evidence |
| Outputs | Canonical Live states, pure proposals, Risk decisions, claims, effect requests, external observations, durable evidence and isolated Replay state |
| States read/modified | Each named owner modifies only its family; Formula/NetConvert/forecast/Sizing/Research paths are pure or proposal/evidence-only |
| Dependencies | Data versions, Book readiness, rule versions, Graph generation, Formula, Capital, Risk, Reservations, Capability, RunMode and health |
| Relevant versions | RAW/schema/source, Book/Metadata/Fee/Precision/Graph/Formula/model/account/inventory/Risk/claim/plan/build/config/capability/run |
| Class C0–C5 | C0 ordered commits; C1 bounded pure work; C2 proposals; C3 external effects; C4 evidence/background; C5 isolated Research |
| Transitions/errors | Invalid/stale/unknown input fails closed for affected new risk; transport results re-enter as events; Recorder stays bounded; Replay/Research cannot target Live Transport/state |
| QF / SI / ARCH | `QF-001..110` through owning functions; `SI-001..029`; `ARCH-001..029` through child maps and the ARCH trace matrix |
| Scenario/Test IDs | `A-01..A-24`, `FUNC-001..032`, `CT-001..015`, `TEMP-001..029`, `RAW-ORDER-01..07`, `REPLAY-ISO-01..04` |
| Exact source | [Master Architecture](../../00_MASTER_ARCHITECTURE.md), [state ownership](../../_analysis/pass13_master_architecture/STATE_OWNERSHIP_MATRIX.md), [command/event ownership](../../_analysis/pass13_master_architecture/EVENT_AND_COMMAND_OWNERSHIP_MATRIX.md) |
| Status | `LOGICAL_SPEC`; implementation and runtime evidence not verified |
| Open questions | Child-map `OPEN` boundaries remain authoritative; no global diagram resolves them |

Arrow labels carry the semantic type: `data`/`observation`, ordered `event`, owner `mutation`,
`proposal`, `command`, external `effect`, `evidence` or permission `operand`. Dotted edges never
grant permission or canonical ownership.

| Global domain | Canonical owner | Principal inputs | Principal outputs | Functional depth |
|---|---|---|---|---|
| Feed/Account/Metadata adapters and Normalizer | Data/adapter connection owners | Hyperliquid payloads and provenance | RAW-linked typed event or rejection | [`ARCH-MAP-015`](#arch-map-015), [`016`](#arch-map-016) |
| Ordered Event Coordinator | Ordering cursor plus named reducers | admitted event/worker/effect result | ordered owner command/disposition | [`ARCH-MAP-025`](#arch-map-025), [`038`](#arch-map-038), [`039`](#arch-map-039) |
| Book Engine | Book owner | ordered valid market event | immutable BookSnapshot/readiness | [`ARCH-MAP-015`](#arch-map-015), [`028`](#arch-map-028) |
| Metadata/Fee/Precision | respective rule owners | point-in-time metadata/account rules | versioned known rules or rejection | [`ARCH-MAP-016`](#arch-map-016), [`017`](#arch-map-017), [`052`](#arch-map-052) |
| Graph/Routes/reverse index/activation | Graph/Route/activation owners | rules, Book generations, capability | coherent route generation and compute priority | [`ARCH-MAP-016`](#arch-map-016), [`029`](#arch-map-029), [`043`](#arch-map-043) |
| Feature/Formula/NetConvert/Opportunity | Feature owner; Formula operations are pure | coherent books/routes/rules/q | features, exact economics, candidate or typed rejection | [`ARCH-MAP-017`](#arch-map-017), [`018`](#arch-map-018), [`030`](#arch-map-030) |
| Participants/Simulator | forecast/branch owners only | supported features/artifacts/q/seed | scoped forecast/evidence, never actual fill | [`ARCH-MAP-018`](#arch-map-018), [`052`](#arch-map-052), [`059`](#arch-map-059) |
| Inventory/Capital/Terminal/Sizing/Portfolio/Bridge | Inventory owner for actual facts; others propose | fills/balances/claims, economics, exits/support | actual exposure or bounded proposals | [`ARCH-MAP-019`](#arch-map-019), [`031`](#arch-map-031) |
| Risk | Risk owner | immutable current snapshots, proposal, health/capability | typed decision/kill/degraded posture | [`ARCH-MAP-020`](#arch-map-020), [`032`](#arch-map-032), [`055`](#arch-map-055) |
| Reservations | Reservation owner | current compatible Risk decision/capacity | atomic claim or typed conflict | [`ARCH-MAP-020`](#arch-map-020), [`033`](#arch-map-033) |
| Execution/Transport | Execution owner; Transport owns no economics | reserved plan and ordered observations | lifecycle state, intent/effect request and returned observation | [`ARCH-MAP-020`](#arch-map-020), [`034`](#arch-map-034), [`035`](#arch-map-035) |
| Recovery/Reconciliation | respective proof/planning owners | actual exposure and external/local evidence | safe proposal or consistency proof/blocker | [`ARCH-MAP-021`](#arch-map-021), [`036`](#arch-map-036), [`037`](#arch-map-037), [`053`](#arch-map-053) |
| Accounting | Accounting owner | unique classified actual events | disjoint economic records/evidence | [`ARCH-MAP-022`](#arch-map-022) |
| Recorder | Recorder owner | P0–P3 evidence handoffs | chunks, manifests, health and explicit gaps | [`ARCH-MAP-023`](#arch-map-023), [`026`](#arch-map-026), [`054`](#arch-map-054) |
| Replay | isolated Replay owners | immutable dataset/run inputs and ReplayClock | Replay-only states and DecisionTrace | [`ARCH-MAP-023`](#arch-map-023), [`027`](#arch-map-027), [`049`](#arch-map-049) |
| Validation/Capability/Deployment/Licensing | respective governance owners and human approver | exact evidence/scope/build/config/license | admitted scope or no activation | [`ARCH-MAP-024`](#arch-map-024), [`056`](#arch-map-056), [`057`](#arch-map-057), [`060`](#arch-map-060) |
| Operations/Infrastructure | Operations and InfraHealth owners | metrics, canonical events, resource/clock/Recorder evidence | alert/runbook request and health state, never trade | [`ARCH-MAP-024`](#arch-map-024), [`050`](#arch-map-050), [`054`](#arch-map-054) |
| Research/Falsifier/Future | C5 research/evidence owners only | isolated datasets/configs/seeds | evidence or immutable candidate only | [`ARCH-MAP-010`](#arch-map-010), [`059`](#arch-map-059), [`060`](#arch-map-060) |

No adapter, transport callback, Recorder, model or operator command may directly mutate economic
truth owned by another reducer. Live and Replay reuse the same implementation semantics but never
the same mutable Account, Inventory, Reservation, Execution or Risk state.

<a id="arch-map-002"></a>
## 4. `ARCH-MAP-002` — Functional domains and state ownership

```mermaid
flowchart TB
    O["Ordered event boundary"]
    O --> BW["Book writer"]
    O --> AW["Account writer"]
    O --> IW["Inventory writer"]
    O --> RW["Reservation writer"]
    O --> KW["Risk writer"]
    O --> EW["Execution writer"]
    O --> CW["Recovery and Reconciliation writers"]
    O --> TW["Accounting writer"]
    O -.-> RCW["Recorder state writer"]

    BW -->|BookSnapshot| G["Graph and Route writer"]
    G -->|GraphRouteGeneration| C["Formula Opportunity Capital readers"]
    AW -->|AccountSnapshot| RW
    IW -->|InventorySnapshot| KW
    RW -->|ReservationSnapshot| KW
    KW -->|RiskDecision| EW
    EW -->|effect intent| X["Transport effect executor"]
    X -->|observation event| O
    CW -->|reconciled observations| O
    IW -->|unique fills and fees| TW
    RCW -->|chunks manifests quality| EA["Replay Validation and audit readers"]
```

| Field | Meaning |
|---|---|
| Inputs | Ordered observations, bounded capture/health events and immutable versioned snapshots |
| Outputs | One canonical state version per logical owner |
| Owner | Each named domain is sole logical writer for its state family |
| Dependencies | Ordered event boundary, exact versions and authoritative return events |
| Exceptional paths | Stale or contradictory input is rejected, revalidated or fails closed |
| Authority | [Architecture ownership deep spec](03_STATE_OWNERSHIP_EVENTS_COMMANDS_AND_EFFECTS.md), [component ownership](../../_analysis/pass13_master_architecture/COMPONENT_OWNERSHIP_MATRIX.md) |
| Status | Ownership contract documented; implementation not verified |

Accounting consumes unique actual economic events. It does not write Inventory, and Inventory does
not write Accounting records.

<a id="arch-map-003"></a>
## 5. `ARCH-MAP-003` — Temporal architecture and C0-C5 boundaries

```mermaid
flowchart LR
    C3I["C3 external market and account IO"] -->|observations| C0["C0 ordered canonical commit"]
    C0 -->|cheap deterministic work| C1["C1 inline bounded hot path"]
    C0 -->|immutable snapshot and versions| C2["C2 snapshot parallel compute"]
    C2 -->|proposal with versions| C0
    C0 -->|effect intent| C3O["C3 order cancel query executor"]
    C3O -->|normalized result| C0
    C0 -.->|bounded handoff| C4["C4 durability health and maintenance"]
    C4 -->|quality or health event| C0
    C5["C5 offline research"] -->|versioned artifact candidate| VG["Validation and promotion gate"]
    VG -->|reviewed exact scope only| PA["Promoted artifact or configuration admission"]
    PA -.->|read at explicit Live version boundary; no state injection| C0
```

| Field | Meaning |
|---|---|
| Inputs | External observations, immutable snapshots, effect intents and research artifacts |
| Outputs | Ordered commits, bounded proposals, effect results, evidence and reviewed artifacts |
| Owner | C0 domain owners commit; C1-C5 do not create independent economic truth |
| Dependencies | Bounded queues, version checks, deadlines, stale-result rejection and explicit promotion |
| Exceptional paths | First-worker-wins, direct worker mutation, research-to-order and indefinite disk/network waits are forbidden |
| Authority | [Async Concurrency and Ordered Commit](14_ASYNC_CONCURRENCY_AND_ORDERED_COMMIT.md), [async system map](../../_analysis/async_concurrency_architecture/ASYNC_SYSTEM_MAP.md) |
| Status | Responsibility classes specified; runtime scheduling and capacity remain implementation/calibration work |

The governing rule is: **parallel to calculate, ordered to decide, single-writer to commit**.

<a id="arch-map-004"></a>
## 6. `ARCH-MAP-004` — Failure propagation and containment

```mermaid
flowchart TB
    F["Gap stale data transport timeout or durability failure"]
    F --> Q{"Failure class"}
    Q -->|market data| BNR["Book not ready"]
    BNR --> RI["Dependent routes ineligible"]
    RI --> RSK["Risk blocks new affected exposure"]

    Q -->|P0 durability| P0["Durability condition false"]
    P0 --> RSK

    Q -->|possibly transmitted order| UNK["Order UNKNOWN"]
    UNK --> HOLD["Retain reservations"]
    HOLD --> REC["Query and reconcile"]
    REC --> OBS{"Observed exchange truth"}
    OBS -->|fill| ACT["Commit fill inventory and accounting"]
    OBS -->|terminal no fill| REL["Release reservation"]
    OBS -->|still unknown| STOP["Remain stopped and explicit"]

    Q -->|stale worker result| REJ["Reject incompatible proposal"]
```

| Field | Meaning |
|---|---|
| Inputs | Data gaps, stale versions, durability loss, timeouts and worker completions |
| Outputs | Scoped non-readiness, blocked new risk, retained reservations, reconciliation or explicit unresolved state |
| Owner | Data/Book for readiness, Risk for permission, Execution for order lifecycle, Reconciliation for observed truth |
| Dependencies | Current state versions, unique fills, P0 evidence and recoverable query paths |
| Exceptional paths | Stopping new risk never suppresses an already observed fill or disables safe Recovery/Reconciliation |
| Authority | [Failure containment](11_FAILURE_CONTAINMENT_AND_DEGRADATION_ARCHITECTURE.md), [Risk](../../09_RISK_CONSTITUTION.md), [Execution](../../10_EXECUTION_STATE_MACHINE.md) |
| Status | Safety behavior specified; implementation and fault-injection evidence absent |

<a id="arch-map-005"></a>
## 7. `ARCH-MAP-005` — Scientific maturity and operational authorization

```mermaid
flowchart LR
    H["Frozen hypothesis"] --> T01["T0 and T1"]
    T01 --> SW["Bounded sweep"]
    SW --> VW["Validation and walk forward"]
    VW --> T2["Frozen adverse T2"]
    T2 --> HO["Untouched final holdout"]
    HO --> SC["Scientific candidate"]

    SC --> TV["Technical validation"]
    TV --> HM["Exact scope human approval"]
    HM --> CM["Signed CapabilityManifest"]

    SUP["Compiled support and configuration"] --> INT{"Authority intersection"}
    LIC["Release and license scope"] --> INT
    CM --> INT
    RDY["Current readiness"] --> INT
    RSK["Current RiskDecision"] --> INT

    INT -->|all satisfied| ORD["Execution may accept intent"]
    SC -.->|never directly authorizes| ORD
```

| Field | Meaning |
|---|---|
| Inputs | Frozen hypothesis, point-in-time evidence, technical evidence, manifest and current runtime state |
| Outputs | Scientific disposition, exact-scope capability evidence, or runtime ineligibility |
| Owner | Validation owns evidence; human authority owns approval; Capability owns manifest; Risk owns current permission |
| Dependencies | No-lookahead protocol, maturity evidence, support/config/license/readiness and current Risk |
| Exceptional paths | Scientific success cannot directly create an order, validated q, capital permission or Live promotion |
| Authority | [RunModes and capability](09_RUNMODES_CAPABILITY_ACTIVATION_AND_VALIDATION.md), [Build/Validate/Scale](../../19_BUILD_VALIDATE_SCALE_ROADMAP.md), [F2 lifecycle](../validation/14_ROBUST_REGION_AND_CANDIDATE_LIFECYCLE.md) |
| Status | F2 scientific path proposed; approval, implementation and capital remain separate |

<a id="arch-map-006"></a>
## 8. `ARCH-MAP-006` — Book reconnect walkthrough

```mermaid
sequenceDiagram
    participant WS as WebSocket
    participant AD as Adapter
    participant OC as Ordered Commit
    participant BK as Book
    participant GR as Graph Routes
    participant CP as Capability Risk

    WS-->>AD: connection closes
    AD->>OC: connection lost event
    OC->>BK: mark source unusable
    BK->>GR: BookState not ready
    GR->>CP: dependent routes ineligible
    Note over CP: Existing exposure remains known

    WS-->>AD: connection restored
    AD->>WS: resubscribe
    WS-->>AD: usable source snapshot
    AD->>OC: normalized snapshot event
    OC->>BK: reconstruct and validate
    BK->>GR: fresh consistent BookSnapshot
    GR->>CP: recompute eligibility
    CP->>CP: reassess capability and Risk
    Note over CP: Readiness returns only if every gate passes
```

Ordinary path: a valid snapshot restores the Book before route eligibility and safety gates are
reassessed. Failure path: a connected socket without a usable snapshot remains non-ready.

State owners: Adapter owns connection observations; Book owns `BookState`; Graph owns route
eligibility; Capability and Risk own their respective gates.

Authority: [Data Contracts](../../11_DATA_CONTRACTS.md), [Recorder/Replay](../../12_RECORDER_AND_REPLAY.md),
[Market-to-decision pipeline](05_MARKET_TO_DECISION_PIPELINE.md).

<a id="arch-map-007"></a>
## 9. `ARCH-MAP-007` — Graph generation change walkthrough

```mermaid
sequenceDiagram
    participant MD as Metadata
    participant GB as Graph Builder
    participant GC as Graph Commit
    participant R1 as Existing Reader
    participant WK as Worker
    participant R2 as New Reader

    MD->>GB: metadata version changes
    GB->>GB: build graph routes and reverse indexes
    GB->>GC: complete generation N plus 1
    GC->>GC: validate and publish atomically
    R1->>R1: continue immutable generation N
    R2->>GC: acquire current generation
    GC-->>R2: generation N plus 1
    WK-->>GC: result tagged generation N
    GC-->>WK: reject stale incompatible result
```

Ordinary path: topology, route definitions and reverse indexes become reader-visible as one
compatible immutable generation. Failure path: an incomplete or incompatible build is not
published; readers continue using the previous generation.

State owner: Graph/Route writer only. Workers build proposals and never publish independently.

Authority: [Graph and Routes](../../03_MARKET_GRAPH_AND_ROUTES.md), [route precomputation](../market-graph/04_ROUTE_PRECOMPUTATION_PAIR_TO_ROUTES_AND_INVALIDATION.md),
[stale-result contract](../../_analysis/async_concurrency_architecture/STALE_RESULT_AND_VERSIONING_CONTRACT.md).

<a id="arch-map-008"></a>
## 10. `ARCH-MAP-008` — Recorder P0 failure walkthrough

```mermaid
sequenceDiagram
    participant EX as Execution
    participant RR as Risk Reservations
    participant RC as Recorder
    participant OC as Ordered Commit
    participant IV as Inventory
    participant RE as Reconciliation

    EX->>RR: authorized reserved OrderIntent
    EX-->>RC: bounded P0 evidence enqueue
    RC-->>OC: durability condition failed
    OC->>RR: stop new risk
    Note over OC: C0 does not wait indefinitely for disk

    OC->>IV: commit every received actual fill
    OC->>RR: retain UNKNOWN reservations
    RE->>RE: restart and query exchange truth
    RE->>OC: proven order fill balance observations
    Note over RC,RE: Unavailable evidence remains explicitly missing
```

Specified behavior: Recorder handoff is bounded; failure of required durability stops new risk;
received fills still update actual economic state; UNKNOWN retains reservations; restart uses
reconciliation rather than invented evidence.

Implementation details still requiring design or calibration include acknowledgment semantics,
emergency buffers, flush/fsync policy, deadlines, queue capacity and crash consistency.

Authority: [Recorder/Replay](../../12_RECORDER_AND_REPLAY.md), [Recorder priority matrix](../../_analysis/pass06_data_recorder_replay/RECORDER_PRIORITY_AND_BACKPRESSURE_MATRIX.md),
[Execution/Recovery pipeline](06_EXECUTION_RECOVERY_AND_RECONCILIATION_PIPELINE.md).

<a id="arch-map-009"></a>
## 11. `ARCH-MAP-009` — Partial TT execution walkthrough

```mermaid
sequenceDiagram
    participant PL as Immutable Plan
    participant EX as Execution
    participant IV as Inventory
    participant RS as Reservations
    participant SZ as Sizer Formula
    participant RK as Risk
    participant RC as Recovery
    participant AC as Accounting

    Note over PL: Planned first-leg output is 20 units
    EX->>IV: actual unique fill output is 13.7 units
    IV->>IV: update actual InventoryState
    EX->>RS: adjust consumed and retained reservations
    IV->>SZ: current feasible state uses 13.7 units
    SZ->>RK: continuation proposal with current versions
    RK-->>EX: new RiskDecision
    EX->>EX: create a new immutable continuation plan if allowed
    alt continuation is safe
        EX->>EX: continue next leg
    else continuation is unsafe
        EX->>RC: begin Recovery
    end
    EX->>AC: unique fills fees and action attribution
    RC->>AC: Recovery attribution when used
    AC->>AC: exact-once reconciliation without double count
```

The original plan remains immutable evidence. Actual 13.7-unit state, not planned 20-unit output,
drives the next sizing, Risk and Execution decision. Recovery cannot bypass Risk, and Accounting
cannot fabricate or duplicate exposure.

Authority: [Execution State Machine](../../10_EXECUTION_STATE_MACHINE.md), [Inventory and Capital](../../08_INVENTORY_AND_CAPITAL.md),
[Risk](../../09_RISK_CONSTITUTION.md), [accounting reconciliation](../../_analysis/corr05_economic_integration/ACCOUNTING_RECONCILIATION_MAP.md).

<a id="arch-map-010"></a>
## 12. `ARCH-MAP-010` — Scientific candidate walkthrough

```mermaid
flowchart LR
    H["1 Fixed hypothesis"] --> F["2 Frozen experiment"]
    F --> T01["3 T0 and T1"]
    T01 --> S["4 Bounded sweep"]
    S --> V["5 Validation and walk forward"]
    V --> T2["6 Frozen adverse T2"]
    T2 --> HO["7 Untouched holdout"]
    HO --> C["8 Scientific candidate"]
    C --> TV["9 Separate technical validation"]
    TV --> HA["10 Exact scope human approval"]
    HA --> I["11 Capability readiness and Risk intersection"]
    I --> O["Execution eligibility"]
    C -.->|no direct authority| O
```

Failure at any scientific stage produces a negative, inconclusive or invalid result that remains in
the evidence record. Holdout success does not grant implementation, Shadow, Live, capital or order
permission.

Research/Validation own experiments and candidate evidence; Capability owns the exact manifest;
Risk owns current permission; Execution alone creates `OrderIntent` after every gate is satisfied.

Authority: [Economic Falsifier](../validation/13_ECONOMIC_FALSIFIER_AND_BOUNDED_SWEEP.md), [candidate lifecycle](../validation/14_ROBUST_REGION_AND_CANDIDATE_LIFECYCLE.md),
[Validation Matrix](../../16_VALIDATION_MATRIX.md).

<a id="arch-map-011"></a>
## 13. `ARCH-MAP-011` — Risk and Execution pipeline

```mermaid
flowchart LR
    OP["Opportunity with immutable dependency versions"] --> PE{"Risk preliminary eligibility"}
    PE -->|ineligible or unsupported| RJ["Reject with reason and no reservation"]
    PE -->|safe candidate domain| SZ["Supported Sizing and Allocation"]
    SZ -->|no feasible q| RJ
    SZ -->|bounded q proposal| FR{"Risk full authorization"}
    FR -->|reject expired or recovery-only for new risk| RJ
    FR -->|current bounded action| AR{"Atomic shared-capacity reservation"}
    AR -->|conflict or insufficient capacity| RJ
    AR -->|reservation committed| EP["Immutable ExecutionPlan"]
    EP --> PS{"Pre-send versions readiness action and bounds valid"}
    PS -->|stale expired or incompatible| RL["Do not submit and reconcile or release proven remainder"]
    PS -->|valid| OI["OrderIntent"]
    OI --> TX["Transport external effect"]
    TX -->|ACK reject fill status or timeout| EV["Ordered ExecutionEvent"]
    EV -->|possibly transmitted unresolved| UN["UNKNOWN retain reservations and reconcile"]
    EV -->|proven terminal result| UP["Inventory Execution and Accounting owners update from actual events"]
```

| Field | Meaning |
|---|---|
| Purpose | Show the single Risk authority at preliminary and full checkpoints without treating either checkpoint as a Submit command |
| Inputs | Versioned Opportunity, Book/Graph/Account/Inventory snapshots, supported model outputs and current capability/readiness |
| Outputs | Reject reason, bounded `RiskDecision`, reservation, immutable plan, `OrderIntent` or ordered result event |
| Owner | Risk owns both Risk checkpoints; Sizing proposes q; Reservations own claims; Execution owns plan/order lifecycle; Transport performs effects |
| Decisions / errors | Unsupported model, no feasible q, Risk rejection, reservation conflict, expiry/staleness and `UNKNOWN` all fail closed for new risk |
| Version / freshness | Full authorization and pre-send checks require current compatible versions; an early eligibility check never substitutes for them |
| Authority | [Risk](../../09_RISK_CONSTITUTION.md), [Execution](../../10_EXECUTION_STATE_MACHINE.md), [decision pipeline](../../_analysis/pass13_master_architecture/DECISION_PIPELINE_MAP.md) |
| Related | `ARCH-006`, `ARCH-009`, `ARCH-024`, `ARCH-026`, `ARCH-027`; A-05, A-07, A-16–A-18, A-23 |
| Status | Documentary ordering clarified; exact `allowed`/`action` compatibility and field-level `RiskReservation` schema remain OPEN human/source decisions; implementation not verified |

<a id="arch-map-012"></a>
## 14. `ARCH-MAP-012` — Two routes share L2 liquidity

```mermaid
flowchart TB
    BS["One immutable BookSnapshot generation"] --> R1["Route A candidate walk"]
    BS --> R2["Route B candidate walk"]
    R1 --> D1["Claimed market level slices and asset deltas"]
    R2 --> D2["Claimed market level slices and asset deltas"]
    D1 --> JO["Joint Sizing and Allocation constraints"]
    D2 --> JO
    JO --> OV{"Any overlapping L2 capacity"}
    OV -->|yes| ONCE["Count shared executable liquidity once"]
    OV -->|no| INDEP["Keep proven independent capacity"]
    ONCE --> RS{"Atomic Book Capacity Balance and Risk reservations"}
    INDEP --> RS
    RS -->|both fit current shared state| COM["Commit compatible reservation set"]
    RS -->|conflict state change or insufficient depth| REJ["Reject reduce or recompute before any plan"]
```

Illustrative example: two apparent opportunities reference the same executable book level. Their
standalone quantities may each look feasible, but the common units are available only once. The
Allocator and Reservation owners must compare both against one current shared-capacity state; no
sum of standalone simulations may manufacture extra depth.

| Field | Meaning |
|---|---|
| Purpose | Make A-19 and the no-double-reservation rule visible |
| Inputs | Immutable Book versions, per-route depth dependencies, candidate q and existing reservations |
| Outputs | Compatible atomic reservation set, reduced/recomputed candidates or rejection |
| Owner | Book owns observed depth; Sizing/Allocation owns joint proposal; Reservations own the atomic capacity claim |
| Decisions / errors | Overlap, stale generation, competing claim or insufficient observed depth prevents double use |
| Version / freshness | Every claim carries compatible Book/Graph/route/account/risk versions and is revalidated before effect |
| Authority | [Graph and Routes](../../03_MARKET_GRAPH_AND_ROUTES.md), [Inventory and Capital](../../08_INVENTORY_AND_CAPITAL.md), [Execution](../../10_EXECUTION_STATE_MACHINE.md) |
| Related | `ARCH-009`, `ARCH-014`, `ARCH-027`; A-07, A-18, A-19 |
| Status | Documentary capacity semantics; numerical allocator/search policy and implementation tests remain unverified |

<a id="arch-map-013"></a>
## 15. `ARCH-MAP-013` — Simulator says profitable, Risk refuses

```mermaid
flowchart LR
    C["Supported candidate and current snapshots"] --> SI["Simulator ExecutionForecast"]
    SI -->|illustrative favorable expected outcome| EC["Economic comparison"]
    EC --> RG{"Risk hard gates model support OOD limits readiness"}
    RG -->|any gate fails| NO["REJECT or scoped HALT no reservation no Submit"]
    RG -->|all applicable gates pass| BD["Bounded RiskDecision subject to action size TTL and versions"]
    BD --> RV{"Reservation and pre-send revalidation"}
    RV -->|conflict stale or expired| NO
    RV -->|valid| EX["Execution may accept the bounded intent"]
    SI -.->|forecast is evidence not permission| NOAUTH["No direct authority"]
```

Illustrative example: a forecast can show positive expected economics while a hard inventory
limit, unsupported q band, OOD model state, stale dependency or readiness failure causes Risk to
refuse new exposure. Positive model output is never converted into permission or capital.

| Field | Meaning |
|---|---|
| Purpose | Separate model/economic evidence from Risk sovereignty and effect authorization |
| Inputs | `ExecutionForecast`, economic output, model support/OOD evidence, current snapshots, readiness and capability |
| Outputs | Reject/halt reason or a bounded current `RiskDecision`; never a direct Simulator order |
| Owner | Simulator owns forecast; Formula owns economics; Risk owns permission; Reservations/Execution own later stages |
| Decisions / errors | Unsupported/OOD model, hard-gate failure, stale decision, reservation conflict or pre-send mismatch prevents Submit |
| Version / freshness | Forecast support, q band, state/config/model versions, TTL and pre-send state must remain compatible |
| Authority | [Simulator](../../07_COUNTERFACTUAL_SIMULATOR.md), [Risk](../../09_RISK_CONSTITUTION.md), [model execution risk](../risk/04_MODEL_EXECUTION_AND_TAIL_RISK.md) |
| Related | `ARCH-006`, `ARCH-024`, `ARCH-025`, `ARCH-026`; A-05, A-08, A-11, A-12, A-14, A-23 |
| Status | Documentary refusal path clarified; model calibration, support evidence and implementation remain unverified |

<a id="arch-map-014"></a>
## 16. `ARCH-MAP-014` — RAW identity, normalization outcome and ordered evidence

```mermaid
flowchart TB
    AR["Adapter reception"] -->|copy original bytes and receive metadata| PC["Provisional capture: payload_bytes source connection local clocks"]
    AR -->|bounded work may execute before or overlap ingress| NM["Live normalization attempt"]

    PC --> ARB["Pre-assignment ingress arbitration: exact policy OPEN ARCH-016"]
    ARB -->|one admitted capture event| SQ["Assign recorder_seq once and finalize canonical RawEvent identity"]
    NM -->|valid event or typed invalid/unknown reason| JO["Associate normalization outcome with source_raw_event_id"]
    SQ --> JO

    JO --> OK{"Admissible NormalizedEvent"}
    OK -->|yes| EV["Versioned typed event"]
    EV -->|assigned recorder_seq position| C0["Ordered canonical reducer"]
    C0 --> ST["Canonical domain state"]
    OK -->|no| RJ["Retain RAW plus rejection provenance"]
    RJ -->|forbidden| NO["No Book Account Inventory or permission mutation"]

    SQ -.->|canonical RAW envelope| BH["Bounded evidence handoff"]
    JO -.->|valid or rejected outcome| BH
    BH --> WR["C4 background writer compression checksum"]
    PR["P0-P3 retention and backpressure class"] -.->|storage behavior only; never event order| WR
    WR --> DS["Closed chunks Dataset RunManifest and explicit gaps"]

    SQ -.->|crash before durability| GP["ARCH-019 evidence gap: never claim completeness"]
    GP --> RR["Restart detection Recovery and Reconciliation as applicable"]

    DS -->|ascending recorder_seq within one capture context| RI["ReplayClock and Replay ordered ingress"]
    RI --> RC["Isolated Replay C0"]
    RC --> RS["Replay-owned canonical state and DecisionTrace"]
```

The arrows show required data dependencies and ownership, not a mandatory total physical schedule.
In particular, bounded normalization may run before or overlap ingress; the valid/rejected outcome
becomes usable only after association with the finalized RAW identity. What is fixed is one
`recorder_seq` assignment per admitted capture event, immutable post-assignment order, evidence for
both success and rejection, ordered application of valid events, and background persistence that
cannot create another sequence authority.

| Field | Meaning |
|---|---|
| Purpose | Explain how an invalid or unknown payload remains ordered RAW evidence even though no valid event reaches a reducer |
| Inputs | Original source bytes, source/connection identity, local receive clocks and versioned normalization rules |
| Outputs | Final `RawEvent`, valid `NormalizedEvent` or typed rejection, bounded persistence handoff, Dataset/RunManifest and isolated Replay input |
| Owner | Data owns schema/ordering; ingress assigns `recorder_seq`; domain reducers own state; Recorder owns durability; Replay owns its independent run state |
| Decisions / errors | Exact pre-assignment arbitration and cross-recorder merge remain OPEN; invalid/unknown input cannot mutate state or fabricate a type |
| Version / freshness | Capture context, RAW/normalization schema, source connection, dataset/run manifest and Replay versions remain explicit |
| Exceptional paths | Writer priority/completion never reorders; a crash after assignment creates an explicit gap and invokes the ARCH-019 safety/reconciliation boundary |
| Authority | [Data Contracts](../../11_DATA_CONTRACTS.md), [Recorder/Replay](../../12_RECORDER_AND_REPLAY.md), [Event Ordering](../../_analysis/pass06_data_recorder_replay/EVENT_ORDERING_CONTRACT.md), [Async map](../../_analysis/async_concurrency_architecture/ASYNC_SYSTEM_MAP.md) |
| Related | `ARCH-001`, `ARCH-003`, `ARCH-016`–`ARCH-021`; RAW-ORDER-01–07 and REPLAY-ISO-01–04 |
| Status | Documentary lifecycle specified; acceptance/runtime/durability tests NOT EXECUTED; implementation not verified |

## 17. Functional navigation contract

`ARCH-MAP-015..024` are the maintained module-level functional drill-down layer for Prompt 2, and
`ARCH-MAP-025..037` are the selected detailed-operation layer. They use
documentary operation IDs from the functional correction report until an implementation exists;
they do not assert Rust symbol names. Each map exposes the same navigation chain:

`L0 system context -> L1 domain -> L2 module/interface -> L3 documented operation -> L4 contract/acceptance scenario`.

The authoritative component and producer/consumer inventories remain the PASS 13
[Component Catalog](../../_analysis/pass13_master_architecture/COMPONENT_CATALOG.md) and
[Domain Interface Catalog](../../_analysis/pass13_master_architecture/DOMAIN_INTERFACE_CATALOG.md).
The [Prompt 2 functional report](../../_analysis/f2_final_integration/PROMPT2_FUNCTIONAL_ARCHITECTURE_CORRECTION_REPORT.md)
provides the complete operation and `FUNC-*` traceability matrices without becoming a domain
authority. A later implementation review may attach verified source symbols to these stable
documentary operations; it must not silently replace their owning contracts.

<a id="arch-map-015"></a>
## 18. `ARCH-MAP-015` — Feed Adapter, Normalizer and Book functions

```mermaid
flowchart LR
    X15["External payload and connection observation"] --> C15["FOP-A01 capture bytes and provisional provenance"]
    X15 --> N15["FOP-A04 bounded normalization"]
    C15 --> S15["FOP-A06 assign recorder_seq once"]
    N15 --> J15["Join valid or rejected outcome to RawEvent identity"]
    S15 --> J15
    J15 --> V15{"Admissible typed MarketEvent"}
    V15 -->|no| Q15["Typed rejection and scoped quarantine; no state mutation"]
    V15 -->|yes in assigned order| B15["FOP-B01 reduce BookState"]
    B15 --> R15{"Coherent fresh ready Book"}
    R15 -->|no| I15["Invalid BookSnapshot; dependent routes ineligible"]
    R15 -->|yes| O15["Immutable BookSnapshot and affected-route trigger"]
    O15 --> T15["L4 FUNC-001 FUNC-004 FUNC-008"]
    Q15 --> T15
    I15 --> T15
```

| Contract field | Functional meaning |
|---|---|
| Input / validation | Original bytes, source/connection clocks and schema; unknown/invalid input is retained but cannot mutate Book |
| Processing / decision | One ingress sequence, ordered reducer, snapshot invariants and distinct `CONNECTED -> ... -> BOOK_VALID` readiness |
| Output / state effect | `RawEvent`, typed event or rejection, then one Book-writer mutation and immutable `BookSnapshot` |
| Failure / fallback | Reject/quarantine invalid scope; gap/stale/crossed state invalidates the affected Book until snapshot/resync |
| Versions / consumers | RAW/normalization schema, connection, `recorder_seq`, Book/metadata versions; Graph/Features/Opportunity/Risk consume |
| Source / status | [Data Contracts](../../11_DATA_CONTRACTS.md), [Data schemas](../data/02_RAW_NORMALIZED_AND_DOMAIN_EVENT_SCHEMAS.md); specified, implementation tests absent |

<a id="arch-map-016"></a>
## 19. `ARCH-MAP-016` — Metadata, Graph, Routes and `pair_to_routes`

```mermaid
flowchart LR
    M16["Validated MetadataEvent"] --> MS16["FOP-B02 reduce MetadataState"]
    MS16 --> K16{"Material change class"}
    K16 -->|fee only| FE16["FOP-B03 publish FeeVersion; invalidate economics"]
    K16 -->|precision or topology| BG16["FOP-B05 build Graph edges off-side"]
    BG16 --> BR16["FOP-B06 enumerate RouteDefinitions"]
    BR16 --> PI16["FOP-B07 build pair_to_routes including comparator dependencies"]
    PI16 --> G16{"Graph Route Index generation complete and compatible"}
    G16 -->|no| H16["Withhold generation; readers retain prior immutable generation"]
    G16 -->|yes| P16["Atomic compatible publication"]
    P16 --> U16["Book update looks up only affected RouteIds"]
    U16 --> W16{"Worker generation still current"}
    W16 -->|no| D16["Discard or explicitly revalidate stale result"]
    W16 -->|yes| E16["Route evaluation input"]
    E16 --> T16["L4 FUNC-005 FUNC-029 FUNC-031"]
    H16 --> T16
    D16 --> T16
```

| Contract field | Functional meaning |
|---|---|
| Input / validation | Point-in-time metadata/status/precision; invalid or contradictory material metadata disables affected conversions |
| Processing / decision | Two directed edges per eligible market, deterministic fixed-route enumeration and reverse-index build |
| Output / state effect | Sole Graph/Route writer publishes one coherent immutable Graph/Route/index generation |
| Failure / fallback | No mixed generation; previous readers may finish on the old generation; stale worker cannot commit |
| Versions / consumers | Metadata, Graph, Route and index generation; Opportunity/Execution/Replay consume stable canonical IDs |
| Source / status | [Graph master](../../03_MARKET_GRAPH_AND_ROUTES.md), [precomputation](../market-graph/04_ROUTE_PRECOMPUTATION_PAIR_TO_ROUTES_AND_INVALIDATION.md); specified, implementation atomicity unverified |

<a id="arch-map-017"></a>
## 20. `ARCH-MAP-017` — NetConvert, Formula and Opportunity functions

```mermaid
flowchart LR
    I17["RouteDefinition coherent Books rules q and FormulaVersion"] --> P17{"QF preconditions and unit checks"}
    P17 -->|invalid| R17["Typed RejectEpisode"]
    P17 -->|valid| B17{"FOP-C05 BBO class"}
    B17 -->|C1 invalid or proved C2 reject| R17
    B17 -->|C3 exact one-level eligible| L17["FOP-C05 FastL1 exact QF-016"]
    B17 -->|otherwise including q beyond L1| F17["FOP-C02 full-L2 NetConvert QF-016"]
    L17 --> E17["Asset deltas gross net fees precision consumed levels"]
    F17 --> E17
    E17 --> C17{"Route classification valid"}
    C17 -->|OWA comparator absent or invalid| R17
    C17 -->|exact-valid Direct OWA Triangle or conversion| O17["FOP-C03 Opportunity and RouteEconomics"]
    O17 --> T17["L4 FUNC-006 FUNC-007 FUNC-008 FUNC-009"]
    R17 --> T17
```

| Contract field | Functional meaning |
|---|---|
| Input / validation | Exact q/asset units, directed side, observed protected L2, point-in-time fee/precision/minimum and coherent versions |
| Processing / decision | QF-009/010 walk, QF-014/015 fee, QF-016 result; FastL1 changes traversal only and otherwise falls back |
| Output / state effect | Pure `RouteEconomics`, Opportunity or typed rejection; no Book, Inventory, Risk or order mutation |
| Failure / fallback | Insufficient depth, unknown rule, invalid minimum/precision or missing fair OWA comparator rejects; no invented liquidity |
| Versions / consumers | Book/Graph/Route/metadata/fee/precision/Formula/q; Opportunity/Sizer/Risk/evidence consume |
| Source / status | [Formula Book](../../04_FORMULA_BOOK.md), [Opportunity economics](../market-graph/05_OPPORTUNITY_DETECTION_AND_SIZE_DEPENDENT_ECONOMICS.md); QF unchanged, implementation parity unverified |

<a id="arch-map-018"></a>
## 21. `ARCH-MAP-018` — Features, Participants and Simulator functions

```mermaid
flowchart LR
    B18["Ready Book trade route and versions"] --> F18["FOP-C04 incremental FeatureSnapshot"]
    F18 --> D18{"Exact capability declares promoted model dependency"}
    D18 -->|no| C18["Conservative supported baseline input"]
    D18 -->|yes| A18{"Artifact feature support q band current"}
    A18 -->|no| X18["Reject dependent capability or use separately supported fallback"]
    A18 -->|yes| P18["FOP-D01 Participant forecasts with confidence OOD"]
    P18 --> S18["FOP-D03 configured Simulator fidelity"]
    C18 --> S18
    S18 --> V18{"Finite reproducible supported distribution"}
    V18 -->|no| X18
    V18 -->|yes| E18["ExecutionForecast F P R X tails confidence"]
    E18 --> N18["Sizer and Risk consume; actual Account Inventory unchanged"]
    N18 --> T18["L4 FUNC-010 FUNC-013 FUNC-030"]
    X18 --> T18
```

| Contract field | Functional meaning |
|---|---|
| Input / validation | Point-in-time `FeatureSnapshot`, candidate/q, artifact support, feed fidelity, model/fidelity/config and explicit seed where stochastic |
| Processing / decision | Bounded inference then one configured Simulator; F0/F1 baseline may omit advanced models, F4 remains offline Research |
| Output / state effect | Forecasts and `ExecutionForecast`; model/Simulator state only, never actual Fill/Account/Inventory truth or permission |
| Failure / fallback | Missing/OOD/stale model blocks only dependent scope; supported conservative fallback carries its own validation envelope |
| Versions / consumers | Feature/model/formula/book/route/config/fidelity/seed; Simulator, Sizer, Risk, Atlas and Validation consume |
| Source / status | [Participants](../../06_MARKET_PARTICIPANTS.md), [Simulator](../../07_COUNTERFACTUAL_SIMULATOR.md); specified, model calibration/implementation not established |

<a id="arch-map-019"></a>
## 22. `ARCH-MAP-019` — Inventory, Reachability, Terminal and Sizing functions

```mermaid
flowchart LR
    F19["Unique actual fills reconciled balances and ReservationState"] --> I19["FOP-E01 Inventory reducer"]
    I19 --> C19["FOP-E02 reserved-adjusted Capital Reachability"]
    O19["Exact-valid Opportunity and preliminary safe candidate domain"] --> V19["FOP-E03 project post-action Terminal Viability"]
    C19 --> V19
    V19 --> G19{"Hard inventory class exit liquidity confidence valid"}
    G19 -->|no| R19["Typed no-feasible-terminal rejection"]
    G19 -->|yes| Q19["FOP-E04 evaluate deterministic q candidates"]
    Q19 --> S19{"Candidate belongs to exact ValidatedQSet and all gates pass"}
    S19 -->|no| R19
    S19 -->|yes| A19["FOP-E05 optional joint allocation over shared constraints"]
    A19 --> P19["Bounded size allocation proposal only"]
    P19 --> K19["Full Risk still required before Reservation"]
    K19 --> T19["L4 FUNC-011 FUNC-012 FUNC-030"]
    R19 --> T19
```

| Contract field | Functional meaning |
|---|---|
| Input / validation | Actual Inventory, available balance/book after claims, Graph/Atlas/exits, opportunity distributions and preliminary Risk-safe domain |
| Processing / decision | Reachability, projected terminal state, full candidate q curve and optional shared-resource allocation |
| Output / state effect | Inventory writer mutates only from actual facts; other stages emit viability/size/allocation proposals with no permission |
| Failure / fallback | Hard band/no exit/OOD/unsupported q/shared capacity yields rejection or q=0; `Q_validated` supremum is not membership proof |
| Versions / consumers | Account/Inventory/Reservation/Book/Graph/Atlas/model/capability/Risk config; full Risk and Reservations consume |
| Source / status | [Inventory/Capital](../../08_INVENTORY_AND_CAPITAL.md), [Sizing](../inventory-capital/06_POSITION_SIZING_VALIDATED_CAPACITY_AND_SEARCH.md); later Portfolio/Bridge scope remains capability-gated |

<a id="arch-map-020"></a>
## 23. `ARCH-MAP-020` — Risk, Reservation and Execution functions

```mermaid
flowchart LR
    P20["Bounded q proposal and immutable current snapshots"] --> R20["FOP-F01 full Risk assessment"]
    R20 --> D20{"RiskDecision semantic action bounds TTL current"}
    D20 -->|reject halt recovery-only for ordinary new risk| N20["No new-risk reservation or Submit"]
    D20 -->|bounded ordinary action| A20["FOP-F02 atomic balance book risk reservation"]
    A20 -->|conflict| N20
    A20 -->|committed| E20["FOP-F03 build immutable ExecutionPlan"]
    E20 --> C20{"Pre-send Book Graph Account capability Risk still compatible"}
    C20 -->|no| L20["No submit; release only proven remainder or reconcile"]
    C20 -->|yes| O20["Create quantized OrderIntent with stable CLOID"]
    O20 --> X20{"RunMode effect boundary"}
    X20 -->|Replay Paper Shadow| S20["Emulator or WouldSubmit; no production effect"]
    X20 -->|authorized MicroLive Live| T20["FOP-F04 Transport effect"]
    T20 --> Y20["Observed result returns as ordered event"]
    Y20 --> Z20["L4 FUNC-013 FUNC-014 FUNC-026"]
    N20 --> Z20
    L20 --> Z20
    S20 --> Z20
```

| Contract field | Functional meaning |
|---|---|
| Input / validation | Size proposal, immutable RiskSnapshot dependencies, exact capability/readiness and available shared resources |
| Processing / decision | Structured Risk action, atomic claims, immutable plan, pre-send T2 revalidation, intent/effect separation |
| Output / state effect | Risk/Reservation/Execution are separate writers; Transport performs mode-specific effect and returns observations |
| Failure / fallback | Hard reject, invalid `allowed/action`, missing open `RiskReservation` fields, conflict, expiry or stale state means no new-risk effect |
| Versions / consumers | Risk/account/inventory/reservation/book/graph/model/config/capability/plan/order; ordered reducers consume results |
| Source / status | [Risk](../../09_RISK_CONSTITUTION.md), [Execution](../../10_EXECUTION_STATE_MACHINE.md); ARCH-026/027 remain open and implementation unverified |

<a id="arch-map-021"></a>
## 24. `ARCH-MAP-021` — Partial fill, Recovery and Reconciliation functions

```mermaid
flowchart LR
    O21["Ordered FillEvent or ambiguous order result"] --> K21{"Observation proves an actual FillEvent"}
    K21 -->|yes| D21{"Stable FillId already accepted"}
    D21 -->|yes duplicate| X21["Idempotent no-op; no second lifecycle inventory reservation or accounting mutation"]
    D21 -->|no| L21["Account/Fill owner appends canonical unique FillLedger evidence"]
    L21 --> E21["FOP-F03 Execution Coordinator updates only its five-machine lifecycle"]
    L21 --> I21["FOP-E01 Inventory owner applies actual quantity fee and exposure delta"]
    L21 --> S21["FOP-F02 Reservation owner consumes used claim and retains unresolved remainder"]
    L21 -.-> A21["FOP-G01 Accounting consumes the attributed fact once"]
    E21 --> C21{"Owner snapshots committed and actual quantity supports safe current continuation"}
    I21 --> C21
    S21 --> C21
    C21 -->|yes| P21["New proposal then FOP-F01 Risk FOP-F02 Reservation and FOP-F03 immutable plan"]
    C21 -->|no| R21["FOP-F05 Recovery from current exposure"]
    K21 -->|possible send unresolved| U21["UNKNOWN; retain all affected claims"]
    U21 --> Q21["FOP-F06 query orders then fills then balances"]
    R21 --> Q21
    Q21 --> V21{"Reconciliation consistent"}
    V21 -->|no| H21["UNRESOLVED stop affected new risk and escalate"]
    V21 -->|yes| Y21["Route missing unique facts through their owners; release only proven remainder; reassess readiness"]
    Y21 --> T21["L4 FUNC-015 FUNC-016 FUNC-017 FUNC-018 FUNC-019"]
    X21 --> T21
    A21 --> T21
    H21 --> T21
```

| Contract field | Functional meaning |
|---|---|
| Input / validation | Actual unique fills/order states, current exposure, reservations, books/rules and exchange query evidence |
| Processing / decision | Account/Fill dedupe accepts each stable fill once; Execution, Inventory and Reservation then commit only their own families; continuation uses actual fills; Recovery and reconciliation retain canonical `orders -> fills -> balances` proof order |
| Output / state effect | FillLedger is owned by Account/Fill reducers; FOP-F03 owns only the five Execution machines; Inventory, Reservation, Recovery and Reconciliation retain distinct writers; Accounting consumes attributed facts |
| Failure / fallback | Duplicate fill is a complete mutation no-op; partial fill uses actual quantity; cancel race still applies a new fill; timeout is `UNKNOWN`; no blind resend or unproved release |
| Versions / consumers | Fill/order/account/execution/inventory/reservation/recovery/reconciliation/plan and accounting-entry versions; Risk/Ops consume immutable snapshots |
| Source / status | [Execution](../../10_EXECUTION_STATE_MACHINE.md), [partial fills](../execution/07_PARTIAL_FILLS_DUST_AND_INTERMEDIATE_BUFFERS.md); five machines preserved, tests absent |

<a id="arch-map-022"></a>
## 25. `ARCH-MAP-022` — Accounting functions and economic truth

```mermaid
flowchart LR
    F22["Unique actual FillLedger entries and actual fees"] --> C22["FOP-G01 classify action identity"]
    N22["Deposit withdrawal external transfer"] --> A22["Account and Inventory owners apply proven asset fact"]
    A22 --> CF22["Capital-flow record outside Strategy Recovery Rebalance Bridge trading PnL"]
    CF22 --> E22["QF-107 external-flow adjustment for balance equity and MTM reconciliation; never alpha"]
    M22["Point-in-time valuation event plus held quantity"] --> MT22["QF-107 InventoryMTM record net of identified ExternalFlow; no quantity mutation"]
    C22 --> B22{"Disjoint bucket"}
    B22 -->|Strategy| S22["Strategy record"]
    B22 -->|Recovery Rebalance Bridge| R22["Named action record"]
    S22 --> G22["QF-106 global economic close; QF-108 strategy subtotal only in its declared scope"]
    R22 --> G22
    MT22 --> G22
    E22 --> Q22["Account equity and capital-flow reconciliation outside PnL components"]
    G22 --> D22{"Stable accounting entry already applied"}
    Q22 --> D22
    D22 -->|yes| X22["Idempotent no-op or reconciliation"]
    D22 -->|no| P22["Persist Accounting record with actual versus expected provenance"]
    P22 --> T22["L4 FUNC-020 FUNC-027"]
    X22 --> T22
```

| Contract field | Functional meaning |
|---|---|
| Input / validation | Reconciled fills/fees, action identity, external capital flows and point-in-time valuations with stable provenance |
| Processing / decision | Exact-once classification into disjoint trading buckets; QF-107 removes identified external flows from valuation change; QF-106 closes global economics and QF-108 remains its source-scoped strategy subtotal |
| Output / state effect | Accounting alone writes accounting records; Account/Inventory alone write quantities; prediction never becomes realized truth |
| Failure / fallback | Duplicate/conflicting entry opens reconciliation; deposit/withdrawal/transfer affects holdings/equity but never StrategyPnL; MTM changes value but never units; each economic fact is counted once |
| Versions / consumers | Action/entry/fill/account/inventory/valuation/Formula versions; Ops/Validation/research consume read-only |
| Source / status | [Accounting deep spec](../inventory-capital/10_ECONOMIC_PNL_ACCOUNTING_AND_CAPITAL_EFFICIENCY.md), [Data non-trade flows](../../11_DATA_CONTRACTS.md#non-trade-balance-changes-and-valuation); serialized record schema remains Data-owned/open |

<a id="arch-map-023"></a>
## 26. `ARCH-MAP-023` — Recorder, Replay and DecisionTrace functions

```mermaid
flowchart LR
    E23["Ordered RAW outcomes canonical transitions and P0 evidence"] --> H23["FOP-A07 bounded Recorder handoff"]
    H23 --> P23{"Priority and capacity"}
    P23 -->|P3 then P2 degradation| Q23["Explicit drops gaps and quality state"]
    P23 -->|P0 integrity threatened| S23["RecorderHealth stops new risk; safety paths remain"]
    P23 -->|accepted| W23["C4 write flush checksum rotate journal chunks"]
    W23 --> D23["Closed Dataset and RunManifest"]
    D23 --> R23["FOP-A08 isolated Replay ingress ReplayClock C0 state"]
    R23 --> X23["ReplayTransport emulator or disabled effects"]
    X23 --> C23["Canonical reducers produce DecisionTrace and state hashes"]
    C23 --> V23{"Repeat with same manifest and seed"}
    V23 -->|different| F23["Report first divergence; evidence invalid"]
    V23 -->|same| O23["Deterministic Replay evidence only"]
    O23 --> T23["L4 FUNC-021 FUNC-022 FUNC-025 FUNC-028"]
    Q23 --> T23
    S23 --> T23
    F23 --> T23
```

| Contract field | Functional meaning |
|---|---|
| Input / validation | Assigned ordered evidence, criticality class and complete point-in-time run identities |
| Processing / decision | Bounded enqueue versus background persistence/durability, manifest closure, isolated Replay with explicit Clock/RNG |
| Output / state effect | Recorder writes evidence state; Replay mutates only Replay-owned state and emits `DecisionTrace`/report |
| Failure / fallback | No silent loss/completeness claim; P0 threat stops new risk; sequence-before-durability crash stays explicit; Replay never calls Live Transport |
| Versions / consumers | Capture/schema/chunk/dataset/run/config/model/formula/seed; Validation/audit consume, Live admits only separately promoted artifacts |
| Source / status | [Recorder/Replay](../../12_RECORDER_AND_REPLAY.md), [priority](../recorder-replay/03_PRIORITY_BACKPRESSURE_AND_DATA_QUALITY.md); ARCH-019 durability implementation unproved |

<a id="arch-map-024"></a>
## 27. `ARCH-MAP-024` — Capability, Validation and Deployment functions

```mermaid
flowchart LR
    E24["Immutable EvidenceIds including negative outcomes"] --> V24["Validation owner exact-scope maturity assessment; no FOP identity assigned"]
    V24 --> D24{"Required maturity and dependencies earned"}
    D24 -->|no| N24["No promotion; retain restriction or demotion"]
    D24 -->|yes| H24["Separate human approval"]
    H24 --> C24["FOP-G02 signed CapabilityManifest"]
    O24["FOP-G03 Operations Health observes alerts incidents and permitted runbooks only"] -->|health evidence; no maturity promotion| P24
    B24["Verified digest config license host and one owner"] --> P24["FOP-G05 botctl preflight startup sync reconcile"]
    P24 --> R24{"Current readiness established"}
    C24 --> I24{"Runtime authority intersection"}
    R24 --> I24
    L24["License and release scope"] --> I24
    K24["Current RiskDecision"] --> I24
    I24 -->|all exact operands valid| A24["Execution may consider bounded intent"]
    I24 -->|any absent stale or broader request| N24
    A24 --> T24["L4 FUNC-023 FUNC-024 FUNC-032"]
    N24 --> T24
```

| Contract field | Functional meaning |
|---|---|
| Input / validation | Immutable evidence, exact capability tuple, verified artifact/config/license/host, exclusive owner and reconciled runtime state |
| Processing / decision | Validation evaluates exact-scope M0–M5 evidence; human approval is separate; Capability signs the approved manifest; Operations supplies health/incident evidence only; Deployment proves lifecycle/readiness before the seven-way runtime intersection |
| Output / state effect | Validation owns evidence disposition, Capability owns promoted scope, Operations owns alerts/incidents/runbooks and Deployment owns lifecycle state; none independently grants Risk permission or directly submits |
| Failure / fallback | Missing/stale evidence, license, ownership or reconciliation blocks new risk; cancel/Recovery/Reconciliation/read access remain per policy |
| Versions / consumers | Evidence/manifest/build/config/license/infra/readiness/Risk versions; Deployment/Risk/Execution/Ops consume |
| Source / status | [Validation](../../16_VALIDATION_MATRIX.md), [Deployment](../../14_DEPLOYMENT_AND_DOCKER.md); documentation specified, approval/implementation/capital absent |

## 28. Detailed operation navigation contract

The 46 `FOP-*` operations were assessed against branch complexity, canonical mutation,
version/staleness, authorization, shared-resource claims, asynchronous effects, uncertainty,
numerical failure and determinism. Thirteen operations need a dedicated map; the other 33 remain
fully navigable through their parent `ARCH-MAP-015..024` and complete FOP contract row in the
Prompt 2 report. Selection does not imply implementation.

<a id="arch-map-025"></a>
## 29. `ARCH-MAP-025` — FOP-A06 Ordered Event Coordinator commit decision

Parent: [`ARCH-MAP-015`](#arch-map-015).

```mermaid
flowchart TD
    I25["Input EngineInputEvent TimerEvent or worker candidate with identity sequence versions deadline"] --> V25{"Schema identity sequence and run context valid"}
    V25 -->|no| R25["Typed input rejection or quarantine; no domain mutation"]
    V25 -->|yes| W25{"Worker candidate"}
    W25 -->|yes| C25{"Captured versions generation and deadline still current"}
    C25 -->|no| S25["Discard or explicitly revalidate stale result"]
    C25 -->|yes| D25["Deterministic dispatch to named single-owner reducer"]
    W25 -->|no| D25
    D25 --> P25["Pure reducer computes NewState and EffectRequests"]
    P25 --> G25{"Owner invariants pass"}
    G25 -->|no| X25["Typed invariant failure; retain prior state and escalate scope"]
    G25 -->|yes| O25["C0 owner atomically commits version and immutable snapshot"]
    O25 --> E25["Effects execute asynchronously; observations re-enter as ordered events"]
    E25 --> T25["Test FUNC-002 025 031: completion order never changes canonical transition"]
    R25 --> T25
    S25 --> T25
    X25 --> T25
    T25 --> Z25["ARCH-009 012 direct; ARCH-016 upstream ingress context only; QF N/A"]
```

| Contract field | Detailed operation contract |
|---|---|
| Parent / status | [`ARCH-MAP-015`](#arch-map-015); `FOP-A06`; documented operation, no verified Rust symbol |
| Input / preconditions | typed event or immutable result; run identity, canonical sequence, captured dependency versions and deadline |
| Processing | validate envelope, deterministically dispatch, run pure owner reducer, verify invariants, atomically publish |
| Typed outputs / rejection | committed version/snapshot/effect requests, or invalid/stale/invariant rejection with prior state retained |
| Canonical owner | ordered C0 coordinates; only the named domain owner mutates its state |
| Exceptional / recovery | stale result discards or explicitly revalidates; effect completion returns as a new event, never a callback commit |
| Versions / freshness | capture cursor, run context, input state/generation, deadline and new state version |
| Related contracts | `ARCH-009`, `ARCH-012`; `ARCH-016` is indirect upstream ingress context and remains OPEN; `FUNC-002`, `FUNC-025`, `FUNC-031`; QF not applicable |
| Acceptance | permute worker completion and timers: canonical transition sequence/hash remains equal; invalid/stale input causes no mutation |

<a id="arch-map-026"></a>
## 30. `ARCH-MAP-026` — FOP-A07 Recorder priority, persistence and durability

Parent: [`ARCH-MAP-023`](#arch-map-023).

```mermaid
flowchart TD
    I26["Input RAW canonical execution and decision evidence with P0 P1 P2 P3 class and sequence"] --> B26{"Bounded handoff accepts evidence"}
    B26 -->|no P3 then P2 pressure| L26["Explicit drop sample or degrade; counters and quality gap"]
    B26 -->|P0 integrity threatened| H26["Critical RecorderHealth; stop new risk; preserve safety paths"]
    B26 -->|yes| Q26["Priority queue preserves evidence identity not Core order"]
    Q26 --> W26["C4 serialize write checksum flush rotate journal or chunk"]
    W26 --> P26{"Declared persistence and integrity evidence valid"}
    P26 -->|no| G26["Incomplete or corrupt region; never claim completeness; restart reconciliation"]
    P26 -->|yes| O26["Recorder owner commits chunk journal quality and manifest evidence"]
    O26 --> T26["Test slow full corrupt disk saturation and crash boundary"]
    L26 --> T26
    H26 --> T26
    G26 --> T26
    T26 --> A26["Expected FUNC-021 028: bounded Core and no silent P0 loss"]
    A26 --> Z26["ARCH-001 018 019 020 021; QF N/A; ARCH-019 physical durability remains open"]
```

| Contract field | Detailed operation contract |
|---|---|
| Parent / status | [`ARCH-MAP-023`](#arch-map-023); `FOP-A07`; documented operation, persistence implementation unverified |
| Input / preconditions | ordered evidence identity, P0–P3 class, bounded queue policy, available Recorder health/capacity |
| Processing | admit, prioritize storage work, serialize, checksum, persist/rotate and publish quality/manifest evidence |
| Typed outputs / rejection | chunk/journal/quality/health evidence; explicit drop/gap/incomplete/corrupt result, never false completeness |
| Canonical owner | Recorder alone owns Recorder/chunk/quality state; priority never reorders Core economic application |
| Exceptional / recovery | P0 threat stops new risk; crash/corruption invokes incomplete-evidence and restart/reconciliation boundary |
| Versions / freshness | `recorder_seq`, journal/chunk/schema/checksum/priority policy and RunManifest identities |
| Related contracts | `ARCH-001`, `ARCH-018`, `ARCH-019`, `ARCH-020`, `ARCH-021`; `FUNC-021`, `FUNC-028`; QF not applicable |
| Acceptance | slow/full/corrupt disk, saturation and crash injection: Core stays bounded, P0 failure is explicit, gaps/counters are accurate |

<a id="arch-map-027"></a>
## 31. `ARCH-MAP-027` — FOP-A08 Replay reconstruction and determinism

Parent: [`ARCH-MAP-023`](#arch-map-023).

```mermaid
flowchart TD
    I27["Input Dataset RunManifest artifacts config formulas seed and declared Replay mode"] --> V27{"Manifest identities resolvable and evidence quality supports requested semantics"}
    V27 -->|no| R27["Typed non-reproducible or invalid-for-replay result"]
    V27 -->|yes| C27["Create isolated Replay Clock RNG C0 and domain state"]
    C27 --> F27["Feed ascending recorder_seq and deterministic TimerEvents"]
    F27 --> E27["Shared Core reducers Risk Execution Recovery Inventory Reservations"]
    E27 --> X27["ReplayTransport emulator or disabled effect; never Live Transport"]
    X27 --> D27["Emit DecisionTrace periodic StateHashes and ReplayReport"]
    D27 --> P27{"Repeated identical manifest and seed match transitions and hashes"}
    P27 -->|no| M27["Report first divergent recorder_seq and invalidate equivalence"]
    P27 -->|yes| O27["Deterministic Replay evidence only; no Live state or authority"]
    O27 --> T27["Test FUNC-022 025: isolated state and exact repeated trace"]
    R27 --> T27
    M27 --> T27
    T27 --> Z27["ARCH-003 009 018 021; QF N/A for Replay-specific logic; shared FormulaVersion unchanged"]
```

| Contract field | Detailed operation contract |
|---|---|
| Parent / status | [`ARCH-MAP-023`](#arch-map-023); `FOP-A08`; documented operation, runtime determinism unverified |
| Input / preconditions | closed dataset, complete RunManifest, resolvable schemas/config/models/formulas, explicit seed and replay mode |
| Processing | instantiate isolated runtime, replay ordered receive evidence/timers, use same Core semantics and mode-correct transport |
| Typed outputs / rejection | Replay-only states, DecisionTrace, hashes/report, or non-reproducible/quality/divergence failure |
| Canonical owner | Replay has its own C0 and state owners; it cannot mutate operational Live state |
| Exceptional / recovery | missing identity or unsupported evidence quality rejects; divergence is located, classified and never waived silently |
| Versions / freshness | dataset/run/build/schema/config/model/FormulaVersion/seed/ReplayClock and state hashes |
| Related contracts | `ARCH-003`, `ARCH-009`, `ARCH-018`, `ARCH-021`; `FUNC-022`, `FUNC-025`; QF N/A for Replay-specific logic, while shared QF semantics remain unchanged |
| Acceptance | repeat identical manifest/seed and compare transitions, RiskDecisions, intents, final state and hashes; Live remains unchanged |

<a id="arch-map-028"></a>
## 32. `ARCH-MAP-028` — FOP-B01 Book reducer and readiness publication

Parent: [`ARCH-MAP-015`](#arch-map-015).

```mermaid
flowchart TD
    I28["Input ordered typed market event with source cursor metadata and current BookVersion"] --> V28{"Event identity schema market and metadata compatible"}
    V28 -->|no| R28["Typed reject; retain prior BookState; affected market non-ready if required"]
    V28 -->|yes| D28{"Duplicate gap reconnect snapshot or delta"}
    D28 -->|duplicate| N28["Idempotent no-op plus evidence"]
    D28 -->|gap or invalid delta| G28["Invalidate market readiness and request snapshot resync"]
    D28 -->|snapshot or contiguous delta| P28["Single Book owner applies deterministic reducer"]
    P28 --> K28{"Ordered levels positive coherent non-crossed and source-current"}
    K28 -->|no| G28
    K28 -->|yes| O28["Atomically publish new BookVersion and immutable BookSnapshot"]
    O28 --> F28{"Fresh and BOOK_VALID for consumer envelope"}
    F28 -->|no| S28["Snapshot visible as non-tradable; no route admission"]
    F28 -->|yes| A28["Trigger affected routes features opportunity and Risk consumers"]
    A28 --> T28["Test FUNC-001 004 008: valid update mutates once; gap never tradable"]
    R28 --> T28
    N28 --> T28
    G28 --> T28
    S28 --> T28
    T28 --> Z28["ARCH-009 013 015 017; QF-001–013 consume only valid snapshot"]
```

| Contract field | Detailed operation contract |
|---|---|
| Parent / status | [`ARCH-MAP-015`](#arch-map-015); `FOP-B01`; documented operation, reducer implementation unverified |
| Input / preconditions | ordered typed event, unique identity/source cursor, compatible metadata and prior BookVersion |
| Processing | dedupe, apply snapshot/contiguous delta, validate levels/BBO/order/source continuity, publish atomically |
| Typed outputs / rejection | immutable BookSnapshot/readiness change or duplicate/reject/gap/resync result |
| Canonical owner | Book Engine is the sole BookState writer per market/run |
| Exceptional / recovery | gap, reconnect or invalid/crossed book makes the market non-ready until valid snapshot/resync restoration |
| Versions / freshness | source cursor/connection, MetadataVersion, BookVersion, capture/receive time and consumer freshness envelope |
| Related contracts | `ARCH-009`, `ARCH-013`, `ARCH-015`, `ARCH-017`; `FUNC-001`, `FUNC-004`, `FUNC-008`; QF-001–013 are downstream only |
| Acceptance | duplicates are no-op; valid snapshot/delta mutates once; invalid/gap/stale/connected-only state cannot authorize route use |

<a id="arch-map-029"></a>
## 33. `ARCH-MAP-029` — FOP-B05 Graph generation atomic publication

Parent: [`ARCH-MAP-016`](#arch-map-016).

```mermaid
flowchart TD
    I29["Input coherent MetadataState asset locations prior GraphVersion and change class"] --> C29{"Topology or precision change"}
    C29 -->|fee only| F29["Invalidate economic caches only; no topology generation"]
    C29 -->|yes| B29["Build directed Graph candidate off-side from captured MetadataVersion"]
    B29 --> R29["Deterministically enumerate RouteDefinitions and comparator dependencies"]
    R29 --> X29["Build pair_to_routes forward reverse generation"]
    X29 --> V29{"Topology routes index complete bidirectional and version-compatible"}
    V29 -->|no| H29["Withhold candidate; retain prior published generation"]
    V29 -->|yes| S29{"Captured Metadata Graph generation still current at commit"}
    S29 -->|no| D29["Discard stale candidate or explicitly rebuild"]
    S29 -->|yes| O29["Sole Graph Route owner atomically publishes immutable generation"]
    O29 --> A29["Old readers finish on old generation; new readers use new generation only"]
    A29 --> T29["Test FUNC-005 029 031: no mixed generation and stale result never commits"]
    F29 --> T29
    H29 --> T29
    D29 --> T29
    T29 --> Z29["ARCH-009 022; QF N/A until economic evaluation"]
```

| Contract field | Detailed operation contract |
|---|---|
| Parent / status | [`ARCH-MAP-016`](#arch-map-016); `FOP-B05`; documented operation, atomic implementation unverified |
| Input / preconditions | coherent MetadataState/asset locations, prior generation and material change classification |
| Processing | build directed topology, definitions and reverse index off-side; verify forward/reverse completeness and currentness |
| Typed outputs / rejection | one immutable Graph/Route/index generation, fee-only invalidation, or withheld/stale/invalid candidate |
| Canonical owner | Graph/Route generation has one logical publisher; workers return candidates only |
| Exceptional / recovery | prior generation remains readable; disabled/invalid dependency deactivates affected conversions before selection |
| Versions / freshness | MetadataVersion, GraphVersion, RouteVersion and index generation captured at build and checked at commit |
| Related contracts | `ARCH-009`, `ARCH-022`; `FUNC-005`, `FUNC-029`, `FUNC-031`; QF not used structurally |
| Acceptance | verify deterministic forward/reverse equality, comparator inclusion, atomic switch, fee-only no rebuild and stale completion rejection |

<a id="arch-map-030"></a>
## 34. `ARCH-MAP-030` — FOP-C02 NetConvert exact economic computation

Parent: [`ARCH-MAP-017`](#arch-map-017).

```mermaid
flowchart TD
    I30["Input A B q directed side protected immutable L2 fee precision minimum and FormulaVersion"] --> V30{"Units q side books rules and versions valid"}
    V30 -->|no| R30["Typed invalid-input or incompatible-version non-value"]
    V30 -->|BaseToQuote| S30["QF-009 walk ordered bids within protection"]
    V30 -->|QuoteToBase| B30["QF-010 walk ordered asks within protection"]
    S30 --> D30{"Required fill depth available with explicit residual"}
    B30 --> D30
    D30 -->|no| X30["Typed insufficient-depth or partial-policy rejection; never extrapolate"]
    D30 -->|yes| G30["GrossConvert with consumed levels fill and residual evidence"]
    G30 --> F30["QF-014 015 apply point-in-time fee or rebate in explicit debit asset"]
    F30 --> Q30["QF-007 008 016 quantize once and enforce minimum or legal price quantity"]
    Q30 --> N30{"Finite exact units no overflow and all asset deltas represented"}
    N30 -->|no| E30["Typed numeric precision minimum or debit-asset failure"]
    N30 -->|yes| O30["Pure NetConvert result: net B plus fills residual levels fees and asset deltas"]
    O30 --> T30["Test FUNC-006 008 009: golden side depth fee rebate rounding vectors"]
    R30 --> T30
    X30 --> T30
    E30 --> T30
    T30 --> Z30["ARCH-007 014; QF-007–010 014–016; no canonical state mutation"]
```

| Contract field | Detailed operation contract |
|---|---|
| Parent / status | [`ARCH-MAP-017`](#arch-map-017); `FOP-C02`; documented pure operation, implementation parity unverified |
| Input / preconditions | typed asset units/q/side, protected coherent full L2, current fee/precision/minimum rules and FormulaVersion |
| Processing | side-correct book walk, explicit fill/residual, gross conversion, fee/rebate debit, one legal quantization/minimum check |
| Typed outputs / rejection | net B plus complete physical asset deltas/evidence, or typed invalid/depth/fee/precision/minimum/numeric non-value |
| Canonical owner | Formula owns QF semantics; operation is pure and mutates no Book, Inventory, Risk or order state |
| Exceptional / recovery | no midpoint, missing-fee default, depth extrapolation or silent zero; consumers may reject or use an explicitly allowed partial policy |
| Versions / freshness | Book/Metadata/Fee/Precision/Formula/q/protection and point-in-time valuation identities where cross-asset value is required |
| Related contracts | `ARCH-007`, `ARCH-014`; `FUNC-006`, `FUNC-008`, `FUNC-009`; QF-007–010 and QF-014–016 |
| Acceptance | deterministic golden vectors cover both directions, zero/partial/full depth, third-asset fee, rebate, rounding/minimum and sequential legs |

<a id="arch-map-031"></a>
## 35. `ARCH-MAP-031` — FOP-E04 Position Sizer validated-set search

Parent: [`ARCH-MAP-019`](#arch-map-019).

```mermaid
flowchart TD
    I31["Input exact opportunity curves support capacities terminal result and preliminary Risk-safe domain"] --> V31{"Captured state model capability Formula and resource versions coherent"}
    V31 -->|no| R31["Typed stale or unsupported sizing result; no proposal"]
    V31 -->|yes| G31["QF-077 evaluate calibrated deterministic candidate grid"]
    G31 --> C31["For each exact q recompute NetConvert EV RAEV tail completion impact inventory and shared demand"]
    C31 --> F31{"q is an exact member of ValidatedQSet and passes QF-027 073 074 076 plus all gates"}
    F31 -->|no| N31["Record candidate and structured rejection; a smaller q is not assumed valid"]
    F31 -->|yes| Y31["Record feasible candidate objective and complete evidence curve"]
    N31 --> M31{"Candidates remain"}
    Y31 --> M31
    M31 -->|yes| C31
    M31 -->|no and none feasible| Z31["Return q star equals zero and no action proposal"]
    M31 -->|no with feasible region| L31["Refine locally between neighboring sizes then re-run every exact gate"]
    L31 --> S31{"Captured versions still current and winner feasible"}
    S31 -->|no| R31
    S31 -->|yes| O31["Bounded q proposal and full curve only; full Risk still required"]
    O31 --> T31["Test FUNC-011 012 030 031: holes preserved; small exhaustive search agrees"]
    Z31 --> T31
    R31 --> T31
    T31 --> A31["ARCH-009 023 024 025; QF-027 073–077; no permission or Reservation mutation"]
```

| Contract field | Detailed operation contract |
|---|---|
| Parent / status | [`ARCH-MAP-019`](#arch-map-019); `FOP-E04`; documented operation, grid/calibration/implementation unverified |
| Input / preconditions | viable candidate, exact curves/distributions/support, actual available capacities, Terminal result and preliminary safe domain |
| Processing | QF-077 grid, exact per-q recomputation/gates, full curve persistence, local refinement and final currentness check |
| Typed outputs / rejection | bounded q/curve proposal, `q*=0`, or stale/unsupported/no-feasible structured rejection |
| Canonical owner | Sizer owns proposal evidence only; it cannot mutate Risk, Reservation, Inventory or Execution state |
| Exceptional / recovery | holes/non-monotonicity preserved; no `q <= Q_validated` shortcut; stale worker result discards/recomputes |
| Versions / freshness | q/state/Book/Graph/account/inventory/reservation/model/capability/Formula/Risk-config identities |
| Related contracts | `ARCH-009`, `ARCH-023`, `ARCH-024`, `ARCH-025`; `FUNC-011`, `FUNC-012`, `FUNC-030`, `FUNC-031`; QF-027, QF-073–077 |
| Acceptance | compare small grids with exhaustive search, include holes/boundaries/OOD/shared capacity and prove proposal never creates permission |

<a id="arch-map-032"></a>
## 36. `ARCH-MAP-032` — FOP-F01 Risk snapshot and action decision

Parent: [`ARCH-MAP-020`](#arch-map-020).

```mermaid
flowchart TD
    I32["Input one immutable RiskSnapshot plus action class and optional bounded q proposal"] --> V32{"All referenced market account inventory reservation feature model infra config versions resolve coherently"}
    V32 -->|no| R32["Typed stale incompatible or unknown-safety rejection; no new risk"]
    V32 -->|yes| P32["Preliminary gates: data health account consistency resources hard inventory capability"]
    P32 --> H32{"Hard preliminary failure"}
    H32 -->|yes| J32["Risk action REJECT or scoped HALT with reasons"]
    H32 -->|no| F32["Full gates at exact q: liquidity tail model support capital terminal inventory and policy"]
    F32 --> D32{"Canonical action and bounds"}
    D32 -->|ordinary allow| A32["ALLOW or ALLOW_REDUCED_SIZE with max size price limits TTL and evidence"]
    D32 -->|recovery only| Y32["ALLOW_RECOVERY_ONLY; separate Recovery context required"]
    D32 -->|reject halt| J32
    A32 --> C32{"allowed and action pair compatible under resolved ARCH-026 contract"}
    Y32 --> C32
    C32 -->|no or unresolved| R32
    C32 -->|yes| O32["Risk owner commits immutable RiskDecision; no transport effect"]
    O32 --> T32["T1 reservation then T2 pre-send and T3 T4 T5 revalidation still required"]
    T32 --> E32["Test FUNC-003 013 030: positive economics cannot override hard reject"]
    J32 --> E32
    R32 --> E32
    E32 --> Z32["ARCH-006 009 025 026; relevant QF-056–063 064–078; exact mapping remains open"]
```

| Contract field | Detailed operation contract |
|---|---|
| Parent / status | [`ARCH-MAP-020`](#arch-map-020); `FOP-F01`; documented operation, ARCH-026 mapping and implementation unverified |
| Input / preconditions | one immutable RiskSnapshot, exact action class/q where applicable, current capability/readiness and resolvable dependencies |
| Processing | preliminary fail-fast gates, full exact-q constitutional checks, canonical action/bounds/reasons and compatibility validation |
| Typed outputs / rejection | immutable RiskDecision with action/bounds/TTL/reasons, or typed stale/unknown/hard-reject/halt result |
| Canonical owner | Risk alone owns permission state; Opportunity/Simulator/Sizer cannot override it and Risk performs no external effect |
| Exceptional / recovery | recovery-only needs separate proven context; incompatible/unresolved `allowed/action` fails closed; later checkpoints may invalidate |
| Versions / freshness | RiskSnapshot IDs, risk config, capability, model/support, infra and calibrated TTL; material change invalidates inside TTL |
| Related contracts | `ARCH-006`, `ARCH-009`, `ARCH-025`, `ARCH-026`; `FUNC-003`, `FUNC-013`, `FUNC-030`; QF-056–063 and QF-064–078 as applicable |
| Acceptance | favourable economics plus hard breach yields rejection/no Reservation/effect; stale/mixed snapshot and invalid action pair fail closed |

<a id="arch-map-033"></a>
## 37. `ARCH-MAP-033` — FOP-F02 atomic Reservation lifecycle

Parent: [`ARCH-MAP-020`](#arch-map-020).

```mermaid
flowchart TD
    I33["Input compatible current RiskDecision plus requested balance book and Risk capacity set"] --> V33{"Decision action TTL plan basis account book config and capability current"}
    V33 -->|no| R33["Typed stale incompatible or unauthorized reservation rejection"]
    V33 -->|yes| A33["Single Reservation owner derives QF-073 balance and QF-074 shared book availability"]
    A33 --> C33{"All requested capacity classes available in one current version"}
    C33 -->|no| F33["Atomic conflict; commit nothing and return structured reason"]
    C33 -->|yes| K33["Commit complete claim set and increment ReservationState version"]
    K33 --> O33["Emit ReservationCreated evidence; Execution may construct immutable plan"]
    O33 --> L33{"Later lifecycle evidence"}
    L33 -->|actual unique fill| U33["Convert used portion to actual exposure; keep live remainder claimed"]
    L33 -->|cancel requested timeout or UNKNOWN| H33["Retain all affected claims; query and reconcile"]
    L33 -->|terminal reconciled| P33["Release only proven unused remainder idempotently"]
    U33 --> T33["Test FUNC-012 015 017: no double claim and actual-fill accounting"]
    H33 --> T33
    P33 --> T33
    R33 --> T33
    F33 --> T33
    T33 --> Z33["ARCH-006 009 027; QF-073 074; exact RiskReservation fields remain open"]
```

| Contract field | Detailed operation contract |
|---|---|
| Parent / status | [`ARCH-MAP-020`](#arch-map-020); `FOP-F02`; documented operation, ARCH-027 field schema unverified/open |
| Input / preconditions | compatible current RiskDecision and one requested set of balance/book/Risk/API capacities in known units |
| Processing | derive current available capacity, check every class against one version, atomically commit all or none, journal lifecycle |
| Typed outputs / rejection | ReservationState/version/created event, or stale/authorization/capacity-conflict rejection with no partial claim |
| Canonical owner | Reservation Engine alone writes claims; Sizer/Allocator/Risk/Execution are consumers/producers, not claim writers |
| Exceptional / recovery | UNKNOWN/cancel request retains claims; actual fills consume used portions; release waits for proven terminal reconciliation |
| Versions / freshness | account/book/Risk/config/capability/reservation lifecycle and execution identity; exact RiskReservation fields remain Data-owned/open |
| Related contracts | `ARCH-006`, `ARCH-009`, `ARCH-027`; `FUNC-012`, `FUNC-015`, `FUNC-017`; QF-073 and QF-074 |
| Acceptance | race two overlapping candidates: only one compatible atomic set commits; timeout/UNKNOWN retains; reconciled terminal release is idempotent |

<a id="arch-map-034"></a>
## 38. `ARCH-MAP-034` — FOP-F03 Execution Coordinator state transition

Parent: [`ARCH-MAP-020`](#arch-map-020).

```mermaid
flowchart TD
    I34["Input immutable ExecutionPlan or ordered order fill cancel timer reconciliation event"] --> V34{"Identity dedupe sequence plan Risk Reservation mode and dependency envelope valid"}
    V34 -->|no stale duplicate or incompatible| R34["No-op typed rejection revalidation or reconciliation evidence"]
    V34 -->|yes| M34["Dispatch to one of five owned machines: Engine Route Order Recovery Reconciliation"]
    M34 --> D34{"Ordered event class"}
    D34 -->|new plan or continuation| P34["Validate current Risk claims and pre-send envelope; create immutable intent/effect request"]
    D34 -->|ACK status cancel timer| S34["Transition only on proven semantics; ACK is not fill and cancel request is not terminal"]
    D34 -->|accepted unique FillLedger fact| F34["Transition Execution lifecycle only; emit owner-specific update commands or events"]
    D34 -->|timeout possible send| U34["Enter UNKNOWN or pending resolution; retain claims and request query/reconciliation"]
    F34 --> W34["Inventory and Reservation owners commit their actual delta and claim updates"]
    W34 --> C34{"Current owner snapshots and actual quantity permit next leg"}
    C34 -->|yes| N34["Create new continuation proposal; re-run Risk Reservation and plan version"]
    C34 -->|no| Y34["Signal RECOVERY_REQUIRED from actual exposure"]
    P34 --> O34["Coordinator commits Execution-family transition and emits authorized effect request"]
    S34 --> O34
    U34 --> O34
    N34 --> O34
    Y34 --> O34
    O34 --> T34["Test FUNC-003 014–018 026: intent ACK fill cancel and UNKNOWN remain distinct"]
    R34 --> T34
    T34 --> Z34["ARCH-009 012 026 027 028; QF N/A at coordinator; five machines preserved"]
```

| Contract field | Detailed operation contract |
|---|---|
| Parent / status | [`ARCH-MAP-020`](#arch-map-020); `FOP-F03`; documented operation, five-machine implementation unverified |
| Input / preconditions | authorized immutable plan or ordered typed event with stable identities, current dependencies and RunMode context |
| Processing | validate accepted FillLedger/ordered observations, dispatch to the exact machine, mutate only Execution lifecycle and derive owner-specific Inventory/Reservation, effect, revalidation, Recovery or Reconciliation requests |
| Typed outputs / rejection | Execution-family state/version, intent/effect request or typed no-op/stale/reject/UNKNOWN/recovery signal |
| Canonical owner | Execution Coordinator is sole writer of its five-machine family; Account/Fill owns FillLedger, Inventory owns exposure and Reservation owns claims; callbacks/workers/Transport only return events |
| Exceptional / recovery | partial uses actual quantity; cancel race applies late fill; possible send enters UNKNOWN; unsafe continuation enters Recovery |
| Versions / freshness | plan/order/fill/reservation/Risk/account/book/graph/config/capability/mode and transition versions |
| Related contracts | `ARCH-009`, `ARCH-012`, `ARCH-026`, `ARCH-027`, `ARCH-028`; `FUNC-003`, `FUNC-014`–`FUNC-018`, `FUNC-026`; QF N/A at coordinator, while owner-consumed formulas remain unchanged |
| Acceptance | model/permutation tests prove five machines only, monotone terminal states, actual-fill continuation, no blind resend and no effect without current gates |

<a id="arch-map-035"></a>
## 39. `ARCH-MAP-035` — FOP-F04 Execution Transport effect and response

Parent: [`ARCH-MAP-020`](#arch-map-020).

```mermaid
flowchart TD
    I35["Input authorized effect request signed intent request identity and exact RunMode"] --> V35{"Plan Risk action bounds TTL Reservations capability and pre-send envelope current"}
    V35 -->|no| R35["No effect; typed local stale unauthorized or mode rejection"]
    V35 -->|yes| M35{"RunMode transport"}
    M35 -->|Replay or Paper| E35["Emulator emits provenance-tagged Order and Fill events"]
    M35 -->|Shadow| W35["NullShadow emits WouldSubmit only; no account mutation"]
    M35 -->|authorized MicroLive or Live| X35["C3 submit cancel or query external effect"]
    X35 --> P35{"Transmission provably impossible before send"}
    P35 -->|yes| L35["Typed definite local failure; safe abort or new plan"]
    P35 -->|no or uncertain| S35["Persist possible send identity and await normalized observation"]
    S35 --> A35{"ACK status fill reject timeout or transport error"}
    A35 -->|timeout or ambiguous| U35["Possible effect UNKNOWN; retain claims and query/reconcile; no blind retry"]
    A35 -->|definitive observation| O35["Return typed ordered event; Transport mutates no canonical economic state"]
    E35 --> O35
    W35 --> O35
    O35 --> T35["Test FUNC-014 015 016 026: mode spy ACK-not-fill and lost-response paths"]
    R35 --> T35
    L35 --> T35
    U35 --> T35
    T35 --> Z35["ARCH-003 009 013 026 027; QF N/A; external API details remain revalidation-gated"]
```

| Contract field | Detailed operation contract |
|---|---|
| Parent / status | [`ARCH-MAP-020`](#arch-map-020); `FOP-F04`; documented interface, external implementation/API semantics unverified |
| Input / preconditions | authorized current effect request, signed immutable intent, stable request identity and exact mode transport |
| Processing | defense-in-depth gate, mode dispatch, submit/cancel/query effect, normalize response as an ordered observation |
| Typed outputs / rejection | WouldSubmit/emulated/real ACK-status-fill-reject-error event, local no-effect failure, or ambiguous possible-send result |
| Canonical owner | Transport owns connection/effect mechanics only; ordered reducers own all canonical order/fill/account state |
| Exceptional / recovery | possible send/timeout becomes UNKNOWN, retains claims and queries/reconciles; only proven pre-send failure permits safe abort |
| Versions / freshness | request/intent/plan/Risk TTL/reservation/account/book/capability/config/transport/mode identities |
| Related contracts | `ARCH-003`, `ARCH-009`, `ARCH-013`, `ARCH-026`, `ARCH-027`; `FUNC-014`, `FUNC-015`, `FUNC-016`, `FUNC-026`; QF not applicable |
| Acceptance | transport spy proves Replay/Shadow no production effect; ACK never fills; lost/duplicate/out-of-order responses preserve safe UNKNOWN semantics |

<a id="arch-map-036"></a>
## 40. `ARCH-MAP-036` — FOP-F05 Recovery planning and bounded execution

Parent: [`ARCH-MAP-021`](#arch-map-021).

```mermaid
flowchart TD
    I36["Input actual or potentially actual exposure vector current books graph inventory claims and Recovery policy"] --> K36{"Exposure and order truth sufficiently known"}
    K36 -->|no| Q36["Keep RECOVERY_REQUIRED and request reconciliation before sizing exit"]
    K36 -->|yes| P36["RECOVERY_PLANNING enumerate current permitted exits and splits; no original-route loyalty"]
    P36 --> E36["QF-079 compare after-portfolio value under freshness slippage notional attempt infra and Risk limits"]
    E36 --> D36{"A permitted Risk-reducing plan exists"}
    D36 -->|no| F36["RECOVERY_FAILED; retain conservative locks and escalate"]
    D36 -->|yes| R36["Atomically reserve exact recovery balance book and Risk capacity"]
    R36 --> V36{"Current exposure versions and pre-send envelope still valid"}
    V36 -->|no| P36
    V36 -->|yes| X36["RECOVERY_EXECUTING through normal OrderState and Transport"]
    X36 --> O36{"Actual fill terminal zero partial timeout or UNKNOWN"}
    O36 -->|unknown| Q36
    O36 -->|known| A36["Apply unique actual fills then RECOVERY_VERIFYING recomputes residual vector"]
    A36 --> C36{"Exposure within policy account consistent and claims reconciled"}
    C36 -->|yes| S36["RECOVERED; emit QF-080 loss and provenance then route reconciliation"]
    C36 -->|residual and limits remain| P36
    C36 -->|limits exhausted or unresolved| F36
    S36 --> T36["Test FUNC-017 018: current exposure drives each versioned plan; no blind retry"]
    Q36 --> T36
    F36 --> T36
    T36 --> Z36["ARCH-006 009 012 026 027 028; QF-079 080; actual fills only"]
```

| Contract field | Detailed operation contract |
|---|---|
| Parent / status | [`ARCH-MAP-021`](#arch-map-021); `FOP-F05`; documented operation, Recovery implementation/calibration unverified |
| Input / preconditions | proven or conservatively uncertain exposure vector, current Graph/Book/Inventory/claims, policy/attempt state and infrastructure |
| Processing | reconcile uncertainty, enumerate current exits/splits, apply QF-079 under Recovery Risk, reserve, execute, verify residual, iterate boundedly |
| Typed outputs / rejection | Recovery state/plan/effects/evidence, `RECOVERED`, `RECOVERY_FAILED`, or continued reconciliation/required state |
| Canonical owner | Recovery owns RecoveryState/proposals; Reservation, Execution, Inventory and Risk retain their own states/authority |
| Exceptional / recovery | partial/zero/timeout/UNKNOWN never blind-retries; refresh and replan from new actual exposure or fail/escalate at bounds |
| Versions / freshness | exposure/account/inventory/reservation/book/graph/Risk/policy/attempt/plan/order and infrastructure identities |
| Related contracts | `ARCH-006`, `ARCH-009`, `ARCH-012`, `ARCH-026`, `ARCH-027`, `ARCH-028`; `FUNC-017`, `FUNC-018`; QF-079 and QF-080 |
| Acceptance | partial/cancel/UNKNOWN/multi-asset/split exits use actual quantities, respect independent claims, exclude sunk-cost widening and stop at limits |

<a id="arch-map-037"></a>
## 41. `ARCH-MAP-037` — FOP-F06 Reconciliation proof and readiness

Parent: [`ARCH-MAP-021`](#arch-map-021).

```mermaid
flowchart TD
    I37["Input startup restart UNKNOWN mismatch or reconnect scope plus checkpoint journal and external observations"] --> F37["RECONCILE_REQUESTED freeze affected new risk and retain claims"]
    F37 --> Q37["FETCHING obtain current orders status fills balances and local ledgers"]
    Q37 --> V37{"Sufficient provenance and snapshot scope available before timeout"}
    V37 -->|no| U37["UNRESOLVED; preserve evidence claims and escalate"]
    V37 -->|yes| C37["COMPARING match CLOID OID dedupe fills then compute balances exposure and claim differences"]
    C37 --> O37["RESOLVING apply missing unique fills and proven status through canonical owners"]
    O37 --> B37["Recompute actual Inventory Reservations fees and account expectations"]
    B37 --> D37{"Orders then fills then balances and derived state fully explain affected scope"}
    D37 -->|no| U37
    D37 -->|yes| S37["CONSISTENT proof/version; release only proven unused remainder"]
    S37 --> R37{"Feeds time infra claims and Risk also satisfy READY gate"}
    R37 -->|no| N37["Remain non-ready with typed blocking dependency"]
    R37 -->|yes| E37["Engine readiness may resume for exact reconciled scope"]
    E37 --> T37["Test FUNC-015 019 032: crash points apply fills once and never infer missing order"]
    U37 --> T37
    N37 --> T37
    T37 --> Z37["ARCH-009 012 015 019 021 027 028 029; QF-073 074 derived capacities; no blind resend"]
```

| Contract field | Detailed operation contract |
|---|---|
| Parent / status | [`ARCH-MAP-021`](#arch-map-021); `FOP-F06`; documented operation, query/API/runtime proof unverified |
| Input / preconditions | affected scope/reason, local checkpoint+journal, stable intent/order/fill identities and current external observations |
| Processing | freeze, fetch, compare in `orders -> fills -> balances` order, apply unique facts, recompute derived state, prove consistency/readiness |
| Typed outputs / rejection | versioned `CONSISTENT`/`UNRESOLVED` report, applied missing facts, retained/released claims and readiness blocker/result |
| Canonical owner | Reconciliation alone owns proof state; Account/Fill/Inventory/Reservation owners apply their respective facts |
| Exceptional / recovery | incomplete fetch/mismatch remains UNRESOLVED; no missing-response inference, blind resend, premature release or READY |
| Versions / freshness | reconciliation/account/order/fill/balance/journal/checkpoint/inventory/reservation/feed/infra/Risk identities |
| Related contracts | `ARCH-009`, `ARCH-012`, `ARCH-015`, `ARCH-019`, `ARCH-021`, `ARCH-027`, `ARCH-028`, `ARCH-029`; `FUNC-015`, `FUNC-019`, `FUNC-032`; QF-073/074 are recomputed derived capacities |
| Acceptance | crash before/after send/ACK/fill/cancel/recovery plus duplicate/late fills: apply once, retain ambiguity, READY only on complete proof |

## Temporal navigation matrix for critical `FOP-*` operations

This is the temporal extension of the Prompt 2 hierarchy. It links each selected detailed operation
to its parent functional map, happens-before boundary, async handoff/failure rule and acceptance
anchor. “OPEN” means a calibrated/owned decision is still required; it is not permission to wait
indefinitely.

| Operation / navigation | Trigger | Earliest safe execution / latest admissible point | Required predecessors / allowed overlap | Scheduling class / canonical owner | Result handoff / currentness validation | Deadline / safe fallback | Acceptance test anchor |
|---|---|---|---|---|---|---|---|
| `FOP-A06`; parent `015`; detail `025`; temporal `039/040` | captured observation, TimerEvent or worker result | after immutable capture; reducer commit only after final RAW identity/outcome or valid worker disposition / before any dependent owner mutation | capture plus ARCH-016 policy and typed outcome; normalization/C2 compute may overlap | C0; ordering cursor owns sequence, named reducer owns state | ordered event/proposal to owner; schema, identity, generation, versions, deadline and policy closure | bounded decode/job policy; invalidate, discard, fallback or reconcile | `TEMP-001..009/027..029`; `CT-001..003/011/015` |
| `FOP-A07`; parent `023`; detail `026`; temporal `047/048` | RAW, transition, intent or evidence record | bounded priority handoff after record identity exists / P0 custody before silent loss or false durability claim | sequence/priority identity; serialization/disk/archive may overlap Core | C1→C4; Recorder owns custody/persistence, never economic state | typed enqueue/custody/write/checksum/manifest states; priority/schema/cursor/health validation | capacity/durability ACK OPEN under ARCH-019; restrict new risk, mark incomplete, reconcile | `TEMP-019..021/024`; `CT-004/005/012` |
| `FOP-A08`; parent `023`; detail `027`; temporal `049` | complete Dataset/RunManifest/config/artifacts/seed | after all pinned inputs validate / before publishing a trace comparison or scientific claim | recorded ordering/ReplayClock; isolated worker schedules may vary | C5 plus isolated Replay C0; each run owns separate mutable state | safe Replay transport observations to that run; compare policy/input/version/seed and first divergence | campaign bound; reject incomplete inputs, no Live effect | `TEMP-023/026`; `CT-001..015` |
| `FOP-B01`; parent `015`; detail `028`; temporal `038/039/050` | admissible ordered market event | after sequence/outcome join / before publishing affected BookVersion/readiness | current metadata/rules and prior BookVersion; other markets may reduce independently | C0; Book owner | immutable BookSnapshot/readiness to affected-route lookup; sequence/gap/metadata/freshness validation | bounded reducer; invalidate affected Book and resync | `TEMP-001/003/017/025`; `CT-013` |
| `FOP-B05`; parent `016`; detail `029`; temporal `043` | coherent metadata/config generation change | off-side build after coherent snapshot / publish only when complete Graph/Route/forward+reverse generation validates | metadata generation; old readers continue while C2 build overlaps | C2→C0; Graph publication owner | complete proposal to ordered atomic swap; generation, internal index and config consistency | bounded build; keep old valid generation or NON-READY | `TEMP-010`; Graph generation concurrency/property/Replay test |
| `FOP-C02`; parent `017`; detail `030`; temporal `038` | eligible route leg and exact q | after coherent Book/rules snapshot / before Opportunity/sizing consumes conversion | ordered levels, precision, fees; independent legs/q may overlap on immutable snapshots | C1 baseline, optional C2 challenger; no canonical writer | exact typed conversion/rejection to route economics; full version tuple and exact-parity check | bounded; reject insufficient/stale depth or use validated baseline | Formula goldens/QF-009..016; worker parity and `TEMP-005` |
| `FOP-E04`; parent `019`; detail `031`; temporal `041/042/044` | validated candidate and q domain | after exact economics/terminal viability / before full T1 and Reservation | current Book/formula/model/capacity inputs; q evaluations may overlap | C1/C2 proposals→C0 selection; Sizing decision owner | sorted keyed q results; current versions, support, deadline and declared closure policy | calibrated OPEN; inline/smaller/zero/reject fallback | `TEMP-004/005/009/011/029`; q parity/permutation tests |
| `FOP-F01`; parent `020`; detail `032`; temporal `044` | Opportunity preliminary screen, sized candidate T1, or plan T2 | preliminary gate before optional model dependency; full T1 after final size; T2 immediately before send / no stale ALLOW beyond material change/TTL | current Risk inputs; pure preparation may overlap but authorization cannot | C0; Risk owner | typed RiskDecision to Sizing/Reservation/Execution; validate all material state/config/model/infra versions | calibrated evaluation/TTL OPEN; DENY, shrink, release, replan or contain | `TEMP-011/012/016`; Risk fixtures and T1/T2 freshness tests |
| `FOP-F02`; parent `020`; detail `033`; temporal `044/045` | current allowed exact-q candidate or release event | after full T1 / before plan/intent; adjust only after actual unique fill | current Inventory/Account/Risk/capacity; competing proposals may compute but commits serialize | C0; Reservation owner | atomic success/reject and version to Execution/Inventory; recheck capacity and claim generation | bounded atomic commit; reject/resize, retain on UNKNOWN, release only on proof | `TEMP-011..016`; no-double-claim/cancel/UNKNOWN property tests |
| `FOP-F03`; parents `020/021`; detail `034`; temporal `045/046` | reservation/plan, order observation, actual fill or timer | plan after reservation; transition after ordered evidence; later-leg plan after actual fill / before any corresponding effect | ESM predecessor plus current owned facts; pure next-leg preparation may overlap prior fill wait | C0; Execution owner, with FillLedger/Inventory/Reservation separate writers | immutable plan/intent or owner-specific events; plan/order/fill/current Risk lineage | state-specific calibrated timers; UNKNOWN, Recovery or typed terminal path | `TEMP-013..016/024`; `CT-006..009`; five-machine transition suite |
| `FOP-F04`; parent `020`; detail `035`; temporal `046` | current signed intent, cancel or query request | after T2 and immutable effect identity / before treating any response as state truth | current Reservation/Risk/Execution state; transport I/O overlaps Core | C0 request→C3 effect→C0 observation; Transport owns no economic state | ACK/status/fill/error re-enters ordered ingress; request/CLOID/mode/currentness validation | bounded transport timers; ambiguous send→UNKNOWN, never blind resend | `TEMP-013..015/026`; `CT-006..009`; transport spy/fault tests |
| `FOP-F05`; parent `021`; detail `036`; temporal `045/046` | proven unwanted exposure or continuation failure | after actual current exposure exists / before risk-reducing effect; refresh at every material change | unique fills/current Book/Inventory/Reservation/Risk; pure candidate search may overlap | C2 proposal optional→C0 Recovery owner | versioned recovery proposal to current Risk/Reservation/Execution; reject stale quantities | bounded attempts/time policy OPEN; contain/escalate/replan from current exposure | `TEMP-015/016/024`; Recovery HJ/fault/property tests |
| `FOP-F06`; parent `021`; detail `037`; temporal `046/050` | UNKNOWN, reconnect, restart or mismatch | after freeze/evidence capture / READY only after orders→fills→balances consistency proof | stable identities and external observations; bounded queries may overlap but commits order | C0 orchestration with C3 queries; Reconciliation owns proof state | unique facts to their owners and versioned CONSISTENT/UNRESOLVED result; current account/order/fill/balance validation | query/drain budgets OPEN; stay NON-READY/UNKNOWN, retain claims, escalate | `TEMP-013/018/020/024/025`; `CT-006/009`; restart/reconnect fixtures |

<a id="arch-map-038"></a>
## 42. `ARCH-MAP-038` — End-to-end temporal architecture

Parents: [`ARCH-MAP-015..024`](#arch-map-015).

```mermaid
sequenceDiagram
    participant SRC as Market Account Metadata Sources
    participant ING as Capture Normalizer Orderer
    participant C0 as C0 Domain Owners
    participant C1 as C1 Bounded Baseline
    participant C2 as C2 Optional Workers
    participant RSK as Risk Reservation Execution
    participant C3 as C3 Effect Executor
    participant C4 as C4 Recorder
    SRC->>ING: immutable payload and provenance
    par bounded normalization
        ING->>ING: typed outcome or rejection
    and single sequence assignment
        ING->>ING: assign recorder_seq once
    end
    ING->>C0: joined RAW identity and outcome
    C0->>C0: ordered reducer commits
    C0->>C1: current immutable snapshots
    C1->>C1: affected routes exact baseline preliminary Risk
    opt capability requires optional compute
        C1->>C2: versioned jobs and deadline
        C2-->>C0: proposals only
        C0->>C0: currentness and policy acceptance
    end
    C0->>RSK: final size full Risk T1 atomic Reservation plan
    RSK->>RSK: T2 current pre-send check and intent
    RSK->>C3: immutable effect request
    C3-->>ING: ACK status fill timeout observation
    C0-->>C4: bounded P0 to P3 evidence handoff
    C4-->>C0: ordered health or gap observation only
```

| Field | Contract |
|---|---|
| Purpose | Show C0–C5 happens-before boundaries from capture through effect return and evidence. |
| Start trigger | External observation, explicit timer/control event or accepted worker/effect result. |
| Participants | C3 ingress/effects, C0 owners, C1 baseline, C2 workers, C4 Recorder; C5 remains offline. |
| Ordered events | RAW identity/outcome join, reducer commit, proposal disposition, Risk/Reservation/intent, effect-result re-entry. |
| Hard dependencies | Actual owner versions, exact q, current Risk and Reservation precede any risk-increasing effect. |
| Parallel regions | Normalization versus sequence assignment; immutable C2 work; Recorder physical I/O after handoff. |
| Canonical owner | Each domain owner in C0; orderer owns cursor only. |
| Versions/deadlines | Complete input fingerprint; calibrated bounded deadlines; no `WAIT_FOREVER`. |
| Error paths | Rejection, stale/late result, queue pressure, UNKNOWN and Recorder health all fail visibly. |
| Related operations | `FOP-A01..A08`, `B01..B07`, `C02..C05`, `E04/E05`, `F01..F06`, `G01..G07`. |
| Related refs | `ARCH-009/012/016/019/026/027`; `FUNC-001..032`; `CT-001..015`; `TEMP-001..029`. |
| Source authority | [Async deep spec](14_ASYNC_CONCURRENCY_AND_ORDERED_COMMIT.md), [function matrix](../../_analysis/async_concurrency_architecture/FUNCTION_CONCURRENCY_MATRIX.md). |
| Validation status | Documentary sequence corrected; implementation/runtime evidence missing. |

<a id="arch-map-039"></a>
## 43. `ARCH-MAP-039` — Multi-source ingress and RAW ordering

Parent: [`ARCH-MAP-015`](#arch-map-015).

```mermaid
sequenceDiagram
    participant PUB as Public Feed
    participant ACC as Account
    participant META as Metadata
    participant TIM as Local Timers Controls
    participant FX as Transport Observations
    participant CAP as Capture Boundary
    participant N as Normalizer
    participant ORD as C0 Ordering Cursor
    participant OWN as Domain Owner
    participant REC as Recorder
    par concurrent admitted sources
        PUB->>CAP: market bytes provenance receive evidence
    and
        ACC->>CAP: order fill balance provenance
    and
        META->>CAP: rule and metadata provenance
    and
        TIM->>CAP: replayable timer or local control
    and
        FX->>CAP: ACK status fill error timeout observation
    end
    par bounded outcome
        CAP->>N: provisional captured record
        N-->>ORD: valid typed event or typed rejection
    and final identity
        CAP->>ORD: candidate under versioned pre-assignment policy
        ORD->>ORD: assign recorder_seq once
    end
    ORD->>ORD: join outcome to final RAW identity
    alt valid and admissible
        ORD->>OWN: ordered event
        OWN-->>REC: canonical transition evidence
    else invalid unknown or unsupported
        ORD-->>REC: RAW plus rejection and no domain mutation
    end
```

| Field | Contract |
|---|---|
| Purpose | Preserve RAW identity and deterministic admission without pretending ARCH-016 is resolved. |
| Start trigger | Captured bytes from any admitted source. |
| Participants | Public feed, Account, Metadata, local timers/controls, Transport observations, capture adapter, Normalizer, ordering cursor, domain owner and Recorder. |
| Ordered events | Immutable capture → one `recorder_seq` → joined valid/rejected outcome → admission or rejection. |
| Hard dependencies | Reducer admission waits for both final RAW identity and normalization outcome. |
| Parallel regions | Source I/O and normalization may overlap before ordered admission. |
| Canonical owner | Ordering cursor owns sequence only; domain reducer owns state. |
| Versions/deadlines | Source/schema/capture/order policy versions; bounded decode; numeric source priority remains OPEN. |
| Error paths | Invalid input records rejection; gap/overflow invalidates scope and resyncs. |
| Related operations | `FOP-A01/A02/A03/A04/A06/A07`; parent `ARCH-MAP-015`. |
| Related refs | `ARCH-013/015/016/018`; `FUNC-001/004/025/028`; `TEMP-001..003/017/018`. |
| Source authority | [Data master](../../11_DATA_CONTRACTS.md), [Recorder master](../../12_RECORDER_AND_REPLAY.md), [ordering contract](../../_analysis/pass06_data_recorder_replay/EVENT_ORDERING_CONTRACT.md). |
| Validation status | Documentary correction applied; ARCH-016 and implementation tests remain open. |

<a id="arch-map-040"></a>
## 44. `ARCH-MAP-040` — Worker lifecycle and stale-result rejection

Parents: [`ARCH-MAP-016`](#arch-map-016), [`ARCH-MAP-018`](#arch-map-018), [`ARCH-MAP-019`](#arch-map-019).

```mermaid
sequenceDiagram
    participant C0 as Ordered Owner
    participant Q as Bounded C2 Queue
    participant W as Worker
    participant CLK as Deadline Generation
    C0->>Q: job identity versions fingerprint deadline
    alt queue full
        Q-->>C0: explicit reject or supersede
        C0->>C0: inline simple fallback or reject
    else queued
        Q->>W: immutable snapshot job
        par canonical state may advance
            C0->>C0: commit newer event generation
        and pure compute
            W->>W: calculate proposal only
        end
        W-->>C0: result or panic evidence
        C0->>C0: match identity duplicate cancel deadline and all versions
        alt current and policy eligible
            C0->>C0: deterministic accept then current Risk Reservation
        else stale late duplicate canceled panicked or closed
            C0->>C0: typed discard and fallback
        end
    end
    CLK-->>C0: bounded closure if result missing
```

| Field | Contract |
|---|---|
| Purpose | Make dispatch, cancellation, completion and C0 disposition independent of worker timing. |
| Start trigger | C0 accepts optional pure work for one immutable snapshot. |
| Participants | Ordered owner, bounded request/result queues, worker, deadline/generation controller. |
| Ordered events | Job registration, closure/supersession, result disposition, optional final commit. |
| Hard dependencies | Complete fingerprint and current material versions precede acceptance. |
| Parallel regions | C2 compute overlaps newer canonical events and other independent jobs. |
| Canonical owner | Worker owns no canonical state; C0 owner alone accepts/discards/commits. |
| Versions/deadlines | Job/family/generation/cursor/Book/account/Graph/model/formula/config/capability plus calibrated deadline. |
| Error paths | Full queue, missing result, panic, duplicate, stale, cancellation ignored and result-handoff failure. |
| Related operations | `FOP-A06/B05/C04/D01/D03/E04/E05/F05`; relevant functional parents. |
| Related refs | `ARCH-009/012/022`; `FUNC-005/010/012/017/025/031`; `CT-001..003/010/011/015`; `TEMP-004..009`. |
| Source authority | [Stale-result contract](../../_analysis/async_concurrency_architecture/STALE_RESULT_AND_VERSIONING_CONTRACT.md). |
| Validation status | Lifecycle specified; no runtime/fault-injection result claimed. |

<a id="arch-map-041"></a>
## 45. `ARCH-MAP-041` — Route fanout policy A: `BATCH_SELECT`

Parents: [`ARCH-MAP-017`](#arch-map-017), [`ARCH-MAP-018`](#arch-map-018), [`ARCH-MAP-019`](#arch-map-019), [`ARCH-MAP-020`](#arch-map-020).

```mermaid
sequenceDiagram
    participant C0 as C0 Decision Cycle
    participant IDX as pair_to_routes
    participant WS as Bounded Route Workers
    participant SEL as Deterministic Selector
    participant R as Risk Reservation
    C0->>IDX: changed pair and current generation
    IDX-->>C0: declared deterministic candidate population
    C0->>WS: versioned jobs and one bounded closure rule
    par worker results in arbitrary order
        WS-->>C0: candidate A
    and
        WS-->>C0: candidate B
    end
    C0->>C0: wait only for required set or deadline
    C0->>C0: discard stale late duplicate and apply declared missing fallback
    C0->>SEL: accepted set sorted by canonical identity
    SEL-->>C0: deterministic allocation choice
    C0->>R: current full Risk and atomic Reservation
    alt current authorization succeeds
        R-->>C0: committed claims and plan basis
    else conflict stale or deny
        R-->>C0: reject resize or replan
    end
```

| Field | Contract |
|---|---|
| Purpose | Define the wait-for-declared-set candidate without selecting it as winner. |
| Start trigger | One committed state change and deterministic affected-route population. |
| Participants | C0 cycle, reverse index, C2 workers, selector, Risk and Reservation owners. |
| Ordered events | Population declaration → bounded closure → deterministic selection → current authorization. |
| Hard dependencies | Complete/closed accepted set under policy; current shared capacity/Risk/Reservation. |
| Parallel regions | Independent route/q/model proposals on the same immutable tuple. |
| Canonical owner | C0 selector records decision; Reservation alone commits capacity. |
| Versions/deadlines | Policy/population/generation/input versions and calibrated cycle deadline. |
| Error paths | Slow/no-return/stale worker, deadline, capacity conflict and Risk denial. |
| Related operations | `FOP-B07/C02..C05/D01/D03/E04/E05/F01/F02`. |
| Related refs | `FUNC-005..013/030/031`; `CT-001..003/010/014/015`; `TEMP-004/005/009/011`. |
| Source authority | [Route policy contract](../../_analysis/async_concurrency_architecture/ROUTE_FANOUT_DECISION_POLICY_CONTRACT.md). |
| Validation status | `CALIBRATED / REPLAY + SHADOW REQUIRED`; winner remains `NONE`. |

<a id="arch-map-042"></a>
## 46. `ARCH-MAP-042` — Route fanout policy B: deterministic `EARLY_COMMIT`

Parents: [`ARCH-MAP-017`](#arch-map-017), [`ARCH-MAP-018`](#arch-map-018), [`ARCH-MAP-019`](#arch-map-019), [`ARCH-MAP-020`](#arch-map-020).

```mermaid
sequenceDiagram
    participant C0 as C0 Decision Cycle
    participant IDX as pair_to_routes
    participant WS as Bounded Route Workers
    participant ADM as Priority Admissibility Rule
    participant R as Risk Reservation
    C0->>IDX: changed pair and current generation
    IDX-->>C0: declared canonical economic priority
    C0->>WS: versioned bounded jobs
    par arbitrary completion
        WS-->>C0: lower-priority result first
    and
        WS-->>C0: higher-priority result later
    end
    C0->>ADM: consider only complete current evidence in declared priority
    alt rule proves closure for an eligible candidate
        ADM-->>C0: deterministic candidate and closure evidence
        C0->>R: revalidate capacity full Risk and Reservation
        R-->>C0: commit or reject
        C0->>C0: later results become counterfactual evidence only
    else no admissible early closure before deadline
        ADM-->>C0: declared fallback or typed reject
    end
```

| Field | Contract |
|---|---|
| Purpose | Define early closure by declared priority/admissibility, never worker arrival. |
| Start trigger | Same deterministic affected-route population as `BATCH_SELECT`. |
| Participants | C0 cycle, reverse index, workers, admissibility rule, Risk and Reservation. |
| Ordered events | Priority declaration → evidence availability → deterministic closure → current authorization. |
| Hard dependencies | Complete evidence for the declared candidate; current capacity/Risk/Reservation. |
| Parallel regions | Route computations and later counterfactual evidence. |
| Canonical owner | C0 closes cycle; Reservation owns claims. |
| Versions/deadlines | Policy/priority/admissibility/input versions and calibrated deadline. |
| Error paths | Starvation/fairness, missed better route, stale result, deadline, Risk/capacity conflict. |
| Related operations | `FOP-B07/C02..C05/D01/D03/E04/E05/F01/F02`. |
| Related refs | `FUNC-005..013/030/031`; `CT-001..003/010/014/015`; `TEMP-004/005/009/011`. |
| Source authority | [Route policy contract](../../_analysis/async_concurrency_architecture/ROUTE_FANOUT_DECISION_POLICY_CONTRACT.md). |
| Validation status | `CALIBRATED / REPLAY + SHADOW REQUIRED`; first-worker-wins forbidden; winner `NONE`. |

<a id="arch-map-043"></a>
## 47. `ARCH-MAP-043` — Graph generation atomic publication

Parent: [`ARCH-MAP-016`](#arch-map-016).

```mermaid
sequenceDiagram
    participant MD as Metadata Owner
    participant GB as C2 Graph Builder
    participant GC as C0 Graph Owner
    participant RD as Readers
    participant WK as Opportunity Workers
    MD->>GC: ordered structural metadata change N plus 1
    GC->>GB: coherent metadata snapshot and generation request
    GB->>GB: build Graph RouteDefinitions forward and reverse indexes
    GB-->>GC: complete generation proposal plus consistency evidence
    GC->>GC: validate source versions IDs and forward reverse closure
    alt complete and current
        GC->>GC: atomic publish N plus 1
        GC-->>RD: new readers acquire N plus 1
    else stale incomplete or inconsistent
        GC-->>GB: typed reject and keep N or mark affected NON-READY
    end
    WK-->>GC: result tagged N
    GC-->>WK: stale result rejected after publication
```

| Field | Contract |
|---|---|
| Purpose | Prevent mixed Graph, route-definition and reverse-index generations. |
| Start trigger | Ordered structural metadata/topology change. |
| Participants | Metadata owner, pure builder, Graph/Route owner, readers and outstanding workers. |
| Ordered events | Metadata commit → build proposal → validation → single atomic publication. |
| Hard dependencies | Coherent metadata and internally complete forward/reverse generation. |
| Parallel regions | Off-side build while existing readers retain immutable N. |
| Canonical owner | Graph/Route/index owner in C0. |
| Versions/deadlines | Metadata/config/Graph/Route/index generation; bounded build and publish validation. |
| Error paths | Stale completion, incomplete index, ID collision and reader/worker on old generation. |
| Related operations | `FOP-B02/B05/B06/B07`; parent `ARCH-MAP-016`; detail `ARCH-MAP-029`. |
| Related refs | `ARCH-009/022`; `FUNC-005/029/031`; `CT-002`; `TEMP-005/010`. |
| Source authority | [Graph master](../../03_MARKET_GRAPH_AND_ROUTES.md), [function matrix](../../_analysis/async_concurrency_architecture/FUNCTION_CONCURRENCY_MATRIX.md). |
| Validation status | Documentary atomicity clarified; implementation proof missing. |

<a id="arch-map-044"></a>
## 48. `ARCH-MAP-044` — Risk before and after Sizing through pre-send

Parents: [`ARCH-MAP-018`](#arch-map-018), [`ARCH-MAP-019`](#arch-map-019), [`ARCH-MAP-020`](#arch-map-020).

```mermaid
sequenceDiagram
    participant OP as Exact Opportunity
    participant PR as Preliminary Risk
    participant MOD as Optional Model Simulator
    participant SZ as Terminal Sizing Allocation
    participant R1 as Full Risk T1
    participant RSV as Reservation Owner
    participant EX as Execution
    participant R2 as Risk T2
    OP->>PR: current market account resource readiness snapshot
    alt cheap hard deny
        PR-->>OP: typed reject and optional model not required
    else safe candidate domain
        PR->>SZ: required bounded baseline inputs
        opt capability requires promoted optional evidence
            PR->>MOD: immutable versioned job
            MOD-->>SZ: supported current proposal or typed failure
        end
        SZ->>SZ: terminal viability exact q and optional allocation
        SZ->>R1: bounded proposal plus full current snapshot
        alt T1 deny or resize
            R1-->>SZ: typed outcome
        else T1 allows bounded action
            R1->>RSV: exact atomic claims
            RSV->>EX: committed claims for immutable plan
            EX->>R2: immediately pre-send current versions
            R2-->>EX: send authorization or deny replan contain
        end
    end
```

| Field | Contract |
|---|---|
| Purpose | Distinguish fail-fast preliminary Risk, full exact-q T1 and immediate pre-send T2. |
| Start trigger | Exact-valid Opportunity under current canonical eligibility. |
| Participants | Preliminary/full Risk owner, optional model/Simulator, Sizer/Allocator, Reservation, Execution. |
| Ordered events | Preliminary screen → exact terminal/q proposal → T1 → atomic claim → plan → T2. |
| Hard dependencies | Preliminary hard gates before optional required model; full exact-q Risk after sizing; T2 before send. |
| Parallel regions | Supported optional model and independent pure calculations from immutable snapshots. |
| Canonical owner | Risk owns permission; Reservation claims capacity; Execution owns plan/intent lifecycle. |
| Versions/deadlines | All snapshot identities, Risk TTL, model support/OOD and calibrated compute deadlines. |
| Error paths | Preliminary deny, missing/OOD model, no feasible q, stale Risk, capacity race and T2 invalidation. |
| Related operations | `FOP-C03/C04/D01/D03/E03/E04/E05/F01/F02/F03`. |
| Related refs | `ARCH-006/009/023..027`; `FUNC-003/011..015/030/031`; `TEMP-011/012`. |
| Source authority | [Risk master](../../09_RISK_CONSTITUTION.md), [Risk decision deep spec](../risk/06_RISK_SNAPSHOT_DECISION_TTL_AND_REVALIDATION.md), [decision map](../../_analysis/pass13_master_architecture/DECISION_PIPELINE_MAP.md). |
| Validation status | Documentary staging corrected; no Risk rule/formula or implementation changed. |

<a id="arch-map-045"></a>
## 49. `ARCH-MAP-045` — TT partial-fill continuation

Parent: [`ARCH-MAP-021`](#arch-map-021).

```mermaid
sequenceDiagram
    participant TR as Transport
    participant FL as Account Fill Owner
    participant EX as Execution Owner
    participant IV as Inventory Owner
    participant RS as Reservation Owner
    participant SZ as Sizer
    participant RK as Risk T3 T4
    TR-->>FL: unique partial Leg 1 FillEvent
    FL->>FL: dedupe and commit FillLedger fact
    FL-->>EX: accepted owner-specific fill event
    FL-->>IV: actual quantity fee asset event
    FL-->>RS: used claim and unresolved remainder event
    EX->>EX: commit partial lifecycle transition
    IV->>IV: commit actual exposure
    RS->>RS: consume used claim retain live remainder
    par safe pure preparation only
        EX->>SZ: current actual state and route snapshot
        SZ-->>EX: bounded Leg 2 proposal
    and current state completes
        IV-->>RK: actual exposure snapshot
        RS-->>RK: current claim snapshot
    end
    RK->>RK: T3 then T4 current revalidation
    alt safe and viable
        RK-->>EX: authorize new bounded plan and intent from actual fill
    else unsafe unviable or unknown
        RK-->>EX: cancel contain or Recovery required
    end
```

| Field | Contract |
|---|---|
| Purpose | Prove later-leg quantity and authorization derive from unique actual prior fill. |
| Start trigger | Accepted unique partial Leg 1 fill. |
| Participants | Transport, Account/Fill, Execution, Inventory, Reservation, Sizer and Risk owners. |
| Ordered events | FillLedger → owner-specific commits → resize → T3/T4 → new plan/intent or Recovery. |
| Hard dependencies | Actual fill, Inventory and claim updates precede executable Leg 2 quantity/send. |
| Parallel regions | Pure lookup/template/scenario preparation only; it creates no executable quantity. |
| Canonical owner | Fill, Execution, Inventory and Reservation remain separate C0 owners. |
| Versions/deadlines | FillId/order/plan/account/inventory/reservation/book/rule/Risk versions; current T3/T4. |
| Error paths | Duplicate/late partial, dust, stale book, no viable terminal state and UNKNOWN remainder. |
| Related operations | `FOP-A02/E01/E03/E04/F01/F02/F03/F05/G01`; parent `ARCH-MAP-021`. |
| Related refs | `ARCH-009/012/026..028`; `FUNC-015/017/018/020/027`; `CT-007/008`; `TEMP-014..016`. |
| Source authority | [Execution master](../../10_EXECUTION_STATE_MACHINE.md), [execution pipeline](../../_analysis/pass13_master_architecture/EXECUTION_PIPELINE_MAP.md). |
| Validation status | Documentary sequence specified; implementation/property evidence missing. |

<a id="arch-map-046"></a>
## 50. `ARCH-MAP-046` — UNKNOWN, delayed ACK and cancel/fill race

Parents: [`ARCH-MAP-020`](#arch-map-020), [`ARCH-MAP-021`](#arch-map-021).

```mermaid
sequenceDiagram
    participant EX as Execution Owner
    participant FX as C3 Transport
    participant ORD as Ordered Ingress
    participant OWN as Fill Inventory Reservation Owners
    participant RC as Reconciliation
    EX->>FX: immutable SubmitOrder request
    FX-->>EX: transmission timeout or response delayed
    EX->>EX: commit UNKNOWN or pending by state-machine timer and retain claims
    alt fill arrives before ACK
        FX-->>ORD: unique FillEvent
        ORD->>OWN: apply actual fact once
        OWN-->>EX: current owner snapshots and lifecycle event
        FX-->>ORD: late ACK
        ORD->>EX: evidence only and no duplicate fill
    else cancel races fill
        EX->>FX: CancelOrder request
        par racing observations
            FX-->>ORD: FillEvent
        and
            FX-->>ORD: cancel response
        end
        ORD->>OWN: apply ordered facts and cancel cannot erase fill
    else no decisive response
        EX->>RC: QueryOrder FetchOrders Fills Balances
        RC-->>EX: CONSISTENT or UNRESOLVED evidence
    end
```

| Field | Contract |
|---|---|
| Purpose | Preserve possible transmission, fill truth and claims through asynchronous response races. |
| Start trigger | Submit/cancel effect with delayed, lost or reordered observations. |
| Participants | Execution, Transport, ordered ingress, Account/Fill/Inventory/Reservation, Reconciliation. |
| Ordered events | Intent → effect → timer/observations → owner commits → query/reconciliation if unresolved. |
| Hard dependencies | Unique FillId and ordered evidence; release waits for proven terminal consistency. |
| Parallel regions | External ACK/fill/cancel responses and reconciliation queries. |
| Canonical owner | Transport mutates none; each C0 owner applies its event family. |
| Versions/deadlines | Effect/request/CLOID/OID/FillId/plan/claim/state-machine/timer versions. |
| Error paths | Timeout, fill-before-ACK, cancel race, duplicate/late response and unresolved query. |
| Related operations | `FOP-A02/F02/F03/F04/F06/E01`; details `ARCH-MAP-034/035/037`. |
| Related refs | `ARCH-003/009/012/026..029`; `FUNC-014..019/026/027`; `CT-006..009`; `TEMP-013..015`. |
| Source authority | [Effect contract](../../_analysis/async_concurrency_architecture/ASYNC_EFFECT_EXECUTOR_CONTRACT.md), [Execution master](../../10_EXECUTION_STATE_MACHINE.md). |
| Validation status | Documentary timeline complete; external/runtime evidence missing. |

<a id="arch-map-047"></a>
## 51. `ARCH-MAP-047` — Recorder durability and crash recovery

Parent: [`ARCH-MAP-023`](#arch-map-023).

```mermaid
sequenceDiagram
    participant C0 as Core Owners
    participant Q as Bounded Priority Handoff
    participant WR as C4 Writer
    participant FS as Local Storage
    participant MF as Manifest Archive
    participant RC as Restart Reconciliation
    C0->>Q: identified P0 P1 P2 or P3 evidence
    alt handoff rejected or P0 threatened
        Q-->>C0: explicit health/full outcome
        C0->>C0: stop new risk by owned policy and safety facts still commit
    else accepted
        Q-->>C0: volatile handoff accepted only
        Q->>WR: background custody
        WR->>FS: serialize write optional flush fsync
        FS-->>WR: stage-specific result
        WR->>WR: checksum and close validation
        WR->>MF: atomic manifest completion then archive candidate
        MF-->>WR: verified or pending
    end
    Note over Q,MF: ARCH-019 durability acknowledgment boundary remains OPEN
    opt crash at any stage
        RC->>FS: accept complete compatible artifacts only
        RC->>MF: inspect gaps incomplete or pending state
        RC->>RC: orders then fills then balances reconciliation
    end
```

| Field | Contract |
|---|---|
| Purpose | Separate enqueue, physical persistence, durability acknowledgment, manifest completion and archive. |
| Start trigger | Core emits identified evidence or checkpoint snapshot handle. |
| Participants | C0, bounded P0–P3 handoff, C4 writer, storage, manifest/archive, restart Reconciliation. |
| Ordered events | Handoff outcome → background stages → complete manifest/quality → restart proof after crash. |
| Hard dependencies | P0 integrity and explicit stage evidence; incomplete files cannot enter a Dataset. |
| Parallel regions | Filesystem/checksum/archive after handoff; Core never waits for disk. |
| Canonical owner | Recorder owns RecorderState/artifacts; Reconciliation owns consistency proof; Core owners keep economic truth. |
| Versions/deadlines | Record/schema/sequence/chunk/checkpoint/manifest versions and calibrated queue/drain limits. |
| Error paths | Queue full, disk full, partial write, crash before manifest, archive outage and drain timeout. |
| Related operations | `FOP-A07/A08/F06`; details `ARCH-MAP-026/027/037`. |
| Related refs | `ARCH-001/018/019/020/021`; `FUNC-019/021/022/028`; `CT-004/012`; `TEMP-019..021/024/025`. |
| Source authority | [Recorder contract](../../_analysis/async_concurrency_architecture/RECORDER_BACKGROUND_IO_CONTRACT.md), [Recorder master](../../12_RECORDER_AND_REPLAY.md). |
| Validation status | P0–P3 aligned; ARCH-019 and crash tests remain open. |

<a id="arch-map-048"></a>
## 52. `ARCH-MAP-048` — Queue saturation and safety priority

Parents: [`ARCH-MAP-015`](#arch-map-015), [`ARCH-MAP-020`](#arch-map-020), [`ARCH-MAP-023`](#arch-map-023).

```mermaid
sequenceDiagram
    participant FEED as Market Feed
    participant ACC as Account Fill Feed
    participant C0 as Ordered Core
    participant C2 as Optional Worker Pool
    participant FX as Effect Executor
    participant REC as Recorder
    C0->>C2: bounded opportunity flood
    C2-->>C0: queue full and result pressure
    C0->>C0: supersede fallback or reject optional work
    par critical fill arrives
        ACC-->>C0: unique fill/account evidence
        C0->>C0: prioritize owner commits and protection
    and market pressure
        FEED-->>C0: market event or explicit overflow/gap
        C0->>C0: apply or invalidate/resync affected Book
    and safety effect
        C0->>FX: cancel query or Recovery before new submit
    and evidence pressure
        C0->>REC: P0 before P1 before P2 before P3 preservation policy
        REC-->>C0: health/full outcome
    end
    C0->>C0: reevaluate readiness Risk and optional capability
```

| Field | Contract |
|---|---|
| Purpose | Demonstrate bounded overload cannot starve account/fill/safety work or hide evidence loss. |
| Start trigger | Any maintained queue reaches high-water/full or optional C2 flood occurs. |
| Participants | Market/account ingress, C0 owners, optional workers, effect executor, Recorder. |
| Ordered events | Overflow disposition and critical facts become explicit ordered evidence. |
| Hard dependencies | Unique fill/account and safety controls outrank optional opportunity work. |
| Parallel regions | I/O, optional compute and background persistence remain isolated/bounded. |
| Canonical owner | C0 owners commit; queue/workers/executors only carry work/evidence. |
| Versions/deadlines | Queue policy/capacity/priority/config versions; calibrated budgets remain open. |
| Error paths | Market/account overflow, C2 request/result full, effect congestion and Recorder pressure. |
| Related operations | `FOP-A01/A02/A06/A07/B01/F03/F04/G03/G04`. |
| Related refs | `ARCH-009/012/019`; `FUNC-001/015/021/025/028/032`; `CT-004/005/010/013/014`; `TEMP-017..022`. |
| Source authority | [Queue matrix](../../_analysis/async_concurrency_architecture/ASYNC_QUEUE_AND_BACKPRESSURE_MATRIX.md), [failure matrix](../../_analysis/async_concurrency_architecture/FAILURE_AND_DEGRADATION_MATRIX.md). |
| Validation status | All 16 boundaries specified; capacities and stress evidence remain open. |

<a id="arch-map-049"></a>
## 53. `ARCH-MAP-049` — Scheduler-independent isolated Replay

Parent: [`ARCH-MAP-023`](#arch-map-023).

```mermaid
sequenceDiagram
    participant DS as Dataset RunManifest
    participant CLK as ReplayClock
    participant R0A as Isolated Replay C0 A
    participant R0B as Isolated Replay C0 B
    participant WA as Worker Schedule A
    participant WB as Worker Schedule B
    participant TRA as Safe Transport A
    participant TRB as Safe Transport B
    participant CMP as Trace Comparator
    DS->>CLK: ordered events timers seed and pinned versions
    CLK->>R0A: identical event schedule by recorder_seq
    CLK->>R0B: identical event schedule by recorder_seq
    par run A
        R0A->>WA: deterministic job identities
        WA-->>R0A: completion permutation A
        R0A->>R0A: identity version policy disposition and owned commits
        R0A->>TRA: simulated or WouldSubmit effects only
        TRA-->>R0A: recorded or simulated observations
        R0A-->>CMP: DecisionTrace A plus timing evidence
    and run B isolated
        R0B->>WB: same jobs under different worker count and scheduler seed
        WB-->>R0B: completion permutation B
        R0B->>R0B: identity version policy disposition and owned commits
        R0B->>TRB: simulated or WouldSubmit effects only
        TRB-->>R0B: recorded or simulated observations
        R0B-->>CMP: DecisionTrace B plus timing evidence
    end
    alt exact semantic equality
        CMP->>CMP: confirm equal canonical decisions states and trace hash
    else divergence
        CMP->>CMP: report first divergent ordered cursor owner transition and input lineage
    end
```

| Field | Contract |
|---|---|
| Purpose | Prove canonical decisions are independent of transparent worker scheduling and isolated from Live. |
| Start trigger | Complete pinned Dataset, RunManifest, artifacts/config/formula and seed. |
| Participants | Dataset, ReplayClock, isolated Replay C0 instances, worker schedules, safe transport, comparator. |
| Ordered events | Recorded `recorder_seq` and mode timers feed each isolated run identically. |
| Hard dependencies | Complete inputs and explicit policy version; different policies are compared, not mislabeled identical. |
| Parallel regions | Worker schedules vary; each replay run owns separate mutable state. |
| Canonical owner | Isolated Replay C0 only; never Live Core/state/Transport. |
| Versions/deadlines | Dataset/build/config/model/formula/schema/policy/seed plus recorded closure evidence. |
| Error paths | Missing input, schedule divergence, stale result, hidden external service and production transport binding. |
| Related operations | `FOP-A05/A06/A08/F04/G07`; details `ARCH-MAP-027`. |
| Related refs | `ARCH-003/009/018/021`; `FUNC-022/025`; `CT-001..015`; `TEMP-023/026`. |
| Source authority | [Replay concurrency contract](../../_analysis/async_concurrency_architecture/CONCURRENCY_REPLAY_DETERMINISM_CONTRACT.md), [Recorder master](../../12_RECORDER_AND_REPLAY.md). |
| Validation status | CT/TEMP expectations documented; runtime trace comparisons not executed. |

<a id="arch-map-050"></a>
## 54. `ARCH-MAP-050` — Startup, reconnect, drain and shutdown

Parent: [`ARCH-MAP-024`](#arch-map-024).

```mermaid
sequenceDiagram
    participant LC as Ordered Lifecycle Owner
    participant IO as Feed Account Adapters
    participant BK as Book Metadata Clock
    participant RC as Reconciliation
    participant REC as Recorder
    participant C2 as Optional Workers
    LC->>LC: verify local build config schemas formulas artifacts
    LC->>REC: start bounded journal and health
    LC->>IO: connect and subscribe
    IO-->>BK: usable snapshots or explicit gaps
    BK-->>LC: readiness evidence only
    LC->>RC: orders then fills then balances
    RC-->>LC: CONSISTENT or UNRESOLVED
    alt all required current gates pass
        LC->>LC: one ordered READY transition
    else missing stale or unresolved
        LC->>LC: NON_READY or DEGRADED
    end
    opt reconnect
        IO-->>LC: disconnect/gap event
        LC->>LC: invalidate affected readiness and resync/reconcile
    end
    opt safe shutdown
        LC->>LC: DRAINING and stop new risk
        LC->>C2: cancel or supersede optional work
        LC->>IO: retain fills safety cancel query reconcile until bounded closure
        LC->>REC: bounded P0 drain and explicit complete/incomplete close
        LC->>LC: release ownership fence last
    end
```

| Field | Contract |
|---|---|
| Purpose | Tie connection, readiness, reconciliation, Recorder health and safe stop to ordered lifecycle decisions. |
| Start trigger | Process boot, reconnect/gap, operator stop, fatal health or restart after crash. |
| Participants | Lifecycle owner, adapters, Book/Metadata/Clock, Reconciliation, Recorder, optional workers. |
| Ordered events | BOOT → SYNCING → RECONCILING → READY/NON_READY; DRAINING → explicit STOP/incomplete. |
| Hard dependencies | Reconciliation/current readiness before new risk; unresolved exposure before ownership release. |
| Parallel regions | Dependency-safe connects/local preloads; optional work canceled without relying on cancellation for safety. |
| Canonical owner | One lifecycle/readiness transition owner; callbacks cannot publish READY. |
| Versions/deadlines | Build/config/schema/artifact/feed/account/checkpoint/health versions and calibrated drain limits. |
| Error paths | Connected-not-ready, feed gap, UNKNOWN, P0 threat, worker late result and drain timeout. |
| Related operations | `FOP-A01/A02/A03/A05/A06/A07/F06/G04/G05/G06`. |
| Related refs | `ARCH-003/009/015/019/021`; `FUNC-001/019/021/023/026/032`; `TEMP-024/025`. |
| Source authority | [Lifecycle contract](../../_analysis/async_concurrency_architecture/STARTUP_SHUTDOWN_CONCURRENCY_CONTRACT.md), [RunMode architecture](../../_analysis/pass13_master_architecture/RUNMODE_ARCHITECTURE_MATRIX.md). |
| Validation status | Documentary lifecycle specified; implementation, restart and shutdown fault tests missing. |

<a id="arch-map-051"></a>
## 55. `ARCH-MAP-051` — Failure containment router

Parent: [`ARCH-MAP-004`](#arch-map-004). Children:
[`ARCH-MAP-052`](#arch-map-052), [`ARCH-MAP-053`](#arch-map-053),
[`ARCH-MAP-054`](#arch-map-054) and [`ARCH-MAP-055`](#arch-map-055).

```mermaid
flowchart TB
    T["Typed failure or contradictory evidence"] --> CL{"Failure family"}
    CL -->|market data graph model| MD["Invalidate affected scope"]
    MD --> MDO["Data Book Graph Model or Capability owner"]
    MDO --> MDA["Reject narrow resync or recompute"]
    MDA --> MDR["Resume only on current compatible evidence"]

    CL -->|stale worker result| SW["C0 owner checks captured versions and deadline"]
    SW --> SWA["Discard trace and optionally recompute"]
    SWA --> SWR["No canonical mutation from stale completion"]

    CL -->|reservation conflict| RR["Reservation owner rejects or resizes"]
    RR --> RRA["No OrderIntent and no external effect"]
    RRA --> RRR["Fresh proposal and atomic claim required"]

    CL -->|ACK absent ambiguous send fill cancel race| EX["Execution owner retains uncertain lifecycle and claims"]
    EX --> EXA["Query contain recover and reconcile"]
    EXA --> EXR["Resume only after ordered proven facts"]

    CL -->|Recorder P0 infrastructure crash lifecycle| OP["Recorder Infra Risk or Lifecycle owner degrades"]
    OP --> OPA["Stop affected new risk preserve safety actions"]
    OPA --> OPR["Reconcile health and readiness before resume"]

    MDA --> EV["DecisionTrace health and incident evidence"]
    SWA --> EV
    RRA --> EV
    EXA --> EV
    OPA --> EV
```

| Field | Contract |
|---|---|
| Map ID | `ARCH-MAP-051` |
| Title | Failure containment router |
| Family | D — Risks, failures and Recovery |
| Domain | Cross-domain failure dispatch and containment |
| Depth | L1 domain router |
| Parent Map ID | `ARCH-MAP-004` |
| Canonical owner | The named owner of the affected state; this router owns no state |
| Inputs | Typed failure, contradictory evidence, timeout, version mismatch, health transition or lifecycle event |
| Outputs | Scoped rejection, degradation, Recovery/Reconciliation request, readiness transition and evidence |
| States read/modified | Reads dependency versions and health; only the affected named owner may modify its state |
| Dependencies | Data, Book, Graph, Capability, Risk, Reservation, Execution, Recorder, Infrastructure and Lifecycle contracts |
| Relevant versions | Source cursor, Book/Metadata/Fee/Precision/Graph/model/capability/account/claim/plan/effect/health versions as applicable |
| Class C0–C5 | C0 decides and commits; C2 may recompute proposals; C3 observes external effects; C4 records; C5 has no production authority |
| Transitions/errors | Trigger → affected state → owner → allowed action → next state → evidence-based resume condition |
| QF / SI / ARCH | `SI-001..015`, `SI-017`, `SI-023..029`; `ARCH-001..003`, `ARCH-006`, `ARCH-009..012`, `ARCH-015`, `ARCH-019..027` |
| Scenario/Test IDs | `FUNC-001/003/004/010/012..019/021/024/028/030..032`; `TEMP-005/006/008/010/013..016/020/021/024/025/028/029` |
| Exact source | [Failure architecture](11_FAILURE_CONTAINMENT_AND_DEGRADATION_ARCHITECTURE.md), [Risk Constitution](../../09_RISK_CONSTITUTION.md), [Execution master](../../10_EXECUTION_STATE_MACHINE.md), [Recorder master](../../12_RECORDER_AND_REPLAY.md) |
| Status | `LOGICAL_SPEC`; tests and implementation not verified |
| Open questions | Calibrated deadlines/capacities; `ARCH-019` durability boundary; `ARCH-026` Risk pair mapping; `ARCH-027` field-level reservation schema |

The router is descriptive navigation, not a new failure-state owner. A timeout or missing ACK never
proves non-execution, and a cancel request never releases a claim.

<a id="arch-map-052"></a>
## 56. `ARCH-MAP-052` — Market, data, graph and model degradation

Parents: [`ARCH-MAP-015`](#arch-map-015), [`ARCH-MAP-016`](#arch-map-016),
[`ARCH-MAP-017`](#arch-map-017), [`ARCH-MAP-018`](#arch-map-018) and
[`ARCH-MAP-024`](#arch-map-024).

```mermaid
flowchart TB
    IN["Payload rule generation worker or model observation"] --> V{"Current valid and supported?"}
    V -->|invalid payload gap stale book| BK["Book or Data owner marks affected market NON_READY"]
    BK --> BKA["Reject event or invalidate routes and resync"]
    BKA --> BKR["Resume after valid snapshot continuity freshness and admissibility"]

    V -->|fee or precision unknown incompatible| FP["Fee or Precision owner withholds known rule"]
    FP --> FPA["Reject economic result or order construction"]
    FPA --> FPR["Resume with effective point-in-time rule version"]

    V -->|stale or incomplete graph generation| GR["Graph owner keeps last compatible generation"]
    GR --> GRA["Reject candidate trace and rebuild off-side"]
    GRA --> GRR["Atomic publish only after graph route index coherence"]

    V -->|model absent corrupt OOD unsupported| MO["Model Artifact and Capability owners evaluate exact dependency"]
    MO --> MOD{"Capability requires model?"}
    MOD -->|yes| MOA["Disable or reject dependent scope"]
    MOD -->|no documented baseline| MOB["Use baseline path without model authority"]
    MOA --> MOR["Resume only after validated artifact and capability promotion"]
    MOB --> OUT["Typed current result"]

    BKR --> OUT
    FPR --> OUT
    GRR --> OUT
    MOR --> OUT
```

| Field | Contract |
|---|---|
| Map ID | `ARCH-MAP-052` |
| Title | Market, data, graph and model degradation |
| Family | D — Risks, failures and Recovery |
| Domain | Data, Book, Metadata/Fee/Precision, Graph/Routes, models and Capability |
| Depth | L2 failure behavior |
| Parent Map ID | `ARCH-MAP-015..018`, `ARCH-MAP-024`; failure parent `ARCH-MAP-051` |
| Canonical owner | Data/Book, Metadata/Fee/Precision, Graph/Route, Model Artifact and Capability owners by state family |
| Inputs | External payload, snapshot/delta continuity, point-in-time rule, generation result, artifact/support result |
| Outputs | Typed rejection, scoped non-readiness, invalidation, coherent generation, baseline or disabled dependent capability |
| States read/modified | Book readiness, rule state, Graph/Route generation, artifact registry and capability scope; each by its sole owner |
| Dependencies | Normalizer, Clock, Formula domain checks, ordered commit, validation and capability intersection |
| Relevant versions | RAW/schema/source cursor/time, Book, Metadata, Fee, Precision, Graph/Route/index generation, model/support and CapabilityManifest |
| Class C0–C5 | C0 state transitions; C1 bounded checks; C2 rebuild/proposal; C4 evidence; C5 research only |
| Transitions/errors | Invalid/gap/stale → NON_READY; unknown rule → typed reject; stale generation → discard; OOD/unsupported → dependent scope rejected |
| QF / SI / ARCH | QF input-domain and `QF-016` consumers; `SI-002/003/016/017/019/022/023/028/029`; `ARCH-002/007..010/013..017/022..025` |
| Scenario/Test IDs | `FUNC-001/003..010/024/029..031`; `A-01/A-03/A-07/A-08/A-14/A-16/A-20`; `TEMP-001..012/019..021/028` |
| Exact source | [Data Contracts](../../11_DATA_CONTRACTS.md), [Formula Book](../../04_FORMULA_BOOK.md), [decision pipeline](../../_analysis/pass13_master_architecture/DECISION_PIPELINE_MAP.md), [model/calibration pipeline](../../_analysis/pass13_master_architecture/MODEL_AND_CALIBRATION_PIPELINE.md) |
| Status | `LOGICAL_SPEC`; runtime behavior not verified |
| Open questions | `ARCH-011` fanout policy; `ARCH-013` implementation-time external revalidation; `ARCH-016` exact pre-sequence arbitration; `ARCH-023` search proof boundary |

An optional model failure cannot erase the documented baseline. Conversely, a capability that
explicitly depends on that model fails closed for only its dependent scope.

<a id="arch-map-053"></a>
## 57. `ARCH-MAP-053` — Execution uncertainty and Recovery containment

Parents: [`ARCH-MAP-020`](#arch-map-020) and [`ARCH-MAP-021`](#arch-map-021).

```mermaid
flowchart TB
    RP["Current authorized plan"] --> RS{"Atomic Reservation accepted?"}
    RS -->|no conflict stale or insufficient| RJ["Reservation owner rejects or resizes; no send"]
    RS -->|yes| SD["Execution owner creates OrderIntent"]
    SD --> TX["C3 Transport may transmit"]
    TX --> OB{"Ordered observation"}
    OB -->|ACK only| AK["Execution lifecycle advances; Inventory unchanged"]
    OB -->|timeout or ambiguous response| UN["Execution becomes pending or UNKNOWN; claims retained"]
    OB -->|unique fill| FL["Fill owner accepts once"]
    OB -->|cancel response racing fill| CR["Order proven observations; cancel request is not canceled"]
    FL --> PF{"Full or partial?"}
    PF -->|partial| UP["Inventory Reservation Execution update from actual quantity"]
    UP --> RT["Risk T3 then T4 on current state"]
    RT -->|safe viable| NX["New bounded continuation intent"]
    RT -->|unsafe unknown or unviable| RC["Recovery owner plans from current exposure"]
    UN --> Q["Reconciliation queries orders then fills then balances"]
    CR --> Q
    RC --> Q
    Q --> CO{"Consistent proven terminal state?"}
    CO -->|yes| RL["Owner releases or closes only proven claims"]
    CO -->|no| HL["Retain claims; halt or manual escalation"]
```

| Field | Contract |
|---|---|
| Map ID | `ARCH-MAP-053` |
| Title | Execution uncertainty and Recovery containment |
| Family | D — Risks, failures and Recovery |
| Domain | Reservation, Execution, Transport, Fill, Inventory, Recovery and Reconciliation |
| Depth | L2 failure and transition behavior |
| Parent Map ID | `ARCH-MAP-020`, `ARCH-MAP-021`; failure parent `ARCH-MAP-051` |
| Canonical owner | Separate Reservation, Execution, Fill/Account, Inventory, Recovery and Reconciliation owners |
| Inputs | Current authorization, reserved plan, transport observation, unique fill, cancel/status evidence and external query evidence |
| Outputs | Typed refusal, lifecycle transition, actual exposure update, continuation intent, Recovery plan or reconciled terminal proof |
| States read/modified | Reservation claims, five execution machines, FillLedger, Inventory, Recovery and Reconciliation state by their named owners |
| Dependencies | Current Risk, ordered ingress, unique identity/deduplication, Account Adapter, Clock/timers and safety-capable Transport |
| Relevant versions | Risk/plan/claim/account/Book/rule/effect/request/CLOID/OID/FillId/timer/reconciliation versions |
| Class C0–C5 | C0 commits; C1 validates; C2 prepares proposals only; C3 performs external effects; C4 records evidence |
| Transitions/errors | Reservation reject; ACK without fill; ambiguous submit → `UNKNOWN`; partial fill; cancel/fill race; Recovery failure; unresolved reconciliation |
| QF / SI / ARCH | `SI-004..015`, `SI-018/021/025/026/028/029`; `ARCH-003/006/009/012/013/015/024/026..029` |
| Scenario/Test IDs | `FUNC-012..020/026/027/032`; `A-02/A-04/A-05/A-11/A-17..A-19`; `TEMP-013..018/022..027`; `CT-006..009` |
| Exact source | [Execution master](../../10_EXECUTION_STATE_MACHINE.md), [execution pipeline](06_EXECUTION_RECOVERY_AND_RECONCILIATION_PIPELINE.md), [Risk Constitution](../../09_RISK_CONSTITUTION.md), [effect contract](../../_analysis/async_concurrency_architecture/ASYNC_EFFECT_EXECUTOR_CONTRACT.md) |
| Status | `LOGICAL_SPEC`; state-machine and fault evidence not executed |
| Open questions | `ARCH-026` Risk pair interpretation and `ARCH-027` field-level `RiskReservation` schema remain open; external exchange semantics require dated revalidation |

Neither transmission timeout nor cancellation request is terminal proof. Claims remain held until the
owning state machines can derive a proven terminal outcome from ordered observations and reconciliation.

<a id="arch-map-054"></a>
## 58. `ARCH-MAP-054` — Recorder, infrastructure and crash/restart containment

Parents: [`ARCH-MAP-023`](#arch-map-023) and [`ARCH-MAP-024`](#arch-map-024).

```mermaid
flowchart TB
    EV["P0 canonical evidence including accepted fill"] --> CM["Owning reducer applies immediate canonical fact"]
    EV --> HQ{"Bounded Recorder handoff accepted?"}
    HQ -->|yes volatile custody only| WR["C4 writer chunks checksums and persists"]
    WR --> DU{"Physical durability proven by selected boundary?"}
    DU -->|yes| MF["Finalize manifest and archive evidence"]
    DU -->|no crash disk or torn write| GP["Explicit incomplete artifact or durability gap"]
    HQ -->|threat or refusal| RH["Recorder health degrades and gap is explicit"]
    RH --> RK["Risk stops affected new risk; safety actions remain"]
    GP --> RK
    CR["Crash restart or ownership change"] --> BO["Verify build config schema artifact ownership fence"]
    BO --> CP["Load valid checkpoint only as accelerator"]
    CP --> RP["Replay durable journal and detect gaps"]
    RP --> RE["Reconcile orders then fills then balances"]
    RE --> OK{"Consistent current readiness and Recorder health?"}
    OK -->|yes| RD["Ordered READY transition"]
    OK -->|no| NR["NON_READY DEGRADED or UNSAFE; retain containment"]
    MF --> AR["Archive or retention work"]
    AR -.->|failure does not block C0| RH
```

| Field | Contract |
|---|---|
| Map ID | `ARCH-MAP-054` |
| Title | Recorder, infrastructure and crash/restart containment |
| Family | D — Risks, failures and Recovery |
| Domain | Recorder, Infrastructure, Lifecycle, Risk and Reconciliation |
| Depth | L2 failure and restart behavior |
| Parent Map ID | `ARCH-MAP-023`, `ARCH-MAP-024`; failure parent `ARCH-MAP-051` |
| Canonical owner | Domain reducers own immediate facts; Recorder owns evidence state; Lifecycle owns readiness; Risk owns activity restriction |
| Inputs | P0–P3 evidence, handoff status, storage result, health event, checkpoint/journal/manifest and restart observations |
| Outputs | Durable or explicitly incomplete evidence, health/degradation event, stop-new-risk decision and reconciled readiness |
| States read/modified | Canonical fact by domain owner; RecorderState, InfraState, lifecycle/readiness and Risk state by their sole owners |
| Dependencies | Bounded priority queues, checksums/manifests, valid checkpoint, ownership fencing, deterministic replay and external reconciliation |
| Relevant versions | Recorder sequence/priority/chunk/checksum/manifest/schema/build/config/checkpoint/account/health/ownership-fence versions |
| Class C0–C5 | C0 applies facts/readiness; bounded handoff crosses to C4; archive is C4; external queries are C3 |
| Transitions/errors | Handoff threat, disk full, torn write, crash before durability, invalid manifest, gap, split ownership, unresolved reconciliation |
| QF / SI / ARCH | `SI-001/006..010/014/016/017/025..029`; `ARCH-001/003/012/015/018..021/028/029` |
| Scenario/Test IDs | `FUNC-019/021/022/025/028/032`; `A-03/A-09/A-15..A-17/A-24`; `RAW-ORDER-05..07`; `TEMP-017/018/022..025/029` |
| Exact source | [Recorder master](../../12_RECORDER_AND_REPLAY.md), [Recorder background I/O](../../_analysis/async_concurrency_architecture/RECORDER_BACKGROUND_IO_CONTRACT.md), [lifecycle contract](../../_analysis/async_concurrency_architecture/STARTUP_SHUTDOWN_CONCURRENCY_CONTRACT.md), [failure matrix](../../_analysis/async_concurrency_architecture/FAILURE_AND_DEGRADATION_MATRIX.md) |
| Status | `LOGICAL_SPEC`; `ARCH-019` physical durability proof remains unimplemented |
| Open questions | Exact durability acknowledgement boundary, queue capacities/deadlines, ingress arbitration and cross-recorder merge policy |

Accepted volatile handoff and physical durability remain distinct. A checkpoint accelerates recovery;
it never replaces the durable journal plus reconciliation, and archive failure cannot block C0.

<a id="arch-map-055"></a>
## 59. `ARCH-MAP-055` — Risk T0–T5, kill and degraded-mode gates

Parents: [`ARCH-MAP-020`](#arch-map-020) and [`ARCH-MAP-044`](#arch-map-044).

```mermaid
flowchart LR
    O["Opportunity candidate"] --> T0["T0 opportunity eligibility"]
    T0 -->|eligible only| T1["T1 before resource reservation"]
    T1 -->|authorized bounded claim| RS["Atomic Reservation"]
    RS --> PL["Current ExecutionPlan"]
    PL --> T2["T2 immediately before send"]
    T2 -->|allowed action bounds versions all coherent| SD["OrderIntent to C3 Transport"]
    SD --> FL["Unique actual fill observation"]
    FL --> T3["T3 after fill on actual exposure"]
    T3 --> T4["T4 before every next leg"]
    T4 -->|maker order rests| T5["T5 repeated while maker rests"]
    T5 -->|still current| T5
    T4 -->|next leg authorized| SD

    KS["Kill switch health capability or version invalidation"] --> ST{"Risk or Infra state"}
    ST -->|HEALTHY and NORMAL| T0
    ST -->|DEGRADED CAUTION or RISK_OFF| NA["Narrow or stop new risk; preserve cancel Recovery reconciliation"]
    ST -->|UNSAFE or HALT| HA["No new risk; contain existing exposure"]
    NA --> RV["Resume only after current evidence and owner transition"]
    HA --> RV

    T0 --> FC["Any stale unknown contradictory or unsupported input fails closed"]
    T1 --> FC
    T2 --> FC
    T3 --> FC
    T4 --> FC
    T5 --> FC
```

| Field | Contract |
|---|---|
| Map ID | `ARCH-MAP-055` |
| Title | Risk T0–T5, kill and degraded-mode gates |
| Family | D — Risks, failures and Recovery; cross-link to C temporal architecture |
| Domain | Risk, Sizing, Reservation, Execution, Capability, Infrastructure and Operations |
| Depth | L2 gate sequence and failure behavior |
| Parent Map ID | `ARCH-MAP-020`, `ARCH-MAP-044`; failure parent `ARCH-MAP-051` |
| Canonical owner | Risk owns decision/state; Reservation owns claims; Execution owns lifecycle; Infra owns `HEALTHY/DEGRADED/UNSAFE` observations |
| Inputs | Opportunity, current size/support, state versions, health/capability, reservation result, actual fill and resting-order evidence |
| Outputs | Typed RiskDecision, bounded claim/send permission, stop/narrow action, Recovery-only posture or resumed evaluation |
| States read/modified | Reads Book/account/inventory/claims/health/capability; modifies only Risk-owned state/decision record |
| Dependencies | Validated Sizing, compatible versions, hard gates, CapabilityManifest, current Reservations and actual-fill state |
| Relevant versions | Book/Graph/Fee/Precision/model/support/account/inventory/Risk/rule/capability/claim/plan/timer |
| Class C0–C5 | Risk decisions/claims/effects commit through C0; C1 evaluates bounded gates; C2/C5 results are proposals/evidence only |
| Transitions/errors | T0→T1→Reservation→T2→send→T3→T4; optional repeated T5; kill/degraded state narrows authority; contradiction fails closed |
| QF / SI / ARCH | Sizing QF boundaries including `QF-075..077`; `SI-001..005/008/010..015/018/022..025/028/029`; `ARCH-002/006/009/019/023..027` |
| Scenario/Test IDs | `FUNC-003/010..018/021/023/024/026/030..032`; `A-05/A-07/A-11/A-12/A-14/A-16..A-19/A-23/A-24`; `TEMP-011..016/020/021/024..027` |
| Exact source | [Risk Constitution](../../09_RISK_CONSTITUTION.md), [Risk/Capital pipeline](08_INVENTORY_CAPITAL_RISK_AND_ALLOCATION_PIPELINE.md), [hot-path dependency DAG](../../_analysis/async_concurrency_architecture/HOT_PATH_DEPENDENCY_DAG.md), [RunMode matrix](../../_analysis/pass13_master_architecture/RUNMODE_ARCHITECTURE_MATRIX.md) |
| Status | `LOGICAL_SPEC`; no Live or capital authorization |
| Open questions | `ARCH-026` exact `allowed/action` mapping is `OPEN_HUMAN_DECISION`; contradictory/unresolved combinations cannot authorize |

Risk is evaluated both before and after Sizing at different gates: T0 performs opportunity eligibility,
T1 consumes supported sizing before reservation, and T2 revalidates immediately before an effect.
Actual fills alone feed T3/T4 continuation decisions.

<a id="arch-map-056"></a>
## 60. `ARCH-MAP-056` — Evidence-to-capability governance

Parent: [`ARCH-MAP-005`](#arch-map-005). Children:
[`ARCH-MAP-057`](#arch-map-057), [`ARCH-MAP-058`](#arch-map-058) and
[`ARCH-MAP-059`](#arch-map-059).

```mermaid
flowchart TB
    CT["Canonical contract and exact scope"] --> TS["Scenario and test family"]
    TS --> EV["Versioned positive and negative evidence"]
    EV --> VD{"Validation disposition"}
    VD -->|FAIL BLOCKED or incomplete| NO["No activation"]
    VD -->|candidate PASS| HR["Explicit human review and approval"]
    HR -->|not approved| NO
    HR -->|approved exact scope| CM["CapabilityManifest or approved configuration"]
    CM --> IX["Intersection: build config artifact license mode readiness health"]
    IX --> RK["Current Risk gates"]
    RK --> RS["Atomic Reservation"]
    RS --> FX["Authorized effect in exact RunMode and scope"]

    SC["Scientific result model worker dashboard"] -.->|evidence only| EV
    SC -.->|never direct permission| NO
    CP["Capital authorization"] --> IX
    DV["Development authorization"] --> CM
```

| Field | Contract |
|---|---|
| Map ID | `ARCH-MAP-056` |
| Title | Evidence-to-capability governance |
| Family | E — Validation, evidence and governance |
| Domain | Validation, Capability, Deployment, Risk and authorization boundaries |
| Depth | L1 governance router |
| Parent Map ID | `ARCH-MAP-005` |
| Canonical owner | Validation owns disposition/evidence rules; Capability owns admitted scope; human authority approves; Risk remains runtime safety owner |
| Inputs | Canonical contract, scenarios/tests, exact evidence, human decision, build/config/artifact/license/mode/readiness/health and capital scope |
| Outputs | Rejected/incomplete disposition or exact admitted capability subject to current runtime gates |
| States read/modified | Validation record, CapabilityManifest, deployment/readiness and Risk state by their respective owners |
| Dependencies | Source authority matrix, validation matrix, phase/evidence map, RunMode matrix and human review records |
| Relevant versions | Contract/source/build/config/schema/formula/model/dataset/seed/test/evidence/manifest/license/mode/capital-scope versions |
| Class C0–C5 | C5 produces research evidence; C4 closes artifacts; governance admits versions; C0/C1 enforce runtime intersection |
| Transitions/errors | Evidence incomplete/failed → no activation; approval absent → no activation; dependency loss → narrower permission, never wider |
| QF / SI / ARCH | `SI-015..017/019/022..029`; `ARCH-002/003/005/008..011/013/019/020/023..026` |
| Scenario/Test IDs | `FUNC-006/007/010/011/013/020/022..026/030/031`; `A-08..A-14/A-20/A-23/A-24`; named Unit, Golden, Property, Integration/contract, Replay, Fault injection, Load, Performance, Shadow, Micro-live and Chaos/drill families (no family IDs are defined) |
| Exact source | [Validation Matrix](../../16_VALIDATION_MATRIX.md), [RunMode/capability spec](09_RUNMODES_CAPABILITY_ACTIVATION_AND_VALIDATION.md), [phase-to-evidence map](../../_analysis/pass12_build_validate_scale/TECHNICAL_PHASE_TO_EVIDENCE_STAGE_MAP.md), [source authority](../../_analysis/SOURCE_AUTHORITY_MATRIX.md) |
| Status | `LOGICAL_SPEC`; human approval and implementation evidence remain absent unless separately recorded |
| Open questions | Exact future approved scope and capital ceiling are deliberately `UNSPECIFIED`; they require explicit human decisions |

Scientific or dashboard output can enter the evidence path only. It cannot skip Validation, human
approval, Capability, current Risk, Reservation or RunMode isolation.

<a id="arch-map-057"></a>
## 61. `ARCH-MAP-057` — M0–M5, RunMode and capital separation

Parents: [`ARCH-MAP-005`](#arch-map-005) and [`ARCH-MAP-024`](#arch-map-024).

```mermaid
flowchart LR
    M0["M0 SPECIFIED\nno runtime permission or trading capital"] -->|local deterministic evidence plus explicit audited promotion| M1["M1 UNIT VALIDATED\nno trading capital"]
    M1 -->|deterministic point-in-time evidence plus explicit audited promotion| M2["M2 REPLAY VALIDATED\nisolated state no production transport"]
    M2 -->|live no-effect evidence plus explicit audited promotion| M3["M3 SHADOW VALIDATED\nLive observations no production effects"]
    M3 -->|explicit audited scope readiness plan and capital approval| M4["M4 MICRO-LIVE VALIDATED\nbounded probe only"]
    M4 -->|sustained exact-scope evidence and new approval| M5["M5 LIVE VALIDATED\nexact bounded reversible scope"]

    RM["RunMode selection"] --> RP["Replay Transport emulator or disabled"]
    RM --> PP["Paper simulated effects"]
    RM --> SP["Shadow no production effects"]
    RM --> MP["MicroLive production transport only within exact scope"]
    RM --> LP["Live production transport only within exact scope"]

    CA["Separate capital authorization"] --> M4
    CA --> M5
    CP["Capability plus readiness plus Risk"] --> M4
    CP --> M5
```

| Field | Contract |
|---|---|
| Map ID | `ARCH-MAP-057` |
| Title | M0–M5, RunMode and capital separation |
| Family | E — Validation, evidence and governance |
| Domain | Maturity, RunMode, Deployment, Capability and capital authorization |
| Depth | L2 governance progression |
| Parent Map ID | `ARCH-MAP-005`, `ARCH-MAP-024`; governance parent `ARCH-MAP-056` |
| Canonical owner | Validation governs evidence stage; Deployment/Capability govern admitted runtime scope; human authority governs promotion and capital |
| Inputs | Stage evidence, explicit approval, RunMode, transport selection, capability/readiness/Risk intersection and capital scope |
| Outputs | Current maturity disposition and mode-specific allowed/forbidden effect boundary |
| States read/modified | Maturity/evidence, RunMode, capability and capital authorization records by their respective owners; no diagram-owned state |
| Dependencies | Technical phases, validation stages, isolated Replay, Shadow observation boundary, production Transport controls and Risk |
| Relevant versions | Stage/evidence/build/config/dataset/artifact/manifest/mode/license/readiness/Risk/capital-scope versions |
| Class C0–C5 | M0–M1 documentation/development; M2 isolated C0 Replay; M3 observation without production effect; M4–M5 bounded C0/C3 only when authorized |
| Transitions/errors | Promotion needs new evidence and explicit approval; failed/missing gate blocks or rolls scope back without undoing exchange facts |
| QF / SI / ARCH | `SI-015..017/022..029`; `ARCH-002/003/005/010/019/021/024..026` |
| Scenario/Test IDs | `FUNC-010/013/022..026/030/032`; `A-03/A-04/A-09/A-10/A-14/A-15/A-23/A-24`; `REPLAY-ISO-01..04` |
| Exact source | [RunMode matrix](../../_analysis/pass13_master_architecture/RUNMODE_ARCHITECTURE_MATRIX.md), [validation master](../../16_VALIDATION_MATRIX.md), [technical/evidence map](../../_analysis/pass12_build_validate_scale/TECHNICAL_PHASE_TO_EVIDENCE_STAGE_MAP.md) |
| Status | `LOGICAL_SPEC`; no maturity, Live or capital promotion is granted by this map |
| Open questions | Future promotion decisions, exact MicroLive/Live scope and capital ceilings are `UNSPECIFIED` until human approval |

Maturity is not automatic. Replay and Shadow have no production order path; MicroLive and Live need
both exact capability permission and a separately approved capital scope.

<a id="arch-map-058"></a>
## 62. `ARCH-MAP-058` — Contract-to-test-to-evidence trace

Parents: [`ARCH-MAP-005`](#arch-map-005) and [`ARCH-MAP-056`](#arch-map-056).

```mermaid
flowchart TB
    SA["Normalized source authority"] --> CC["Canonical owning contract"]
    CC --> OP["FOP logical operation and FUNC scenario"]
    OP --> AR["ARCH disposition and preserved OPEN status"]
    AR --> TF["Scenario and test family"]
    TF --> AT["Versioned artifact trace and expected result"]
    AT --> VR{"Validation review"}
    VR -->|PASS candidate| HU["Human decision"]
    VR -->|FAIL BLOCKED NOT_RUN| BK["Gap backlog and no activation"]
    AR -->|contradiction or OPEN decision| BK
    HU -->|approved exact scope| CA["Capability or configuration admission"]
    HU -->|not approved| BK
```

| Field | Contract |
|---|---|
| Map ID | `ARCH-MAP-058` |
| Title | Contract-to-test-to-evidence trace |
| Family | E — Validation, evidence and governance |
| Domain | Documentary authority, operations, ARCH dispositions, scenarios, tests and approval evidence |
| Depth | L2 traceability chain |
| Parent Map ID | `ARCH-MAP-005`, `ARCH-MAP-056` |
| Canonical owner | Owning contract controls semantics; Validation controls evidence disposition; human authority controls approval |
| Inputs | Source authority, contract, FOP/FUNC/ARCH/scenario IDs, test family, expected result and evidence artifact |
| Outputs | Inspectable trace, explicit gap or exact approved scope |
| States read/modified | Documentary registries and validation records only; no production/economic state |
| Dependencies | Prompt 1 ARCH matrix, Prompt 2 function/scenario matrices, Prompt 3 CT/TEMP register, test-family matrix and evidence-stage map |
| Relevant versions | Source/contract/test/dataset/build/config/schema/formula/model/seed/evidence/approval versions |
| Class C0–C5 | `NOT_APPLICABLE` to documentary trace; mapped runtime operations retain their own class |
| Transitions/errors | Missing link, contradictory source, unavailable scenario, failed test or `OPEN` decision → explicit backlog/no activation |
| QF / SI / ARCH | `QF-001..110`, `SI-001..029`, `ARCH-001..029` as selected by each trace row |
| Scenario/Test IDs | `A-01..A-24`, `FUNC-001..032`, `CT-001..015`, `TEMP-001..029`, `RAW-ORDER-01..07`, `REPLAY-ISO-01..04`; test families are named but have no IDs |
| Exact source | [Prompt 1 report](../../_analysis/f2_final_integration/PROMPT1_GLOBAL_ARCHITECTURE_CORRECTION_REPORT.md), [Prompt 2 report](../../_analysis/f2_final_integration/PROMPT2_FUNCTIONAL_ARCHITECTURE_CORRECTION_REPORT.md), [Prompt 3 contract](../../_analysis/async_concurrency_architecture/CONCURRENCY_REPLAY_DETERMINISM_CONTRACT.md), [test families](../../_analysis/pass10_validation_operations/TEST_FAMILY_MATRIX.md) |
| Status | `LOGICAL_SPEC`; link presence is verifiable, behavioral evidence remains separately required |
| Open questions | Prompt 5/6 artifacts named by Prompt 4 are not present as explicitly named deliverables; future normalization/rules work must recertify this trace without retroactive claims |

The traceability index in [16 — Deep Map Navigation and Traceability](16_DEEP_MAP_NAVIGATION_AND_TRACEABILITY.md)
provides the concrete `Map ↔ Module ↔ Function ↔ Contract ↔ ARCH ↔ Scenario/Test` rows.

<a id="arch-map-059"></a>
## 63. `ARCH-MAP-059` — Research, Future and disabled-capability isolation

Parents: [`ARCH-MAP-005`](#arch-map-005), [`ARCH-MAP-010`](#arch-map-010) and
[`ARCH-MAP-024`](#arch-map-024).

```mermaid
flowchart TB
    C5["C5 Research strategy discovery F4 advanced models"] --> RA["Research-only datasets artifacts and reports"]
    RA --> VE["Validation and falsification evidence"]
    VE --> HR{"Explicit human review"}
    HR -->|not approved or insufficient| RO["RESEARCH FUTURE DISABLED or UNAUTHORIZED remains isolated"]
    HR -->|approved immutable version and exact dependency| AM["Admitted artifact or scoped CapabilityManifest"]
    AM --> LB["Live boundary resolves version without shared mutable state"]
    LB --> RK["Current Risk Reservation and RunMode gates"]

    RO -.->|cannot reach| PT["Production Transport orders or capital"]
    C5 -.->|no shared Account Inventory Reservation Execution or Risk state| LS["Current V1 Live Core"]
    AM -.->|proposal only until gates pass| LS
    BASE["Documented current V1 baseline"] --> LS
```

| Field | Contract |
|---|---|
| Map ID | `ARCH-MAP-059` |
| Title | Research, Future and disabled-capability isolation |
| Family | E — Validation, evidence and governance |
| Domain | Research, optional models/strategies, artifact admission, Capability and Live isolation |
| Depth | L2 scope and authorization boundary |
| Parent Map ID | `ARCH-MAP-005`, `ARCH-MAP-010`, `ARCH-MAP-024`; governance parent `ARCH-MAP-056` |
| Canonical owner | Research owns research artifacts only; Model Artifact/Capability owners admit exact versions; Live owners retain all canonical state |
| Inputs | Research dataset/config/seed, candidate artifact, falsification/validation evidence and explicit human approval |
| Outputs | Research evidence, rejected/disabled candidate or immutable admitted version subject to Live gates |
| States read/modified | Research state is isolated; no shared mutable Account, Inventory, Reservation, Execution or Risk state |
| Dependencies | Dataset provenance, no-lookahead, reproducibility, model lifecycle, Validation, Capability, RunMode and Risk |
| Relevant versions | Dataset/run/build/config/schema/formula/model/feature/seed/manifest/capability and approval scope |
| Class C0–C5 | Research is C5; artifact closure is C4; admitted Live use still crosses normal C0/C1/C3 gates |
| Transitions/errors | Missing provenance, failed falsifier, OOD/unsupported scope, absent approval or disabled capability → no Live dependency/effect |
| QF / SI / ARCH | `SI-015..017/019/022..024/027..029`; `ARCH-002/003/005/009/010/024/025` |
| Scenario/Test IDs | `FUNC-010/023/024/026/030`; `A-08..A-14/A-20/A-23/A-24`; `REPLAY-ISO-01..04` |
| Exact source | [Future boundaries](12_CURRENT_V1_FUTURE_BOUNDARIES_AND_EVOLUTION.md), [strategy research](../strategy-research/README.md), [Validation Matrix](../../16_VALIDATION_MATRIX.md), [model/calibration pipeline](../../_analysis/pass13_master_architecture/MODEL_AND_CALIBRATION_PIPELINE.md) |
| Status | `RESEARCH` or `FUTURE` by capability; current V1 baseline remains `LOGICAL_SPEC` |
| Open questions | Exact future promotion, implementation and capital decisions are `UNSPECIFIED` and require separate approval |

Research and Future components may generate knowledge, not production authority. Admission of an
immutable artifact never bypasses current capability, Risk, Reservation, RunMode or capital gates.

<a id="arch-map-060"></a>
## 64. `ARCH-MAP-060` — Technical phase, evidence stage and maturity dependency

Parents: [`ARCH-MAP-005`](#arch-map-005), [`ARCH-MAP-056`](#arch-map-056),
[`ARCH-MAP-057`](#arch-map-057) and [`ARCH-MAP-058`](#arch-map-058).

```mermaid
flowchart TB
    subgraph PHASES["Technical dependency axis — 26 phases"]
        P1["P1 Domain Types and Schemas"] --> P2_7["P2-P7 Adapters Recorder Book Rules Graph Routes NetConvert Formula"]
        P2_7 --> P8_18["P8-P18 Replay Opportunity Account Inventory Reservations Risk Execution Recovery Quant Atlas Sizing Simulator"]
        P8_18 --> P19["P19 Shadow"]
        P19 --> P20["P20 Micro-live TT"]
        P20 --> P21_23["P21-P23 Participants Advanced Simulator MT MTT"]
        P21_23 --> P24_25["P24 Portfolio and P25 Bridge"]
        P24_25 --> P26["P26 Scaling"]
    end

    subgraph EVIDENCE["Canonical Evidence Stages 1-21"]
        E1_5["E1-E5 SPECIFY OBSERVE-RECORD RECONSTRUCT MAP IDENTIFY"] --> E6["E6 REPLAY"]
        E6 --> E7["E7 SIMULATE"]
        E7 --> E8_10["E8-E10 SHADOW LIVE Predicted-vs-Actual preparation Learn Competition-Survival"]
        E8_10 --> E11["E11 MICRO-LIVE approved probe only"]
        E11 --> E12_13["E12 Validate TT and E13 Validate TTT"]
        E12_13 --> E14_15["E14 Maker Intelligence and E15 Validate MT-MTT"]
        E14_15 --> E16_18["E16 Capital Intelligence E17 Portfolio E18 Bridge"]
        E16_18 --> E19_21["E19 Horizontal E20 Vertical E21 Infrastructure Scale"]
    end

    P1 -->|primary evidence| E1_5
    P2_7 -->|primary evidence| E1_5
    P8_18 -->|Replay and simulation evidence| E6
    P8_18 -->|forecast and sizing evidence| E7
    P19 -->|live no-effect evidence| E8_10
    P20 -->|first possible intentional capital under immutable limits| E11
    P21_23 -->|consumer-specific evidence only| E8_10
    P21_23 -->|maker and route validation| E14_15
    P24_25 -->|separate scoped evidence| E16_18
    P26 -->|scaling evidence cannot raise permission by itself| E19_21

    E1_5 --> M0["M0 SPECIFIED or M1 UNIT VALIDATED per exact component evidence"]
    E6 --> M2["M2 REPLAY VALIDATED exact scope"]
    E7 --> M2
    E8_10 --> M3["M3 SHADOW VALIDATED exact scope"]
    E11 --> M4["M4 MICRO-LIVE VALIDATED bounded probe scope"]
    E12_13 --> M4
    E14_15 --> M4
    E16_18 --> M4
    E19_21 --> M5["M5 LIVE VALIDATED bounded reversible exact scope"]

    M0 --> AP["Explicit audited promotion decision"]
    M2 --> AP
    M3 --> AP
    M4 --> AP
    M5 --> AP
    CAP["Separate capital authorization"] --> AP
    AP --> CM["CapabilityManifest restrictions and current runtime intersection"]
    CM --> RK["Current Risk and Reservation gates"]
```

| Field | Contract |
|---|---|
| Map ID | `ARCH-MAP-060` |
| Title | Technical phase, evidence stage and maturity dependency |
| Family | E — Validation, evidence and governance |
| Domain | Technical roadmap, scientific/operational evidence, maturity, Capability and capital permission |
| Depth | L2 governance dependency crosswalk |
| Parent Map ID | `ARCH-MAP-005`, `ARCH-MAP-056`, `ARCH-MAP-057`, `ARCH-MAP-058` |
| Canonical owner | Roadmap defines dependency order; Validation owns evidence disposition; human/authorized approver owns promotion; Capability owns admitted scope |
| Inputs | Technical phase completion evidence, exact evidence-stage artifacts, dependency maturity, approval and separate capital scope |
| Outputs | Stage/maturity disposition, explicit blocker or exact CapabilityManifest input; never an order permission by itself |
| States read/modified | Documentary roadmap/evidence/promotion records only; no economic or exchange state |
| Dependencies | All critical technical dependencies, stage exit criteria, M0–M5 rules, current readiness, Risk and capital authority |
| Relevant versions | Phase/requirement/test/build/config/dataset/schema/formula/model/infra/evidence/approval/capability versions |
| Class C0–C5 | Documentary governance is `NOT_APPLICABLE`; runtime consumers retain C0–C5 classes; Research evidence remains C5 |
| Transitions/errors | Phase complete without required evidence, missing dependency, unsupported scope or absent approval → no promotion; demotion remains possible |
| QF / SI / ARCH | `SI-015..017/022..029`; `ARCH-005/010/019/020/023..026`; formulas remain owned by QF contracts |
| Scenario/Test IDs | `A-20/A-22..A-24`; `FUNC-006/010/022..026/030..032`; named Validation test families and stage exit criteria |
| Exact source | [Technical phase/evidence crosswalk](../../_analysis/pass12_build_validate_scale/TECHNICAL_PHASE_TO_EVIDENCE_STAGE_MAP.md), [Evidence Stage Matrix](../../_analysis/pass12_build_validate_scale/EVIDENCE_STAGE_MATRIX.md), [Validation Matrix](../../16_VALIDATION_MATRIX.md), [build/validate/scale roadmap](../../19_BUILD_VALIDATE_SCALE_ROADMAP.md) |
| Status | `LOGICAL_SPEC`; no phase, maturity, Live or capital promotion is granted by this map |
| Open questions | Exact future promotion/capital scopes remain `UNSPECIFIED`; Prompt 5/6 recertification remains pending |

The PASS 12 source uses historical zero-based evidence indices `0..20`; this map uses the canonical
one-based ordinals `1..21`. The two axes are not one-to-one, and a component cannot exceed the
minimum maturity of its critical dependencies. Phase completion, elapsed time or evidence-stage
entry never self-promotes a capability.

## 65. Known open documentary boundaries

The atlas intentionally preserves these unresolved or review-scoped boundaries rather than drawing
an invented solution:

- the exact `RiskDecision.action` to compatibility-boolean mapping;
- the exact field-level `RiskReservation` schema;
- calibrated Recorder capacities, durability acknowledgment and failure deadlines;
- the ingress source-priority table and cross-recorder merge policy;
- implementation evidence for atomic Graph/Route generation publication;
- explicit Accounting record identity/version in the state-ownership inventory;
- current external exchange semantics, which require dated revalidation at implementation time.

These are inputs to future approved correction or implementation passes, not permissions created by
the diagrams.
