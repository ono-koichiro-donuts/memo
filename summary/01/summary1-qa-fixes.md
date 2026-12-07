# 01 QA指摘事項 対応ログ

PR #24222（`feature/#23964_add_monthly_legal_summary` → `develop`）に対し、QAチームから届いた指摘事項のうち
**コード修正を伴ったもの**を記録する。調査のみで対応不要と判明したものは対象外。

## 2026-08-26: 20日締めクライアントで「月規定に満たない労働時間」が誤った基準時間で計算される

- QAコメント: https://github.com/d-o-n-u-t-s/Jobcan/pull/24222#issuecomment-5404505047
- コミット: `81c5fd646d`（テスト追加・RED）→ `8c56395e5a`（修正・GREEN）

### 事象

20日締めのクライアントで6月度を指定すると集計期間は5/21〜6/20（31日間）になるが、
`quota_short_work`（月規定に満たない労働時間）は31日締めでなく30日締め扱いで計算されていた。

### 原因

`App_Summary_GroupOverNightWork_Model::getLogicMinutesCalendar($year, $month)` が、締め期間の実日数
（periodDays）ではなく対象月そのものの暦日数（`date('t', "$year-$month-01")`）を基準に
`day_28〜31_minutes`（「残業手当／時間」画面の「月の暦日数別に指定する」設定）を参照していた。

20日締めの場合、対象月（6月）の実際の締め期間（5/21〜6/20）は前月（5月）の暦日数に一致する31日間になるが、
対象月自身の暦日数は30日のため `day_30_minutes` が誤って採用されていた。

`stat_over`/`non_stat_over`（法定内外残業）が使う `getLegalWorkingHours($year, $month, $periodDays)`
（`monthly_standard_hours_setting` ベース、1-a-13で実装）は元々periodDaysを正しく使っており無関係。
影響は `quota_short_work` にのみ限定される。

発生条件: 「残業手当／時間」で `変形労働（フレックス）` + `月の暦日数別に指定する`
（`logic_minutes_type=BY_CALENDAR_DAYS`）を選択し、かつ「月別基準時間設定」（新機能）がMANUAL未設定（AUTO）の場合。

### 修正

`getLogicMinutesCalendar()` の引数を `$periodDays` 単独に変更し、`getVariableFlexLogicMinutes()` 経由で
呼び出し元3箇所全てにperiodDaysを配線した。

- `App_Summary_MonthlyStatHoursSummarizer::calcVariableFlex()`
  （出勤簿・PCマイページ・勤務データDL、quota_short_work算出。既にperiodDaysをローカル変数で保持済みだったため配線するだけ）
- `App_GroupOverNightWork::getVariableFlexQuotaMinutes()`
  （PCマイページ出勤簿の「月規定労働時間」表示。`closingMonth`からperiodDaysを新規算出）
- `App_Summary_MonthlySummaries_OvertimeCalculator` → `App_Summary_MonthlyAdditionalSummarizer` →
  `App_Summary_Monthly` のチェーン（`monthly_summaries.over` 算出。QA未報告だが同じ根本原因を共有する
  潜在バグのため、ユーザー判断で3箇所全て対応する方針を採用）

### 変更ファイル

- `application/kintai/App/GroupOverNightWork.php`
- `application/kintai/App/Summary/GroupOverNightWork/Model.php`
- `application/kintai/App/Summary/Monthly.php`
- `application/kintai/App/Summary/MonthlyAdditionalSummarizer.php`
- `application/kintai/App/Summary/MonthlyStatHoursSummarizer.php`
- `application/kintai/App/Summary/MonthlySummaries/OvertimeCalculator.php`

### テスト

TDDで「先にテストを追加しRED確認→commit、その後修正してGREEN確認→commit」の2コミット構成で対応。

- `tests/application/kintai/App/Summary/GroupOverNightWork/ModelTest.php`:
  `getLogicMinutesCalendar`/`getVariableFlexLogicMinutes` をperiodDays版に全面改修（yield形式）。
  calendar型は対象月暦日数と異なるperiodDaysで正しい値が返ることを検証、monthly/day型はperiodDaysに
  依存しないことを回帰確認
- `tests/application/kintai/App/Summary/MonthlyStatHoursSummarizerTest.php`:
  20日締め・6月度のFixtureを追加し、quota_short_workが31日基準（periodDays）で計算されることを検証
- `tests/application/kintai/App/GroupOverNightWorkTest.php`:
  `getVariableFlexQuotaMinutes()` に初のテストを追加。`App_Client::getClosingMonth` は実DBのFixture
  （`client_work_kind.closing_day=20`）経由、`App_SummaryModule::getFixedWorkDays` は無関係な複雑さを
  排除するため `alias:` mock
- `tests/application/kintai/App/Summary/MonthlySummaries/OvertimeCalculatorTest.php` /
  `tests/application/kintai/App/Summary/MonthlyAdditionalSummarizerTest.php`:
  既存Mockeryテストの `->with()` にperiodDays配線を追加検証

phpcsは新規追加行に違反なしを確認済み。`MonthlyTest.php` に本修正と無関係な既存不具合による6件の失敗が
元々存在する（修正前から発生、stashで確認済み）。
