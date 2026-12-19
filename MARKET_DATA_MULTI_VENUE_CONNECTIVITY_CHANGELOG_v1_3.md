# MARKET_DATA_MULTI_VENUE_CONNECTIVITY_CHANGELOG_v1_3

- 対象文書: `MARKET_DATA_MULTI_VENUE_CONNECTIVITY_DESIGN_v1_3.md`（文書ID: MDVC-001）
- 改訂: v1.2 → v1.3
- 日付: 2026-12-20
- 性質: 設計書のみの修正（コード変更なし）。実装開始はまだ禁止。
- 根拠: v1.2に対する独立レビュー指摘4項目（Raw/Manifest間障害、`raw_ingest_id`規則、Consumer別失効範囲、緊急記録経路の障害独立性）

---

## 1. 変更の概要

v1.3は、独立レビューで発見された4つの設計上の不足を修正する改訂である。修正方式はv1.2と同じく「既存仕様を維持したうえでの必要最小限の追記・明確化」であり、既存の章番号・用語・技術選定・初期対象（bitFlyer BTC_JPY Spot Public API）・Event Ledger Hash契約・SQLiteWriteCoordinatorの責務は一切変更していない。

## 2. 変更した章・節（v1.3で追加・変更したもの）

### 2.1 ヘッダー・§0.3（新規）

- ヘッダーをv1.3へ更新（Version: 1.3、改訂日を2026-12-20 (v1.3)として追記）。
- §0.3「v1.3 revision scope」を新規追加: 変更範囲（§15.4 / §17.5 / §18.2 / §24.7 / §24.8 / §25 / §27.1）、非変更事項（v11.4.3契約、SQLiteWriteCoordinator責務、章構成、初期対象、append-only履歴）、参照資料5件未取得による互換性確認UNVERIFIED維持の明記。

### 2.2 修正1: Raw artifact確定後、Manifest確定前の障害（§17.5.10 / §17.5.11 / §17.5.13 / §17.5.14）

- §17.5.10に「耐久性要件」を追加: Raw artifact durable確定には一時ファイルへの書き込み＋atomic rename、ファイル内容とディレクトリエントリのflush / fsyncを必須とする。OSキャッシュ上のみのデータはdurable evidenceとしない。
- §17.5.11に**Case A2**（Raw durable確定後、Manifest entry確定前に停止）を新規追加: Filesystem inventory（ディレクトリ走査＋hash計算）とManifestの双方向照合によるisolated Raw検出、Manifest未記載Rawの検出方法、照合方法3方向（Manifestのみ／FSのみ／hash不一致）、孤立Raw artifactの自動削除禁止、安全な再登録手順（完全性確認→hash検証→§17.5.10 step 6以降の再実行→重複検査、判定不能時はquarantine）、Case Aとの区別を定義。
- §17.5.13に完了条件9を追加: Filesystem inventoryとManifestの整合性確認（双方向照合の検出・処理済みであること）をRecovery完了条件に追加。
- §17.5.14に必須テスト4項目を追加: Case A2の強制停止・検出・再登録・自動削除なし、FS/Manifest不整合3方向検出、`raw_ingest_id`衝突検出、ID割り当て後・Raw保存前停止時のRecovery、Case A2再登録の冪等性。

### 2.3 修正2: `raw_ingest_id`の識別・生成規則（§17.5.10 / §17.5.12 / §24.8）

- §17.5.10に`raw_ingest_id`割り当ての参照を追加（ID単独でのRaw artifact識別を禁止、詳細は§17.5.12）。
- §17.5.12に「生成・再利用・衝突検出規則」8項目を追加: (1) 生成規則（run接頭部＋run内連番＋content hash。再起動をまたぐ安定性、再起動後の再識別可能性）、(2) ID割り当て後・Raw保存前停止時の処理（未使用予約として扱い参照しない。再試行は新ID）、(3) Raw保存後・Ledger commit前停止時の同一ID再利用（Case B / Case A2再登録。新IDを割り当てない）、(4) 同一Raw再処理と重複Provider Eventの区別、(5) 同じProvider Event IDで異なるpayloadは§16.3に従い`raw_ingest_id`で解決しない、(6) ID衝突検出（integrity incident。黙って上書きしない）、(7) 再起動後の識別可能性（hash＋Manifest/Ledger参照）、(8) 同一Raw再処理での重複論理イベント禁止。
- payload hashだけを万能な識別子として扱わないことを明示（hash一致は必要条件。Provider Event identity・ID・Manifest/Ledger参照との突き合わせを併用）。
- 既存Event Ledger Hash契約は変更していない。
- §24.8.2（Idempotency検証対象）にisolated Raw（Case A2）再登録を含む再起動後再処理を追加。§24.8.6にOrphan Raw検出・再登録の冪等性Property Testを追加。

### 2.4 修正3: Consumer別のEligibility失効範囲（§15.4.2〜§15.4.8）

- §15.4.2に「Consumer別の失効範囲」を追加: 品質状態（STALE / INVALID / UNKNOWN / UNAVAILABLE）×Consumer別の利用可否表（8 Consumer）を新設。GUIの警告付き表示と厳格Consumerの利用停止を区別。Researchの条件付き利用（caveat記録必須）とBacktestの完全性要件（degradedでは永不許可）を区別。Strategy Signal / Paper Trading / Risk Valuation / Order Book Executable Estimateの失効条件はConsumer Policy（freshness / quality gate）に従って評価し、しきい値は未決定（§27 item 1・12）として数値を置かないことを明記。
- §15.4.5に「状態遷移の検出方法とREVOKED記録の重複防止」を追加: 実効状態の変化を（Consumer ID、対象、実効状態）の組み合わせで検出。同じ失効条件で実効状態が変化していない間のREVOKED重複生成を禁止（判定キー: Consumer ID＋対象＋失効条件rule参照＋品質状態バージョン。記録生成制御のみ用い、append-only記録は不変）。復旧後の再許可は完全な再評価＋新しいRE-ALLOWED記録が必須。
- §15.4.8に必須テスト5項目（9〜13）を追加: Consumer別利用可否、GUI表示とstrict Consumer停止の区別、REVOKED重複防止、復旧後の再評価必須、Research caveatとBacktest不許可。
- 「品質状態だけで利用許可を自動決定してはならない」という§15.4の既存原則は維持。

### 2.5 修正4: 緊急記録経路の障害独立性（§18.2.5 / §18.2.6 / §24.7 / §25）

- §18.2.5に「障害ドメインの区別と緊急記録経路の制約」を追加: 通常Storageと緊急記録経路の障害ドメインを明示的に区別し、同一Disk・同一Storage基盤による同時喪失可能性を評価。同一ディスク上の別ディレクトリから独立性を仮定しない。緊急記録を「永続化済み」と「通知のみ」に区別し、通知のみでは永続化済みと主張しない。緊急記録経路利用不能時の停止範囲（feed単位＋strict Consumerのfail-closed＋Eligibility記録不能時の許可不成立）を定義。容量・保護・枯渇時動作は§27.1 item 16の未決定事項として管理（根拠なき数値なし。枯渇時はfail-closed）。復旧後のIncident照合手順4段階を定義。緊急記録をEvent Ledgerの代替正本にしない。
- §18.2.6に必須テスト4項目（11〜14）を追加: 障害ドメイン分離と同時障害時のfail-closed、永続化／通知の区別、緊急記録経路利用不能時の停止範囲、復旧後Incident照合（照合不能時はfail-closed維持）。
- §24.7に障害注入項目4種を追加（v1.3分）: Orphan Raw検出（Case A2）、`raw_ingest_id`衝突、緊急記録経路と通常Storageの同時障害、既存項目との整合。
- §25に受入基準29〜33を追加（下記2.7参照）。

### 2.6 横断整合性確認（§24.8.7 新規）

- §15.4 × §17.5 × §18.2 × §24.8の相互整合性を4ポイントで確認・記録: (1) Storage障害時にEligibility記録を保存できない場合の挙動（§17.5.8と§15.4.6/15.4.7が整合）、(2) Queue Overflow時にIncident Recordが保存できない場合の挙動（§18.2.4→§18.2.5→fail-closedの順序が整合）、(3) Recovery後のCurrent Eligibility再評価（§17.5.13 condition 8と§15.4.5の復旧後再許可条件が整合）、(4) Event Ledgerの正本性（§17.5.9と§18.2.5が整合）。未決定項目（item 16）は「枯渇時はfail-closed」を前提とする。

### 2.7 §25 受入基準（追加）

- 基準29〜33を新規追加（Case A2復旧手順とinventory整合性、`raw_ingest_id`規則、Consumer別失効とREVOKED重複防止、緊急記録経路の障害独立性とfail-closed範囲、横断整合性）。
- 基準1〜28（v1.0〜v1.2）は変更なし。

### 2.8 §27 未決定項目（追加）

- §27にitem 16を追加: 緊急記録領域の容量・保護・枯渇時動作（§18.2.5）。数値をいかなる規定も追加していない。
- §27.1分類表にitem 16の行を追加（決定タイミング: 緊急記録経路の運用開始前／責任者role: Operations owner／証拠: incident頻度・規模の計測、通知チャネルのdurability保証、障害ドメイン評価／未決定時の安全動作: 永続化済みと主張しない＋fail-closed）。
- 「上記15項目」→「上記16項目」に更新。既存15項目の内容は変更なし。

## 3. 変更していない既存仕様（抜粋）

- Phase 1-A/B handoff v11.4.3のJSON Schema、SQL、Event Ledger、Hash契約（一切変更なし）。`raw_ingest_id`規則はLedger契約に影響しない識別子規則の明確化であり、契約変更を意味しない。
- Event Ledgerを正本とする設計、SQLiteWriteCoordinatorの既存責務。
- 章番号・章構成・用語・技術選定（§3.3を含む）。
- 初期対象: bitFlyer BTC_JPY Spot Public APIのみ。Private / Account / 注文 / 出金API、Live Tradingは追加していない。
- §15.4.1（consumer一覧）、§15.4.2のv1.0 minimum policy表、§15.4.3（履歴Record）、§15.4.4（Current Eligibility）、§15.4.7（Fail-Closed）、§17.5.1〜§17.5.9、§17.5.11のCase A〜E（既存5ケース）、§18.2.1〜§18.2.4、§24.1〜§24.6、§24.8.1〜24.8.5、§27.1の既存15項目、§28、Appendix A/B。
- 数値・閾値: 新規に数値をいかなる規定も追加していない。

## 4. 制約と留意事項

- 参照資料5件（handoff v11.4.3、`PROJECT_ARCHITECTURE_BASELINE_v1_0.md`、`MULTI_ASSET_ARCHITECTURE_ADDENDUM_v2.md`、`PHASE1_TRANSPARENCY_GUI_DESIGN_ADDENDUM_v1.md`、`TRANSPARENCY_GUI_DETAILED_DESIGN_v1_0.md`）はv1.3作成時点でも未取得。既存契約との互換性確認はUNVERIFIEDであり、本書は「確認済み」と主張しない。
- v1.3で追加した論理レコード・規則（Case A2復旧手順、`raw_ingest_id`生成規則、Consumer別失効判定、緊急記録）は、実装時に既存契約へ反映する場合、別途のversioned schema changeとして互換性レビュー必須。
- v1.2の4ファイル（設計書・変更履歴・レビュー報告・QA報告）は上書きせず、履歴として保持する。
