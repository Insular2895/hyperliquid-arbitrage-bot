# NAP — Rust adapter parity, precision, signing and execution

M0, candidate only. [NautilusTrader](https://github.com/nautechsystems/nautilus_trader/tree/develop/crates/adapters/hyperliquid), inspected source tree 5fee30b05c2407882806470aa00aed9617c5caab; [official Rust SDK](https://github.com/hyperliquid-dex/hyperliquid-rust-sdk), tree fafdbc2e3e5cc0bf1bda31dc49e2b0317bf6233c (Cargo.toml 0.6.0 MIT at inspected tree). No whole engine. Baseline minimal native adapter, SDK and Nautilus selected components as independent candidates. Rust crate nautilus-hyperliquid has dependencies nautilus-common/core/live/model/network (Cargo.toml); not a standalone lightweight transport by assumption. LGPL-3.0 source header, redistribution/linking/replacement/SBOM review required. MIT SDK not automatically production safe. Preserve proprietary state and core contracts, no second signer/order ledger.

## Source findings and required adaptations

| Source | Finding | Our destination / guard |
|---|---|---|
| Nautilus common/parse.rs 152–293 | normalize_price rounds significant figures nearest before floor; normalize_or_validate_wire_price uses fallback 2 decimals and raw passthrough when cap unknown | PrecisionEngine: directional exact grid; never unknown/default |
| common/parse.rs 709–760 | market order slippage/trigger rounding | reject MARKET/trigger in scope; no derived buffer override |
| common/converters.rs 109+ | absent TIF may become GTC | ExecutionTransport explicit IOC or ALO only |
| signing/nonce.rs 117–253 | in-memory per-signer map, current wall clock, no durable ownership in this component | NonceManager authoritative, durable issuance/lease, clock injection, restart fence; do not use second allocator |
| http/client.rs 766–859 | post_action internally allocates nonce/signs, expires_after None in shown path | Signer/Transport boundary: cannot use as-is if bypasses our nonce, intent audit, expiry; prefer lower-level pure serialization/transport |
| execution.rs 1068–1250 | validates then derives order, cache CLOID, async ws post, ambiguous awaits reconcile | map to five canonical states; durable intent before send, exact actual fills, no unbounded task spawn |
| execution.rs 2322–2478,2629–2818,3517+ | report generation and reconnect | ReconciliationEngine challenger, evidence pagination and real account address, no implicit snapshot authority |
| config.rs 260–335, common/builder_fee.rs 16–120 | normalize_prices true, builder attribution true default, approval uses master key even zero fee; scheduled cancel optional | disable attribution, no implicit approval/fee/withdraw, no master key; disable auto normalized payload and account-wide scheduled cancel unless separately reviewed |
| SDK src/helpers.rs 15+,91 | process-local atomic nonce | same durable owner constraint |
| SDK src/exchange/exchange_client.rs 313–459,465–510,872+ | market helpers and float rounding, bulk_order/submit | avoid market helpers/f64 rounding; exact wire fields, protected limits, explicit IOC/ALO |
| SDK src/info/info_client.rs 133,205,220,235 | subscribe, userFees, spot metadata, fills | data/read-only baseline, verify query scope |
| SDK src/signature/create_signature.rs 8+ | signing reference | vectors vs canonical serialized payload; don't import if bypasses ownership |

## Protective precision contract
Official [tick and lot](https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api/tick-and-lot-size): spot max fractional digits 8-szDecimals and at most 5 significant figures except integer prices. Revalidate exact metadata and rule; no fixed tick universal. Define admissible grid G from official rule/metadata. Buy cap p_max -> largest valid p<=p_max; sell floor p_min -> smallest valid p>=p_min. q_valid=floor(q/lot)*lot <= reserved qty; min notional and balances/fees validated after quantization. Decimal/fixed point, handle magnitude transitions/integer exceptions, no float rounding. Example with sufficient decimals: cap buy 1234.56 -> 1234.5, sell floor 1234.56 ->1234.6; nearest can violate either side. Wire string canonical trailing zero handling; verify exact signed bytes again, no library re-normalization. Unknown metadata => no order. QF-007/008/016 unchanged.
## Execution and nonce boundary
Official [nonce rules](https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api/nonces-and-api-wallets) inspected 10 Dec: highest 100 tracked per signer, timestamp window relative to block (-2d,+1d), API wallet used to sign; account data uses actual master/subaccount address; pruned agent address must not be reused. These are external rules subject to revalidation, not internal SLO. One process/agent owner, non-overlapping durable high-watermark/lease or equivalent crash-safe reservation before issuance, single injected Clock in replay, clock jumps gate, no second SDK allocator. Durable intent + nonce evidence must exist before send; recorder asynchronous fan-out remains nonblocking INV-030; if durability unavailable, no new risk, do not block recovery indefinitely or pretend safe. Restore/reconcile against durable fence and available evidence before readiness; rotate to newly approved agent when uncertain under permitted procedure, never reuse revoked agent. Never retry a signed unknown action blindly; query stable CLOID/OID/fills and reconcile; new action only via existing state machine and fresh validated intent after terminal evidence.
Wire allowlist: spot asset IDs verified, limit IOC or ALO only, exact price/size/cloid/account/nonce/domain, no builder field by default, no MARKET/GTC/trigger/perp/outcome, no automatic approval/transfer. ALO mapping explicitly tested, IOC not emulated. HTTP vs WS post compare one path per intent, no racing same order. Distinguish definitely NOT_SENT vs venue reject with evidence vs ambiguous. ACK is not fill, cancel sent not canceled, batch not atomic. All observed fills/fees/asset deltas into canonical ledger, dedupe and actual qty for next leg. Builder fee if present unexpected -> risk/reconcile, not subtract twice if already in fee field.
## Published benchmark (not our data)
[Nautilus BENCHMARKS.md](https://github.com/nautechsystems/nautilus_trader/blob/develop/crates/adapters/hyperliquid/benches/BENCHMARKS.md): measured 2026-10-19 Threadripper 9980X Linux, rustc 1.99, release LTO, 100 Criterion samples, 3s warmup/5s measurement, median of three session means (NOT p50 of orders). Inbound book_deltas 5.33 us; book_depth 5.58 us; limit submit local pipeline 47.6 us; sign_l1_action 48.1 us; msgpack 186 ns. Excludes real network/matching, different fixture/CPU; don't add or compare with whole-route tick-to-trade numbers. Dispatch variability author flags. Re-run comparable harness on target Mac research and production Linux VPS separately.
## Comparison
NAP-A exact parse/price/size + official signing vectors; compare bytes, cap, fees. NAP-B local mocks same payloads: decode/book, serialization/sign and transport enqueue latency distributions, alloc/CPU/RSS, build/dependency surface and maintenance effort. NAP-C fault injection with canonical ledger/clock: lost response, partial fill, cancel race, duplicate/reorder, reboot/pagination, rate limits, key/env and stale metadata. NAP-D shadow queries and signing with test fixtures/no live credentials/no submit. Micro-live only after existing M3/M4 gates and explicit owner approval, not part of this benchmark. Per component KEEP if parity plus meaningful lower cost/latency/complexity, never at expense of safety or closed Docker rights.
## Tests (not run)
- NAP-01 directional cap example plus significant digit boundaries/integer exception.
- NAP-02 qty down, min notional after rounding, fee asset/reserve.
- NAP-03 missing decimals/tick/instrument => reject (no 2 decimal fallback).
- NAP-04 wire string trailing zero/signature exact golden vectors, test/main domain.
- NAP-05 only spot IOC/ALO explicit; reject MARKET/GTC/perp/outcome/trigger.
- NAP-06 builder attribution absent, unexpected builder fee caught, no master approval.
- NAP-07 nonce concurrent single owner, crash/restart durable fence, clock rollback.
- NAP-08 second process/signer collision, revoked agent reuse denied.
- NAP-09 one transport intent; lost response => UNKNOWN, no blind resubmit.
- NAP-10 partial fill and next leg exact qty, duplicate dedupe.
- NAP-11 cancel race/reservations held until terminal evidence.
- NAP-12 reconnect reports pages, actual account address vs agent, late fills/account mismatch.
- NAP-13 rate-limit/malformed response, backoff safe, no unbounded pending tasks.
- NAP-14 SBOM/license/release, build on target, performance parity and no unexpected runtime network.
