# PrecisionEngine

## Purpose

Normaliser prix/quantités/notionals selon règles effectives.
## Responsibilities

Quantization, validation, minimums et reason codes.
## Non-responsibilities

Ne choisit ni size économique ni price limit.
## Inputs

Typed amount/price, MarketMetadata version.
## Outputs

Valid normalized values ou rejection.
## Dependencies

MetadataEngine.
## State

Règles effectives par market/version.
## Algorithms / formulas

QF-007/008 et intermediate rounding de QF-016.

### Contrat challenger 2026-12-10
G = prix admis selon official spot 5 chiffres significatifs sauf entier, max 8-szDecimals décimales (revalider). Buy=max{p∈G:p≤cap}; sell=min{p∈G:p≥floor}; qty floor lot. Decimal, integer exception, magnitude transitions, min notional/reservation/fees après quantification. Exemple 1234.56 → buy 1234.5 / sell 1234.6 avec décimales suffisantes. Aucun fallback 2 decimals ni nearest float. Exact wire avant signature/envoi; unknown metadata reject. Nautilus common/parse.rs 185–293 à corriger, pas import direct.

## Invariants

Floor/rounding direction explicite; jamais de dépassement de réserve/limit.
## Failure modes

Overflow, wrong unit, invalid significant digits, below minimum.
## Risk interactions

Normalization failure est hard reject.
## Performance requirements

Déterministe, allocation-free cible si benchmark utile.
## Metrics

Rejects par règle, rounding deltas, latency.
## Persistence

Metadata version et valeurs pré/post dans Decision/Order.
## Configuration

Aucune règle manuelle; source officielle revalidée.
## Tests

Boundaries/property/golden Rust-Python et historical changes.

NAP-01..04: cap directionnel, magnitude/entier, qty, min notional, missing metadata, trailing zeros, vectors. Voir [protocole](../research/nautilus-parity/README.md). Tests non exécutés.

## Maturity requirement

M1 avant NetConvert/order; M2 parity.
## Open calibrated parameters

Aucun threshold stratégique; règles externes à vérifier.
