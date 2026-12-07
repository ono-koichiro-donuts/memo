# 検討資料まとめ（index）

管理No.10「残業設定として変形労働（1ヶ月変形）を追加する」の元資料である Google スプレッドシート
（`https://docs.google.com/spreadsheets/d/1EFTl4QLyRr7R7jfrp1RDk8_Y_tueobesEDH_ZLM-tEc/`、
ローカルエクスポート: `~/Downloads/１か月の変形労働時間制の検討資料.xlsx`）をシートごとにまとめ直したもの。
長谷川起票・鈴木企画回答によるチームの検討過程（Q&A・法的検討・計算式・計算例）を丸ごと収録している。

このディレクトリは**検討過程の生資料**であり、確定した最終仕様は [design_notes.md](design_notes.md) を参照すること
（本ディレクトリの内容は design_notes.md にも要約・反映済み）。

## シート対応表

| ファイル | 元シート | 内容 |
|---|---|---|
| [review_notes/confirmations.md](review_notes/confirmations.md) | 確認事項 | 長谷川→企画（鈴木）へのQ&A、全11件 |
| [review_notes/discussion_points.md](review_notes/discussion_points.md) | 検討事項 | 制度の定義・法的検討・ジョブカンでの対応方針・内部実装検討（階層的な箇条書き） |
| [review_notes/overtime_calculation_examples.md](review_notes/overtime_calculation_examples.md) | 残業時間の計算例 | 計算式まとめ＋日別計算例2パターン（月末週に残業が発生する/しない）を全行転記 |
| [review_notes/shift_swap_patterns.md](review_notes/shift_swap_patterns.md) | 振替休出のパターン例 | 振替休出の4パターン（同一週/別週 × 同一月/別月）の影響検証を全行転記 |
| [review_notes/suzuki_calculation_worksheet.md](review_notes/suzuki_calculation_worksheet.md) | 【鈴木計算用】残業時間の計算例 | 「残業時間の計算例」と共通する部分は参照のみとし、鈴木独自の検算・エッジケース検討（差分）のみ収録 |
