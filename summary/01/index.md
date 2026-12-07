# 集計フェーズ1 - variable_flex（変形労働フレックス）月次集計 ドキュメント一覧

元資料（PDF）: [summary1.pdf](summary1.pdf)

## 1-a: 概念整理・入力コントロール

| ドキュメント | ファイル | 概要 |
|---|---|---|
| 全体の概念整理 | [summary1-a.md](summary1-a.md) | variable_flex月次集計の背景・目的・概念整理 |
| 1-a-15 | [summary1-a-15.md](summary1-a-15.md) | ビジネスサイドレビュー会でのご指摘事項対応 |
| 1-a-16 | [summary1-a-16.md](summary1-a-16.md) | .memo/1-a-16.pdf 対応 |
| 1-a-17 | [summary1-a-17.md](summary1-a-17.md) | 「月あたりXhYmはみなし残業とする」チェックボックス追加 |

## 1-c: 出勤簿・PCマイページへのフレックス出力項目の追加

元資料（PDF）: [summary1-c.pdf](summary1-c.pdf)

| ドキュメント | ファイル | 概要 |
|---|---|---|
| 実装プラン | [summary1-c-plan.md](summary1-c-plan.md) | 1-c 全体の実装プラン |
| 1-c-6 | [summary1-c-6.md](summary1-c-6.md) | PCマイページのフレックス集計項目対応 |
| 1-c-7 | [summary1-c-7.md](summary1-c-7.md) | CSVダウンロード端数処理設定への quota_short_work 追加 |
| 1-c-8 | [summary1-c-8.md](summary1-c-8.md) | 出勤簿（月次）への法定内外残業・月規定不足の3値表示 |
| 1-c-9 | [summary1-c-9.md](summary1-c-9.md) | 勤務データDLへの法定内外残業・月規定不足の追加 |
| 1-c-10 | [summary1-c-10.md](summary1-c-10.md) | 週次法定外残業計算式の実装 |
| 1-c-11 | [summary1-c-11.md](summary1-c-11.md) | 日次サマリー計算式への agreed_type 対応 |
| 1-c-14 | [summary1-c-14.md](summary1-c-14.md) | 日次集計への組み込み 調査結果と実装設計 |
| 1-c-15 | [summary1-c-15.md](summary1-c-15.md) | 残業状況一覧のvariable_flex所定労働時間対応（検討中・Option2/3のプラン比較） |
| 1-c-16 | [summary1-c-16.md](summary1-c-16.md) | 締め期間と暦月の混同不具合の共通対応（periodDays共通化・getMonthlyTotalWork修正） |

## QA・その他

| ドキュメント | ファイル | 概要 |
|---|---|---|
| QA指摘事項 対応ログ | [summary1-qa-fixes.md](summary1-qa-fixes.md) | PR #24222 QA指摘のうちコード修正を伴ったものの対応記録 |
| QAテスト手順 | [summary1-qatest.md](summary1-qatest.md) | PR #24222 テスト手順（PR記載手順の補完・拡張） |
| 翻訳依頼リスト | [summary1-terms.md](summary1-terms.md) | `ja` のみ登録済みエントリの翻訳依頼リスト |
| 辞書データ | summary1-dic.yaml / summary1-dictionary.tsv | 辞書エントリの元データ |
