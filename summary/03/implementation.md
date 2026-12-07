<a id="top"></a>

# 分割残業時間の法定外残業ベース計算 実装仕様

集計フェーズ5 - 5. 分割残業時間の計算を、項目「法定外残業時間」を元に計算できるようにする

---

## 元資料

`.memo/summary/03/summary5.pdf`（このファイルと同ディレクトリ）

---

## ブランチ一覧

| タスク | ブランチ名 |
|---|---|
| 5-1 | `feature/#24184_5_divided_stat_over-1_migration` |
| 5-2 | `feature/#24184_5_divided_stat_over-2_ui` |
| 5-3 | `feature/#24184_5_divided_stat_over-3_staff_detail` |
| 5-4 | `feature/#24184_5_divided_stat_over-4_filter` |
| 5-5 | `feature/#24184_5_divided_stat_over-5_regular` |

派生元: `feature/#23964_add_monthly_legal_summary`

---

## 目次

- [5-1. マイグレーション](#5-1)
- [5-2. 設定UI（所定時間・残業・深夜設定）](#5-2)
- [5-3. スタッフ詳細への表示](#5-3)
- [5-4. 集計ロジック変更（通常勤務形態以外）](#5-4)
- [5-5. 集計ロジック変更（通常勤務形態）](#5-5)

---

## 背景・概要

「勤務データDL」で出力される「分割残業時間」は、現在は**実残業時間**（`$row['over']`）を元に計算している。
この改修では、「所定時間・残業・深夜設定」に新設する `use_divided_stat_over` フラグが ON の場合、
**法定外残業時間**（`overwork_outside_law`）を元に計算するよう切り替える。

### 計算タイプ別スコープ

チェックボックスを表示するのはC/D区分のみ。全計算タイプ一覧（PDF記載順。`week` はPDF未記載のためコード定義順に挿入）。

**区分凡例：**
- A 法定内残業時間の値が 0 で計算されている
- B 法定内残業時間の値は出力されるが正確ではない（ヘルプページでは集計されない扱い）
- C 法定内残業時間の値が出力され、ヘルプページにも記載がある
- D 法定内残業時間の値が出力される（開発中）

| logic_type 値 | 表示名 | 区分 | チェックボックス |
|---|---|---|---|
| `day` | 日計算 | C | 表示 |
| `day_week` | 日計算（曜日毎） | C | 表示 |
| `day_or_week` | 日または週（多い方） | B | 非表示 |
| `day_or_week_or_month` | 日または週または月（多い方） | B | 非表示 |
| `hour` | 時刻指定 | B | 非表示 |
| `week` | 週計算 | ― | 非表示（PDF未記載・区分確認中） |
| `month` | 月計算 | A | 非表示 |
| `month_flex` | 月計算（フレックス） | A | 非表示 |
| `year` | 年計算 | A | 非表示 |
| `year_flex` | 年計算（フレックス） | A | 非表示 |
| `approved` | 申請 | B | 非表示 |
| `outof_shift` | シフト外労働時間 | C | 表示 |
| `regular` | 通常勤務形態 | D | 表示 |
| `variable_flex` | 変形労働（フレックス） | D | 表示 |

---

<a id="5-1"></a>

## [5-1. マイグレーション](#top)

branch: `feature/#24184_5_divided_stat_over-1_migration`

### 追加カラム

| テーブル | カラム名 | 型 | デフォルト | コメント |
|---|---|---|---|---|
| `group_over_night_work` | `use_divided_stat_over` | boolean | FALSE | 分割残業時間に法定外残業を使用する |
| `group_over_night_work_history` | `use_divided_stat_over` | boolean | FALSE | 分割残業時間に法定外残業を使用する |

> PDF 原文は `use_devided_stat_over`（typo）。正しいスペルの `use_divided_stat_over` を採用する。

### マイグレーションファイル生成コマンド

```
docker-compose exec app php vendor/bin/phinx -cconf/phinx.docker.yml create No<issue番号>AddUseDividedStatOver
```

### マイグレーション内容

```sql
ALTER TABLE group_over_night_work
    ADD COLUMN use_divided_stat_over BOOLEAN NOT NULL DEFAULT FALSE AFTER without_legalholiday_work;

ALTER TABLE group_over_night_work_history
    ADD COLUMN use_divided_stat_over BOOLEAN NOT NULL DEFAULT FALSE AFTER without_legalholiday_work;
```

> `AFTER without_legalholiday_work` は仕様書の「追加位置は〔法定休日は残業計算しない〕の次の行」に対応。

---

<a id="5-2"></a>

## [5-2. 設定UI（所定時間・残業・深夜設定）](#top)

branch: `feature/#24184_5_divided_stat_over-2_ui`

### 変更ファイル

| ファイル | 種別 | 変更内容 |
|---|---|---|
| `application/kintai/App/GroupOverNightWork.php` | App | 読み込み・保存に `use_divided_stat_over` を追加 |
| `application/modules/client/views/over-work/index.tpl` | View | チェックボックス HTML 追加・表示制御 JS 追加 |
| `application/modules/client/views/over-work/dictionary.yaml` | 辞書 | ラベルテキスト追加 |

### App_GroupOverNightWork の変更

#### 読み込み（`loadFromRow()` 相当）

`$data['without_legalholiday_work'] = @$row['without_legalholiday_work'];` のすぐ後に追加：

```php
$data['use_divided_stat_over'] = (bool)$row['use_divided_stat_over'];
```

#### デフォルト値（新規設定作成時）

`$appInfo['without_legalholiday_work'] = 'no';` のすぐ後に追加：

```php
$appInfo['use_divided_stat_over'] = false;
```

#### 保存（INSERT ... ON DUPLICATE KEY UPDATE）

INSERT カラムリストと VALUES、ON DUPLICATE KEY UPDATE 句に `use_divided_stat_over` を追加する。
保存値は `(@$params['use_divided_stat_over']) ? 1 : 0`（boolean → 0/1）。

既存の `without_legalholiday_work` の保存と同パターン：

```php
// カラムリストに追加
" use_divided_stat_over,"

// $data[] 追加（without_legalholiday_work の次）
$data[] = (@$params['use_divided_stat_over']) ? 1 : 0;

// ON DUPLICATE KEY UPDATE に追加
"use_divided_stat_over = values(use_divided_stat_over),"
```

### View の変更（index.tpl）

#### チェックボックスの追加

`without_legalholiday_work` チェックボックス（L1080〜1083）のすぐ後に追加：

```html
<div id="use_divided_stat_over_row" style="display: none;">
    <input type="checkbox" id="use_divided_stat_over_1"
           name="use_divided_stat_over" value="1"
           {if $params.use_divided_stat_over}checked{/if} />
    <label for="use_divided_stat_over_1">{text id='use_divided_stat_over'}</label>
</div>
```

#### 表示制御 JavaScript

チェックボックスは計算タイプが C/D（`day`, `day_week`, `outof_shift`, `regular`, `variable_flex`）の場合のみ表示する。
既存の `$('#logic_type').change(...)` イベントハンドラに以下の表示制御を追加する：

```javascript
var DIVIDED_STAT_OVER_TYPES = ['day', 'day_week', 'outof_shift', 'regular', 'variable_flex'];
function updateDividedStatOverVisibility(logicType) {
    if (DIVIDED_STAT_OVER_TYPES.indexOf(logicType) >= 0) {
        $('#use_divided_stat_over_row').show();
    } else {
        $('#use_divided_stat_over_row').hide();
        $('#use_divided_stat_over_1').prop('checked', false);
    }
}
// 初期表示時
updateDividedStatOverVisibility($('#logic_type').val());
// 変更時
$('#logic_type').change(function () {
    updateDividedStatOverVisibility($(this).val());
});
```

### 辞書エントリ

`application/modules/client/views/over-work/dictionary.yaml` に追加：

```yaml
use_divided_stat_over:
  ja: 分割残業時間の計算に法定外残業時間を利用する
```

> 多言語対応は別途翻訳チームに依頼。

---

<a id="5-3"></a>

## [5-3. スタッフ詳細への表示](#top)

branch: `feature/#24184_5_divided_stat_over-3_staff_detail`

### 変更ファイル

| ファイル | 変更内容 |
|---|---|
| `application/modules/client/controllers/EditEmployeeController.php` | `use_divided_stat_over` が true の場合にメッセージを追加 |

### 変更内容

`without_legalholiday_work` の表示処理（L1578〜1581）のすぐ後に追加：

```php
// 分割残業時間に法定外残業を使用する（チェックあり時のみ表示）
if (!empty($overNightWork['use_divided_stat_over'])) {
    $logicMsg[] = App_Front::getTextById('use_divided_stat_over_detail', App_Front::getCurrentLang());
}
```

表示名は「分割残業時間に法定外残業を使用する」（仕様書の名称）。

テキストIDは `use_divided_stat_over_detail` として `application/modules/client/views/over-work/dictionary.yaml` に登録する：

```yaml
use_divided_stat_over_detail:
  ja: 分割残業時間に法定外残業を使用する
```

> グローバル辞書・モジュール辞書に同一タームが存在するか `grepdic` で確認してから登録すること。

---

<a id="5-4"></a>

## [5-4. 集計ロジック変更（通常勤務形態以外）](#top)

branch: `feature/#24184_5_divided_stat_over-4_filter`

### 概要

「勤務データDL」実行時に `use_divided_stat_over` を参照し、フィルタへ渡す前に分割残業時間の分数を事前計算して `$row['under_42']` 等にセットする。
フィルタ側（`filterOverDivisionDec()` / `_filterOverDivisionTime()`）は既に `$row['under_42']` が存在する場合はそちらを優先するパスを持っているため、変更は呼び出し側のみになる。

### データの流れ

現状：
```
$row['over']['h'], ['m'] → filterOverDivisionDec() 内で計算 → under_42, over_42_60, ...
```

変更後（`use_divided_stat_over = true` かつスコープ内計算タイプの場合）：
```
$row['overwork_outside_law']（分単位整数）
  → フィルタ呼び出し前に calcDivisionMinutes() で計算
  → $row['under_42'], ['over_42_60'], ... にセット
  → filterOverDivisionDec() の「行に分割残業時間が入っている場合を優先」パスで処理
```

### 変更ファイル

| ファイル | 変更内容 |
|---|---|
| `application/kintai/App/Csv/WorkTable/Jobcan/Filter.php` | `use_divided_stat_over` を受け取るセッターと、分割計算ヘルパーの追加 |
| 勤務データDL の呼び出し側（WorkTable 等） | `use_divided_stat_over` 参照・事前計算の実施 |

### Filter.php への追加

`use_divided_stat_over` フラグと `所定時間・残業・深夜設定` の読み込みを受け取れるよう、セッターを追加する：

```php
/** @var bool $useStatOverForDivision 分割残業時間に法定外残業を使用するか */
private $useStatOverForDivision = false;

public function setUseStatOverForDivision($flag)
{
    $this->useStatOverForDivision = (bool)$flag;
}

/**
 * 法定外残業時間（分）から分割残業時間の各区分を計算する
 *
 * @param int $overMinutes 法定外残業時間（分単位整数）
 * @return array under_42/over_42_60/over_45/over_45_60/over_60 の分数配列
 */
private function calcDivisionMinutes($overMinutes)
{
    return [
        'under_42'   => self::_timePartition(0,    2520, $overMinutes),
        'over_42_60' => self::_timePartition(2520, 3600, $overMinutes),
        'over_45'    => self::_timePartition(0,    2700, $overMinutes),
        'over_45_60' => self::_timePartition(2700, 3600, $overMinutes),
        'over_60'    => self::_timePartition(3600, PHP_INT_MAX, $overMinutes),
    ];
}
```

#### 事前計算処理の実施箇所

`_filterArray()` → `_filterTime()` → `_filterOver()` の流れで、`_filterOver()` が `$this->_filterOverDivisionTime($row)` を呼ぶ直前に事前計算を入れる（または `filterTimeFormatDec()`・`filterTimeFormatTime()` 内の `$key === 'over'` 分岐で実施する）。

事前計算処理（`$row['under_42']` がまだセットされておらず `useStatOverForDivision` が true の場合）：

```php
if ($this->useStatOverForDivision && !isset($row['under_42'])) {
    $overMinutes = isset($row['overwork_outside_law']) ? (int)$row['overwork_outside_law'] : 0;
    $row = array_merge($row, $this->calcDivisionMinutes($overMinutes));
}
```

### 所定時間・残業・深夜設定の取得タイミング

仕様書の記載通り、勤務データDL は「ダウンロード対象期間の終了日時点を基準にスタッフ単位で所定時間・残業・深夜設定を取得する」既存処理を持つ。
`use_divided_stat_over` はその取得結果から読み取り、`setUseStatOverForDivision()` をスタッフ毎に呼ぶ。

### 注意事項

- `use_divided_stat_over` が ON でも、計算タイプがスコープ外（A/B区分）の場合は事前計算をスキップする。スコープ外の計算タイプでは設定UIにチェックボックスが表示されないため、通常 false が保存されているはずだが、念のためチェックを入れる。
- `overwork_outside_law` は月次集計（sum）行と日次行の両方に存在する。勤務データDLは月次集計（sum）を使うため、`sum['overwork_outside_law']` を参照する。

---

<a id="5-5"></a>

## [5-5. 集計ロジック変更（通常勤務形態）](#top)

branch: `feature/#24184_5_divided_stat_over-5_regular`

### 概要

通常勤務形態（`regular`）では `App_Summary_ExtensionSummarizerMonthCalculator` が日毎の分割残業時間を計算し、結果を `DailyExtensionSummaryMonthly` に格納、さらに集計テーブルに保存している。
勤務データDLはその保存値を読み出す。

`use_divided_stat_over = true` の場合、法定外残業時間（`stat_over`）を元にした分割残業時間を**別枠で**計算・保存し、勤務データDLがそちらを参照するよう切り替える。

### 現状の通常勤務形態データフロー

```
ExtensionSummarizer::calculateDay()
  → getHours()  → $over（実残業時間、分単位）
  → monthCalculator->calculate($date, $over)
  → DailyExtensionSummaryMonthly に月次分割残業が格納される
       (monthOverUnder42, monthOverBetween42_60, ...)
  → 保存

WorkTable.php L1977 以降
  → extensionSummaries[$employeeId][$unixTime]->monthly->monthOverUnder42 等を参照
  → $summary['under_42'] 等にセット
  → Filter.php に渡す
```

### 変更方針

#### `ExtensionSummarizerMonthCalculator` への stat_over 系計算追加

`calculate($date, $over)` の引数に加えて、法定外残業時間 `$statOver` を受け取り、別系列で分割残業時間を計算して保存する。

```php
// 既存: $over（実残業）ベースの計算（そのまま維持）
// 追加: $statOver（法定外残業）ベースの計算

$this->osum_stat += $statOver;
$this->u42_stat[$n] = min(42 * 60, $this->osum_stat);
// ... 同様に ud42_stat, bd42_60_stat, ... を計算
$this->monthly->monthOverUnder42Stat    = $this->ud42_stat[$n];
$this->monthly->monthOverBetween42_60Stat = ...;
// ...
```

`DailyExtensionSummaryMonthly` に stat_over ベースのフィールドを追加する：

| 追加フィールド | 対応する既存フィールド |
|---|---|
| `monthOverUnder42Stat` | `monthOverUnder42` |
| `monthOverBetween42_60Stat` | `monthOverBetween42_60` |
| `monthOverUnder45Stat` | `monthOverUnder45` |
| `monthOverBetween45_60Stat` | `monthOverBetween45_60` |
| `monthOverOver60Stat` | `monthOverOver60` |

#### `ExtensionSummarizer` の変更

`calculateDay()` 内で月の集計を呼ぶ箇所（L348）：

```php
// 現状
$this->monthCalculator->calculate($currentDate, $over);

// 変更後（法定外残業時間も渡す）
$statOver = $extensionSummary != null ? $extensionSummary->weekly->statOver : 0;
$this->monthCalculator->calculate($currentDate, $over, $statOver);
```

#### `WorkTable.php` の変更

`use_divided_stat_over = true` の場合、`monthOverUnder42Stat` 等の stat_over ベースの値を参照する：

```php
if (self::$_overWorkInstance->isLogicTypeRegular()) {
    // ...
    if (!empty($extensionSummaries) && isset($extensionSummaries[$employeeId][$summary['unix_time']])) {
        $ex = $extensionSummaries[$employeeId][$summary['unix_time']];
        if (!is_null($ex)) {
            if ($useDividedStatOver) {
                // 法定外残業ベースの分割残業時間を参照
                $summary['under_42']   = $ex->monthly->monthOverUnder42Stat;
                $summary['over_42_60'] = $ex->monthly->monthOverBetween42_60Stat;
                $summary['over_45']    = $ex->monthly->monthOverUnder45Stat;
                $summary['over_45_60'] = $ex->monthly->monthOverBetween45_60Stat;
                $summary['over_60']    = $ex->monthly->monthOverOver60Stat;
            } else {
                // 既存: 実残業ベースの分割残業時間を参照
                $summary['under_42']   = $ex->monthly->monthOverUnder42;
                // ...
            }
        }
    }
}
```

`$useDividedStatOver` は、当該スタッフの `所定時間・残業・深夜設定` から `use_divided_stat_over` を読み取った値。

### 変更ファイル一覧

| ファイル | 変更内容 |
|---|---|
| `application/kintai/App/Summary/ExtensionSummarizerMonthCalculator.php` | `calculate()` に `$statOver` 追加・stat_over ベースの計算系列を追加 |
| `application/kintai/Models/App/DailyExtensionSummaryMonthly.php` | stat_over ベースの5フィールド追加 |
| `application/kintai/Models/App/DailyExtensionSummary.php` | stat_over ベースの月次型定数（`MONTH_OVER_UNDER_42_STAT_OVER` 等）追加・`MONTHLY_TYPES` に追加・`getValue()/setValue()` に対応ケース追加 |
| `application/kintai/App/Summary/ExtensionSummarizer.php` | `calculateDay()` で `$statOver` を `monthCalculator->calculate()` に渡す |
| `application/kintai/App/WorkTable.php` | `isLogicTypeRegular()` 分岐で `use_divided_stat_over` に応じて参照フィールドを切り替え |

### 制限事項（仕様書より）

- 1か月以上または年間でダウンロードした場合、締め処理時点の設定と異なるものが使われる可能性がある。
- 通常勤務形態では、この機能のリリース前に締め処理が行われた期間に対して法定外残業ベースで出力すると、`monthOverUnder42Stat` 等が未保存（0 または NULL）のため空欄が出力される可能性がある。
  - 1か月以内の期間であれば締め処理時点の設定が使われるため、この問題はそれを超える範囲に限定される。

---

## 補足: マネーフォワード用 API への対応

マネーフォワード用 API は勤務データDLとは異なる方法で分割残業時間を出力している。
**この改修のスコープ外**とし、別途対応要否を確認する。
