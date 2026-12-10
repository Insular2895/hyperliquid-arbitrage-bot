# ExecutionCoordinator

## Purpose

Orchestrer une route de plan validé jusqu'à terminalité sûre.
## Responsibilities

Route state, reserve, submit sequencing, actual-fill replanning, recovery handoff.
## Non-responsibilities

Ne possède pas la vérité exchange et ne fait aucun blind retry.
## Inputs

ExecutionPlan, RiskDecision, reservations, order/fill/account/book events.
## Outputs

RouteExecution events/state, submits, recovery/reconcile requests.
## Dependencies

Risk/Reservation, OrderStateMachine, Transport, Recovery/Reconciliation.
## State

RouteExecutionState and linked IDs/actual exposure.
## Algorithms / formulas

After event compare completion/EV_continue/QF-079 recovery. Orchestrate reservation → NonceManager durable fence evidence → pure Signer → async durable arm via existing OrderStateMachine/execution journal → ACK event → fresh risk/price/TTL/reservation validation → single-use send authorization → ExecutionTransport. Wait for ACK by state/event, not synchronous blocking. On failure before send prove NOT_SENT or UNKNOWN conservatively; keep reservations until terminal evidence, process account events/recovery concurrently. No direct dependency calls in reverse direction; all returned evidence via typed events. Rollback uses quiescence/reconciliation and safe exposure resolution before replacement.
## Invariants

Actual fill only; original route no privilege; only READY opens new risk.
## Failure modes

Lost event, partial, unknown, crash, stale repricing, duplicate command.
## Risk interactions

Revalidates before every new leg; failure moves recovery-only.
## Performance requirements

Event handling deterministic/bounded; no blocking diagnostics.
## Metrics

State durations, outcomes, partial/recovery/unknown, decision latency.
## Persistence

All irreversible commands durably armed before effects; existing execution journal is authoritative, Recorder observes. Commit ACK not a venue ACK.
## Configuration

Mode permissions and calibrated timers via policy.
## Tests

State/property, all fill/cancel/timeout/crash interleavings; NAP-07/09/11/14 pre-arm failure, durable ACK then crash, delayed gate staleness and rollback with resting/unknown/partial orders.
## Maturity requirement

M2 emulator; M3 shadow; M4 protected real flow.
## Open calibrated parameters

Wait/cancel/continuation timers and policy margins.
