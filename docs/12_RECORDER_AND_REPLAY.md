# 12 — Recorder and Replay

## Recorder

Le feed fan-out vers BookEngine et une queue bornée non bloquante. Le recorder
écrit localement des chunks append-only; il ne bloque jamais la décision. La
perte/backpressure n'est pas cachée : event/metric/health gate selon priorité.

Priorités en pression : P0 account/orders/fills/inventory/config; P1 fenêtres
autour executions/incidents; P2 opportunities/features; P3 RAW marché général.
P0 n'est jamais sacrifié volontairement. Le Recorder n'est pas la barrière de commit pré-submit. Le journal transactionnel logique du ledger d'exécution existant rend durable l'intention, les réservations et le fence nonce avant émission via worker local asynchrone + ACK ; le Recorder observe les événements sans bloquer. Aucune écriture cloud ni fsync synchrone dans la décision ; l'ACK est une gate de submit, pas une pause du loop. Panne du journal => nouveau risque off, reconcile et procédure de sécurité selon constitution, pas de send sans preuve durable.

## Couches

- RAW original, petits chunks indépendants compressés et checksummés. Conserver les frames `l2Book` et `l2` séparées par session/epoch pendant expériences, même si compact compressé ; aucune décompression destructive de RAW.
- NORMALIZED columnar/Parquet pour research.
- DERIVED versionné : features/routes/opportunities/atlas/models.
- EXECUTIONS/LATENCY/INCIDENTS/GOLDEN permanents selon politique.
- CHECKPOINTS accélèrent le replay mais ne remplacent pas les événements.

Formats ZSTD/Parquet et object storage sont des choix architecturaux; taille de
chunk, horizons et rétention sont `CALIBRATED` après mesure. Écriture cloud
directe depuis hot path interdite. Upload après close/checksum/verify; suppression
locale seulement après preuve d'archive et politique.

## Replay

`ReplayFeed` émet le même `NormalizedEvent` que live dans l'ordre recorder. Modes exact timing, accéléré et contrefactuel utilisent le même core. Les adapters de recherche lisent les exports DERIVED ; jamais un deuxième recorder autoritaire. Le Clock simulé
avance de façon déterministe; RNG/latence/config/model/fidelity viennent du
RunManifest.

## Reconstructibilité

Pour un instant : checkpoint antérieur vérifié + events jusqu'au cutoff. Books,
metadata, fees, account, config et model historiques sont nécessaires. Un gap ou
schema inconnu diminue la data fidelity ou invalide le run; aucune prétention de
replay exact.

## Rétention

R&D collecte largement l'univers pertinent, indépendamment de HOT/WARM/COLD.
Prod garde RAW récent comme buffer, archive/sélectionne les fenêtres utiles et
conserve durablement executions, opportunities, latencies, inventory, incidents,
configs/models et golden datasets. Valeurs de jours/Go dans les sources sont des
exemples, pas des locks.

## Tests

Byte/payload integrity, chunk crash recovery, checksum/event count, gap
detection, queue overload, disk full, cloud outage, determinism same manifest,
live/replay parity, no-lookahead, checkpoint equivalence et parser migration.

## Sources

SRC-003, SRC-005 D4, SRC-001/002 recorder history.

## Comparabilité des feeds et simulateurs

Capturer les deux feeds en lecture seule sur le même hôte/horloge, sources distinctes et mêmes instruments/conditions, respecter limites API. Conserver subscription ACK, snapshot initial, diffs, reconnect/gaps, source depth/granularity, timestamps et arrival order. Distinguer doublons certains et updates de même timestamp légitimes. Checkpoints d'une session ne s'appliquent pas à une autre. Produire hash RAW/état complet par source (reproductibilité), et hash projeté prix/quantité commun (comparaison seulement si instrument, profondeur, granularité, cutoff/alignement identiques). Counts inconnus, provenance et health ne sont pas assimilés à égalité ; NetConvert/routes uniquement sur capacité commune, différences/lag/coverage reportés. First-arrival réservé aux états alignables ; ne pas corriger le replay canonique. HFTBacktest : export par instrument à partir de normalized/RAW, métadonnées/FX/fees, loss flags ; aucune correction des timestamps ne remplace la source ni ne réordonne le replay canonique. Les résultats des 4 campagnes research sont versionnés comme artefacts, pas promus automatiquement.
