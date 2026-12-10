# Review required

## Summary of what was consolidated

Huit sources ont été inventoriées et séparées en historique, notes transverses
et six dossiers de fermeture. La documentation couvre produit, architecture,
routes/formules, microstructure/participants/simulation, capital/risk/exécution,
données/replay, infrastructure/déploiement/sécurité, validation, roadmap,
operations, specs et ADR.

## Major locked decisions

Rust live/replay; Python research; venue-aware graph et routes 2/3 pré-calculées;
HOT/WARM/COLD; OWA exige direct; NetConvert unique; TT/MT/TTT/MTT core; protected
IOC/ALO; actual fills/no blind retry; recovery/reconciliation first-class; hard
risk constitution; one VPS/client/container/process; no SaaS hot-path; feed
public initial; distribution contrefactuelle et modèles participants agrégés.

## Remaining calibrated parameters

Freshness/timeouts, thresholds EV/P+/ES/confidence, tailles/capital/bandes,
inventaire/stranded penalties, OFI/volatility/hazard/maker/cross-market models,
HOT policy, recorder retention, health/SLO, infra safety factor and resources.

## Remaining open questions

Voir `_analysis/OPEN_ITEMS.md`, notamment règles exchange courantes, meilleur VPS
et réseau Docker, node ROI, modèle champion, maker support et capital micro-live. Les nouveaux choix l2Book/l2, SDK/Nautilus, HFTBacktest F1/F2 et promotion de facteurs restent OPEN ; ABIDES F4 optionnel.

## External facts requiring revalidation

Prix/precision/frais/nonce/rate limits/endpoints/permissions Hyperliquid; région
et node; SDK/runtime/Docker/Ubuntu/security versions; fournisseurs et tarifs.
La mission initiale n'avait pas vérifié ces faits sur Internet. Révision du 10/12/2026 : pages officielles subscriptions (l2), tick-and-lot-size, nonces et exchange endpoint relues ; preuve des règles au moment de la phase reste obligatoire. Aucune connexion au marché ni test de compte effectué.

## Recommended review order

1. MASTER ARCHITECTURE
2. PRODUCT/SCOPE
3. FORMULA BOOK
4. RISK CONSTITUTION
5. EXECUTION STATE MACHINE
6. DATA CONTRACTS
7. COUNTERFACTUAL SIMULATOR
8. MARKET PARTICIPANTS
9. INVENTORY / CAPITAL
10. INFRASTRUCTURE
11. DEPLOYMENT
12. VALIDATION MATRIX
13. IMPLEMENTATION ROADMAP
14. MODULE SPECS
15. ADR / Open Items / Traceability

## Review decisions requested

Valider ou amender l'autorité documentaire, les décisions LOCKED proposées, les
frontières V1/FUTURE, la hiérarchie de risk, les états d'exécution, la roadmap
et le traitement des external rules. Ne pas lancer l'implémentation avant cette
revue.

`DOCUMENTATION STATUS: REVIEW REQUIRED`

## Revue ADR-019 et protocoles

[ADR-019](decisions/ADR-019-external-challengers.md) et [research](research/README.md) : approuver frontières et ordre des comparaisons, pin versions/licences, critères et budgets pré-enregistrés. 46 modules, 110 QF, 30 INV, 26 phases préservés. Aucun benchmark de packages exécuté ; tous les tests nommés sont à réaliser. Voir [rapport de consolidation des 12 points](research/COHERENCE_REPORT.md) : corrections documentaires et matrice des 48 tests, aucune autorisation de merge/live.
