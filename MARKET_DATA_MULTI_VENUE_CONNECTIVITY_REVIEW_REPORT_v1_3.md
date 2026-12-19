# MARKET_DATA_MULTI_VENUE_CONNECTIVITY_REVIEW_REPORT_v1_3

- 対象文書: `MARKET_DATA_MULTI_VENUE_CONNECTIVITY_DESIGN_v1_3.md`（文書ID: MDVC-001）
- 作成日: 2026-12-20
- 性質: v1.2に対する独立レビュー指摘4項目の修正に対するレビュー報告（設計書のみ。コード変更なし）

---

## 1. レビュー対象と根拠

v1.2の独立レビューで発見された4つの設計上の不足を、v1.3で修正した。修正の根拠は修正指示書の指摘内容のみであり、外部資料の追加調査は行っていない（参照資料5件は未取得のため）。

| # | 指摘 | 修正箇所 |
|---|---|---|
| 1 | Raw artifact確定後・Manifest確定前の障害に対する復旧手順がない | §17.5.10（耐久性要件）、§17.5.11（Case A2）、§17.5.13（条件9）、§17.5.14（テスト） |
| 2 | `raw_ingest_id`の生成・再利用・衝突検出規則が不明確 | §17.5.10（割り当て参照）、§17.5.12（規則8項目）、§24.8.2/§24.8.6（テスト） |
| 3 | Consumer別のEligibility失効範囲が未定義 | §15.4.2（失効範囲表）、§15.4.5（遷移検出・REVOKED重複防止・再許可）、§15.4.8（テスト9〜13） |
| 4 | 緊急記録経路の障害独立性が未明確 | §18.2.5（障害ドメイン・停止範囲・照合手順）、§18.2.6（テスト11〜14）、§24.7（障害注入）、§25（基準32） |

横断レビュー: §15.4・§17.5・§18.2・§24.8の相互整合性を§24.8.7として設計書内に記録した。

## 2. 既存契約への影響

| 契約 | 影響 |
|---|---|
| Phase 1-A/B handoff v11.4.3のJSON Schema | なし（v1.3の追加はいずれも論理規則・手順の明確化） |
| SQLスキーマ | なし |
| Event Ledger契約 | なし。`raw_ingest_id`規則はLedgerの既存Hash契約を変更しない範囲の識別子規則であり、Ledger recordの形式・Hash計算は不変 |
| Hash契約 | なし。content hash・manifest hashの計算規則はv1.2から不変 |
| SQLiteWriteCoordinator | 既存責務の変更なし |
| append-only履歴 | 維持。REVOKED重複防止キーは新規記録の生成制御にのみ使用し、既存記録の書き換え・削除を許可しない |

## 3. 未解決項目（明示的に残したもの）

以下はすべて未決定のまま維持しており、実装担当者が独自に数値・閾値で補完してはならない。

1. §27の既存15項目（freshness threshold、completeness standard、order book reconstruction、第二source、polling schedule、rotation/retention、backfill overlap、株式・FX provider、entitlement、canonical ID、clock skew tolerance、consumer quality policy、failover criteria、correction policy、order-book replay要件）。
2. **v1.3追加: §27 item 16 — 緊急記録領域の容量・保護・枯渇時動作**。根拠のない数値を本書では規定していない。枯渇時・利用不能時はfail-closedが既定動作。
3. §15.4.2で参照するConsumer Policyのfreshness / quality gateしきい値（item 1・12未決定に依存）。
4. `raw_ingest_id`の具体的な構成（run接頭部・連番・hashの組み合わせ方式）は実装レベルとして未確定。設計書は条件（一意性・安定性・再起動後の再識別可能性・衝突検出）のみを規定する。

## 4. 参照資料5件との互換性（UNVERIFIED）

参照資料5件（handoff v11.4.3、`PROJECT_ARCHITECTURE_BASELINE_v1_0.md`、`MULTI_ASSET_ARCHITECTURE_ADDENDUM_v2.md`、`PHASE1_TRANSPARENCY_GUI_DESIGN_ADDENDUM_v1.md`、`TRANSPARENCY_GUI_DETAILED_DESIGN_v1_0.md`）はv1.3作成時点でも本地・GitHub（`Shilog62/fortext`）のいずれにも存在せず未取得である。

- したがって、v1.3の追加仕様（Case A2、`raw_ingest_id`規則、Consumer別失効範囲、緊急記録経路）が既存実装・既存契約と衝突しないことの確認は**完了していない**。
- 本報告は互換性を「確認済み」とは報告しない。判定はUNVERIFIEDとする。
- 実装着手前に必ず5資料を取得し、v1.2/§0.2・v1.3/§0.3の記載に従いversioned schema changeレビューを実施すること。

## 5. 受入基準（指示書）との対応

| 受入基準 | 該当箇所 | 状態 |
|---|---|---|
| 1. Raw artifactとManifestの間で停止した場合の復旧手順 | §17.5.11 Case A2 | あり |
| 2. Filesystem inventoryとManifestの不整合検出 | §17.5.11 Case A2（双方向照合）、§17.5.13条件9 | あり |
| 3. 孤立Raw artifactを自動削除しない | §17.5.11 Case A2（自動削除禁止） | あり |
| 4. `raw_ingest_id`の生成・再利用・衝突検出規則 | §17.5.12 item 1〜8 | あり |
| 5. 同一Raw再処理で重複論理イベントが生じない | §17.5.12 item 8、§24.8.2、§17.5.14 | あり |
| 6. Consumer別の失効条件 | §15.4.2（失効範囲表） | あり |
| 7. REVOKED記録の重複生成防止 | §15.4.5（判定キー） | あり |
| 8. 緊急記録経路の障害独立性 | §18.2.5（障害ドメイン） | あり |
| 9. 緊急記録不能時のFail-Closed範囲 | §18.2.5（停止範囲） | あり |
| 10. すべての新規仕様にテスト条件 | §15.4.8（9〜13）、§17.5.14（追加5項目）、§18.2.6（11〜14）、§24.7（追加4項目）、§24.8.6（追加2項目） | あり |
| 11. 既存契約を変更していない | 本書§2 | あり |
| 12. 5資料との互換性が未確認であることの維持 | 本書§4、設計書§0.3 | 維持（UNVERIFIED） |
| 13. 初期対象と禁止事項の維持 | 設計書§0.3、Appendix B | 維持 |

## 6. 残る制約

- v1.3は設計書のみ。コード変更は行っていない。実装開始は本レビューと5資料との互換性確認が完了するまで禁止。
- 緊急記録経路の具体手段（通知チャネルの種別・durability保証）は未決定であり、運用開始前にitem 16の決定が必要。
- Case A2の照合・再登録手順はFS実装に依存するため、実装時にFilesystemの原子性保証（rename・fsync semantics）をプラットフォームごとに検証する必要がある。
