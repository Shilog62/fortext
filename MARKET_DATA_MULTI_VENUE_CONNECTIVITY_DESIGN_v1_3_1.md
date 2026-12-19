# MARKET_DATA_MULTI_VENUE_CONNECTIVITY_DESIGN_v1_3_1

- Document ID: MDVC-001
- Version: 1.3.1
- Status: Design baseline for future implementation and controlled review
- Date: 2026-11-26 (v1.0); revised 2026-12-20 (v1.1); revised 2026-12-20 (v1.2); revised 2026-12-20 (v1.3); revised 2026-12-20 (v1.3.1)
- Scope: Market-data acquisition, source adapters, canonical market-data contracts, quality, recovery, multi-venue expansion
- Initial reference market: bitFlyer BTC_JPY Spot, Public API only
- Product/system name: Not yet decided
- Repository note: `fortext` is the GitHub repository name only; it is not the product or system name.

---

## 0. Document purpose and relationship

本書は、投資システムにおける市場データ取得・正規化・品質管理・複数取引所／複数市場接続の設計基準を定義する。

初期基準はbitFlyer BTC_JPY SpotのPublic Market Dataである。将来、暗号資産の別取引所、株式市場、FX市場、その他のデータプロバイダーを追加しても、各接続先の仕様を無理に一つの形式へ押し込まず、共通の意味モデルと接続先固有Adapterを分離する。

本書は、次の既存資料を置き換えない。

- Phase 1-A/B coding handoff v11.4.3
- `PROJECT_ARCHITECTURE_BASELINE_v1_0.md`
- `MULTI_ASSET_ARCHITECTURE_ADDENDUM_v2.md`
- `PHASE1_TRANSPARENCY_GUI_DESIGN_ADDENDUM_v1.md`
- `TRANSPARENCY_GUI_DETAILED_DESIGN_v1_0.md`

Phase 1-A/B handoff v11.4.3が定義する既存のJSON Schema、SQL、Event Ledger、Hash契約を本書によって変更してはならない。新しいデータ種別やフィールドが必要な場合は、既存契約を確認した上で、別途のversioned schema changeとしてレビューする。

本書は将来設計資料であり、現在進行中のSprint 0およびPhase 1-A/Bの作業範囲を拡張しない。現担当エージェントに追加取引所、Private API、注文、戦略実行、GUI等を先行実装させてはならない。

### 0.1 v1.1 revision scope

v1.1はv1.0に対する設計上の曖昧さ解消であり、設計書のみの修正である（コード変更なし）。v1.1の変更は原則として追加・明確化であり、以下を変更しない。

- Phase 1-A/B handoff v11.4.3が定義するJSON Schema、SQL、Event Ledger、Hash契約
- 既存の章構成・用語・技術選定（§3.3の技術構成を含む）
- 初期対象（bitFlyer BTC_JPY Spot Public API）

v1.1で追加された論理レコード（Consumer Eligibility判定記録、Storage Recovery手順、Queue Overflow記録、Provider Failover記録等）は、実装時にPhase 1-A/B既存契約へ反映する場合、別途のversioned schema changeとしてレビュー必須とする。v1.1本書自体は既存契約の変更を許可しない。

なお、上に列挙した参照資料5件（handoff v11.4.3、`PROJECT_ARCHITECTURE_BASELINE_v1_0.md`、`MULTI_ASSET_ARCHITECTURE_ADDENDUM_v2.md`、`PHASE1_TRANSPARENCY_GUI_DESIGN_ADDENDUM_v1.md`、`TRANSPARENCY_GUI_DETAILED_DESIGN_v1_0.md`）はv1.1作成時点で提供されておらず、本書による整合性確認は未完了である。実装着手前に必ず確認すること（詳細は`MARKET_DATA_MULTI_VENUE_CONNECTIVITY_REVIEW_REPORT_v1_1.md`参照）。

### 0.2 v1.2 revision scope

v1.2はv1.1に対する設計上の曖昧さ・障害時の不整合・受入基準の不足を解消する改訂であり、設計書のみの修正である（コード変更なし）。v1.2の変更範囲:

- §15.4: Eligibility Decision Record（履歴）とCurrent Eligibility（実効判定）の分離、Revocation、判定タイミング、Fail-Closed、必須テストの追加
- §17.5: 各レイヤーの役割、Raw→Ledgerの標準保存順序、障害パターン別復旧（Case A〜E）、冪等性と識別子、Recovery完了条件、必須テストの追加
- §18.2.1以降: REST pollingとWebSocket PushのBackpressure分離、Flow Control未対応時の処理、Incident Record項目、緊急記録領域の定義、必須テストの追加
- §24.8: Determinism / Idempotency / Replay Reproducibilityの分離と必須テストの追加
- §27.1: 初期実装の許可範囲（Level 0 / Level 1 / Level 2）の明記

v1.2でも以下は変更しない:

- Phase 1-A/B handoff v11.4.3のJSON Schema、SQL、Event Ledger、Hash契約（Event Ledgerを別の正本ストアに置き換えない。SQLiteWriteCoordinatorの既存責務も変更しない）
- 既存のEvent Ledgerを正本とする設計
- 既存の章番号・用語・技術選定
- 初期対象（bitFlyer BTC_JPY Spot Public API）。Private API、Account API、注文API、出金API、Live Tradingは追加しない

v1.2で追加・明確化された論理レコード（Current Eligibility評価、Recovery手順、Incident Record、緊急記録等）は、実装時に既存契約へ反映する場合、別途のversioned schema changeとして互換性レビュー必須とする。

参照資料5件はv1.2作成時点でも本地・GitHub（Shilog62/fortext）のいずれにも存在せず未取得である。よって互換性確認は未完了であり、本書は「確認済み」と報告しない（§9・受入基準16に従う。詳細は`MARKET_DATA_MULTI_VENUE_CONNECTIVITY_REVIEW_REPORT_v1_2.md`参照）。

### 0.3 v1.3 revision scope

v1.3はv1.2に対する独立レビュー指摘4項目の修正であり、設計書のみの修正である（コード変更なし）。v1.3の変更範囲:

- §15.4: Consumer別のEligibility失効範囲（品質状態×Consumer別の利用可否）、REVOKED記録の重複生成防止、復旧後の再許可条件の明確化
- §17.5: Raw artifact確定後・Manifest確定前の障害（Case A2）の追加、Filesystem inventoryとManifestの照合、`raw_ingest_id`の生成・再利用・衝突検出規則、Recovery完了条件へのinventory整合性確認の追加
- §18.2: 緊急記録経路の障害独立性（障害ドメインの区別、障害範囲、枯渇時の扱いを未決定事項として管理）
- §24.7 / §24.8 / §25: 上記修正に対応する障害注入・property test・受入基準の追加、横断整合性確認（§15.4・§17.5・§18.2・§24.8）の記録
- §27.1: 緊急記録領域の容量・保護・枯渇時動作を未決定項目として追加（根拠なき数値は置かない）

v1.3でも以下は変更しない:

- Phase 1-A/B handoff v11.4.3のJSON Schema、SQL、Event Ledger、Hash契約（`raw_ingest_id`の生成規則はLedgerの既存Hash契約に影響しない範囲の識別子規則であり、Ledger契約の変更を意味しない）
- SQLiteWriteCoordinatorの既存責務
- 既存の章番号・用語・技術選定
- 初期対象（bitFlyer BTC_JPY Spot Public API）。Private API、注文、出金、Live Tradingは追加しない
- append-only履歴（Eligibility Decision Record、Event Ledger、Gap記録）

参照資料5件はv1.3作成時点でも未取得であり、互換性確認はUNVERIFIEDのまま維持する。詳細は`MARKET_DATA_MULTI_VENUE_CONNECTIVITY_REVIEW_REPORT_v1_3.md`参照。

### 0.4 v1.3.1 revision scope

v1.3.1はv1.3に対する独立レビュー指摘3項目の修正であり、既存設計の修正に限定する（新機能追加・設計範囲の拡大なし。コード変更なし）。v1.3.1の変更範囲:

- §17.5.10 / §17.5.11: Case A2・Case Bの停止位置参照の修正（step 5完了後・step 6完了前→Case A2、step 6完了後・step 7完了前→Case B）および§17.5.14 / §24.7 / §24.8 / §25の横断確認
- §17.5.10 / §17.5.12: `raw_ingest_id`生成タイミングの明確化（content hashの計算時期、ID割り当て時のhash入手保証、step 4検証との一致確認、hash不一致時の扱い）、未使用ID予約の追跡可能性（永続化方法、再起動後の識別、予約情報喪失時のfail-closed）。予約情報の永続化機構は既存契約に存在しないため、追加設計を明示したうえで§27.1 item 17として未決定事項管理とする
- §15.4.5 / §15.4.6 / §15.4.8: 状態遷移検出キーとREVOKED生成防止キーの役割分離、品質状態バージョンのみの変化・失効条件の継続・RE-ALLOWED後の再失効・異なる失効条件の扱いの明確化

v1.3.1でも以下は変更しない:

- Phase 1-A/B handoff v11.4.3のJSON Schema、SQL、Event Ledger、Hash契約
- SQLiteWriteCoordinatorの既存責務、Event Ledgerの正本地位
- append-only履歴（Eligibility Decision Record、Event Ledger、Gap記録）
- 既存の章番号・用語・技術選定
- 初期対象（bitFlyer BTC_JPY Spot Public API）。Private API、注文、出金、Live Tradingは追加しない
- 受入基準1〜33の既存内容（v1.3.1では新規受入基準を追加しない。修正は既存基準29〜31の前提を明確化するものとして整合を確認）

参照資料5件はv1.3.1作成時点でも未取得であり、互換性確認はUNVERIFIEDのまま維持する。詳細は`MARKET_DATA_MULTI_VENUE_CONNECTIVITY_REVIEW_REPORT_v1_3_1.md`参照。

## 1. Objectives and non-goals

### 1.1 Objectives

1. 取引所・データプロバイダー固有のAPI仕様を隔離する。
2. 元データを不変の形で保存し、後から正規化結果を再現・検証できるようにする。
3. 価格、数量、timestamp、instrument、market typeの意味を失わずに正規化する。
4. REST、WebSocket、履歴データを目的に応じて併用する。
5. 接続切断、欠損、重複、順序逆転、遅延、Rate Limit、再起動を検知し、データ品質へ反映する。
6. どの値も、source、instrument mapping、parser version、取得時刻、利用可能時刻まで追跡できるようにする。
7. 一つのvenueやproviderの障害が、無関係なhealthy feedを不用意に停止させないよう分離する。
8. ただし、共有Ledger、Clock、資産評価、Riskに必要な基準データの整合性が失われた場合は、影響するRisk-Increasing処理をFail-Closedにする。
9. 複数市場の比較・統合時に、異なる商品・契約・取引条件を同一商品と誤認しないようにする。
10. 将来のBacktest、Paper、GUI、Portfolio、Risk、Accountingに信頼できるMarket Dataを提供する。

### 1.2 Non-goals

- 現時点でbitFlyer以外のvenueを接続すること
- 現時点で株式・FX・CFD・先物・信用・空売りを取引対象にすること
- Private API、Account API、注文API、出金APIの利用
- API Key / Secretの導入
- 取引所間アービトラージや自動売買の実装
- 全providerのデータを無条件に一つの価格系列へ統合すること
- 取得できないtimestamp、sequence、depth、historical dataを推測で生成すること
- TradingView等の画面表示用データをシステムの正本データとして採用すること
- LLMによるデータ品質判定、欠損補完、価格決定、接続制御
- データプロバイダーの契約・利用権・再配布権を確認せずに商用利用すること

## 2. Design principles

### 2.1 Source truth preservation

- Providerから受信したRaw payloadは、取得時点の内容を保持する。
- Raw payloadを正規化結果で上書きしない。
- Parser / Normalizerの修正は、新しいversionで再処理できるようにする。
- Providerの意味と内部の意味を別フィールドで保持する。
- Providerが返さない情報を、正規化の都合で作り出さない。

### 2.2 Venue, provider, instrument are different concepts

次の概念を混同しない。

- `Venue`: 取引・注文・市場の場所。例: bitFlyer Japan.
- `DataProvider`: 市場データを配信する事業者・接続先。
- `DataFeed`: Providerから提供される具体的なfeed / channel / endpoint.
- `Instrument`: 経済的・契約的な商品識別子。
- `VenueInstrument`: 特定venue上でのinstrument表記と取引条件。
- `SourceInstrumentCode`: Providerが使用するproduct code / ticker / symbol.
- `Account`: 将来の取引口座。Market Data Public接続とは分離する。

一つのvenueが複数のfeedを持つ場合もあれば、同じinstrumentについて複数providerがデータを提供する場合もある。これらを一つのIDにまとめない。

### 2.3 No universal market-data assumption

株式、暗号資産Spot、Crypto CFD、Perpetual、Futures、FX spot、FX CFDは、それぞれ数量、取引時間、価格、settlement、corporate action、funding、margin、fee等が異なる。単一の`symbol`と`price`だけで同一視してはならない。

### 2.4 Fail closed on material uncertainty

データ品質の問題が、strategy signal、valuation、Risk calculation、Backtest fill、order eligibilityに影響する場合、該当範囲を`INVALID` / `STALE` / `UNAVAILABLE`として扱う。品質不明を正常データとして扱ってはならない。

### 2.5 Scope isolation

障害は次の単位で分類する。

- connection
- feed / channel
- provider
- venue
- instrument
- asset class
- shared infrastructure

一つのinstrumentのデータ異常を、根拠なく全市場停止へ拡大しない。一方、共通Clock、Ledger、共通データ保存、共通FX conversion等に重大な障害がある場合は、その依存先を使うRisk-Increasing処理を停止する。

### 2.6 Quality state management scope and propagation (v1.1 addition)

品質状態は次の水準で個別に管理し、混同しない。

| 水準 | 対象 | 例 |
|---|---|---|
| Event | 単一の正規化イベント | VALID / INVALID / DUPLICATE / OUT_OF_ORDER |
| Feed | Providerの単一のfeed / channel / endpoint | LIVE / STALE / DEGRADED / UNAVAILABLE |
| Instrument | 正規商品識別子とメタデータ | MAPPING_UNRESOLVED / METADATA_INVALID |
| Provider | プロバイダー全体 | OPERATIONAL / DEGRADED / UNAVAILABLE |
| Consumer Eligibility | 利用者ごとの利用許可（§15.4） | 利用許可判定記録（品質状態とは別概念） |

伝播規則:

- 一つのFeedの異常は、無関係な他のFeedやInstrumentへ自動的に伝播させない。
- Instrumentのメタデータ上の問題は、そのinstrumentにmappingされている系列と、それを参照するmapping versionに影響する範囲に限定する。
- Provider全体の障害は、そのproviderに依存すると宣言されたfeedのみに影響する。
- 一方、共有infrastructure（Ledger、Clock、Storage、共通FX conversion等）の重大障害は、その依存先を利用するすべての処理へ正しく伝播する。依存先は自らのデータが品質要件を満たせないことをFail-Closedで示す。上流のevent quality stateを書き換えることで疑似的に表現しない。
- Consumer Eligibility（§15.4）は独立した判定記録であり、上記のどの水準の状態のみでは自動決定しない。

## 3. Logical architecture

### 3.1 Data path

```text
[Provider REST / WebSocket / Historical API]
                  |
                  v
       [Venue / Provider Adapter]
                  |
                  v
          [Raw Ingest Envelope]
                  |
          +-------+--------+
          |                |
          v                v
   [Raw Archive]     [Ingress Validation]
          |                |
          +-------+--------+
                  |
                  v
         [Canonical Normalizer]
                  |
                  v
       [Data Quality / Identity Check]
                  |
          +-------+--------+
          |                |
          v                v
 [Normalized Event]   [Quarantine]
          |
          v
 [Event Ledger / Dataset Store]
          |
          +--------------------+
          |                    |
          v                    v
 [Time-series / Parquet] [Read Models / Projections]
          |
          v
 [Bars / Features / Backtest / Paper / UI]
```

### 3.2 Component responsibilities

**Venue / Provider Adapter**
- Provider endpoint, channel, authentication model (Public-only in current initial scope), payload schema, heartbeat, pagination, reconnect behaviorを理解する。
- Raw payloadを内部domain objectへ直接変換せず、まず`Raw Ingest Envelope`へ格納する。
- Provider固有の仕様変更をAdapter内で吸収し、domain semanticsを勝手に変更しない。

**Raw Archive**
- 受信したpayloadを不変形式で保存する。
- Source、feed、connection session、received_at、raw payload hash、artifact path/referenceを保持する。
- Raw dataの再処理可能性を確保する。

**Ingress Validation**
- サイズ、encoding、JSON shape、required field、numeric parse、provider schema versionを検査する。
- malformed payloadはQuarantineへ送り、正常イベントとして下流に流さない。

**Canonical Normalizer**
- Provider固有表現を正規ドメイン型へ変換する。
- Unit、price scale、quantity scale、side、timestamp semanticsを明示する。
- 未知enum、未定義market type、symbol mapping不明を暗黙変換しない。

**Data Quality**
- Freshness、continuity、duplicate、out-of-order、schema mismatch、coverage gap、book validity等を評価する。
- 品質状態と理由を出し、source dataそのものを書き換えない。

**Storage / Ledger**
- 既存のEvent Ledger契約に従い、append-onlyで保持する。
- Raw、normalized、derived datasetを区別する。
- Projectionは再構築可能とし、raw sourceを失わない。

### 3.3 Existing stack compatibility

Phase 1-A/B Architecture Baselineとの互換性を維持する。

- Python 3.12 / 3.13
- `httpx` AsyncClient for Public REST GET
- `websockets` for the selected bitFlyer Public JSON-RPC WebSocket transport
- Pydantic v2 at external boundaries
- immutable domain value objects
- gzip NDJSON raw archive
- PyArrow / Parquet normalized datasets
- SQLite WAL with one `SQLiteWriteCoordinator`
- DuckDB read-only analytics
- pytest / pytest-asyncio / Hypothesis / Respx / Ruff / mypy

この技術構成の再検討は、既存BaselineとPhase 1-A/B contractの別レビューなしに行わない。

## 4. Canonical entity model

### 4.1 Venue

Minimum logical attributes:
- `venue_id`: stable internal ID
- `venue_name`
- `jurisdiction` / operating region
- `asset_classes_supported`
- `market_types_supported`
- `trading_calendar_id` or `NOT_APPLICABLE`
- `official_api_documentation_uri`
- `capability_profile_version`
- `status`
- `effective_from` / `effective_to`

Venue metadata must not imply that the venue is approved for trading. Data access approval and execution approval are separate.

### 4.2 DataProvider

- `provider_id`
- `provider_name`
- `provider_type` (venue-native / broker / consolidated vendor / public reference)
- region
- source terms / entitlement reference
- redistribution permission status
- delay classification
- API documentation version/reference
- operational status

The same exchange may expose multiple DataProviders or protocols. Provider identity is not interchangeable with the trading Venue.

### 4.3 DataFeed

- `feed_id`
- `provider_id`
- `venue_id` if provider feed is venue-specific
- `feed_type` (REST / WebSocket / file / vendor stream)
- `channel_or_endpoint`
- data types supported
- authentication class (PUBLIC / PRIVATE / VENDOR_TOKEN / UNKNOWN)
- entitlement
- timestamp semantics
- sequence capability
- historical coverage capability
- rate/connection limit profile
- update/frequency behavior
- source schema version
- parser adapter version

Initial bitFlyer Public Data feeds must be explicitly marked `PUBLIC`. Private channels and account streams are outside the current scope.

### 4.4 Instrument

A canonical instrument identifies the economic product, not a provider string.

Minimum logical attributes:
- `instrument_id`
- `asset_class`
- `instrument_type`
- `base_asset` (when applicable)
- `quote_asset` (when applicable)
- `settlement_asset` (when applicable)
- `contract_multiplier` (when applicable)
- `contract_expiry` (when applicable)
- `option_right` / `strike` (when applicable)
- `price_unit`
- `quantity_unit`
- `price_scale`
- `quantity_scale`
- `tick_size`
- `lot_size`
- `minimum_quantity`
- `minimum_notional`
- `trading_calendar_id`
- `corporate_action_policy_id` (equity)
- `funding / financing model reference` (derivatives/FX)
- `effective_from` / `effective_to`
- metadata version

Optional fields remain null / not applicable. Do not populate crypto-only fields for equities or FX products.

### 4.5 VenueInstrumentMapping

Mapping from a canonical instrument to a venue/provider symbol:
- `mapping_id`
- `instrument_id`
- `venue_id`
- `provider_id`
- `source_instrument_code`
- `source_market_type`
- `product_type`
- `region`
- `trading_currency`
- `effective_from`
- `effective_to`
- `mapping_status`
- validation evidence
- mapping version

Mapping may be many-to-one or one-to-many; do not assume one canonical instrument has exactly one venue symbol. A change to tick size, contract size, symbol or product meaning requires a new mapping version or effective-dated record.

### 4.6 Initial BTC_JPY identity

The initial approved research instrument is:
- venue: bitFlyer Japan
- source product code: `BTC_JPY`
- product type: Spot
- base asset: BTC
- quote asset: JPY
- position model: Spot inventory, Long Only
- initial strategy scope: BTC_JPY Spot only

`FX_BTC_JPY` is not the same product as `BTC_JPY` Spot. It represents a derivative/CFD-style market type in the provider's product catalog and is out of initial scope. Do not map it to the Spot instrument merely because the symbol shares BTC and JPY.

The provider's market catalog is dynamic. Discovery of a product does not automatically authorize collection, strategy evaluation, Backtest, or trading. Explicit allowlisting is required.

## 5. Data type taxonomy

Each normalized event must identify its precise data type.

| Data type | Meaning | Typical use |
|---|---|---|
| `TRADE` | Individual executed market trade | Last trade, volume, trade replay |
| `TICKER` | Provider summary of current market state | Display / monitoring |
| `BEST_BID_ASK` | Best bid and ask | Spread / quote context |
| `ORDER_BOOK_SNAPSHOT` | Full or provider-defined depth snapshot | Book initialization / display |
| `ORDER_BOOK_DELTA` | Changes to book levels | Book reconstruction when semantics permit |
| `CANDLE` | Time-bucketed OHLCV record | Strategy / charts / Backtest |
| `MARK_PRICE` | Provider-defined mark price | Derivative valuation if approved |
| `INDEX_PRICE` | Provider-defined index reference | Derivative valuation if approved |
| `FUNDING_RATE` | Funding rate and settlement metadata | Perpetual / CFD accounting if supported |
| `INSTRUMENT_METADATA` | Product and venue metadata | Identity validation |
| `MARKET_STATUS` | Venue/product trading status | Session / trading eligibility |
| `SESSION_CALENDAR` | Market session, holiday, auction, halt schedule | Equity/FX schedule |
| `CORPORATE_ACTION` | Split, dividend, symbol change, delisting etc. | Equity adjustment |
| `FX_CONVERSION_QUOTE` | Currency-pair conversion quote | Reporting/accounting conversion |

A provider message must not be relabeled as a different data type without a documented transformation.

## 6. Canonical raw ingest envelope

Every acquired provider payload is wrapped with transport provenance before normalization.

Logical fields:

- `raw_ingest_id`: unique internal ingest identifier
- `provider_id`
- `venue_id` (nullable if source is not venue-specific)
- `feed_id`
- `connection_session_id` (nullable for REST)
- `subscription_id` (nullable for REST)
- `source_instrument_code` (if applicable)
- `received_at`: local UTC timestamp captured at ingress
- `local_ingest_sequence`: monotonically increasing per defined local scope, not provider sequence
- `provider_event_time`: exact provider time if provided
- `provider_sequence`: exact provider sequence if provided
- `provider_message_id`: exact provider ID if provided
- `http_request_id` / response metadata for REST
- `raw_payload_bytes` or immutable artifact reference
- `raw_payload_sha256`
- `transport_metadata`
- `adapter_version`
- `source_schema_version`
- `ingest_quality_status`

Important distinction:
- `local_ingest_sequence` is internally assigned and does not prove completeness or ordering at the provider.
- `provider_sequence` remains null when the provider does not supply one.
- `provider_event_time` remains null when not supplied.
- `received_at` is not a substitute for an exchange event timestamp.

Raw payload storage must not silently change numeric precision, JSON field values, timestamp strings, ordering-sensitive arrays or encoding.

## 7. Canonical normalized market-data envelope

After successful parsing and mapping, a domain event may carry:

- `market_data_event_id`
- `data_type`
- `instrument_id`
- `venue_id`
- `provider_id`
- `feed_id`
- `venue_instrument_mapping_version`
- `event_time` (nullable)
- `event_time_semantics` (e.g. provider execution time, provider quote update time, candle open/close)
- `received_at`
- `available_at`: time the normalized event became eligible for downstream use after validation
- `provider_sequence` (nullable)
- `provider_message_id` (nullable)
- `local_ingest_sequence`
- `connection_session_id`
- `raw_ingest_id`
- `raw_payload_sha256`
- `normalizer_version`
- `quality_state`
- `quality_flags`
- `source_schema_version`

The exact fields must be aligned with existing v11.4.3 schema contracts before implementation. This logical model does not authorize direct edits to canonical Phase 1-A/B schemas.

## 8. Timestamp, ordering and clock semantics

### 8.1 Timestamp classes

- `event_time`: when the exchange/provider says the event occurred.
- `published_at`: when the provider says the information was published, if provided.
- `received_at`: when this system received the message.
- `available_at`: when the validated event became usable by downstream components.
- `bar_open_time` / `bar_close_time`: the interval boundary semantics for a bar.
- `local_ingest_sequence`: internal arrival sequence under a declared scope.
- `provider_sequence`: provider-supplied sequence, if any.

No field should be populated from another class merely to avoid null.

### 8.2 Clock

- All internal timestamps use UTC.
- Host clock synchronization is monitored.
- Wall-clock time and monotonic elapsed time are distinct.
- Monotonic clock is used for connection timeouts, backoff and elapsed-duration measurement.
- UTC wall clock is used for event receipt, audit metadata and cross-process correlation.
- Clock skew beyond the approved tolerance triggers a quality warning and may block time-sensitive strategy evaluation.
- The system records clock-health status; it does not rewrite source event timestamps to match local clock.

### 8.3 Ordering

Ordering guarantees are scoped to provider and transport:
- A provider sequence may establish an order only within its documented scope.
- A single WebSocket connection's message delivery order does not prove no messages were missed.
- Ordering across separate connections/channels is not assumed.
- Timestamps with equal precision do not uniquely order simultaneous records.
- Local receipt order is not equivalent to provider event order.

When a source has no event sequence, the system must not invent one and label it as provider sequence.

## 9. bitFlyer Public Data adapter baseline

This section records the current official-documentation-derived facts for the initial provider adapter. Provider documentation may change. Before implementing or changing the adapter, re-check the official specification and save the checked version/date in the adapter contract.

### 9.1 HTTP Public API

Official API documentation:
- Base URL: `https://api.bitflyer.com/v1/`
- Public HTTP APIs do not require an API Key.
- Market list endpoints include `/getmarkets` and `/markets`.
- Order book: `/getboard` or `/board`.
- Ticker: `/getticker` or `/ticker`.
- Executions: `/getexecutions` or `/executions`.
- Order book status: `/getboardstate`.
- Exchange health: `/gethealth`.

Initial adapter allowlist:
- market list discovery (metadata only);
- BTC_JPY ticker;
- BTC_JPY order book snapshot;
- BTC_JPY executions;
- BTC_JPY board state;
- BTC_JPY exchange health.

No other product is automatically subscribed or normalized for strategy use.

### 9.2 Endpoint semantics that must remain distinct

`/getboardstate` returns `health` and `state` (and optional data). It describes both exchange health and product/order-book state.

`/gethealth` returns `status`, corresponding to the exchange health level.

These are not interchangeable:
- `health` / `status`: exchange-level operational condition as documented.
- `state`: order-book / product state as documented.

Unknown future enum values must be preserved as raw source values, mapped to `UNKNOWN_PROVIDER_STATE`, and surfaced as a compatibility warning. They must not crash parsing or be treated as `NORMAL`.

### 9.3 REST market data timestamps

The current public `/getticker` response includes a UTC `timestamp` and `tick_id`; store both according to their documented semantics. Do not assume `tick_id` is a globally continuous trade sequence.

The public `/getboard` response contains `mid_price`, `bids`, and `asks`, but the documented response does not provide an event timestamp or sequence. For that response:
- `event_time = null`;
- `provider_sequence = null`;
- `received_at` is recorded locally;
- the snapshot may be used only with the quality limits appropriate to a REST snapshot;
- do not invent an exchange event time based on receipt time.

### 9.4 REST executions pagination and retention

`/getexecutions` supports `count`, `before`, and `after`. The current documentation states that `before` retrieval is limited to the previous 31 days.

Consequences:
- REST executions cannot be treated as an unlimited historical archive.
- Realtime capture and local archival are required for long-term completeness.
- Backfill must record requested range, cursor/ID bounds, response bounds, and any known retention limit.
- A gap older than the provider's documented retrieval window may be unrecoverable from this endpoint; mark it `UNRECOVERABLE_GAP` unless another validated source exists.
- Pagination must use provider IDs exactly as specified; do not substitute local sequence IDs.

### 9.5 REST API rate limit

The official HTTP API documentation currently states a limit of 500 requests per five minutes for the same IP address, with a separate Private API limit. The initial system is Public-only, but all REST clients from the same egress IP must share one internal RateGovernor.

The internal governor must remain below the provider's documented ceiling and reserve headroom for:
- retries;
- health checks;
- recovery/backfill;
- metadata refresh;
- other applications sharing the same external IP.

Do not code the provider ceiling as a target operating rate. Exact per-endpoint and future changes must be revalidated against official documentation.

### 9.6 Realtime API protocol

The official Realtime API documents two protocols:
- Socket.IO 2.0 over WebSocket;
- JSON-RPC 2.0 over WebSocket.

The existing architecture baseline selects the `websockets` Python package and a bitFlyer Public JSON-RPC WebSocket adapter. This design retains that choice unless a separate compatibility review approves a change.

JSON-RPC endpoint:
- `wss://ws.lightstream.bitflyer.com/json-rpc`

Relevant public channels for BTC_JPY:
- `lightning_ticker_BTC_JPY`
- `lightning_executions_BTC_JPY`
- `lightning_board_snapshot_BTC_JPY`
- `lightning_board_BTC_JPY`

The Public channels do not require Private-channel authentication. The initial collector must not subscribe to Private channels.

### 9.7 Realtime continuity and reconnect

Official documentation states that subscription provides information from the time the subscription is established; events emitted while disconnected are not replayed after reconnection. It also states that messages on a single connection are delivered in order, while disconnections can occur for maintenance or network reasons.

Therefore:
- every WebSocket connection gets a new `connection_session_id`;
- a disconnected interval is recorded;
- the system must not claim continuity across the interval unless a separately validated backfill reconciles it;
- reconnect success does not mean data continuity has been restored;
- the adapter must resubscribe and confirm every requested channel;
- health state returns to `LIVE` only after the required channel-specific recovery conditions are met;
- events received after reconnect do not erase the historic gap record.

### 9.8 Ticker channel

The official channel is `lightning_ticker_{product_code}`.

Ticker updates are emitted when the ticker changes, but frequency may be limited for reasonable delivery efficiency. The provider documentation advises using executions when the latest last-trade price must be obtained accurately.

Consequences:
- ticker is a market summary/monitoring stream, not a substitute for every trade;
- trade history must use the execution channel and/or REST executions;
- ticker messages do not replace individual trade events;
- latest ticker value may be older than latest execution and must carry its own source time and freshness state.

### 9.9 Executions channel

The official channel is `lightning_executions_{product_code}`.

A message may contain multiple execution records, including:
- `id`
- `side`
- `price`
- `size`
- `exec_date`
- buy/sell child-order acceptance IDs

`side` identifies the taker side according to the provider documentation and may be empty for certain matching methods such as auction matching. An empty side must remain unknown/empty; do not infer direction from trade price movement.

Each execution is deduplicated using provider-native identity with venue/product scope. A local ingest ID is not a substitute for the provider execution ID.

### 9.10 Order book snapshot and delta

The official snapshot channel is `lightning_board_snapshot_{product_code}`. The official delta channel is `lightning_board_{product_code}`.

Documented constraints include:
- snapshots are rate-limited for delivery efficiency;
- delta channel is intended for updates;
- bid/ask array order is not guaranteed;
- delta `size = 0` means a price level is removed;
- special auction-related messages may use `price = 0`.

Therefore:
- sort snapshot levels using a documented price ordering before internal calculations;
- treat `size = 0` as a delete operation only under the provider's documented delta semantics;
- handle `price = 0` through explicit auction/special-case logic, not as a tradable zero-price level;
- preserve raw arrays before sorting or transforming;
- never assume a snapshot is delivered on every book update.

**Critical limitation:** the documented public board snapshot/delta payload does not provide an exchange sequence or event timestamp in the listed fields. A locally reconstructed book may be useful for monitoring, but its completeness across initialization and reconnect cannot be mathematically proven from a missing provider sequence alone. The adapter must expose a `BOOK_CONTINUITY_UNVERIFIED` quality state unless a stronger provider guarantee is separately verified. Do not use such a book as a guaranteed executable-liquidity estimate or sole Risk input.

### 9.11 Market catalog and product type

The market list includes product codes and market types such as `Spot` and `FX`. Product availability may vary by region and may change.

The initial allowlist remains BTC_JPY Spot. In particular:
- do not auto-enable all products returned by `/getmarkets`;
- do not merge `BTC_JPY` Spot with `FX_BTC_JPY`;
- do not assume an `FX` product is spot merely because base/quote symbols match;
- product type and contract model must be verified for every mapping version.

## 10. Adapter contracts

### 10.1 Adapter interface

A Provider Adapter should implement the logical operations applicable to that provider:

- `discover_instruments()`
- `fetch_snapshot(instrument, data_type)`
- `fetch_history(instrument, data_type, range_or_cursor)`
- `open_stream(feed_subscriptions)`
- `close_stream()`
- `parse_raw_message(raw_envelope)`
- `normalize(parsed_message, mapping_version)`
- `classify_provider_error(error)`
- `get_capability_profile()`

Not every provider supports every operation. Unsupported capabilities return an explicit `UNSUPPORTED` result; they do not return fabricated empty market data.

This is a logical interface definition, not a directive to create all methods in the current sprint.

### 10.2 Capability registry

For each provider/feed/instrument combination, register:
- supported data types;
- realtime support;
- historical support;
- history retention;
- max request size;
- pagination type;
- timestamp semantics;
- provider sequence availability;
- snapshot/delta availability;
- update frequency / throttling behavior;
- max channels / connections if documented;
- rate-limit policy;
- authentication requirement;
- licensing/entitlement;
- known limitations;
- last documentation verification time.

A capability may be `UNKNOWN`. `UNKNOWN` must not be treated as `SUPPORTED`.

### 10.3 Adapter error taxonomy

- `NETWORK_CONNECT`
- `NETWORK_TIMEOUT`
- `TLS_FAILURE`
- `HTTP_RATE_LIMIT`
- `HTTP_SERVER_ERROR`
- `HTTP_CLIENT_ERROR`
- `AUTH_REQUIRED`
- `AUTH_FAILURE`
- `SUBSCRIPTION_REJECTED`
- `PROVIDER_MAINTENANCE`
- `PROVIDER_BUSY`
- `PROVIDER_MARKET_CLOSED`
- `UNSUPPORTED_INSTRUMENT`
- `UNSUPPORTED_CHANNEL`
- `SCHEMA_MISMATCH`
- `MALFORMED_PAYLOAD`
- `UNKNOWN_PROVIDER_ERROR`

Error classification preserves provider code/message in raw evidence while mapping to a stable internal category. Unknown errors are not silently converted to success.

## 11. Instrument mapping and market semantics

### 11.1 Mapping process

A new provider symbol may only be admitted through this process:

1. Retrieve provider market catalog from an approved endpoint.
2. Preserve raw catalog response.
3. Compare source symbol, product type, base/quote, settlement, region and contract details.
4. Match against a canonical `Instrument` or propose a new instrument.
5. Validate tick/lot/minimum size and unit scale.
6. Verify data access and usage entitlement.
7. Create an effective-dated `VenueInstrumentMapping`.
8. Register an adapter capability profile.
9. Run contract tests against captured fixtures.
10. Enable collection through an explicit allowlist change.

Do not create a canonical instrument from symbol text alone.

### 11.2 Identity conflict

If two provider symbols appear similar but differ in:
- Spot vs CFD/perpetual/future;
- settlement asset;
- contract multiplier;
- index vs executable price;
- deliverable vs cash-settled;
- quote currency convention;
- trading region;
- session / auction model;

they must remain distinct canonical instruments unless reviewed evidence proves equivalence.

### 11.3 Metadata versioning

Changes to tick size, lot size, multiplier, symbol mapping, session calendar, trading status or instrument type must be versioned with effective times. A current metadata value must not be retroactively applied to historical records if the value differed at the time.

## 12. Collection strategy: REST and WebSocket

### 12.1 Complementary roles

REST:
- initial metadata discovery;
- periodic health/state snapshots;
- bounded historical backfill;
- explicit recovery verification;
- low-frequency reference snapshots.

WebSocket:
- realtime trade/ticker/book updates where supported;
- low-latency event acquisition;
- continuous capture during active session.

Neither is a universal replacement for the other.

### 12.2 Startup sequence

1. Load validated static configuration and allowlist.
2. Verify clock health.
3. Verify storage and durable raw archive readiness.
4. Load current instrument mappings and capability profile.
5. Fetch market catalog / metadata if configured.
6. Validate target product is still available and has expected market type.
7. Establish realtime connection.
8. Subscribe only to allowlisted public channels.
9. Record subscription acknowledgements.
10. Receive and persist raw events.
11. For order book, perform channel-specific initialization and quality checks.
12. Execute REST health/status check.
13. Enter `LIVE` collection state only for feeds meeting all required checks.
14. Record the session and collection readiness evidence.

If storage is not ready, the collector must not consume unbounded stream data and discard it. It should remain not-ready or stop safely.

### 12.3 REST backfill

- Backfill is endpoint-specific and retention-aware.
- Store requested cursor/range and returned cursor/ID boundaries.
- Deduplicate by provider-native event identity.
- Use overlap windows when supported to capture late-arriving records.
- Do not claim a complete range when provider history is bounded or pagination cannot establish full coverage.
- If a provider lacks stable identifiers, define a conservative source-specific dedupe method and record its collision/false-duplicate risk.
- Backfill corrections are appended as new evidence; never rewrite already persisted raw artifacts.

### 12.4 Poll scheduling

- All REST clients using the same provider egress share a single rate governor where limits are shared by IP/account.
- Reserve headroom for health checks and recovery.
- Use bounded exponential backoff with jitter for transient failures.
- Do not retry malformed requests indefinitely.
- Honor provider retry guidance if explicitly returned.
- A retry must retain the original request identity and attempt number.
- Rate-limit state is visible to Operations/GUI.

### 12.5 No blind failover

If a provider fails, the system must not silently switch to a different venue/provider and continue the same strategy as if the feed were identical. Any alternate source must have:
- preapproved mapping;
- verified price semantics;
- acceptable freshness and entitlement;
- explicit source-quality profile;
- strategy compatibility review;
- audit trail showing the source change.

Cross-source failover is a separate controlled transition, not an automatic fallback.

### 12.6 Provider failover conditions, prohibitions and traceability (v1.1 addition)

Provider切り替え（failover）を実施してよい条件は以下すべてである。

1. 切り替え先のprovider / feed / instrument / market type について、事前承認済みmappingが存在する（§11.1のprocess完了済み）。
2. 同一のcanonical instrumentであり、market type、settlement、price semanticsが検証され一致している（§11.2、§22.1）。
3. 切り替え先のfreshness要件とentitlementが確認されている。
4. 切り替えイベントがaudit trailに記録されている（切り替え理由、検知根拠、承認記録）。

禁止事項:

- 異なるInstrument、Market Type、Settlement、Price Semanticsのデータを同一系列として混合してはならない。切り替え先がこれらいずれかで異なる場合、failoverではなく対象用途の停止とする。
- 連続性未検証のデータを「代替としてContinuityあり」と誤って扱ってはならない。
- 自動fallbackとしての暗黙切り替え（§12.5）は禁止。

切り替え時に追跡可能でなければならないこと:

- 切り替え前後のsource（provider_id / feed_id / connection_session_id）
- 切り替え時点（received_at基準。provider event timeを捏造しない）
- 切り替え前後のvenue_instrument_mapping_version
- 切り替え前後のquality stateとquality flags
- 切り替えに伴うgap区間（§15.5のgap recordとして記録）

切り替え条件を満たさない場合は、対象用途を停止する（該当consumerのeligibilityを不許可とし、§15.4の判定記録を残す）。収集自体を「正常継続」として扱ってはならない。

## 13. Order book reconstruction and validity

### 13.1 Separate book lifecycle

Book state is independent of connection state.

Suggested book states:
- `NOT_INITIALIZED`
- `INITIALIZING`
- `OBSERVATION_ONLY`
- `CONTINUITY_UNVERIFIED`
- `VALIDATED`
- `STALE`
- `INVALID`
- `CLOSED`

`VALIDATED` requires provider evidence sufficient to establish snapshot/delta continuity. If sequence numbers or an equivalent documented integrity mechanism are absent, the state must not be upgraded to `VALIDATED` merely because a snapshot and later deltas were received.

### 13.2 Reconstruction requirements

- Store raw snapshot and raw deltas.
- Normalize price and size without binary float conversion.
- Snapshot creates a new local book version.
- Delta application follows the provider's documented operations.
- Unknown delta shape or invalid price/size marks the book `INVALID`.
- Delete of a non-existing price level is logged as an anomaly; handling policy is adapter-specific and tested.
- Levels are sorted for internal query use, but original provider order remains in raw payload.
- Crossed/locked book conditions are evaluated against venue-specific semantics; do not assume every temporary cross is malformed.
- No book is used after its freshness threshold is exceeded.

### 13.3 Reconnect and resynchronization

On disconnect or any continuity-risk event:
1. mark the affected book `INVALID` immediately;
2. stop applying old-session deltas;
3. record disconnection start and last valid receive time;
4. establish a new connection session;
5. resubscribe;
6. obtain a new snapshot;
7. reset local book state;
8. apply only deltas whose ordering relative to the snapshot is established by provider guarantees;
9. if continuity cannot be proven, remain `CONTINUITY_UNVERIFIED` / `OBSERVATION_ONLY`;
10. retain the incident/gap record.

A reconnect does not make old book history complete. A new snapshot restores a current top-level state only to the extent supported by provider semantics; it does not reconstruct what happened during the missing interval.

### 13.4 Use restrictions

A book in `OBSERVATION_ONLY`, `CONTINUITY_UNVERIFIED`, `STALE` or `INVALID` state:
- may be shown with an explicit warning;
- may support limited descriptive analysis only where approved;
- must not support a claimed executable liquidation estimate;
- must not be the sole input to order sizing, Risk Gate or capacity claims;
- must not be treated as queue-position evidence.

### 13.5 Consumer-specific use restrictions for locally reconstructed books (v1.1 addition)

provider sequence / event timestamp が確認できないbitFlyer Public Boardについて、ローカル再構築板の連続性を証明できない場合は `BOOK_CONTINUITY_UNVERIFIED`（§9.10、§13.1）を保持する。この状態の板に対するconsumer別許可条件:

| Consumer | 許可されること | 禁止されること |
|---|---|---|
| GUI表示 | 明示的な「continuity unverified」ラベル付き表示・監視 | 警告なしの正本板としての表示 |
| Research | 記録されたcaveat付きの限定的記述的分析 | 連続性を前提とした統計的推論・価格形成の主張 |
| Backtest | 不許可（連続性依存入力として使用しない） | fill・liquidity・execution量前提への入力 |
| Risk Valuation | 板のみのsole inputとしての使用は不許可 | position value / liquidation判断の単独根拠 |
| Order Book Executable Estimate | 不許可 | executable liquidity推定・約定可能数量の主張 |
| Live Order Eligibility | 不許可（Live利用は別途承認必須。Appendix B） | 板状態からのLive資格の導出 |

追加規則:

- 接続復旧（reconnect成功）だけで板の完全性が回復したと扱ってはならない。復旧には§13.1の`VALIDATED`条件（provider側の連続性証明に足る証拠）が必要である。
- 状態の昇格は証拠に基づく明示的な評価のみで行い、自動昇格しない。
- 各consumerへの板提供は§15.4のeligibility判定記録（理由・ポリシーversion・判定時点）を伴う。

## 14. Candle and derived data construction

### 14.1 Candle provenance

A candle must identify:
- source feed(s);
- source trade/quote dataset;
- aggregation algorithm version;
- timeframe;
- bar boundary timezone and anchor;
- open/high/low/close rule;
- volume calculation rule and unit;
- late-event policy;
- finalization time;
- bar finality status;
- input coverage and quality status.

### 14.2 Trade-derived candles

If candles are constructed from executions:
- use only valid trade events for the specified canonical instrument;
- order by documented provider event order where available;
- if event ordering is unavailable, record the limitation and deterministic fallback;
- open = first valid trade under the selected ordering rule;
- close = last valid trade under that rule;
- high/low = max/min trade price;
- volume = sum of valid trade sizes, subject to the instrument's volume unit;
- no-trade interval remains missing or explicitly no-trade; do not create a false flat-price candle by default;
- late trades follow a versioned correction policy;
- corrected bars are new versions/events, not silent overwrite.

### 14.3 Bar finality

States:
- `OPEN`: interval still in progress;
- `PROVISIONAL`: interval ended but late-event / source-completeness policy has not finalized it;
- `CONFIRMED`: finalization policy met;
- `INVALID`: input coverage or quality failed.

The exact finalization delay is instrument/provider-specific and must be determined by the source behavior and strategy requirements. Do not pick an arbitrary global delay.

### 14.4 Empty intervals

An empty interval is distinct from:
- zero volume;
- provider outage;
- missing source data;
- trading halt / closed session.

For 24/7 crypto, a missing trade record must not automatically imply no trade occurred. The system needs an adequate coverage signal before labeling a bucket as `NO_TRADES_CONFIRMED`.

For equities and FX, session calendars determine whether an interval is expected to trade. A closed session is not a missing-data error.

## 15. Data quality model

### 15.1 Quality dimensions

Every data stream should track:

- identity validity;
- schema validity;
- numeric validity;
- timestamp availability/validity;
- timestamp skew;
- freshness;
- continuity;
- event ordering;
- duplication;
- coverage completeness;
- provider status;
- connection state;
- instrument metadata validity;
- entitlement / delay status.

### 15.2 Quality states

- `VALID`: all required checks for the intended use pass.
- `PROVISIONAL`: usable only for explicitly permitted provisional purposes.
- `DEGRADED`: some non-fatal issue exists; permitted use is restricted.
- `STALE`: data exceeds freshness policy.
- `INVALID`: data must not be used for the specified purpose.
- `UNKNOWN`: quality cannot be established.
- `UNAVAILABLE`: no current value/source exists.

These are data-quality states, not collector connection states. A collector can be connected while its feed is stale or invalid.

### 15.3 Quality flags

Examples:
- `MISSING_PROVIDER_EVENT_TIME`
- `MISSING_PROVIDER_SEQUENCE`
- `SOURCE_DELAYED`
- `RECEIVE_LATENCY_HIGH`
- `CLOCK_SKEW`
- `DUPLICATE_EVENT`
- `OUT_OF_ORDER_EVENT`
- `DATA_GAP`
- `UNRECOVERABLE_GAP`
- `SCHEMA_CHANGED`
- `UNKNOWN_ENUM`
- `INSTRUMENT_MAPPING_UNRESOLVED`
- `BOOK_CONTINUITY_UNVERIFIED`
- `BOOK_SNAPSHOT_STALE`
- `BACKFILL_LIMIT_REACHED`
- `ENTITLEMENT_UNVERIFIED`
- `PROVIDER_STATUS_DEGRADED`

A quality flag explains a condition; it does not automatically define whether every consumer may use the data. Consumer-specific use policies are mandatory.

### 15.4 Data quality and consumer eligibility are separate concepts (v1.1 revision)

データ自体の品質評価（§15.1〜§15.3）と、用途ごとの利用許可（consumer eligibility）は別の概念である。品質状態だけで用途ごとの利用許可を自動決定してはならない。

#### 15.4.1 Consumers

少なくとも以下のconsumerを区別する。

| Consumer | 説明 |
|---|---|
| GUI | 表示・監視（historical displayを含む） |
| Research | 探索・分析 |
| Backtest | バックテスト入力 |
| Strategy Signal | 戦略シグナル生成 |
| Paper Trading | 紙取引（executed tradeを伴わないシミュレーション） |
| Risk Valuation | 資産評価・Risk計算 |
| Order Book Executable Estimate | 約定可能数量・流動性の推定 |
| Live Order Eligibility | 実注文の資格判定（別途承認必須。Appendix B。初期対象外） |

#### 15.4.2 Consumer minimum quality policy

v1.0のminimum policyを維持し、Paper Tradingを明示する。

| Consumer | Minimum policy |
|---|---|
| GUI historical display | May show DEGRADED/STALE with conspicuous labels |
| Research exploration | May use selected degraded data only with recorded caveat |
| Backtest | Must have validated coverage and reproducible data manifest |
| Strategy signal | Must satisfy strategy-specific freshness and quality gates |
| Paper Trading | Strategy Signalと同一のfreshness / quality gatesを満たすこと。さらにpaper-onlyであることの承認記録を必須とする（§26 Stage Fの適用対象） |
| Risk valuation | Must use approved current source and conversion provenance |
| Order book executable estimate | Requires validated book state and sufficient depth |
| Live order eligibility | Separate approval; never inferred from data quality alone |

**v1.3追加: Consumer別の失効範囲（品質状態×Consumer別の利用可否）**

失効の可否はConsumer Policy（本表と§15.4.2のminimum policy、policy version）に従って評価する。対象feed / datasetの品質状態がSTALE / INVALID / UNKNOWN / UNAVAILABLEである場合の、Consumer別の利用可否は以下を基準とする（品質状態だけで利用許可を自動決定してはならないという§15.4の原則を維持する）。

| Consumer | STALE | INVALID | UNKNOWN | UNAVAILABLE |
|---|---|---|---|---|
| GUI | 警告付き表示を許可（DEGRADED/STALE label） | 目立つINVALID警告付きで表示（黙った破棄・黙受理はしない） | UNKNOWN警告付きで表示 | 利用停止（提供元不在）。source outageを明示表示する |
| Research | 条件付き利用を許可（caveat記録必須、本表のminimum policyに従う） | 不許可 | 不許可 | 不許可 |
| Backtest | 不許可 | 不許可 | 不許可 | 不許可 |
| Strategy Signal | 不許可（失効） | 不許可（失効） | 不許可（失効） | 不許可（失効） |
| Paper Trading | 不許可（Strategy Signalと同一gate） | 不許可（失効） | 不許可（失効） | 不許可（失効） |
| Risk Valuation | 不許可（失効） | 不許可（失効） | 不許可（失効） | 不許可（失効） |
| Order Book Executable Estimate | 不許可（失効。validated book state必須） | 不許可（失効） | 不許可（失効） | 不許可（失効） |
| Live Order Eligibility | 不許可（別途承認必須。初期対象外） | 不許可（失効） | 不許可（失効） | 不許可（失効） |

この表の解釈規則:

- GUIの警告付き表示と厳格Consumer（Strategy Signal / Paper Trading / Risk Valuation / Order Book Executable Estimate）の利用停止は別動作である。GUI表示の存在は厳格Consumerの許可を意味しない。
- Researchの条件付き利用（caveat記録あり）とBacktestの完全性要件（validated coverage + reproducible manifest）は別要件である。Backtestはdegraded品質状態では決して許可しない。
- Strategy Signal / Paper Trading / Risk Valuation / Order Book Executable Estimateの失効条件は、§15.4.5の失効事由に加え、各Consumer Policyが定めるfreshness / quality gateの未充足を含む。gateのしきい値は未決定（§27 item 1・item 12）であり、根拠なき数値を置いてはならない。

#### 15.4.3 Eligibility Decision Record（履歴）（v1.2 revision）

「過去の判定記録」と「現在も利用が許可されていること」は明確に分離する。Eligibility Decision Recordは過去の判断履歴であり、Current Eligibility（§15.4.4）の根拠にはならない。

Eligibility Decision Recordは以下を満たす:

- append-only。既存の判断記録を書き換えない。
- 過去に発行されたALLOW記録は、それ単体で現在のデータ利用を許可しない（§15.4.4参照）。
- 判定の種類（ALLOW / DENY / REVOKED / RE-ALLOWED）を記録する。
- policy versionと判定時点（decided_at、UTC）を保持する。policy versionが異なる古い記録を、現行ポリシーの許可として使用してはならない。

記録項目（v1.1から維持・拡張）:

- eligibility decision ID
- consumer ID
- 対象（feed / instrument / dataset / book 参照）
- 参照したquality stateおよびquality flags
- 適用ポリシーのバージョン（policy version）
- 判定理由（どのrule / policy / evidenceにより許可・不許可・失効・再許可としたか）
- 判定時点（decided_at、UTC）
- 判定責任者（role-based。プロダクト／システム名は未決定のため、責任者はrole placeholderとする）
- 判定種別（ALLOW / DENY / REVOKED / RE-ALLOWED）（v1.2追加）

失効（revoke）・再許可（re-allow）は、既存記録の更新ではなく新しい記録として追加する。過去の判断記録は上書き・削除してはならない。

#### 15.4.4 Current Eligibility（実効判定）（v1.2新規）

Current Eligibilityとは、Consumerが現在の処理で対象データを利用できるかを示す実効的な判定である。

- データ利用の時点で、現在の品質状態と適用ポリシーを再評価する。過去のALLOW記録だけでは利用を許可しない。
- 再評価の入力（対象、Consumer、Policy Version、参照した品質状態）が一致しない場合、許可してはならない。
- Current Eligibilityは派生状態であり、単独の永続レコードとして持たない。評価結果は§15.4.6の記録ルールに従って記録する。
- 現在の品質状態を確認できない場合は不許可とする（§15.4.7 Fail-Closed参照）。

#### 15.4.5 Revocation（失効）（v1.2新規）

次のいずれかが発生した場合、影響する用途について利用を停止する。失効は既存記録の更新ではなく、REVOKEDとして新しい記録を追加する形で表現する。

- 必須品質条件を満たさなくなった。
- FeedがSTALE、INVALID、UNKNOWN、UNAVAILABLEになった。
- 必須のmappingが無効になった。
- 必須の共有Infrastructureが利用不能になった。
- 必要な証拠（evidence）を取得できなくなった。
- 適用ポリシーが変更され、既存許可の条件を満たさなくなった。

失効の検査は、Current Eligibilityの再評価（データ利用直前、§15.4.6）と、品質状態遷移時のpolicy評価の両方で行う。

**v1.3追加: 状態遷移の検出方法とREVOKED記録の重複防止（v1.3.1で役割を明確化）**

- 2つのキーの役割の違い（v1.3.1明確化）: 状態遷移検出キー「（Consumer ID、対象、評価後の実効状態）」は、Current Eligibilityの**実効状態の変化**を検出するためのものである（許可↔停止の遷移判定）。REVOKED生成防止キー「Consumer ID＋対象＋失効条件（rule参照）＋参照した品質状態のバージョン」は、**新規REVOKED記録の生成可否**を制御するためのものである。前者は状態遷移の判定に使い、後者は履歴レコードの重複生成の制御にのみ使う。両者は別の目的であり、混同しない。
- 状態遷移の検出: Current Eligibilityの再評価（データ利用直前）と品質状態変化の通知の両時点で、状態遷移検出キーの組み合わせを算出し、実効状態の変化（許可→停止、停止→許可等）を状態遷移として検出する。品質状態の変化通知は検出のトリガーであり、品質状態のみから履歴レコードを自動生成・自動書き換えしない（§15.4の原則を維持）。
- 品質状態バージョンのみの変化（v1.3.1明確化）: 品質状態のバージョン番号だけが変わり、実効状態が変わらない場合、新しいREVOKED記録もRE-ALLOWED記録も生成しない。バージョン番号はREVOKED生成防止キーの構成要素としてのみ使用され（同一バージョン内での重複生成制御）、遷移トリガーではない。
- 同じ失効条件が継続している場合（v1.3.1明確化）: 同じ失効条件（rule参照が同一）で実効状態が停止のまま変化していない間、REVOKED記録を重複生成しない。継続中の失効状態を無制限に記録しない。ただし新しい失効イベント（次の条件）を見落とさないことを、次の2項の規則で保証する。
- RE-ALLOWED後の再失効（v1.3.1明確化）: 一度RE-ALLOWEDされた後に再び失効した場合（同一条件・異なる条件のいずれでも）、必ず新しいREVOKED記録を生成する。過去のREVOKED記録は再失効の根拠にせず、新しい失効イベントとして記録する。
- 異なる失効条件が発生した場合（v1.3.1明確化）: 異なる失効条件（rule参照が異なる）が発生した場合は、その条件に対する新しいREVOKED記録を追加する。失効条件ごとの記録はappend-onlyで残り、後からの失効条件が前の失効記録を置き換えない。Current Eligibilityの判定は、継続中の失効条件のすべてを評価の対象とする。
- 復旧後の再許可条件: データが復旧した場合（例: UNAVAILABLE→VALID）も、過去のREVOKED記録や過去のALLOW記録は再許可の根拠にならない。Current Eligibilityの完全な再評価（§15.4.4）を必須とし、Consumer Policyの全条件を満たした場合のみ、新しいRE-ALLOWED記録として追加する。再評価に失敗または記録不能な場合は、利用停止のままとする（§15.4.7）。
- append-only履歴の維持: 上記の遷移・失効・再許可のすべては新しい記録として追加する。過去の記録を上書き・削除しない。REVOKED生成防止キーは生成制御（記録すべきか否かの判定）にのみ使い、既存記録の参照・比較は許すが更新・削除は行わない。

#### 15.4.6 判定タイミングと記録量（v1.2新規）

Current Eligibilityの検査は、データの利用直前に必ず行う。ただし、全イベントごとに無制限に新しい履歴レコードを生成する設計にはしない。

- 通常の利用判定（Current Eligibilityの検査）と、履歴上の状態遷移（ALLOW→REVOKED、REVOKED→RE-ALLOWED等）を区別する。
- 状態遷移・失効・再許可は監査可能な記録として残す。
- 同じ条件・同じ状態の繰り返し判定で、同じ結果が得られる間は不要な履歴レコードを増やさない。
- REVOKED記録の生成は§15.4.5の判定ルール（v1.3.1: 実効状態の変化または失効条件の変化がない限り新規生成しない）に従う。同じ失効状態の継続中にレコードを増やさない一方で、新しい失効イベントは必ず記録する。
- 記録に必要な保存先が利用不能な場合、許可を成立させない（fail-closed）。

#### 15.4.7 Fail-Closed（v1.2新規）

Eligibilityの現在状態を確認できない場合は不許可とする。特に以下は厳格に適用する。

- Strategy Signal
- Paper Trading
- Risk Valuation
- Order Book Executable Estimate
- Live Order Eligibility

Live Order Eligibilityは引き続き初期実装対象外であり、Market Dataの品質状態や過去の許可記録から推定してはならない（v1.0から維持）。

- 判定に必要なevidenceが欠けている場合、安全な動作は not permitted（fail-closed）とする（v1.1から維持）。
- 品質状態の変化のみからeligibilityを自動更新してはならない（v1.1から維持）。ただしこれは「履歴の自動書き換え禁止」を意味し、Current Eligibilityの再評価は品質状態とポリシーを参照して行われる（§15.4.4）。

#### 15.4.8 必須テスト（v1.2新規）

Eligibility有効性管理について、少なくとも次のテストを必須とする。

1. VALID時にALLOWとなった後、STALEになった場合にCurrent Eligibilityがnot permittedとなり、利用が停止されること。
2. VALID時にALLOWとなった後、INVALIDになった場合にCurrent Eligibilityがnot permittedとなり、利用が停止されること。
3. Feedが復旧しても、過去のALLOW記録だけではCurrent Eligibilityが成立しないこと（再評価が必須であること）。
4. 再評価による再許可が、新しいRE-ALLOWED記録として残ること。
5. Policy Versionが異なる古いALLOW記録を、現行ポリシーの許可として使用しないこと。
6. Eligibility記録の保存先が利用不能な場合に、許可が成立しないこと。
7. 過去のEligibility判断記録が上書き・削除されないこと（append-only）。
8. 品質状態の変化だけで過去の履歴レコードが書き換わらないこと。
9. （v1.3）対象の品質状態がSTALE / INVALID / UNKNOWN / UNAVAILABLEである場合、Consumer別の利用可否が§15.4.2の表に従って評価されること（特に厳格Consumerは全ケースで停止、Backtestはdegradedで不許可）。
10. （v1.3）GUIの警告付き表示が存在しても、厳格Consumerの利用が許可されないこと（表示と利用停止の区別）。
11. （v1.3）同じ失効条件で実効状態が変化していない間、REVOKED記録が重複生成されないこと（§15.4.5の判定キー）。
12. （v1.3）復旧後に完全な再評価なしで利用が許可されず、再許可が新しいRE-ALLOWED記録としてのみ残ること。
13. （v1.3）Researchの条件付き利用でcaveat記録が必須であり、Backtest入力がdegraded品質状態で許可されないこと。
14. （v1.3.1）品質状態のバージョン番号だけが変わり実効状態が変わらない場合、新しいREVOKED記録が生成されないこと（§15.4.5: バージョンは遷移トリガーではない）。
15. （v1.3.1）RE-ALLOWED後に再び失効した場合（同一条件・異なる条件のいずれでも）、必ず新しいREVOKED記録が生成されること（§15.4.5）。
16. （v1.3.1）異なる失効条件が発生した場合、条件ごとのREVOKED記録がappend-onlyで追加され、既存の失効記録が置き換わらないこと（§15.4.5）。

### 15.5 Gap lifecycle

A gap record includes:
- gap ID;
- feed / instrument / data type;
- start and end time or unknown boundary;
- detected_at;
- last known good event;
- first subsequent observed event;
- detection method;
- backfill attempt history;
- recoverability status;
- affected dataset versions;
- consumer impact;
- resolution event/reference.

States:
- `OPEN`
- `BACKFILL_PENDING`
- `PARTIALLY_RECOVERED`
- `RECOVERED`
- `UNRECOVERABLE`
- `NOT_APPLICABLE` (only where a session calendar proves no data was expected)

A gap cannot be closed merely because the connection is healthy again.

## 16. Deduplication, idempotency and corrections

### 16.1 Provider-native identity

Preferred dedupe identity:
1. provider event ID + venue/product scope;
2. documented provider sequence + feed scope;
3. documented natural key with sufficient uniqueness;
4. if none exist, source-specific conservative identity plus raw hash and ingest context.

Do not use timestamp-only keys where multiple trades/events can legitimately share the same timestamp.

### 16.2 Idempotent ingestion

Replaying the same raw artifact should not create a second logical event when a documented identity exists. The raw artifact itself remains recorded as an ingestion attempt/source evidence.

### 16.3 Conflicting duplicates

If the same provider ID appears with different payloads:
- preserve both raw payloads;
- flag `DUPLICATE_ID_PAYLOAD_CONFLICT`;
- do not arbitrarily choose one;
- quarantine or mark the logical record invalid pending review;
- create an append-only resolution record if adjudicated.

### 16.4 Late events and corrections

A late execution or provider correction:
- is appended as a new event;
- links to the prior affected record where possible;
- triggers affected bar/projection recomputation under a new version;
- preserves prior output and reason for supersession;
- records the maximum affected time range.

Do not edit historical raw events or rewrite previously exported evidence.

## 17. Storage and retention architecture

### 17.1 Raw layer

- gzip NDJSON according to the approved Phase 1-A/B baseline.
- Preserve provider payload and ingest envelope.
- Store append-only.
- Include file/artifact content hash and manifest.
- Rotate files by a deterministic policy (date/feed/size), with atomic finalization.
- An incomplete file after crash must be marked incomplete and recovered/closed through a verified procedure.

### 17.2 Normalized layer

- Parquet datasets according to the existing baseline.
- Partition by a declared combination of date, venue/provider, instrument and data type where appropriate.
- Avoid partition explosion from high-cardinality fields.
- Preserve exact Decimal-compatible values; no float conversion.
- Record schema and normalizer version in dataset metadata/manifest.
- Corrections produce new dataset versions or append-only correction records.

### 17.3 Relational metadata and coordination

- SQLite WAL and one `SQLiteWriteCoordinator` per approved baseline.
- Metadata tables should index feed, mapping, ingest manifest, coverage, quality incidents, adapter versions and processing watermarks where the existing migration contract permits.
- Do not add tables or alter existing SQL without a reviewed migration.
- DuckDB remains read-only for analytics over Parquet as specified by the baseline.
- The market-data collector must not create a second competing authoritative store.

### 17.4 Retention policy

Retention is defined separately for:
- raw payloads;
- normalized events;
- derived candles;
- quality incidents;
- connection/session logs;
- provider metadata snapshots;
- data manifests;
- exported research datasets.

Provider retention limitations and licensing may constrain storage or redistribution. A legal/data-entitlement review is required before long-term storage or sharing beyond the permitted use.

### 17.5 Storage durability and recovery protocol (v1.1 addition)

Raw Archive、Event Ledger、Normalized Dataset（Parquet）、Read Models / Projectionsの保存関係は以下のように定義する。

```text
[Raw Ingest Envelope] --> [Raw Archive (gzip NDJSON, append-only, hashed)]
        |                         |
        v                         v
[Event Ledger (append-only, existing v11.4.3 contract)]
        |                         |
        v                         v
[Normalized Dataset (Parquet, versioned, manifest-hashed)]
        |                         |
        v                         v
[Read Models / Projections (rebuildable, watermarked)]
```

各layerは独立にrecovery可能とする。複数ストレージ間の原子的なトランザクションが成立すると仮定してはならない。整合はmanifest・hash・watermarkによる検証でのみ主張する。

#### 17.5.1 保存処理の成功条件

- Raw: payloadとenvelopeが完全に永続化され、content hashとmanifest entryが記録された後のみdurable evidenceとする。書きかけfileはdurableでない。
- Ledger: 既存Event Ledger契約に従いappend transactionがcommitされた後のみ成功。
- Parquet: file書き込みが完了し、footer/metadataとmanifest hashが記録された後にのみquery-visibleとする。
- Read Models / Projections: 上流layerから決定論的に再構築可能であり、build watermarkが整合していることを条件とする。

「部分保存」状態は「保存完了」と区別可能でなければならない。

#### 17.5.2 保存途中でのプロセス停止と再起動時の検出

- 書き込み途中のfileは、明示的なincomplete marker（例: 未commitのmanifest、tmp/incomplete命名、未記載のfooter）により不完全であることを検出可能にする。
- 再起動時は、未完了のmanifestとincomplete fileを走査し、未処理として下流へ流さない（§19.4のstartup recoveryに統合）。
- 未完了処理の再実行は、raw hash / provider-native identity-basedの冪等性（§16.2）に従う。

#### 17.5.3 RawとLedgerの整合性確認

- 再起動および定期検査で、raw artifactのhashとmanifestを検証する。
- Ledger eventが参照する`raw_ingest_id`の実在を検証し、orphan（Ledgerにのみ存在）とmissing（Rawに欠落）を検出する。
- 不整合はintegrity incidentとして記録し、影響範囲の再処理またはquarantineを行う。黙って受理しない。

#### 17.5.4 Parquetの不完全書き込み検出

- footer/metadata検証とmanifest hashにより、不完全Parquet書き込みを検出する。
- 不完全なpartitionは`UNAVAILABLE`として扱い、Raw/Ledgerから再構築する。部分的なvisibilityを許可しない。

#### 17.5.5 Projectionの再構築

- Read Models / Projectionsは、宣言されたversionのRaw/Normalized layerから再構築する。
- 再構築はwatermark基準で行い、中間状態をconsumerへ公開しない。
- 再構築完了前のdependency利用はfail-closedとする。

#### 17.5.6 再処理時の冪等性

- 同一raw artifactの再処理は、documented identityがある限り重複論理イベントを作成しない（§16.2）。
- 再処理は新しいevidenceとして記録し、既存のraw recordやexport済み証跡を書き換えない。

#### 17.5.7 HashおよびManifestの検証

- 全layerのcontent hashとmanifest整合を、再起動時および定期検査で検証する。
- hash不一致はcorrupted artifactとしてquarantineし、再取得（provider retention内）または再処理の判断を行う。判定不能の場合は影響範囲をfail-closedとする。

#### 17.5.8 Disk Fullなどのストレージ障害時の動作

- storage failure発生時、collectorは無制限にストリームを消費して破棄してはならない（§12.2を継承）。
- 影響feedを`DEGRADED` / `UNAVAILABLE`とし、新規永続化を停止する。
- 依存するconsumerは品質要件を満たせないとしてfail-closedする（§2.6の伝播規則）。
- 容量確保のために既存artifactを自動削除しない。削除は別途承認された運用操作のみ。
- storage recovery完了の証拠（検証結果記録）なしに収集を再開しない。

#### 17.5.9 正本と各レイヤーの役割（v1.2新規）

以下の役割を明文化する。新たな正本ストアは設けない。

- **Raw Archive**: 受信した元データの不変な証拠（immutable evidence）。
- **Event Ledger**: 既存v11.4.3契約に従うappend-onlyの内部イベント記録。正本であり続ける（§17.5の図に従う）。
- **Normalized Dataset**: RawおよびLedgerから再生成可能な正規化データ。正本ではない。
- **Read Models / Projections**: 再構築可能な読み取り用データ。正本ではない。

#### 17.5.10 RawとLedgerの標準保存順序（v1.2新規）

標準処理は次の順序とする。この順序はRawとLedgerの間に分散トランザクションが存在することを意味しない。各段階の完了状態は独立して検証可能でなければならない。

1. Ingest Envelopeを受信する。
2. 安定した`raw_ingest_id`を割り当てる。
3. Raw payloadとEnvelopeを一時ファイルへ書き込む。
4. ファイルの完全性とcontent hashを検証する。
5. Raw artifactをdurableな状態として確定する。
6. Raw manifest entryを確定する。
7. 既存Event Ledger契約に従い、Raw参照（`raw_ingest_id`）を持つイベントをcommitする。
8. Ledger commitの成功後に、下流（Normalized Dataset等）の正規化処理対象として扱う。

**v1.3追加: 耐久性要件（steps 3〜6）**

- Raw artifactのdurable確定（step 5）には、ファイル操作のatomicityを必須とする。一時ファイルへ書き込み、検証完了後に正規パスへのatomic renameで確定する。
- durableとみなす前に、ファイル内容のflushとfsync（またはOSが保証する同等のdurability operation）を完了すること。OSキャッシュ上ののみ存在するデータはdurable evidenceとしない（§17.5.1と整合）。
- rename先のディレクトリエントリも同様にflush / fsyncし、リブート後にdirectory stateとして参照可能であることを保証する。
- 上記の充足は実装レベルの事項であるが、検証は必須とする（§17.5.14のCase A2テスト、§24.7の障害注入）。
- 障害ケースと停止位置の対応（v1.3.1で修正・統一）: step 5（Raw artifact durable確定）完了後、step 6（Manifest entry確定）完了前に停止する場合が§17.5.11のCase A2である。step 6完了後、step 7（Ledger commit）完了前に停止する場合が§17.5.11のCase Bである。いずれも復旧手順が定義されている。

**v1.3追加: `raw_ingest_id`の割り当て（v1.3.1で補強）**

- `raw_ingest_id`はstep 2で割り当てるが、Raw artifactの識別はID単独に依存させない。生成・再利用・衝突検出の規則は§17.5.12（v1.3追加、v1.3.1補強）に従う。
- IDの構成要素にcontent hashが含まれるため、content hashの計算はstep 2より前（Ingest Envelope受信時、step 1の処理の一部として）行う（v1.3.1明確化。詳細は§17.5.12 item 1a）。これによりID割り当て時にhashが利用可能であることを保証する。
- step 4（書き込み済み一時ファイルのhash検証）は、ID生成時に使用したhashと一致しなければならない。不一致の場合は§17.5.12 item 1bに従い、割り当て済みIDは未使用予約のまま廃止し、quarantineとする。
- ID割り当て後にRaw保存前に停止した場合の扱いは§17.5.12 item 2（v1.3.1補強: 予約情報の永続化・追跡）に従う。

#### 17.5.11 障害パターン別の復旧（v1.2新規）

次のケースを個別に定義する。

**Case A: Raw書き込み途中で停止**

- 一時ファイルを未完了として検出する（§17.5.2のincomplete markerに従う）。
- 完了済みRaw artifactとして公開しない。
- 完全性を確認できないデータは下流へ流さない。
- 再取得可能ならProviderから再取得する。
- 再取得できない場合はGapとして記録する（§15.5のGap lifecycleに従う）。

**Case A2: Raw artifact durable確定後、Manifest entry確定前に停止（v1.3新規）**

§17.5.10のstep 5（Raw artifact durable確定）完了後、step 6（Raw manifest entry確定）完了前に停止するケース。このときFilesystem上にはRaw artifactの実体が存在するが、Manifestには対応entryが無く、durable evidenceとして確認できない状態である。

- 検出方法: 再起動・Recovery時に、Filesystem inventory（raw保存領域のディレクトリ走査と各ファイルのhash計算）をManifestと照合し、Manifestに存在しないRaw artifactをisolated artifact（未確定Raw）として検出する。ファイルの存在のみを「完了済み」として扱わない。
- 照合方法（双方向）: (a) Manifestに記載されFilesystemに実体が無い→Case D（Raw欠落）として扱う。(b) Filesystemに実体があるがManifestに記載されない→Case A2。(c) 両方に存在するがcontent hash不一致→§17.5.7（quarantine）。照合結果はintegrity inspectionの証拠として記録する。
- 自動削除の禁止: isolated Raw artifactを、容量確保・整理・再試行のいずれの目的でも自動削除しない。削除は別途承認された運用操作のみ（§17.5.8と整合）。
- 安全な再登録手順: isolated Rawについて、(1) 完全性マーカー（tmp/incomplete命名でないこと、§17.5.2）を確認する、(2) content hashを検証する、(3) 検証できる場合は§17.5.10のstep 6以降（Manifest entry確定→Ledger commit→下流処理）を再実行して安全に確定する、(4) 再登録時は既存のID・hashとの重複を§17.5.12の規則で検査する。判定できない場合はquarantineとし、下流へ流さない。
- Case Aとの区別: Case Aは「書き込み途中で停止」（未完了file）、Case A2は「durable確定後・Manifest確定前に停止」（完全なfileだが未登録）である。Case A2のfileはCase Aの未完了markerを持たないため、Manifest照合なしには未確定であることを検出できない。
- 発生自体は正常な停止ポイントであり異常ではない。ただしstep 5の耐久性要件（atomic rename / flush / fsync）が検証されていない場合は、durable確定の信頼性が未確認となるため、§17.5.14のテストで検証すること。

**Case B: Raw manifest entry確定後、Ledger commit前に停止（v1.3.1で停止位置を明確化）**

- 停止位置は§17.5.10のstep 6（Manifest entry確定）完了後、step 7（Ledger commit）完了前である（Case A2との境界: Manifest entryの有無）。
- Raw artifactとmanifestを保持する。
- Ledgerに対応するイベントが存在しないことを確認する。
- `raw_ingest_id`を使って再処理する。
- 同じRaw artifactから重複した論理イベントを作成しない（§17.5.12）。
- 再処理の履歴を追跡可能にする。

**Case C: Ledger commit後、下流処理前に停止**

- Ledgerを再処理の起点として使用する。
- 対応するRaw artifactの存在とhashを検証する。
- Normalized Datasetを再生成する。
- Projectionはwatermarkを確認して再構築する（§17.5.5）。

**Case D: Ledger参照があるのにRawが存在しない**

- Integrity Incidentとして扱う（§17.5.3）。
- 対象をquarantineする。
- Rawの再取得・復元が可能かを検証する。
- 復旧不能なら影響する用途をFail-Closedにする（§2.6の伝播規則）。
- 欠落したRawを推測で再生成しない。

**Case E: RawはあるがLedger参照が存在しない（orphan Raw）**

- orphan Rawとして識別する。
- 自動的に正常イベントと見なさない。
- Rawの再処理条件を確認し、既存identityとの重複を検査する。
- 再処理可能な場合だけLedgerへの記録を再試行する。
- 判定できない場合はquarantineする。
- Case A2との区別（v1.3.1）: Case A2はManifest entry確定前のdurable window（step 5〜6）の停止であり、FS-only Rawの検出手順はCase A2に従う。Case EはManifest等への登録を伴わない状態でのLedger参照欠落パターンを指し、検出後にCase A2手順（未登録Raw）またはCase B手順（登録済み・Ledger未commit）へ振り分ける。両者は重複せず、停止位置によって復旧手順が異なる。

#### 17.5.12 冪等性と識別子（v1.2新規）

再処理時は、同一Raw artifactを識別できる安定したID（`raw_ingest_id`）とhashを利用する。以下を満たすこと。

- 同じRaw artifactを何度処理しても論理イベントが重複しない。
- 同じProvider Event IDで異なるpayloadが届いた場合は§16.3（duplicate ID conflict処理）に従う。
- 再処理によって過去のイベントを上書きしない。
- 再処理の実行履歴を追跡できる。
- Hashやmanifestの不一致を正常状態として扱わない。

既存のEvent Ledger Hash契約を変更してはならない。

**v1.3追加: `raw_ingest_id`の生成・再利用・衝突検出規則**

1. 生成規則: `raw_ingest_id`は、ingest runを識別する接頭部と、run内の一意な連番、および対応するRaw artifactのcontent hashを組み合わせて構成する。構成の詳細は実装レベルだが、次の条件を満たさなければならない: (a) 同一run内での一意性、(b) 再起動をまたいで安定・追跡可能であること、(c) 同一Raw artifactが再起動後もcontent hashとManifest/Ledger参照により再識別可能であること。IDの形式は既存のEvent Ledger Hash契約を変更しない範囲で定義する。

   1a. （v1.3.1追加）content hashの計算タイミング: content hashはID割り当て（§17.5.10 step 2）より前、Ingest Envelope受信時（step 1の処理範囲内）に計算する。IDの構成要素としてhashを使用するため、ID割り当て時点でhashが利用可能であることをこの順序によって保証する。hashの計算方式是content hashの定義（§17.5の既存hash規則）に従い、LedgerのHash契約には影響しない。

   1b. （v1.3.1追加）step 4検証との一致確認と不一致時の扱い: §17.5.10 step 4で書き込み済み一時ファイルから再計算したhashと、ID生成時に使用したhashを比較し、一致を確認する。不一致の場合、割り当て済みIDは「未使用の予約」として廃止し（item 2の予約追跡規則に従う）、そのデータは破損候補として§17.5.7（quarantine）へ回す。不一致のIDを使ってRawを確定・公開してはならない。再取り込みは新しい試行として新しいIDを割り当てる。
2. ID割り当て後、Raw保存前に停止した場合（未使用予約の追跡）: §17.5.10のstep 2以降かつstep 3〜5完了前に停止したとき、保存済みartifactは存在しない。割り当て済みIDは「未使用の予約」として扱われ、Recovery時にLedgerや下流の参照として使われない。再取得・再取り込みを行う場合は、新しい試行として新しいIDを割り当てる（旧予約は未使用のまま追跡可能に残す）。v1.3.1で以下を追加する。
   - 予約情報の永続化: 予約（ID・run識別子・割り当て時刻・対象のProvider Event参照）は、Event Ledger・既存Schema・SQLのいずれにも依存しないローカルな予約記録として永続化する。ただしこの永続化機構は既存契約に存在しないため、具体的な方式（記録先・形式・fsync要件）は未決定であり、§27.1 item 17として管理する。既存のSchema・SQL・Event Ledger契約を予約の都合で変更してはならない。
   - 再起動後の予約状態の識別: 再起動後は、予約記録・Filesystem inventory・Manifest・Ledger参照を突き合わせ、各`raw_ingest_id`を「(a) 予約のみ（artifactなし・Manifest/Ledger参照なし）」「(b) 保存済み（artifact＋hash一致、Manifest entryあり・Ledger未commit＝Case B / Case A2再登録対象）」「(c) 確定済み（Ledger commit済み）」に分類する。
   - 未使用予約とRaw保存済みIDの区別: 区分は(b)の2条件（artifactの実在とManifest entry）で決める。artifactとManifest entryのどちらかでも欠けるIDは(b)ではなく(a)（未使用予約）として扱い、保存済みデータと誤って同一視しない。
   - 予約情報の喪失時のfail-closed: 予約記録が失われ、IDの状態を(a)/(b)/(c)に特定できない場合、そのIDを再利用・再割り当てしない（衝突検出=item 6の前提を損なうため）。影響範囲はintegrity incidentとして記録し、該当試行の再取り込みは新しいIDでのみ行う。判定不能な状態では該当データをquarantineとしfail-closedとする。
   - 予約IDの再利用・再割り当て条件: 未使用予約IDを別データへ再割り当てしてはならない（予約は廃止し、新試行には常に新IDを割り当てる）。旧予約IDが将来衝突を生じないことを検証手段（item 6、§24.7の障害注入）で確認する。
3. Raw保存後、Ledger commit前に停止した場合のID再利用: artifactは存在しhashで検証可能である。この場合（Case B、およびCase A2の再登録）、同一の`raw_ingest_id`と同一のcontent hashのまま再処理する。新しいIDを割り当てない。重複判定はIDとcontent hashの一致により行う（§17.5.6、§24.8.2のProperty B）。
4. 同一Raw artifactの再処理と重複Provider Eventの区別: 次を区別する。(a) ローカル側の同一Raw artifactの再処理→`raw_ingest_id`とcontent hashにより重複排除し、論理イベントを重複作成しない。(b) 同一内容のProvider Eventが別々の受信として到着→Provider Event identity（§16.2）とduplicate検出の規則（§16.3）に従う処理対象とする。両者を混同してはならない。
5. 同じProvider Event IDで異なるpayloadが届いた場合: §16.3（duplicate ID conflict処理: 両payloadの保持、quarantine、任意の一方をchosenとしないこと）に従う。`raw_ingest_id`による上書き・解決は行わない。
6. ID衝突検出: ID割り当て時および再処理時に、既存の`raw_ingest_id`記録（Manifest・Ledger参照を含む）との衝突を検出する。衝突はintegrity incidentとして記録し、黙って上書き・再利用しない。検出不能な曖昧な状態はquarantineとする。
7. 再起動後の識別可能性: 再起動後も、同一Raw artifactをcontent hashとManifest / Ledger参照により識別できること。IDの文字列だけに依存した識別を禁止する。
8. 重複論理イベントの禁止: 同一Raw artifactの再処理（item 3の経路を含む）で、重複する論理イベントを生成しないこと。検証は§24.8.2（Property B）および§17.5.14のテストによる。

payload hashだけを万能な識別子として扱わない。hash一致は必要条件ではあるが、Provider Event identity、`raw_ingest_id`、Manifest / Ledger参照との突き合わせを併せて判定する（§16.2参照）。既存のEvent Ledger Hash契約は上記のいかな場合でも変更しない。

#### 17.5.13 Recovery完了条件（v1.2新規）

Recovery完了とみなすには、少なくとも次の条件を満たすこと。

1. 対象Raw artifactの完全性が確認されている。
2. Raw manifestとcontent hashが一致している。
3. Ledger参照との対応が確認されている。
4. 未処理Rawの処理状況が明確である。
5. Parquetのfooterとmanifestが検証されている。
6. Projectionのwatermarkが宣言された上流データと一致している。
7. 未解決GapおよびIntegrity Incidentが明示されている。
8. 影響するConsumerのCurrent Eligibilityが再評価されている（§15.4.4）。
9. （v1.3）Filesystem inventoryとManifestの整合性が確認されている（双方向照合: Manifest未記載のisolated Raw、Raw欠落、content hash不一致のすべてを検出・処理済みであること。§17.5.11 Case A2 / Case D / §17.5.7）。

復旧完了を証明できない場合は、該当用途を停止したままにする。

#### 17.5.14 必須テスト（v1.2新規）

Storage Recoveryについて、少なくとも次のテストを必須とする。

- Raw確定前の強制停止（Case A相当の検証）。
- Raw確定後、Ledger commit前の強制停止（Case B。v1.3.1: 停止位置はstep 6完了後・step 7完了前であり、Case A2（step 5〜6前）と区別すること）。
- Ledger commit後、Normalized Dataset生成前の強制停止（Case C）。
- Parquet footer生成前の停止（§17.5.4）。
- Manifest更新前の停止。
- Raw orphan検出（Case E）。
- Ledger-only参照検出（Case D）。
- Hash不一致（§17.5.7）。
- 同じRecoveryの複数回実行（冪等性・§17.5.12）。
- Recovery中の再起動（§17.5.2）。
- Disk Full（§17.5.8）。
- Recovery不能時のConsumer停止（§17.5.13、fail-closed）。
- （v1.3）Raw durable確定後、Manifest entry確定前の強制停止（Case A2: isolated Rawの検出、双方向照合、再登録手順、および自動削除が起きないことの検証）。
- （v1.3）Filesystem inventoryとManifestの不整合検出（FSのみの実体 / Manifestのみの参照 / hash不一致の3方向、§17.5.11 Case A2・Case D・§17.5.7）。
- （v1.3）`raw_ingest_id`の衝突検出（再起動後に既存IDと衝突する割り当て・再試行で、黙って上書きしないこと、§17.5.12 item 6）。
- （v1.3）ID割り当て後・Raw保存前に停止した場合のRecovery（未使用予約IDが参照されず、再試行で新しいIDが割り当てられること、§17.5.12 item 2）。
- （v1.3）同一Raw artifactの再登録の冪等性（Case A2→再登録の繰り返しで重複論理イベントが生じないこと、§17.5.12 item 8、§24.8.2）。

## 18. Rate governance, backpressure and resource isolation

### 18.1 RateGovernor

A shared RateGovernor must:
- aggregate all requests subject to the same provider rate bucket;
- distinguish IP, API key/account, endpoint and connection limits where documented;
- enforce a conservative internal ceiling;
- maintain reserved budget for health/recovery;
- expose current utilization and block duration;
- apply bounded backoff and jitter;
- record every throttling incident.

Do not assume a provider's published rate limit applies independently to every local client if the docs define it per IP.

### 18.2 Queue design

- Use bounded queues for transport-to-validation and validation-to-storage stages.
- Queue limits must be configured and observable.
- Queue overflow is a data-quality incident, not a benign warning.
- Do not silently drop trade events.
- If raw durable storage cannot keep pace, the collector must mark the affected feed degraded/invalid and take the predefined safe action.
- A memory queue must not be the only copy of a received event.
- Critical streams should not be blocked by optional low-priority data subscriptions.

#### 18.2.1 Queue overflow and backpressure rules (v1.1 addition)

- Queue上限: 各queue（transport-to-validation、validation-to-storage等）の上限は明示的に設定し、設定値と実効値を監視可能にする。上限値の根拠は計測に基づく（§27 item 5）のであり、任意の数値を固定しない。
- Queue使用率監視: 現在depth、使用率、enqueue/dequeue rateをper-feed・per-stageで計測し、GUI / Operationsへ表示する（§23.1のqueue depth項目に統合）。
- Overflow時の処理:
  - 重要データ（trade / execution、board snapshot、health等）を黙って破棄してはならない。
  - overflow発生時はdata loss / delay incidentを記録し、該当feedを`DEGRADED` / `INVALID`としてmarkし、gap record（§15.5）を開く。
  - 明示されたnon-critical drop policyがある場合のみ、optional低優先度データを破棄よい。破棄はcountを記録し、policy versionを参照する。
- データ欠落検知: ingress時点の期待count/rangeと永続化済みcount/rangeを比較し、乖離を検出する。乖離はincidentとして記録する。
- Feed単位の障害分離: 一つのfeedのqueue overflowは、他feedのqueue・connectionへ波及させない（§18.3）。
- Backpressure: raw永続化が追いつかない場合、上流をbounded backoffで減速する。無制限バッファリングは行わない。**REST pollingとWebSocket Pushは通信方式が異なるため、同一のBackpressure処理として扱わない**（方式別の詳細は§18.2.2・§18.2.3参照、v1.2）。
- 再取得・再構築可能性: 欠落区間はprovider retention内（§9.4、§20）で再取得可能か評価し、可能ならbackfill、不可能なら`UNRECOVERABLE_GAP`として記録する。
- 永続化遅延の検知: `received_at`からraw永続化完了までの経過がpolicy上限を超えた場合、persist latencyとして検知・警告する。policy上限の値は計測後に決定する（根拠なき数値を置かない）。

#### 18.2.2 REST pollingのBackpressure（v1.2新規）

REST pollingについては次の処理を定義する。

- Polling間隔の延長（bounded backoff。上限は計測に基づく設定値を使用し、根拠なき数値を置かない）。
- RateGovernor（§18.1）との連携: 減速はRateGovernorの制約と整合させる。
- 未処理Queueの上限監視（§18.2.1のqueue使用率監視に従う）。
- RetryとBackoffの上限: 上限に達した場合は該当feedを`DEGRADED` / `UNAVAILABLE`とし、gapを記録する。
- ProviderのRate Limit遵守（§18.1を継承）。
- 取得できなかった期間のGap管理: **Pollingを止めた期間は、データが存在しない期間として扱わない**。取得不能区間は§15.5のGap lifecycleで記録する。

#### 18.2.3 WebSocket PushのBackpressure（v1.2新規）

WebSocket Pushについては、受信側が任意に配信速度を制御できるとは限らないことを前提に、以下を定義する。

**Provider側にFlow Control機能がある場合**

- 公式仕様で確認できたFlow Controlだけを使用する。
- 未確認の制御方法を仮定しない。
- 制御が有効になったことを確認してから運用する（確認の証拠を記録する）。

**Provider側にFlow Control機能がない場合**

1. Queue使用率とpersist latencyを監視する（§18.2.1）。
2. 事前に定めた安全条件（計測に基づく設定値）を超えた場合、該当Feedを`DEGRADED`にする。
3. 必須データの黙った破棄を禁止する（§18.2.1を継承）。
4. 受信継続によって無制限にメモリを消費しない。
5. 必要に応じて該当Feedの接続を停止する（接続停止はfeed単位で行い、他feedへ波及させない、§18.3）。
6. 切断・再接続区間をGapとして記録する（§15.5）。
7. ProviderのRetention内でBackfill可能か検査する（§18.2.1の再取得・再構築可能性）。
8. 再接続だけでLIVEへ復帰させない（§13.4・§19.3のrecovery検証手順に従い、品質・整合性を確認してから状態を戻す）。

#### 18.2.4 Queue Overflow時の障害記録（v1.2新規）

Queue Overflow時には、次の情報を追跡可能にする。

- Feed ID
- Connection Session ID
- Stage / Queue ID
- 発生時刻
- Queue depth
- Overflow時の使用率
- Ingress count
- Persisted count
- 欠落または遅延の推定範囲
- 対象データ種別
- Gap ID
- Recovery / Backfill結果
- 適用Policy Version

記録できない場合に、障害がなかったものとして扱ってはならない。

#### 18.2.5 障害記録用ストレージも利用不能な場合（v1.2新規）

Storage障害によりIncident Record自体を永続化できないケースを追加する。

- 通常のStorageと同じ障害で同時に失われることを前提とした設計にしない（通常のstorageと独立した障害経路を持つことを要求する）。
- 独立した緊急通知・記録手段を使用できるかを定義する。緊急記録手段が利用可能な場合は、その手段経由で最低限の障害通知（影響feed・時刻・queue状態）を発行し、永続化は後で照合する。
- 緊急記録用の保存領域を設ける場合は、容量・保護・枯渇時動作を別途定義する（領域の確保は§27.1の未決定項目として扱う。根拠なき容量を置かない）。
- 緊急記録も失われた場合、永続化済みであると主張しない。
- その状態では影響Feedと依存ConsumerをFail-Closedにする（§2.6の伝播規則、§15.4.7）。
- 復旧後に障害区間と欠落範囲を照合する（§17.5のrecovery手順、§15.5のGap記録）。

**v1.3追加: 障害ドメインの区別と緊急記録経路の制約**

- 障害ドメインの区別: 通常Storage（Raw / Ledger / Manifest / Parquet等の永続化ストア）と緊急記録経路（緊急通知・緊急記録手段）の障害ドメインを明示的に区別する。両者が同一Diskまたは同一Storage基盤上にある場合、同一障害で同時に失われる可能性があると評価し、その脆弱性を設計上明示する。緊急記録経路を「独立」と呼ぶのは、障害ドメインが分離している場合のみであり、同一ディスク上の別ディレクトリであることから独立性を仮定してはならない。
- 永続化済みか通知のみかの区別: 緊急記録を「永続化済み」と「通知のみ」に明確に区別する。通知のみの場合は永続化済みと主張せず、復旧後の照合が完了するまで未照合として扱う（§27.1 item 16の未決定事項に影響されない範囲で、照合手順は本节に従う）。
- 緊急記録経路が利用不能になった場合の停止範囲: 緊急記録経路自体が利用不能な場合、障害はbest-effortの運用ログ・監視チャネルに記録し、影響Feedを`DEGRADED` / `INVALID`としてmarkする（§18.2.1）。停止範囲は (a) 該当feed（feed単位の障害分離、§18.3）、(b) 依存する厳格Consumer（Strategy Signal / Paper Trading / Risk Valuation / Order Book Executable Estimate / Live Order Eligibility）のfail-closed（§15.4.7）、(c) Eligibility記録の保存不能の場合の許可不成立（§15.4.6）で定義される。黙って収集・利用を継続してはならない。
- 容量・保護・枯渇時動作の管理: 緊急記録領域の容量、保護、枯渇時の動作は未決定事項として§27.1 item 16で管理する。根拠のない数値・閾値を本書では追加しない。枯渇時は「永続化済み」と主張せずfail-closedとする（上記の停止範囲に従う）。
- 復旧後のIncident照合手順: 復旧後、(1) 緊急記録・通知の内容（影響feed・時刻・queue状態）を抽出する、(2) 通常Storageのrecovery結果（§17.5）と突き合わせ、欠落範囲を確定する、(3) §15.5のGap記録と整合させる、(4) 照合済みとしてIncident Recordを確定し、未照合のまま残る項目は未解決Incidentとして明示する。照合不能な場合、該当範囲はfail-closedを維持する。
- Event Ledgerの代替にしない: 緊急記録をEvent Ledgerの代替正本として扱わない。Event Ledgerは既存v11.4.3契約に従う正本であり続ける（§17.5.9）。緊急記録は障害時の一時的な証拠であり、Ledger recordの根拠として直接使用してはならない。

新しい正本ストアを追加してはならない。

#### 18.2.6 必須テスト（v1.2新規）

Queue / Backpressureについて、少なくとも次のテストを必須とする。

1. REST pollingのBackpressure（間隔延長・RateGovernor整合・Gap記録）。
2. WebSocket PushのQueue Overflow（§18.2.4の記録項目すべてが追跡可能であること）。
3. ProviderにFlow Controlが存在しない場合の処理（§18.2.3の1〜8）。
4. Queue満杯時の接続停止（feed単位であること、他feed非波及）。
5. Gap生成とBackfill（provider retention内の評価を含む）。
6. Backfill不能時の`UNRECOVERABLE_GAP`記録。
7. Incident Recordの永続化失敗時の挙動（§18.2.5、fail-closed）。
8. 緊急記録領域の枯渇時の挙動。
9. 他Feedへの障害波及がないこと（§18.3）。
10. 必須データの黙った破棄がないこと。
11. （v1.3）緊急記録経路と通常Storageの障害ドメインが区別され、同一Disk等の同一障害で同時に失われるケースでfail-closed挙動が検証されること（§18.2.5）。
12. （v1.3）緊急記録が「永続化済み」と「通知のみ」として区別され、通知のみの場合に永続化済みと主張されないこと。
13. （v1.3）緊急記録経路が利用不能な場合の停止範囲（feed単位・厳格Consumerのfail-closed）が検証されること。
14. （v1.3）復旧後のIncident照合手順（§18.2.5）が実行され、照合不能時にfail-closedが維持されること。

### 18.3 Isolation

- Separate connection tasks per provider/feed or other explicitly defined failure domain.
- Separate bounded queues by data type where appropriate.
- A heavy order-book stream must not starve trade capture.
- Optional feeds can be disabled without impacting required core feeds.
- A provider-specific parser failure must not crash the process supervising other independent providers.
- Shared Ledger/storage failure is a shared dependency incident and must be handled according to the system-wide fail-closed policy.

## 19. Connection state machine and recovery

### 19.1 Collector states

- `STOPPED`
- `STARTING`
- `CONNECTING`
- `SUBSCRIBING`
- `SYNCHRONIZING`
- `LIVE`
- `DEGRADED`
- `BACKOFF`
- `FAILED`
- `STOPPING`

A state transition must be recorded with reason, timestamp and connection/session identity.

### 19.2 Connection health is not data health

Examples:
- WebSocket connected, no messages received: connection may be open, feed is stale.
- REST request succeeded, payload failed validation: transport healthy, data invalid.
- Ticker recent, executions gap exists: ticker healthy, trade continuity degraded.
- snapshot present, delta continuity unproven: book observation available but not validated.

Do not summarize these distinct states into a single green `CONNECTED` badge.

### 19.3 Reconnect policy

- bounded exponential backoff with jitter;
- maximum backoff and retry budget configured per provider;
- no tight reconnect loop;
- connection close reason captured where available;
- new session ID for each connection;
- all subscriptions re-established and acknowledged;
- per-channel recovery gate;
- gap records opened/updated;
- health checks after reconnect;
- no consumer is told the feed is LIVE until that feed's quality conditions pass.

### 19.4 Restart recovery

At startup:
- inspect incomplete raw artifacts;
- validate file hashes/manifests where available;
- resume from verified cursors only;
- identify gaps since the last durable source watermark;
- run bounded backfill if provider permits;
- otherwise leave the gap unresolved and mark affected datasets;
- verify mappings/capability profile;
- do not claim zero downtime based only on process restart success.

## 20. Historical backfill and data coverage

### 20.1 Backfill manifest

Each backfill run records:
- `backfill_run_id`
- provider/feed/instrument
- data type
- requested start/end or cursor bounds
- actual returned coverage
- first/last provider event IDs
- request count and rate-limit events
- retry attempts
- retention/entitlement constraints
- missing intervals
- dedupe results
- completion status
- adapter/parser version
- raw artifact IDs and hashes

### 20.2 Coverage states

- `COMPLETE_WITHIN_DECLARED_SCOPE`
- `PARTIAL`
- `GAP_PRESENT`
- `UNRECOVERABLE`
- `UNKNOWN`
- `NOT_REQUESTED`

`COMPLETE_WITHIN_DECLARED_SCOPE` means only that the provider and collector evidence support the declared interval and data type. It does not imply that the provider itself contains every possible market event.

### 20.3 No fabricated history

If a provider has no historical endpoint for a specific feed, the system cannot generate historical trades/books from current snapshots. Missing history remains missing.

If a second provider is used to fill a historical gap, those records retain their original provider identity and are not relabeled as bitFlyer data. Cross-provider splice requires a separately defined methodology and must be visible to Backtest and Research users.

## 21. Multi-venue expansion policy

### 21.1 Add one provider/venue at a time

Each addition is a distinct work package:
1. legal/data entitlement check;
2. official API documentation review;
3. instrument and market type identity mapping;
4. capability profile;
5. adapter contract;
6. raw fixture capture;
7. parser/normalizer tests;
8. RateGovernor and connection-limit configuration;
9. failure/reconnect/backfill test;
10. data-quality thresholds;
11. GUI visibility;
12. Backtest suitability review;
13. operational acceptance.

No generic adapter abstraction alone authorizes a new provider to be switched on.

### 21.2 Crypto spot

Market-specific concerns:
- 24/7 operation;
- base/quote conventions;
- quantity increments and fee asset;
- venue custody and outage risk;
- order-book depth/sequence semantics;
- token/network migrations and asset identity;
- exchange-specific symbol aliases.

### 21.3 Equities

Required provider/model capabilities before enabling a market:
- exchange session calendars, holidays and early closes;
- pre-market / post-market policy;
- auctions and opening/closing crosses;
- halts and trading pauses;
- point-in-time instrument universe;
- splits, dividends, rights, spin-offs and symbol changes;
- delistings and survivorship controls;
- delayed vs real-time entitlement;
- bid/ask, consolidated tape and venue-specific quote semantics;
- lot size and price bands where applicable.

A current ticker endpoint alone is insufficient to certify an equity dataset for Backtest.

### 21.4 FX

Required capabilities:
- currency pair convention;
- bid/ask vs mid distinction;
- provider/dealer-specific quote stream;
- session and rollover calendars;
- holiday schedules;
- spread and financing/rollover model;
- lot/pip definitions;
- liquidity fragmentation and venue attribution.

A single universal FX price must not be assumed to exist.

### 21.5 Derivatives / CFD / perpetual / futures

Required metadata:
- contract type;
- multiplier;
- expiry or perpetual status;
- settlement currency;
- funding/financing;
- index/mark/last price distinctions;
- margin and liquidation semantics;
- position mode and contract quantity unit.

Spot and derivative instruments must not share a canonical instrument ID.

## 22. Cross-provider price comparison and FX conversion

### 22.1 Price comparison

Before comparing two prices, verify:
- same canonical instrument or explicitly comparable instrument pair;
- same product type;
- compatible quote currency;
- same price semantics (last, bid, ask, mid, mark, index);
- timestamp comparability;
- delay status;
- market session status;
- source quality and entitlement.

If these conditions are not met, label the values `NOT_DIRECTLY_COMPARABLE`.

### 22.2 No silent source blending

Do not average venue prices, splice candles, or choose the “best” current price without a separately approved valuation methodology. Market-specific strategy execution always uses the source and venue declared by that strategy/adapter.

### 22.3 FX conversion

Currency conversion is its own feed/domain:
- base currency;
- quote currency;
- bid/ask/mid semantics;
- provider;
- event and received timestamps;
- rate source and version;
- freshness;
- conversion direction.

For conservative liquidation/valuation:
- conversion policy must be defined by Accounting/Risk;
- do not automatically use mid price for liquidation estimates;
- if the FX quote is stale or unavailable, affected base-currency exposure/PnL is unavailable or degraded;
- never invent a fallback exchange rate.

## 23. Operational monitoring

### 23.1 Per-feed metrics

- connection state;
- last successful connection;
- connection uptime;
- reconnect count;
- last message receive time;
- message rate;
- parse success/failure counts;
- schema mismatch count;
- queue depth;
- dropped message count (must remain zero unless explicitly documented non-critical drop policy);
- raw archive latency;
- normalization latency;
- provider event to receipt latency where timestamps permit;
- rate-governor utilization;
- retry count;
- backfill status;
- current quality state;
- gap count / oldest open gap.

### 23.2 Alerts

Critical:
- raw persistence failure;
- event drop / queue overflow on required stream;
- unexpected instrument mapping;
- schema mismatch affecting required event;
- unresolved data gap affecting a live/paper strategy input;
- system clock outside tolerance;
- repeated provider disconnect / backoff exhaustion;
- storage or Ledger unavailable.

Warning:
- elevated latency;
- rate budget nearing configured ceiling;
- intermittent REST failure;
- ticker lag while executions remain current;
- historical backfill partial;
- provider docs/profile version changed.

### 23.3 GUI integration

GUI Data Quality and System Health must surface:
- provider/feed identity;
- product/instrument;
- connection session;
- freshness and continuity state;
- source timestamp availability;
- sequence availability;
- missing-data intervals;
- rate-governor status;
- backfill recoverability;
- adapter/parser version;
- relevant raw artifact and event IDs.

Never show only a generic `API Connected` status.

## 24. Test strategy

### 24.1 Contract tests

For every Adapter:
- valid payload fixtures;
- unknown extra fields;
- missing required fields;
- unknown enum values;
- malformed JSON;
- null/empty values;
- invalid numeric values;
- timestamp parsing and timezone;
- unsupported product;
- source mapping mismatch;
- provider API error responses;
- pagination boundaries;
- rate-limit response handling.

### 24.2 Data correctness tests

- Decimal precision preserved;
- base/quote/quantity units correct;
- source ID and canonical instrument mapping correct;
- provider event time not replaced by received time;
- missing sequence remains null;
- duplicate detection does not merge distinct events;
- repeated ingest is idempotent;
- conflicting duplicate is quarantined;
- late event creates a correction path;
- normalized output can be regenerated from raw fixtures.

### 24.3 WebSocket tests

- connect / subscribe / acknowledgement;
- unexpected close;
- network interruption;
- delayed heartbeat;
- no-message stale feed;
- duplicate message;
- out-of-order provider message where possible;
- unknown channel message;
- reconnect and resubscribe;
- missing event interval;
- connection session rollover;
- queue overflow;
- storage outage while stream active.

### 24.4 Order book tests

- snapshot initialization;
- unsorted levels;
- delta add/update/delete;
- `size = 0` deletion;
- `price = 0` special handling;
- malformed level;
- duplicate delta;
- disconnect invalidation;
- restart reset;
- snapshot recovery;
- unverified continuity never promoted to validated;
- stale book restrictions enforced by consumers.

### 24.5 REST/backfill tests

- count/before/after pagination;
- repeated page;
- provider retention boundary;
- partial page / timeout;
- rate limit and backoff;
- overlapping backfill;
- unfillable gap;
- no event time / no sequence;
- API schema change;
- source response with unexpected market type.

### 24.6 Cross-market tests (future)

- Spot vs CFD same base/quote remain distinct;
- symbol alias mapping is effective-dated;
- equity split does not rewrite raw price history;
- FX bid/ask direction conversion;
- session calendar prevents false missing-bar alerts during closed periods;
- stale conversion quote invalidates affected converted valuation.

### 24.7 Fault injection

- DNS failure;
- TLS failure;
- provider timeout;
- provider maintenance;
- 429 / rate-limit block;
- 5xx error storm;
- host clock skew;
- process restart;
- disk full;
- filesystem permission error;
- SQLite writer lock/backlog;
- network partition;
- corrupted raw artifact/hash mismatch.

v1.1で追加するfault injection受入基準（§24.7への追加項目）:

- Raw保存後のプロセス強制停止（manifest commit前 / 後、両ケース）
- Ledger保存後のプロセス強制停止（commit前 / 後、両ケース）
- Parquet書き込み途中の停止（footer未完了・manifest未record）
- Disk Full（既存項目の強化: 影響feedのfail-closedと自動削除禁止の検証を含む）
- Queue Overflow（必須streamでのdata loss incident記録、黙破棄しないことの検証）
- Provider切断と再接続（gap record作成、reconnectだけでLIVEに戻さないことの検証）
- Clock Skew（host clock歪み時のquality warningとtime-sensitive evaluation停止の検証）
- Duplicate ID Payload Conflict（§16.3: 両payload保持、quarantine、任意のchosen一方にしないこと）
- Provider Failover（§12.6: 条件未充足時の用途停止、追跡項目の完全性）
- Unknown Capability（`UNKNOWN`を`SUPPORTED`として扱わないこと、`UNSUPPORTED`応答の検証）
- Consumer Eligibilityの誤許可防止（品質状態のみによる自動許可が起きないこと。特にLive Order Eligibility。§15.4.4）
- （v1.3）Orphan Raw（Manifest未記載のdurable Raw）検出（§17.5.11 Case A2: 双方向照合、再登録の冪等性、自動削除が起きないことの検証）
- （v1.3）`raw_ingest_id`衝突（再起動後の既存IDとの衝突検出、§17.5.12 item 6: 黙って上書きしないこと）
- （v1.3）緊急記録経路と通常Storageの同時障害（§18.2.5: 障害ドメイン分離の評価、永続化済みと主張しないこと、fail-closed範囲の検証）

### 24.8 Property-based and replay testing scope (v1.1 addition, v1.2 revision)

既存baselineのHypothesis（Property-based Testing）を以下に適用する。v1.1では「冪等性」と表現していた性質を、v1.2では**Determinism・Idempotency・Replay Reproducibilityの3つの独立した特性**として分離して定義する。

#### 24.8.1 Property A: Determinism（決定性）（v1.2再定義）

同一Raw artifact、同一Normalizer Version、同一設定から、同一のCanonical Eventが生成されること。v1.1の「normalize / parseの冪等性: 同一raw入力から同一のcanonical eventが再現されること」は、主としてこの性質を指す。

検証対象:

- Decimalの精度（float変換なし、Decimal保持）
- Timestampの意味（どの時刻字段が何を表すか）
- Unit（base / quote / quantity unitとscale。変換過程で失われないこと）
- Instrument Mapping
- Canonical Serialization
- Normalizer Version

#### 24.8.2 Property B: Idempotency（冪等性）（v1.2再定義）

同じRaw artifactを複数回処理しても、同じ論理イベントが重複作成されないこと。

検証対象:

- Provider-native identity（§16.2のidentity定義）
- Raw hash
- Ingest ID（`raw_ingest_id`）
- 再起動後の再処理（§17.5.2、§19.4）
- 重複受信
- Backfillとの重複（§20）
- （v1.3）isolated Raw（Case A2）の再登録を含む再起動後再処理（§17.5.11、§17.5.12 item 8: 再登録の繰り返しで重複論理イベントが生じないこと）

#### 24.8.3 Property C: Replay Reproducibility（Replay再現性）（v1.2新規）

永続化されたRaw artifactを再生した場合、指定Normalizer Versionに対応する結果を再現できること。

- Normalizer Versionが異なる場合は、異なる出力を許容する。
- 旧バージョンの結果を上書きしない（再実行結果は新しい検証結果として記録する）。

#### 24.8.4 その他のproperties（v1.1から維持）

- dedupe性: 重複ingestが論理イベントを重複作成しないこと（identity定義の範囲内。Idempotencyの検証対象に包含）。
- order book整理の不変条件: 内部sort後もraw配列のprovider orderが保持されること。
- gap検出のsoundness: 根拠なく`COMPLETE_WITHIN_DECLARED_SCOPE`や`NO_TRADES_CONFIRMED`を生成しないこと。
- eligibilityのmonotonicity禁止: 品質state変化のみでeligibility記録が自動書き換わらないこと（§15.4を参照。Current Eligibilityの再評価とは別概念）。

#### 24.8.5 Replay Testing（v1.1から維持・拡張）

- 永続化済みraw artifactの replay による正規化結果の再現（normalizer versionを記録した上でbyte-level consistencyを確認）。
- crash recoveryシナリオ（§17.5.2、§17.5.10〜§17.5.13、§19.4）の再現: 強制停止ポイントごとの復旧手順テスト。
- reconnect / gapシナリオ（§9.7、§13.3、§19.3）の再現。
- backfill・retention境界シナリオ（§9.4、§12.3、§20.1）の再現。

#### 24.8.6 必須テスト（v1.2新規）

- Determinism Property Test（§24.8.1）
- Idempotency Property Test（§24.8.2）
- Replay Reproducibility Test（§24.8.3）
- Recovery中断・再実行Property Test（§17.5.11、§17.5.12: 同じRecoveryの複数回実行で重複論理イベントが生じないこと）
- Duplicate ID Payload Conflict Test（§16.3: 同じProvider Event IDで異なるpayload）
- Decimal / Unit Preservation Test（§24.8.1の検証対象）
- （v1.3）Orphan Raw検出・再登録の冪等性Property Test（§17.5.11 Case A2、§17.5.12: 同一Rawの再登録を繰り返しても重複論理イベントが生じず、自動削除が起きないこと）
- （v1.3）緊急記録不能時のfail-closed Test（§18.2.5: 緊急記録経路利用不可・枯渇・通知のみで、永続化済みと主張せず停止範囲が守られること）

Property-based testとReplay testは、通常の単体テストに加えてintegration levelでも受入基準とする。

#### 24.8.7 横断整合性確認（v1.3新規）

§15.4（Consumer Eligibility）、§17.5（Storage Recovery）、§18.2（Queue / Backpressure）、§24.8（Property-based / Replay Testing）の相互整合性を確認する。実装時にこの整合性が崩れる変更を行う場合、設計レビューなしに進めてはならない。

確認済みの整合ポイント:

1. **Storage障害時にEligibility記録を保存できない場合**: §17.5.8（storage failure時の新規永続化停止）と§15.4.6（記録に必要な保存先が利用不能な場合の許可不成立）は矛盾しない。storage障害中はCurrent Eligibilityの再評価結果を永続化できないためstrict Consumerはfail-closed（§15.4.7）となり、RE-ALLOWED記録も生成されない。品質状態が復旧しても、記録可能になってから再評価が成立する。
2. **Queue Overflow時にIncident Recordが保存できない場合**: §18.2.4（Incident Record）→§18.2.5（緊急記録経路）→その経路も不能な場合はfail-closed、という順序で整合する。§2.6の伝播規則（DEGRADED/INVALID化）と§15.4.7（strict Consumer停止）が同一の安全動作を指しており、矛盾しない。「障害がなかったものとして扱わない」（§18.2.4）は、緊急経路の失敗時にも適用される。
3. **Recovery後のCurrent Eligibility再評価**: §17.5.13 condition 8（Recovery完了条件にCurrent Eligibility再評価を含む）と§15.4.5の復旧後再許可条件（完全な再評価＋新しいRE-ALLOWED記録が必須）は同じ手順を指し、矛盾しない。Recovery完了の宣告は、strict Consumerについて再評価と記録が完了するまで行われず、その間は利用が停止されたままになる。
4. **Event Ledgerの正本性**: §17.5.9（Event Ledgerが正本）と§18.2.5（緊急記録をEvent Ledgerの代替正本にしない）は整合する。§17.5.11 Case A2の再登録もLedgerの既存契約（v11.4.3）内でのcommitであり、新しい正本を生み出さない。

未決定のまま残る cross-cutting 項目: 緊急記録領域の容量・保護・枯渇時動作（§27.1 item 16）は未決定であり、上記の整合性確認は「枯渇時はfail-closed」という安全な既定動作を前提とする。しきい値を定めた運用開始は未決定事項の決定後とする。

## 25. Acceptance criteria

A provider/feed is accepted for a declared use only when:

1. Provider/API documentation is reviewed and version/date recorded.
2. Data entitlement and retention constraints are understood.
3. Instrument identity and product type are unambiguous.
4. Adapter capability profile is complete for the intended data type.
5. Raw data is persisted before being treated as durable evidence.
6. Raw hash and manifest checks pass.
7. Canonical mapping tests pass.
8. Decimal and timestamp semantics are verified.
9. Missing event time/sequence are preserved as missing.
10. Duplicate and late-event behavior is tested.
11. Reconnect gap behavior is tested.
12. Backfill and retention limitations are documented.
13. RateGovernor is shared across clients in the same rate bucket.
14. Queue limits and overflow behavior are tested.
15. Required consumer-specific quality gate is enforced.
16. GUI displays freshness, source and warnings accurately.
17. No new Private API or order capability has been introduced unintentionally.
18. Failure of this feed is isolated to the correct dependency scope.
19. Data manifests and test evidence are reproducible.
20. Explicit owner approval exists for the declared use.
21. (v1.1) Storage recovery behavior (§17.5) is tested for every storage layer, including incomplete-write detection and idempotent reprocessing.
22. (v1.1) Consumer eligibility decisions (§15.4.3) are recorded append-only with reason, policy version and decision time; no eligibility is derived from quality state alone.
23. (v1.1) Queue overflow and backpressure behavior (§18.2.1) is tested, including data-loss detection and the prohibition on silently dropping critical data.
24. (v1.1) The v1.1 fault-injection acceptance list (§24.7) and the property-based / replay testing scope (§24.8) are satisfied for the declared use.
25. (v1.2) Current Eligibility (§15.4.4) is re-evaluated at the point of data use; a past ALLOW record alone never grants use. Revocation is expressed as a new append-only record (§15.4.5), and the §15.4.8 test list is satisfied.
26. (v1.2) The standard Raw→Ledger save order (§17.5.10) and the per-case recovery procedures (Case A–E, §17.5.11) are implemented and tested, and recovery is declared complete only when the §17.5.13 completion conditions hold.
27. (v1.2) REST polling and WebSocket Push backpressure are handled as distinct mechanisms (§18.2.2 / §18.2.3), and the fail-closed behavior when Incident Records cannot be persisted (§18.2.5) is tested.
28. (v1.2) Determinism, Idempotency and Replay Reproducibility are tested as separate properties (§24.8.6), and the initial-implementation permission levels (Level 0 / 1 / 2, §27.1.1) are enforced before any collection begins.
29. (v1.3) The stop point between Raw durable confirmation and Manifest entry confirmation (§17.5.11 Case A2) has a defined recovery procedure: isolated Raw detection via bidirectional Filesystem-inventory / Manifest reconciliation, safe re-registration without duplication, no automatic deletion, and inventory consistency is a Recovery completion condition (§17.5.13 item 9).
30. (v1.3) `raw_ingest_id` generation, reuse and collision-detection rules (§17.5.12) are implemented and tested; reprocessing the same Raw artifact never creates duplicate logical events, and payload hash alone is never treated as a universal identifier.
31. (v1.3) Per-consumer revocation behavior for STALE / INVALID / UNKNOWN / UNAVAILABLE (§15.4.2) is evaluated according to Consumer Policy, GUI warning display is distinguished from strict-consumer suspension, and duplicate REVOKED records for an unchanged revocation condition are prevented (§15.4.5).
32. (v1.3) The emergency recording path's failure-domain separation (§18.2.5) is evaluated, persistence-vs-notification is distinguished, fail-closed scope when the emergency path is unavailable is tested (§18.2.6 / §24.7), and emergency records are never treated as an alternative source of truth to the Event Ledger.
33. (v1.3) The cross-cutting consistency review (§24.8.7) covering §15.4, §17.5, §18.2 and §24.8 is satisfied: storage failure during eligibility recording, incident recording during queue overflow, and post-recovery Current Eligibility re-evaluation behave consistently without contradiction.

Acceptance for Research/GUI observation does not imply acceptance for Backtest, Paper strategy, Risk valuation, or Live execution. Each stricter use requires additional evidence.

## 26. Implementation sequence (future work only)

### Stage A — Preserve and validate initial bitFlyer Public data foundation
- Review the Phase 1-A/B handoff and current implementation.
- Verify exact endpoint/channel allowlist.
- Confirm timestamp/sequence semantics per endpoint.
- Confirm raw archive and manifest behavior.
- Confirm queue, reconnect, gap and backfill handling.
- Confirm that the current `BTC_JPY` Spot allowlist is explicit.
- Do not expand market universe or add Private APIs.

### Stage B — Canonical metadata and quality
- Instrument / Venue / Provider / Feed registry.
- Versioned VenueInstrumentMapping.
- Provider capability registry.
- Common quality taxonomy and gap lifecycle.
- Data lineage across raw -> normalized -> derived.

Any changes needed to Phase 1-A/B canonical schemas must go through a separate compatibility/migration review.

### Stage C — Multi-feed resilience
- independent feed supervisors;
- shared RateGovernor;
- bounded queues;
- restart recovery;
- per-feed coverage manifests;
- operational metrics and GUI visibility.

### Stage D — First additional provider (future approval required)
Choose only after business, legal, data entitlement and instrument requirements are established. Implement one provider and one market type at a time. Do not activate multiple venues merely to prove the abstraction.

### Stage E — Additional asset classes
Equities and FX each require dedicated calendar, corporate-action/rollover, price semantics, entitlement, unit, accounting and validation contracts.

### Stage F — Portfolio and strategy integration
Only after each Market Data feed is accepted for the exact consumer:
- Backtest;
- Research;
- Paper strategy;
- Portfolio/Risk valuation;
- Live market data (separate certification).

## 27. Open decisions before implementation

The following are intentionally unresolved and must not be guessed by an implementation agent:

1. Exact freshness thresholds for ticker, executions, REST snapshot and each future instrument/timeframe.
2. Required market-data completeness standard for each strategy and consumer.
3. Exact acceptable use of bitFlyer order-book reconstruction while provider sequence/timestamp is unavailable.
4. Whether a second independent public market-data source is required for cross-checking.
5. Exact REST polling schedule and rate-governor internal budget after measuring current load.
6. Raw artifact rotation sizes and retention period.
7. Backfill overlap duration per data type.
8. Historical market-data provider selection for equity and FX backtests.
9. Legal/data entitlement requirements and storage/redistribution rights per provider.
10. Canonical instrument ID format and full instrument metadata schema.
11. Provider-specific clock-skew tolerances.
12. Consumer quality policy for Research vs Backtest vs Paper vs Risk.
13. Criteria for switching to an alternate provider after a venue/feed outage.
14. Data correction / restatement policy for provider corrections.
15. Whether historical order-book replay is required, and its minimum sequence/completeness standard.
16. (v1.3) Capacity, protection and exhaustion behavior of the emergency recording area (§18.2.5). No numeric value is asserted in this document.
17. (v1.3.1) Persistence mechanism for unused `raw_ingest_id` reservations (§17.5.12 item 2): storage location, format and durability requirements. No existing Schema/SQL/Event Ledger contract provides this mechanism; no numeric value is asserted in this document.

Each decision requires recorded evidence, selected option, rejected alternatives, owner, impact and version.

### 27.1 Decision timing classification (v1.1 addition)

上記17項目を、決定すべき時点ごとに分類する。決定責任者はrole placeholderとする（プロダクト／システム名未決定のため、具体名は決定時に割当てる）。数値・閾値は根拠がないため本書では確定しない。

| # | 項目 | 決定タイミング | 決定責任者（role） | 必要な証拠 | 未決定時の安全な動作 |
|---|---|---|---|---|---|
| 1 | Freshness thresholds | 初期実装前に決定 | Data Quality owner | 計測されたevent interval分布、provider docsのupdate behavior、consumer gate要件 | stricter consumer（Strategy Signal / Paper / Risk / Live）への自動許可をしない。表示・観察のみ |
| 2 | Completeness standard per strategy/consumer | Backtest要件確定前に決定 | Strategy owner + Data owner | 戦略ごとの入力要件、coverage evidence、§20のcoverage states定義 | 完全性をclaimしない。Backtest入力は不許可 |
| 3 | Order-book reconstruction acceptable use | 初期実装前に決定 | Data Quality owner + Risk owner | bitFlyer board payloadの公式仕様再確認（§28）、reconnect behaviorのobservation記録 | `BOOK_CONTINUITY_UNVERIFIED` を保持。§13.5の禁止項目を適用（観察のみ） |
| 4 | 第二の独立public sourceの要否 | 追加Provider導入前に決定 | Data owner | cross-check要件、entitlement、provider比較評価 | 単一source caveatを明示。cross-checkを前提とした用途を許可しない |
| 5 | REST polling schedule / rate budget | 初期実装前に決定 | Operations owner | 実負荷計測、provider documented ceiling（§9.5）、headroom要件 | documented ceilingを下回る保守的な間隔・budgetのみ使用（§9.5の既存規則） |
| 6 | Raw rotation sizes / retention | 初期実装前に決定 | Operations owner + Legal owner | disk容量計測、provider retention/entitlement制約（§17.4）、backup方針 | 既存baselineの承認済みrotation方針のみ使用。未承認の削除・短縮はしない |
| 7 | Backfill overlap duration | 初期実装前に決定 | Data owner | late-arrival計測、provider pagination仕様（§9.4） | overlap windowを使わない。完全性をclaimせずlimitationsを記録 |
| 8 | Equity/FX historical provider selection | 株式・FX等の追加前に決定 | Data owner + Legal owner | provider選定評価、entitlement、corporate action対応 capability | 株式・FXは無効（初期対象外）。historyなしにBacktest化しない |
| 9 | Legal/entitlement requirements per provider | 追加Provider導入前に決定 | Legal owner | 各providerの公式利用規約、再配布権、delay classification | 初期承認済みbitFlyer Public範囲のみ。未確認providerのデータを使用しない |
| 10 | Canonical instrument ID format / metadata schema | Stage B/C実施前に決定 | Architecture owner | 既存v11.4.3 schema契約の確認、§4のlogical attributesとの整合レビュー | 自動canonical ID生成をしない。source code + 明示mapping reviewのみ |
| 11 | Provider-specific clock-skew tolerances | 初期実装前に決定 | Operations owner | NTP/同期状態のmonitoring記録、provider timestamp精度の調査 | 任意のtoleranceを適用しない。skew検知時はwarningとし、time-sensitive evaluationをblockする（§8.2のfail-closed） |
| 12 | Consumer quality policy (Research/Backtest/Paper/Risk) | Backtest要件確定前に決定 | Data Quality owner + Strategy owner | §15.4のpolicy表の運用検証、各consumerのgate要件定義 | 最も厳しい共通policy（観察のみ）を適用。strategy / Backtest / Risk利用を許可しない |
| 13 | Alternate provider switching criteria | 追加Provider導入前に決定 | Data owner + Operations owner | §12.6の条件充足checklist、切替drill記録 | failoverしない。障害利用は停止（§12.6） |
| 14 | Data correction / restatement policy | Stage B/C実施前に決定 | Data owner | provider correction behaviorのobservation、§16.4のappend-only規則との整合 | restatementしない。修正は新version / append-only correctionのみ |
| 15 | Historical order-book replay requirement / completeness standard | Backtest要件確定前に決定 | Strategy owner + Data owner | replay要件の定義、§13のcontinuity制約、provider history capability | order bookをBacktest fill入力に使用しない |
| 16 | (v1.3) 緊急記録領域の容量・保護・枯渇時動作（§18.2.5） | 緊急記録経路の運用開始前に決定 | Operations owner | incident発生頻度・規模の計測、通知チャネルのdurability保証、storage基盤の障害ドメイン評価 | 緊急記録の永続化済みと主張しない。枯渇・利用不能時はfail-closed（§18.2.5の停止範囲） |
| 17 | (v1.3.1) 未使用`raw_ingest_id`予約の永続化機構（§17.5.12 item 2） | 初期実装前に決定 | Architecture owner + Operations owner | 既存契約（Schema/SQL/Ledger）に該当機構が存在しないことの確認、候補機構のdurability評価、再起動drill記録 | 予約情報の喪失時はfail-closed（IDの再利用・再割り当てを禁止、該当試行は新IDのみ。§17.5.12 item 2）。既存契約の変更は行わない |

分類の注意:

- 「初期実装前に決定」の項目が未決定の場合でも、Collectorの収集・保存自体は上記の安全動作のもとで開始可能とする（strictな用途のみ停止）。ただし、その「開始可能」の範囲は以下の§27.1.1のLevel 0〜Level 2による。Stage Aは既存実装の確認が中心であり、新しいCollector機能の先行実装を許可する意図ではない。
- 各決定は§27末尾の規則（evidence、selected option、rejected alternatives、owner、impact、versionの記録）に従う。
- 未決定の項目を実装担当者が独自に数値・閾値で補完してはならない。

#### 27.1.1 初期実装の許可範囲（v1.2新規）

初期実装の許可範囲を以下の3段階に分ける。実装担当者は各Levelの条件を自己判断で満たしたと主張してはならず、証拠を記録すること。

**Level 0: 既存実装の調査・検証**

許可:

- 既存Phase 1-A/B実装の読み取り。
- bitFlyer Public APIの現状確認。
- 既存Schema / SQL / Event Ledger / Hash契約の確認。
- 既存Raw ArchiveとManifestの確認。
- テストと不具合の調査。

**Level 1: 限定された観察・収集・保存**

以下の条件をすべて満たした場合のみ許可する。

- v11.4.3との互換性レビュー完了。
- 対象endpoint/channelのAllowlist確定。
- API仕様と利用条件の確認。
- Raw保存とHash検証が可能。
- 既存契約を変更しないことが確認済み。
- 未決定の閾値を独自に補完しない。
- 収集・保存データを観察用途に限定する。

**Level 2: Consumer利用**

Strategy Signal、Backtest、Paper Trading、Risk Valuationなどへの利用は、各Consumerの品質基準とEligibility（§15.4のCurrent Eligibilityを含む）が確定し、受入基準を満たすまで禁止する。

**未決定事項がある場合の扱い**

未決定の数値・閾値を実装担当者が独自に決めてはならない。特に以下を明確にする。

- Freshness threshold未決定: 厳格なConsumer（Strategy Signal / Paper Trading / Risk Valuation / Order Book Executable Estimate / Live Order Eligibility）への提供禁止。
- Completeness standard未決定: Backtest入力禁止。
- Order Book continuity未検証: 観察用途のみ（§13.5の`BOOK_CONTINUITY_UNVERIFIED`制約を維持）。
- Clock skew tolerance未決定: time-sensitive evaluation禁止。
- Queue threshold未計測: 任意の数値で本番相当運用を開始しない。
- Retention未承認: 独自の削除・短縮をしない。

## 28. Official source references checked for bitFlyer adapter facts

The following official documentation was consulted for this design. Provider documentation can change; implementation must re-check it immediately before adapter development or modification.

1. HTTP API documentation: https://lightning.bitflyer.com/docs/api
   - Public endpoints, market list, ticker, board, executions, board state, health, pagination and published API limits.
2. Realtime API overview: https://bf-lightning-api.readme.io/docs/realtime-api
   - Supported WebSocket protocols and realtime continuity behavior.
3. JSON-RPC 2.0 over WebSocket: https://bf-lightning-api.readme.io/docs/endpoint-json-rpc
   - Endpoint, subscribe methods and channel message handling.
4. Ticker channel: https://bf-lightning-api.readme.io/docs/realtime-ticker
5. Executions channel: https://bf-lightning-api.readme.io/docs/realtime-executions
6. Board snapshot channel: https://bf-lightning-api.readme.io/docs/realtime-board-snapshot
7. Board delta channel: https://bf-lightning-api.readme.io/docs/realtime-board
8. Realtime API rate limits: https://bf-lightning-api.readme.io/docs/realtime-api-limit

## Appendix A. Initial bitFlyer source-to-domain map

| Provider source | Provider data | Internal data type | Timestamp / sequence rule |
|---|---|---|---|
| REST `/getmarkets` | Product catalog | `INSTRUMENT_METADATA` | Retrieval time is local; no fabricated event time |
| REST `/getticker` | Ticker, UTC timestamp, tick_id | `TICKER` | Store documented UTC timestamp and tick_id; do not call tick_id a trade sequence |
| REST `/getboard` | bids/asks/mid_price | `ORDER_BOOK_SNAPSHOT` | No documented source event time/sequence in response; retain null and record `received_at` |
| REST `/getexecutions` | Trade history with id/exec_date | `TRADE` | Preserve provider execution ID and event time |
| REST `/getboardstate` | health + product/book state | `MARKET_STATUS` | Retrieval time; preserve health and state separately |
| REST `/gethealth` | exchange health status | `MARKET_STATUS` | Retrieval time; do not merge with board state |
| WS ticker channel | Ticker updates | `TICKER` | Preserve provider timestamp/tick_id; ticker update rate may be limited |
| WS executions channel | Execution batches | `TRADE` | Preserve each provider execution ID and exec_date |
| WS board snapshot channel | Full depth snapshot | `ORDER_BOOK_SNAPSHOT` | No documented sequence/time in listed fields; mark continuity limits |
| WS board delta channel | Price-level changes | `ORDER_BOOK_DELTA` | No documented sequence/time in listed fields; cannot prove continuity solely from local receipt order |

## Appendix B. Non-negotiable safety boundary

本書はMarket Dataの設計基準であり、Private API、注文、出金、資産移動、Live tradingを許可しない。初期実装対象は承認されたbitFlyer Public BTC_JPY Spotデータの範囲に限定する。将来の複数venue・複数asset classへの対応は、各provider / instrument / consumer単位の適格性審査と明示的な承認を必要とする。
