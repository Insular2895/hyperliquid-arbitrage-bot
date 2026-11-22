# Documentation v2 — Clean-room rebuild

`DOCUMENTATION STATUS: MASTER CORRECTION PHASES 05–21 COMPLETE — HUMAN REVIEW PENDING`

> **FINAL REVIEW CANDIDATE.** CORR-01 through CORR-06, the deferred scientific/async extensions, the final master correction run and the self-reference-safe freeze are complete. The exact immutable commit selected by the human reviewer becomes Final Review Candidate F and is recorded externally in the DecisionRecord; this corpus does not self-embed its own Git identity. Human approval, implementation, research activation and the `docs_v2` → `docs` switchover remain unauthorized.

`docs_v2` est reconstruit exclusivement depuis les huit sources originales. Le dossier `/docs` est une référence legacy en lecture seule et n'est pas une autorité de conception. La reconstruction, l'audit transversal et la vérification source sans perte sont terminés comme **candidat**; l'approbation humaine, le basculement documentaire et toute implémentation restent en attente.

Les corrections et extensions postérieures `HDC-001..094` ont une origine humaine explicitement séparée; elles ne sont pas rétro-attribuées aux huit sources. Voir [CORR-01](_analysis/corr01_capture_observability/CORR01_FINAL_REPORT.md), [CORR-02](_analysis/corr02_hot_path_performance/CORR02_FINAL_REPORT.md), [CORR-03](_analysis/corr03_execution_completion/CORR03_FINAL_REPORT.md), [CORR-04](_analysis/corr04_infrastructure_execution_path/CORR04_FINAL_REPORT.md), [CORR-05](_analysis/corr05_economic_integration/CORR05_FINAL_REPORT.md), [CORR-06](_analysis/corr06_final_consistency/CORR06_FINAL_REPORT.md), l'[extension scientifique](_analysis/future_strategy_research_and_lifecycle/FINAL_REPORT.md), la [finalisation async/concurrence](_analysis/async_concurrency_architecture/ASYNC_ARCHITECTURE_FINAL_REPORT.md) et le [registre des décisions humaines](_analysis/POST_RECONSTRUCTION_HUMAN_DECISIONS.md).

La correction d'architecture post-F2 est tracée séparément dans le
[rapport Prompt 1/6](_analysis/f2_final_integration/PROMPT1_GLOBAL_ARCHITECTURE_CORRECTION_REPORT.md).
Elle ne réécrit pas les certifications historiques : son futur commit/tree exact exigera une
nouvelle sélection et une recertification différentielle.

La correction fonctionnelle suivante est tracée dans le
[rapport Prompt 2/6](_analysis/f2_final_integration/PROMPT2_FUNCTIONAL_ARCHITECTURE_CORRECTION_REPORT.md).
Elle ajoute la couverture des composants, interfaces, opérations, scénarios et cartes
fonctionnelles sans constituer une preuve d'implémentation ni une autorisation.

La correction temporelle et de concurrence est tracée dans le
[rapport Prompt 3/6](_analysis/f2_final_integration/PROMPT3_TEMPORAL_ARCHITECTURE_CORRECTION_REPORT.md).
Elle clarifie l'ordre, les propriétaires, les files bornées, les workers, l'exécution asynchrone,
la durabilité Recorder et le Replay déterministe sans sélectionner les politiques encore ouvertes.

L'atlas profond et sa traçabilité fonctionnelle sont consolidés dans le
[rapport Prompt 4](_analysis/f2_final_integration/PROMPT4_DEEP_ARCHITECTURE_MAPS_REPORT.md).
Ils fournissent les cinq familles de cartes, la navigation L0–L3 et les routes
composant → opération → contrat → scénario/test, sans modifier les contrats canoniques.

La normalisation des sources de vérité est centralisée dans le
[Canonical Source Index](CANONICAL_SOURCE_INDEX.md) et tracée dans le
[rapport Prompt 5](_analysis/f2_final_integration/PROMPT5_CANONICAL_NORMALIZATION_REPORT.md).
Cet index oriente vers les propriétaires, contrats, scénarios et décisions sans devenir une
nouvelle autorité sémantique ni approuver le candidat. Le Prompt 5 reste provisoire avec
`PRECONDITION_NOT_MET` tant que les livrables Prompt 1–3 n'ont pas été explicitement validés. Son
[inventaire d'autorité documentaire](DOCUMENT_AUTHORITY_INVENTORY.md) expose la classification
fichier par fichier sans transformer une analyse automatisée en approbation humaine.

La préparation documentaire Codex du Prompt 6 reste extérieure aux autorités de domaine et se lit
depuis les vues racine : [AGENTS](../AGENTS.md),
[plan des 26 phases](../CODEX_IMPLEMENTATION_PLAN.md),
[matrice contrats/tests](../PHASE_CONTRACT_TEST_MATRIX.md),
[workflow](../CODEX_WORKFLOW.md), [Phase 1 readiness](../PHASE1_READINESS.md) et
[rapport de readiness](../CODEX_READINESS_REPORT.md). Ces vues ne changent aucun contrat et
n'autorisent aucune implémentation.

PASS 00 cartographie les exigences, formules, concepts, conflits et destinations documentaires. PASS 01–10 reconstruisent Infrastructure, Participants, Simulator, Execution, Risk, Data/Replay, Inventory/Capital, Graph/Quant, Deployment/Security et Validation/Operations. PASS 11 audite les 110 contrats mathématiques. PASS 12 reconstruit séparément l'ordre technique et le parcours scientifique qui mène de la donnée à une capacité validée. PASS 13 assemble ces autorités dans une architecture transversale sans les remplacer. PASS 14 vérifie leurs interfaces, propriétaires, unités, états, modes et dépendances comme un seul système. PASS 15 rouvre les huit sources, vérifie leurs empreintes et leur couverture ligne par ligne, puis joint 2 577 unités PASS 00, 13 dérivations explicites et 79 récupérations documentées à leur sort final. PASS 16 fournit enfin un package fini de revue, de décisions, d'autorisation et de basculement sans s'auto-approuver.

- [Final human review — Start here](./_review/00_REVIEW_START_HERE.md)
- [Prompt 1/6 — global architecture correction report](./_analysis/f2_final_integration/PROMPT1_GLOBAL_ARCHITECTURE_CORRECTION_REPORT.md)
- [Prompt 2/6 — functional architecture correction report](./_analysis/f2_final_integration/PROMPT2_FUNCTIONAL_ARCHITECTURE_CORRECTION_REPORT.md)
- [Prompt 3/6 — temporal architecture correction report](./_analysis/f2_final_integration/PROMPT3_TEMPORAL_ARCHITECTURE_CORRECTION_REPORT.md)
- [Prompt 4 — deep architecture maps report](./_analysis/f2_final_integration/PROMPT4_DEEP_ARCHITECTURE_MAPS_REPORT.md)
- [Prompt 5 — canonical normalization report](./_analysis/f2_final_integration/PROMPT5_CANONICAL_NORMALIZATION_REPORT.md)
- [Canonical source index — Codex navigation](./CANONICAL_SOURCE_INDEX.md)
- [Document authority inventory — per-file classification](./DOCUMENT_AUTHORITY_INVENTORY.md)
- [Master correction run — exact prompt/pass ledger](./_analysis/master_correction_run/MASTER_RUN_REPORT.md)
- [Prompt-by-prompt coverage 01–21](./_analysis/master_correction_run/PROMPT_COVERAGE.md)
- [Final documentation freeze — self-reference-safe F/B governance](./_analysis/master_correction_run/FINAL_DOCUMENTATION_FREEZE.md)
- [Historical post-run A/C alignment](./_analysis/master_correction_run/POST_RUN_GOVERNANCE_ALIGNMENT.md)
- [CORR-06 final handoff](./_analysis/corr06_final_consistency/FINAL_HUMAN_REVIEW_HANDOFF.md)
- [PASS 16 final report](./_analysis/pass16_human_review/PASS16_FINAL_REPORT.md)
- [Scientific iteration / future strategy research](./deep-specs/strategy-research/README.md)
- [Research knowledge base and templates](./research/README.md)
- [Extension final report](./_analysis/future_strategy_research_and_lifecycle/FINAL_REPORT.md)
- [Async/concurrency final report](./_analysis/async_concurrency_architecture/ASYNC_ARCHITECTURE_FINAL_REPORT.md)
- [Async concurrency architecture contract](./deep-specs/architecture/14_ASYNC_CONCURRENCY_AND_ORDERED_COMMIT.md)

- [00 — Master Architecture](00_MASTER_ARCHITECTURE.md)
- [Architecture deep specs](deep-specs/architecture/README.md)
- [Architecture visual atlas — Mermaid maps and walkthroughs](deep-specs/architecture/15_ARCHITECTURE_VISUAL_ATLAS.md)
- [Deep map navigation and function traceability](deep-specs/architecture/16_DEEP_MAP_NAVIGATION_AND_TRACEABILITY.md)
- [Architecture map metadata registry](deep-specs/architecture/17_ARCHITECTURE_MAP_METADATA_REGISTRY.md)
- [PASS 13 evidence](./_analysis/pass13_master_architecture/PASS13_FINAL_REPORT.md)
- [PASS 14 cross-domain consistency evidence](./_analysis/pass14_cross_domain_consistency/PASS14_FINAL_REPORT.md)
- [PASS 15 source-by-source no-loss evidence](./_analysis/pass15_source_no_loss/PASS15_FINAL_REPORT.md)
- [13 — Infrastructure](13_INFRASTRUCTURE.md)
- [Infrastructure deep specs](deep-specs/infrastructure/README.md)
- [PASS 01 evidence](./_analysis/pass01_infrastructure/PASS01_FINAL_REPORT.md)
- [06 — Market Participants](06_MARKET_PARTICIPANTS.md)
- [Market Participants deep specs](deep-specs/participants/README.md)
- [PASS 02 evidence](./_analysis/pass02_participants/PASS02_FINAL_REPORT.md)
- [07 — Counterfactual Simulator](07_COUNTERFACTUAL_SIMULATOR.md)
- [Counterfactual Simulator deep specs](deep-specs/simulator/README.md)
- [PASS 03 evidence](./_analysis/pass03_simulator/PASS03_FINAL_REPORT.md)
- [10 — Execution State Machine](10_EXECUTION_STATE_MACHINE.md)
- [Execution deep specs](deep-specs/execution/README.md)
- [PASS 04 evidence](./_analysis/pass04_execution/PASS04_FINAL_REPORT.md)
- [09 — Risk Constitution](09_RISK_CONSTITUTION.md)
- [Risk deep specs](deep-specs/risk/README.md)
- [PASS 05 evidence](./_analysis/pass05_risk/PASS05_FINAL_REPORT.md)
- [11 — Data Contracts](11_DATA_CONTRACTS.md)
- [Data deep specs](deep-specs/data/README.md)
- [12 — Recorder and Replay](12_RECORDER_AND_REPLAY.md)
- [Recorder/Replay deep specs](deep-specs/recorder-replay/README.md)
- [PASS 06 evidence](./_analysis/pass06_data_recorder_replay/PASS06_FINAL_REPORT.md)
- [08 — Inventory and Capital](08_INVENTORY_AND_CAPITAL.md)
- [03 — Market Graph and Routes](03_MARKET_GRAPH_AND_ROUTES.md)
- [05 — Market Microstructure](05_MARKET_MICROSTRUCTURE.md)
- [14 — Deployment and Docker](14_DEPLOYMENT_AND_DOCKER.md)
- [16 — Validation Matrix](16_VALIDATION_MATRIX.md)
- [18 — Operations and Monitoring](18_OPERATIONS_AND_MONITORING.md)
- [04 — Formula Book](04_FORMULA_BOOK.md)
- [Formula deep specs](deep-specs/formulas/README.md)
- [PASS 11 evidence](./_analysis/pass11_formula_book/PASS11_FINAL_REPORT.md)
- [17 — Technical Implementation Roadmap](17_IMPLEMENTATION_ROADMAP.md)
- [19 — Build / Validate / Scale Journey](19_BUILD_VALIDATE_SCALE_ROADMAP.md)
- [Roadmap deep specs](deep-specs/roadmaps/README.md)
- [PASS 12 evidence](./_analysis/pass12_build_validate_scale/PASS12_FINAL_REPORT.md)

Ordre d'autorité: dossiers de fermeture 1–6 dans leurs domaines, puis sources exploratoires non contredites. Les faits externes datés exigent une revalidation ultérieure.

**NEXT: FINAL HUMAN REVIEW.** L'implémentation, le basculement `docs_v2` → `docs`, Micro-live et Live ne sont pas autorisés.
