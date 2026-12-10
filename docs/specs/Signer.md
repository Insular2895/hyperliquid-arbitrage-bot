# Signer

## Purpose

Signer des intents normalisés avec le secret client isolé.
## Responsibilities

Canonical payload, domain separation, key access and zeroization best effort.
## Non-responsibilities

Ne choisit pas ordre/nonce et ne logge jamais le secret.
## Inputs

Normalized order/action, nonce, account/domain.
## Outputs

Signed payload or typed secure failure.
## Dependencies

Pure signing consumes nonce value/evidence from NonceManager, protected normalized action from PrecisionEngine, secret handle from Deployment. No allocator, no call back into nonce/reconciliation/transport.
## State

Key handle minimal; no secret serialization.
## Algorithms / formulas

Official signing specification revalidated/versioned.

### Contrat challenger 2026-12-10
Comparer Nautilus signing/signers.rs et SDK signature/create_signature.rs derrière notre nonce owner, vectors officiels, exact bytes/domain/nonce/CLOID/price/size. Aucun re-rounding/builder/approval/transfer/master key/market helper. Une signature de test utilise uniquement une clé fixture isolée ; en M3 pas de clé live pour challenger. Les bytes signés sont validés et l'intent durable armé avant émission. Allowlist spot IOC/ALO/cancel autorisé. Fixtures keys jetables offline. Si le candidat impose son propre nonce ou signature autoritaire, reject/adapt. Mesurer serialization et signature séparément du réseau.

## Invariants

Exact payload signed; environment/account bound; secrets never persisted/logged.
## Failure modes

Missing/revoked key, wrong domain, memory/log leak, malformed payload.
## Risk interactions

Failure disables submit/new risk; compromise invokes incident runbook.
## Performance requirements

Measured/bounded; no external SaaS call.
## Metrics

Sign latency/errors without sensitive material.
## Persistence

Only audit metadata/fingerprint/version, never key.
## Configuration

Secret path/provider/permissions and environment identity.
## Tests

Official vectors, wrong domain, permissions, redaction, rotation.

NAP-04/05/06/07/14: signing vectors, wire exact, builder absent, domain, nonce, license/CPU. Voir [protocole](../research/nautilus-parity/README.md). Tests non exécutés.

## Maturity requirement

M1 vectors/security; M3 shadow; M4 live.
## Open calibrated parameters

Key backend/zeroization implementation and latency budget.
