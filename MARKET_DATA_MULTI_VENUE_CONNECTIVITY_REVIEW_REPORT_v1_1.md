# MARKET_DATA_MULTI_VENUE_CONNECTIVITY_REVIEW_REPORT_v1_1

- Date: 2026-12-20
- Inputs reviewed: `MARKET_DATA_MULTI_VENUE_CONNECTIVITY_DESIGN_v1_0.md` (found at C:\Users\asaka\Downloads\, 64,449 bytes, 1,568 lines, last modified 2026-12-20 01:23 JST)
- Deliverables produced (in D:\proram\auto-trader\):
  1. `MARKET_DATA_MULTI_VENUE_CONNECTIVITY_DESIGN_v1_1.md`
  2. `MARKET_DATA_MULTI_VENUE_CONNECTIVITY_CHANGELOG_v1_1.md`
  3. this report
- Nature of work: design-document revision only. No code was changed.

---

## 1. Compatibility check against referenced documents — NOT COMPLETED

The revision instruction requires verification against:

1. Phase 1-A/B coding handoff v11.4.3
2. `PROJECT_ARCHITECTURE_BASELINE_v1_0.md`
3. `MULTI_ASSET_ARCHITECTURE_ADDENDUM_v2.md`
4. `PHASE1_TRANSPARENCY_GUI_DESIGN_ADDENDUM_v1.md`
5. `TRANSPARENCY_GUI_DETAILED_DESIGN_v1_0.md`

**Search result:** a filesystem search over Downloads, Documents and Desktop found none of these five documents (nor any file matching "handoff", "baseline", "addendum", "transparency", or "v11.4" other than an unrelated CHANGELOG.md inside tab-tree-v0.6.3).

**Consequence:** v1.1 CANNOT be reported as verified against the existing contracts. All v1.1 additions that could eventually touch schemas, SQL, the Event Ledger, or hash contracts are marked in the design as requiring a separate versioned schema-change review before implementation. This is recorded in §0.1 of the v1.1 document and must be re-checked by whoever has access to the Phase 1-A/B repository.

**Action required before implementation:** obtain the five documents, diff §7 (normalized envelope), §15.4 (eligibility records), §17.5 (storage manifests/recovery), §18.2.1 (queue incidents) and §24/§25 (test/acceptance additions) against the actual v11.4.3 contracts.

## 2. Impact list on existing Schema / SQL / Event Ledger / Hash contracts

v1.1 changes none of these contracts. Potential future impacts, to be reviewed separately:

| Area | v1.1 addition | Possible contract impact | Status |
|---|---|---|---|
| Eligibility decisions | §15.4.3 decision records (ID, consumer, target, policy version, reason, decided_at, owner) | New record type; would need new schema + possibly new SQLite table/migration | UNVERIFIED — review required; no table added by this revision |
| Storage recovery | §17.5 manifests, incomplete markers, watermark checks | May require manifest metadata fields or new bookkeeping tables | UNVERIFIED — review required |
| Queue incidents | §18.2.1 overflow/delay incident records, utilization metrics | New incident/metric records; §23.1 already lists queue depth and drop counts, so mostly surfacing existing metrics | Partially covered by existing §23.1; incident record type unverified |
| Provider failover | §12.6 switch audit trail | New audit record type | UNVERIFIED — review required |
| Event Ledger | none | v1.1 explicitly does not alter append-only ledger behavior; §17.5.3 reads existing ledger references only | No change |
| Hash contracts | none | §17.5.7 verifies existing raw/manifest hashes; no new hash scheme introduced | No change |
| Normalized envelope | none | §7 logical model untouched; v1.1 adds no fields to it | No change |

No compatibility conflict was found or invented; every uncertain item is reported above rather than resolved by unilateral change, per the instruction.

## 3. Chapters modified

- Header block (version/date)
- §0 + new §0.1 (revision scope; missing-reference warning)
- New §2.6 (quality state scope and propagation)
- New §12.6 (provider failover conditions/prohibitions/traceability)
- New §13.5 (order book consumer restrictions)
- Revised §15.4 (quality vs eligibility separation; 8 consumers incl. Paper Trading; decision records; no auto-derivation)
- New §17.5 (storage durability and recovery protocol, 8 subsections)
- New §18.2.1 (queue overflow and backpressure rules)
- Extended §24.7 (11 additional fault-injection acceptance items; 3 pre-existing items strengthened)
- New §24.8 (property-based and replay testing scope)
- Extended §25 (acceptance criteria 21–24)
- New §27.1 (timing classification, owners, evidence, safe defaults for all 15 open decisions)

## 4. Specifications added (summary)

1. Consumer eligibility as an independent, recorded concept with 8 named consumers and append-only decision records (reason, policy version, decision time).
2. Five-level quality state separation with explicit propagation rules (feed-local isolation; shared-infra fail-closed propagation).
3. Full storage recovery protocol without cross-store atomicity assumptions: success conditions, crash points, incomplete-write detection, Raw↔Ledger integrity, Parquet footer/manifest checks, projection rebuild, idempotent reprocessing, disk-full behavior.
4. Order book use-restriction matrix per consumer; reconnect never equals completeness recovery.
5. Provider failover preconditions, mixing prohibitions, and before/after traceability requirements.
6. Queue limit/monitoring/overflow/backpressure/data-loss-detection/refetchability/persistence-latency rules.
7. Expanded fault-injection acceptance list and explicit Hypothesis/Replay testing scope.
8. Timing classification of all 15 open decisions with role-based owners, evidence requirements, and fail-safe defaults.

## 5. Specifications NOT changed

- All v1.0 core design: objectives/non-goals (§1), principles (§2.1–2.5), architecture (§3), entity model (§4), data taxonomy (§5), envelopes (§6–§7), timestamp/clock semantics (§8), bitFlyer adapter facts (§9), adapter contracts (§10), mapping (§11), collection strategy (§12.1–12.5), book reconstruction core (§13.1–13.4), candles (§14), quality model core (§15.1–15.3, 15.5), dedup/idempotency (§16), storage layers (§17.1–17.4), rate governance core (§18.1, 18.3), connection states (§19), backfill (§20), multi-venue policy (§21), price comparison/FX (§22), monitoring (§23), test strategy core (§24.1–24.6), implementation stages (§26), source references (§28), Appendices A–B.
- Initial scope remains bitFlyer BTC_JPY Spot Public API only. No Private/order/withdrawal/live features added.
- Phase 1-A/B v11.4.3 contracts untouched.

## 6. Unresolved items (must not be hidden)

1. **Reference documents unavailable** — compatibility with v11.4.3 and the four other documents is unverified (Section 1 above). This is the single most important outstanding item.
2. All 15 open decisions remain open; §27.1 only classifies timing and safe defaults.
3. No numeric thresholds exist anywhere in v1.1 (freshness, queue sizes, retention, skew tolerance, backfill overlap, persistence-latency limit). They require measurement-based decisions; inventing them was prohibited and was not done.
4. Eligibility decision owners are role placeholders because the product/system name is still undecided (v1.0 header).
5. §24.7 additions assume fault-injection harness capabilities (process kill, disk-full simulation) that may need tooling decisions at implementation time.

## 7. Impact on initial implementation scope

None. v1.1 adds no new collection targets, endpoints, or data types. Stage A work (preserve/validate bitFlyer Public foundation) is unaffected. Stage B/C planning now has clearer entry criteria (§27.1 classifications), but no scope expansion.

## 8. New design decisions this revision makes necessary

- Format and storage location of eligibility decision records (pending v11.4.3 review).
- Storage manifest schema extension for incomplete-write markers and watermarks (pending review).
- Queue incident record format.
- Failover audit-trail record format.
- Persistence-latency and queue-utilization alert thresholds (measurement-based).

## 9. Decisions left to the implementation owner

- The 15 §27 items (with their now-explicit timing categories, owner roles, evidence requirements, and safe undecided-behaviors).
- All threshold values (freshness, queue limits, retention, rotation sizes, skew tolerance, backfill overlap).
- Whether the eligibility/storage/failover record types can be expressed within existing v11.4.3 contracts or require versioned schema changes.
- Fault-injection harness tooling choices.

## 10. Verification performed during this revision

- Full read of v1.0 (1,568 lines) before any edit.
- v1.1 built by copying v1.0 and applying 17 targeted additive/clarifying edits; no section was deleted or renumbered.
- Post-edit scan for stray non-Japanese characters (three typos found and fixed; final scan clean).
- Filesystem searches for the five reference documents (negative result reported in Section 1).
