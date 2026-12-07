# QA 対応（変形労働（フレックス）の残業時間の基準）の相談事項

## 傍流のコレクション（GroupEmployeeCollection 案）が扱う行の範囲

記録日: 2026-10-30。状態: 対応済み（2026-11-10。以下は対応前の記録）

### 結論

- `deemed_*` が参考値になるのは、`group_daily_summaries` 由来の行だけである。「全ての打刻場所」の行のうち打刻のない日は `daily_summaries` の行で、`deemed_*` は正しい値である。
- 期間形式（勤務データDLの集計単位「打刻ごと」、`summary_format = 'term'`）の行は、`getSplitedByAditSummaries()` が打刻の区間から `start`・`end`・`work` だけを組み立てたもので、`deemed_*` が存在しない。「打刻ごと」で選べる出力項目に残業関連の列はない。
- `GroupEmployeeCollection` の docblock に、用いる場合としてこの2つを書いた（`7ffb419e8e`）。

### 経緯

- 主従を正す案では、本流を `App_Summary_DailySummaries_EmployeeCollection`（スタッフ単位、`real_work + deemed_*` 基準）とし、傍流として `GroupEmployeeCollection`（`work` 基準）を新設する。
- Claude は「`GroupEmployeeCollection` の docblock に『期間形式の行など、1日1行のスタッフ単位ではない行にも使う』と一言添えるのがよい」と提案した。
- 理由: `App_WorkTable`（勤務データDL）では、傍流のファクトリを選ぶ条件に、打刻場所の指定（`'all'`・グループID）だけでなく、期間形式（`$option->getSummaryFormatIsTerm()`）も含まれる。期間形式の行は、打刻グループ別の行ではない。

### コード上の根拠

- `application/kintai/App/WorkTable.php:968-973`: 本流のファクトリを使う条件 `$isStaffDailySummaries = !getSummaryFormatIsTerm() && !($aditLogGroupId == 'all') && !($aditLogGroupId > 0)`
- `application/kintai/App/WorkTable.php:1122-1169`: 日次サマリデータの取得の分岐
  - 期間形式: `App_SplitSummaryModule::getSplitedByAditSummaries()`（#20976「同一打刻場所で複数回勤務した場合のデータ抽出方法」）
  - `'all'`: `App_SplitSummaryModule::searchDailySummaries()`
  - グループID 指定: `App_GroupSummaryModule::searchDailySummaries()`
  - 指定なし: `App_SummaryModule::searchDailySummaries()`
- `App_SplitSummaryModule::getSplitedByAditSummaries()`（`application/kintai/App/SplitSummaryModule.php:111-`）は、`Models_App_DailySummaries::getCurrentShiftTime()` などから、打刻ごとに分割した行を組み立てる。

### 確かめていないこと

- 期間形式の行の中身（1日に複数行になる条件、`work`・`real_work`・`deemed_*` が入っているか、どの値か）
- `'all'` の行（`App_SplitSummaryModule::searchDailySummaries()`）が、`group_daily_summaries` の行なのか
- 傍流の docblock や名前で、期間形式の行をどう表すか（そもそも書くべきか）

## 月規定不足時間の基準となる時間

記録日: 2026-11-04。状態: 対応済み（労働時間（`work`）基準に決定し、保存値を修正した。以下は決定前の記録）

### 質問の内容

月規定不足時間の基準は「労働時間（休暇みなし時間設定の労働時間計算を反映済み）」でよいか。残業時間の基準（`real_work + deemed_leave_for_over`）に揃えるべきか。

### コードの現状

| 箇所 | 基準 |
|---|---|
| `origin/develop` の表示・保存値 | `work` |
| 現在の表示（`resolveForDisplay()` のフォールバック） | `work` |
| 現在の保存値（`calc_work` = `$acc->totalForLegal()`。`c2caf0c4d9` で変更） | `real_work + deemed_leave_for_legal_over` |

保存値の `deemed_leave_for_legal_over` 基準は、どちらの回答でも直す必要がある（このPRの不具合）。影響は variable_flex と `month_flex` の両方。

### 4パターンの比較

月規定時間 9600、実労働 9400、休暇 480 の場合。

| 労働時間計算 | 残業時間計算 | 残業時間 | 不足（`work` 基準） | 不足（`real_work + deemed_leave_for_over` 基準） |
|---|---|---|---|---|
| する | する | 280 | 0 | 0 |
| しない | しない | 0 | 200 | 200 |
| する | しない | 0 | 0 | 200 |
| しない | する | 280 | 200 | 0 |

### 回答後の対応

- `work` の場合: 保存時も、法定外残業時間と月規定不足時間に別々の値を使う（`$workForLegalOver` の仕組みを使える）。
- `real_work + deemed_leave_for_over` の場合: 表示と保存値の両方の月規定不足時間を、この基準に揃える。
- いずれも `month_flex` の扱いを含めて確認する。
