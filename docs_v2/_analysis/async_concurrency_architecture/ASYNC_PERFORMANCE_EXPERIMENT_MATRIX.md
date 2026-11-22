# Async Performance Experiment Matrix

`DOCUMENTATION STATUS: BENCHMARK SPECIFICATION — NO RESULTS YET`

All candidates preserve Formula/Risk/Execution semantics. Measurements bind commit/build, Dataset/order, config/formulas/models/routes, host/profile, worker/queue policy and instrumentation. Numerical configuration is calibrated by experiment.

| ID | Candidate | Hypothesis | Correctness oracle | Primary measurements | Tail/pressure treatments | Capture/economic evidence | Status |
|---|---|---|---|---|---|---|---|
| A | mostly inline ordered Core | lowest coordination overhead on small fanout/2-vCPU | canonical DecisionTrace | EventToDecision/Send P50/P95/P99/P99.9, compute, CPU, allocations | burst, large L2, account/fill interruption, Recorder pressure | funnel/capture/RAEV/PnL where material | `BASELINE REQUIRED` |
| B | cheap inline filters + bounded route worker pool | reduces high-fanout tail | A exact results under same policy | queue wait, compute, handoff, scheduler, stale/deadline, context switches | fanout distribution, worker flood, 2-vCPU oversubscription | routes evaluated/missed, state age, capture/economics | `CANDIDATE` |
| C | parallel q-grid | independent q work shortens sizing tail | same q results and deterministic chosen q | per-q compute, fan-in, queue wait, allocations | sparse/dense grids, deadline, stale state | chosen-size/capacity/economic parity | `CANDIDATE` |
| D | precomputed/snapshot model forecast | removes optional inference from decision critical path | artifact/input/support parity | cache age/hit, inference/refresh, stale/OOD/fallback | model unavailable, drift, burst | calibration and incremental economic value | `CANDIDATE` |
| E | CPU worker-count variants | find minimum robust tail without starving I/O | same results/DecisionTrace | CPU, scheduler delay, switches, queues, I/O delay | 1/2-vCPU-like quotas, Recorder/exporter, panic | capture/economics plus safety-event latency | `CALIBRATED` |
| F | `BATCH_SELECT` | fuller candidate set improves allocation enough to offset delay | policy-versioned deterministic result | wait/fan-in/deadline/state age/EventToSend | one slow/no-return worker, burst, stale inputs | selection opportunity cost, fill/capture/economics | `CALIBRATED / REPLAY + SHADOW` |
| G | deterministic `EARLY_COMMIT` | bounded earlier commit preserves edge | declared priority/admissibility; never completion order | time-to-eligible/commit/send, later-better candidates | permuted completion, starvation/fairness, capacity conflict | missed-better-route versus capture/economics | `CALIBRATED / REPLAY + SHADOW` |

Every row also reports queue saturation, deadline misses, stale results, Recorder interference and state age at send. Semantic parity is evaluated before performance; policy F/G intentionally have versioned scheduling semantics and therefore compare both behavior and economics rather than claiming identical DecisionTrace.

## Measurement protocol

No latency, throughput, CPU, queue capacity, worker count, deadline or economic result is claimed by
this document. Every reported number must bind: commit/build profile, host and effective CPU/memory
limits, run mode, Dataset/manifest, event ordering, Graph/routes, formula/model/config versions,
queue/pool policy, instrumentation version, cold/warm/steady population and repetition count.

| Layer | Required measurements | Required separation |
|---|---|---|
| end to end | existing `EventToDecision` and `EventToSend` P50/P95/P99/P99.9; state age at each boundary | component spans below are decomposition labels, not additional end-to-end latency vocabulary |
| scheduler/CPU | utilization by responsibility, run-queue delay, context switches, migrations/steal where meaningful | Core safety/account/fill, optional C2, C3 I/O, Recorder C4, exporter |
| queues | depth/age/high-water/full time, enqueue/dequeue tails, overflow disposition | each of the 16 maintained queue boundaries and priority class |
| correctness | trace/hash, stale/late/duplicate/fallback counts, safety-event delay | transparent scheduling variants versus policy-changing variants |
| memory | allocation/copy count+bytes, retained snapshots/job metadata, capacity growth | per event/route/q/job and steady versus burst |
| Recorder | handoff cost, backlog, writer/flush/checksum/chunk tails, missingness | P0/P1 versus shed-eligible P2/P3; Core interference |
| economics | evaluated/missed/selected routes, conflicts, capture, RAEV/PnL where valid | paired workload and declared policy; never use latency alone as winner |

## Canonical latency-stage decomposition

`EventToDecision` and `EventToSend` remain the authoritative end-to-end endpoints. The following are
instrumented component spans/queue waits used to explain those endpoints; they do not define a second
latency vocabulary or new target values.

| Ordered measurement stage | Required observation |
|---|---|
| receive/capture overhead | adapter receipt through immutable capture/provenance |
| ingress queue waiting | accepted ingress handoff through C0 admission start |
| decode/normalization | captured bytes through typed event or typed rejection |
| ordered reducer commit | sequence/outcome join through owner commit and version publication |
| affected-route lookup | committed pair/version through canonical `pair_to_routes` result |
| BBO/FastL1/full-L2 | report each gate/path separately, including which path was selected and why |
| worker dispatch | accepted immutable job creation through bounded request enqueue |
| worker queue delay | enqueue through worker start |
| worker compute time | worker start through typed result completion |
| worker result handoff | completion through bounded result enqueue and C0 visibility |
| candidate selection | admissible result-set closure through deterministic selected/rejected disposition |
| Risk evaluation | preliminary and full T1/T2 spans reported separately without changing Risk semantics |
| Reservation | current capacity check through atomic reserve/reject disposition |
| plan and signing | immutable plan/intent construction and local signing, separated where instrumentable |
| transport request latency | effect enqueue/request through transport outcome or ambiguity timer |
| exchange observation latency | transmitted/request identity through observed ACK/status/fill/error; not canonical order |
| Recorder enqueue interference | Core-side priority handoff cost/backpressure only; background disk time reported separately |

## Small-host treatment grid

Use the same reproducible workload under native candidate hardware and controlled resource profiles
that include a two-vCPU-class envelope. Compare the mostly-inline baseline against bounded challenger
pool/queue variants; do not assume that more workers are better. Required treatments include source
burst, large L2/fanout, account fill during worker flood, slow Recorder/exporter, worker panic/no-return,
reconnect, shutdown and `UNKNOWN` reconciliation. Exact quotas, workers, capacities and deadlines are
calibration outputs and remain open.

The two-vCPU-class review must explicitly measure oversubscription, scheduler contention, cache
misses, unnecessary thread handoffs, excessive queueing, unbounded-worker prevention, false sharing,
model-inference contention and excessive allocation/copy pressure. Lock-free queues are not mandated;
work elimination and bounded inline baselines remain the first comparison.

Promotion requires semantic gates first: no owner violation, no stale authorization, no fill/safety
starvation, no silent evidence loss and the declared Replay property. Only then may end-to-end tail,
state-age, capture and robust-economic evidence support a human policy choice.
