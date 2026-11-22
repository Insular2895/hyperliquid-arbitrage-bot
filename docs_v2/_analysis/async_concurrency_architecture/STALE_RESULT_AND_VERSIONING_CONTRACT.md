# Stale Result and Versioning Contract

`DOCUMENTATION STATUS: AWAITING FINAL HUMAN REVIEW`

## Worker identity

A `C2` request/result family must represent, directly or by typed references:

```text
WorkerJobIdentity {
  job_id, family, generation, created_at_monotonic,
  deadline_monotonic, input_fingerprint,
  ordered_event_cursor, book_versions[], account_version?,
  inventory_version?, reservation_version?, risk_version?,
  graph_index_generation?, metadata_version?, fee_version?,
  feature_schema_version?, feature_snapshot_version?,
  model_artifact_id?, simulator_version?, formula_version,
  config_hash, capability_scope
}

WorkerResultIdentity {
  job_id, family, generation, input_fingerprint,
  started_at_monotonic, completed_at_monotonic,
  output_hash, validity_envelope, support, ood_status,
  disposition_reason?
}
```

Fields are conceptual schema requirements, not authorization to mutate frozen structs without compatibility review.

## Acceptance algorithm

1. Match job, family, generation and complete input fingerprint.
2. Reject duplicate, unknown or canceled job identity.
3. Check deadline and capability/model/config validity.
4. Compare every material version with current C0 state.
5. If the declared operation supports exact bounded revalidation, revalidate; otherwise discard stale output.
6. Apply deterministic policy ordering independent of completion time.
7. Run current final Risk and atomic Reservation before any risk-increasing intent.
8. Record `committed`, `discarded_stale`, `discarded_late`, `discarded_duplicate`, `fallback_used` or another typed disposition.

No stale worker `ALLOW`, forecast, size, route or Recovery proposal can authorize commit. Stale explanations may remain evidence but carry no permission.

## Supersession and cancellation

- A newer generation may supersede older derived work only by explicit identity/policy.
- Cancellation is cooperative performance control. Correctness never assumes that canceled CPU work stopped.
- A late result is safely discardable and cannot resurrect a closed generation.
- Completion order is recorded for scheduler analysis but is not economic priority.

## Worker lifecycle and stale-result matrix

The lifecycle is `CREATED → QUEUED → STARTED → {COMPLETED | PANICKED | CANCELED}` followed by one
ordered C0 disposition. A worker terminal state is not a canonical commit. Missing/no-return work is
closed by the declared bounded deadline rather than by inventing a worker completion.

| Case | Dispatch evidence | Completion evidence | C0 acceptance rule | Required disposition / fallback | Trace |
|---|---|---|---|---|---|
| current completion | exact identity, generation, versions, deadline | matching supported result before closure | revalidate every material version and policy eligibility | `committed` or ordinary typed rejection | `FOP-A06`, `FUNC-025/031`, `TEMP-004` |
| stale state version | original immutable versions | result matches job but current state differs | never commit unless the operation has an explicit exact bounded revalidation contract | `discarded_stale`; recompute/fallback/reject | `CT-002`, `TEMP-005` |
| superseded generation | generation N | N completes after N+1 supersedes it | closed generation cannot resurrect | `discarded_superseded`; release bounded metadata | `TEMP-006` |
| cooperative cancel acknowledged | cancel reason and generation | worker reports canceled | no economic inference from cancellation | `canceled`; use declared fallback | `TEMP-006` |
| cancel ignored / late completion | cancel was requested | result still arrives | normal identity/version/deadline checks still apply; cancellation is not safety | `discarded_late` or valid policy disposition | `CT-015`, `TEMP-006` |
| deadline expires | deadline/closure event | result absent or later | close by declared policy independent of future completion | inline/simple fallback, capability reduction or typed reject | `CT-003`, `TEMP-009` |
| duplicate result | job/result identity already terminal | same or conflicting output hash | never apply twice; conflicting duplicate is a fault | `discarded_duplicate`, alert on hash mismatch | `TEMP-007` |
| unknown/orphan result | no active bounded job identity | arbitrary completion | cannot establish input lineage or permission | `discarded_unknown`; health evidence | `TEMP-027` |
| worker panic | job identity plus panic/join evidence | no valid result | owner state unchanged | scoped fallback/restart/reject; record panic | `CT-011`, `TEMP-008` |
| missing result-queue handoff | job completed but bounded return fails | explicit enqueue failure | result is unavailable to C0 and cannot be presumed | bounded retry if contract permits, else discard/fallback | `TEMP-028` |
| policy cycle already closed | valid result after `BATCH_SELECT`/`EARLY_COMMIT` closure | matching result | cannot alter committed economic decision | record counterfactual/missed evidence only | `TEMP-029` |

The table preserves `BATCH_SELECT` versus deterministic `EARLY_COMMIT` as an open policy choice.
Neither worker start nor completion time supplies deterministic economic priority.

## Memory retention

Active-job metadata and result caches are bounded. Terminal entries are removed by a deterministic lifecycle after required disposition evidence is handed to Recorder. No orphan result may retain an immutable Book/model snapshot indefinitely. Cache eviction changes performance only; required decision/outcome evidence follows Recorder retention.

## Metrics

Per bounded family/profile: jobs requested/started/completed/canceled, queue wait, compute time, handoff time, current/stale/late/duplicate/revalidated/committed/discarded, deadline miss, fallback, backlog and retained bytes. Raw job/route IDs live in traces, not metric labels.
