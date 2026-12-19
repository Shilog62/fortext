# MARKET_DATA_MULTI_VENUE_CONNECTIVITY_CHANGELOG_v1_2

- 対象文書: `MARKET_DATA_MULTI_VENUE_CONNECTIVITY_DESIGN_v1_2.md`（文書ID: MDVC-001）
- 改訂: v1.1 → v1.2
- 日付: 2026-12-20
- 性質: 設計書のみの修正（コード変更なし）。実装開始はまだ禁止。

---

## 1. 変更の概要

v1.2は、v1.1の設計における曖昧さ・障害時の不整合・受入基準の不足を解消する改訂である。修正方式は「既存仕様を維持したうえでの必要最小限の追記・明確化」であり、既存の章番号・用語・技術選定・初期対象（bitFlyer BTC_JPY Spot Public API）は一切変更していない。

## 2. 変更した章・節（v1.2で追加・変更したもの）

### 2.1 ヘッダー・§0.2（新規）

- ヘッダーをv1.2へ更新（Version: 1.2、改訂日を2026-12-20 (v1.2)として追記）。
- §0.2「v1.2 revision scope」を新規追加: 変更範囲5項目、非変更事項（v11.4.3契約、Event Ledger正本、章構成、初期対象）、論理レコードのversioned schema change扱い、参照資料5件未取得による互換性確認未完了の明記。

### 2.2 §15.4 Consumer Eligibility（拡張）

- §15.4.3: 「Eligibility Decision Record（履歴）」として再明示。append-only、判定種別（ALLOW / DENY / REVOKED / RE-ALLOWED）の追加、policy version不一致記録の現行許可使用禁止、上書き・削除禁止を明記。
- §15.4.4（新規）: Current Eligibility（実効判定）。データ利用時点での品質状態・ポリシー再評価を必須とし、過去のALLOW記録だけでは利用を許可しないことを定義。再評価入力の一致条件を規定。
- §15.4.5（新規）: Revocation。失効トリガー6項目（必須品質条件未達、FeedのSTALE/INVALID/UNKNOWN/UNAVAILABLE、必須mapping無効、共有Infrastructure利用不能、evidence取得不能、ポリシー変更）を定義。失効は既存記録の更新ではなく新規記録として表現。
- §15.4.6（新規）: 判定タイミングと記録量。利用直前の検査を必須としつつ、通常判定と履歴上の状態遷移を区別。同条件・同状態の繰り返し判定で履歴を増やさない。記録保存先利用不能時は許可不成立。
- §15.4.7（新規）: Fail-Closed。現在状態確認不能時は不許可。厳格適用対象5用途を列挙。Live Order Eligibilityの推定禁止を維持。
- §15.4.8（新規）: 必須テスト8項目。
- §15.4.1（Consumers一覧）、§15.4.2（v1.0 minimum policy表 + Paper Trading行）は変更なし。

### 2.3 §17.5 Storage Recovery（拡張）

- §17.5.9（新規）: 正本と各レイヤーの役割。Raw Archive＝不変な証拠、Event Ledger＝v11.4.3契約に従う正本、Normalized Dataset・Read Models/Projections＝再生成可能。新たな正本ストアを作らないことを明記。
- §17.5.10（新規）: RawとLedgerの標準保存順序（8段階）。分散トランザクションを仮定しないこと、各段階の独立検証可能性を明記。
- §17.5.11（新規）: 障害パターン別復旧 Case A〜E（Raw書き込み中停止／Raw確定後Ledger commit前停止／Ledger commit後下流処理前停止／Ledger参照のみでRaw欠落／orphan Raw）。
- §17.5.12（新規）: 冪等性と識別子（`raw_ingest_id`・hash、重複論理イベント禁止、§16.3 duplicate ID conflict参照、再処理履歴追跡、Event Ledger Hash契約不変更）。
- §17.5.13（新規）: Recovery完了条件8項目。証明不能時は該当用途を停止したままにする。
- §17.5.14（新規）: 必須テスト12項目。
- §17.5.1〜§17.5.8（v1.1）は変更なし。

### 2.4 §18.2.1以降 Queue / Backpressure（拡張）

- §18.2.1: 末尾のBackpressure規則に「REST pollingとWebSocket Pushは同一のBackpressure処理として扱わない」旨の参照を追加（v1.2）。他項目は変更なし。
- §18.2.2（新規）: REST pollingのBackpressure（間隔延長、RateGovernor連携、Queue上限監視、Retry/Backoff上限、Rate Limit遵守、Gap管理。Polling停止期間は「データ不存在」と扱わない）。
- §18.2.3（新規）: WebSocket PushのBackpressure。Flow Controlある場合（公式仕様確認済みのみ使用）とない場合（監視→DEGRADED→黙破棄禁止→メモリ無制限消費禁止→接続停止→Gap記録→Backfill検査→再接続だけでLIVE復帰させない、の8段階）。
- §18.2.4（新規）: Queue Overflow時の障害記録項目13種。記録不能時は「障害なかった」と扱わない。
- §18.2.5（新規）: 障害記録用ストレージも利用不能な場合の処理（独立した緊急記録手段、緊急記録領域の容量・保護・枯渇時動作は別途定義、永続化済みと主張しない、Fail-Closed、復旧後照合、正本ストア追加禁止）。
- §18.2.6（新規）: 必須テスト10項目。

### 2.5 §24.8 Property-based Testing（再定義）

- 24.8.1（Determinism）: v1.1の「normalize / parseの冪等性」を決定性として再定義。検証対象6種（Decimal精度、Timestamp意味、Unit、Instrument Mapping、Canonical Serialization、Normalizer Version）。
- 24.8.2（Idempotency）: 重複論理イベント作成禁止として定義。検証対象6種（Provider-native identity、Raw hash、Ingest ID、再起動後再処理、重複受信、Backfillとの重複）。
- 24.8.3（Replay Reproducibility、新規）: 指定Normalizer Versionへの再現。バージョン異なれば別出力を許容するが旧結果を上書きしない。
- 24.8.4: v1.1のその他properties（dedupe、order book不変条件、gap soundness、eligibility monotonicity禁止）を維持。
- 24.8.5: Replay Testingを維持し、§17.5.10〜§17.5.13への参照を追加。
- 24.8.6（新規）: 必須テスト6種（Determinism / Idempotency / Replay Reproducibility / Recovery中断・再実行 / Duplicate ID Payload Conflict / Decimal・Unit Preservation）。

### 2.6 §27.1 未決定項目分類（補足・追加）

- 分類の注意: 「開始可能」の範囲を§27.1.1のLevel 0〜2に限定し、Stage Aは既存実装確認が中心である旨を明記。
- §27.1.1（新規）: 初期実装の許可範囲。Level 0（調査・検証）／Level 1（限定された観察・収集・保存、7条件）／Level 2（Consumer利用、基準確定まで禁止）。未決定事項6種（Freshness threshold、Completeness standard、Order Book continuity、Clock skew tolerance、Queue threshold、Retention）の各自 Safe default を明記。
- 15項目の分類表そのものは変更なし。

### 2.7 §25 受入基準（追加）

- 基準25〜28を新規追加（Current Eligibility、Raw→Ledger標準順序とCase A〜E復旧、REST/WS Backpressure分離とIncident Record永続化失敗時fail-closed、3 properties分離とLevel 0/1/2適用）。
- 基準1〜24（v1.0/v1.1）は変更なし。

### 2.8 軽微修正（表記）

v1.1から引き継がれた文中の残留異言語表記を修正: 「授权」→「許可」（§0.1）、「单一」→「単一」（§2.6）、「alone」2箇所→「のみ」（§2.6、§24.7）、「unable」→「不能」（§17.5.7）、「use」→「利用」（§27.1表 item 13）。意味・仕様は変更していない。

## 3. 変更していない既存仕様（抜粋）

- Phase 1-A/B handoff v11.4.3のJSON Schema、SQL、Event Ledger、Hash契約（一切変更なし）。
- Event Ledgerを正本とする設計、SQLiteWriteCoordinatorの既存責務。
- 章番号・章構成・用語・技術選定（§3.3を含む）。
- 初期対象: bitFlyer BTC_JPY Spot Public APIのみ。Private / Account / 注文 / 出金API、Live Tradingは追加していない。
- §2.6品質状態水準と伝播規則、§12.6 Provider Failover、§13.1〜§13.5板の連続性制約（`BOOK_CONTINUITY_UNVERIFIED`）、§15.4.1/15.4.2のconsumer一覧とv1.0 policy表、§16.2/16.3/16.4、§17.1〜§17.4、§17.5.1〜§17.5.8、§18.1〜§18.2、§19、§20、§21、§23、§24.1〜§24.7、§26、§28、Appendix A/B。
- 数値・閾値: 新規に数値をいかなる規定も追加していない（すべて計測・証拠ベースの未決定項目として扱う）。

## 4. 制約と留意事項

- 参照資料5件（handoff v11.4.3、`PROJECT_ARCHITECTURE_BASELINE_v1_0.md`、`MULTI_ASSET_ARCHITECTURE_ADDENDUM_v2.md`、`PHASE1_TRANSPARENCY_GUI_DESIGN_ADDENDUM_v1.md`、`TRANSPARENCY_GUI_DETAILED_DESIGN_v1_0.md`）はv1.2作成時点でも未取得（本地・GitHub `Shilog62/fortext` 双方を確認）。よって既存契約との互換性確認は未完了であり、本書は「確認済み」と主張しない。
- v1.2で追加した論理レコード（Current Eligibility評価記録、Recovery手順記録、Incident Record、緊急記録）は、実装時に既存契約へ反映する場合、別途のversioned schema changeとして互換性レビュー必須。
- 本変更履歴はv1.1の3ファイルを置き換えない。v1.1ファイルは履歴として保持する。
