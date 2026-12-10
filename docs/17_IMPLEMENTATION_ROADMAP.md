# 17 — Implementation Roadmap

## Règles

Cette roadmap n'autorise pas l'implémentation avant revue. Une phase commence
seulement si ses contrats/invariants sont acceptés, ses dépendances ont le niveau
requis et son DoD est mesurable. Chaque ligne distingue le DoD natif obligatoire des comparaisons facultatives : tous les IDs FDO/NAP/HBP/QVA désignent les campagnes candidates (les tests de sûreté homologues du baseline restent obligatoires). Un candidat non évalué ou rejeté ne bloque pas la phase native ; son activation reste interdite. La matrice exhaustive des 48 IDs est dans [rapport de consolidation](research/COHERENCE_REPORT.md). Travailler en vertical slices; recorder tôt;
replay avant modèles sophistiqués. Architecture finale-capable, fonctionnalités
progressivement activées.

## Phases normatives

| Phase | Livrable | DoD minimal / maturité de sortie |
|---:|---|---|
| 1 | Domain types and schemas | strong IDs/units/events/snapshots/versions; compile-time misuse tests; M1 |
| 2 | Hyperliquid adapters | transport abstrait, fixtures officielles revalidées, errors typed; baseline minimal obligatoire; interfaces NAP/FDO facultatives, fixtures M1 |
| 3 | Recorder | RAW append-only, priority/backpressure, chunks/checksums/gaps/crash; M1 then soak |
| 4 | Book Engine | snapshot/update/resync/freshness/single writer; golden reconstruction l2Book obligatoire; FDO-01..08 unitaires et FDO-11 local si candidat sélectionné; M1 |
| 5 | Metadata/Fee/Precision | historical/dynamic state, normalization, protected directional quantization + no builder implicit; NAP-01..03 golden, externe ou natif; external rules verified; M1 |
| 6 | Graph/Routes | venue-aware edges, direct/OWA/triangle, dependencies, affected routes; M1 |
| 7 | NetConvert/Formula Core | QF pricing/routes exact, Rust/Python golden parity; M1 |
| 8 | Replay Engine | Clock/RNG/manifest/checkpoints/no-lookahead/determinism; M2 data core |
| 9 | Basic Opportunity Engine | BBO→L2 candidates, decisions/reasons; replay evidence; M2 |
| 10 | Account/Inventory/Reservations | ledgers, bands schema, reserve/release, concurrency invariants; M2 |
| 11 | Risk Core | constitutional gates/limits/kill switches with property/fault tests; M2 |
| 12 | Execution State Machine | five machines, CLOID, fill ledger, unknown/cancel race; emulator M2 |
| 13 | Execution Transport | protected IOC/ALO, signer/nonce ownership and durable fence; NAP-04..14 mocks/golden et challenger SDK/Nautilus facultatif; transport M2, queries/signing shadow M3 sans submit; official contract verification |
| 14 | Recovery/Reconciliation | actual fills, multi-route/split recovery, restart reconciliation; M3 |
| 15 | Quant Microstructure | QF-028..043 observe-only, point-in-time features; M2 |
| 16 | Market Atlas | classification, reachability, HOT/WARM/COLD policy candidates; M2 |
| 17 | Sizing | QF-075..077, shared capacities, grid/refine, tail/confidence gates; M2 |
| 18 | Simulator F0/F1 | historical + latency/mechanical natif obligatoire; HBP F1 isolated challenger facultatif, ShadowBook no shared-depth reuse; outcome distributions/calibration; M2 |
| 19 | Shadow | end-to-end live observation/plans/reconcile, baseline shadow no submits; FDO-10/12 paired feeds et NAP shadow si candidat retenu; M3 |
| 20 | Micro-live TT | entrée: TT M3, opérations/risque/recovery validés offline+shadow, autorisation micro-live bornée distincte du Q_validated réel; sortie: preuves TT M4, protected orders, rollback/recovery |
| 21 | Survival/Participant Models | empirical champion; HFT latency/factor challengers facultatifs, QVA OOS calibration/lift si testés; M2/M3 observe |
| 22 | Advanced Simulator | F2 queue natif/challenger HBP, F3 propriétaire, F4 ABIDES optionnel; M2/M3 hors ordres. Pilot maker micro-live distinct, après gates ci-dessous, uniquement pour acquérir preuves M4 |
| 23 | MT/MTT | promotion MT/MTT après evidence pilot maker, queue/fill/adverse/expiry et risk validés; M4 capability-specific |
| 24 | Opportunity Portfolio | QF-078 allocation vs validated baseline; M2 then M4 |
| 25 | Bridge/Capital Relocation | terminal/exit/idle/hysteresis, internal bridge only; M2→M4 |
| 26 | Scaling | capability manifest, capital bands, infra ROI, sustained monitoring; M5 |

## Phase 1 — instruction exécutable après validation

Scope strict : définir IDs et valeurs typées, event envelopes, schema versioning,
snapshot ownership, Clock/RNG interfaces et RunManifest minimal; fournir unit,
serialization compatibility, property et misuse tests. Ne pas connecter le
réseau, ne pas calculer d'edge, ne pas signer d'ordre. Arbitrages de design
restants passent par ADR, pas par constante implicite.

## Interdépendances critiques

- Phase 13 dépend de 1–12.
- Phase 20 dépend de recovery/reconciliation, M3 et operations/rollback.
- Phase 23 dépend d'un modèle maker calibré sur observations réelles autorisées, pas seulement d'ALO supporté. Le pilot Phase 22 est une autorisation d'expérience, pas une capability MT/MTT M4.
- Phase 25 ne précède pas terminal viability/sizing/risk.
- Phase 26 est une validation, pas une simple hausse de config.

## Stop conditions

Invariant ambigu, external rule non vérifiée, simulation bias non borné, unknown
exposure, regression risk/security, data gaps non expliqués ou DoD non satisfait
→ phase bloquée/risk-off. Documenter la preuve manquante dans `OPEN_ITEMS`.

## Sources

SRC-006 D6 roadmap et DoD; dépendances issues des cinq autres dossiers.

## Travaux de comparaison intégrés aux phases

Pas de quatre nouvelles branches de code simultanées : quatre dossiers de recherche, chacun lancé au moment où son baseline minimal et ses fixtures existent. Phase 1 contrats/manifest (aucun réseau) ; 2–5 fixtures parser/book/precision et recorder tôt ; 8 FDO-09 replay et HBP-09/10 export si retenu ; 12–14 NAP state/nonce/reconcile mocks ; 18 HBP F1 comparatif optionnel ; 19 FDO-10/12 paired shadow et NAP query/signing shadow sans submit ; 20 baseline TT micro-live ; 21 QVA factor/latency ; 22 HBP F2 et F4 stress facultatifs, pilot maker séparé ; 23 promotion maker après preuves ; 26 ROI. Ne jamais exiger les tests M2/M3/M4 à la phase M1. Aucun package, F2 ou F4 ne bloque la construction du baseline TT si non nécessaire. Gate de sortie par [validation matrix](16_VALIDATION_MATRIX.md) et [research](research/README.md). Stopper un challenger dès incompatibilité irréductible, absence d'avantage ou budget dépassé ; garder preuve négative et revenir au baseline validé, pas à un état non testé.

## Autorisation de pilot maker sans circularité

Phase 22 : aucune autorisation implicite de MT/MTT. Le reviewer peut autoriser un protocole d'essai maker borné (mode/route, quantité/risque/capital, nombre d'ordres, durée, expiry/cancel/recovery, critères d'arrêt), après M2 modèle maker, M3 observation sans submit, fixtures ALO/partial/cancel, preuve opérationnelle TT M4 et toutes gates de sécurité. Le pilote reste M3 + permission d'expérience distincte, non M4. Les essais servent à acquérir labels réels, non à exploiter librement la stratégie. Aucun ordre en benchmark CLI. Si données ou approbation manquent, MT/MTT restent désactivés ; TT ne dépend ni de F2 ni de F4. Phase 23 : M4 uniquement après calibration OOS, QF-076 par mode/quantité/régime, adverse selection/tails/recovery et revue explicite. Le capital expérimental approuvé n'est pas Q_validated et n'implique pas que toutes tailles inférieures au supremum soient validées. 
