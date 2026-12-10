# BookEngine

## Purpose

Maintenir des carnets locaux valides point-in-time.
## Responsibilities

Snapshot/update, optional verified source sequence, resync, market observation freshness, immutable publication. Ownership exclusif de la machine d'état du book.
## Non-responsibilities

Ne calcule pas opportunité, fee ou fill.
## Inputs

BookSnapshot/BookUpdate, Clock, metadata.
## Outputs

BookState versionné et BookHealth.
## Dependencies

FeedAdapter, Normalizer, MetadataEngine.
## State

Single-writer ladder wire/source order and canonical view, optional exchange sequence, epoch, local arrival index, observation/transport/change/sync timestamps, depth/granularity, validity.
## Algorithms / formulas

BBO, QF-001..006; structure de niveaux déterministe.

### Contrat challenger 2026-12-10
Valider tous indices des deux côtés sur ordre wire du carnet précédent avant mutation ; supprimer simultanément, upsert par prix selon protocole revalidé, reconstruire l'ordre wire attendu, puis produire la vue canonique triée ; vérifier unités/unicité/BBO et publier atomiquement ou invalider. Ne jamais utiliser un tri/agrégat downstream comme base d'indices. Timestamp égal valide en arrival order; ne pas dédupliquer sur timestamp seul. Counts absents et potentiellement obsolètes après diff = UNKNOWN. l2Book/l2 epochs séparés; pas de séquence upstream garantie. Comparateur indépendant : hash reproductibilité source/état complet distinct du hash prix/quantité projeté sur scope/depth/granularity/cutoff comparables. Pas de hash inter-feed incluant n ou provenance. Si non alignable : INCOMPARABLE, mesurer couverture ; divergence inexpliquée du candidat => no promotion, baseline inchangé s'il est sain ; suspicion sur autoritaire => risk-off/resync. Profondeur hors scope inconnue, pas zéro; aucune extrapolation. Chaque leg doit disposer de profondeur suffisante au prix/quantité demandé.

## Invariants

Bid<Ask si deux côtés présents ; côté absent ou profondeur insuffisante interdit les actions dépendantes ; quantités valides, gap détecté invalide, stale/unknown interdit au trading. Liveness transport, last valid market observation, last verified snapshot/sync et last price/size change distincts ; heartbeat ne rafraîchit pas marché. Horloge/exchange timestamp non fiable => âge source inconnu et gate selon preuve, jamais freshness par seule réception. Une absence de changement n'est ni preuve de stale ni preuve de fraîcheur sans garantie du protocole. Durée de validité depuis snapshot/sync et absence d'observations bornées par politique vérifiée ; nouveau snapshot si preuve insuffisante. Per-level last-change/last-confirmation uniquement si observables.
## Failure modes

Gap, reorder, crossed book, resync loop, memory/backpressure.
## Risk interactions

Book invalid/stale est hard gate.
## Performance requirements

Update/lookup bornés; snapshots readers immuables.
## Metrics

Update latency, transport/observation/source/sync age, last-change diagnostic, gaps, invalid/resync count, depth/scope/aggregation, matched/unmatched coverage.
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
