# NonceManager

## Purpose

Fournir un ordre de signature compatible exchange sans collision.
## Responsibilities

Ownership, monotonic issuance, persistence/reconcile and contention rejection.
## Non-responsibilities

Ne signe pas et n'invente pas les règles exchange.
## Inputs

Signer/account ID, Clock, persisted/exchange evidence.
## Outputs

Nonce lease/value or hard failure.
## Dependencies

ClockAndRng, verified signer identity/account binding (typed input), durable execution journal and reconciliation evidence events. No direct calls to Signer or ReconciliationEngine; Coordinator consumes outputs.
## State

Single-writer last/leased nonces and process ownership.
## Algorithms / formulas

Selon règle officielle revalidée; monotonic/idempotence contract.

### Contrat challenger 2026-12-10
Ownership unique par signer/agent, pas uniquement account. Official nonce rule à revalider; durable high-watermark/lease avant émission, Clock injectée, pas de réutilisation après crash, pas de deuxième SDK allocator. Lease bornée à fenêtre autorisée. Un compteur mémoire seul insuffisant. Clock/durability unknown → no new risk/reconcile; jamais réutiliser agent révoqué. Durable high-watermark/lease ACK before nonce issuance, then durable intent/reservation/nonce/fingerprint pre-send ACK through existing execution journal. Both gates async; no blocking on Recorder or decision loop; revalidate before sending. Journal failure => no send, risk-off/reconcile and safe operator escalation. For oldest unresolved armed/dispatched nonce n_min, track distinct higher nonces possibly accepted since its issuance/arming (including those emitted before its own send) (including completed/rejected/unknown actions conservatively, cancels and all action types). With revalidated venue window K=100, enforce higher_count + next_candidate < K with a stricter calibrated budget and recovery headroom; also bound total in-flight and time/clock window. Unique nonces and concurrent count alone are insufficient. Dispatch in allocation order where possible; retire unused delayed allocations without reuse and never dispatch a lower nonce after its admission window is unsafe. Persist unresolved set, allocated/armed/dispatched higher-nonce evidence and counters across restart; do not reset on ACK, only on terminal resolution or documented certainty. Block new risk before exhaustion, prioritize authorized recovery using reserved headroom; never bypass venue window or reuse an agent. If no safe action possible, stop submits and escalate/reconcile.

## Invariants

One active allocator/writer per signer identity bound to account/environment, exclusive owner; no second allocator in SDK/Nautilus. No reused nonce after durable lease/fence; no silent collision.
## Failure modes

Clock rollback, concurrent process, lost persistence, exchange rejection.
## Risk interactions

Anomaly disables submits/new risk and reconciles.
## Performance requirements

Bounded local issuance from precommitted lease if verified and allowed; asynchronous durable replenishment; no remote lookup or blocking fsync per opportunity. Measure commit wait in QF-084 compute/send path exactly once.
## Metrics

Issuance latency, gaps/collisions/rejects/ownership changes.
## Persistence

Durable nonce/ownership journal as required.
## Configuration

Signer identity + account/environment binding, durable ownership, verified window K, calibrated in-flight/higher-dispatch budget, reserved recovery headroom and official nonce policy.
## Tests

Concurrency/crash/clock/restart/duplicate processes.

NAP-07/08/09: concurrence, crash/restart, clock rollback, revoked agent, unknown order; delayed oldest nonce with many later actions already completed, higher-count limit/recovery headroom and persist/restart. Benchmark individual async commits vs bounded group commit and durable lease (NAP-14), not unsafe memory-only send. Nautilus nonce.rs 117–253; SDK helpers.rs 15+,91. Voir [protocole](../research/nautilus-parity/README.md). Tests non exécutés.

## Maturity requirement

M1 official fixtures; M3 shadow signing; M4 live.
## Open calibrated parameters

Persistence batching/lease only if exchange contract permits.
