# Concurrency Replay Determinism Contract

`DOCUMENTATION STATUS: AWAITING FINAL HUMAN REVIEW`

Canonical property:

```text
DecisionTrace = F(
  OrderedEvents,
  ResolvedConfig,
  ModelArtifacts,
  FormulaVersion,
  Seed
)
```

It is not a function of worker thread count, task polling, OS scheduling, queue interleaving, hash-map iteration, completion order or host speed. A scheduling policy that intentionally changes which complete candidate set is eligible is explicit, versioned and compared as a policy; inside that policy, identical inputs still reproduce.

## Commit protocol

1. Replay emits the recorded ordered input schedule through the same Core reducers.
2. Worker jobs have deterministic identity from ordered cursor, family, generation and complete input fingerprint.
3. Results are collected by identity, never arrival position.
4. `BATCH_SELECT` closes by its recorded/versioned completion/deadline rule. `EARLY_COMMIT` uses its declared deterministic priority/admissibility evidence. First-worker-wins is invalid.
5. Current version revalidation, Risk, Reservation and commit use the same ordered logic.
6. Traces record worker timing/disposition separately from economic order.

## Scheduler-independence fixtures

| ID | Perturbation | Required result |
|---|---|---|
| CT-001 | results A then B versus B then A | same decision under same declared policy |
| CT-002 | one result uses stale BookVersion | stale discarded; no stale commit |
| CT-003 | worker never returns | bounded fallback/reject; Core continues |
| CT-004 | Recorder P2/P3 pressure | same canonical decision; missingness visible |
| CT-005 | exporter stalls | Core/DecisionTrace unaffected |
| CT-006 | ACK delayed | coordinator processes other events; order pending/UNKNOWN by timers |
| CT-007 | fill observed before ACK | fill applies once and drives state |
| CT-008 | fill races cancel | ordered evidence produces valid race outcome |
| CT-009 | reconciliation HTTP is slow | NON-READY/UNKNOWN state advances; event loop remains live |
| CT-010 | opportunity worker flood while fill arrives | fill/safety processing wins; no starvation |
| CT-011 | worker panic | scoped loss/fallback; no owner loss |
| CT-012 | archive unavailable | local evidence/health state; no decision block |
| CT-013 | market ingress gap | Book invalid/resync; no silent continuation |
| CT-014 | two-vCPU oversubscription treatment | same semantics; pressure/tails measured |
| CT-015 | varied worker count, queue and scheduler seed | same trace for transparent configuration |

## Required assertions

- exact ordered decisions/intents/state transitions/Risk decisions and trace hash for transparent scheduling changes;
- canonical sorting/tie-breaks for routes, q, allocations and results;
- no dependence on unordered collection iteration or floating completion time;
- canceled/late/duplicate results retain deterministic dispositions without economic effect;
- Replay mode does not need real external services; transports and clocks provide recorded/simulated events.

## Functional-temporal acceptance matrix

These are documentary test specifications. `Evidence` describes repository evidence available now;
none of `TEMP-001..029` is claimed as an executed runtime test.

| ID / family | Preconditions | Ordered event sequence | Concurrent activities | Race/failure | Required canonical transition | Forbidden transition | Effect / no effect | Replay expectation | Test type | Evidence | Sources / trace |
|---|---|---|---|---|---|---|---|---|---|---|---|
| `TEMP-001` ingress ordering | one capture context; valid source identities | capture → assign one `recorder_seq` → join outcome → admit/reject | decode/normalization may overlap | completion reorders | one immutable local sequence; ARCH-016 arbitration stays versioned/open | timestamp rewrite or normalizer completion becomes priority | only admitted event can reach reducer | same assigned order/trace | model+property+Replay | contracts present; runtime absent | `ARCH-016`; `FOP-A01/A04/A06`; `FUNC-001/025`; `ARCH-MAP-039` |
| `TEMP-002` simultaneous events | two provisional arrivals with valid provenance | capture both → declared pre-assignment arbitration → unique seqs | adapter callbacks | equal/near receive evidence | deterministic versioned arbitration or explicit unsupported/OPEN outcome | undocumented thread/wall-clock tie | no effect until admitted | recorded arbitration reproduces | model/property | policy details missing | `ARCH-016`; `CT-001`; `FOP-A06` |
| `TEMP-003` invalid input | RAW captured; schema invalid | capture/sequence → normalize reject → Recorder evidence | other valid ingress | parse/schema failure | rejection evidence only; domain state unchanged | reducer mutation from invalid input | no trading effect | same rejection and RAW lineage | property/Replay | doc contract only | `FOP-A04`; `FUNC-001/025`; `ARCH-MAP-039` |
| `TEMP-004` worker ordering | two valid jobs, same declared policy | dispatch A/B → results any order → policy selection → C0 accept | C2 compute | reversed completion | same policy decision independent of completion | first-worker-wins | effect only after current gates | same decision/trace | scheduler permutation | CT specified; runtime absent | `CT-001`; `FOP-A06`; `ARCH-MAP-040..042` |
| `TEMP-005` worker stale | job pins version N; current becomes N+1 | dispatch N → commit N+1 → result N → validate | newer canonical events | stale result | discard/revalidate only by exact declared contract | stale proposal/Risk ALLOW commits | fallback/recompute/reject | same stale disposition | property/Replay | contract present | `CT-002`; `FOP-A06`; `FUNC-031`; `ARCH-MAP-040` |
| `TEMP-006` worker canceled | active job then supersession/cancel | cancel recorded → generation closed → late result | canceled worker may still run | late completion | canceled/late disposition; owner unchanged | resurrect closed generation | declared fallback only | same closed-generation result | scheduler/fault | contract present | `FOP-A06`; `FUNC-025/031`; `ARCH-MAP-040` |
| `TEMP-007` worker duplicate | one accepted/terminal result identity | first disposition → duplicate arrival | result handoff | duplicate/conflicting hash | no second commit; conflicting hash faults | duplicate state/effect | none from duplicate | same single disposition | property/fuzz | contract present | `FOP-A06`; `FUNC-025/031` |
| `TEMP-008` worker panic | bounded job active | panic evidence → C0 fallback/reject | safety events continue | panic | scoped worker health/fallback; owners intact | owner/pool loss causes silent state mutation | no effect unless fallback passes gates | same scoped outcome | fault injection | CT specified | `CT-011`; `FOP-A06`; `ARCH-MAP-040` |
| `TEMP-009` missing worker result | declared bounded deadline | dispatch → no result → deadline closure → fallback/reject | Core handles other events | no return | bounded closure and typed disposition | indefinite wait or assumed success | baseline effect only if independently valid | same recorded closure policy | virtual-time/fault | CT specified | `CT-003`; `FOP-A06`; `ARCH-MAP-040..042` |
| `TEMP-010` Graph generation | coherent N current, N+1 build | build complete set → validate → atomic publish | N readers continue | partial/stale build | all Graph/Route/reverse indexes swap together or not at all | mixed generation visibility | no trade on mixed/incomplete state | same generation boundary | concurrency/model/Replay | doc contract; impl absent | `FOP-B05..B07`; `FUNC-005/029/031`; `ARCH-MAP-043` |
| `TEMP-011` shared capacity | overlapping candidates and one current capacity version | proposals → ordered allocation → Risk → atomic reserve | route/q workers | commit race | at most one compatible claim set; other reject/resize | double claim/partial reservation | only reserved plan may proceed | same winner by fixed comparator | race/property/Replay | contracts present | `FOP-E05/F02`; `FUNC-012/015/017`; `ARCH-MAP-044` |
| `TEMP-012` Risk expiration | valid RiskDecision then material change/TTL expiry | T1 → reservation/plan → change → T2 | signing preparation may overlap | stale ALLOW | T2 deny/replan/release/contain by rules | stale authorization sends | no send from expired decision | same invalidation point | virtual-clock/property | contract present | `FOP-F01`; `FUNC-003/013/030`; `ARCH-MAP-044` |
| `TEMP-013` submit timeout | current intent/reservation | submit request → ambiguous timeout → UNKNOWN → query/reconcile | other events continue | response lost | UNKNOWN; claims retained | blind retry or release from timeout | query/cancel safety effects only | recorded transport observation reproduces | transport fault+Replay | contract present | `CT-006/009`; `FOP-F04/F06`; `ARCH-MAP-046` |
| `TEMP-014` fill before ACK | unique FillEvent arrives first | submit → fill → dedupe/apply owners → late ACK | ACK delayed | reorder | fill applies exactly once and drives exposure/state | wait for ACK or apply again | continuation/recovery only after actual fill | same actual-fill transition | state-machine/property | CT specified | `CT-007`; `FOP-A02/E01/F03`; `ARCH-MAP-046` |
| `TEMP-015` fill during cancel | active order, cancel requested | cancel intent → fill → cancel response | transport/cancel overlap | race | fill applies once; claims/exposure updated; terminal evidence ordered | cancel erases fill/exposure | follow current continuation/Recovery policy | same ordered race outcome | model/property/Replay | CT specified | `CT-008`; `FOP-F03/F04`; `ARCH-MAP-046` |
| `TEMP-016` partial TT | TT plan, unique partial Leg 1 fill | fill ledger → Inventory/Reservation updates → resize → T3/T4 → new plan/intent | pure Leg 2 preparation may overlap | partial/late fill | actual quantity drives Leg 2 or Recovery | predicted/planned quantity drives Leg 2 | send only after new current gates | same actual-fill continuation | property/model/Replay | contracts present | `FOP-E01/F01..F05`; `FUNC-017/018`; `ARCH-MAP-045` |
| `TEMP-017` market queue full | bounded market ingress saturated | full outcome → Book invalid/health event → resync → readiness proof | optional work shed | overflow | affected Book NON-READY until valid resync | drop then claim ready | no affected new-risk effect | same explicit gap/invalidation | load/fault/Replay | specified, unexecuted | `CT-013`; `FOP-A01/B01`; `ARCH-MAP-048` |
| `TEMP-018` account queue full | bounded critical ingress saturated | pressure/failure → account unhealthy → stop affected new risk → reconcile | safety processing prioritized | overflow | unique evidence protected or scope unresolved/NON-READY | silent drop/continued risk | safety/query effects remain | same health/unresolved evidence | load/fault | specified, unexecuted | `FOP-A02/F06`; `FUNC-015/019/032`; `ARCH-MAP-048` |
| `TEMP-019` P0 pressure | Recorder P0 lane approaches loss | handoff outcome → critical health → stop new risk → bounded drain/reconcile | fills still apply in Core | backlog/full | state truth commits; Recorder health blocks new risk before silent loss | block fill reducer or silently lose P0 | cancel/Recovery/Reconcile allowed | same missingness/health evidence | pressure/crash | specified, unexecuted | `ARCH-019`; `FOP-A07`; `FUNC-021/028`; `ARCH-MAP-047/048` |
| `TEMP-020` Recorder disk full | writer cannot progress | disk error → backlog/health → shed eligible classes → critical response | Core remains live | disk full | explicit incomplete evidence; halt new risk if P0 threatened | false durable/complete state | no ordinary new risk under P0 threat | same health/gap observations | filesystem fault+restart | specified, unexecuted | `ARCH-019`; `FOP-A07`; `ARCH-MAP-047` |
| `TEMP-021` archive stalled | local complete chunks, remote unavailable | upload failure → pending/backoff → later verify | Core and local writer continue | outage | archive state pending; local manifest unchanged | decision blockage or archived claim | no hot-path effect | same pending/verified sequence | service fault | CT specified | `CT-012`; `FOP-A07`; `ARCH-MAP-047` |
| `TEMP-022` C2 flood | bounded optional queues saturated | fill/account event plus job flood → priority processing → optional fallback | many workers/results | starvation pressure | fill/safety commit within declared budget; C2 sheds/rejects | safety/account starvation | only independently current effect | same canonical trace; timing separately measured | load/scheduler | CT specified | `CT-010/014`; `FOP-A06`; `ARCH-MAP-048` |
| `TEMP-023` Replay scheduling | complete pinned Dataset/config/artifacts | replay with scheduler seed A then B → compare | varied polling/count/completion | transparent scheduling | identical canonical trace/hash | schedule-dependent economics | isolated simulated/no Live effect | exact same trace for transparent variants | Replay differential | CT contract only | `CT-001..015`; `FOP-A08`; `ARCH-MAP-049` |
| `TEMP-024` shutdown | active work/UNKNOWN possible | ordered DRAINING → stop new risk → safety/reconcile → bounded P0 drain → explicit STOP/incomplete | optional C2 canceled | drain timeout/crash | unresolved states recorded; fence released last | false clean shutdown or new submit | safety effects only | restart re-enters reconcile | lifecycle/fault | specified, unexecuted | `FOP-G05/A07/F06`; `FUNC-023/026/032`; `ARCH-MAP-050` |
| `TEMP-025` startup | local identities and external account available | boot → start owners → sync → orders→fills→balances → reconcile → READY | dependency-safe connects/preload | delayed/missing source | READY only after one ordered proof | callback/checkpoint/persisted READY | no new risk before readiness | same startup fixtures/state | lifecycle/virtual service | specified, unexecuted | `FOP-G05/F06`; `FUNC-019/023/026/032`; `ARCH-MAP-050` |
| `TEMP-026` mode isolation | Replay/Shadow exact mode | intent → mode transport → simulated/WouldSubmit observation | isolated Replay C0 | accidental Live binding | isolated state/transport only | production API call or Live-state mutation | no real order/capital effect | transport spy plus trace | spy/integration/Replay | documentary only | `FOP-A08/F04`; `FUNC-022/025/026`; `ARCH-MAP-049` |
| `TEMP-027` orphan worker result | no active bounded job identity or retained input lineage | arbitrary result arrives → identity lookup fails → typed disposition | current jobs continue | unknown/orphan completion | `discarded_unknown`; owner state unchanged; health evidence recorded | attach result to another generation or infer permission | no economic effect | same unknown-result disposition | property/fuzz/Replay | contract present; runtime absent | `FOP-A06`; `FUNC-025/031`; `ARCH-MAP-040` |
| `TEMP-028` result handoff failure | worker completed; bounded C2 result queue cannot accept | enqueue failure → explicit handoff fault → C0 deadline/fallback path | Core and safety events continue | result unavailable to C0 | bounded retry only if declared, otherwise discard/fallback | presume a result or wait indefinitely | no effect without accepted current result | same failure/fallback evidence | queue fault/load/Replay | contract present; runtime absent | `FOP-A06`; `FUNC-025/031`; `ARCH-MAP-040/048` |
| `TEMP-029` result after policy closure | declared `BATCH_SELECT` or deterministic `EARLY_COMMIT` cycle already closed | closure committed → late matching result arrives → counterfactual disposition | later cycle may proceed | late completion | record missed/counterfactual evidence only | reopen or alter committed decision | no effect on closed cycle | same closure and late-result disposition | scheduler permutation/Replay | contract present; runtime absent | `ARCH-011`; `FOP-A06`; `FUNC-025/031`; `ARCH-MAP-040..042` |
