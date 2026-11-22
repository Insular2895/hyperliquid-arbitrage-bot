# Recorder Background-I/O Contract

`DOCUMENTATION STATUS: AWAITING FINAL HUMAN REVIEW`

## Boundary

The hot path performs only a minimal bounded handoff of an already-identified typed record/reference and explicit enqueue outcome. Filesystem open/write/flush/fsync, large serialization, compression, checksum traversal, rotation, checkpoint encoding, archive upload, retention cleanup and report formatting are excluded from the economic coordinator.

## Priority

| Priority | Examples | Saturation rule |
|---|---|---|
| P0 | intents, order/fill/account, Risk, Reservations, Execution, Recovery, Reconciliation, journal | never silently drop; declare critical Recorder health and stop new risk before evidence integrity is lost |
| P1 | protected RAW/normalized market and infrastructure windows around executions or incidents | preserve while pinned; any missing range invalidates or lowers the fidelity of the affected incident/execution evidence |
| P2 | general market RAW/normalized events outside protected windows | versioned sample/coarsen/drop only under explicit pressure policy, with scoped gaps and quality invalidation |
| P3 | derived features, opportunities, performance detail, verbose diagnostics and formatted logs | shed, delay or recompute first; every loss is counted and lineage remains explicit |

This table uses the canonical retention/backpressure taxonomy from the Recorder master and PASS 06:
P1 is protected incident/execution context, P2 is general market capture, and P3 is derived or
diagnostic evidence. Priority controls preservation under pressure; it never changes canonical
economic event order or IncidentSeverity.

## Checkpoints

C0 captures a coherent state cursor/version boundary and immutable snapshot handle in bounded time. Serialization, checksum and write happen in C4. Only a complete compatible checkpoint is eligible at restart. Journal plus exchange reconciliation remain truth; a checkpoint is acceleration. An older not-started checkpoint job may be superseded without losing canonical evidence.

## Failure and lifecycle

- Queue pressure produces visible backlog/full/drop/degradation events; no false completeness.
- Writer/compression/archive failure is scoped. Archive unavailability cannot block decisions; P0 durability threat can disable new risk while cancellation/Recovery/Reconciliation remain available.
- Chunk close orders encode → write → verify/checksum → atomic manifest completion. Partial output is never a complete chunk.
- Safe shutdown stops new risk, drains critical records within a bound, finalizes what can be proved and records unresolved/incomplete state. A timeout never claims clean durability.
- Retention cleanup requires manifest/policy checks and cannot delete evidence still required for recovery, validation, incident or configured retention.

## Durability boundary and crash points

`enqueue accepted`, `writer received`, `bytes written`, `flush completed`, `fsync completed` (when
configured), `checksum verified`, `manifest completed` and `archive verified` are distinct evidence
states. None is silently relabeled as another. The exact point that satisfies the runtime durability
acknowledgment remains the preserved open decision `ARCH-019`; this document does not select it.

| Crash/failure point | What may be claimed | What must happen next | Acceptance evidence |
|---|---|---|---|
| before bounded handoff accepts | no Recorder possession | emit explicit handoff failure; P0 threat disables new risk while fill/state truth still commits | queue-full/failure event and no false durable flag |
| after handoff, before write | accepted in volatile/background custody only | restart detects incomplete custody/journal boundary; reconcile and mark gap if unrecoverable | crash fixture at dequeue boundary |
| during write/serialization | partial artifact only | ignore/quarantine partial; never publish complete manifest | truncated-write fixture |
| after write, before configured durability boundary | written but not acknowledged durable | follow `ARCH-019` outcome; no invented durability | crash/restart matrix for each candidate boundary |
| after checksum, before manifest completion | verified bytes but incomplete dataset membership | atomically finish or leave incomplete; readers reject incomplete membership | manifest atomicity fixture |
| after local completion, before archive verification | locally complete; archive pending | retry/backoff and retain local evidence | archive outage/restart fixture |
| shutdown drain deadline exceeded | only individually proven stages | mark unresolved/incomplete and retain health blocker | bounded shutdown fixture; no clean-close claim |

Recorder priority controls which evidence is preserved under pressure. It never changes
`recorder_seq`, C0 order, Fill application or economic priority.

## Measurements

Enqueue cost, queue wait/backlog/full time, bytes/records by priority, writer throughput/tails, flush/fsync where used, compression CPU, chunk close time, checkpoint capture versus background write, drop/missingness, disk pressure and EventToDecision/Send interference.
