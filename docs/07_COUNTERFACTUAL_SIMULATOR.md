# 07 — Counterfactual Simulator

## Limite fondamentale

Le dataset historique ne révèle pas exactement ce que le marché aurait fait si
notre ordre avait existé. Le simulateur produit une distribution calibrée de
scénarios plausibles, jamais un « futur exact ».

## Architecture

```text
ReplayFeed + PointInTimeState + ExecutionPlan + RunManifest
  → latency arrival
  → ExchangeEmulator
  → ShadowBook mechanical consumption
  → queue/fill scenarios
  → optional aggregate/cross-market response
  → fills, residual exposure, recovery, accounting
  → outcome distribution + confidence gates

Offline only: shared comparison manifest + distinct run manifests → HFTBacktest F1/F2 challenger → parity/error report
              synthetic agent scenarios → ABIDES F4/P5 stress report
```

## Temps d'arrivée

`t_arrival=t0+L_compute+L_sign+L_network+L_exchange`. Chaque composante est une
distribution mesurée, conditionnée si utile; pas une constante empruntée à un
autre exchange. Clock et RNG sont injectés et leurs seeds/version dans le run.

## Deux modes

- `EXOGENOUS_REPLAY`: le futur historique demeure exogène; notre ordre subit le book mais ne prétend pas modifier le flux enregistré. Baseline/audit ; un moteur externe ne peut attribuer une profondeur déjà consommée à plusieurs intentions dans une simulation économique conjointe. Si le challenger ne représente pas ce cas, limiter à une intention isolée et déclarer la limite.
- `INTERACTIVE_COUNTERFACTUAL`: branche ShadowBook, consomme mécaniquement,
  génère réponse agrégée et cross-market pendant un horizon borné, puis rejoin
  policy explicite. `RESEARCH` avant calibration.

## Mécanique vs réponse

Notre ordre modifie mécaniquement seulement le book qu'il consomme. Tout effet
sur d'autres marchés ou ordres futurs appartient au modèle de réponse, avec
incertitude séparée. Une même profondeur ne peut pas être consommée par notre
shadow order et rester disponible sans règle de rejoin.

## Fidélités

| Niveau | Contenu | Usage |
|---|---|---|
| F0 | historique, aucune intervention | determinism/baseline |
| F1 | latence + consommation mécanique (ShadowBook) | taker validation initiale ; HFTBacktest challenger d'ordre isolé uniquement, pas de preuve F1 jointe |
| F2 | queue/fill maker | MT après calibration ; HFTBacktest risk-adverse/probabilistic baselines |
| F3 | réponse agrégée/cross-market | capacité/impact avancés |
| F4 | interactif/agents | recherche/stress uniquement ; ABIDES référence |

Une seule architecture et des composants activables; le RunManifest déclare la
fidelity. Une sortie ne peut revendiquer une fidélité supérieure à ses données.

## Monte Carlo et sorties

Scénarios : latence, survie, fill/partial, adverse selection, réponse, recovery.
Sorties : mean, median, quantiles, `P(PnL>0)`, VaR/ES, partial/recovery rates,
confidence intervals, calibration error et OOD. Le hot path consomme de petits
résumés versionnés; pas de Monte Carlo lourd synchrone.

## Validation

- Determinism même seed/run.
- No-lookahead audit et event-order preservation.
- Golden fills mécaniques.
- Calibration replay/shadow/micro-live par taille/régime/mode.
- Coverage des tails, partials et recovery; challenger vs baseline.
- Toute capacité `Q_validated` déclare fidelity et confidence.

## Sources

SRC-008 simulateur, SRC-007 participants, SRC-004 Formula Book, SRC-005 Data.

## Contrat de comparaison F1/F2

Le `ShadowBook` reste propriétaire de l'overlay mécanique, `ExchangeEmulator` des événements d'ordre et `ReplayEngine` de l'ordre point-in-time. HFTBacktest n'est pas une source de vérité sur la réponse du marché : son replay n'altère pas le carnet historique sous nos ordres. Parité déterministe : même état, quantité/limite, événements d'arrivée/latence imposés, mêmes fees et précision ; output Fill/Order normalisé, comparaison exacte sur champs supportés. Calibration stochastique : même population/scénarios et splits, tirages exogènes communs explicitement matérialisés quand possible ; un seed identique entre moteurs/RNG différents ne garantit pas les mêmes tirages. Sinon comparer distributions, erreurs, CI et tails (pas hashes de fills). Aucun résultat F1 isolé ne prouve la fidélité multi-route ; pas de réutilisation du même volume entre routes. Modèles de latence interpolés utilisant des mesures futures : oracle descriptif distinct, jamais feature online ou calibration test-to-train. Maker ALO/GTX mapping à vérifier, modèles de queue calibrés OOS, pas de fill garanti à partir de L2. M3 observe sans ordre ; acquérir fills maker uniquement lors du pilot micro-live borné Phase 22 autorisé séparément ; M4/Phase 23 est le résultat de la calibration, pas son prérequis. HFTBacktest facultatif, baseline natif reste complet. Voir [hftbacktest-parity](research/hftbacktest-parity/README.md).
