# Phase 1 Readiness — Domain Types / Schemas

`DOCUMENTATION STATUS: PREPARED — PHASE 1 NOT AUTHORIZED — NO CODE CREATED`

## 1. Scope and authority

Phase 1 is the existing **Domain Types / Schemas** phase in the
[Technical Implementation Roadmap](docs_v2/17_IMPLEMENTATION_ROADMAP.md#8-phase-1--domain-types--schemas).
This document prepares its future authorized implementation; it does not approve the documentation,
perform the `docs_v2 -> docs` switchover, create a branch, develop code or authorize Phase 1.

The exact possible scope is already bounded by the
[Authorization Checklist](docs_v2/_review/19_IMPLEMENTATION_AUTHORIZATION_CHECKLIST.md#phase-1-exact-authorized-scope):
strong domain/evidence identifiers; typed price, quantity, notional and time units; event
envelopes; schema/snapshot versions; deterministic ordering foundations; `Clock`; `RngProvider`;
`RunManifest` foundations; serialization/compatibility; and unit/property/misuse tests.

Explicitly excluded: network/adapters, Hyperliquid parsing, books, formulas, opportunity, strategy,
Risk behavior, reservations, execution/signing/effects, capital, deployment, Phase 2+, Shadow,
Micro-live, Live, maker modes, Bridge, scaling and Research runtime.

## 2. Contract inventory

| Need | Source and purpose |
|---|---|
| Architecture and ownership | [Master Architecture](docs_v2/00_MASTER_ARCHITECTURE.md); no type creates a second state owner |
| Canonical schemas/order/provenance | [Data Contracts](docs_v2/11_DATA_CONTRACTS.md), [Data deep specs](docs_v2/deep-specs/data/README.md) |
| Units and numeric domains | [Formula Book](docs_v2/04_FORMULA_BOOK.md), [global unit matrix](docs_v2/_analysis/pass11_formula_book/GLOBAL_UNIT_AND_DIMENSION_MATRIX.md) |
| Events/commands/effects | [Event ownership matrix](docs_v2/_analysis/pass13_master_architecture/EVENT_AND_COMMAND_OWNERSHIP_MATRIX.md) |
| Interfaces and versions | [Domain Interface Catalog](docs_v2/_analysis/pass13_master_architecture/DOMAIN_INTERFACE_CATALOG.md), [type/schema consistency](docs_v2/_analysis/pass14_cross_domain_consistency/TYPE_AND_SCHEMA_CONSISTENCY_MATRIX.md) |
| Clock/RNG/manifest/Replay constraints | [Recorder/Replay](docs_v2/12_RECORDER_AND_REPLAY.md), [Replay deep specs](docs_v2/deep-specs/recorder-replay/README.md) |
| Phase dependency and DoD | [Phase dependency matrix](docs_v2/_analysis/pass12_build_validate_scale/TECHNICAL_PHASE_DEPENDENCY_MATRIX.md), [DoD matrix](docs_v2/_analysis/pass12_build_validate_scale/TECHNICAL_PHASE_DOD_MATRIX.md) |
| Validation and authorization | [Validation Matrix](docs_v2/16_VALIDATION_MATRIX.md), [Authorization Checklist](docs_v2/_review/19_IMPLEMENTATION_AUTHORIZATION_CHECKLIST.md) |

The 110 `QF-*` equations are not implemented in Phase 1. Their notation and units constrain types;
they remain owned by the Formula Book. Applicable architectural invariants principally include
single ownership, typed units, explicit versions/provenance, deterministic inputs and absence of
hidden time/randomness; resolve exact `SI-*` from the current candidate before authorization rather
than freezing a duplicated list here.

## 3. Preconditions and dependencies

Phase 1 has no prior technical phase, but entry requires all of the following:

1. A human-approved exact documentation candidate and completed accepted switchover, as required by
   the current sequential gates.
2. A non-stale Phase-1 AuthorizationRecord bound to the accepted commit/tree, exact included and
   excluded scope, applicable SI set/hash, stop conditions and exit evidence.
3. Resolved source precedence for the implementation snapshot.
4. No Phase-1-consuming contract conflict that would force semantic invention.
5. Named reviewers for Data/schema, Formula/unit, architecture/ownership and validation evidence.
6. Agreed repository/toolchain locations as implementation choices, without changing semantics.

Open later-phase items such as ARCH-011, physical Recorder durability, Risk action mapping,
Reservation schema, maker policy, q calibration and Hyperliquid transport facts do not block Phase
1 unless the future design makes Phase 1 consume them. Phase 1 must not encode a choice for them.

## 4. Expected interfaces and types

These are contract categories, not invented Rust function or file names:

| Category | Expected contract |
|---|---|
| Strong IDs | Venue, asset, market, route, execution, order, fill, evidence/run/dataset and other canonical identities cannot be interchanged accidentally; identity provenance/version is explicit where required. |
| Typed units | Price, base/quote quantity, notional, fee/economic amounts and time domains cannot cross without explicit conversion; overflow/non-finite/invalid-domain behavior is typed. |
| Event envelope | Carries identity, source/provenance, schema version, event/capture time domains and payload classification without granting reducer ownership. |
| Versions | Schema, snapshot and dependency versions are explicit, comparable only under their contract and serializable; no ambient “latest” becomes evidence. |
| Ordering foundations | Deterministic canonical comparison/ordering helpers exist without inventing ARCH-016's unresolved pre-`recorder_seq` arbitration policy. |
| `Clock` | Time is dependency-injected; wall time cannot silently determine canonical Replay semantics. |
| `RngProvider` | Randomness is injected/seeded and attributable; no ambient random source. |
| `RunManifest` foundation | Declares input/config/schema/formula/model/artifact/seed identities needed by later Replay; Phase 1 supplies foundations, not later runtime behavior. |
| Serialization | Round-trip, explicit version compatibility, unknown/invalid field handling and deterministic canonical representation where required. |

State effect: these foundations define types and evidence envelopes only. They do not own Book,
Inventory, Risk, Execution, Account, Reservation, Recorder or Accounting state.

## 5. Applicable scenarios and test design

Existing scenario IDs remain in the single
[scenario catalogue](docs_v2/CANONICAL_SOURCE_INDEX.md#6-scenario-catalogue). Phase-1 preparation
principally routes to:

| Scenario / family | Phase-1 assertion | Current status |
|---|---|---|
| `A-01` | invalid typed input cannot mutate critical state | `SPECIFIED` |
| `A-02` | types/interfaces do not create competing state writers | `SPECIFIED` |
| `A-07` | incompatible versions are rejected or explicitly revalidated | `SPECIFIED` |
| `A-09` | equivalent declared inputs can support same semantics in isolated Replay | `SPECIFIED` |
| `A-22` | implementation contradicting a canonical contract is nonconforming | `SPECIFIED` |
| `FUNC-002/003` | owner/version misuse is rejected | `SPECIFIED` |
| `FUNC-025` | explicit timers/declared inputs support deterministic scheduling | `SPECIFIED` |
| `RAW-ORDER-01/04/06` | assigned identity/order foundations remain stable; unresolved pre-assignment policy is not invented | `SPECIFIED` |
| `REPLAY-ISO-01..04` | identities/manifests permit isolated runs without Live mutation/effects | `SPECIFIED` |

No scenario is `PASS`; no Phase-1 implementation or runtime test exists in this preparation.

### Required test families

- Unit: valid/invalid constructors, equality/order/hash boundaries, conversions, version comparison.
- Compile-time or misuse fixtures: domain ID/unit mixing must fail or require explicit conversion.
- Property: serialization round-trip, deterministic canonical ordering, arithmetic boundary and
  version compatibility properties.
- Golden fixtures: stable representative envelopes/manifests and compatibility vectors approved by
  Data/Validation owners; exact bytes only where the canonical serialization contract requires it.
- Negative/fuzz: unknown fields/versions, malformed identity, overflow, invalid numeric/time domain,
  hidden clock/randomness and non-deterministic representation.
- Integration/contract: event/interface envelopes preserve ownership, provenance and dependency
  versions across module boundaries without implementing consumers.

Fixtures must be derived and reviewed during authorized work. This document does not fabricate
golden bytes, integer widths, codecs or compatibility policy.

## 6. Required work and artifacts

When authorized, implement only the categories in §4 and their tests. Expected outputs are:

- versioned domain/schema API and compatibility policy implementation;
- deterministic test fixtures and misuse/property suite;
- machine-readable test results bound to exact commit/toolchain/config;
- a domain-contract and M1 evidence report listing deviations and unresolved choices;
- traceability from each implemented type/interface to its authority and tests;
- reviewer disposition for Data/schema, units, determinism and compatibility.

Implementation choices such as integer width, codec, crate/module layout and algorithms remain open
unless an owning contract already fixes them. Choose them only inside the future authorization and
record rationale/parity/compatibility impact; do not turn them into economic rules.

## 7. Definition of Done

Phase 1 technical exit requires evidence that:

- strong IDs and typed units cannot be accidentally mixed;
- declared conversions preserve units, sign and boundary rules;
- schemas round-trip and compatibility/version behavior is explicit;
- invalid/incompatible/unknown/overflow inputs fail with typed outcomes;
- ordering helpers are deterministic without selecting an unresolved ingress policy;
- `Clock` and `RngProvider` eliminate hidden ambient time/randomness from tested paths;
- `RunManifest` foundations retain required provenance/version/seed identities;
- property, unit, misuse, compatibility and required golden tests actually pass;
- no out-of-scope network, formula, Risk, execution, capital or activation behavior was introduced;
- the versioned M1 evidence report is accepted by the Phase-1 exit reviewer.

Technical exit does not itself set maturity beyond the accepted evidence, authorize Phase 2, or
authorize capital. Phase 2 requires a separate exact-scope authorization after Gate F review.

## 8. Failure and stop conditions

Stop on ambiguous unit/identity semantics, incompatible schema authorities, uncertain ownership,
hidden time/randomness, non-deterministic serialization/order, failed critical test, need to alter a
QF/SI/frozen schema semantically, or scope expansion into Phase 2+. Record the exact conflict,
smallest blocked subset, safe fallback and owner/decision required.

Known risks include premature encoding of unresolved ARCH-016 ordering, over-general identifiers,
accidental use of floats/strings/ambient time as domain truth, version compatibility that accepts
stale dependencies, golden fixtures not tied to authority and helper APIs that leak future phase
behavior.

## 9. Expected acceptance report

The future report must contain exact commit/tree/branch and authorization ID; files and public
interfaces changed; contract/QF-unit/SI/ARCH/scenario traceability; toolchain/config; all commands
and results; property seeds and fixtures; compatibility matrix; static/lint/security checks;
deviations; `NOT_RUN` items; residual risks; reviewer decisions; technical exit disposition;
maturity disposition; and explicit `PHASE2_NOT_AUTHORIZED` next gate.

## 10. Current readiness disposition

| Dimension | Status |
|---|---|
| Documentary Phase-1 scope | prepared and traceable |
| Implementation code/tests | absent; intentionally not created |
| Documentation approval/switchover | pending/not available |
| Phase-1 AuthorizationRecord | not available |
| Phase-1 implementation | `NOT_AUTHORIZED` |
| Phase-1 evidence/maturity | `NOT_STARTED`; no M1 claim |
| Phase-2 authorization | not available |
