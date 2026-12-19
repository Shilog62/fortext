# MARKET_DATA_MULTI_VENUE_CONNECTIVITY_REVIEW_REPORT_v1_3_1

- 対象文書: `MARKET_DATA_MULTI_VENUE_CONNECTIVITY_DESIGN_v1_3_1.md`（文書ID: MDVC-001）
- 作成日: 2026-12-20
- 性質: v1.3に対する独立レビュー指摘3項目の修正に対するレビュー報告（設計書のみ。コード変更なし）

---

## 1. レビュー対象と根拠

v1.3の独立レビューで発見された3つの不整合・曖昧さを、v1.3.1で修正した。修正の根拠は修正指示書の指摘内容のみであり、外部資料の追加調査は行っていない（参照資料5件は未取得のため）。

| # | 指摘 | 修正箇所 |
|---|---|---|
| 1 | §17.5.10の記述で「step 6からstep 7の間に停止する場合がCase A2」とされており、標準保存順序（step 5=Raw durable、step 6=Manifest entry、step 7=Ledger commit）と矛盾する | §17.5.10（停止位置対応の修正）、§17.5.11（Case B見出し・停止位置、Case Eとの区別）、§17.5.14（テスト説明の修正・注記） |
| 2 | `raw_ingest_id`はstep 2で割り当てられるが、ID構成にcontent hashを含み、hash検証はstep 4で行われる。ID割り当て時点でのhash入手方法が未定義。また未使用ID予約の永続化・追跡方法が未定義 | §17.5.10（割り当てブロック補強）、§17.5.12（item 1a/1b追加、item 2拡張）、§27 item 17・§27.1（永続化機構を未決定事項として追加） |
| 3 | §15.4.5で状態遷移検出キーとREVOKED生成防止キーの役割が区別されておらず、品質状態バージョンのみの変化・失効条件の継続・RE-ALLOWED後の再失効・異なる失効条件の扱いが不明確 | §15.4.5（2キーの役割分離と4つの扱いの明確化）、§15.4.6（参照追加）、§15.4.8（テスト14〜16追加） |

## 2. 修正内容の詳細と横断整合性

### 2.1 修正1（Case A2 / Case B停止位置）

- 正しい対応: step 5完了後・step 6完了前→**Case A2**（Manifest entryなし。FS-only Rawとして検出）、step 6完了後・step 7完了前→**Case B**（Manifest entryあり・Ledger未commit）。§17.5.10の誤記を修正し、§17.5.11のCase B見出しにManifest entry確定後の停止位置を明示した。
- 横断確認: §24.7のOrphan Raw障害注入（Case A2）、§24.8.2（isolated Raw再登録）、§24.8.6（orphan Raw検出の冪等性）、§24.8.7 point 4、§25基準29〜31はいずれも修正後の定義と整合。Case EとCase A2の区別を§17.5.11に追加（検出後の振り分け先が停止位置で異なる）。同種の誤マッピングは上記以外に存在しないことを全文確認した。

### 2.2 修正2（`raw_ingest_id`のhashタイミング・予約追跡）

- hash入手保証: content hashはstep 2より前（Ingest Envelope受信時・step 1処理範囲）に計算する順序を定義（item 1a）。step 4の検証はID生成時hashとの一致を必須とし、不一致時はIDを未使用予約として廃止しデータをquarantineする（item 1b）。既存のEvent Ledger Hash契約・content hash計算規則は変更していない。
- 予約追跡: 再起動後のID状態分類（予約のみ／保存済み／確定済み）、未使用予約と保存済みRaw IDの区別基準（artifact実在＋Manifest entry）、予約情報喪失時のfail-closed（再利用禁止・incident記録・新IDのみ）、予約IDの別データへの再割り当て禁止を定義した。
- **制約の明示**: 予約情報の永続化機構は既存のSchema・SQL・Event Ledger契約に存在しない。指示書に従い既存契約を変更せず、必要な追加設計として§27.1 item 17（未決定事項）として管理する。未決定時の安全動作（fail-closed）は本書に定義済みである。

### 2.3 修正3（REVOKED生成制御）

- 状態遷移検出キーとREVOKED生成防止キーの役割を分離し、それぞれ使用する場面を明示した。
- 4つのケースを個別に規定: (1) バージョンのみ変化→新規記録なし、(2) 同一条件の継続→重複生成なし、(3) RE-ALLOWED後の再失効→必ず新規生成、(4) 異なる失効条件→条件ごとの追加記録。これにより「無制限な重複記録」と「新しい失効イベントの見落とし」の双方を防いでいる。
- append-only履歴は維持（生成制御のみで既存記録の参照・更新・削除は行わない）。§25基準29〜31の既存記述と矛盾しない。

## 3. 既存契約への影響

| 契約 | 影響 |
|---|---|
| Phase 1-A/B handoff v11.4.3のJSON Schema | なし（v1.3.1の修正はいずれも参照修正・論理規則の明確化） |
| SQLスキーマ | なし |
| Event Ledger契約 | なし。Ledger recordの形式・Hash計算は不変 |
| Hash契約 | なし。content hashの計算規則はv1.2から不変。v1.3.1は計算「タイミング」（受信時）を明確化したのみ |
| SQLiteWriteCoordinator | 既存責務の変更なし |
| append-only履歴 | 維持。REVOKED生成防止キーは新規記録の生成制御にのみ使用 |
| 受入基準1〜33 | 内容変更なし（新規基準の追加なし） |

## 4. 未解決項目（明示的に残したもの）

以下は未決定のまま維持しており、実装担当者が独自に数値・機構で補完してはならない。

1. **v1.3.1追加: §27.1 item 17 — 未使用`raw_ingest_id`予約の永続化機構**（記録先・形式・durability要件）。既存契約に該当機構は存在せず、本書でも具体的方式を確定していない。未決定時は§17.5.12 item 2のfail-closed規則が既定動作。
2. §27 item 16（v1.3）— 緊急記録領域の容量・保護・枯渇時動作。v1.3.1で未変更。
3. §27の既存item 1〜15（freshness threshold、completeness standard等）。
4. §15.4.2で参照するConsumer Policyのfreshness / quality gateしきい値（item 1・12未決定に依存）。
5. `raw_ingest_id`の具体的な構成（run接頭部・連番・hashの組み合わせ方式）は実装レベルとして未確定。設計書は条件のみを規定する。
6. 予約記録のfsync要件・記録先の選定はitem 17決定時に評価する（本書で仮定しない）。

## 5. 参照資料5件との互換性（UNVERIFIED）

参照資料5件（handoff v11.4.3、`PROJECT_ARCHITECTURE_BASELINE_v1_0.md`、`MULTI_ASSET_ARCHITECTURE_ADDENDUM_v2.md`、`PHASE1_TRANSPARENCY_GUI_DESIGN_ADDENDUM_v1.md`、`TRANSPARENCY_GUI_DETAILED_DESIGN_v1_0.md`）はv1.3.1作成時点でも本地・GitHub（`Shilog62/fortext`）のいずれにも存在せず未取得である。

- したがって、v1.3.1の修正（停止位置対応、ID割り当て順序、予約追跡規則、REVOKED生成制御）が既存実装・既存契約と衝突しないことの確認は**完了していない**。
- 本報告は互換性を「確認済み」とは報告しない。判定はUNVERIFIEDとする。
- 実装着手前に必ず5資料を取得し、v1.3.1/§0.4の記載に従いversioned schema changeレビューを実施すること。

## 6. 残る制約

- v1.3.1は設計書のみ。コード変更は行っていない。実装開始は本レビューと5資料との互換性確認、およびitem 17の決定が完了するまで禁止。
- Case A2 / Case Bの境界判定（Manifest entryの有無）はFS実装の原子性（rename・fsync）に依存するため、プラットフォームごとの検証が必要。
- item 17未決定のまま実装へ着手する場合、予約追跡はfail-closed既定動作でのみ運用可能とし、ID再利用を前提とした最適化をしてはならない。