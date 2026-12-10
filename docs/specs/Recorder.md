# Recorder

## Purpose

Créer une preuve append-only complète sans bloquer le hot path.
## Responsibilities

Priority queues, chunks/manifests/checksums, gaps, retention tags and upload handoff.
## Non-responsibilities

Ne transforme pas RAW et n'écrit pas cloud synchronously.
## Inputs

Raw/normalized/domain/health events.
## Outputs

Durable chunks/manifests and RecorderHealth.
## Dependencies

ClockAndRng, Deployment storage.
## State

Bounded queues, open chunk, sequence, upload/retention status.
## Algorithms / formulas

Append/rotate/checksum/verify; P0→P3 degradation order.

### Contrat challenger 2026-12-10
RAW per source/session/epoch, compression originale, ACK, snapshot/diff, arrival index, local clocks, source ts, parser/metadata versions et explicit gap. P0 et fan-out nonblocking préservés; menace audit bloque nouveau risque. Journal d'exécution séparé logiquement (pas un deuxième ledger/recorder) ; queue bornée et ACK durable sans bloquer le loop. Panne => pas de submit et risk-off ; priorité account/recovery préservée. Paired feeds séparés; DERIVED HBT exports par instrument/version + loss flags; aucun deuxième recorder. Trace raw event→decision→intent→send/fill strict, pas de jointure timestamp seul. Pas de contention benchmark avec live.

## Invariants

P0 protected; loss/backpressure explicit; closed chunks immutable.
## Failure modes

Disk full/slow, queue overflow, corruption, crash, archive outage.
## Risk interactions

Threat to account/audit data disables new risk; lower priorities may degrade.
## Performance requirements

Nonblocking producer; sustained rate and crash-safe writes.
## Metrics

Bytes/events/rates, queue/drop by priority, write/upload/backlog/disk.
## Persistence

Persistence boundary for immutable observation/audit chunks; manifests/checksums/schema versions. Not the durable submit fence. Existing execution ledger owns transaction journal; asynchronous local durable commit ACK required before submit, Recorder observes it. No synchronous disk/cloud on decision loop.
## Configuration

Chunk/retention/watermarks/upload calibrated.
## Tests

Crash/corruption/disk/full/backpressure/restore/checksum/load.

FDO-05/09/11/12, HBP-09/10, QVA-08 : replay order, bytes immuables, gap/pressure, causal trace. Voir [protocole](../research/README.md). Tests non exécutés.

## Maturity requirement

M1 early; soak before M3; prod retention M4.
## Open calibrated parameters

Chunk sizes, queues, watermarks and retention.
