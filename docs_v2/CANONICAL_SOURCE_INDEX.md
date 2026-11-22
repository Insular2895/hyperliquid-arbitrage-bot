# Canonical Source Index

`DOCUMENTATION STATUS: PROVISIONAL NORMALIZATION — PRECONDITION_NOT_MET — HUMAN REVIEW REQUIRED`

This is the single compact entry point for documentary authority and Codex navigation. It does
not replace any master, deep specification, scenario register, DecisionRecord or review gate.
No document in the current working snapshot has proven `CANONICAL_APPROVED` status: the exact
candidate has not been selected and approved in a valid human DecisionRecord.

The navigation below is retained as a reversible documentary draft. Prompt 1–3 artifacts are
structurally present, but their reports still require human review; therefore this index cannot be
treated as a completed normalization or as evidence that Prompt 5 prerequisites were approved.

The `DOM-*` identifiers below are navigation keys only. They are not modules, requirements,
formulas, invariants, implementation tickets or permissions.

## 1. Reading and authority rules

### 1.1 Precedence

For one responsibility, read in this order:

1. the owning root master under `docs_v2/`;
2. its linked deep specification and active cross-domain support contract;
3. the applicable validation/scenario specification;
4. navigation-only indexes or atlases;
5. historical analysis only when provenance, ambiguity or a previous decision must be inspected.

The [Source Authority Matrix](_analysis/SOURCE_AUTHORITY_MATRIX.md) determines which of the eight
original sources prevails; this index determines where the resulting active documentary contract
is found. Recency alone never establishes authority.

| Classification | Meaning in this snapshot |
|---|---|
| `CANONICAL_CANDIDATE` | Domain-owning contract proposed for human approval; not approved or implemented by this label |
| `CANONICAL_APPROVED` | Requires a valid exact-snapshot DecisionRecord; current count is zero |
| `CANONICAL_SUPPORT` | Detailed candidate specification constrained by its owning master |
| `NAVIGATION_ONLY` | Index, README, atlas or map; no independent semantic/economic authority |
| `VALIDATION_SPECIFICATION` | Scenario, assertion, vector or expected evidence; specification is not execution |
| `HISTORICAL_EVIDENCE` | Audit, report, source trace or superseded lineage; not an active rule by default |
| `OPEN_OR_CONDITIONAL` | Calibration, learned artifact, external fact, implementation choice, deferred scope or policy decision still gated |

`SPECIFIED != IMPLEMENTED != VALIDATED != AUTHORIZED`. A formula remains Formula-owned; Risk owns
permission; Execution and the observed exchange/account facts own execution truth; Data owns
schemas/provenance; Recorder/Replay owns evidence order/reproducibility; Validation owns evidence
disposition; no index or diagram changes those boundaries.

### 1.2 Conflict and missing-information rule

When two documents appear incompatible:

1. identify the exact responsibility and both passages;
2. resolve the owner in the domain matrix below;
3. inspect the [Prompt 1 ARCH disposition](#7-archscenario-crosswalk) and the relevant correction;
4. prefer the owning contract only when the authority chain proves it;
5. otherwise record `CONFLICT_PENDING_REVIEW` and use the documented fail-closed or disabled scope.

An absent field stays `UNSPECIFIED` or `OPEN`; a changing exchange/provider fact stays
`EXTERNAL_REVALIDATION`. Do not infer a constant, policy, schema or favorable behavior.

### 1.3 Progressive loading for Codex

| Level | Load |
|---|---|
| L0 — orientation | this index, the applicable `DOM-*` row and current governance status |
| L1 — contract | only the owning master and relevant deep-spec README/file |
| L2 — dependencies | interface, state/event ownership and cross-domain invariant catalogs |
| L3 — tests | the exact scenario register, QF/SI references and expected evidence |
| L4 — history | Prompt reports, PASS/CORR analysis and original source trace only for ambiguity/provenance |

## 2. Fast entry points

| Need | Entry point | Classification |
|---|---|---|
| Current review and authorization | [Final Human Review — Start Here](_review/00_REVIEW_START_HERE.md) | `NAVIGATION_ONLY` / governance |
| Whole-system boundaries | [Master Architecture](00_MASTER_ARCHITECTURE.md) | `CANONICAL_CANDIDATE` |
| Components and ownership | [Component Catalog](_analysis/pass13_master_architecture/COMPONENT_CATALOG.md) and [ownership matrix](_analysis/pass13_master_architecture/COMPONENT_OWNERSHIP_MATRIX.md) | `CANONICAL_SUPPORT` |
| Interfaces and states | [Domain Interface Catalog](_analysis/pass13_master_architecture/DOMAIN_INTERFACE_CATALOG.md), [State Ownership](_analysis/pass13_master_architecture/STATE_OWNERSHIP_MATRIX.md), [Event/Command Ownership](_analysis/pass13_master_architecture/EVENT_AND_COMMAND_OWNERSHIP_MATRIX.md) | `CANONICAL_SUPPORT` |
| Safety invariants | [SI-001..029](_review/04_SAFETY_CRITICAL_INVARIANTS.md) | `VALIDATION_SPECIFICATION`; review pending |
| Formulas | [Formula Book](04_FORMULA_BOOK.md) and [formula deep specs](deep-specs/formulas/README.md) | `CANONICAL_CANDIDATE` + `CANONICAL_SUPPORT` |
| Risk permission | [Risk Constitution](09_RISK_CONSTITUTION.md) and [Risk deep specs](deep-specs/risk/README.md) | `CANONICAL_CANDIDATE` + `CANONICAL_SUPPORT` |
| Execution truth | [Execution State Machine](10_EXECUTION_STATE_MACHINE.md) and [Execution deep specs](deep-specs/execution/README.md) | `CANONICAL_CANDIDATE` + `CANONICAL_SUPPORT` |
| Data and evidence order | [Data Contracts](11_DATA_CONTRACTS.md), [Recorder/Replay](12_RECORDER_AND_REPLAY.md) and [deep specs](deep-specs/recorder-replay/README.md) | `CANONICAL_CANDIDATE` + `CANONICAL_SUPPORT` |
| Maturity/evidence | [Validation Matrix](16_VALIDATION_MATRIX.md), [technical roadmap](17_IMPLEMENTATION_ROADMAP.md) and [evidence journey](19_BUILD_VALIDATE_SCALE_ROADMAP.md) | `CANONICAL_CANDIDATE` |
| Architecture diagrams | [maintained atlas](deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md) and [F2 snapshot atlas](_analysis/f2_final_integration/F2_ARCHITECTURE_DIAGRAM_ATLAS.md) | `NAVIGATION_ONLY` |
| Function lookup | [Prompt 2 FOP inventory](_analysis/f2_final_integration/PROMPT2_FUNCTIONAL_ARCHITECTURE_CORRECTION_REPORT.md#5-functionoperation-inventory) | corrective evidence + navigation |
| Document authority lookup | [Document Authority Inventory](DOCUMENT_AUTHORITY_INVENTORY.md) | per-file classification and review evidence; no semantic approval |
| Scenario lookup | [scenario catalogue](#6-scenario-catalogue) | `NAVIGATION_ONLY` |
| Open decisions | [decision catalogue](#8-decision-and-open-item-catalogue) | governance/navigation |

## 3. Domain Authority Matrix

### 3.1 Owner, contract and implementation boundary

`FOP-*` references are logical operations, not presumed Rust symbols. When a grouped domain contains
two responsibilities, each owner/master is stated explicitly rather than creating a competing
combined authority.

| Domain ID | Responsibility / logical functions | Canonical state owner | Owning master(s) | Deep/support entry | Authority and implementation scope |
|---|---|---|---|---|---|
| `DOM-01` | Infrastructure and deployment; `FOP-A05/G04/G05` | Infrastructure Monitor for health; Deployment for lifecycle | [13 — Infrastructure](13_INFRASTRUCTURE.md); [14 — Deployment](14_DEPLOYMENT_AND_DOCKER.md) | [Infrastructure](deep-specs/infrastructure/README.md); [Deployment/Security](deep-specs/deployment-security/README.md) | `CANONICAL_CANDIDATE`; profiles/tooling remain evidence-gated |
| `DOM-02` | Feed, WebSocket and Hyperliquid adapters; `FOP-A01..A03` | adapters own connection/cache state only | [11 — Data](11_DATA_CONTRACTS.md); transport aspects in [13](13_INFRASTRUCTURE.md) | [Data](deep-specs/data/README.md); [Infrastructure](deep-specs/infrastructure/README.md) | candidate contract; current exchange facts require dated revalidation |
| `DOM-03` | Data contracts, Normalizer and ordered event boundary; `FOP-A04/A06` | ordering cursor plus each named reducer | [11 — Data Contracts](11_DATA_CONTRACTS.md) | [Data](deep-specs/data/README.md); [architecture ownership](deep-specs/architecture/03_STATE_OWNERSHIP_EVENTS_COMMANDS_AND_EFFECTS.md) | candidate schemas/order; ARCH-016 arbitration remains open |
| `DOM-04` | BookEngine and coherent L2 reconstruction; `FOP-B01` | Book Engine | [11 — Data](11_DATA_CONTRACTS.md); graph consumer in [03](03_MARKET_GRAPH_AND_ROUTES.md) | [Data](deep-specs/data/README.md); [Market Graph](deep-specs/market-graph/README.md) | candidate reducer/readiness contract; implementation absent |
| `DOM-05` | Metadata, Graph, Route generation, reverse index, Watcher/activation; `FOP-B02/B05..B10` | respective Metadata, Graph, Route/index and activation owners | [03 — Market Graph and Routes](03_MARKET_GRAPH_AND_ROUTES.md) | [Market Graph](deep-specs/market-graph/README.md) | candidate topology/generation; activation allocates compute, not permission |
| `DOM-06` | FeeEngine and PrecisionEngine; `FOP-B03/B04` | Fee owner; Precision/Metadata owner | [04 — Formula](04_FORMULA_BOOK.md); [03 — Graph](03_MARKET_GRAPH_AND_ROUTES.md); schemas in [11](11_DATA_CONTRACTS.md) | [Formula](deep-specs/formulas/README.md); [Market Graph](deep-specs/market-graph/README.md) | candidate point-in-time rules; unknown rule fails closed |
| `DOM-07` | NetConvert and Formula Core, including exact/fallback paths; `FOP-C01/C02/C05` | pure Formula operations; no economic state writer | [04 — Formula Book](04_FORMULA_BOOK.md) | [Formula deep specs](deep-specs/formulas/README.md) | candidate QF semantics; no new equation or implementation claim |
| `DOM-08` | Opportunity detection and comparators; `FOP-C03` | Opportunity evidence owner only | [03 — Graph](03_MARKET_GRAPH_AND_ROUTES.md); [05 — Microstructure](05_MARKET_MICROSTRUCTURE.md) | [Market Graph](deep-specs/market-graph/README.md); [Microstructure](deep-specs/market-microstructure/README.md) | candidate detection/classification; never permission |
| `DOM-09` | Participants, signals and bounded forecasts; `FOP-C04/D01/D02` | Feature and model-artifact/forecast owners | [06 — Participants](06_MARKET_PARTICIPANTS.md); features in [05](05_MARKET_MICROSTRUCTURE.md) | [Participants](deep-specs/participants/README.md); [Microstructure](deep-specs/market-microstructure/README.md) | candidate optional capability; support/OOD and promotion required |
| `DOM-10` | Counterfactual Simulator F0–F4; `FOP-D03` | Simulator branch/result state only | [07 — Simulator](07_COUNTERFACTUAL_SIMULATOR.md) | [Simulator](deep-specs/simulator/README.md) | F0–F3 candidate by fidelity; F4 remains `RESEARCH`; never actual truth |
| `DOM-11` | Terminal viability and Position Sizing; `FOP-E03/E04` | pure proposal/evidence; Inventory/Risk retain state/permission | [08 — Inventory and Capital](08_INVENTORY_AND_CAPITAL.md); equations in [04](04_FORMULA_BOOK.md) | [Inventory/Capital](deep-specs/inventory-capital/README.md) | candidate q-specific mechanics; search/calibration/proof limits remain open |
| `DOM-12` | Inventory, capital reachability and Bridge/relocation; `FOP-E01/E02/E06` | Inventory owns actual exposure; capital functions propose | [08 — Inventory and Capital](08_INVENTORY_AND_CAPITAL.md) | [Inventory/Capital](deep-specs/inventory-capital/README.md) | Inventory candidate baseline; Bridge is Later V1 and separately gated |
| `DOM-13` | Portfolio allocation; `FOP-E05` | allocation proposal owner; Reservation owns claims | [08 — Inventory and Capital](08_INVENTORY_AND_CAPITAL.md) | [Inventory/Capital](deep-specs/inventory-capital/README.md) | `CANONICAL_CANDIDATE`, Later V1; no capacity mutation |
| `DOM-14` | Preliminary/full Risk, action taxonomy and kills; `FOP-F01` | Risk Engine | [09 — Risk Constitution](09_RISK_CONSTITUTION.md) | [Risk](deep-specs/risk/README.md) | constitutional candidate; ARCH-026 mapping stays fail-closed/open |
| `DOM-15` | Atomic Reservations; `FOP-F02` | Reservation Engine | [10 — Execution](10_EXECUTION_STATE_MACHINE.md); capacity semantics in [08](08_INVENTORY_AND_CAPITAL.md) | [Execution reservation spec](deep-specs/execution/04_RESERVATIONS_BALANCES_AND_EXECUTION_PLAN.md) | candidate lifecycle; field-level ARCH-027 schema remains open |
| `DOM-16` | Execution Coordinator, Transport and five state machines; `FOP-F03/F04` | Execution family writers; Transport owns connection only | [10 — Execution State Machine](10_EXECUTION_STATE_MACHINE.md) | [Execution](deep-specs/execution/README.md) | candidate behavior; no transport permission or implementation evidence |
| `DOM-17` | Recovery; `FOP-F05` | Recovery Engine | [10 — Execution](10_EXECUTION_STATE_MACHINE.md) | [Recovery spec](deep-specs/execution/09_RECOVERY_STATE_MACHINE_AND_EXIT_SELECTION.md); [Risk recovery](deep-specs/risk/08_RECOVERY_RISK_AND_ACTION_CLASSIFICATION.md) | candidate current-exposure reduction; safety path remains available where safe |
| `DOM-18` | Reconciliation; `FOP-F06` | Reconciliation Engine; facts return to named owners | [10 — Execution](10_EXECUTION_STATE_MACHINE.md) | [Reconciliation spec](deep-specs/execution/10_RECONCILIATION_RESTART_AND_CRASH_CONSISTENCY.md) | candidate proof/readiness contract; unresolved scope blocks new risk |
| `DOM-19` | Accounting and economic attribution; `FOP-G01` | Accounting records only | [04 — Formula](04_FORMULA_BOOK.md); [08 — Inventory/Capital](08_INVENTORY_AND_CAPITAL.md); schema boundary in [11](11_DATA_CONTRACTS.md) | [Formula](deep-specs/formulas/README.md); [Inventory/Capital](deep-specs/inventory-capital/README.md) | candidate exact-once attribution; no Inventory mutation |
| `DOM-20` | Recorder, P0–P3 and durable evidence; `FOP-A07` | Recorder coordinator/state | [12 — Recorder and Replay](12_RECORDER_AND_REPLAY.md) | [Recorder/Replay](deep-specs/recorder-replay/README.md) | candidate evidence contract; ARCH-019 physical durability proof remains open |
| `DOM-21` | isolated deterministic Replay; `FOP-A08` | per-run Replay-owned state and normal domain reducers inside that instance | [12 — Recorder and Replay](12_RECORDER_AND_REPLAY.md) | [Recorder/Replay](deep-specs/recorder-replay/README.md) | candidate same-semantics/isolated-state contract; no Live effect path |
| `DOM-22` | C0–C5, workers, queues and ordered commit; principally `FOP-A06` plus classed operations | C0 named owners only | [00 — Master Architecture](00_MASTER_ARCHITECTURE.md); Data/Recorder constraints in [11](11_DATA_CONTRACTS.md)/[12](12_RECORDER_AND_REPLAY.md) | [Async contract](deep-specs/architecture/14_ASYNC_CONCURRENCY_AND_ORDERED_COMMIT.md); [active async package](_analysis/async_concurrency_architecture/FUNCTION_CONCURRENCY_MATRIX.md) | candidate support; numeric capacities and ARCH-011/016/019 remain open |
| `DOM-23` | Capability, readiness and kill switches; `FOP-B09/F01/G02` | Capability Manager, Risk and named readiness owners | [16 — Validation](16_VALIDATION_MATRIX.md); [09 — Risk](09_RISK_CONSTITUTION.md); [18 — Operations](18_OPERATIONS_AND_MONITORING.md) | [Validation](deep-specs/validation/README.md); [architecture activation](deep-specs/architecture/09_RUNMODES_CAPABILITY_ACTIVATION_AND_VALIDATION.md) | candidate intersection; no status self-promotes |
| `DOM-24` | Validation, evidence and promotion; `FOP-G02/G07` | Validation owns evidence disposition; human owns scoped approval | [16 — Validation Matrix](16_VALIDATION_MATRIX.md); journey in [19](19_BUILD_VALIDATE_SCALE_ROADMAP.md) | [Validation](deep-specs/validation/README.md); [Roadmaps](deep-specs/roadmaps/README.md) | candidate specification; evidence is not authorization |
| `DOM-25` | Research, Falsifier and Strategy lifecycle; `FOP-D04/G07` | isolated research/registry owners; canonical owners admit artifacts | [16](16_VALIDATION_MATRIX.md), [17](17_IMPLEMENTATION_ROADMAP.md), [19](19_BUILD_VALIDATE_SCALE_ROADMAP.md) | [Strategy Research](deep-specs/strategy-research/README.md) | `OPEN_OR_CONDITIONAL`; Research/Future, activation forbidden by default |
| `DOM-26` | Operations, security, licensing and distribution; `FOP-G03..G06` | Operations/health, Deployment and license owners in their scopes | [18 — Operations](18_OPERATIONS_AND_MONITORING.md); [14 — Deployment](14_DEPLOYMENT_AND_DOCKER.md) | [Operations](deep-specs/operations/README.md); [Deployment/Security](deep-specs/deployment-security/README.md) | candidate safety/administration; licensing can only narrow eligibility |

### 3.2 Interfaces, dependencies, formulas and invariants

Interface names resolve to the [Domain Interface Catalog](_analysis/pass13_master_architecture/DOMAIN_INTERFACE_CATALOG.md);
owner changes resolve to the [State](_analysis/pass13_master_architecture/STATE_OWNERSHIP_MATRIX.md)
and [Event/Command](_analysis/pass13_master_architecture/EVENT_AND_COMMAND_OWNERSHIP_MATRIX.md)
matrices. QF/SI lists are principal applicable references, not replacement definitions.

| Domain | Principal interfaces | Required dependencies | Formula refs | Invariant refs |
|---|---|---|---|---|
| `DOM-01` | clock/infra health, deployment/readiness observations | host, clock, feed, Recorder, artifact/config | `QF-084..094` | `SI-024..029` |
| `DOM-02` | `RawEvent`, connection/gap and metadata observations | current external schemas, Clock, ordered ingress | none owned | `SI-002/003/014/016/025/028` |
| `DOM-03` | `RawEvent` → typed event/rejection → owner command | schemas, provenance, Clock, ordering policy | none owned | `SI-016/017/027/028` |
| `DOM-04` | market event → `BookSnapshot`/readiness | source continuity, metadata, Clock | depth inputs to `QF-007..016` | `SI-002/003/027` |
| `DOM-05` | Metadata/Graph/Route/index generations | Metadata, Book and compatible generation versions | `QF-017..027` consumers | `SI-002/019/027` |
| `DOM-06` | Fee/Precision snapshots | point-in-time metadata/account rules | `QF-007..016` | `SI-003/017` |
| `DOM-07` | typed q/side/L2/rules → exact result or rejection | Book, Fee, Precision, Metadata | `QF-001..016` | `SI-003/017/019` |
| `DOM-08` | `RouteEconomics` → Opportunity/RejectEpisode | coherent routes/books/rules/comparator | `QF-017..027` | `SI-002/015/019` |
| `DOM-09` | `FeatureSnapshot`, supported forecast/OOD | Books/trades, artifacts, support/horizon | `QF-028..055`, `QF-081..083` | `SI-015..017/023/028/029` |
| `DOM-10` | candidate/state/seed → `ExecutionForecast` | Formula, current state, forecasts, fidelity/artifacts | `QF-044..063`, `QF-079/080`, `QF-095..104` as consumed | `SI-010/015..017/023/028/029` |
| `DOM-11` | terminal result and validated-q proposal | exact economics, capacity, support/OOD, Risk ceiling | `QF-026/027`, `QF-073..077` | `SI-018/022` |
| `DOM-12` | fills/balances → Inventory; reachability/MOVE-STAY proposals | Account, claims, Graph/Atlas, exits/costs | `QF-064..077`, `QF-105..108` | `SI-005/010/011/020..022` |
| `DOM-13` | viable candidates → allocation proposal | shared resource/dependency map, exact candidates | `QF-078` | `SI-005/022` |
| `DOM-14` | immutable snapshots/proposal → `RiskDecision`/kill | all current dependency versions, readiness, capability | `QF-056..078` consumed under constitution | `SI-001..005/008/014/015/022/028/029` |
| `DOM-15` | current Risk/capacity → atomic `ReservationState` | Account, Book, Risk, lifecycle identity | `QF-073/074` capacity inputs | `SI-004/005/008/009` |
| `DOM-16` | plan/intent/effect request and order/fill/cancel observations | current Risk/claim/mode, five machines, Transport | execution consumes QF outputs; owns none | `SI-004/006..11/014/015/018/025..028` |
| `DOM-17` | actual exposure → bounded Recovery plan/state | current Graph/Book/Inventory/Risk, fresh reservations | `QF-079/080` | `SI-012/013/015/021/028` |
| `DOM-18` | orders → fills → balances proof/report | external queries, journal, claims, dedupe | none owned | `SI-006..014/025..028` |
| `DOM-19` | unique fills/fees/capital flows → accounting record | FillLedger, classifications, point-in-time valuation | `QF-105..108` | `SI-010/013/020/021/029` |
| `DOM-20` | P0–P3 handoff → chunks/manifests/health/gaps | bounded queues, storage, checksum, lifecycle | none owned | `SI-014/016/017/028` |
| `DOM-21` | Dataset/RunManifest/ReplayClock → DecisionTrace/report | Recorder evidence, exact versions/artifacts/seed | same QF versions as run | `SI-010/016/017/023/027/028` |
| `DOM-22` | immutable job/result, effect and evidence handoffs | bounded queues, fingerprints, deadlines, currentness | no new QF | `SI-006/016/017/027..029` |
| `DOM-23` | Evidence/manifest/readiness/Risk intersection | exact build/config/license/health and scope | no formula ownership | `SI-001/015/023..025/028` |
| `DOM-24` | EvidenceId/ValidationReport/CapabilityManifest | test results, provenance, dependency maturity, approval scope | all QF only through owners | `SI-015..017/022..024/028/029` |
| `DOM-25` | isolated dataset/artifact/experiment evidence | provenance, no-lookahead, falsifier, validation/promotion | existing QF only; no research QF | `SI-015..017/022/023/027..029` |
| `DOM-26` | health/alert/incident/license/deployment observations | domain events, runbooks, security/artifact lifecycle | diagnostics only | `SI-014/015/023..029` |

### 3.3 Audit, scenario, map, decision and phase trace

Scenario IDs resolve through [§6](#6-scenario-catalogue); ARCH IDs resolve through [§7](#7-archscenario-crosswalk).
Map links are explanatory only.

| Domain | ARCH refs | Scenario refs | Existing map refs | Open/conditional boundary | Implementation phase |
|---|---|---|---|---|---|
| `DOM-01` | `001/003/013/019..021` | `A-04/A-15/A-24`; `FUNC-023/026/032`; `TEMP-019/020/022/024/025` | [`024`](deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-024), [`050`](deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-050), [`054`](deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-054) | capacities/profiles/external facts | 1, 13, 19, 26 |
| `DOM-02` | `004/013/015..018` | `A-01/A-13/A-15/A-17`; `FUNC-001/004/028`; `TEMP-001..003/017/018` | [`015`](deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-015), [`039`](deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-039) | external schemas/reconnect; ARCH-016 | 2–3 |
| `DOM-03` | `009/012/016..018/028/029` | `A-02/A-03/A-07/A-22`; `FUNC-001/002/025/028`; `RAW-ORDER-01..07` | [`014`](deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-014), [`025`](deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-025) | pre-sequence arbitration | 1–3, 8 |
| `DOM-04` | `009/013..015/017` | `A-01/A-07/A-15/A-17`; `FUNC-001/004/008`; `TEMP-017` | [`028`](deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-028) | source/depth readiness | 4 |
| `DOM-05` | `002/009/011/014/022/024` | `A-03/A-07/A-16/A-20`; `FUNC-003..005/023/024/029/031`; `TEMP-010` | [`016`](deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-016), [`029`](deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-029), [`043`](deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-043) | ARCH-011; activation calibration | 5–6, 9, 16 |
| `DOM-06` | `007/009/013..015` | `A-07/A-20/A-23`; `FUNC-003/006/009/020/029` | [`017`](deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-017), [`052`](deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-052) | external fee/precision facts | 5, 7 |
| `DOM-07` | `007/008/014` | `A-07/A-20/A-22/A-23`; `FUNC-006..009` | [`030`](deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-030) | parity/numeric implementation evidence | 7 |
| `DOM-08` | `008/009/024` | `A-05/A-07/A-20`; `FUNC-005..009/013` | [`017`](deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-017) | comparator/class support | 9 |
| `DOM-09` | `002/009/010/025` | `A-08/A-12/A-14/A-20`; `FUNC-003/010/024/030/031` | [`018`](deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-018), [`052`](deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-052) | learned/support/OOD/promotion | 15, 21 |
| `DOM-10` | `002/009/025` | `A-08/A-11/A-12/A-14`; `FUNC-006/010/013/030` | [`013`](deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-013), [`018`](deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-018) | fidelity/support; F4 Research | 18, 22 |
| `DOM-11` | `006/009/023..025` | `A-16/A-18/A-19/A-23`; `FUNC-011/012/030/031` | [`031`](deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-031) | exact q search/proof/calibration | 17–18 |
| `DOM-12` | `009/012/024/025/028/029` | `A-02/A-11/A-18/A-22`; `FUNC-002/003/017/019/020/027/030` | [`019`](deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-019), [`022`](deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-022) | Bridge Later V1/separate capital | 10, 16–18, 25 |
| `DOM-13` | `012/024` | `A-18/A-19`; `FUNC-012/024`; `TEMP-011` | [`019`](deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-019) | Later V1 capability | 24 |
| `DOM-14` | `006/009/024..026` | `A-05/A-07/A-16/A-17/A-23`; `FUNC-003/013/030`; `TEMP-012/016` | [`032`](deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-032), [`055`](deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-055) | ARCH-026; calibrated thresholds | 11 and every capital phase |
| `DOM-15` | `006/009/012/027` | `A-02/A-05/A-18/A-19`; `FUNC-012/015/017`; `TEMP-011/013/016` | [`033`](deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-033) | ARCH-027 schema | 10–12 |
| `DOM-16` | `003/006/009/012/013/026..028` | `A-05/A-11/A-17`; `FUNC-003/014..018/026`; `CT-006..009`; `TEMP-013..016/026` | [`034`](deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-034), [`035`](deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-035), [`046`](deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-046) | external transport facts; ARCH-026/027 | 12–13, 20/23 by mode |
| `DOM-17` | `006/009/012/026..028` | `A-11/A-17`; `FUNC-017/018`; `TEMP-016` | [`036`](deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-036), [`053`](deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-053) | bounded attempt/time policy and evidence | 14 |
| `DOM-18` | `009/012/015/019/021/027..029` | `A-01/A-15/A-17/A-24`; `FUNC-015/019/032`; `TEMP-013/018/024/025` | [`037`](deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-037), [`050`](deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-050) | query budgets/API conformance | 10, 14 |
| `DOM-19` | `007/012/028/029` | `A-02/A-07/A-22`; `FUNC-020/027` | [`022`](deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-022) | serialized record identity/version | 10 onward |
| `DOM-20` | `001/018..021` | `A-15/A-24`; `FUNC-021/028`; `RAW-ORDER-05/07`; `TEMP-019..021/024` | [`026`](deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-026), [`047`](deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-047) | ARCH-019 durability/capacities | 3, continuous |
| `DOM-21` | `003/009/018/021` | `A-03/A-09/A-10`; `FUNC-022/025`; `REPLAY-ISO-01..04`; `TEMP-023/026` | [`027`](deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-027), [`049`](deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-049) | runtime equivalence evidence | 8, continuous |
| `DOM-22` | `003/010/011/016/019/020/022` | `A-03/A-16`; `CT-001..015`; `TEMP-001..029` | [`003`](deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-003), [`038`](deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-038), [`040`](deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-040) | ARCH-011/016/019; capacities/deadlines | cross-phase; 1/3/8/9/19/26 |
| `DOM-23` | `001/002/015/019/020/024..026` | `A-10/A-20/A-23/A-24`; `FUNC-010/013/021/023/024/030/032` | [`024`](deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-024), [`056`](deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-056) | human approval and current intersection | all exits; no self-activation |
| `DOM-24` | `005/010/019/020/023..026` | `A-20/A-22..A-24`; `FUNC-006/010/022..026/030..032` | [`005`](deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-005), [`057`](deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-057), [`060`](deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-060) | documentation approval/capital are separate | 26 phases / 21 evidence stages / M0–M5 |
| `DOM-25` | `002/003/005/009/010/024/025` | `A-08..A-14/A-20/A-23/A-24`; `FUNC-010/023/024/026/030` | [`010`](deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-010), [`059`](deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-059) | baseline-first; Falsifier/Factory/Future gates | documentary only until separately authorized |
| `DOM-26` | `001/003/013/015/019..021/024` | `A-04/A-10/A-15/A-24`; `FUNC-021/023/026/032`; `TEMP-019..025` | [`024`](deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-024), [`050`](deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-050), [`054`](deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-054) | HPD-02/license policy; external/security/tool facts | 1, 13–14, 19–20, 26 |

## 4. Function catalogue

The complete row-level contract is the existing
[46-operation FOP inventory](_analysis/f2_final_integration/PROMPT2_FUNCTIONAL_ARCHITECTURE_CORRECTION_REPORT.md#5-functionoperation-inventory).
This table is only its compact routing layer.

Stable row-level navigation, without duplicating the contracts:

- A — ingress, order, evidence: [A01](_analysis/f2_final_integration/PROMPT2_FUNCTIONAL_ARCHITECTURE_CORRECTION_REPORT.md#fop-a01), [A02](_analysis/f2_final_integration/PROMPT2_FUNCTIONAL_ARCHITECTURE_CORRECTION_REPORT.md#fop-a02), [A03](_analysis/f2_final_integration/PROMPT2_FUNCTIONAL_ARCHITECTURE_CORRECTION_REPORT.md#fop-a03), [A04](_analysis/f2_final_integration/PROMPT2_FUNCTIONAL_ARCHITECTURE_CORRECTION_REPORT.md#fop-a04), [A05](_analysis/f2_final_integration/PROMPT2_FUNCTIONAL_ARCHITECTURE_CORRECTION_REPORT.md#fop-a05), [A06](_analysis/f2_final_integration/PROMPT2_FUNCTIONAL_ARCHITECTURE_CORRECTION_REPORT.md#fop-a06), [A07](_analysis/f2_final_integration/PROMPT2_FUNCTIONAL_ARCHITECTURE_CORRECTION_REPORT.md#fop-a07), [A08](_analysis/f2_final_integration/PROMPT2_FUNCTIONAL_ARCHITECTURE_CORRECTION_REPORT.md#fop-a08).
- B — Book, rules, Graph and activation: [B01](_analysis/f2_final_integration/PROMPT2_FUNCTIONAL_ARCHITECTURE_CORRECTION_REPORT.md#fop-b01), [B02](_analysis/f2_final_integration/PROMPT2_FUNCTIONAL_ARCHITECTURE_CORRECTION_REPORT.md#fop-b02), [B03](_analysis/f2_final_integration/PROMPT2_FUNCTIONAL_ARCHITECTURE_CORRECTION_REPORT.md#fop-b03), [B04](_analysis/f2_final_integration/PROMPT2_FUNCTIONAL_ARCHITECTURE_CORRECTION_REPORT.md#fop-b04), [B05](_analysis/f2_final_integration/PROMPT2_FUNCTIONAL_ARCHITECTURE_CORRECTION_REPORT.md#fop-b05), [B06](_analysis/f2_final_integration/PROMPT2_FUNCTIONAL_ARCHITECTURE_CORRECTION_REPORT.md#fop-b06), [B07](_analysis/f2_final_integration/PROMPT2_FUNCTIONAL_ARCHITECTURE_CORRECTION_REPORT.md#fop-b07), [B08](_analysis/f2_final_integration/PROMPT2_FUNCTIONAL_ARCHITECTURE_CORRECTION_REPORT.md#fop-b08), [B09](_analysis/f2_final_integration/PROMPT2_FUNCTIONAL_ARCHITECTURE_CORRECTION_REPORT.md#fop-b09), [B10](_analysis/f2_final_integration/PROMPT2_FUNCTIONAL_ARCHITECTURE_CORRECTION_REPORT.md#fop-b10).
- C — formulas and opportunity: [C01](_analysis/f2_final_integration/PROMPT2_FUNCTIONAL_ARCHITECTURE_CORRECTION_REPORT.md#fop-c01), [C02](_analysis/f2_final_integration/PROMPT2_FUNCTIONAL_ARCHITECTURE_CORRECTION_REPORT.md#fop-c02), [C03](_analysis/f2_final_integration/PROMPT2_FUNCTIONAL_ARCHITECTURE_CORRECTION_REPORT.md#fop-c03), [C04](_analysis/f2_final_integration/PROMPT2_FUNCTIONAL_ARCHITECTURE_CORRECTION_REPORT.md#fop-c04), [C05](_analysis/f2_final_integration/PROMPT2_FUNCTIONAL_ARCHITECTURE_CORRECTION_REPORT.md#fop-c05).
- D — models and Simulator: [D01](_analysis/f2_final_integration/PROMPT2_FUNCTIONAL_ARCHITECTURE_CORRECTION_REPORT.md#fop-d01), [D02](_analysis/f2_final_integration/PROMPT2_FUNCTIONAL_ARCHITECTURE_CORRECTION_REPORT.md#fop-d02), [D03](_analysis/f2_final_integration/PROMPT2_FUNCTIONAL_ARCHITECTURE_CORRECTION_REPORT.md#fop-d03), [D04](_analysis/f2_final_integration/PROMPT2_FUNCTIONAL_ARCHITECTURE_CORRECTION_REPORT.md#fop-d04).
- E — Inventory and Capital: [E01](_analysis/f2_final_integration/PROMPT2_FUNCTIONAL_ARCHITECTURE_CORRECTION_REPORT.md#fop-e01), [E02](_analysis/f2_final_integration/PROMPT2_FUNCTIONAL_ARCHITECTURE_CORRECTION_REPORT.md#fop-e02), [E03](_analysis/f2_final_integration/PROMPT2_FUNCTIONAL_ARCHITECTURE_CORRECTION_REPORT.md#fop-e03), [E04](_analysis/f2_final_integration/PROMPT2_FUNCTIONAL_ARCHITECTURE_CORRECTION_REPORT.md#fop-e04), [E05](_analysis/f2_final_integration/PROMPT2_FUNCTIONAL_ARCHITECTURE_CORRECTION_REPORT.md#fop-e05), [E06](_analysis/f2_final_integration/PROMPT2_FUNCTIONAL_ARCHITECTURE_CORRECTION_REPORT.md#fop-e06).
- F — Risk and Execution: [F01](_analysis/f2_final_integration/PROMPT2_FUNCTIONAL_ARCHITECTURE_CORRECTION_REPORT.md#fop-f01), [F02](_analysis/f2_final_integration/PROMPT2_FUNCTIONAL_ARCHITECTURE_CORRECTION_REPORT.md#fop-f02), [F03](_analysis/f2_final_integration/PROMPT2_FUNCTIONAL_ARCHITECTURE_CORRECTION_REPORT.md#fop-f03), [F04](_analysis/f2_final_integration/PROMPT2_FUNCTIONAL_ARCHITECTURE_CORRECTION_REPORT.md#fop-f04), [F05](_analysis/f2_final_integration/PROMPT2_FUNCTIONAL_ARCHITECTURE_CORRECTION_REPORT.md#fop-f05), [F06](_analysis/f2_final_integration/PROMPT2_FUNCTIONAL_ARCHITECTURE_CORRECTION_REPORT.md#fop-f06).
- G — accounting, capability and operations: [G01](_analysis/f2_final_integration/PROMPT2_FUNCTIONAL_ARCHITECTURE_CORRECTION_REPORT.md#fop-g01), [G02](_analysis/f2_final_integration/PROMPT2_FUNCTIONAL_ARCHITECTURE_CORRECTION_REPORT.md#fop-g02), [G03](_analysis/f2_final_integration/PROMPT2_FUNCTIONAL_ARCHITECTURE_CORRECTION_REPORT.md#fop-g03), [G04](_analysis/f2_final_integration/PROMPT2_FUNCTIONAL_ARCHITECTURE_CORRECTION_REPORT.md#fop-g04), [G05](_analysis/f2_final_integration/PROMPT2_FUNCTIONAL_ARCHITECTURE_CORRECTION_REPORT.md#fop-g05), [G06](_analysis/f2_final_integration/PROMPT2_FUNCTIONAL_ARCHITECTURE_CORRECTION_REPORT.md#fop-g06), [G07](_analysis/f2_final_integration/PROMPT2_FUNCTIONAL_ARCHITECTURE_CORRECTION_REPORT.md#fop-g07).

| Family | Logical operations | Owning domains/contracts | Interface/dependency route | Scenario route |
|---|---|---|---|---|
| `FOP-A01..A08` | adapters, Normalizer, Clock, ordered coordinator, Recorder, Replay | `DOM-02/03/20/21/22`; Data + Recorder/Replay masters | `RawEvent`, typed events, ordered commit, evidence/run inputs | `FUNC`, `RAW-ORDER`, `REPLAY-ISO`, `TEMP` catalogues below |
| `FOP-B01..B10` | Book, rules, Graph, Routes, Watcher, activation, Atlas | `DOM-04..06/12/23`; Graph/Data masters | Book/rule/generation/activation snapshots | `FUNC`, `A`, `TEMP` |
| `FOP-C01..C05` | Formula, NetConvert, Opportunity, features, fast-path fallback | `DOM-07..09`; Formula/Graph/Microstructure | exact typed economics and feature snapshots | `FUNC`, golden/property families |
| `FOP-D01..D04` | Participants, Simulator and artifact management | `DOM-09/10/25`; Participants/Simulator/Validation | supported artifact/feature/q/fidelity inputs | `FUNC`, `A`, model/falsification evidence |
| `FOP-E01..E06` | Inventory, reachability, viability, Sizing, Portfolio, Bridge | `DOM-11..13`; Inventory/Capital | actual facts, exact-q gates and proposal-only outputs | `FUNC`, `A`, `TEMP-011/014..016` |
| `FOP-F01..F06` | Risk, Reservations, Execution, Transport, Recovery, Reconciliation | `DOM-14..18`; Risk/Execution | current immutable permission/claim/plan/observation chain | `FUNC`, `A`, `CT`, `TEMP` |
| `FOP-G01..G07` | Accounting, Capability, Ops, Infra, Deployment, Licensing, evidence closure | `DOM-01/19/23/24/26`; respective masters | records, manifests, health/lifecycle and evidence | `FUNC`, `A`, lifecycle/failure suites |

### Critical-function fast lookup

| Function | Owner and contract | Dependencies | Typed result/failure | Scenarios / visual route |
|---|---|---|---|---|
| NetConvert (`FOP-C02`) | Formula / [QF-016](04_FORMULA_BOOK.md#12-fees--netconvert--qf-014016) | Book, Fee, Precision, Metadata, q/side | exact deltas/net quantity or typed depth/rule/numeric reject | `FUNC-006/008/009`; [`ARCH-MAP-030`](deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-030) |
| Position Sizer (`FOP-E04`) | Capital / [Sizing spec](deep-specs/inventory-capital/06_POSITION_SIZING_VALIDATED_CAPACITY_AND_SEARCH.md) | exact economics, terminal/support/capacity/Risk ceiling | q curve/proposal or no feasible q/stale reject | `FUNC-011/012/030/031`; [`031`](deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-031) |
| Risk (`FOP-F01`) | Risk / [Constitution](09_RISK_CONSTITUTION.md) | immutable current snapshots, capability/readiness | structured decision/action/bounds or reject/halt | `FUNC-003/013/030`; [`032`](deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-032) |
| Reservation (`FOP-F02`) | Reservation / [Execution § reservation](deep-specs/execution/04_RESERVATIONS_BALANCES_AND_EXECUTION_PLAN.md) | current Risk and capacity versions | atomic claim/version or conflict/reject | `FUNC-012/015/017`; [`033`](deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-033) |
| Execution (`FOP-F03/F04`) | Execution / [five machines](deep-specs/execution/01_ARCHITECTURE_OWNERSHIP_AND_FIVE_STATE_MACHINES.md) | claim, plan, current Risk/mode, observations | state/intent/effect request or typed invalid/UNKNOWN | `FUNC-003/014..018/026`; [`034`](deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-034) / [`046`](deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-046) |
| Inventory (`FOP-E01`) | Inventory / [master](08_INVENTORY_AND_CAPITAL.md) | unique fills, proven balances, claims | actual exposure/version or conflict lock | `FUNC-002/017/019/020/027`; [`019`](deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-019) |
| Recovery (`FOP-F05`) | Recovery / [state machine](deep-specs/execution/09_RECOVERY_STATE_MACHINE_AND_EXIT_SELECTION.md) | actual exposure and fresh market/Risk | bounded safe plan or escalation/failure | `FUNC-017/018`; [`036`](deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-036) |
| Reconciliation (`FOP-F06`) | Reconciliation / [crash consistency](deep-specs/execution/10_RECONCILIATION_RESTART_AND_CRASH_CONSISTENCY.md) | local journal, orders, fills, balances, claims | consistent proof or explicit unresolved mismatch | `FUNC-015/019/032`; [`037`](deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-037) |
| Recorder (`FOP-A07`) | Recorder / [master](12_RECORDER_AND_REPLAY.md) | prioritized handoff, bounded queues, storage | custody/chunk/manifest/health or explicit gap | `FUNC-021/028`, `RAW-ORDER-05/07`; [`026`](deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-026) |
| Replay (`FOP-A08`) | Replay / [master](12_RECORDER_AND_REPLAY.md) | Dataset, RunManifest, artifacts/config/seed, ReplayClock | DecisionTrace/report or invalid/divergent run | `FUNC-022/025`, `REPLAY-ISO-01..04`; [`049`](deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-049) |

## 5. Cross-domain support catalogues

| Need | Source | Role |
|---|---|---|
| component ownership and inputs/outputs | [Component Catalog](_analysis/pass13_master_architecture/COMPONENT_CATALOG.md) | `CANONICAL_SUPPORT` constrained by masters |
| state writers/readers | [State Ownership Matrix](_analysis/pass13_master_architecture/STATE_OWNERSHIP_MATRIX.md) | `CANONICAL_SUPPORT`; exact schemas remain Data-owned |
| events, commands and effects | [Event/Command Ownership](_analysis/pass13_master_architecture/EVENT_AND_COMMAND_OWNERSHIP_MATRIX.md) | `CANONICAL_SUPPORT`; callbacks never become writers |
| interfaces and version boundaries | [Domain Interface Catalog](_analysis/pass13_master_architecture/DOMAIN_INTERFACE_CATALOG.md) | `CANONICAL_SUPPORT`; no alternate wire schema |
| architectural safety | [Cross-domain Invariant Catalog](_analysis/pass13_master_architecture/CROSS_DOMAIN_INVARIANT_CATALOG.md) | support summary; SI review remains validation catalogue |
| async function classes | [Function Concurrency Matrix](_analysis/async_concurrency_architecture/FUNCTION_CONCURRENCY_MATRIX.md) | active `CANONICAL_SUPPORT`; candidate/unimplemented |
| queues/backpressure | [Queue Matrix](_analysis/async_concurrency_architecture/ASYNC_QUEUE_AND_BACKPRESSURE_MATRIX.md) | active support; capacities/calibration remain open |
| stale result lifecycle | [Stale Result Contract](_analysis/async_concurrency_architecture/STALE_RESULT_AND_VERSIONING_CONTRACT.md) | active support and validation specification |
| temporal acceptance | [Concurrency/Replay Contract](_analysis/async_concurrency_architecture/CONCURRENCY_REPLAY_DETERMINISM_CONTRACT.md) | active support plus `CT/TEMP` validation register |

## 6. Scenario catalogue

The index does not duplicate scenario triggers or expected results. Follow these registers:

| Register | Count | Authoritative location for the specification | Execution status |
|---|---:|---|---|
| `A-01..A-24` | 24 | [Prompt 1 acceptance matrix](_analysis/f2_final_integration/PROMPT1_GLOBAL_ARCHITECTURE_CORRECTION_REPORT.md#10-acceptance-scenario-coverage) | specified; runtime tests not executed |
| `RAW-ORDER-01..07` | 7 | [Prompt 1 RAW/order specifications](_analysis/f2_final_integration/PROMPT1_GLOBAL_ARCHITECTURE_CORRECTION_REPORT.md#raworder-acceptance-specifications) | specified; tests not executed |
| `REPLAY-ISO-01..04` | 4 | [Prompt 1 Replay isolation specifications](_analysis/f2_final_integration/PROMPT1_GLOBAL_ARCHITECTURE_CORRECTION_REPORT.md#replay-isolation-acceptance-specifications) | specified; runtime tests not executed |
| `FUNC-001..032` | 32 | [Prompt 2 functional scenarios](_analysis/f2_final_integration/PROMPT2_FUNCTIONAL_ARCHITECTURE_CORRECTION_REPORT.md#10-functional-acceptance-scenarios) | specified; implementation tests not executed |
| `CT-001..015` | 15 | [scheduler-independence fixtures](_analysis/async_concurrency_architecture/CONCURRENCY_REPLAY_DETERMINISM_CONTRACT.md#scheduler-independence-fixtures) | specified; trace runs not executed |
| `TEMP-001..029` | 29 | [functional-temporal acceptance matrix](_analysis/async_concurrency_architecture/CONCURRENCY_REPLAY_DETERMINISM_CONTRACT.md#functional-temporal-acceptance-matrix) | specified; runtime tests not executed |

These 111 identifiers are navigation/test specifications, not proof that 111 executable tests exist
or pass. Golden, property, model, fault, Replay, Shadow and external-conformance families remain in
their owning masters/deep specs and must produce retained evidence before maturity claims.

## 7. ARCH/Scenario Crosswalk

The detailed audit source, defect/correction wording, expected result and evidence status remain in
the [Prompt 1 disposition matrix](_analysis/f2_final_integration/PROMPT1_GLOBAL_ARCHITECTURE_CORRECTION_REPORT.md#3-arch-disposition-matrix).
This compact table routes each stable ARCH to its owner, contract and scenarios without converting
it into an implementation ticket.

| ARCH | Canonical owner / contract | Scenario refs | Current documentary disposition | Decision/evidence or blocked scope |
|---|---|---|---|---|
| `ARCH-001` | Recorder/Data — [Recorder](12_RECORDER_AND_REPLAY.md) | `A-03/15/16` | diagram corrected; implementation unverified | backpressure/crash/durability evidence |
| `ARCH-002` | Participants/Simulator/Capability — [Participants](06_MARKET_PARTICIPANTS.md), [Simulator](07_COUNTERFACTUAL_SIMULATOR.md) | `A-08/11/12/14` | diagram corrected | model support/promotion only where consumed |
| `ARCH-003` | Replay/Validation — [Recorder/Replay](12_RECORDER_AND_REPLAY.md) | `A-03/09/10`, `REPLAY-ISO-01..04` | documentation corrected; tests not executed | isolated runtime/equivalence evidence |
| `ARCH-004` | Data — [Data Contracts](11_DATA_CONTRACTS.md) | `A-04/13` | already conformant | future venue expansion separate |
| `ARCH-005` | Architecture/navigation — [Master](00_MASTER_ARCHITECTURE.md) | `A-21/22/24` | traceability corrected | implementation alignment later |
| `ARCH-006` | Risk/Sizing/Execution — [Risk](09_RISK_CONSTITUTION.md) | `A-05/07/16..18` | diagram corrected | ARCH-026/027 remain open |
| `ARCH-007` | Formula/Accounting — [Formula](04_FORMULA_BOOK.md) | `A-07/20/23` | already conformant | multi-asset fee/property evidence |
| `ARCH-008` | Formula/Validation — [Formula](04_FORMULA_BOOK.md) | `A-07/20/22` | already conformant | fast/full parity and fallback evidence |
| `ARCH-009` | Data/owners — [Data](11_DATA_CONTRACTS.md) | `A-07/16/17` | traceability corrected | multi-market coherence/stale-result tests |
| `ARCH-010` | Architecture C0–C5 — [async contract](deep-specs/architecture/14_ASYNC_CONCURRENCY_AND_ORDERED_COMMIT.md) | `A-03/09/16/20` | diagram corrected | runtime capacity/permutation evidence |
| `ARCH-011` | Architecture/route policy | `A-03/16/18..20` | `OPEN_HUMAN_DECISION` | choose no winner before Replay + Shadow + economics |
| `ARCH-012` | named state owners — [ownership](deep-specs/architecture/03_STATE_OWNERSHIP_EVENTS_COMMANDS_AND_EFFECTS.md) | `A-02/04..07` | documentation corrected | implementation single-writer tests |
| `ARCH-013` | Data/external facts — [Data](11_DATA_CONTRACTS.md) | `A-01/07/13/22` | `OPEN_EXTERNAL_REVALIDATION` | adapter/API semantics at consumer time |
| `ARCH-014` | Formula/Book depth — [Formula](04_FORMULA_BOOK.md) | `A-07/16/17/20` | documentation corrected | depth-exhaustion/truncation evidence |
| `ARCH-015` | Data/Book readiness — [Data](11_DATA_CONTRACTS.md) | `A-01/07/15..17` | diagram corrected | reconnect/resync/readiness evidence |
| `ARCH-016` | Data/Architecture ordering | `A-03/07/16`, `RAW-ORDER-04` | `OPEN_HUMAN_DECISION`; tests not executed | exact pre-`recorder_seq` arbitration |
| `ARCH-017` | Normalizer/Data/Recorder — [Data](11_DATA_CONTRACTS.md) | `A-01/07/13`, `RAW-ORDER-02/03` | documentation corrected; tests pending | invalid/unknown corpus/mutation tests |
| `ARCH-018` | ordered ingress/Recorder/Replay — [Recorder](12_RECORDER_AND_REPLAY.md) | `A-03/07/15`, `RAW-ORDER-01/04..06` | documentation corrected; tests pending | reorder/disk-delay evidence |
| `ARCH-019` | Recorder/Data/Infrastructure | `A-05/15..17/24`, `RAW-ORDER-07` | documentation corrected; tests not implemented | physical P0 durability acknowledgment/crash-gap design |
| `ARCH-020` | Async/Infrastructure | `A-15/16/20/24` | documentation corrected; calibration required | capacities, deadlines, batching, worker counts |
| `ARCH-021` | Recorder/checkpoints — [Recorder](12_RECORDER_AND_REPLAY.md) | `A-07/15/24` | already conformant | torn-write/restart evidence |
| `ARCH-022` | Graph/Routes generation — [Graph](03_MARKET_GRAPH_AND_ROUTES.md) | `A-03/07/16/17` | documentation corrected; implementation unverified | atomic generation publication tests |
| `ARCH-023` | Formula/Sizing — [Formula](04_FORMULA_BOOK.md) | `A-16/19/20/23` | `OPEN_HUMAN_DECISION` | q-search/bounds proof; finite sample is not proof |
| `ARCH-024` | Risk/Capability/Roadmap | `A-05/11/14/18/23` | diagram corrected; implementation unverified | no mechanics-to-capital promotion |
| `ARCH-025` | Simulator/Risk — [Simulator](07_COUNTERFACTUAL_SIMULATOR.md) | `A-08/11/12/14/20` | documentation corrected; calibration required | support/OOD/joint-model evidence |
| `ARCH-026` | Risk/Data — [Risk](09_RISK_CONSTITUTION.md) | `A-05/07/16/17/23` | `OPEN_HUMAN_DECISION` | exact `allowed/action` compatibility; unresolved fails closed |
| `ARCH-027` | Reservation/Data/Execution | `A-02/05/07/18/19/23` | `OPEN_HUMAN_DECISION` | authoritative field schema/version/lifecycle |
| `ARCH-028` | Inventory/Account/Accounting | `A-02/07/11/22` | documentation corrected | exact-once fill/fee/reconciliation evidence |
| `ARCH-029` | Data/Inventory/Accounting | `A-01/02/07/22` | documentation corrected | non-trade-flow dedupe/valuation convention |

## 8. Decision and open-item catalogue

| Decision/open family | Current source | How to consume it |
|---|---|---|
| `ARCH-001..029` | [Prompt 1 dispositions](_analysis/f2_final_integration/PROMPT1_GLOBAL_ARCHITECTURE_CORRECTION_REPORT.md#3-arch-disposition-matrix) | use current status; do not create 29 automatic development tickets |
| `HDC-001..094` + F2 `HDC-095..100` | [Post-Reconstruction Human Decisions](_analysis/POST_RECONSTRUCTION_HUMAN_DECISIONS.md) | human-origin candidate requirements; approval remains pending |
| genuine policy families `HPD-01/02` | [Open Human Decisions](_review/14_OPEN_HUMAN_DECISIONS.md) | maker scope and license/product policy only; all other OPENs retain their class |
| calibrated/learned items | [Calibration and Learned Items](_review/15_CALIBRATION_AND_LEARNED_ITEMS.md) | evidence selects candidates; no observation self-promotes |
| changing external facts `EXT-001..023` | [External Revalidation Checklist](_review/16_EXTERNAL_REVALIDATION_CHECKLIST.md) | revalidate before exact consumer; conflict uses safe fallback |
| implementation choices | owning master/deep spec plus [Phase-14 governance](_analysis/phase14_human_decision_governance/OPEN_CLASSIFICATION_DECISION_TREE.md) | semantics-preserving choice only; never fill missing domain semantics |
| documentation/switchover/implementation decisions | [Final Human Decision Form](_review/21_FINAL_HUMAN_DECISION_FORM.md) | exact-snapshot, sequential and default-deny; currently pending/unavailable |

The current critical documentary open set includes `ARCH-011/016/019/023/026/027`, calibrated
runtime capacities/deadlines, implementation-time external facts and two scoped HPD families.
Each blocks only the smallest consumer that would otherwise require invention.

## 9. Documentation classification inventory

The [Document Authority Inventory](DOCUMENT_AUTHORITY_INVENTORY.md) enumerates every Markdown
document in the active `docs_v2/` corpus, the legacy `docs/` corpus and the repository root. It
records role, domain, authority, semantic owner, consumers, outbound references, repetition
signals, historical references, unresolved markers, Codex utility and retention status per file.
The rules below are only the compact policy used to interpret that itemized inventory; they are
not a substitute for it. No file is moved or deleted.

| Path/family | Classification | Authority/consumer rule | Keep active? |
|---|---|---|---|
| `README.md`, `docs_v2/README.md`, this file, deep-spec READMEs | `NAVIGATION_ONLY` | route to owners; never restate a competing contract | yes |
| root masters `00`, `03..14`, `16..19` | `CANONICAL_CANDIDATE` | each owns only its declared domain; human approval pending | yes |
| `deep-specs/**` except navigation/research/validation exceptions | `CANONICAL_SUPPORT` | constrained by linked master; no independent economic authority | yes |
| `deep-specs/architecture/15_*`, `16_*`, `17_*` | `NAVIGATION_ONLY` | visual/function/metadata navigation; owning contracts win | yes |
| deep specifications whose primary role is tests, evidence or Definition of Done | `VALIDATION_SPECIFICATION` | specify expected proof without claiming execution | yes |
| `_analysis/f2_final_integration/F2_ARCHITECTURE_DIAGRAM_ATLAS.md` | `NAVIGATION_ONLY` + `HISTORICAL_EVIDENCE` | candidate-specific visual snapshot; not maintained semantic authority | yes for lineage |
| active async contracts/matrices under `_analysis/async_concurrency_architecture/` | `CANONICAL_SUPPORT` or `VALIDATION_SPECIFICATION` | active only where the Master/architecture spec links or Prompt 3 normalizes them | yes |
| PASS 13 component/interface/ownership catalogs | `CANONICAL_SUPPORT` | derived cross-domain synthesis constrained by masters | yes |
| PASS 12 phase/evidence crosswalks | `VALIDATION_SPECIFICATION` + navigation | roadmap/Validation masters remain owners | yes |
| Prompt 1–5 reports, PASS/CORR reports, fix logs and recertification reports | `HISTORICAL_EVIDENCE` | prove change/provenance/checks; never own current domain semantics | retain/read on demand |
| `_review/**` | `NAVIGATION_ONLY`, `VALIDATION_SPECIFICATION` or governance record by file | review forms record future decisions but execute none | yes |
| `research/**` and `deep-specs/strategy-research/**` | `OPEN_OR_CONDITIONAL` / `RESEARCH` / `FUTURE` as marked | isolated evidence/proposals; no Live truth or permission | yes, disabled by default |
| `_analysis/SOURCE_INVENTORY.md`, source trace and source-no-loss evidence | `HISTORICAL_EVIDENCE` | provenance of eight original sources and extraction | retain |
| legacy `docs/**` | `HISTORICAL_EVIDENCE` / legacy reference | comparison only; no active design authority | retain read-only |

Default for `_analysis/**` is `HISTORICAL_EVIDENCE`. An analysis file becomes active support only
when a current master/deep contract explicitly delegates detail to it or the normalization above
lists that family; a report's freshness is insufficient. No physical migration or deletion is
authorized.

## 10. Visual architecture

- [Maintained Architecture Visual Atlas](deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md):
  current cross-domain renderings and `ARCH-MAP-*` navigation; `NAVIGATION_ONLY`.
- [Deep Map Navigation and Traceability](deep-specs/architecture/16_DEEP_MAP_NAVIGATION_AND_TRACEABILITY.md):
  component/FOP/ARCH/scenario route; `NAVIGATION_ONLY`, human review pending.
- [Architecture Map Metadata Registry](deep-specs/architecture/17_ARCHITECTURE_MAP_METADATA_REGISTRY.md):
  normalized map metadata; `NAVIGATION_ONLY`.
- [F2 Architecture Diagram Atlas](_analysis/f2_final_integration/F2_ARCHITECTURE_DIAGRAM_ATLAS.md):
  candidate-specific review snapshot; `NAVIGATION_ONLY` plus historical lineage.

No diagram is a Formula, Risk, Execution, Data or authorization source.

## 11. Phases, evidence and maturity

| Axis | Owner/source | Current invariant |
|---|---|---|
| 26 technical phases | [Technical Implementation Roadmap](17_IMPLEMENTATION_ROADMAP.md) and [deep roadmap index](deep-specs/roadmaps/README.md) | dependency order only; phase exit never authorizes the next phase |
| 21 evidence stages | [Build/Validate/Scale Roadmap](19_BUILD_VALIDATE_SCALE_ROADMAP.md) and [stage matrix](_analysis/pass12_build_validate_scale/EVIDENCE_STAGE_MATRIX.md) | historical `0..20` equals canonical ordinal `1..21`; stages are not permissions |
| M0–M5 maturity | [Validation Matrix](16_VALIDATION_MATRIX.md) | per-capability, scoped, dependency-bounded and reversible |
| technical/evidence crosswalk | [Phase-to-evidence map](_analysis/pass12_build_validate_scale/TECHNICAL_PHASE_TO_EVIDENCE_STAGE_MAP.md) | axes are related but not one-to-one |
| implementation authorization | [Authorization Checklist](_review/19_IMPLEMENTATION_AUTHORIZATION_CHECKLIST.md) | Phase 1 and all later phases remain unauthorized |

## 12. Governance and Prompt 6 handoff

Before any future implementation-oriented Codex task, load:

1. this index;
2. [Final Human Review — Start Here](_review/00_REVIEW_START_HERE.md);
3. only the applicable `DOM-*` owning master/deep spec;
4. the interface/state/event catalogs if cross-domain impact exists;
5. the exact scenario and SI/QF references;
6. the decision/open-item source when the task consumes an unresolved boundary.

Prompt 6 may use this route to write repository instructions, but must not reinterpret candidate
status as approval. No `AGENTS.md` is created by Prompt 5.

Prompt 6 has now prepared the derived root views
[AGENTS](../AGENTS.md), [26-phase plan](../CODEX_IMPLEMENTATION_PLAN.md),
[phase/contract/test matrix](../PHASE_CONTRACT_TEST_MATRIX.md),
[Codex workflow](../CODEX_WORKFLOW.md), [Phase-1 readiness](../PHASE1_READINESS.md) and
[readiness report](../CODEX_READINESS_REPORT.md). These are navigation, workflow, validation and
audit views classified in the inventory addendum. They do not replace this index or any domain
owner, approve the candidate, authorize Phase 1 or grant capital/effect permission.

Current governance state:

```text
DocumentationApproval: PENDING
CanonicalApprovedDocuments: 0
Switchover docs_v2 -> docs: NOT_AUTHORIZED
Phase1Implementation: NOT_AUTHORIZED
ResearchRuntime: NOT_AUTHORIZED
Shadow: NOT_AUTHORIZED
Micro-live: NOT_AUTHORIZED
Live: NOT_AUTHORIZED
RealCapitalOrOrderEffects: NOT_AUTHORIZED
```
