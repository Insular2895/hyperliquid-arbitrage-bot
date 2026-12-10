# FeedAdapter

## Purpose

Convertir une source live/replay en flux brut ordonné et observable.
## Responsibilities

Connexion, bootstrap, reconnect, source timestamps/sequences et health.
## Non-responsibilities

Ne construit pas le book et ne décide jamais un trade.
## Inputs

Endpoint/config/source credentials ou ReplayFeed.
## Outputs

RawEvent et FeedHealth typés.
## Dependencies

ClockAndRng, Recorder; règles exchange revalidées.
## State

ConnectionId, subscription epoch, last received monotonic, optional verified upstream sequence, reconnect/backoff and transport capability. FeedAdapter owns connection/subscription health; BookEngine owns book validity.
## Algorithms / formulas

Ordonnancement source; aucune formule économique.

### Contrat challenger 2026-12-10
Baseline l2Book, challenger l2 snapshot/diffs. ConnectionId/subscription epoch par marché/source. Transport DISCONNECTED/CONNECTING/SUBSCRIBED/DEGRADED ; publier lifecycle events. BookEngine seul réduit UNSYNCED/WAIT_SNAPSHOT/SYNCED/INVALID/RESYNCING. Reconnect/drop sur source autoritaire invalide epoch et marchés; snapshot frais requis. Candidat read-only dans laboratoire isolé hors process/container live, sans clés/état mutable ni queue commune bloquante ; aucun effet sur baseline sain. Aucune fusion entre sessions. Local arrival index ≠ exchange sequence. Capturer ACK, timestamps, bytes, quality; pas de fallback aveugle. Nautilus book/sync.rs et book/recovery.rs sont références.

## Invariants

Chaque payload reçu est attribuable; gap/reconnect jamais caché.
## Failure modes

Disconnect, duplicate, reorder, gap, malformed payload, stale stream.
## Risk interactions

Invalidité/gap retire readiness des marchés affectés.
## Performance requirements

Travail borné; aucune I/O annexe bloquant la réception.
## Metrics

Messages/drops/gaps, recv latency, age, reconnects, decode handoff.
## Persistence

RawEvent via Recorder; connection lifecycle.
## Configuration

Endpoints, subscriptions, backoff, source priority versionnés.
## Tests

Fixtures, malformed/reorder/duplicate/gap/reconnect et load.

FDO-04/05/07/10/11/12; NAP-13: equal timestamps, epoch, reconnect, codec, paired shadow, pressure, rate limit. Voir [protocole](../research/feed-optimization/README.md). Tests non exécutés.

## Maturity requirement

M1 fixtures; M2 replay; M3 live shadow avant ordre.
## Open calibrated parameters

Backoff, staleness et préférence de feed.
