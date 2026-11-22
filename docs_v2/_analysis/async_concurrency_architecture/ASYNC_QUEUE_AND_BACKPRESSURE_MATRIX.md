# Async Queue and Backpressure Matrix

`DOCUMENTATION STATUS: AWAITING FINAL HUMAN REVIEW`

All capacities, worker counts and numeric waits are **calibration-required and currently OPEN** unless
an owning contract explicitly records an approved value. Every queue is bounded and instrumented.
“Drop” always means an explicit, counted policy disposition; it never means silent loss.

| Boundary | Producer → consumer | Content / ordering | Full behavior | Supersede/drop eligibility | Priority | Coordinator may block? | Shutdown |
|---|---|---|---|---|---|---|---|
| market ingress | C3 feed → C0 orderer | source observations; source order retained | bounded upstream pressure or invalidate affected Book and resync | no causal drop followed by valid claim; derived latest-value views only | canonical source | no indefinite wait | stop intake, preserve/invalidate explicitly |
| account/fill ingress | C3 account → C0 orderer | orders/fills/balances; causally ordered/deduped | declare unhealthy, no new risk, reconcile | never drop unique account/fill evidence | highest | no indefinite wait | drain critical evidence or mark unresolved |
| metadata ingress | C3 adapter → C0 | versioned rules | affected capability NON-READY if not preserved | supersede only with proved version semantics | high | bounded only | persist last valid + missingness |
| timer/control | clock/admin → C0 | explicit ordered events | reject new optional command; preserve safety timers | no safety-timer loss | high | bounded only | process safe-stop controls |
| C2 request | C0/C1 → worker pool | immutable job + versions/deadline/generation | do inline/simple fallback, reject optional work or supersede older job | stale/older derived jobs may be canceled | below safety events | no | cancel/cooperative drain |
| C2 result | workers → C0 | proposal; deterministic identity | discard late/stale/duplicate proposal | yes, by identity/generation | below source/account events | no | discard after closure unless required evidence |
| effect request | C0 → C3 executor | immutable Submit/Cancel/Query effect | fail effect explicitly; `UNKNOWN` when transmission ambiguous | Submit never silently replaced; queries may dedup if exact | cancel/query safety above new submit | no | stop new submits; continue bounded safety effects |
| effect result | C3 → C0 | normalized ACK/status/fill/error | account unhealthy/UNKNOWN/reconcile if unavailable | never lose unique result/fill | highest | no | drain or persist unresolved |
| Recorder P0 | Core → C4 Recorder | execution/account/fill/journal | Recorder critical health; block new risk by owned policy before silent loss | never shed | critical | enqueue bounded; disk never | drain/finalize or mark incomplete |
| Recorder P1 | Core → C4 Recorder | protected market/infra RAW windows around executions or incidents | preserve while pinned; missing range invalidates/lowers affected evidence | only explicit scope/retention policy with missingness | high | enqueue bounded | close manifest with quality state |
| Recorder P2 | Core → C4 Recorder | general market RAW/normalized capture outside protected windows | explicit sample/coarsen/drop with scoped gap and quality invalidation | yes, only by declared pressure policy | lower | no | bounded close with missingness |
| Recorder P3 | Core → C4 Recorder | derived features/opportunities/analytics/diagnostics | shed/delay/recompute first with counters | yes, declared | lowest | no | best-effort bounded drain |
| checkpoint handoff | C0 snapshot capture → C4 | coherent cursor + immutable snapshot handle | skip/supersede checkpoint; journal remains truth | older unstarted checkpoint may supersede | medium | only bounded capture | last complete checkpoint only |
| metrics/traces | Core → C4 exporter | counters/spans/structured events | aggregate/sample/drop optional detail | yes, never hide missingness | lower | no | bounded flush |
| archive | C4 writer → remote archive | closed verified chunks | retry/backoff locally; retain manifest/health | never relabel unavailable as archived | background | no | persist pending state |
| admin/report | local control → C4/C5 | bounded request/job | reject busy/queue full | optional jobs may cancel | below safety | no | reject/finish bounded work |

## Prompt 3 replay and stress disposition

This is the required audit extension of the matrix above, not a second queue authority. Every
boundary retains its exact ordering, overflow and shutdown rule from the main row.

| Boundary | Replay evidence | Required stress/failure test | Status |
|---|---|---|---|
| market ingress | assigned source order, gaps and Book invalidation reproduce | burst/full queue, disconnect, gap and resync while decision work runs | `SPECIFIED; TEST_REQUIRED` |
| account/fill ingress | unique fill/order/balance evidence reproduces exactly once | full queue plus fill/cancel race; prove no silent unique-evidence loss | `SPECIFIED; TEST_REQUIRED` |
| metadata ingress | rule version and affected non-readiness reproduce | incompatible update, supersession and saturation during Graph rebuild | `SPECIFIED; TEST_REQUIRED` |
| timer/control | timer/control sequence is recorded and mode-clock reproducible | safety timer amid optional-command flood and shutdown | `SPECIFIED; TEST_REQUIRED` |
| C2 request | job identity/generation/deadline and overflow disposition recorded | full request queue, supersession, cancellation and worker panic | `SPECIFIED; TEST_REQUIRED; CAPACITY_OPEN` |
| C2 result | result identity plus stale/late/duplicate disposition recorded | reverse completion order, duplicate, missing and full result queue | `SPECIFIED; TEST_REQUIRED; CT-001..003/011` |
| effect request | immutable request identity and enqueue outcome recorded | full queue with cancels/queries outranking new submit; ambiguous send | `SPECIFIED; TEST_REQUIRED` |
| effect result | all ACK/status/fill/error observations re-enter ordered stream | lost/delayed/reordered ACK, fill-before-ACK and cancel race | `SPECIFIED; TEST_REQUIRED; CT-006..008` |
| Recorder P0 | handoff, backlog, critical health and durability boundary recorded | disk stall/full, crash at handoff/write/flush boundary; no new risk before silent loss | `SPECIFIED; TEST_REQUIRED; ARCH-019 OPEN` |
| Recorder P1 | pinned window range, quality and gap reproduce | pin under pressure; shed P3 then P2 without corrupting P1 | `SPECIFIED; TEST_REQUIRED` |
| Recorder P2 | sampling/drop policy and exact missing range recorded | sustained market burst; explicit gap/quality invalidation; canonical decision unaffected | `SPECIFIED; TEST_REQUIRED; CT-004` |
| Recorder P3 | shed/delay counters and lineage recorded | diagnostics flood; first-shed proof; reconstruct only when lower lineage exists | `SPECIFIED; TEST_REQUIRED; CT-004` |
| checkpoint handoff | cursor, accepted complete checkpoint and supersession reproduce | rapid snapshots, slow writer, crash before/after manifest completion | `SPECIFIED; TEST_REQUIRED; ARCH-019 OPEN` |
| metrics/traces | loss/sample state recorded separately from DecisionTrace | stalled exporter and high-cardinality rejection; Core remains live | `SPECIFIED; TEST_REQUIRED; CT-005` |
| archive | closed chunk/hash and pending upload state reproduce | remote outage/backoff/restart; local evidence remains and no decision block | `SPECIFIED; TEST_REQUIRED; CT-012` |
| admin/report | request ID, rejection/cancel and result manifest recorded | request flood during safety work and shutdown; busy rejected deterministically | `SPECIFIED; TEST_REQUIRED` |

## Five-state boundary audit

This annex completes the required normal/full/stalled/shutdown/failure disposition for the same 16
authoritative rows. It does not redefine capacity, ordering, overflow or priority from the main
matrix.

| Boundary | Normal | Full | Stalled | Shutdown | Failure |
|---|---|---|---|---|---|
| market ingress | admit captured observations in declared source order | bounded pressure or invalidate affected Book | age/backlog breach invalidates scope and requests resync | stop intake; preserve or explicitly invalidate remainder | gap/disconnect evidence; affected Book remains NON-READY until resync proof |
| account/fill ingress | admit/dedupe orders, fills and balances | protect unique evidence; affected new risk off | account health fails; queries/reconciliation start | critical drain or explicit unresolved status | no silent unique-evidence loss; retain claims and reconcile |
| metadata ingress | apply version-compatible rule events | affected capability NON-READY | keep last valid only within its contract; mark stale/missing | retain last valid plus missingness | incompatible/missing version rejects and rebuilds affected generation |
| timer/control | order replayable timers and controls | reject optional control; preserve safety timers | watchdog/health evidence; safety timer remains eligible | process safe-stop controls | missing safety progress restricts new risk and escalates |
| C2 request | enqueue immutable bounded job | fallback, reject, or supersede eligible derived work | deadline closes without waiting forever | cooperative cancel/bounded drain | panic/pool fault leaves owner state unchanged; fallback/reject |
| C2 result | hand accepted identity to C0 | explicit handoff fault; discard/fallback | deadline/closure proceeds independently | late result gets typed discard | unknown/stale/duplicate/closed result cannot commit |
| effect request | enqueue immutable Submit/Cancel/Query | explicit failure; safety query/cancel outrank new Submit | ambiguous transmission becomes UNKNOWN where applicable | stop new Submit; bounded safety effects remain | retain Reservation and reconcile; no blind retry |
| effect result | re-enter ACK/status/fill/error through ordering | account/effect health fails; evidence scope unresolved | pending/UNKNOWN continues while Core stays live | drain or persist unresolved identity | unique fill cannot disappear; query/reconcile authoritative truth |
| Recorder P0 | accept critical custody handoff | critical health restricts new risk before silent loss | shed lower lanes; safe-stop if integrity threatened | bounded drain/finalize or explicit incomplete | crash/disk fault preserves gap evidence; ARCH-019 remains open |
| Recorder P1 | retain pinned incident/transaction window | protect pinned scope after P3/P2 degradation | report incomplete protected context if custody cannot progress | close manifest with quality state | exact missing range/quality prevents false completeness |
| Recorder P2 | capture general market evidence | declared sample/coarsen/drop with gap | quality degrades explicitly; Core ordering unchanged | bounded close with missingness | no silent completeness or readiness inference |
| Recorder P3 | record derived diagnostics | shed/delay/recompute first | counters expose degradation | best-effort bounded drain | diagnostic loss cannot rewrite economic truth |
| checkpoint handoff | hand coherent cursor/snapshot | skip or supersede older unstarted checkpoint | journal remains truth while writer lags | use last complete checkpoint only | incomplete checkpoint ignored; restart reconciles |
| metrics/traces | aggregate/export bounded telemetry | sample/drop optional detail with counters | exporter isolated from Core | bounded flush | missing telemetry explicit; required safety evidence uses owned path |
| archive | upload closed verified chunk | keep local pending manifest | backoff without blocking Core/writer | persist pending state | never label unavailable/unverified data archived |
| admin/report | accept bounded optional job | reject busy or cancel eligible work | cannot starve safety processing | reject or finish bounded work | typed failure; no canonical economic mutation |

## Safety-work priority

The scheduling implementation must preserve the Risk Constitution ordering; it may not infer
economic priority from queue arrival or worker completion:

1. Protect existing exposure.
2. Cancel unsafe resting orders.
3. Reconcile `UNKNOWN` state.
4. Recover unwanted inventory.
5. Complete safe existing routes.
6. Rebalance.
7. Take new opportunities.

## Queue contract fields

An implementation specification must add: calibrated capacity source, producer/consumer cardinality, exact progress guarantee, ordering, overflow result, retry/spin/park behavior, memory-order proof if lock-free, cache-line layout if material, priority inversion analysis, lifecycle/drain and failure injection. Unbounded spawn, unbounded queue growth and `WAIT_FOREVER` are prohibited.
