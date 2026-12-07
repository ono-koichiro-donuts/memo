# 1-c ② 日次集計への組み込み — 調査結果と実装設計

---

## 調査結果

### 1. daily_summaries への書き込みエントリポイント

`Models_App_DailySummaries::summaryInsert()` が唯一の書き込み口。
これを呼ぶのは `App_AditLog_Summarizer::refreshDailySummaries()` の1経路のみ。

呼び出し元は28ファイル以上あるが、全て `refreshDailySummaries()` を経由している。
バッチ処理・リアルタイム集計・グループ別・仮想モード含め例外なし。

```
App_AditLog_Summarizer::refreshDailySummaries()
  └ ループ (employee × day)
      └ queueDailySummaries() で $data を積み上げ
          └ Models_App_DailySummaries::summaryInsert() — バルク INSERT (ON DUPLICATE KEY UPDATE)
```

### 2. summaryInsert() にロジック追加が困難な理由

- `App_AditLog_Summarizer` は `logic_type` を一切参照しない
  - `variable_flex` かどうかは `group_over_night_work` テーブルを見るが、Summarizer はそれを持たない
- `summaryInsert()` は全カラムをハードコードした複雑な SQL を動的生成しており、改変の侵襲度が高い

### 3. 計算に必要な値の在処

| 必要な値 | 取得元 |
|---|---|
| `work`（勤務時間）| `daily_summaries.work` （保存済み）|
| `over`（残業時間）| `daily_summaries.over` （保存済み）|
| `holiday_type`（休日種別）| `daily_summaries.holiday_type` （保存済み）|
| `org_shift_start/end`（シフト有無判定）| `daily_summaries.org_shift_start/end` （保存済み）|
| `法定労働時間`（=480分固定）| `App_AgreedTime::DAILY_REGULAR_TIME = 480` |
| `agreed_hours`（所定労働時間）| `group_over_night_work.agreed_hours` |
| `logic_type`（残業集計ロジック種別）| `group_over_night_work.logic_type` |
| `overwork_inside_law_proc`（新旧ロジック切替）| `App_ClientAdmin::getFunctionSight()` |

**結論: `refreshDailySummaries()` 完了後にDBを再 SELECT すれば、計算に必要な全値が揃う。**

### 4. 既存の「月次追加集計」パターン

`App_Summary_MonthlyAdditionalSummarizer` が同様の「後処理」パターンで実装されている。
→ 日次も同じアーキテクチャで実装する。

---

## 実装設計

### 方針

`summaryInsert()` は改変せず、`refreshDailySummaries()` 末尾に後処理フックを追加する。

```
refreshDailySummaries() 末尾（virtualMode == false の場合のみ）
  → App_Summary_DailyFlexSummarizer::create($clientId)->summarize(...)
      └ 1. daily_summaries (or group_daily_summaries) を employees / group_over_night_work と JOIN して SELECT
      └ 2. non_stat_over / stat_over を計算
      └ 3. daily_summaries / group_daily_summaries を行ごとに UPDATE
```

### 新規クラス: App_Summary_DailyFlexSummarizer

**ファイル**: `application/kintai/App/Summary/DailyFlexSummarizer.php`

#### 設計方針

- static メソッド群ではなく **インスタンスクラス**（DI パターン）
- コンストラクタは `private` — `create()` ファクトリメソッドが唯一の生成経路
- `Zend_Db_Adapter_Abstract $db` と `bool $isNewLogic` をコンストラクタで受け取り、テスト時にモック注入可能

```php
class App_Summary_DailyFlexSummarizer
{
    private function __construct(Zend_Db_Adapter_Abstract $db, bool $isNewLogic) { ... }

    // ファクトリメソッド（static依存はここに閉じ込める）
    public static function create($clientId): self
    // App::getDb() と App_ClientAdmin::getFunctionSight() を呼んでインスタンスを返す

    public function summarize($clientId, array $employeeIds, $groupId, $fromUnixtime, $toUnixtime): void

    private function fetchRows(...): array
    // daily_summaries (or group_daily_summaries) を employees / group_over_night_work と JOIN

    private function calcNonStatOver(array $row): int
    private function calcStatOver($over, $logicType, $nonStatOver): int
    private function bulkUpdate($clientId, $groupId, $table, array $updates): void
}
```

#### fetchRows の JOIN

**groupId == 0（daily_summaries）:**
```sql
SELECT ds.employee_id, ds.unix_time, ds.work, ds.over,
       ds.holiday_type, ds.org_shift_start, ds.org_shift_end,
       gonw.logic_type, gonw.agreed_hours
FROM daily_summaries ds
JOIN employees e ON ds.client_id = e.client_id AND ds.employee_id = e.employee_id
JOIN group_over_night_work gonw
  ON ds.client_id = gonw.client_id
 AND e.group_id = gonw.group_id
 AND e.work_kind = gonw.work_kind
WHERE ds.client_id = ? AND ds.employee_id IN (...)
  AND ds.unix_time BETWEEN ? AND ?
```

**groupId > 0（group_daily_summaries）:**
```sql
-- gds.group_id = gonw.group_id で JOIN（employees.group_id は使わない）
-- WHERE に gds.group_id = ? を追加
```

### 計算ロジック

**`non_stat_over`（法定内残業時間）**

```
if logic_type == 'variable_flex':
    return 0

if isNewLogic (overwork_inside_law_proc オプションON):
    if holiday_type != WEEKDAY: return 0
    if work == 0 || over == 0: return 0
    return max(min(480 - (work - over), over), 0)

else (旧ロジック):
    if holiday_type != WEEKDAY: return 0
    if org_shift_start IS NULL || org_shift_end IS NULL: return 0
    agreedTime = agreed_hours  // group_over_night_work より
    if agreedTime < 480 && 480 <= work: return 480 - agreedTime
    if agreedTime < work && work <= 480: return work - agreedTime
    return 0
```

**`stat_over`（法定外残業時間）**

```
if logic_type == 'variable_flex':
    return 0

return max(over - non_stat_over, 0)
```

### 修正クラス: App_AditLog_Summarizer

`refreshDailySummaries()` の末尾（全バッチ INSERT 完了後）に追加:

```php
// 法定内残業時間・法定外残業時間を日次サマリーに書き込む（仮想モードは対象外）
if (!$virtualMode) {
    App_Summary_DailyFlexSummarizer::create($clientId)->summarize(
        $clientId,
        $employeeIds,
        $groupId,
        $fromUnixtime,
        $toUnixtime
    );
}
```

---

## 実装済みファイル

| ファイル | 状態 |
|---|---|
| `application/kintai/App/Summary/DailyFlexSummarizer.php` | 新規作成・実装済み |
| `application/kintai/App/AditLog/Summarizer.php` | `refreshDailySummaries()` 末尾にフック追加済み |

---

## 残課題・注意点

- 旧ロジックの `agreedTime` は `agreed_hours` を使うが、シフトから所定時間を計算するケース（`agreed_type = 'shift'`）は近似値になる。仕様備考の「不一致が発生した場合は新規実装側を疑う」に従う。
- `refreshDailySummaries()` が `virtualMode = true` で呼ばれる場合、`virtual_daily_summaries` へ書き込む。このテーブルは `non_stat_over` / `stat_over` カラムを持たないため、仮想モード時は UPDATE をスキップする（フック自体が `!$virtualMode` ガードで囲まれている）。
- `$employeeIds` が空になるケース（ブロッカーに弾かれた場合）は関数先頭で早期リターンされるため、フックを末尾に置けば自然にスキップされる。
