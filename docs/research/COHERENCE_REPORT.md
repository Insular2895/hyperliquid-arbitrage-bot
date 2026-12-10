# Revue de consolidation — 12 incohérences

Date : 2026-12-10. PR #1, branche docs/external-challengers-and-benchmarks. Baseline de revue 811c6dd432f65169037d4f695202fdc38372e869. Statut : corrections documentaires proposées pour revue, pas une preuve runtime. Périmètre : 12 constats de la revue utilisateur, pas audit exhaustif de toute la logique historique.

## Matrice de résolution

| ID | Constat | Correction / autorité | Tests d'acceptation (NOT_RUN) |
|---|---|---|---|
| C01 | Tests FDO trop tôt | [Roadmap](../17_IMPLEMENTATION_ROADMAP.md), [Validation](../16_VALIDATION_MATRIX.md), tableau ci-dessous ; phase 4 seulement unitaires, replay phase 8, paired phase 19 | FDO-09/10/12 |
| C02 | Challenger bloque baseline | Roadmap, [ADR-019](../decisions/ADR-019-external-challengers.md), [Research](README.md) : DoD natif obligatoire, candidats optionnels, SKIP/INCONCLUSIVE/NOT_RUN bloque uniquement leur promotion | NAP-14, HBP-12, QVA-05 |
| C03 | Circularité maker | Roadmap phases 22/23, Validation et [CapabilityRegistry](../specs/CapabilityRegistry.md) : M2/M3, TT M4, pilot maker borné autorisé distinct, preuves OOS, promotion M4 ; TT non bloqué | HBP-07/08/12, NAP-10/11 |
| C04 | Hashs / profondeur / granularité | [BookEngine](../specs/BookEngine.md), [Data Contracts](../11_DATA_CONTRACTS.md), [FDO](feed-optimization/README.md) : hash source complet vs projection commune prix/quantité ; count et qualité séparés ; non-alignable INCOMPARABLE, profondeur inconnue jamais extrapolée | FDO-01/06/09/10/12 |
| C05 | Fraîcheur L2 | BookEngine, Data Contracts, FDO : transport, last observation, last verified sync, last level change distincts ; heartbeat ≠ observation, quiet ≠ stale automatiquement, proof/TTL et resnapshot à calibrer | FDO-04/05/06/10/12 |
| C06 | Isolation candidat | [Master Architecture](../00_MASTER_ARCHITECTURE.md), [FeedAdapter](../specs/FeedAdapter.md), FDO : shadow read-only hors process trading, sans clé, état mutable ni queue bloquante ; candidate-only invalid distinct de doute autoritaire | FDO-03/05/07/11 |
| C07 | Cycle Signer/Nonce | [Coordinator](../specs/ExecutionCoordinator.md), [NonceManager](../specs/NonceManager.md), [Signer](../specs/Signer.md), [Transport](../specs/ExecutionTransport.md) : orchestration unidirectionnelle, evidence events, aucune allocation dans Signer, pas de callback circulaire | NAP-04/07/08/09 |
| C08 | Durabilité et fenêtre nonce | [Execution State Machine](../10_EXECUTION_STATE_MACHINE.md), [Recorder](../specs/Recorder.md), NonceManager, [NAP](nautilus-parity/README.md) : journal canonique async, ACK durable pré-send et recheck, borne des nonces supérieurs potentiellement acceptés depuis émission/allocation ancienne, in-flight et recovery headroom ; benchmark safe commits | NAP-07/08/09/14, FDO-11 |
| C09 | Rollback exposition | [Deployment](../14_DEPLOYMENT_AND_DOCKER.md), [Operations](../18_OPERATIONS_AND_MONITORING.md), CapabilityRegistry : risk-off, réservations, chemin recovery, terminal evidence, exposure safe/quiescence, ownership cible exclusif, resync/reconcile ; procédure d'urgence séparée | NAP-09/11/12, FDO-05 |
| C10 | Seed différent entre moteurs | [HBP](hftbacktest-parity/README.md), Data Contracts/ReplayEngine : comparaison manifest partagé, run manifests distincts, tables de scénarios/tirages communs si injectables, sinon répétitions et CI | HBP-05/10/12, QVA-09 |
| C11 | Parité vs calibration | [Simulator](../07_COUNTERFACTUAL_SIMULATOR.md), Validation, HBP : parité déterministe exacte sur champs supportés, calibration probabiliste/statistique OOS, fidélité économique et perf séparées ; ShadowBook seul propriétaire de profondeur conjointe | HBP-01..04/07/12, QVA-05 |
| C12 | ROI confondu | Research, [InfrastructureROI](../specs/InfrastructureROI.md), [Infrastructure](../13_INFRASTRUCTURE.md), Validation : QF-091 infra, composant technique à parité/maintenance, modèle QF-101, outil de recherche coût/fidélité ; KEEP technique ≠ permission live | NAP-14, FDO-12, QVA-05/09/10 |

Les 12 corrections sont traitées dans les contrats ; elles ne sont pas des PASS empiriques. Aucun module, formule, invariant ou phase supplémentaire ; journal = responsabilité interne du ledger existant, non nouveau moteur/service. Les protocoles demeurent facultatifs.

## Répartition des 48 tests

L'identifiant apparaît une seule fois dans la liste primaire ci-dessous ; les phases ultérieures approfondissent certains tests, sans précondition circulaire. M1 = unit/fixture ; M2 = replay ; M3 = shadow sans ordre ; M4 = preuve micro-live obtenue après autorisation. Candidats non retenus = NOT_RUN/SKIP motivé. Tests natifs homologues des invariants obligatoires.

| Campagne | IDs primaires | Phase / preuve initiale | Complément ultérieur |
|---|---|---|---|
| FDO | FDO-01..08 | 2–5 M1 parse/book | 19 shadow resync/freshness |
| FDO | FDO-09 | 8 M2 replay | checkpoint/repro |
| FDO | FDO-10 | 8 M2 route/NetConvert fixtures après 6–7 | 19 M3 paired, coverage |
| FDO | FDO-11 | 3–4 M1 local recorder/load | 19 M3 soak |
| FDO | FDO-12 | 19 M3 paired | sustained evidence avant promotion |
| NAP | NAP-01..03 | 5 M1 précision/metadata | M3/M4 actual fee/precision |
| NAP | NAP-04..08 | 12–13 M1/M2 golden/sign/nonce/fault | 19 M3 fixture key/read-only; 20 real TT si approuvé |
| NAP | NAP-09..13 | 12–14 M2 mock/recovery/reconcile | 19 M3, 20/22 real evidence canonique |
| NAP | NAP-14 | licence/build avant installation (phase 2 si retenu), M1/M2 perf/journal 12–14 | 19 M3 resource/latency, 26 coût |
| HBP | HBP-01..04 | 18 M2 mécanique F1 | 20 calibration TT |
| HBP | HBP-05..06 | 18 M2 latence/reject fixtures | 21 modèles causaux |
| HBP | HBP-07..08 | 22 M2/M3 maker queue/ALO parity | pilot maker 22, promotion 23 |
| HBP | HBP-09..10 | 8 M2 export/data order | 18 F1 |
| HBP | HBP-11 | 18 M2 shared depth/branch/slices | 22 advanced stress |
| HBP | HBP-12 | 18 M2 reproducibility, initial OOS | 21/22/23 calibration observed; maker M4 only after evidence |
| QVA | QVA-01..04 | 15 M2 labels, lineage, splits | 21 OOS |
| QVA | QVA-05 | 21 M2/M3 ablation/OOS | promotion after evidence |
| QVA | QVA-06..07 | 22 F4 synthetic optional | no live promotion |
| QVA | QVA-08..09 | 19 M3 trace/measurement, local fixtures earlier | 26 ROI |
| QVA | QVA-10 | 10/14 M2 ledger/fee/report fixtures | 20 actual reconciliation, 26 reports |

Total FDO 12, NAP 14, HBP 12, QVA 10 = 48. Les tests qui nécessitent les résultats d'un pilot ne bloquent pas son autorisation initiale, mais bloquent la promotion correspondante.

## Cas de frontière à implémenter

- FDO-10 : deux feeds prix/qty identiques, n inconnu d'un côté, hash économique égal, full hash distinct ; granularité différente => incomparable ; au-delà du dernier niveau, capacité non prouvée.
- FDO-05/11 : candidat désynchronisé alors que l'autoritaire est sain => aucune invalidation globale ; doute autoritaire => risk-off.
- NAP-07 : nonce ancien bloqué et 99 nonces supérieurs potentiellement acceptés, même si tous terminés ; prochain nonce supérieur bloqué par borne K=100 et budget interne plus strict. Ne pas compter seulement les ordres actuellement en vol ; recovery headroom réservée avant saturation. Règle externe à revalider.
- NAP-09 : crash avant armement prouvé => NOT_SENT ; crash après armement/avant ACK venue => UNKNOWN ; durable ACK tardif et book stale => abandon sûr sans envoi.
- NAP-11 : rollback avec ordre partiellement rempli, cancel non confirmé ; aucune libération prématurée, aucune substitution mid-route.
- HBP-12 : même seed de deux RNG n'est pas une preuve de parité ; mêmes arrivées/draws exogènes si injectables, modèles peuvent diverger légitimement, calibration sur observations.
- QVA-09 : candidat logiciel économisant du travail sans changer le PnL peut être retenu à parité ; upgrade VPS ne peut passer par cette exception.

## Limites / décisions ouvertes

Aucun moteur Rust implémenté par cette révision, aucune bibliothèque installée, aucun benchmark comparatif, flux live ou ordre. Les 48 IDs restent NOT_RUN. Le choix du journal (backend, async/group commit, lease), ses délais p99.9, la borne nonce interne et headroom, freshness/sync TTL, profondeur/agrégation effective, seuils et budgets de pilot, règles économiques pré-enregistrées, licences et versions candidates sont OPEN. Les pages officielles avaient été consultées pendant l'audit initial ; la réouverture directe lors de cette consolidation n'a pas abouti. Revalidation officielle et fixtures obligatoires avant intégration réelle, en particulier la fenêtre de nonces et le flux compact L2. Aucune hypothèse de performance ou de rentabilité prouvée. La revue statique ne démontre pas l'absence de défauts historiques hors périmètre. Main inchangée ; revue et fusion non effectuées.
