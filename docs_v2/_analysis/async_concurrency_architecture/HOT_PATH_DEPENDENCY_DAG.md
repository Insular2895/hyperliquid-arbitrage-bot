# Hot-Path Dependency DAG

`DOCUMENTATION STATUS: AWAITING FINAL HUMAN REVIEW`

## Edge types

- `HARD_DATA_DEPENDENCY`: downstream meaning requires the exact upstream result/current state.
- `SAFE_PARALLEL_EVIDENCE`: pure work may run concurrently from the same immutable snapshot; completion is only evidence/proposal.
- `PRECOMPUTABLE`: work can be incrementally maintained or prepared before the opportunity without using future knowledge.

```mermaid
flowchart TD
  RX[C3 receive bytes] -->|HARD_DATA_DEPENDENCY| CAP[C1 capture immutable bytes and provisional provenance]
  CAP -->|SAFE_PARALLEL_EVIDENCE| N[C1 decode and normalize to typed outcome or rejection]
  CAP -->|HARD_DATA_DEPENDENCY| O[C0 assign recorder_seq once under open ARCH-016 pre-assignment policy]
  N -->|HARD_DATA_DEPENDENCY| JOIN[C0 join normalization outcome to final RAW identity]
  O -->|HARD_DATA_DEPENDENCY| JOIN
  JOIN -->|HARD_DATA_DEPENDENCY| B[C0 owner-specific reducer admission: Book Metadata Account Execution or FillLedger; rejection never mutates domain state]
  B -->|HARD_DATA_DEPENDENCY| ST[C0 applicable canonical transition; actual unique fills drive owned Inventory Reservation Execution and Accounting events]
  ST -->|HARD_DATA_DEPENDENCY| SAFE[C0 Recovery Reconciliation health and readiness transition where triggered]
  B -->|PRECOMPUTABLE| ROLL[C1 rolling features/health]
  B -->|HARD_DATA_DEPENDENCY| PR[C1 pair_to_routes]
  PR -->|HARD_DATA_DEPENDENCY| BBO[C1 freshness/BBO]
  BBO -->|HARD_DATA_DEPENDENCY| L2[C1 full-L2 NetConvert baseline]
  L2 -->|HARD_DATA_DEPENDENCY| OP[C1 Opportunity/economics]
  OP -->|HARD_DATA_DEPENDENCY| PRE[C0 current preliminary hard Risk and eligibility screen]
  PRE -->|HARD_DATA_DEPENDENCY| REQ[C1 required bounded features and conservative supported baseline]
  PRE -->|SAFE_PARALLEL_EVIDENCE| RW[C2 optional route q model sizing or portfolio proposals]
  ROLL -->|PRECOMPUTABLE| REQ
  ROLL -->|SAFE_PARALLEL_EVIDENCE| RW
  REQ -->|HARD_DATA_DEPENDENCY| TV[C1 terminal viability and exact bounded candidate curve]
  RW -->|HARD_DATA_DEPENDENCY| AC[C0 accept or discard by identity version deadline and declared policy]
  TV -->|HARD_DATA_DEPENDENCY| AC
  AC -->|HARD_DATA_DEPENDENCY| SZ[C0 deterministic final size/allocation selection]
  SZ -->|HARD_DATA_DEPENDENCY| RK[C0 full current Risk T1]
  RK -->|HARD_DATA_DEPENDENCY| RS[C0 atomic Reservation]
  RS -->|HARD_DATA_DEPENDENCY| PL[C0 immutable ExecutionPlan]
  PL -->|HARD_DATA_DEPENDENCY| PS[C0 Risk T2 and current pre-send revalidation]
  PS -->|HARD_DATA_DEPENDENCY| IN[C0 immutable OrderIntent]
  IN -->|HARD_DATA_DEPENDENCY| SG[C1 local signing]
  SG -->|HARD_DATA_DEPENDENCY| SE[C3 submit effect]
  SE -->|HARD_DATA_DEPENDENCY| EV[C3 observed ACK/update/fill/timeout]
  EV -->|HARD_DATA_DEPENDENCY| O
  CAP -->|PRECOMPUTABLE| REC[C1 bounded priority-aware Recorder handoff]
  JOIN -->|PRECOMPUTABLE| REC
  B -->|PRECOMPUTABLE| REC
  ST -->|PRECOMPUTABLE| REC
  SAFE -->|PRECOMPUTABLE| REC
  REC -->|SAFE_PARALLEL_EVIDENCE| DISK[C4 write/compress/checkpoint/archive]
```

`ARCH-016` remains open: this DAG requires immutable capture before normalization and a single final
`recorder_seq`, but does not invent the numeric pre-assignment arbitration/source-priority policy.
Normalization may complete concurrently; its valid/rejected outcome must join the same final RAW
identity before reducer admission. Recorder priority affects preservation, never canonical economic
ordering. External ACK/status/fill/timeout observations return through the same ordering cursor;
owner-specific Execution/FillLedger/Inventory/Reservation/Accounting and, when triggered,
Recovery/Reconciliation/readiness transitions occur before renewed decision eligibility.

## Leg dependency

```text
actual unique fill for Leg 1
  --HARD_DATA_DEPENDENCY--> current Inventory/Account/Reservation update
  --HARD_DATA_DEPENDENCY--> Risk revalidation
  --HARD_DATA_DEPENDENCY--> exact Leg 2 quantity/price/intent
```

Pure Leg 2 preparation—route lookup, rule lookup, template building, predicted scenarios—may run as `SAFE_PARALLEL_EVIDENCE`. It cannot select the executable quantity, authorize, sign or send Leg 2 before the actual prior fill is committed. The same rule applies recursively to TTT.

## Parallel regions

- Independent route or q calculations sharing an immutable version tuple may run concurrently.
- Optional Participant and F2/F3 Simulator computations may run concurrently with cheap baseline work.
- Cheap preliminary hard Risk/eligibility precedes any optional model dependency; full exact-q Risk
  still runs after sizing/allocation and before Reservation.
- Recorder serialization, compression, checksums, archive and metrics aggregation run after a bounded handoff.
- None of these regions bypasses ordered proposal acceptance, current Risk or Reservation.

## Forbidden edges

- worker completion → direct order send;
- ACK callback → direct Execution mutation;
- predicted fill → later-leg executable quantity;
- background writer failure → silent evidence loss;
- remote model/license/archive response → synchronous hot-path permission;
- wall-clock thread order → canonical decision priority.
