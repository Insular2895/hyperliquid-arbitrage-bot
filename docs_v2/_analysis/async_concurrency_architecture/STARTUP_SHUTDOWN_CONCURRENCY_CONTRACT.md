# Startup and Shutdown Concurrency Contract

`DOCUMENTATION STATUS: AWAITING FINAL HUMAN REVIEW`

## Startup

```text
BOOT
→ load/verify local build, config, schemas, formula and required artifacts
→ initialize bounded queues/pools and state owners
→ start Recorder/journal and I/O adapters
→ establish clock/feed/book/account/rule health
→ query orders → fills → balances
→ restore compatible checkpoint + journal only as acceleration/evidence
→ reconcile canonical state and ownership
→ validate Risk/capability/readiness
→ READY
```

Required artifacts are local, hash-verified and compatible before READY. A remote model, archive, licensing service or telemetry backend is not a synchronous hot-path prerequisite. Licensing follows its cached/fail-safe commercial policy; it never blocks cancellation, Recovery, Reconciliation or safe shutdown.

No adapter or worker callback can independently publish READY. Starting tasks concurrently is allowed only where dependencies permit; readiness transition is one ordered decision after all required evidence. Background/model/Atlas failure disables or contracts the dependent optional capability rather than inventing state.

## Shutdown

1. Enter ordered `DRAINING`: stop new opportunities/risk-increasing intents.
2. Keep account/fill ingress, safety timers, cancel, Recovery and reconciliation alive.
3. Cancel/supersede optional C2 work; correctness remains protected by generation checks.
4. Resolve or explicitly retain `UNKNOWN`, active orders, exposure and reservations.
5. Capture coherent checkpoint cursor if safe; drain P0 Recorder evidence within a bound.
6. Close manifests/artifacts only when complete; mark incomplete otherwise.
7. Stop external adapters/effect executor after safety work and record unresolved external effects.
8. Release fenced ownership last. Deadline expiry escalates; it never produces false clean shutdown.

Restart after crash, shutdown during execution or `UNKNOWN` always returns through reconciliation. Persisted READY, worker memory or queue contents are not trusted.

## Temporal acceptance matrix

| Transition | Ordered prerequisite | Concurrent work allowed | Forbidden shortcut | Required test |
|---|---|---|---|---|
| BOOT → INITIALIZING | verified local build/config/schema/formula identities | independent local artifact checks | remote service defines canonical state | missing/incompatible artifact |
| INITIALIZING → SYNCING | owners/queues/pools/Recorder started with bounded policies | socket connect and optional preload where dependencies permit | callback publishes READY | startup permutation |
| SYNCING → RECONCILING | usable feeds/rules/clock plus external account observations | orders/fills/balances queries may overlap only with preserved as-of evidence | balances alone prove consistency | delayed/reordered query results |
| RECONCILING → READY | ordered proof, current Risk/capability/readiness intersection | optional C4/C5 work remains non-authoritative | persisted READY or checkpoint claims truth | restart with UNKNOWN/partial journal |
| READY → DEGRADED/NON-READY | ordered health/gap/ambiguity event | safety/account/fill work continues | worker/background task restores readiness | disconnect/gap/Recorder P0 threat |
| READY → DRAINING | one ordered stop-new-risk decision | cancel/Recovery/reconciliation/P0 drain | new opportunity or new submit after fence | shutdown during active partial/UNKNOWN |
| DRAINING → STOPPED | explicit unresolved-state record, bounded safety/evidence drain and ownership fence | background close only within bound | deadline implies clean/durable state | drain timeout/crash at each close stage |

Maintained walkthrough: [`ARCH-MAP-050`](../../deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md#arch-map-050).
