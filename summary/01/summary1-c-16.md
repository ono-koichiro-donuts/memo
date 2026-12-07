# 1-c-16: variable_flex「締め期間と暦月の混同」不具合の共通対応

## ステータス: 設計確定・実装未着手（TDDで対応予定）

管理番号: 1-c-16
ブランチ: `feature/#23964_add_monthly_legal_summary-1c_16_period_days`（`feature/#23964_add_monthly_legal_summary`からの子ブランチ）

## 経緯

QAコメント: https://github.com/d-o-n-u-t-s/Jobcan/pull/24222#issuecomment-5434222894（追記含む）

10日締め・20日締めのvariable_flexクライアントで、勤務データDLの「法定外残業時間」「法定内残業時間」、出勤簿の「残業時間」「法定内残業時間」が過少（多くの場合0）に表示される。

調査の結果、2種類の独立した不具合（系統A・系統B）が見つかった。いずれも締め日が月末以外のクライアントで、締め期間が暦月をまたぐ場合にのみ発生する。1-c-12（8/26対応、`quota_short_work`の基準時間計算修正）とは無関係（git blame・新旧コード比較で経路上の到達可能性含め確認済み）だが、**同じ「締め期間ではなく暦月で判定してしまう」というパターンの誤り**という点では共通する。

対象外: 「残業状況一覧」（36協定管理）のvariable_flex未対応は別件（1-c-15、スコープ判断待ちで保留中）。

## 系統A: periodDays（締め期間の実日数）算出の重複

### 現状

`(end_unix_time - start_unix_time) / 86400 + 1` という同一の式が、以下5箇所に独立して書かれている。

1. `App_Summary_MonthlyStatHoursSummarizer::calcVariableFlex()`
2. `App_GroupOverNightWork::getVariableFlexQuotaMinutes()`
3. `App_Summary_Monthly.php` 539行目（`$days`、`logic_type==='month'`向け。variable_flexより古くから存在し、この式自体は元々正しく使われていた）
4. `App_Summary_Monthly.php` 775行目（`$periodDays`、8/26追加）
5. `App_WorkTable_AdditionalMonthlySummarizer::summarize()`

`isVariableFlex()`分岐を持つファイルは`GroupOverNightWork/Model.php`・`MonthlySummaries/OvertimeCalculator.php`・`MonthlySummaries/LegalOvertimeCalculator.php`の3つのみ（grep確認済み）で、periodDaysを実際に**算出**している箇所はこの5つで全て。`OvertimeCalculator`/`LegalOvertimeCalculator`自体はperiodDaysを**引数で受け取るだけ**で算出しない。

### 設計

`Utils_Date`（既存の日付計算専用の静的ユーティリティクラス、DBアクセスなしの純粋関数群）に以下を追加する。

```php
/**
 * 期間の実日数を返す
 * @param int $startUnixtime 期間開始unixtime
 * @param int $endUnixtime 期間終了unixtime
 * @return int
 */
public static function calcPeriodDays($startUnixtime, $endUnixtime)
{
    return (int)((($endUnixtime - $startUnixtime) / 86400) + 1);
}
```

5箇所全てを、この関数呼び出しに置き換える。いずれの箇所も**呼び出し時点で既にstart/end unixtimeをローカルに保持している**ため、新規のDBアクセス・新規の引数追加は発生しない。

| # | 箇所 | 置き換え内容 |
|---|---|---|
| 1 | `MonthlyStatHoursSummarizer::calcVariableFlex()` | 既に引数で受け取っている`$closingMonth['start_unix_time']`/`['end_unix_time']`から算出 |
| 2 | `GroupOverNightWork::getVariableFlexQuotaMinutes()` | 既にローカルで取得済みの`$closingMonth`から算出 |
| 3, 4 | `Monthly.php` | `$this->_startUnixTime`/`_endUnixTime`確定時（`getSummary()`/`getSummaries()`内）に`$this->_periodDays`として1回だけ計算し、539行目・775行目はそれを参照する形に統一 |
| 5 | `WorkTable/AdditionalMonthlySummarizer::summarize()` | 既に引数で受け取っている`$periodStartUnixtime`/`$periodEndUnixtime`から算出 |

### 検討したが採用しなかった案

**リクエスト単位でメモ化した`App_Client::getClosingMonth()`ラッパーを新設する案。** `App_SummaryModule::_updateMonthlySummary()`内で`Monthly.php::getSummary()`と`MonthlyStatHoursSummarizer::calcValues()`が同一クライアント・スタッフ・年月に対し`App_Client::getClosingMonth()`を2回呼んでいる（DB二重アクセス）ことは事実だが、これは**periodDays算出の重複とは別の問題**（`getClosingMonth()`呼び出し自体の重複）であり、5箇所全てが既にstart/end unixtimeをローカルに保持していることを踏まえると、この二重アクセス解消のためだけに新しいメモ化キャッシュ層を導入するのは今回のスコープに対して過剰と判断した。不正確な値を返すわけではなく実害（不具合）は無いため、対応不要・別途検討事項として保留する。

## 系統B: `getMonthlyTotalWork()`系の暦月フィルタ不具合

### 現状

`App_Summary_DailySummaries_EmployeeCollection::getMonthlyTotalWork($targetYear, $targetMonth)` / `getMonthlyTotalWorkWithOutLegalHoliday($targetYear, $targetMonth)` が、日次データを締め期間ではなく**各日自身の暦年月**でフィルタしている。

```php
foreach ($this->dailySummaries as $dailySummary) {
    if ((int)$dailySummary['year'] !== $targetYear || (int)$dailySummary['month'] !== $targetMonth) {
        continue;  // 締め期間ではなく暦月で絞り込んでしまっている
    }
    ...
}
```

締め期間が暦月をまたぐクライアント（10日締め・20日締め等）では、対象月ラベルに一致しない側の暦月分の日次データが集計から漏れる。

呼び出し元は`OvertimeCalculator::calculateVariableFlex()`（出勤簿・PCマイページの残業時間）と`LegalOvertimeCalculator::calculateVariableFlex()`（勤務データDLの法定外・法定内残業時間）の2箇所のみ（grep確認済み、いずれも`isVariableFlex()`ガード配下でしか呼ばれない）。

### 設計

このメソッドに渡される`$dailySummaries`配列は、呼び出し元（`Monthly.php`・`WorkTable.php`）のSQLで既に`unix_time BETWEEN 締め開始 AND 締め終了`で取得済みであることを確認した（`Monthly.php::_getEmployeeDailySummaries()`等の bind パラメータで確認済み）。つまり**渡された時点で既に正しい期間のデータしか含まれておらず、暦月での再フィルタは不要かつ誤り**。

`$targetYear`/`$targetMonth`引数と暦月フィルタを削除し、渡された日次データを無条件に合算する形に変更する。

```php
public function getMonthlyTotalWork()
{
    $totalWork = 0;
    foreach ($this->dailySummaries as $dailySummary) {
        $totalWork += (int)$dailySummary[self::KEY_WORK];
    }
    return $totalWork;
}
```

`getMonthlyTotalWorkWithOutLegalHoliday()`も同様（法定休日除外条件のみ残す）。呼び出し元2箇所も引数を削除する。

### 影響確認

呼び出し元が2箇所のみ・いずれも`isVariableFlex()`ガード配下でのみ呼ばれることを確認済みのため、他のlogic_typeへの影響はない。

## 対象ファイル（変更予定）

- `application/kintai/Utils/Date.php`（`calcPeriodDays()`新規追加）
- `application/kintai/App/Summary/MonthlyStatHoursSummarizer.php`
- `application/kintai/App/GroupOverNightWork.php`
- `application/kintai/App/Summary/Monthly.php`
- `application/kintai/App/WorkTable/AdditionalMonthlySummarizer.php`
- `application/kintai/App/Summary/DailySummaries/EmployeeCollection.php`
- `application/kintai/App/Summary/MonthlySummaries/OvertimeCalculator.php`（呼び出し引数の削除）
- `application/kintai/App/Summary/MonthlySummaries/LegalOvertimeCalculator.php`（呼び出し引数の削除）

## テスト方針（TDD）

先にQAご指摘事項を検出できる失敗テストを追加してRED確認・commit、その後方針に従って実装しGREEN確認・commitの2段階構成。**極力DBを使わないテスト**とする。

1. **`Utils_Date::calcPeriodDays()`**: 新規純粋関数のユニットテスト（DB不要）
2. **`EmployeeCollection::getMonthlyTotalWork()`/`getMonthlyTotalWorkWithOutLegalHoliday()`**: 暦月をまたぐ日次データ配列を素のPHP配列で用意し、正しく全期間分が合算されることを検証（DB不要、コンストラクタが配列を受け取るのみのクラスのため）
3. **`OvertimeCalculator::calculateVariableFlex()`**: 既存テスト（Mockeryベース、DB不要）に、暦月をまたぐケース（締め期間の実日数と対象月の暦日数が一致しないケース）を追加
4. **`LegalOvertimeCalculator::calculateVariableFlex()`**: 同上
5. `MonthlyStatHoursSummarizer`・`GroupOverNightWorkTest`・`AdditionalMonthlySummarizerTest`等の既存テストは、リファクタによる出力不変性の回帰確認として実行するのみ（新規ケース追加は不要、既存の`getVariableFlexQuotaMinutes()`テスト等は実DB Fixtureを使用しているが、今回は算出方法の置き換えのみで結果は変わらないため）
