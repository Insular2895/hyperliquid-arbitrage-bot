# BookEngine

## Purpose

Maintenir des carnets locaux valides point-in-time.
## Responsibilities

Snapshot/update, séquence, resync, freshness, immutable publication.
## Non-responsibilities

Ne calcule pas opportunité, fee ou fill.
## Inputs

BookSnapshot/BookUpdate, Clock, metadata.
## Outputs

BookState versionné et BookHealth.
## Dependencies

FeedAdapter, Normalizer, MetadataEngine.
## State

Single-writer levels, sequence, timestamps, validity.
## Algorithms / formulas

BBO, QF-001..006; structure de niveaux déterministe.

### Contrat challenger 2026-12-10
Valider tous indices des deux côtés sur ancien ordre avant mutation; supprimer simultanément, upsert par prix, trier, vérifier unités/unicité/BBO puis publier snapshot atomique ou invalider. Timestamp égal valide en arrival order; ne pas dédupliquer sur timestamp seul. Counts absents et potentiellement obsolètes après diff = UNKNOWN. l2Book/l2 epochs séparés; pas de séquence upstream garantie. Comparateur indépendant aligné en scope/time, divergence inexpliquée → invalid/review.

## Invariants

Bid<Ask, quantités valides, gap invalide, stale interdit au trading.
## Failure modes

Gap, reorder, crossed book, resync loop, memory/backpressure.
## Risk interactions

Book invalid/stale est hard gate.
## Performance requirements

Update/lookup bornés; snapshots readers immuables.
## Metrics

Update latency, age, gaps, invalid/resync count, depth.
## Persistence

Events et checkpoints; pas de mutation historique.
## Configuration

Depth/freshness/resync policy versionnées.
## Tests

Golden reconstruction, property ordering, gaps, crash/load.

FDO-01..12: 10 niveaux/2 changements; removal [1,3]; erreur ask ne modifie pas bid; resync; count unknown; hashes, NetConvert/routes et first-arrival. Voir [protocole](../research/feed-optimization/README.md). Tests non exécutés.

## Maturity requirement

M2 replay puis M3 live stable.
## Open calibrated parameters

Freshness threshold, depth retained, checkpoint cadence.
