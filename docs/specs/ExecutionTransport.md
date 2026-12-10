# ExecutionTransport

## Purpose

Envoyer/query/cancel via une interface identique live/emulator.
## Responsibilities

Persistent connections, request correlation, typed errors and responses.
## Non-responsibilities

Ne déduit jamais non-fill d'un timeout et ne retry pas une intention aveuglément.
## Inputs

Signed actions/queries/cancels.
## Outputs

Transport evidence/events to OrderStateMachine.
## Dependencies

Feed/HTTP clients, signed action and durable-send authorization token supplied by Coordinator/OrderStateMachine, Recorder event sink, ClockAndRng. No callback into Signer/NonceManager/OrderStateMachine; transport emits evidence.
## State

Connection/session/rate-limit health, request IDs.
## Algorithms / formulas

Protected IOC/ALO encoding per official verified rules.

### Contrat challenger 2026-12-10
Baseline minimal vs SDK et Nautilus isolés par candidate_id. Wire spot IOC/ALO explicite, aucun GTC par défaut/market/trigger/builder; CLOID stable et intent/réservation/fence nonce armés dans le journal canonique. Attendre ACK durable via événement (sans attente bloquante) puis revalider cap, TTL, metadata/fees, reservation et risque ; token lié au payload exact, consommable une fois. Avant armement, NOT_SENT seulement si aucune voie d'émission n'est accessible ; après armement crash/incertitude => UNKNOWN/reconcile. Une seule voie HTTP ou WS par tentative, aucun racing/duplicate. NOT_SENT certain / VENUE_REJECTED prouvé / AMBIGUOUS. Timeout/parse after send => UNKNOWN, reservation conservée, reconcile; ACK != fill; cancel != canceled; batch non atomique. Scheduled cancel account-wide non activé implicitement. Benchmark mock/shadow/no submit et micro-live approuvé distincts.

## Invariants

No blind retry; persistent ready connection; request/intent correlation.
## Failure modes

Timeout/lost response/disconnect/rate limit/reject/malformed response.
## Risk interactions

Ambiguity → UNKNOWN/reconcile; health affects readiness.
## Performance requirements

No connection setup on opportunity; latency instrumented incl. wait for durable gate (one QF-084 component only); no blocking fsync, no submit on missing ACK.
## Metrics

Send/response/ack latencies, errors/rate limits/reconnects.
## Persistence

Request/response raw evidence and timestamps.
## Configuration

Endpoints/connections/rate policies external-verified.
## Tests

Mock loss/duplication/timeout/rate/reconnect and official fixtures.

NAP-04..14: cap, TIF, attribution, nonce, lost response, partial/cancel race, reconciliation, rate limit, build/license. Voir [protocole](../research/nautilus-parity/README.md). Tests non exécutés.

## Maturity requirement

M2 emulator; M3 shadow query; M4 protected submit.
## Open calibrated parameters

Timeout/backoff/connections and current exchange limits.
