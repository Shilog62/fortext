# MARKET_DATA_MULTI_VENUE_CONNECTIVITY_REVIEW_REPORT_v1_2

- 対象: `MARKET_DATA_MULTI_VENUE_CONNECTIVITY_DESIGN_v1_2.md`（MDVC-001）
- 改訂: v1.1 → v1.2（設計書のみの修正、コード変更なし）
- 日付: 2026-12-20
- 作成者: 設計レビュー担当（role placeholder。プロダクト／システム名未決定）

---

## 1. 修正した章と節

| 章・節 | 種別 | 内容 |
|---|---|---|
| ヘッダー | 更新 | Version 1.2、改訂日追記 |
| §0.2 | 新規 | v1.2 revision scope（変更範囲・非変更事項・互換性未確認の明記） |
| §15.4.3 | 拡張 | Eligibility Decision Record（履歴）の明確化、判定種別追加 |
| §15.4.4 | 新規 | Current Eligibility（実効判定） |
| §15.4.5 | 新規 | Revocation（失効トリガー6項目、新規記録として表現） |
| §15.4.6 | 新規 | 判定タイミングと記録量（通常判定と状態遷移の区別） |
| §15.4.7 | 新規 | Fail-Closed（厳格適用5用途） |
| §15.4.8 | 新規 | 必須テスト8項目 |
| §17.5.9 | 新規 | 正本と各レイヤーの役割（正本ストア追加なし） |
| §17.5.10 | 新規 | Raw→Ledger標準保存順序（8段階、分散トランザクション仮定なし） |
| §17.5.11 | 新規 | 障害パターン別復旧 Case A〜E |
| §17.5.12 | 新規 | 冪等性と識別子 |
| §17.5.13 | 新規 | Recovery完了条件（8項目） |
| §17.5.14 | 新規 | 必須テスト12項目 |
| §18.2.1 | 補足 | REST pollingとWebSocket Pushの分離参照の追加 |
| §18.2.2 | 新規 | REST pollingのBackpressure |
| §18.2.3 | 新規 | WebSocket PushのBackpressure（Flow Control有・無） |
| §18.2.4 | 新規 | Queue Overflow時の障害記録項目（13種） |
| §18.2.5 | 新規 | 障害記録用ストレージ利用不能時の処理・緊急記録 |
| §18.2.6 | 新規 | 必須テスト10項目 |
| §24.8.1〜24.8.6 | 再定義・新規 | Determinism / Idempotency / Replay Reproducibilityの分離、必須テスト6種 |
| §27.1（注意） | 補足 | 開始可能範囲を§27.1.1に限定 |
| §27.1.1 | 新規 | 初期実装の許可範囲（Level 0 / 1 / 2）と未決定時のSafe default |
| §25（基準25〜28） | 新規 | v1.2受入基準の追加 |
| 表記修正 | 軽微 | v1.1から引き継がれた残留異言語表記6箇所の修正（仕様変更なし） |

## 2. 修正内容の要約

1. **Eligibilityの有効性管理（§15.4）**: 「過去の判定記録（append-only履歴）」と「現在の利用可否（Current Eligibility）」を分離した。Current Eligibilityはデータ利用直前に品質状態とポリシーを再評価する必要があり、過去のALLOW記録のみでは利用を許可しない。失効・再許可は既存記録の更新ではなく新規記録として表現する。現在状態を確認できない場合は不許可（fail-closed）。
2. **Storage Recovery（§17.5）**: 正本（Raw Archiveの証拠性・Event Ledgerの正本性）と再生成可能レイヤー（Normalized Dataset、Projections）の役割を明文化。Raw→Ledgerの標準保存順序を8段階で定義（分散トランザクション仮定なし）。障害パターンCase A〜Eを個別に復旧手順として定義。Recovery完了条件8項目を設け、証明不能時は該当用途を停止したままにする。
3. **Queue / Backpressure（§18.2）**: REST pollingとWebSocket Pushを別処理として定義。WebSocketでFlow Controlが利用できない場合の監視→DEGRADED→接続停止→Gap記録→Backfill検査→再接続だけでLIVE復帰させない、という段階を規定。Overflow時の障害記録項目と、Incident Record自体を永続化できない場合のfail-closedを定義。新しい正本ストアは追加していない。
4. **Testing（§24.8）**: 決定性・冪等性・Replay再現性を3つの独立したpropertyとして分離し、それぞれに検証対象と必須テストを対応付けた。
5. **初期実装範囲（§27.1.1）**: Level 0（調査・検証）／Level 1（条件充足時の限定観察・収集・保存）／Level 2（Consumer利用）の3段階を明示。未決定の閾値を独自補完しないことを再徹底。

## 3. 変更していない既存仕様

- Phase 1-A/B handoff v11.4.3のJSON Schema、SQL、Event Ledger、Hash契約（一切変更なし）。
- Event Ledgerを正本とする設計。SQLiteWriteCoordinatorの既存責務。
- 章番号・章構成・用語・技術選定。初期対象（bitFlyer BTC_JPY Spot Public API）。
- §2.6（品質状態水準・伝播）、§12.5〜§12.6（blind failover禁止・Provider Failover条件）、§13.1〜§13.5（板の連続性制約、`BOOK_CONTINUITY_UNVERIFIED`、consumer別利用restrictions）、§15.1〜§15.3、§15.4.1〜§15.4.2（consumer一覧・v1.0 minimum policy表）、§15.5（Gap lifecycle）、§16.1〜§16.4（dedupe・idempotency・conflicting duplicates・corrections）、§17.1〜§17.4、§17.5.1〜§17.5.8、§18.1〜§18.2、§18.3、§19、§20、§21、§22、§23、§24.1〜§24.7、§25基準1〜24、§26、§27（15項目分類表）、§28、Appendix A/B。
- 数値・閾値の追加規定なし（すべて未決定項目として計測・証拠ベースで扱う）。
- Private API、Account API、注文API、出金API、Live Tradingの追加なし。

## 4. 既存5資料との互換性確認結果

**未確認（UNVERIFIED）。**

対象5資料:

1. Phase 1-A/B coding handoff v11.4.3 — 未取得
2. `PROJECT_ARCHITECTURE_BASELINE_v1_0.md` — 未取得
3. `MULTI_ASSET_ARCHITECTURE_ADDENDUM_v2.md` — 未取得
4. `PHASE1_TRANSPARENCY_GUI_DESIGN_ADDENDUM_v1.md` — 未取得
5. `TRANSPARENCY_GUI_DETAILED_DESIGN_v1_0.md` — 未取得

確認結果:

- 本地ディスク（Downloads / Documents / Desktop / `D:\proram` 配下）を再帰検索したが、いずれの資料も存在しない。
- GitHubリポジトリ `Shilog62/fortext` のcontentsを再取得したが、同資料は含まれていない（README、phase0関連資料、共通設計思想資料のみ）。
- よって、JSON Schema / SQL / Event Ledger / Hash契約 / Raw Archive / SQLiteWriteCoordinator / Parquet / DuckDB / GUI Data Quality表示 / 既存テスト戦略との実物突合は実施できていない。
- 指示書§9・受入基準16に従い、本書は互換性確認を「確認済み」と報告しない。実装着手前に5資料の取得と突合を必須とする。

## 5. Schema / SQL / Event Ledger / Hashへの影響

| 対象 | 影響 |
|---|---|
| Phase 1-A/B JSON Schema | 変更なし。v1.2新增の論理レコード（Current Eligibility評価、Recovery記録、Incident Record、緊急記録）を既存契約へ反映する場合のみ、別途のversioned schema changeとしてレビュー必須。 |
| SQL | 変更なし。同上のconditionで別途レビュー。 |
| Event Ledger | 正本地位・契約ともに変更なし。§17.5.12で「既存のEvent Ledger Hash契約を変更してはならない」ことを再確認。 |
| Hash契約 | 変更なし。Recovery検証はmanifest・content hash・watermarkによる既存方式の検証のみ。 |
| SQLiteWriteCoordinator | 既存責務変更なし。 |

## 6. 追加したテスト条件

- §15.4.8: Eligibility有効性テスト8項目（STALE/INVALID失効、復旧時の過去ALLOW不許可、再許可の新記録、policy version不一致、記録先不能時不許可、append-only保全、履歴非改変）。
- §17.5.14: Storage Recoveryテスト12項目（Case A/B/C相当の強制停止、Parquet footer前停止、manifest更新前停止、orphan Raw検出、Ledger-only参照検出、hash不一致、Recovery複数回実行、Recovery中再起動、Disk Full、Recovery不能時Consumer停止）。
- §18.2.6: Queue / Backpressureテスト10項目（REST polling、WS Overflow、Flow Control不在、満杯時接続停止、Gap/Backfill、UNRECOVERABLE_GAP、Incident Record永続化失敗、緊急記録枯渇、非波及、黙破棄禁止）。
- §24.8.6: Property / Replayテスト6種（Determinism、Idempotency、Replay Reproducibility、Recovery中断・再実行、Duplicate ID Payload Conflict、Decimal/Unit Preservation）。
- §25: 受入基準25〜28を追加。

## 7. 未解決事項

1. **参照資料5件の未取得による互換性確認未完了**（最優先。実装着手の前提条件）。
2. §27の15項目すべてが未決定（分類表はv1.1から維持）。特にFreshness threshold、Completeness standard、Order Book continuity検証、Clock skew tolerance、Queue threshold、Retention。各自のSafe defaultは§27.1表・§27.1.1に明記済みだが、実値は未決定。
3. 緊急記録用保存領域（§18.2.5）の容量・保護・枯渇時動作は「別途定義」としたまま未確定（根拠なき数値を置かない方針）。
4. 判定責任者はrole placeholderのまま（プロダクト／システム名未決定）。
5. bitFlyer Public Boardの連続性（`BOOK_CONTINUITY_UNVERIFIED`）は引き続き未検証。公式仕様からの昇格証拠は未取得。
6. 第二の独立public sourceの要否は未決定（単一source caveatを維持）。

## 8. 実装開始可能範囲

§27.1.1および§0.2に従い:

- **Level 0（今すぐ可）**: 既存Phase 1-A/B実装の読み取り、bitFlyer Public APIの現状確認、既存Schema/SQL/Event Ledger/Hash契約の確認、既存Raw ArchiveとManifestの確認、テストと不具合の調査。
- **Level 1（条件充足後のみ可）**: v11.4.3互換性レビュー完了、Allowlist確定、API仕様確認、Raw保存とHash検証が可能、既存契約不変更の確認、未決定閾値の独自補完なし、観察用途限定——の7条件をすべて満たした場合のみ、限定された観察・収集・保存。
- 上記はいずれも**設計修正とレビュー（本指示書）の完了が前提**。本報告書受領時点でLevel 1の前提条件（互換性レビュー）は未充足である。

## 9. 実装開始を禁止する範囲

- Level 2（Consumer利用）: Strategy Signal、Backtest、Paper Trading、Risk Valuation、Order Book Executable Estimateへのデータ利用。各Consumerの品質基準とEligibility（Current Eligibilityを含む）が確定し、受入基準を満たすまで禁止。
- Live Order Eligibility、Private / Account / 注文 / 出金API、Live Trading: 恒久的に本書の対象外（Appendix B）。
- 未決定閾値の独自補完、Retention未承認状態での削除・短縮、`BOOK_CONTINUITY_UNVERIFIED`板のstrict用途利用、Queue threshold未計測での本番相当運用。
- v1.2新增論理レコードの既存契約への直接反映（versioned schema changeレビューなしでは不可）。

## 10. v1.2の最終判定

**CONDITIONAL PASS**

理由:

- 指示書§8の受入基準1〜15（文書内部の要件）は satisfied: Current Eligibility有効性確認（1・2・3・4）、Raw/Ledger標準順序と障害パターン・Recovery完了条件（5・6・7・8）、REST/WS Backpressure分離とFlow Control未対応処理・Incident Record永続化失敗時fail-closed（9・10・11）、3 propertiesの分離定義（12）、§27.1初期実装許可範囲の明記（13）、全追加仕様へのテスト対応（14）、章番号・技術選定・初期対象の維持（15）。
- 受入基準16（未確認部分を「確認済み」と報告しないこと）も満たす: 本報告書は互換性確認をUNVERIFIEDと明記している。
- ただし、参照資料5件が未取得であるため**既存契約との互換性確認は未完了**であり、指示書§11の方針（未確認の外部資料がある場合、互換性確認についてPASSを出さない）に従い、総合判定はPASSではなくCONDITIONAL PASSとする。
- 実装着手は、5資料の取得・突合・互換性レビュー完了後、かつ§27.1.1のLevel 0→1の条件を満たしてからとする。
