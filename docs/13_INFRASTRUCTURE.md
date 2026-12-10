# 13 — Infrastructure

## Objectif

Maximiser le NetPnL sûr et reproductible, pas la performance brute ni le prestige
du serveur. L'infrastructure n'est promue que si son gain causal et sa borne
basse couvrent son coût.

## Départ

Un VPS/client, CPU, NVMe local, connexions persistantes, feed public, container
unique. Un node ou feed alternatif est compatible par `FeedAdapter` mais non
requis. Le meilleur emplacement/fournisseur et le choix `l2Book` vs `l2` restent `OPEN` jusqu'au benchmark;
Tokyo est une hypothèse source à revalider, pas une constante.

## Chemin de latence

QF-084 décompose feed, decode, book, route, simulation, risk, decision, sign,
send et exchange. Mesurer distributions P50/P95/P99/P99.9, jitter, tails,
reconnects et âge des books. Un compute rapide sur un feed stale n'a aucune
valeur.

## InfrastructureBenchmark

Même période/opportunity universe/config/capital/fidelity autant que possible;
horloges saines; manifest machine/kernel/runtime/network/container/feed; warmup;
durée couvrant régimes; raw samples et confidence intervals. Mesurer aussi CPU
steal/scheduler, memory, disk/recorder, packet loss, DNS/TLS/reconnect, send→ack
et send→fill. `hl-infra-benchmark` ne trade pas. Les méthodes de mesure Nautilus/Godzilla sont des références, pas des SLO ni des résultats sur notre VPS.

## ROI

Utiliser QF-085..093. Comparaison candidate/current avec stratégie identique,
attribution du delta, coût complet et `LCB_α(ΔGrossPnL)>SF·ΔCost`. `SF` et horizon
sont calibrés. Downscale si NetPnL robuste est supérieur/égal sur moins cher.

## Optimisations

Préallocations, data locality, minimum copies/locks, CPU pinning, host network,
lock-free, kernel tuning et node ne sont activés qu'après profil/benchmark et
revue de risque. Aucun budget µs illustratif n'est un SLO verrouillé.

## Résilience

Service manager restart, health/readiness séparés, NTP/clock monitoring, disk
watermarks, local buffering, backups manifests/configs, incident windows et
rollback. Une panne archive ne stoppe pas nécessairement trading; perte P0,
book/account uncertainty ou clock failure le fait.

## Revalidation externe

Région recommandée, capacités node/feed, rate limits, versions, specs/prix VPS
et comportements réseau : `EXTERNAL_RULE_REQUIRES_REVALIDATION`.

## Sources

SRC-008 infrastructure; SRC-006 deployment; QF-084..093.

## Benchmark de composants

Même fixture, conditions release/instrumentation comparables (binaires candidats distincts et pinés), OS/arch/CPU, toolchain, versions, warmup/repeats et attribution de coûts ; séparer microbench local decode/book/signing/transport mock, replay déterministe, paired shadow public et mesure autorisée en micro-live. P50/P95/P99/P99.9, sample count et incertitude, drops/gaps, CPU/RSS/allocations, recorder bytes, queueing et recovery. Trace IDs stricts raw event→decision→intent→send→ack/fill ; jamais joindre l'ordre au tick le plus proche comme preuve causale. Réseau et matching non inclus dans un microbench ; distinguer RTT et one-way seulement si horloges validées. QF-085..093 pour effet économique infra (QF-091 obligatoire upgrade), pas de simple ratio de microsecondes. Comparaison composants logiciels et outils lab séparée : exactitude/sûreté, perf/tails, coûts et maintenance à enveloppe économique non dégradée ; modèle QF-101. Mesurer ACK durable pré-send et attente de lease dans QF-084 sans double compte ; no sync fsync on decision loop. Les benchmarks ne passent pas d'ordres, importent les preuves du pilot canonique approuvé. Voir [research](research/README.md) et [quantitative validation](research/quantitative-validation/README.md).
