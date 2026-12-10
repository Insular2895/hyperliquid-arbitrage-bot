# 00 — Master Architecture

## Vision

Construire un moteur spot Hyperliquid venue-aware qui connaît l'univers entier,
mais consacre le calcul coûteux aux routes accessibles au capital. Il mesure les
opportunités exécutables — carnet, frais, précision, latence, exécution, risque
et inventaire inclus — et refuse toute exposition dont l'état n'est pas sûr et
reconstructible.

## Principes LOCKED

1. Safety > StateConsistency > ExistingExposure > RiskLimits > ExpectedPnL >
   Opportunity.
2. `NetConvert` est l'unique primitive de conversion exécutable.
3. L'edge est une fonction de la taille; la profondeur visible n'est pas la
   capacité validée.
4. Connaître tout; calcul cher là où se trouve le capital.
5. Réserver balances, profondeur et risque avant tout ordre.
6. L'état exchange est la vérité; aucun retry aveugle; actual fills seulement.
7. Recovery et reconciliation sont des sous-systèmes de premier rang.
8. Même core et mêmes contrats en replay, paper, shadow, micro-live et live.
9. L'observation et l'enregistrement ne bloquent jamais le hot path.
10. Activation progressive d'une architecture finale; pas de MVP jetable.
11. Un seul core canonique et un seul propriétaire par état. Toute implémentation externe est un challenger derrière une frontière existante, admis seulement par preuve de parité, sûreté et gain net (ADR-019 proposé).

## Architecture logique

```text
Exchange public / Replay
   │  l2Book (baseline) | l2 (candidate; shadow first)
   ▼
FeedAdapter → Normalizer → BookEngine ───────────────→ Recorder
                              │                         │
                              ▼                         ▼
                    MarketState / Features        RAW / events
                              │
                              ▼
          Metadata/Fee/Precision + GlobalGraph
                              │
                              ▼
              affected RouteEngine candidates
                              │
                    HOT / WARM / COLD
                              │
                              ▼
                    OpportunityEngine
                              │
              Participant / Survival forecasts
                              │
                              ▼
                  CounterfactualSimulator
                              │
                    Sizing / Portfolio
                              │
                 Inventory / Reachability
                              │
                              ▼
                         RiskEngine
                              │
                    ReservationEngine
                              │
                              ▼
                  ExecutionCoordinator
                    │       │        │
                    ▼       ▼        ▼
                  Orders   Fills   Recovery
                    │       │        │
                    └───────┴────────┘
                              │
                  Reconciliation/Accounting
                    │                    │
                    ▼                    ▼
                Inventory           Calibration
```

## Flux de décision

```text
valid/fresh book
→ affected precomputed routes
→ cheap BBO rejection
→ exact L2 NetConvert at candidate sizes
→ direct/indirect/cycle comparison
→ survival/arrival/execution distribution
→ Terminal Viability + post-trade inventory
→ RAEV, P+, ES/CVaR, confidence
→ shared capacity allocation
→ hard risk gates
→ reserve
→ ExecutionPlan or typed RejectReason
```

Une décision conserve les inputs/version IDs, les composantes économiques et
chaque gate. `EXECUTE` n'est jamais déduit d'un score opaque.

## Flux d'exécution

```text
PLANNED → reserve → submit protected order → ACK/FILL/UNKNOWN
      actual filled amount only → reprice remaining plan
      compare EV_continue vs EV_recovery after each material event
      complete OR recovery → reconciliation → release reservation
```

Cancel envoyé ≠ cancel confirmé. `SENT` peut être rempli. Une incertitude stoppe
le nouveau risque, jamais la récupération d'une exposition existante.

## Hiérarchie de risque

```text
Global Risk
  └─ Inventory / Allocation Risk
       └─ Route Risk
            └─ Leg Risk
                 └─ Order Risk
```

Le niveau global peut réduire l'activité, pas relâcher un niveau inférieur.
Les hard invariants sont des gates, non des coûts économiques.

## HOT / WARM / COLD

- `HOT`: routes proches du capital et candidates; calcul exact et incrémental.
- `WARM`: confirmation plus poussée et promotion possible.
- `COLD`: surveillance structurelle/cheap BBO par Global Watcher.
- `CapitalReachabilityEngine` calcule les régions atteignables et coûts de
  bridge. Hystérésis/cooldown évitent le flip-flop; seuils `CALIBRATED`.
- Le recorder conserve la fidélité utile à la recherche indépendamment de cette
  classification de compute.

## Séparation research/live

| Plan | Rôle |
|---|---|
| Rust core | feed, books, graph, quant, risk, execution, recorder, replay |
| Python lab | Parquet/DuckDB, HFTBacktest challenger F1/F2, diagnostics Alphalens, ABIDES F4 stress only, rapports et calibration |
| Replay | événements historiques via les interfaces du core |
| Shadow | marché live, vrais plans, aucun ordre envoyé |
| Micro-live | faible capital validé, calibration fills/latence |

Python ne prend aucune décision synchrone du hot path. C++ n'entre que si un profil et un benchmark prouvent une valeur nette. NautilusTrader (Rust) et SDK Rust Hyperliquid sont comparés aux implémentations minimales derrière FeedAdapter, PrecisionEngine, Signer, ExecutionTransport et ReconciliationEngine ; pas de moteur générique importé. Le core ne dépend d'aucun framework candidat avant promotion.

## Déploiement initial

Un VPS isolé par client, un compte/signer, un process/container non-root,
secrets externes, stockage local borné et archive asynchrone. Aucun SaaS partagé
sur le hot path. Feed public initial; node seulement si l'InfrastructureROI le
justifie. Licence/updates ne doivent jamais bloquer recovery/reconciliation.

## Graphe de dépendances modules

```text
Adapters → Books ─┬→ Features/Participants/Survival ─┐
Metadata ─────────┼→ Graph/Routes → Opportunities ───┼→ Simulator
Fees/Precision ───┘                                  │
Simulator → Sizing/Portfolio → Inventory/Capital → Risk/Reservation
Risk/Reservation → Execution → Recovery/Reconciliation → Accounting
All events → Recorder → Replay/Research → calibrated/versioned artifacts
                               ├→ feed / adapter parity
                               ├→ HFTBacktest F1/F2 challengers
                               └→ factor / F4 stress / infra benchmarking
Infrastructure/Deployment/Monitoring support every live boundary
```

Les cycles de données sont autorisés via événements immuables/versionnés; les dépendances d'appel du hot path restent acycliques. Les challengers consomment des copies immuables, des fixtures ou un ReplayFeed. Aucun état parallèle n'est autoritaire. Candidat shadow read-only et sans accès à la clé live, aucune seconde signature de production ni émission d'ordre. Seules fixtures et captures immuables sortent du process canonique vers le laboratoire isolé. Seul un artefact approuvé et versionné (Capability Manifest, avec preuve et domaine de validité) revient au core.

## Propriétés de sûreté transverses

NO STALE BOOK; NO UNKNOWN FEES; NO DOUBLE SPENDING; RESERVE BEFORE ORDER; NO
BLIND RETRY; ACTUAL FILL ONLY; RECONCILE BEFORE NEW RISK; NO MARTINGALE; NO NEW
RISK WHEN UNRECONCILED; NO EV OVERRIDES HARD SAFETY.

## Sources

SRC-001..008; autorité détaillée dans `_analysis/SOURCE_INVENTORY.md` et
`TRACEABILITY_MATRIX.md`.

## Frontières d'intégration et chemin de promotion

```text
Public snapshots + incremental candidate (independent feed sessions)
    → RAW / quality / recorder order
    → normalized contracts → ONE authoritative BookEngine projection
    → unchanged Rust route, NetConvert, risk and reservation core
    → ONE ExecutionTransport / Signer / nonce owner / order ledger
    → actual exchange fills, reconciliation, accounting
                       │
                       └─ immutable research exports
                          → baseline vs candidate (shared comparison manifest; separate run manifests)
                          → parity / fault tests / performance / economics
                          → KEEP / ADAPT / SKIP / INCONCLUSIVE
                          → reviewed Capability Manifest + rollback
```

En shadow, la seconde projection appartient au laboratoire isolé (process de recherche distinct hors container/process de trading ; collecte comparative bornée et indépendante). Aucun partage mutable de book/ledger, de signer, de réservations ou de permissions, aucun submit, aucun couplage bloquant. Le process Rust canonique reste unique pour une instance de production. Une campagne sur environnement isolé ne constitue pas un deuxième bot live. Aucune source compact delta n'est fusionnée avec un snapshot d'une autre session. Les feeds candidat/baseline sont comparés sur vue prix/quantité commune et cutoffs alignables ; hash RAW/état complet distinct du hash économique. La divergence non expliquée invalide la capacité candidate, pas automatiquement le baseline sain. Si la projection autoritaire est suspecte, risk-off et resync obligatoire. Les coûts (compute, réseau, archive, maintenance, licence) sont pris en compte dans InfrastructureROI. QF-001..110, 46 modules, INV-001..030, topology single-process de production, M0..M5 et 26 phases inchangés. Les challengers sont facultatifs : un SKIP/INCONCLUSIVE laisse le baseline natif progresser si ses propres gates passent. Le [plan de comparaison](research/README.md) et [ADR-019](decisions/ADR-019-external-challengers.md) précisent les frontières. Aucun gain mesuré ni dépendance promue.
