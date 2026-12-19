# MARKET_DATA_MULTI_VENUE_CONNECTIVITY_CHANGELOG_v1_3_1

- 対象文書: `MARKET_DATA_MULTI_VENUE_CONNECTIVITY_DESIGN_v1_3_1.md`（文書ID: MDVC-001）
- 改訂: v1.3 → v1.3.1
- 日付: 2026-12-20
- 性質: 設計書のみの修正（コード変更なし）。既存設計の修正に限定し、新機能追加・設計範囲の拡大は行っていない。実装開始はまだ禁止。
- 根拠: v1.3に対する独立レビュー指摘3項目（Case A2/B停止位置参照の不整合、`raw_ingest_id`生成タイミングと未使用予約の追跡、REVOKED生成制御キーの曖昧さ）

---

## 1. 変更の概要

v1.3.1は、v1.3の独立レビューで発見された3つの不整合・曖昧さを修正する改訂である。修正方式は「既存仕様を維持したうえでの参照修正・明確化」であり、既存の章番号・用語・技術選定・初期対象（bitFlyer BTC_JPY Spot Public API）・JSON Schema / SQL / Event Ledger Hash契約・SQLiteWriteCoordinatorの責務・append-only履歴は一切変更していない。新規受入基準の追加も行っていない。

## 2. 変更した章・節（v1.3.1で追加・変更したもの）

### 2.1 ヘッダー・§0.4（新規）

- ヘッダーをv1.3.1へ更新（Version: 1.3.1、改訂日を2026-12-20 (v1.3.1)として追記）。
- §0.4「v1.3.1 revision scope」を新規追加: 変更範囲（修正1〜3）、非変更事項（v11.4.3契約、SQLiteWriteCoordinator責務、Event Ledger正本地位、append-only履歴、章構成、初期対象、受入基準1〜33の内容）、参照資料5件未取得による互換性確認UNVERIFIED維持の明記。

### 2.2 修正1: Case A2・Case Bの停止位置参照の修正（§17.5.10 / §17.5.11 / §17.5.14 / 横断確認）

- §17.5.10の記述不整合を修正: v1.3では「step 6（Manifest entry確定）からstep 7（Ledger commit）の間に停止する場合がCase A2」と記述されていたが、標準保存順序（step 5=Raw durable確定、step 6=Manifest entry確定、step 7=Ledger commit）に対し誤りであった。v1.3.1では正しい対応に修正した: **step 5完了後・step 6完了前の停止→Case A2、step 6完了後・step 7完了前の停止→Case B**。いずれのケースも復旧手順が定義されている。
- §17.5.11のCase B見出しを「Raw確定後、Ledger commit前に停止」から「Raw manifest entry確定後、Ledger commit前に停止」へ修正し、停止位置（step 6完了後・step 7完了前）とCase A2との境界（Manifest entryの有無）を明示。
- §17.5.11のCase Eに、Case A2との区別を追加: Case A2はManifest entry確定前のdurable window（step 5〜6）の停止、Case EはLedger参照欠落の検出パターンであり、検出後に停止位置に応じてCase A2手順（未登録Raw）またはCase B手順（登録済み・Ledger未commit）へ振り分ける。両者は重複しない。
- §17.5.14のCase Bテスト説明を「Manifest entry確定後、Ledger commit前」へ修正し、Case A2（step 5〜6）との区別を注記。
- 横断確認（修正なし・整合確認のみ）: §24.7（障害注入のOrphan Raw／Case A2注入は停止位置としてstep 5〜6を指しており整合）、§24.8.2（isolated Raw再登録の冪等性はCase A2・Case Bいずれの再登録にも適用され整合）、§24.8.6、§24.8.7（point 4のEvent Ledger正本性は両Caseの復旧がLedger commitで完結するため整合）、§25基準29〜31（Case A2復旧手順・inventory整合性への参照は修正後の定義と整合）。同種の誤マッピングは上記以外に存在しないことを確認した。

### 2.3 修正2: `raw_ingest_id`生成タイミングと未使用予約の追跡（§17.5.10 / §17.5.12 / §27）

- §17.5.10の`raw_ingest_id`割り当てブロックを補強: content hashの計算はstep 2（ID割り当て）より前のIngest Envelope受信時（step 1の処理範囲内）で行うことを明示。これにより、ID構成要素としてhashを使用する際にID割り当て時点でhashが利用可能であることを保証する。
- §17.5.12 item 1にsub-item **1a**（hash計算タイミング: step 1で計算、step 2より前。LedgerのHash契約への影響なし）を追加。
- §17.5.12 item 1にsub-item **1b**（step 4検証との一致確認: 書き込み済み一時ファイルから再計算したhashとID生成時hashの一致を必須とする。不一致時は割り当て済みIDを未使用予約として廃止し、データを§17.5.7のquarantineへ回す。不一致IDでRawを確定・公開しない。再取り込みは新ID）を追加。
- §17.5.12 item 2を「未使用予約の追跡」として拡張:
  - 予約情報（ID・run識別子・割り当て時刻・対象Provider Event参照）の永続化要件を定義。ただし**この永続化機構は既存のSchema・SQL・Event Ledger契約に存在しない**ため、具体的方式（記録先・形式・durability要件）は本書では確定せず、§27.1 item 17として未決定事項管理とする。既存契約の予約都合の変更は禁止。
  - 再起動後の予約状態の識別手順: 予約記録・Filesystem inventory・Manifest・Ledger参照の突き合わせにより、各IDを「(a) 予約のみ／(b) 保存済み（Case B・Case A2再登録対象）／(c) 確定済み」に分類。
  - 未使用予約とRaw保存済みIDの区別基準: artifactの実在＋Manifest entryの有無（どちらか欠ければ未使用予約）。
  - 予約情報喪失時のfail-closed: 状態を(a)/(b)/(c)に特定できないIDは再利用・再割り当て禁止、integrity incidentとして記録、再取り込みは新IDのみ、判定不能データはquarantine。
  - 予約IDの再利用・再割り当て条件: 未使用予約IDを別データへ再割り当てしない（新試行には常に新ID）。
- §27にitem 17を追加（未使用`raw_ingest_id`予約の永続化機構。数値の規定なし）。§27.1分類表にitem 17の行を追加（決定タイミング: 初期実装前／責任者role: Architecture owner＋Operations owner／未決定時の安全動作: fail-closed）。「上記16項目」→「上記17項目」に更新。

### 2.4 修正3: REVOKED生成制御と状態遷移検出の明確化（§15.4.5 / §15.4.6 / §15.4.8）

- §15.4.5の「状態遷移の検出方法とREVOKED記録の重複防止」ブロックを、**2つのキーの役割分離**として書き換え:
  - 状態遷移検出キー（Consumer ID、対象、評価後の実効状態）= 実効状態の変化検出用。
  - REVOKED生成防止キー（Consumer ID＋対象＋失効条件rule参照＋品質状態バージョン）= 新規REVOKED記録の生成可否制御用。
  - 両者を混同しないことを明示。
- 以下4つの扱いを個別に明確化: (1) 品質状態バージョンのみの変化で実効状態が変わらない場合、REVOKED・RE-ALLOWEDとも新規生成しない（バージョンは遷移トリガーではない）、(2) 同じ失効条件が継続する場合、REVOKED記録を重複生成しない、(3) RE-ALLOWED後の再失効（同一条件・異なる条件のいずれでも）は必ず新しいREVOKED記録を生成する、(4) 異なる失効条件の発生は条件ごとに新しいREVOKED記録を追加し、既存記録を置き換えない。Current Eligibility判定は継続中の全失効条件を評価対象とする。
- 「継続中の失効状態の無制限な記録」と「新しい失効イベントの見落とし」の双方を防ぐ規則として整合させた（生成制御はキーによるのみで、既存append-only記録の参照・更新・削除は行わない）。
- §15.4.6にREVOKED記録生成が§15.4.5の判定ルール（v1.3.1版）に従うことを1行追加。
- §15.4.8に必須テスト3項目（14〜16）を追加: バージョンのみの変化で新規REVOKEDなし、RE-ALLOWED後の再失効で必ず新規REVOKED、異なる失効条件のappend-only追加と既存記録の不変。

### 2.5 横断整合性確認（新規修正なし）

- §15.4 × §17.5 × §18.2 × §24.8の整合ポイント（§24.8.7の4項目）はv1.3.1の修正によりすべて維持されることを確認した（修正1はCase A2/Bの参照整合、修正3は§17.5.8×§15.4.6/15.4.7、§15.4.5×§17.5.13 condition 8との整合に影響しない範囲の明確化である）。
- §18.2.5（緊急記録経路）はv1.3.1で未変更。item 16の未決定事項管理は維持。

## 3. 変更していない既存仕様（抜粋）

- Phase 1-A/B handoff v11.4.3のJSON Schema、SQL、Event Ledger、Hash契約（一切変更なし）。
- Event Ledgerを正本とする設計、SQLiteWriteCoordinatorの既存責務。
- append-only履歴（Eligibility Decision Record、Event Ledger、Gap記録）。
- 章番号・章構成・用語・技術選定。§15.4.1〜§15.4.4、§15.4.7、§17.5.1〜§17.5.9、§17.5.13、§18.2、§24.1〜§24.6、§24.8.1〜24.8.7の既存内容。
- §25の受入基準1〜33（v1.3.1では新規基準を追加しない。修正1・3は基準29〜31の前提を明確化するものであり、既存基準の変更なし）。
- §27の既存item 1〜16の内容。
- 初期対象: bitFlyer BTC_JPY Spot Public APIのみ。Private / Account / 注文 / 出金API、Live Tradingは追加していない。
- 数値・閾値: 新規に数値をいかなる規定も追加していない。

## 4. 制約と留意事項

- 参照資料5件（handoff v11.4.3、`PROJECT_ARCHITECTURE_BASELINE_v1_0.md`、`MULTI_ASSET_ARCHITECTURE_ADDENDUM_v2.md`、`PHASE1_TRANSPARENCY_GUI_DESIGN_ADDENDUM_v1.md`、`TRANSPARENCY_GUI_DETAILED_DESIGN_v1_0.md`）はv1.3.1作成時点でも未取得。既存契約との互換性確認はUNVERIFIEDであり、本書は「確認済み」と主張しない。
- §17.5.12 item 2の予約情報永続化機構は未決定（§27.1 item 17）であり、実装着手前に決定・レビュー必須。未決定時の安全動作（fail-closed）は本書に定義済み。
- v1.3.1の修正で追加・明確化された規則（予約追跡、REVOKED生成制御）は、実装時に既存契約へ反映する場合、別途のversioned schema changeとして互換性レビュー必須。
- v1.3の4ファイル（設計書・変更履歴・レビュー報告・QA報告）は上書きせず、履歴として保持する。