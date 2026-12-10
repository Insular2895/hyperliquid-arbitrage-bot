# ADR-019 — Selective external challengers

## Context
Le core est spécifié, pas implémenté. Des projets Rust/Python offrent des composants comparables ; aucun résultat publié ne prouve un gain sur nos routes spot. Importer plusieurs engines dupliquerait les états, signatures, ordres, risque et simulation.

## Decision
Conserver les ADR-001..018 et 46 responsabilités existantes, un core Rust live/replay et un laboratoire Python offline. Quatre campagnes : FDO feed optimization (public l2Book baseline, l2 candidate), NAP NautilusTrader/SDK parity, HBP HFTBacktest F1/F2 parity, QVA quantitative validation (Alphalens-inspired, Godzilla methodology, ABIDES F4 stress). Un seul propriétaire autoritaire des books, route decisions, ledger, signer/nonces, transport et risk. Aucune adoption de package ni promotion avant preuve, license/SBOM, revue et Capability Manifest. Un challenger offline peut être abandonné sans changer le core.
## Alternatives considered
Nautilus engine entier, second recorder/replay, HFTBacktest runtime, ABIDES comme matching Hyperliquid, C++ Godzilla multiprocessus : écartés pour scope/duplication/invariants. SDK Rust minimal ou implémentation propriétaire reste baseline. Aucune nouvelle capacité live par défaut.
## Why selected
Comparer des responsabilités isolables sur preuves identiques et mesurer la valeur économique, précision et maintenance. Conserver NetConvert, Graph/Routes, risk, actual fills, reservations, recovery, accounting, Recorder et ShadowBook.
## Consequences
Benchmarks versionnés, source et environnement pinés, critères fixés avant essai. M0/M1→M2→M3→M4→M5 sans saut ; shadow isolé, aucun ordre. Expérience micro-live bornée autorisée séparément à M3 après gates sécurité, M4 = preuve obtenue ; phase 22 maker pilot puis phase 23 promotion. Baseline obligatoire, candidats optionnels ; leurs NOT_RUN/SKIP/INCONCLUSIVE ne bloquent pas une capacité native indépendante validée. Promotion atomique du manifeste seulement après quiescence, résolution sûre des expositions/routes actives, maintien des réservations et reconciliation ; vérifier compatibilité cible, handover ownership exclusif, resync/reconcile avant READY. Jamais fallback aveugle ou remplacement mid-route. Laboratoire isolé hors process trading, sans clé live, aucune autorité. Critères séparés QF-091 infra, composant technique, QF-101 modèle, outil recherche. Gain microbench n'est pas gain réseau/PNL. Unknown/insuffisance = no promotion. Détails et tests dans [research index](../research/README.md).
## Status
PROPOSED FOR REVIEW — décision de méthode proposée, pas d'autorisation d'implémenter/trader.
## Sources
Audit statique externe du 10/12/2026 ; source refs et limitations dans quatre protocoles research. Architecture 00, Risk 09, validation 16.
