# 集計フェーズ1 - 4. 休暇みなし時間設定 ドキュメント一覧

| ドキュメント | ファイル | 概要 |
|---|---|---|
| 実装仕様 | [implementation.md](implementation.md)<br>[implementation.revised.md](implementation.revised.md) | 4-1〜4-8 の全タスクを網羅した実装仕様書 |
| dirty / closed フラグ変遷 | [dirty-closed-flags.md](dirty-closed-flags.md) | `daily_summaries.dirty` と `group_closing_properties.closed` の役割・変遷・相互作用 |
| 実動作検証手順 | file:///Volumes/Docker/Jobcan/.memo/summary/02/verification-procedure.html | CSV 打刻インポート + timecop を使った再現性ある検証手順書 |
| `holiday_salary_add_group` セグメント単位化 | [holiday-salary-add-group-plan.md](holiday-salary-add-group-plan.md) | 4-9 課題: グローバル設定をセグメント単位に格上げする開発プラン・工数見積 |
| QA 対応の相談事項 | [qa_pending_discussions.md](qa_pending_discussions.md) | 変形労働（フレックス）の残業時間の基準の QA 対応で、後で相談する事項 |
| UI テスト手順 | [test_procedure.md](test_procedure.md) | 4-3（新画面）・4-9（旧UI削除・リンク追加）の UI チェックリスト |
| 日次・週次・月次サマリー反映確認 テスト手順 | [test_procedure_summary_reflection.md](test_procedure_summary_reflection.md) | 設定内容が出勤簿・勤務データDLの集計結果に反映されることを、DBを見ずに画面のみで確認する手順 |
| みなし休暇時間のコンバートによる集計差異一覧 | [DeemedLeaves/一覧.md](DeemedLeaves/一覧.md) |
