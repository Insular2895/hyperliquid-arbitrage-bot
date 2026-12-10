# CapabilityRegistry

## Purpose

Empêcher l'activation au-delà de la maturité et des preuves approuvées.
## Responsibilities

Load/verify manifests, resolve dependencies/restrictions and runtime permissions.
## Non-responsibilities

Ne produit pas la preuve et ne remplace pas RiskEngine.
## Inputs

Signed CapabilityManifest, environment, module/model/config versions.
## Outputs

Enabled/observe/disabled capability map with reasons.
## Dependencies

Deployment, all module version registries, RiskEngine.
## State

Approved manifest/version and current environment mapping.
## Algorithms / formulas

Dependency closure and minimum maturity checks.

### Contrat challenger 2026-12-10
Candidate default research/shadow disabled for real decisions. Capability Manifest links comparison_id, version, proof IDs, allowed markets/modes/size/F/P, dependencies maturity, feature availability, risk/owner approval/license, rollback reference. No library-wide promotion; unknown evidence => reject. Rollback closes new risk, retains reservations and existing recovery path, resolves unknown/resting/partial orders and secures exposure, proves quiescence/reconciliation, then activates compatible reviewed target under exclusive ownership and reconciles again before READY. No live switch mid-route or unresolved exposure; emergency only under separately approved safe procedure. l2 feed approval separate from order-count features and maker models. Phase 20 TT and Phase 22 maker pilot use distinct time/size/order-count/market/risk bounded experiment authorization at M3 with hard safety gates; not M4 or ordinary production permission. M4 only from accepted real evidence; scope/expiry/reviewer recorded. Optional candidate failure never withdraws healthy independent baseline capability.

## Invariants

Code presence≠permission; unknown/mismatch fail closed; no environment escalation.
## Failure modes

Tampered/stale manifest, missing evidence/dependency, incompatible version.
## Risk interactions

Provides maximum permission envelope; RiskEngine may further restrict.
## Performance requirements

Precomputed lookup; verification off hot path.
## Metrics

Capabilities/status/rejections/manifest age and mismatches.
## Persistence

Manifest/signature/approvals/change audit.
## Configuration

Environment and trust roots; no self-promotion by live system.
## Tests

Dependency/maturity/version/tamper/environment downgrade cases.

FDO-05/06/12, NAP-14, HBP-12, QVA-05/09: partial evidence cannot promote dependent capability; no blind fallback. Voir [protocole](../research/README.md). Tests non exécutés.

## Maturity requirement

M1 before M3/M4 activation workflows.
## Open calibrated parameters

Approval/signing workflow and evidence retention.

## Scope of decision
Evidence selection KEEP/ADAPT/SKIP/INCONCLUSIVE is not activation. Native baseline passes own gates independently; technical KEEP may reduce development without proving alpha. M4/M5 actual evidence, risk/owner approval and valid manifest remain mandatory. No automatic downgrade from candidate failure to unverified source.
