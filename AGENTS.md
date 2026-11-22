# AGENTS.md — Hyperliquid Arbitrage Bot

## Project state

This repository specifies a progressively built Hyperliquid spot routing/arbitrage bot. The target
is a modular Rust monolith with separately validated run modes and capabilities. Economic safety,
determinism and evidence take precedence over throughput or convenience.

The current repository is a **documentary review candidate**. Production implementation, Phase 1,
Shadow, Micro-live, Live, capital, deployment and the `docs_v2 -> docs` switchover are not
authorized. A document, diagram, passing static check or phase plan never grants authorization.

## Load authority before work

Start with [Canonical Source Index](docs_v2/CANONICAL_SOURCE_INDEX.md), then load only the owning
contract and required support material:

| Need | Authority / route |
|---|---|
| Architecture, ownership, C0–C5 | [Master Architecture](docs_v2/00_MASTER_ARCHITECTURE.md), [async contract](docs_v2/deep-specs/architecture/14_ASYNC_CONCURRENCY_AND_ORDERED_COMMIT.md) |
| Data, schemas, order | [Data Contracts](docs_v2/11_DATA_CONTRACTS.md) |
| Formulas, units, exact economics | [Formula Book](docs_v2/04_FORMULA_BOOK.md) |
| Graph, routes, NetConvert | [Graph/Routes](docs_v2/03_MARKET_GRAPH_AND_ROUTES.md), [Formula Book](docs_v2/04_FORMULA_BOOK.md) |
| Simulator and models | [Simulator](docs_v2/07_COUNTERFACTUAL_SIMULATOR.md), [Participants](docs_v2/06_MARKET_PARTICIPANTS.md) |
| Inventory, Sizing, Portfolio, Bridge | [Inventory/Capital](docs_v2/08_INVENTORY_AND_CAPITAL.md) |
| Permission and kills | [Risk Constitution](docs_v2/09_RISK_CONSTITUTION.md) |
| Orders, fills, UNKNOWN, Recovery, Reconciliation | [Execution State Machine](docs_v2/10_EXECUTION_STATE_MACHINE.md) |
| Recorder and isolated Replay | [Recorder/Replay](docs_v2/12_RECORDER_AND_REPLAY.md) |
| Validation, maturity, evidence | [Validation Matrix](docs_v2/16_VALIDATION_MATRIX.md) |
| Technical order and evidence journey | [Implementation Roadmap](docs_v2/17_IMPLEMENTATION_ROADMAP.md), [Build/Validate/Scale](docs_v2/19_BUILD_VALIDATE_SCALE_ROADMAP.md) |
| ARCH dispositions | [Prompt 1 matrix](docs_v2/_analysis/f2_final_integration/PROMPT1_GLOBAL_ARCHITECTURE_CORRECTION_REPORT.md#3-arch-disposition-matrix) |
| FOP/FUNC and scenario registers | [Prompt 2](docs_v2/_analysis/f2_final_integration/PROMPT2_FUNCTIONAL_ARCHITECTURE_CORRECTION_REPORT.md), [scenario catalogue](docs_v2/CANONICAL_SOURCE_INDEX.md#6-scenario-catalogue) |
| Open/calibrated/external decisions | [decision catalogue](docs_v2/CANONICAL_SOURCE_INDEX.md#8-decision-and-open-item-catalogue) |
| Authorization status | [Authorization Checklist](docs_v2/_review/19_IMPLEMENTATION_AUTHORIZATION_CHECKLIST.md), [Human Decision Form](docs_v2/_review/21_FINAL_HUMAN_DECISION_FORM.md) |

Atlases and audit reports are navigation/evidence views. They cannot override an owning master.
Legacy `docs/` is comparison-only. If authorities conflict, stop, record both exact paths and use
the approved precedence process; do not choose a preferred semantic rule.

## Non-negotiable development rules

- Every canonical state family has one logical owner and an ordered commit point.
- Workers may calculate immutable proposals; only the named owner may decide and commit.
- Parallel calculation is allowed; decisions are ordered and critical commits are single-writer.
- A result with stale, incompatible or expired dependencies is rejected or explicitly revalidated.
- Predicted fills never become actual balances, inventory, continuation quantities or accounting.
- Uncertain transmission is never blindly retried; it becomes `UNKNOWN` and is reconciled.
- `CancelRequested` is not `Canceled`; only proven observations make terminal facts.
- `UNKNOWN` and its Reservations remain until authoritative reconciliation proves release.
- No balance, L2, Risk or other capacity is reserved twice.
- Fees, slippage, impact, recovery loss or capital flows are never counted twice.
- Formula, model, configuration, schema and capability versions change only explicitly.
- Risk hard gates, Recovery and Reconciliation cannot be bypassed for performance or profit.
- Replay uses the same authoritative semantics in an isolated instance; it never mutates Live state
  or reaches production effects.
- C5 Research is isolated and never a required Live dependency. Optional acceleration must retain
  the portable CPU Rust reference path and prove parity.

## Workflow before any modification

1. Identify the owning module and exact authorized phase/scope.
2. Load its master, deep contract, interfaces, state/event ownership and dependency versions.
3. Resolve applicable `FOP-*`, `QF-*`, `SI-*`, `ARCH-*` and existing scenario IDs.
4. Check open decisions, calibrations, external facts and upstream maturity.
5. Confirm an exact, non-stale AuthorizationRecord; absence means stop.
6. State the proposed change, semantic class, affected consumers and required evidence.
7. Modify only the authorized scope; preserve unrelated work and historical conclusions.
8. Run the applicable tests and static checks; retain command, inputs, output and versions.
9. Compare contract -> interface -> behavior -> test -> evidence.
10. Report and stop at the current gate. Never start the next phase automatically.

Use [CODEX_WORKFLOW.md](CODEX_WORKFLOW.md) for the full procedure and
[PHASE_CONTRACT_TEST_MATRIX.md](PHASE_CONTRACT_TEST_MATRIX.md) for traceability.

## Mandatory stop conditions

Stop when authorization is absent/stale, a contract conflict is unresolved, a protected formula or
schema would need unapproved semantic change, the canonical owner is uncertain, a critical test
fails, an economic result is unexplained, a required external fact is stale/unverified, or the
requested change exceeds the authorized phase. Preserve a safe fail-closed fallback and identify
the smallest blocked scope.

## Required final report

Every task reports: files read; files modified; contracts, ARCH and scenarios affected; tests run
with actual results; tests not run and why; deviations introduced/discovered; residual risks;
conformance status; decisions required; and the next gate without crossing it. Use only
`SPECIFIED`, `IMPLEMENTED_NOT_RUN`, `PASS`, `FAIL`, `BLOCKED` or `NOT_APPLICABLE` for test status.
