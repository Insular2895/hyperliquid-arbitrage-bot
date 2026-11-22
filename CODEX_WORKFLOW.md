# Codex Workflow — Contract-to-Evidence Development

`DOCUMENTATION STATUS: PREPARED FOR HUMAN REVIEW — IMPLEMENTATION NOT AUTHORIZED`

## 1. Purpose and authority

This workflow governs future Codex changes. It does not redefine domain semantics or authorize a
phase. [Canonical Source Index](docs_v2/CANONICAL_SOURCE_INDEX.md) routes to the authority;
[Authorization Checklist](docs_v2/_review/19_IMPLEMENTATION_AUTHORIZATION_CHECKLIST.md) governs
permission. The current default is `NOT_AUTHORIZED`.

## 2. Required seven-step workflow

### Step 1 — Understand the contract

Identify the owner and load the master, necessary deep spec, interfaces, state/event ownership,
`FOP-*`, `QF-*`, `SI-*`, `ARCH-*`, scenario IDs, OPEN/CALIBRATED/LEARNED items and external facts.
Record inputs, typed outputs, permitted failures, read/write state, dependency versions and the
decisions the component does not own. Logical FOP names are not presumed Rust symbols.

### Step 2 — Check architecture and authorization

Verify the C0–C5 class, single owner, command/event/effect boundaries, immutable snapshots,
currentness and ordered commit point. Identify external effects, economic commitments and safe
fallbacks. Then verify a human AuthorizationRecord bound to the exact commit/tree and exact phase
scope. Documentation approval, phase exit, next-phase authorization and capital permission are
separate records.

Stop rather than infer missing semantics or permission.

### Step 3 — Prepare tests before code

Select existing IDs from the single [scenario catalogue](docs_v2/CANONICAL_SOURCE_INDEX.md#6-scenario-catalogue).
Map each changed contract/function to its precondition, oracle, permitted mutation, forbidden
mutation and failure action. Keep historical IDs even when one executable test legitimately covers
equivalent fixtures. Do not merge economically distinct failure branches.

Any gap becomes a proposed test derived from the owning contract; it does not receive a new ARCH
or canonical scenario ID without the repository's review process.

### Step 4 — Develop only the authorized scope

When explicitly authorized, change only required files and interfaces. Preserve versions,
deterministic order, fail-closed behavior and portable Rust CPU baseline. Do not broaden a
capability, introduce an unapproved dependency, activate Research, invent parameters, or make a
worker a canonical writer. Treat semantics-preserving implementation choices separately from
semantic decisions.

### Step 5 — Verify

Run applicable unit, golden, property, integration/contract, deterministic Replay, fault,
load/performance, Shadow, Micro-live or chaos/recovery checks only where the phase and environment
permit. Capture exact command, fixture/dataset, seed, configuration/artifact/formula/schema
versions, commit/tree, result and retained evidence location.

Priority invariants include: no lookahead; canonical `recorder_seq`; immutable snapshots; stale
result rejection; exact Full-L2/QF-016; exact-once fees; hard Risk gates; atomic Reservations;
ActualFill not PredictedFill; partial fills; `UNKNOWN`; cancel/fill races; no blind retry; Recovery
from actual exposure; Reconciliation before READY; Recorder P0 durability/gaps; checkpoint
compatibility; QF-106 accounting reconciliation; q/state/support capability bounds; deterministic
Replay/DecisionTrace; and isolation of unvalidated capabilities.

### Step 6 — Review conformance

Compare `contract -> interface -> behavior -> test -> evidence`. A working implementation that
contradicts its contract is nonconforming. A test that asserts a duplicate or weaker rule is not
proof. An unexecuted scenario is `SPECIFIED`, never `PASS`. Replay cannot pass a Micro-live claim.

### Step 7 — Deliver and stop

Report files read/changed, authorities, ARCH/scenarios, tests and actual results, `NOT_RUN` items,
new/discovered deviations, residual risk, conformance, decisions and the next gate. Stop at that
gate; do not commit, push, deploy, start the next phase or use capital unless separately requested
and authorized.

## 3. Test status and evidence rules

| Status | Meaning |
|---|---|
| `SPECIFIED` | contract/scenario exists; executable implementation or run is not evidenced |
| `IMPLEMENTED_NOT_RUN` | test code exists but this snapshot has no retained execution result |
| `PASS` | the exact test was executed successfully with attributable evidence |
| `FAIL` | the exact execution contradicted its oracle or required checks |
| `BLOCKED` | prerequisite, environment, decision, data or authority prevents execution |
| `NOT_APPLICABLE` | documented reason proves the family does not apply to this scope |

Evidence must bind the exact code/config/data/artifact/formula/schema versions. Coverage of all IDs
does not imply behavioral completeness. A phase exit, maturity M0–M5 and permission to enter the
next phase remain three separate dispositions.

## 4. Change governance

Use the existing DecisionRecord/governance sources; do not create a parallel ADR authority.

| Change type | Required treatment |
|---|---|
| Bug correction | Contract unchanged; correct implementation and prove conformance/non-regression. |
| Documentary clarification | Preserve semantics; validate references and show absence of contract drift. |
| Semantic change | Stop; version a reviewed decision, analyze consumers/scenarios/Risk/Execution and obtain approval before implementation. |
| Optimization | Preserve semantics; prove numerical/economic parity and end-to-end latency/resource/safety benefit. |
| Calibration | Retain method, data, support, scope, versions, uncertainty, promotion and fallback. |
| Future feature | Preserve as Future/Research; do not activate or add to the critical path. |

A decision record retains: ID, problem, sources, alternatives, effects on contracts/consumers/
Risk/Execution/scenarios, decision and approver, status, snapshot/version and supersession. Never
rewrite an earlier decision to simulate historical approval.

## 5. Performance and concurrency baseline

The baseline is a modular Rust monolith: C0 ordered coordinator/owners, C1 bounded immediate pure
calculation, C2 optional parallel proposals, C3 asynchronous external I/O/effects, C4 Recorder and
background work, C5 isolated research. Workers capture immutable dependency fingerprints and may
only return proposals. The owner rejects stale/late/duplicate results and commits in canonical
order.

V1 must work on the portable Rust CPU path. GPU/Metal/CUDA, remote ML, distributed workers,
DragonflyDB, microservices, lock-free queues and C++ are optional future candidates, never baseline
requirements. Adopt an acceleration only after parity, tail latency, resource and end-to-end
economic/safety evidence. A GPU is not a remedy for leaks or retained snapshots.

## 6. Deep-map integration

Maps remain derived navigation views. New maps must cite the source contract, stable module/FOP
identifier, scenarios/tests and parent navigation location in the maintained
[visual atlas](docs_v2/deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md) and
[map registry](docs_v2/deep-specs/architecture/17_ARCHITECTURE_MAP_METADATA_REGISTRY.md). They never
become a second owner, and a missing optional map does not block a contract-backed change.

## 7. Stop conditions

Stop for missing/stale authorization, unresolved authority conflict, uncertain state owner,
unapproved schema/formula/state-machine/Risk change, critical failure, unexplained economics,
missing current external fact, evidence loss, or scope expansion. State the smallest blocked scope,
safe fallback, responsible owner and evidence/decision needed to continue.
