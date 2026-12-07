<a id="top"></a>

# 月規定労働時間 出勤簿（月次）サマリー表示 実装仕様

No.1005: 月規定労働時間を管理者側月次出勤簿のサマリー項目で表示できるようにする

---

## 元資料

`.memo/summary/05/summary1005.pdf`（このファイルと同ディレクトリ）

---

## ブランチ一覧

| タスク | ブランチ名 |
|---|---|
| 1005-1 | `feature/#25164_No5_quota_work-1_migration` |
| 1005-2 | `feature/#25164_No5_quota_work-2_ui` |

派生元: `develop`

---

## 目次

- [1005-1. マイグレーション](#1005-1)
- [1005-2. 設定UI・コントローラ・出勤簿表示](#1005-2)

---

## 背景・概要

管理者側月次出勤簿（出勤簿（月次））のサマリーに「月規定労働時間」を追加表示できるようにする。

「月規定に満たない労働時間」（`quota_short_work`）は既存実装済み。今回は同欄に
「月規定労働時間」（`quota_work`）を **`quota_short_work` の1つ上** の位置に新設する。

### 計算ロジック別の表示値

| 計算ロジック（logic_type） | 月規定労働時間 |
|---|---|
| `variable_flex`（変形労働フレックス） | 当月の月規定時間（`App_GroupOverNightWork::getVariableFlexQuotaMinutes`） |
| `month_flex`（月計算フレックス） | 基準時間 × 当月の所定労働日数（`App_GroupOverNightWork::getMonthFlexOverLimitWorkMinute`） |
| それ以外 | 00:00 固定 |

PCマイページが `$summary.info.base.monthly_flex_work` として表示している値と同一。
計算式も同パターン（`getMonthFlexOverLimitWorkMinute(...) ?: getVariableFlexQuotaMinutes(...)`）を採用する。

---

<a id="1005-1"></a>

## [1005-1. マイグレーション](#top)

branch: `feature/#25164_No5_quota_work-1_migration`

### 追加カラム

| テーブル | カラム名 | 型 | デフォルト | コメント |
|---|---|---|---|---|
| `client_monthly_column_visibility` | `quota_work` | TINYINT NOT NULL | 0 | 月規定労働時間 |

テーブルの末尾に近い `non_stat_over`, `stat_over`, `quota_short_work` の並びを
`non_stat_over`, `stat_over`, `quota_work`, `quota_short_work` とするため、
`AFTER stat_over` を指定する。

### マイグレーションファイル生成コマンド

```
docker-compose exec app php vendor/bin/phinx -cconf/phinx.docker.yml create No25164AddQuotaWorkToClientMonthlyColumnVisibility
```

### マイグレーション内容

```php
public function up()
{
    $sql = <<<SQL
ALTER TABLE `client_monthly_column_visibility`
ADD COLUMN `quota_work` TINYINT NOT NULL DEFAULT 0 COMMENT '月規定労働時間' AFTER `stat_over`,
ALGORITHM=INSTANT;
SQL;
    $this->execute($sql);
}

public function down()
{
    $sql = <<<SQL
ALTER TABLE `client_monthly_column_visibility`
DROP COLUMN `quota_work`,
ALGORITHM=INPLACE, LOCK=NONE;
SQL;
    $this->execute($sql);
}
```

---

<a id="1005-2"></a>

## [1005-2. 設定UI・コントローラ・出勤簿表示](#top)

branch: `feature/#25164_No5_quota_work-2_ui`

### 変更ファイル一覧

| ファイル | 変更内容 |
|---|---|
| `application/kintai/App/AditManageColumnVisibility.php` | `DEFAULT_SETTING` に `quota_work` を追加 |
| `application/modules/client/views/adit-manage-column-visibility/input-work-time.tpl` | `quota_work` チェックボックス行を追加 |
| `application/modules/client/views/adit-manage-column-visibility/dictionary.yaml` | `quota_work` エントリを追加 |
| `application/modules/client/views/adit-manage/info.tpl` | `quota_work` 表示ブロックを追加 |
| `application/modules/client/views/adit-manage/dictionary.yaml` | `quota_work` エントリを追加 |
| `application/modules/client/controllers/AditManageController.php` | `quota_work` の値をセットするブロックを追加 |

---

### 1. AditManageColumnVisibility.php

`DEFAULT_SETTING` 配列の `'quota_short_work'` の直前に追加する。

```php
// 変更前
'over_time' => '1',
'quota_short_work' => '0',
'non_stat_over' => '0',

// 変更後
'over_time' => '1',
'quota_work' => '0',
'quota_short_work' => '0',
'non_stat_over' => '0',
```

---

### 2. input-work-time.tpl

`{text id='quota_short_work'}` の `<tr>` ブロック（L22〜28）の直前に追加する。

```html
<tr>
  <th>{text id='quota_work'}</th>
  <td>
    160:00
    <input type="checkbox" name="column_visibility[quota_work]">
  </td>
</tr>
```

> `160:00` は他の行に合わせたダミーのプレビュー値。

---

### 3. adit-manage-column-visibility/dictionary.yaml

ファイル末尾に追加する。

```yaml
quota_work:
  ja: '月規定労働時間'
  en: 'scheduled monthly working hours'
  ko: '월 규정 근무시간'
  th: 'ชั่วโมงทำงานต่อเดือน'
  es: 'Horas prescritas de trabajo por mes'
  vi: 'Số giờ làm việc dự kiến mỗi tháng'
  tw: '每月規定工作時間'
  cn: '每月规定工作时间'
```

> 訳語は `employee/views/attendance/dictionary.yaml` のキー `'0649'` から流用。
> グローバル辞書・モジュール辞書に同一タームが存在しないことは grepdic で確認済み。

---

### 4. adit-manage/info.tpl

`{if $column_visibility.quota_short_work}` ブロック（L229）の直前に追加する。

```smarty
{if $column_visibility.quota_work}
    {if $column_count % 2 === 0}<tr>{/if}
    {assign var=column_count value=$column_count+1}
    <th>{text id='quota_work'}</th>
    {if $from_unixtime < $testing_info.min_watchable_day}
        <td style="background-color: #808080">&nbsp;</td>
    {else}
        <td>{jobcan_time time=$monthly.info.base.quota_work|default:0 format='%H:%M' const=1}</td>
    {/if}
    {if $column_count % 2 === 0}</tr>{/if}
{/if}
```

---

### 5. adit-manage/dictionary.yaml

ファイル末尾に追加する。

```yaml
quota_work:
  ja: '月規定労働時間'
  en: 'scheduled monthly working hours'
  ko: '월 규정 근무시간'
  th: 'ชั่วโมงทำงานต่อเดือน'
  es: 'Horas prescritas de trabajo por mes'
  vi: 'Số giờ làm việc dự kiến mỗi tháng'
  tw: '每月規定工作時間'
  cn: '每月规定工作时间'
```

---

### 6. AditManageController.php

`$columnVisibility` 取得（L559）後、既存の「法定内外残業・月規定不足」ブロック（L561〜580）の
**直後** に追加する。

```php
// 月規定労働時間
if ($monthly !== null && !empty($columnVisibility['quota_work'])) {
    $monthly['info']['base']['quota_work'] =
        App_GroupOverNightWork::getMonthFlexOverLimitWorkMinute(
            $this->_clientId,
            $params['employee_id'],
            $params['year'],
            $params['month']
        )
        ?: App_GroupOverNightWork::getVariableFlexQuotaMinutes(
            $this->_clientId,
            $params['employee_id'],
            $params['year'],
            $params['month']
        );
}
```

---

## テスト対応

### マイグレーション適用後に壊れるテスト

`client_monthly_column_visibility` テーブルに `quota_work` カラムが追加されることで、
`SELECT *` の結果に新カラムが混入し以下のテストが失敗する（`assertSame` による strict 比較）。

| テストファイル | 影響メソッド |
|---|---|
| `tests/application/kintai/App/AditManageColumnVisibilityTest.php` | `provider_get` 全ケース（client_id=50000 の3ケース） |
| `tests/application/kintai/Models/App/ClientMonthlyColumnVisibilityTest.php` | `provider_get` 全ケース（client_id=50000 の3ケース） |

**修正方法:** 各 expected 配列に `'quota_work' => '0'` を追加する。

追加位置は `SELECT *` のカラム順（DB列定義順）に従い `'stat_over'` の直後・`'quota_short_work'` の直前。

```php
// 変更前
... 'stat_over' => '0', 'quota_short_work' => '0'

// 変更後
... 'stat_over' => '0', 'quota_work' => '0', 'quota_short_work' => '0'
```

`AditManageColumnVisibilityTest` の client_id=99999 ケース（DB レコードなし → `DEFAULT_SETTING` を返す）は
`get()` の戻り値が `DEFAULT_SETTING` のキー順になるため、`quota_short_work` の直前に追加する：

```php
// 変更前
... 'over_time' => '1', 'quota_short_work' => '0', 'non_stat_over' => '0', ...

// 変更後
... 'over_time' => '1', 'quota_work' => '0', 'quota_short_work' => '0', 'non_stat_over' => '0', ...
```

### Fixture の確認

マイグレーション適用後、Fixture（`AditManageColumnVisibilityTest/Fixture.php` 等）の INSERT 文に
`quota_work` が含まれていない場合でも `DEFAULT 0` により自動補完されるため、
Fixture 自体の変更は原則不要。ただし適用後に `SHOW COLUMNS` で実際のカラム順を確認してから
expected 配列の修正位置を決定すること。

---

## 補足: 多言語辞書対応

`quota_work` の各言語訳語は `employee/views/attendance/dictionary.yaml` の `'0649'` キーから流用済みのため、
翻訳チームへの追加依頼は不要。