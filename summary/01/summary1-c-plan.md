# 1-c 実装プラン
# 「出勤簿」・「PCマイページ」へのフレックス出力項目の追加

仕様書: `/Users/ono.koichiro/Downloads/1-c. 「出勤簿」・「PCマイページ」へのフレックス出力項目の追加 .pdf`

---

## 追加カラム（仕様書指定）

| テーブル | 名称 | カラム名 |
|---|---|---|
| daily_summaries | 法定内残業時間 | `non_stat_over` |
| daily_summaries | 法定外残業時間 | `stat_over` |
| group_daily_summaries | 法定内残業時間 | `non_stat_over` |
| group_daily_summaries | 法定外残業時間 | `stat_over` |
| monthly_summaries | 月規定に満たない労働時間 | `quota_short_work` |
| monthly_summaries | 法定内残業時間 | `non_stat_over` |
| monthly_summaries | 法定外残業時間 | `stat_over` |
| group_monthly_summaries | 月規定に満たない労働時間 | `quota_short_work` |
| group_monthly_summaries | 法定内残業時間 | `non_stat_over` |
| group_monthly_summaries | 法定外残業時間 | `stat_over` |

---

## 計算式

### 日次サマリー

| 計算ロジック | non_stat_over（法定内残業） | stat_over（法定外残業） |
|---|---|---|
| 変形労働（フレックス） | 常に0 | 常に0 |
| 他のロジックタイプ（隠しオプション「旧」） | 下記参照 | max([残業時間]-[法定内残業], 0) |
| 他のロジックタイプ（隠しオプション「新」） | 下記参照 | max([残業時間]-[法定内残業], 0) |

**他ロジック・旧の法定内残業時間:**
- 休日タイプが平日ではない → 0
- シフト開始・終了時刻が未設定 → 0
- [所定労働時間] < [法定労働時間] かつ [法定労働時間] <= [勤務時間] → [法定労働時間]-[所定労働時間]
- [所定労働時間] < [勤務時間] かつ [法定労働時間] <= [勤務時間] → [勤務時間]-[所定労働時間]
- その他 → 0

**他ロジック・新の法定内残業時間:**
- 休日タイプが平日ではない → 0
- 勤務時間または残業時間が0 → 0
- その他 → max(min([法定労働時間]-([勤務時間]-[残業時間]), [残業時間]), 0)

### 月次サマリー

| 計算ロジック | non_stat_over（法定内残業） | stat_over（法定外残業） | quota_short_work（月規定不足） | 月規定労働時間（表示用） |
|---|---|---|---|---|
| 変形労働（フレックス） | max([当月残業]-[法定外残業], 0) | max([当月勤務]-[法定外労働時間基準], 0) | max([月規定時間]-[当月勤務], 0) | [当月の月規定時間] |
| 月計算（フレックス） | [法定内残業の当月合計] | [当月残業]-[法定内残業月合計] | max([月規定労働時間]-[当月勤務], 0) | [基準時間]×[当月所定労働日数] |
| 上記以外の全ロジック | [法定内残業の当月合計] | [当月残業]-[法定内残業月合計] | 0固定 | 非表示 |

---

## 実装ステップ

### ① マイグレーション
4テーブルに集計カラムを追加する。

### ② 日次集計への組み込み
日次集計タイミングで `non_stat_over`・`stat_over` を算出し保存。

- 変形労働（フレックス）: 常に0
- 他のロジック: 勤務データDL（`App_WorkTable_AdditionalMonthlySummarizer` 参照）のロジックをコピー
  - コピー元: `application/kintai/App/WorkTable/AdditionalMonthlySummarizer.php` 周辺

### ③ 月次集計への組み込み
月次集計タイミングで3カラムを算出し保存。

- 変形労働（フレックス）: `App_Summary_MonthlySummaries_LegalOvertimeCalculator` を流用
- 月計算（フレックス）: 日次合計 + quota_short_work を別計算
- 他のロジック: 日次合計から積み上げ、`quota_short_work` = 0固定

### ④ 出勤簿項目編集 UI
`Client_AttendanceSettingController::editAttendanceAction()` と
`attendance-setting/edit-attendance.tpl` に3項目を追加。

- 月規定に満たない労働時間
- 法定内残業時間
- 法定外残業時間

### ⑤ 出勤簿集計項目表示設定 UI（トリドール社専用オプション）
`Client_AditManageColumnVisibilityController` と
`adit-manage-column-visibility/index.tpl` に3項目を追加。

- 月規定に満たない労働時間
- 法定内残業時間
- 法定外残業時間

### ⑥ PCマイページへの表示
- 計算タイプが「変形労働（フレックス）」のスタッフのみ「月規定労働時間」を表示
- サマリーに集計済みならそれを表示
- 未集計（締め処理済み過去データ）の場合は同ロジックでリアルタイム計算して表示

---

## 備考

- 法定内・法定外残業時間の集計は「勤務データDL」のロジックをコピーして実装
- 「勤務データDL」自体の変更は行わない
- 値の不一致が発生した場合は新規実装側を疑う
- ロジックの統一は将来課題

## 関連ファイル（参照元）

- `application/kintai/App/Summary/MonthlySummaries/LegalOvertimeCalculator.php`
- `application/kintai/App/WorkTable/AdditionalMonthlySummarizer.php`
- `application/kintai/App/Summary/MonthlyAdditionalSummarizer.php`（1-aで新設済み）
