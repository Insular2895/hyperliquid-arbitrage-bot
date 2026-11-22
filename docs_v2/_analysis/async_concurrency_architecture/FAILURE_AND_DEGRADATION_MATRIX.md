# Failure and Degradation Matrix

`DOCUMENTATION STATUS: AWAITING FINAL HUMAN REVIEW`

“Existing exposure” allows only current-policy cancel, Recovery, reconciliation and safe shutdown; it never authorizes new risk.

| Failure | Detection/evidence | New risk | Safe response | Canonical-state effect |
|---|---|---|---|---|
| worker panic | join/panic result, job identity, health counter | unaffected scope only if fallback valid; otherwise off | discard generation, fallback/restart bounded worker, alert | none directly |
| worker-request queue full | enqueue outcome/backlog | optional candidate rejected/fallback | inline/simple path, supersede eligible derived job | none |
| worker-result queue full | explicit handoff failure | no commit from lost proposal | retry bounded handoff or discard/fallback | none |
| worker timeout | deadline disposition | no stale authorization | fallback/shrink/reject | none |
| stale/late worker | version/deadline comparison | off for that proposal | discard/revalidate only if exact contract permits | none |
| I/O disconnect | connection event/timer | affected scope off | reconnect/resync/query/reconcile | ordered health/gap event |
| market feed gap | sequence/Book invariant | affected markets off | invalidate Book, resync, cancel/recover if safe | C0 invalidates state |
| account feed gap | connection/sequence/missing evidence | account new risk off | query orders→fills→balances, retain resources | C0 reconciliation/health |
| effect timeout | effect identity/timer | no blind retry | `UNKNOWN`, query/reconcile | ordered ESM transition |
| ACK delayed | send/ACK timers | no extra send | remain pending/UNKNOWN by policy; continue event loop | ordered evidence only |
| fill during cancel | FillId plus cancel events | no assumption of canceled | apply fill once, update exposure, revalidate/Recovery | ordered reducers |
| reconciliation query slow/fails | effect deadline/error | account new risk off | remain NON-READY/UNKNOWN, retry bounded/escalate | no false consistency |
| Recorder P0 backlog/loss threat | priority queue/disk health | off before silent critical loss | preserve P0, shed lower priority, safe stop | ordered Recorder/health event |
| Recorder P2/P3 backlog | queue counters | unchanged | sample/coarsen/drop declared detail | economic truth unchanged |
| archive unavailable | upload/backoff/verification | unchanged | keep local/pending, alert/capacity action | none economic |
| disk full/slow | filesystem/queue/disk state | off if P0 integrity threatened | shed optional, rotate only safely, safe stop | health event |
| metrics/export failure | queue/export result | unchanged unless it hides required safety evidence | shed optional telemetry, local alert | none economic |
| model unavailable/OOD | load/inference/support state | fallback scope only | simple validated model, shrink or reject | capability/health event by owner |
| optional Atlas stale | freshness/version | dependent scope shrinks/off | last valid within rule or UNKNOWN | owner publishes status |
| two-vCPU oversubscription | scheduler/I/O-delay/tail metrics | shrink/off if safety SLO breached | reduce optional work/workers, prioritize safety | policy event only |
| shutdown during execution | lifecycle + active ESM | new risk off | keep fills/cancel/Recovery/reconcile, bounded P0 drain | ordered shutdown states |
| restart during `UNKNOWN` | journal/checkpoint/exchange evidence | off | fence, orders→fills→balances, reconcile | ordered recovery only |
| remote license/release service unavailable | background effect result | commercial new risk per cached policy | safety actions remain; no auto update | typed control event |

## Prompt 3 temporal liveness-hazard audit

These rows specify required properties and tests. They do not claim that an uninspected mutex,
channel, lock-free queue or runtime implementation already contains the named bug.

| Hazard | What can stop progress | Detecting owner/evidence | Scope | New-risk restriction | Existing exposure / cancel-recovery | Restoring event | Required proof |
|---|---|---|---|---|---|---|---|
| deadlock candidate | cyclic wait among C0 handoff, worker, effect or Recorder boundary | lifecycle/health owner; no-progress watchdog plus dependency trace | local unless C0/safety path is blocked | affected scope off; systemic C0 stall means all new risk off | safety effects must use a progress path independent of optional work; otherwise safe-stop/escalate | broken dependency cycle, owner restart or reconciled restart | bounded model/fault test proves no required synchronous cycle and records owner progress |
| unbounded waiting | missing worker, I/O, queue or drain completion without closure | owning coordinator/timer; age/deadline metrics | local or systemic by boundary | affected permission cannot remain pending forever | cancel/query/reconcile remains bounded and eligible | explicit timeout/closure/fallback/reconciliation event | virtual-time tests for every external/worker wait; no `WAIT_FOREVER` |
| priority inversion | optional work holds CPU/queue/resource needed by fill or safety work | scheduler/queue health; safety-event wait distribution | potentially systemic | stop new opportunities when safety budget is breached | fills, cancel, UNKNOWN reconciliation and Recovery retain priority | optional shedding/resource release and recovered safety latency | two-vCPU load test with safety events amid C2/P3/admin flood |
| starvation | recurring source/opportunity load prevents another eligible class from running | queue owner; oldest-age/per-class progress counters | local class or systemic | new opportunities shed before safety/account work | critical evidence and exposure work must continue | bounded fairness/progress event for starved class | sustained-load test proves per-class progress under declared priority |
| race condition | competing canonical mutations or effect/result observation order | single C0 owner, invariant checks and ordered evidence | owner-local; economic impact may propagate | reject/contain affected scope | actual fills still apply once; Recovery/Reconciliation use current truth | ordered winning transition plus invariant restoration | model/property tests for Reservation, fill/cancel, Graph publication and shutdown races |
| lost wakeup risk | implementation notification is missed while work remains queued | queue/lifecycle owner; non-empty-with-no-progress evidence | boundary-local, systemic if C0/safety | affected new risk off after progress breach | polling/watchdog/fallback must keep safety recovery available | verified retry/wakeup or owner restart | deterministic scheduler/model test; no claim of a present bug without code evidence |
| duplicate effect | retry or duplicated request could transmit the same economic intent twice | Execution/Transport; stable intent/request/CLOID evidence | affected order/capital | no new reuse of affected capital | query/cancel/reconcile by stable identity; no blind resend | authoritative order/fill resolution | transport fault/idempotency tests, including timeout after possible transmission |
| stale-result resurrection | canceled/superseded/closed worker result arrives late | C0 job registry; generation/version/closure evidence | proposal-local | result carries no permission | existing exposure unaffected; fallback/recovery stays current | typed stale/late/closed disposition | scheduler permutation tests `TEMP-005/006/029` |
| queued but not durable | Recorder accepted custody but physical durability not proved before crash | Recorder health/restart; queue/write/checksum/manifest evidence | evidence scope; P0 threat becomes systemic | new risk off before silent P0 loss | Core state still applies fills; restart queries/reconciles | durable proof or explicit incomplete gap plus reconciliation | crash-stage/torn-write/disk-full tests; `ARCH-019` remains open |
| reconnect state drift | local Book/account/order state diverges while disconnected | Book/Account/Reconciliation owners; gap and external query evidence | affected market/account | affected new risk off until readiness proof | cancel/query/Recovery remain allowed under current evidence | resync plus orders→fills→balances consistency and READY transition | disconnect/reorder/restart fixtures `TEMP-017/018/025` |
| worker panic | job terminates without valid result or pool capacity degrades | worker supervisor/C0; panic identity and pool health | job/pool-local unless safety progress is affected | fallback/reject affected proposal; shed new work if pool health threatens safety | owner state remains intact; safety path continues | bounded restart/fallback or capability-off event | panic/no-return/load tests `CT-011`, `TEMP-008/009` |
| shutdown race | fills/effect results/workers arrive while intake closes and state drains | lifecycle owner; active ESM, queue and Recorder drain evidence | process-wide | all new risk off at `DRAINING` | fill/cancel/UNKNOWN/Recovery/Reconciliation and critical evidence drain remain enabled | explicit resolved/incomplete stop record; restart reconciles before READY | virtual-time/fault tests for late fill, worker, P0 and drain timeout `TEMP-024` |

Background failure remains scoped by criticality and dependency. A healthy background restart does not automatically restore capability; current state consistency and explicit readiness evidence are required.
