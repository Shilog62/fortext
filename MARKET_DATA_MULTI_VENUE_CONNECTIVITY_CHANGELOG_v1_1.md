# MARKET_DATA_MULTI_VENUE_CONNECTIVITY_CHANGELOG_v1_1

- Document ID: MDVC-001-CL
- Based on: `MARKET_DATA_MULTI_VENUE_CONNECTIVITY_DESIGN_v1_0.md` (2026-11-26)
- Revised document: `MARKET_DATA_MULTI_VENUE_CONNECTIVITY_DESIGN_v1_1.md` (2026-12-20)
- Change type: design-document revision only. No code changes. No change to Phase 1-A/B handoff v11.4.3 JSON Schema, SQL, Event Ledger, or Hash contracts.

## Summary

v1.1 resolves ambiguities identified in the v1.0 revision instruction. All changes are additive or clarifying; the existing chapter structure, terminology, technology selection (§3.3), and the initial scope (bitFlyer BTC_JPY Spot Public API only) are preserved. No Private API, order, withdrawal, or live-trading functionality was added.

## Changes by section

### Header / §0
- Version updated 1.0 → 1.1; revision date recorded.
- Added §0.1 "v1.1 revision scope": states that v1.1 is design-only, lists what is not changed, and requires any future schema impact of v1.1 additions to go through a separate versioned schema-change review against v11.4.3.
- Added explicit note that the 5 referenced documents (handoff v11.4.3, PROJECT_ARCHITECTURE_BASELINE_v1_0.md, MULTI_ASSET_ARCHITECTURE_ADDENDUM_v2.md, PHASE1_TRANSPARENCY_GUI_DESIGN_ADDENDUM_v1.md, TRANSPARENCY_GUI_DETAILED_DESIGN_v1_0.md) were NOT provided at v1.1 authoring time; compatibility verification is therefore incomplete and must be done before implementation.

### §2.6 (new) — Quality state management scope and propagation
- Defines five separately managed state levels: Event / Feed / Instrument / Provider / Consumer Eligibility.
- Propagation rules: a single feed's anomaly does not propagate to unrelated feeds/instruments; provider-wide issues affect only declared dependent feeds; shared-infrastructure failures (Ledger, Clock, Storage, FX conversion) DO propagate fail-closed to dependents.
- Consumer eligibility is never derived automatically from these levels.

### §12.6 (new) — Provider failover conditions, prohibitions, traceability
- Four preconditions for provider switching (preapproved mapping; verified same instrument/market type/settlement/price semantics; freshness + entitlement verified; audit-trail record).
- Prohibitions: no mixing of different instruments, market types, settlements, or price semantics into one series; no silent/automatic fallback; no treating unverified data as continuous.
- Required traceability across a switch: before/after source IDs, switch time (received_at based), mapping versions, quality states, gap interval.
- If conditions are not met: stop the affected use (eligibility = not permitted, recorded).

### §13.5 (new) — Consumer-specific order book use restrictions
- Per-consumer permitted/prohibited matrix for books in `BOOK_CONTINUITY_UNVERIFIED` (GUI, Research, Backtest, Risk Valuation, Executable Estimate, Live).
- Reconnect alone does not restore book completeness; `VALIDATED` promotion requires provider-side continuity evidence; no automatic promotion.
- Every book provision to a consumer carries an eligibility decision record.

### §15.4 (revised) — Data quality and consumer eligibility separated
- Rewritten to state explicitly that quality assessment and per-use eligibility are separate concepts; quality state alone must not auto-decide eligibility.
- §15.4.1: eight consumers distinguished, adding Paper Trading (new vs v1.0's 7-row table).
- §15.4.2: v1.0 minimum-policy table preserved verbatim; Paper Trading row added (same gates as Strategy Signal + paper-only approval record, per §26 Stage F).
- §15.4.3: eligibility decision record fields (ID, consumer, target, referenced quality state/flags, policy version, reason, decided_at, role-based owner); append-only revocation/re-permission.
- §15.4.4: no automatic derivation; missing evidence → not permitted (fail-closed); Live never inferred from quality alone (retained from v1.0).

### §17.5 (new) — Storage durability and recovery protocol
- Storage relationship diagram: Raw Archive → Event Ledger → Normalized Parquet → Read Models/Projections; explicitly no cross-store atomic transaction assumption; consistency asserted only via manifests/hashes/watermarks.
- §17.5.1 success conditions per layer (raw hash+manifest; ledger commit; parquet footer+manifest; projection watermark).
- §17.5.2 mid-write process stop; incomplete detection at restart; idempotent reprocessing.
- §17.5.3 Raw↔Ledger integrity checks (orphan/missing raw_ingest_id).
- §17.5.4 Parquet incomplete-write detection; unavailable partitions rebuilt, no partial visibility.
- §17.5.5 Projection rebuild from declared versions; no intermediate-state publication; fail-closed while rebuilding.
- §17.5.6 Idempotent reprocessing; no rewriting of existing records/exported evidence.
- §17.5.7 Hash/manifest verification at restart and periodically; mismatches quarantined.
- §17.5.8 Disk-full behavior: no unbounded consumption, fail-closed dependents, no automatic deletion of existing artifacts, no restart without recovery evidence.

### §18.2.1 (new) — Queue overflow and backpressure rules
- Explicit configurable and observable queue limits (values must be measurement-based, §27 item 5; no arbitrary numbers invented).
- Utilization monitoring per feed/stage surfaced to GUI/Operations.
- Overflow handling: never silently drop critical data; incident record + feed DEGRADED/INVALID + gap record; optional-data drops only under an explicit versioned policy with recorded counts.
- Data-loss detection by ingress-vs-persisted count/range comparison.
- Per-feed isolation of overflow.
- Backpressure by bounded slowdown of upstream subscription/polling, not unbounded buffering.
- Refetch/rebuildability evaluation within provider retention (§9.4, §20); otherwise UNRECOVERABLE_GAP.
- Persistence-latency detection (received_at → raw persist); threshold to be decided after measurement.

### §24.7 (extended) — Additional fault-injection acceptance criteria
Added: forced process stop after raw save (pre/post manifest commit); forced stop after ledger save (pre/post commit); mid-Parquet-write stop; strengthened Disk Full (fail-closed + no auto-delete verification); Queue Overflow on required streams; provider disconnect/reconnect (no LIVE restore from reconnect alone); clock skew; duplicate ID payload conflict; provider failover (incl. unmet-condition stop); Unknown Capability (UNKNOWN ≠ SUPPORTED); consumer-eligibility false-permission prevention (esp. Live).
Note: Disk Full, clock skew, and queue overflow already existed in v1.0 §24.3/§24.7; v1.1 makes them explicit acceptance items with the new verification points above.

### §24.8 (new) — Property-based and replay testing scope
- Hypothesis property-based scope: idempotent normalize/parse, dedupe properties, unit/precision preservation, order-book sort invariants (raw order preserved), gap-detection soundness, eligibility non-auto-rewrite.
- Replay scope: raw-artifact replay reproducibility; crash-recovery scenarios; reconnect/gap scenarios; backfill/retention boundary scenarios.
- Both applied at integration level as acceptance criteria, not only unit tests.

### §25 (extended) — Acceptance criteria items 21–24
- 21: storage recovery tested for every layer.
- 22: eligibility decisions recorded append-only; no derivation from quality alone.
- 23: queue overflow/backpressure tested incl. data-loss detection.
- 24: v1.1 fault-injection list and §24.8 testing scope satisfied.

### §27.1 (new) — Decision timing classification of the 15 open decisions
Each of the 15 v1.0 open decisions classified into: decide-before-initial-implementation / decide-before-Stage-B/C / decide-before-adding-providers / decide-before-equities-FX / decide-before-Backtest-requirements. For each: decision owner (role placeholder — product/system name still undecided), required evidence, and safe behavior while undecided. No numeric thresholds were invented.

## Explicitly NOT changed

- §1–§14 except the additive subsections above (objectives, non-goals, principles, architecture, entity model, taxonomy, envelopes, timestamp semantics, bitFlyer adapter facts, adapter contracts, mapping, collection strategy, book reconstruction core rules).
- §16 (dedup/idempotency/corrections) — unchanged; referenced by §17.5.
- §19–§23 (connection state machine, backfill, multi-venue policy, price comparison, monitoring) — unchanged except cross-references.
- §26 implementation sequence stages — unchanged (Stage labels referenced by §27.1).
- §28 official source references — unchanged; note that documentation must still be re-checked before adapter work.
- Appendices A and B — unchanged.
- All Phase 1-A/B v11.4.3 JSON Schema, SQL, Event Ledger, Hash contract references — unchanged.
- Initial scope: bitFlyer BTC_JPY Spot Public API only. No Private/order/withdrawal/live-trading additions.

## Known limitations of this revision

1. The 5 referenced baseline/addendum documents were not available; schema/SQL/Ledger/Hash compatibility of every v1.1 addition is therefore UNVERIFIED and must be confirmed before implementation (see REVIEW_REPORT v1.1).
2. All 15 open decisions remain open; v1.1 classifies timing and safe defaults but does not resolve them.
3. No thresholds, queue sizes, retention periods, or tolerances were assigned; these require measurement-based decisions per §27.1.
