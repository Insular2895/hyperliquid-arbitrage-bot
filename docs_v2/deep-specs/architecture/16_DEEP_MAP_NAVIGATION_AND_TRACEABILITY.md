# Deep Map Navigation and Traceability

`DOCUMENTATION STATUS: AWAITING HUMAN REVIEW`

This index is the GitHub-compatible navigation and traceability layer for the maintained
[Architecture Visual Atlas](15_ARCHITECTURE_VISUAL_ATLAS.md). It introduces no architecture,
formula, Risk rule, Execution transition, implementation claim, trading permission or capital
authorization. Owning contracts remain authoritative.

## 1. Scope and authority

- Active documentation root: `docs_v2/`.
- Maintained visual authority: `15_ARCHITECTURE_VISUAL_ATLAS.md`, with stable
  `ARCH-MAP-001..060` identifiers.
- Normalized legacy-map metadata: [Architecture Map Metadata Registry](17_ARCHITECTURE_MAP_METADATA_REGISTRY.md)
  for `ARCH-MAP-001..050`; maps `051..060` carry the same fields beside their source.
- Component inventory: 42 entries in the PASS 13 Component Catalog.
- Logical operation inventory: 46 `FOP-*` entries in the Prompt 2 report.
- Functional scenario inventory: 32 `FUNC-*` entries in the Prompt 2 report.
- Temporal scenario inventory: 15 `CT-*` and 29 `TEMP-*` entries in the Prompt 3 contract.
- Cross-domain scenario inventory: 24 `A-*`, seven `RAW-ORDER-*` and four `REPLAY-ISO-*`
  entries in the Prompt 1 report.

The Prompt 4 preconditions name Prompt 5 and Prompt 6 deliverables, but no explicitly named
Prompt 5/6 artifact exists in this branch. The current
[Source Authority Matrix](../../_analysis/SOURCE_AUTHORITY_MATRIX.md) and owning contracts are used
without treating future prompt work as complete. Future source normalization or agent-rule work
must recertify this index.

## 2. Five-family atlas

Maps may be cross-linked from more than one family; the table assigns one primary navigation family
so the 59-map inventory is counted once.

| Family | Root | Primary map inventory | Purpose |
|---|---|---|---|
| A — Global architecture | [`ARCH-MAP-001`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-001) | `001` | Whole-system data, command, event, effect, evidence and isolated Replay boundaries |
| B — Deep functional architecture | [`ARCH-MAP-002`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-002) | `002`, `007`, `011`, `012`, `015..037` | Domains, functions, operation rules, owners, inputs, outputs and typed failures |
| C — Temporal/asynchronous architecture | [`ARCH-MAP-003`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-003) | `003`, `014`, `038..050` | C0–C5 ordering, queues, workers, effects, actual fills, Recorder and Replay |
| D — Risks, failures and Recovery | [`ARCH-MAP-004`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-004) | `004`, `006`, `008`, `009`, `013`, `051..055` | Trigger → state → owner → allowed action → next state → resume condition |
| E — Validation, evidence and governance | [`ARCH-MAP-005`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-005) | `005`, `010`, `056..060` | Contract → function → ARCH → scenario/test → phase/evidence/maturity → approval/capability boundary |

Inventory check: `1 + 27 + 15 + 10 + 7 = 60` unique maps.

## 3. Navigation by depth

| Depth | Question answered | Entry points | Required next link |
|---|---|---|---|
| L0 — system | What are the complete system and isolation boundaries? | `ARCH-MAP-001` | Family/domain root |
| L1 — family/domain | Which owner, state family and dependencies are involved? | `ARCH-MAP-002..005`, `051`, `056` | Functional or failure/governance child |
| L2 — function | What does a logical operation receive, decide, read/write and emit? | `ARCH-MAP-015..024`, `052..055`, `057..060` | Detailed operation/transition or contract table |
| L3 — algorithm/transition | What exact documented branches, versions, errors and acceptance scenarios apply? | `ARCH-MAP-025..050` plus the owning FOP row | Owning canonical contract and scenario/test source |

The supported path is:

`Global architecture → functional module → detailed operation → canonical contract → scenario/test`.

No extra L3 is fabricated for a simple operation. Its complete FOP contract row and L2 parent are
the terminal documentary depth.

## 4. Component coverage — 42/42

Every PASS 13 component has at least one maintained map entry. Additional map IDs are drill-downs,
not competing component definitions.

| # | Component | Primary navigation | Important drill-downs | Coverage |
|---:|---|---|---|---|
| 1 | Public Feed Adapter | [`015`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-015) | `038/039/048/050/052` | `COVERED` |
| 2 | Account Adapter | [`020`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-020) | `021/039/046/048/050/053` | `COVERED` |
| 3 | Metadata Adapter | [`016`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-016) | `039/043/050/052` | `COVERED` |
| 4 | Normalizer | [`015`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-015) | `039/052` | `COVERED` |
| 5 | Clock | [`023`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-023) | `039/049/050/054` | `COVERED` |
| 6 | Ordered Event Coordinator | [`025`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-025) | `038..040/048/049` | `COVERED` |
| 7 | Book Engine | [`015`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-015) | `028/038/052` | `COVERED` |
| 8 | Metadata Engine | [`016`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-016) | `043/052` | `COVERED` |
| 9 | Fee Engine | [`017`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-017) | `030/052` | `COVERED` |
| 10 | Precision Engine | [`017`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-017) | `030/052` | `COVERED` |
| 11 | Global Market Graph | [`016`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-016) | `029/043/052` | `COVERED` |
| 12 | Route Engine | [`016`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-016) | `017/029/030/041..043/052` | `COVERED` |
| 13 | `pair_to_routes` | [`016`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-016) | `038/043` | `COVERED` |
| 14 | Global Watcher | [`016`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-016) | `052` | `COVERED` |
| 15 | HWC / Route Activation | [`024`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-024) | `016/052/059` | `COVERED` |
| 16 | Quant Feature Engine | [`018`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-018) | `038/040/052` | `COVERED` |
| 17 | Formula Core | [`017`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-017) | `030/038` | `COVERED` |
| 18 | Opportunity Engine | [`017`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-017) | `038/041/042` | `COVERED` |
| 19 | Participant / Survival Engine | [`018`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-018) | `040/052/055/059` | `COVERED` |
| 20 | Counterfactual Simulator | [`018`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-018) | `040/055/059` | `COVERED` |
| 21 | Market Atlas | [`019`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-019) | `024/052/059` | `COVERED` |
| 22 | Inventory Engine | [`019`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-019) | `021/045/053` | `COVERED` |
| 23 | Capital Reachability | [`019`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-019) | `052` | `COVERED` |
| 24 | Terminal Viability | [`019`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-019) | `044/052` | `COVERED` |
| 25 | Position Sizer | [`031`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-031) | `019/040..042/044` | `COVERED` |
| 26 | Portfolio Allocator | [`019`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-019) | `020/041/042/044/059` | `COVERED` |
| 27 | Bridge / Relocation Engine | [`019`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-019) | `022/024/052/059` | `COVERED` |
| 28 | Risk Engine | [`032`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-032) | `020/044/055..057` | `COVERED` |
| 29 | Reservation Engine | [`033`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-033) | `020/044/045/053` | `COVERED` |
| 30 | Execution Coordinator | [`034`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-034) | `020/021/044..046/053/055` | `COVERED` |
| 31 | Execution Transport | [`035`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-035) | `020/046/053/057` | `COVERED` |
| 32 | Recovery Engine | [`036`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-036) | `021/045/046/053` | `COVERED` |
| 33 | Reconciliation Engine | [`037`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-037) | `021/046/050/053/054` | `COVERED` |
| 34 | Accounting | [`022`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-022) | `045/053` | `COVERED` |
| 35 | Recorder | [`026`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-026) | `023/047/048/054` | `COVERED` |
| 36 | Replay Engine | [`027`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-027) | `023/049/057/059` | `COVERED` |
| 37 | Model Artifact Manager | [`024`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-024) | `018/052/056/059/060` | `COVERED` |
| 38 | Capability Manager | [`024`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-024) | `056..060` | `COVERED` |
| 39 | Operations / Health | [`024`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-024) | `050/054/056..058/060` | `COVERED` |
| 40 | Infrastructure Monitor | [`024`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-024) | `048/050/054/055` | `COVERED` |
| 41 | Deployment / `botctl` | [`024`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-024) | `050/056/057/060` | `COVERED` |
| 42 | Licensing boundary | [`024`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-024) | `050/056/057/060` | `COVERED` |

## 5. Contract key

The operation trace below uses these exact owning sources:

| Key | Canonical source |
|---|---|
| `00` | [Master Architecture](../../00_MASTER_ARCHITECTURE.md) |
| `03` | [Market Graph and Routes](../../03_MARKET_GRAPH_AND_ROUTES.md) |
| `04` | [Formula Book](../../04_FORMULA_BOOK.md) |
| `05` | [Market Microstructure](../../05_MARKET_MICROSTRUCTURE.md) |
| `06` | [Market Participants](../../06_MARKET_PARTICIPANTS.md) |
| `07` | [Counterfactual Simulator](../../07_COUNTERFACTUAL_SIMULATOR.md) |
| `08` | [Inventory and Capital](../../08_INVENTORY_AND_CAPITAL.md) |
| `09` | [Risk Constitution](../../09_RISK_CONSTITUTION.md) |
| `10` | [Execution State Machine](../../10_EXECUTION_STATE_MACHINE.md) |
| `11` | [Data Contracts](../../11_DATA_CONTRACTS.md) |
| `12` | [Recorder and Replay](../../12_RECORDER_AND_REPLAY.md) |
| `13` | [Infrastructure](../../13_INFRASTRUCTURE.md) |
| `14` | [Deployment and Docker](../../14_DEPLOYMENT_AND_DOCKER.md) |
| `16` | [Validation Matrix](../../16_VALIDATION_MATRIX.md) |
| `18` | [Operations and Monitoring](../../18_OPERATIONS_AND_MONITORING.md) |
| `arch-14` | [Async Concurrency and Ordered Commit](14_ASYNC_CONCURRENCY_AND_ORDERED_COMMIT.md) |

## 6. Operation traceability — 46/46

`DETAIL` means a focused L3 child exists. `PARENT+TABLE` means the operation is simple enough that
the L2 map plus the complete Prompt 2 contract row is the maintained depth. The operation names are
logical specifications, not invented Rust symbols. Every map number below is a Markdown link; each
contract key resolves in the clickable [contract key](#5-contract-key), and every published
Scenario/Test ID family resolves in [scenario navigation](#8-scenario-navigation).

| FOP | Module / logical operation | Map navigation | Contract | ARCH | Scenario/Test IDs | Depth |
|---|---|---|---|---|---|---|
| `FOP-A01` | Feed — capture/reconnect | [`015`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-015) | `11` | 001/013/015/016 | `FUNC-001/004/028`; `A-01/A-15/A-17`; `TEMP-001/017` | `PARENT+TABLE` |
| `FOP-A02` | Account — orders/fills/balances observation | [`020`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-020) / [`021`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-021) | `10/11` | 003/009/013/016/028/029 | `FUNC-014..020/027`; `TEMP-014/015/018` | `PARENT+TABLE` |
| `FOP-A03` | Metadata Adapter — point-in-time rules | [`016`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-016) | `03/11` | 009/013/015 | `FUNC-001/005/029`; `TEMP-010` | `PARENT+TABLE` |
| `FOP-A04` | Normalizer — typed event or rejection | [`015`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-015) | `11` | 013/016/017/018 | `FUNC-001/025`; `RAW-ORDER-01..04`; `TEMP-001/003` | `PARENT+TABLE` |
| `FOP-A05` | Clock — mode time and timers | [`023`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-023) | `11/13` | 003/009 | `FUNC-025/026`; `TEMP-023/025` | `PARENT+TABLE` |
| `FOP-A06` | Ordered Event Coordinator — serialize commits | [`025`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-025) | `00/11/arch-14` | 009/012/016 | `FUNC-002/025/031`; `CT-001..003/010/011/014/015`; `TEMP-001..009/022/027..029` | `DETAIL` |
| `FOP-A07` | Recorder — prioritized bounded evidence | [`026`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-026) | `12` | 001/018..021 | `FUNC-021/028`; `RAW-ORDER-05/07`; `TEMP-019..021/024` | `DETAIL` |
| `FOP-A08` | Replay — deterministic isolated run | [`027`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-027) | `12` | 003/009/018/021 | `FUNC-022/025`; `REPLAY-ISO-01..04`; `TEMP-023/026` | `DETAIL` |
| `FOP-B01` | Book reducer — coherent L2 | [`028`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-028) | `03/11` | 009/013/015/017 | `FUNC-001/004/008`; `CT-013`; `TEMP-017` | `DETAIL` |
| `FOP-B02` | Metadata Engine — effective rules | [`016`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-016) | `03/11` | 009/013/015 | `FUNC-003/005/029`; `TEMP-010` | `PARENT+TABLE` |
| `FOP-B03` | Fee Engine — fee asset/rate/timing | [`017`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-017) | `04/05/11` | 007/009/013 | `FUNC-006/009/020`; unit/golden tests | `PARENT+TABLE` |
| `FOP-B04` | Precision Engine — quantization constraints | [`017`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-017) | `03/04/11` | 009/013/015 | `FUNC-003/006/029`; boundary tests | `PARENT+TABLE` |
| `FOP-B05` | Global Market Graph — coherent generation | [`029`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-029) | `03` | 009/022 | `FUNC-005/031`; `TEMP-010`; generation-race tests | `DETAIL` |
| `FOP-B06` | Route Engine — definitions and economics | [`016`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-016) / [`017`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-017) | `03` | 009/014/022 | `FUNC-005..009/031`; `TEMP-004/010/029` | `PARENT+TABLE` |
| `FOP-B07` | `pair_to_routes` — affected-route index | [`016`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-016) | `03` | 009/022 | `FUNC-005/031`; `TEMP-010` | `PARENT+TABLE` |
| `FOP-B08` | Global Watcher — anomaly/attention proposal | [`016`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-016) / [`024`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-024) | `03` | `UNSPECIFIED` | `FUNC-004/023/024`; watcher policy tests | `PARENT+TABLE` |
| `FOP-B09` | HWC / Route Activation — compute priority | [`024`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-024) | `03/16` | 002/024 | `FUNC-010/023/024`; capability/support tests | `PARENT+TABLE` |
| `FOP-B10` | Market Atlas — empirical evidence | [`019`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-019) / [`024`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-024) | `03/08` | 009 | `FUNC-003/010/024`; provenance tests | `PARENT+TABLE` |
| `FOP-C01` | Formula Core — QF-001..110 | [`017`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-017) | `04` | 007/008/014 | `FUNC-006/008/009`; golden/property tests | `PARENT+TABLE` |
| `FOP-C02` | NetConvert — exact L2 conversion at q | [`030`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-030) | `04` | 007/014 | `FUNC-006/008/009`; QF-016 golden/property tests | `DETAIL` |
| `FOP-C03` | Opportunity — route/comparator decision | [`017`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-017) | `03/05` | 009/024 | `FUNC-005..009/013`; comparator tests | `PARENT+TABLE` |
| `FOP-C04` | Quant Feature Engine — bounded features | [`018`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-018) | `05` | 009/025 | `FUNC-003/010/031`; window/OOD tests | `PARENT+TABLE` |
| `FOP-C05` | FastL1/BBO-C2 — parity-safe acceleration | [`017`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-017) | `03/05` | 007/008/014 | `FUNC-006/007/008`; parity/fallback tests | `PARENT+TABLE` |
| `FOP-D01` | Participant/survival inference | [`018`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-018) | `06` | 002/009/025 | `FUNC-010/030/031`; support/OOD tests | `PARENT+TABLE` |
| `FOP-D02` | Liquidity/cross-market/maker inference | [`018`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-018) | `06` | 002/009/025 | `FUNC-010/024/030`; scoped capability tests | `PARENT+TABLE` |
| `FOP-D03` | Counterfactual Simulator — F0–F3 branches | [`018`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-018) | `07` | 002/009/025 | `FUNC-006/010/013/030`; simulation/falsification tests | `PARENT+TABLE` |
| `FOP-D04` | Model Artifact Manager — identity/promotion | [`024`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-024) | `06/16` | 002/009/024/025 | `FUNC-010/023/030`; registry integrity tests | `PARENT+TABLE` |
| `FOP-E01` | Inventory — actual exposure | [`019`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-019) / [`021`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-021) / [`022`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-022) | `08/10/11` | 009/012/028/029 | `FUNC-002/017/019/020/027`; `TEMP-014..016` | `PARENT+TABLE` |
| `FOP-E02` | Capital Reachability — feasible paths | [`019`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-019) | `08` | 009/024 | `FUNC-003/011/030`; reachability tests | `PARENT+TABLE` |
| `FOP-E03` | Terminal Viability — terminal constraints | [`019`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-019) | `08` | 009/024/025 | `FUNC-011/013/030`; terminal/OOD tests | `PARENT+TABLE` |
| `FOP-E04` | Position Sizer — validated q candidates | [`031`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-031) | `08` | 009/023..025 | `FUNC-011/012/030/031`; SI-022 property tests | `DETAIL` |
| `FOP-E05` | Portfolio Allocator — shared resources | [`019`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-019) / [`020`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-020) | `08` | 012/024 | `FUNC-012/024`; `TEMP-011`; capacity tests | `PARENT+TABLE` |
| `FOP-E06` | Bridge/Relocation — MOVE vs STAY | [`019`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-019) / [`022`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-022) / [`024`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-024) | `08` | 009/024/025 | `FUNC-020/024/030`; Later-V1 capability tests | `PARENT+TABLE` |
| `FOP-F01` | Risk Engine — preliminary/full authorization | [`032`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-032) | `09` | 006/009/025/026 | `FUNC-003/013/030`; `TEMP-012/016`; policy tests | `DETAIL` |
| `FOP-F02` | Reservation — atomic capacity claim | [`033`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-033) | `08/10` | 006/009/027 | `FUNC-012/015/017`; `TEMP-011/013/016`; atomicity tests | `DETAIL` |
| `FOP-F03` | Execution Coordinator — five machines | [`034`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-034) | `10` | 009/012/026..028 | `FUNC-003/014..018/026`; `TEMP-014..016`; model tests | `DETAIL` |
| `FOP-F04` | Execution Transport — mode-correct effects | [`035`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-035) | `10` | 003/009/013/026/027 | `FUNC-014..016/026`; `CT-006..008`; `TEMP-013/015/026` | `DETAIL` |
| `FOP-F05` | Recovery — current-exposure reduction | [`036`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-036) | `10` | 006/009/012/026..028 | `FUNC-017/018`; `TEMP-016`; Recovery scenarios | `DETAIL` |
| `FOP-F06` | Reconciliation — orders→fills→balances | [`037`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-037) | `10` | 009/012/015/019/021/027..029 | `FUNC-015/019/032`; `CT-009`; `TEMP-013/018/024/025` | `DETAIL` |
| `FOP-G01` | Accounting — disjoint attribution | [`022`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-022) | `04/08` | 007/012/028/029 | `FUNC-020/027`; ledger/property tests | `PARENT+TABLE` |
| `FOP-G02` | Capability Manager — exact admitted scope | [`024`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-024) | `16` | 002/024/025 | `FUNC-023/024/030`; manifest negative tests | `PARENT+TABLE` |
| `FOP-G03` | Operations/Health — alert/runbook | [`024`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-024) | `18` | `UNSPECIFIED` | `FUNC-021/023/032`; incident/runbook tests | `PARENT+TABLE` |
| `FOP-G04` | Infrastructure Monitor — resource safety | [`020`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-020) / [`023`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-023) / [`024`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-024) | `13` | 001/019 | `FUNC-013/021/032`; `TEMP-019/020/022`; fault tests | `PARENT+TABLE` |
| `FOP-G05` | Deployment/`botctl` — one runtime owner | [`024`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-024) | `14` | 012/021 | `FUNC-023/026/032`; `TEMP-024/025`; split-brain tests | `PARENT+TABLE` |
| `FOP-G06` | Licensing — constrain Live eligibility | [`024`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-024) | `14` | 024 | `FUNC-023/026/032`; license-failure tests | `PARENT+TABLE` |
| `FOP-G07` | Evidence closure — manifest/trace/facts | [`023`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-023) / [`024`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-024) | `12/16/18` | 003/009/021/024 | `FUNC-022/023/025/031`; evidence-integrity tests | `PARENT+TABLE` |

Result: 13 focused `DETAIL` operations plus 33 `PARENT+TABLE` operations equals 46/46 mapped
logical operations.

## 7. ARCH-to-map traceability — 29/29

The Prompt 1 report remains the disposition authority. This matrix makes every observation
navigable from its final disposition to affected operations/contracts, maintained maps and
published architecture scenarios. “Corrected” remains documentary only.

| ARCH | Final disposition | Modules / operations | Owning contract | Maintained map route | Scenario/Test route |
|---|---|---|---|---|---|
| `ARCH-001` | diagram corrected; implementation unverified | Feed/Recorder/Infra; `FOP-A01/A07/G04` | [Recorder](../../12_RECORDER_AND_REPLAY.md) | [`001`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-001) → [`026`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-026) → [`047`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-047) → [`054`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-054) | [A-03/A-15/A-16](../../_analysis/f2_final_integration/PROMPT1_GLOBAL_ARCHITECTURE_CORRECTION_REPORT.md#10-acceptance-scenario-coverage) |
| `ARCH-002` | documentation corrected; calibration required | Participants/Simulator/Capability; `FOP-D01..D04/G02` | [Participants](../../06_MARKET_PARTICIPANTS.md), [Simulator](../../07_COUNTERFACTUAL_SIMULATOR.md) | [`018`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-018) → [`052`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-052) → [`059`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-059) | [A-08/A-11/A-12/A-14](../../_analysis/f2_final_integration/PROMPT1_GLOBAL_ARCHITECTURE_CORRECTION_REPORT.md#10-acceptance-scenario-coverage) |
| `ARCH-003` | documentation corrected; tests not executed | Replay/Core/Transport; `FOP-A08/F04` | [Recorder/Replay](../../12_RECORDER_AND_REPLAY.md) | [`003`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-003) → [`027`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-027) → [`049`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-049) | [A-03/A-09/A-10 and REPLAY-ISO](../../_analysis/f2_final_integration/PROMPT1_GLOBAL_ARCHITECTURE_CORRECTION_REPORT.md#10-acceptance-scenario-coverage) |
| `ARCH-004` | already conformant | venue-aware Data/Replay; `FOP-A01/A08` | [Data](../../11_DATA_CONTRACTS.md), [Recorder/Replay](../../12_RECORDER_AND_REPLAY.md) | [`001`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-001) → [`015`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-015) → [`039`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-039) | [A-04/A-13](../../_analysis/f2_final_integration/PROMPT1_GLOBAL_ARCHITECTURE_CORRECTION_REPORT.md#10-acceptance-scenario-coverage) |
| `ARCH-005` | documentation corrected | atlas/catalog/interface navigation; all FOPs | [Component Catalog](../../_analysis/pass13_master_architecture/COMPONENT_CATALOG.md) | [`002`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-002) → [`015..024`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-015) → [`025..037`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-025) → [`058`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-058) | [A-21/A-22/A-24](../../_analysis/f2_final_integration/PROMPT1_GLOBAL_ARCHITECTURE_CORRECTION_REPORT.md#10-acceptance-scenario-coverage) |
| `ARCH-006` | diagram corrected; implementation unverified | Sizing/Risk/Reservation/Execution; `FOP-E04/F01..F04` | [Risk](../../09_RISK_CONSTITUTION.md), [Execution](../../10_EXECUTION_STATE_MACHINE.md) | [`011`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-011) → [`031..035`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-031) → [`044`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-044) → [`055`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-055) | [A-05/A-07/A-16..A-18](../../_analysis/f2_final_integration/PROMPT1_GLOBAL_ARCHITECTURE_CORRECTION_REPORT.md#10-acceptance-scenario-coverage) |
| `ARCH-007` | already conformant | Fee/Formula/Accounting; `FOP-B03/C01/C02/G01` | [Formula Book](../../04_FORMULA_BOOK.md) | [`017`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-017) → [`030`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-030) → [`022`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-022) | [A-07/A-20/A-23](../../_analysis/f2_final_integration/PROMPT1_GLOBAL_ARCHITECTURE_CORRECTION_REPORT.md#10-acceptance-scenario-coverage) |
| `ARCH-008` | already conformant | FastL1/Formula; `FOP-C01/C05` | [Formula Book](../../04_FORMULA_BOOK.md) | [`017`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-017) → [`030`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-030) | [A-07/A-20/A-22](../../_analysis/f2_final_integration/PROMPT1_GLOBAL_ARCHITECTURE_CORRECTION_REPORT.md#10-acceptance-scenario-coverage) |
| `ARCH-009` | documentation corrected; tests pending | all version-sensitive operations | [Master](../../00_MASTER_ARCHITECTURE.md) | [`007`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-007) → [`040`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-040) → [`044`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-044) | [A-07/A-16/A-17](../../_analysis/f2_final_integration/PROMPT1_GLOBAL_ARCHITECTURE_CORRECTION_REPORT.md#10-acceptance-scenario-coverage) |
| `ARCH-010` | diagram corrected | C2 runtime workers/C5 science; `FOP-A06/D01..D03` | [Async spec](14_ASYNC_CONCURRENCY_AND_ORDERED_COMMIT.md) | [`003`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-003) → [`040`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-040) → [`049`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-049) → [`059`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-059) | [A-03/A-09/A-16/A-20](../../_analysis/f2_final_integration/PROMPT1_GLOBAL_ARCHITECTURE_CORRECTION_REPORT.md#10-acceptance-scenario-coverage) |
| `ARCH-011` | `OPEN_HUMAN_DECISION` | Route fanout; `FOP-A06/B06/E05` | [Fanout policy](../../_analysis/async_concurrency_architecture/ROUTE_FANOUT_DECISION_POLICY_CONTRACT.md) | [`041`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-041) ↔ [`042`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-042) | [A-03/A-16/A-18..A-20](../../_analysis/f2_final_integration/PROMPT1_GLOBAL_ARCHITECTURE_CORRECTION_REPORT.md#10-acceptance-scenario-coverage) |
| `ARCH-012` | documentation corrected; implementation unverified | canonical owners; Reservation/Inventory/Accounting | [State ownership](../../_analysis/pass13_master_architecture/STATE_OWNERSHIP_MATRIX.md) | [`002`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-002) → [`012`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-012) → [`033`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-033) | [A-02/A-04..A-07](../../_analysis/f2_final_integration/PROMPT1_GLOBAL_ARCHITECTURE_CORRECTION_REPORT.md#10-acceptance-scenario-coverage) |
| `ARCH-013` | `OPEN_EXTERNAL_REVALIDATION` | adapters/Data; `FOP-A01..A04/B01..B04/F04` | [Data](../../11_DATA_CONTRACTS.md) | [`006`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-006) → [`014`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-014) → [`039`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-039) | [A-01/A-07/A-13/A-22](../../_analysis/f2_final_integration/PROMPT1_GLOBAL_ARCHITECTURE_CORRECTION_REPORT.md#10-acceptance-scenario-coverage) |
| `ARCH-014` | documentation corrected | Book/NetConvert/FastL1; `FOP-B06/C01/C02/C05` | [Formula](../../04_FORMULA_BOOK.md) | [`012`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-012) → [`017`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-017) → [`030`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-030) | [A-07/A-16/A-17/A-20](../../_analysis/f2_final_integration/PROMPT1_GLOBAL_ARCHITECTURE_CORRECTION_REPORT.md#10-acceptance-scenario-coverage) |
| `ARCH-015` | diagram corrected | Feed/Book/readiness; `FOP-A01/A03/B01/B02` | [Data](../../11_DATA_CONTRACTS.md) | [`006`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-006) → [`015`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-015) → [`028`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-028) → [`050`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-050) | [A-01/A-07/A-15..A-17](../../_analysis/f2_final_integration/PROMPT1_GLOBAL_ARCHITECTURE_CORRECTION_REPORT.md#10-acceptance-scenario-coverage) |
| `ARCH-016` | `OPEN_HUMAN_DECISION`; tests pending | capture/Normalizer/orderer; `FOP-A01/A04/A06` | [Data](../../11_DATA_CONTRACTS.md) | [`014`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-014) → [`025`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-025) → [`039`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-039) | [A-03/A-07/A-16; RAW-ORDER-04](../../_analysis/f2_final_integration/PROMPT1_GLOBAL_ARCHITECTURE_CORRECTION_REPORT.md#10-acceptance-scenario-coverage) |
| `ARCH-017` | documentation corrected; tests pending | Normalizer/Book/Recorder; `FOP-A04/B01` | [Data](../../11_DATA_CONTRACTS.md) | [`014`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-014) → [`015`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-015) → [`039`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-039) | [A-01/A-07/A-13; RAW-ORDER-02/03](../../_analysis/f2_final_integration/PROMPT1_GLOBAL_ARCHITECTURE_CORRECTION_REPORT.md#10-acceptance-scenario-coverage) |
| `ARCH-018` | documentation corrected; tests pending | orderer/Recorder/Replay; `FOP-A06..A08` | [Recorder/Replay](../../12_RECORDER_AND_REPLAY.md) | [`014`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-014) → [`026`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-026) → [`047`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-047) | [A-03/A-07/A-15; RAW-ORDER-01/04..06](../../_analysis/f2_final_integration/PROMPT1_GLOBAL_ARCHITECTURE_CORRECTION_REPORT.md#10-acceptance-scenario-coverage) |
| `ARCH-019` | documentation corrected; tests not implemented | Recorder/Risk/Reconciliation; `FOP-A07/F06/G04` | [Recorder](../../12_RECORDER_AND_REPLAY.md) | [`008`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-008) → [`026`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-026) → [`047`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-047) → [`054`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-054) | [A-05/A-15..A-17/A-24; RAW-ORDER-07](../../_analysis/f2_final_integration/PROMPT1_GLOBAL_ARCHITECTURE_CORRECTION_REPORT.md#10-acceptance-scenario-coverage) |
| `ARCH-020` | documentation corrected; calibration required | queues/Recorder/workers/Infra; `FOP-A06/A07/G04` | [Queue matrix](../../_analysis/async_concurrency_architecture/ASYNC_QUEUE_AND_BACKPRESSURE_MATRIX.md) | [`026`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-026) → [`040`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-040) → [`048`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-048) → [`054`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-054) | [A-15/A-16/A-20/A-24](../../_analysis/f2_final_integration/PROMPT1_GLOBAL_ARCHITECTURE_CORRECTION_REPORT.md#10-acceptance-scenario-coverage) |
| `ARCH-021` | already conformant | Recorder/checkpoint/restart; `FOP-A07/A08/F06` | [Recorder](../../12_RECORDER_AND_REPLAY.md) | [`023`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-023) → [`047`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-047) → [`050`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-050) | [A-07/A-15/A-24](../../_analysis/f2_final_integration/PROMPT1_GLOBAL_ARCHITECTURE_CORRECTION_REPORT.md#10-acceptance-scenario-coverage) |
| `ARCH-022` | documentation corrected; implementation unverified | Graph/Route/index; `FOP-B05..B07` | [Graph](../../03_MARKET_GRAPH_AND_ROUTES.md) | [`007`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-007) → [`029`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-029) → [`043`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-043) | [A-03/A-07/A-16/A-17](../../_analysis/f2_final_integration/PROMPT1_GLOBAL_ARCHITECTURE_CORRECTION_REPORT.md#10-acceptance-scenario-coverage) |
| `ARCH-023` | `OPEN_HUMAN_DECISION` | Formula/Sizing; `FOP-C01/E04` | [Formula](../../04_FORMULA_BOOK.md), [Sizing](../inventory-capital/06_POSITION_SIZING_VALIDATED_CAPACITY_AND_SEARCH.md) | [`019`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-019) → [`031`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-031) | [A-16/A-19/A-20/A-23](../../_analysis/f2_final_integration/PROMPT1_GLOBAL_ARCHITECTURE_CORRECTION_REPORT.md#10-acceptance-scenario-coverage) |
| `ARCH-024` | diagram corrected; implementation unverified | Sizing/Risk/Capability; `FOP-E03/E04/F01/G02` | [Validation](../../16_VALIDATION_MATRIX.md) | [`011`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-011) → [`024`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-024) → [`056`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-056) → [`060`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-060) | [A-05/A-11/A-14/A-18/A-23](../../_analysis/f2_final_integration/PROMPT1_GLOBAL_ARCHITECTURE_CORRECTION_REPORT.md#10-acceptance-scenario-coverage) |
| `ARCH-025` | documentation corrected; calibration required | Simulator/models/Risk; `FOP-D01..D04/E03/E04/F01` | [Simulator](../../07_COUNTERFACTUAL_SIMULATOR.md) | [`013`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-013) → [`018`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-018) → [`052`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-052) | [A-08/A-11/A-12/A-14/A-20](../../_analysis/f2_final_integration/PROMPT1_GLOBAL_ARCHITECTURE_CORRECTION_REPORT.md#10-acceptance-scenario-coverage) |
| `ARCH-026` | `OPEN_HUMAN_DECISION` | Risk/Execution; `FOP-F01/F03/F04/F05` | [Risk](../../09_RISK_CONSTITUTION.md) | [`032`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-032) → [`044`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-044) → [`055`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-055) | [A-05/A-07/A-16/A-17/A-23](../../_analysis/f2_final_integration/PROMPT1_GLOBAL_ARCHITECTURE_CORRECTION_REPORT.md#10-acceptance-scenario-coverage) |
| `ARCH-027` | `OPEN_HUMAN_DECISION` | Reservation/Execution; `FOP-F02..F06` | [Execution](../../10_EXECUTION_STATE_MACHINE.md) | [`033`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-033) → [`044`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-044) → [`053`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-053) | [A-02/A-05/A-07/A-18/A-19/A-23](../../_analysis/f2_final_integration/PROMPT1_GLOBAL_ARCHITECTURE_CORRECTION_REPORT.md#10-acceptance-scenario-coverage) |
| `ARCH-028` | documentation corrected | Fill/Inventory/Accounting; `FOP-A02/E01/F03/G01` | [Inventory](../../08_INVENTORY_AND_CAPITAL.md) | [`002`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-002) → [`021`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-021) → [`022`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-022) → [`053`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-053) | [A-02/A-07/A-11/A-22](../../_analysis/f2_final_integration/PROMPT1_GLOBAL_ARCHITECTURE_CORRECTION_REPORT.md#10-acceptance-scenario-coverage) |
| `ARCH-029` | documentation corrected | Account/Inventory/Accounting; `FOP-A02/E01/G01` | [Data](../../11_DATA_CONTRACTS.md), [Inventory](../../08_INVENTORY_AND_CAPITAL.md) | [`021`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-021) → [`022`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-022) → [`053`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-053) | [A-01/A-02/A-07/A-22](../../_analysis/f2_final_integration/PROMPT1_GLOBAL_ARCHITECTURE_CORRECTION_REPORT.md#10-acceptance-scenario-coverage) |

Result: **29/29 ARCH dispositions have an explicit module/operation, contract, map and scenario
route**. The five observations absent from the earlier FOP-only projection (`004/005/010/011/020`)
are now represented without changing their Prompt 1 status.

## 8. Scenario navigation

### 8.1 Cross-domain A scenarios — 24/24

| Scenario | Primary map route | Scenario | Primary map route |
|---|---|---|---|
| [`A-01`](../../_analysis/f2_final_integration/PROMPT1_GLOBAL_ARCHITECTURE_CORRECTION_REPORT.md#10-acceptance-scenario-coverage) | [`015`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-015) → [`039`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-039) → [`052`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-052) | [`A-13`](../../_analysis/f2_final_integration/PROMPT1_GLOBAL_ARCHITECTURE_CORRECTION_REPORT.md#10-acceptance-scenario-coverage) | [`014`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-014) → [`039`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-039) → [`052`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-052) |
| [`A-02`](../../_analysis/f2_final_integration/PROMPT1_GLOBAL_ARCHITECTURE_CORRECTION_REPORT.md#10-acceptance-scenario-coverage) | [`002`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-002) → [`033`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-033) → [`053`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-053) | [`A-14`](../../_analysis/f2_final_integration/PROMPT1_GLOBAL_ARCHITECTURE_CORRECTION_REPORT.md#10-acceptance-scenario-coverage) | [`018`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-018) → [`024`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-024) → [`059`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-059) |
| [`A-03`](../../_analysis/f2_final_integration/PROMPT1_GLOBAL_ARCHITECTURE_CORRECTION_REPORT.md#10-acceptance-scenario-coverage) | [`003`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-003) → [`040`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-040) / [`041`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-041) / [`042`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-042) / [`043`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-043) → [`049`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-049) | [`A-15`](../../_analysis/f2_final_integration/PROMPT1_GLOBAL_ARCHITECTURE_CORRECTION_REPORT.md#10-acceptance-scenario-coverage) | [`026`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-026) → [`047`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-047) / [`048`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-048) → [`054`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-054) |
| [`A-04`](../../_analysis/f2_final_integration/PROMPT1_GLOBAL_ARCHITECTURE_CORRECTION_REPORT.md#10-acceptance-scenario-coverage) | [`001`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-001) → [`035`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-035) → [`057`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-057) | [`A-16`](../../_analysis/f2_final_integration/PROMPT1_GLOBAL_ARCHITECTURE_CORRECTION_REPORT.md#10-acceptance-scenario-coverage) | [`040`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-040) / [`041`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-041) / [`042`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-042) / [`043`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-043) / [`044`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-044) → [`051`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-051) / [`055`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-055) |
| [`A-05`](../../_analysis/f2_final_integration/PROMPT1_GLOBAL_ARCHITECTURE_CORRECTION_REPORT.md#10-acceptance-scenario-coverage) | [`011`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-011) → [`032`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-032) / [`033`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-033) / [`034`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-034) / [`035`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-035) → [`055`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-055) | [`A-17`](../../_analysis/f2_final_integration/PROMPT1_GLOBAL_ARCHITECTURE_CORRECTION_REPORT.md#10-acceptance-scenario-coverage) | [`040`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-040) / [`044`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-044) / [`046`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-046) → [`053`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-053) / [`055`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-055) |
| [`A-06`](../../_analysis/f2_final_integration/PROMPT1_GLOBAL_ARCHITECTURE_CORRECTION_REPORT.md#10-acceptance-scenario-coverage) | [`002`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-002) / [`003`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-003) → [`029`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-029) / [`049`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-049) | [`A-18`](../../_analysis/f2_final_integration/PROMPT1_GLOBAL_ARCHITECTURE_CORRECTION_REPORT.md#10-acceptance-scenario-coverage) | [`012`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-012) → [`031`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-031) / [`033`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-033) / [`044`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-044) |
| [`A-07`](../../_analysis/f2_final_integration/PROMPT1_GLOBAL_ARCHITECTURE_CORRECTION_REPORT.md#10-acceptance-scenario-coverage) | [`007`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-007) / [`014`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-014) → [`030`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-030) / [`040`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-040) / [`044`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-044) | [`A-19`](../../_analysis/f2_final_integration/PROMPT1_GLOBAL_ARCHITECTURE_CORRECTION_REPORT.md#10-acceptance-scenario-coverage) | [`012`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-012) → [`031`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-031) / [`033`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-033) / [`044`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-044) |
| [`A-08`](../../_analysis/f2_final_integration/PROMPT1_GLOBAL_ARCHITECTURE_CORRECTION_REPORT.md#10-acceptance-scenario-coverage) | [`018`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-018) / [`024`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-024) → [`052`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-052) / [`059`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-059) | [`A-20`](../../_analysis/f2_final_integration/PROMPT1_GLOBAL_ARCHITECTURE_CORRECTION_REPORT.md#10-acceptance-scenario-coverage) | [`017`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-017) / [`018`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-018) → [`030`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-030) / [`040`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-040) → [`056`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-056) |
| [`A-09`](../../_analysis/f2_final_integration/PROMPT1_GLOBAL_ARCHITECTURE_CORRECTION_REPORT.md#10-acceptance-scenario-coverage) | [`001`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-001) / [`003`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-003) → [`027`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-027) / [`049`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-049) | [`A-21`](../../_analysis/f2_final_integration/PROMPT1_GLOBAL_ARCHITECTURE_CORRECTION_REPORT.md#10-acceptance-scenario-coverage) | [`002`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-002) → [`015..024`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-015) → [`025..037`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-025) |
| [`A-10`](../../_analysis/f2_final_integration/PROMPT1_GLOBAL_ARCHITECTURE_CORRECTION_REPORT.md#10-acceptance-scenario-coverage) | [`003`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-003) / [`005`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-005) → [`024`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-024) / [`057`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-057) | [`A-22`](../../_analysis/f2_final_integration/PROMPT1_GLOBAL_ARCHITECTURE_CORRECTION_REPORT.md#10-acceptance-scenario-coverage) | [`058`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-058) → owning contract |
| [`A-11`](../../_analysis/f2_final_integration/PROMPT1_GLOBAL_ARCHITECTURE_CORRECTION_REPORT.md#10-acceptance-scenario-coverage) | [`013`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-013) / [`018`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-018) → [`021`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-021) / [`022`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-022) / [`053`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-053) | [`A-23`](../../_analysis/f2_final_integration/PROMPT1_GLOBAL_ARCHITECTURE_CORRECTION_REPORT.md#10-acceptance-scenario-coverage) | [`032`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-032) / [`055`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-055) / [`058`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-058) |
| [`A-12`](../../_analysis/f2_final_integration/PROMPT1_GLOBAL_ARCHITECTURE_CORRECTION_REPORT.md#10-acceptance-scenario-coverage) | [`013`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-013) / [`018`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-018) → [`032`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-032) / [`055`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-055) | [`A-24`](../../_analysis/f2_final_integration/PROMPT1_GLOBAL_ARCHITECTURE_CORRECTION_REPORT.md#10-acceptance-scenario-coverage) | [`005`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-005) / [`024`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-024) → [`056`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-056) / [`058`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-058) / [`060`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-060) |

The exact triggers, expected results and statuses remain in the
[Prompt 1 scenario matrix](../../_analysis/f2_final_integration/PROMPT1_GLOBAL_ARCHITECTURE_CORRECTION_REPORT.md).

### 8.2 CT concurrency scenarios — 15/15

| Scenario | Map route | Scenario | Map route |
|---|---|---|---|
| [`CT-001`](../../_analysis/async_concurrency_architecture/CONCURRENCY_REPLAY_DETERMINISM_CONTRACT.md#scheduler-independence-fixtures) | [`040`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-040) / [`041`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-041) / [`042`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-042) / [`049`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-049) | [`CT-009`](../../_analysis/async_concurrency_architecture/CONCURRENCY_REPLAY_DETERMINISM_CONTRACT.md#scheduler-independence-fixtures) | [`046`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-046) / [`050`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-050) / [`053`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-053) |
| [`CT-002`](../../_analysis/async_concurrency_architecture/CONCURRENCY_REPLAY_DETERMINISM_CONTRACT.md#scheduler-independence-fixtures) | [`040`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-040) | [`CT-010`](../../_analysis/async_concurrency_architecture/CONCURRENCY_REPLAY_DETERMINISM_CONTRACT.md#scheduler-independence-fixtures) | [`048`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-048) |
| [`CT-003`](../../_analysis/async_concurrency_architecture/CONCURRENCY_REPLAY_DETERMINISM_CONTRACT.md#scheduler-independence-fixtures) | [`040`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-040) / [`041`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-041) / [`042`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-042) | [`CT-011`](../../_analysis/async_concurrency_architecture/CONCURRENCY_REPLAY_DETERMINISM_CONTRACT.md#scheduler-independence-fixtures) | [`040`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-040) / [`051`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-051) |
| [`CT-004`](../../_analysis/async_concurrency_architecture/CONCURRENCY_REPLAY_DETERMINISM_CONTRACT.md#scheduler-independence-fixtures) | [`047`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-047) / [`048`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-048) / [`054`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-054) | [`CT-012`](../../_analysis/async_concurrency_architecture/CONCURRENCY_REPLAY_DETERMINISM_CONTRACT.md#scheduler-independence-fixtures) | [`047`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-047) / [`054`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-054) |
| [`CT-005`](../../_analysis/async_concurrency_architecture/CONCURRENCY_REPLAY_DETERMINISM_CONTRACT.md#scheduler-independence-fixtures) | [`048`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-048) / [`054`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-054) | [`CT-013`](../../_analysis/async_concurrency_architecture/CONCURRENCY_REPLAY_DETERMINISM_CONTRACT.md#scheduler-independence-fixtures) | [`028`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-028) / [`048`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-048) / [`052`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-052) |
| [`CT-006`](../../_analysis/async_concurrency_architecture/CONCURRENCY_REPLAY_DETERMINISM_CONTRACT.md#scheduler-independence-fixtures) | [`046`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-046) / [`053`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-053) | [`CT-014`](../../_analysis/async_concurrency_architecture/CONCURRENCY_REPLAY_DETERMINISM_CONTRACT.md#scheduler-independence-fixtures) | [`048`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-048) / [`049`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-049) |
| [`CT-007`](../../_analysis/async_concurrency_architecture/CONCURRENCY_REPLAY_DETERMINISM_CONTRACT.md#scheduler-independence-fixtures) | [`045`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-045) / [`046`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-046) / [`053`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-053) | [`CT-015`](../../_analysis/async_concurrency_architecture/CONCURRENCY_REPLAY_DETERMINISM_CONTRACT.md#scheduler-independence-fixtures) | [`040`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-040) / [`041`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-041) / [`042`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-042) / [`049`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-049) |
| [`CT-008`](../../_analysis/async_concurrency_architecture/CONCURRENCY_REPLAY_DETERMINISM_CONTRACT.md#scheduler-independence-fixtures) | [`046`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-046) / [`053`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-053) |  |  |

### 8.3 Other published registers

| Register | Count | Navigation and authority | Coverage result |
|---|---:|---|---|
| `FUNC-001..032` | 32 | Each ID occurs in the 46-row FOP matrix above; exact behavior is in the [Prompt 2 scenario matrix](../../_analysis/f2_final_integration/PROMPT2_FUNCTIONAL_ARCHITECTURE_CORRECTION_REPORT.md#10-functional-acceptance-scenarios) | 32/32 linked |
| `TEMP-001..029` | 29 | Each row links a FOP and/or `ARCH-MAP-*` in the [Prompt 3 temporal registry](../../_analysis/async_concurrency_architecture/CONCURRENCY_REPLAY_DETERMINISM_CONTRACT.md#functional-temporal-acceptance-matrix) | 29/29 linked |
| `RAW-ORDER-01..07` | 7 | [`014`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-014) / [`026`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-026) / [`039`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-039) / [`047`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-047) / [`054`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-054), with exact expected results in [Prompt 1](../../_analysis/f2_final_integration/PROMPT1_GLOBAL_ARCHITECTURE_CORRECTION_REPORT.md#raworder-acceptance-specifications) | 7/7 linked |
| `REPLAY-ISO-01..04` | 4 | [`001`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-001) / [`003`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-003) / [`027`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-027) / [`049`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-049) / [`057`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-057) / [`059`](15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-059), with exact expected results in [Prompt 1](../../_analysis/f2_final_integration/PROMPT1_GLOBAL_ARCHITECTURE_CORRECTION_REPORT.md#replay-isolation-acceptance-specifications) | 4/4 linked |

No scenario content is reconstructed here. This index only supplies a route to the existing trigger,
expected result and status.

## 9. Explicit depth limits and open leaves

All 46 logical operations are navigable and have contract tables. Ten operations cannot descend to
an implementation-ready L3 leaf because an authoritative policy, schema or calibration remains
open. This count is the unique FOP set in the table below, not an estimate.

| Open boundary | Affected FOPs | Required owner/decision | Current safe representation |
|---|---|---|---|
| Pre-sequence concurrent-arrival arbitration (`ARCH-016`) | `FOP-A01/A04/A06` | Data/Architecture human decision | Final order is unique and immutable; tie policy is `UNSPECIFIED` |
| Physical P0 durability acknowledgement (`ARCH-019`) | `FOP-A07` | Data/Recorder/Infrastructure design plus fault evidence | Accepted handoff is not claimed physically durable |
| Route fanout selection (`ARCH-011`) | `FOP-B06` | Replay/Shadow benchmark plus human selection | Both `BATCH_SELECT` and deterministic `EARLY_COMMIT` remain candidates |
| HWC activation calibration | `FOP-B09` | Graph/Validation calibration | Compute priority only; never permission |
| Exact q-search policy/proof boundary (`ARCH-023`) | `FOP-E04` | Capital/Validation decision and evidence | Every selected q independently passes gates; finite samples are not proof |
| `RiskDecision.allowed/action` mapping (`ARCH-026`) | `FOP-F01` | Risk/Data human decision | Contradictory or unresolved pair fails closed |
| Field-level `RiskReservation` schema (`ARCH-027`) | `FOP-F02` | Data/Execution/Risk human decision | Ownership/lifecycle semantics only; no invented fields |
| Licensing policy details | `FOP-G06` | Deployment/Security/human decision | License can narrow new-risk eligibility; safety paths remain |

Unique affected operation set:
`A01, A04, A06, A07, B06, B09, E04, F01, F02, G06` = **10**.

These are depth limits, not contradictions silently resolved by a map.

## 10. Status and metadata rules

- `LOGICAL_SPEC`: documented logical function or transition; not implementation evidence.
- `RESEARCH`: isolated research capability/evidence path.
- `FUTURE`: not current V1 and not activated.
- `IMPLEMENTED`: used only when authorized code evidence exists; no Prompt 4 map adds this status.
- `UNSPECIFIED`: the source does not define the requested field.
- `OPEN`: the responsible owner/human decision remains required.

Maps `001..050` expose every mandatory Prompt 4 field through the normalized
[metadata registry](17_ARCHITECTURE_MAP_METADATA_REGISTRY.md). Maps `051..060` record Map ID,
title, family/domain, depth, parent, owner, inputs, outputs, states, dependencies, versions,
C-class, transitions/errors, QF/SI/ARCH, scenarios/tests, exact source, status and open questions
beside their Mermaid source. Their semantics remain owned by the linked contracts.

## 11. Non-authority statement

This index and the atlas do not:

- modify Formula Book equations;
- select an open Risk, Reservation, ingress, fanout, Recorder or licensing policy;
- change an Execution state machine;
- assert that documentary tests passed;
- authorize implementation, Hyperliquid access, MicroLive/Live trading or capital.
