# 1-c-8: 出勤簿（月次）に法定内外残業・月規定不足を表示

## 概要

PCマイページおよび管理画面（adit-manage）の出勤簿（月次）において、`non_stat_over`（法定内残業）・`stat_over`（法定外残業）・`quota_short_work`（月規定不足時間）の3値を表示する。

---

## 仕様

### 表示値の取得元

`monthly_summaries` テーブルの集計済み値を参照する。

- 集計済み値が存在する場合：そのまま表示
- NULL（締め処理済み過去データ等）の場合：`MonthlyStatHoursSummarizer::resolveForDisplay()` でリアルタイム計算にフォールバック

### 表示ルール

- 値が `0` の場合は **空欄** で表示（ゼロを明示しない）
- 表示順は `over_time` → `quota_short_work` → `non_stat_over` → `stat_over` → `night_time`（`AttendanceSettingController` の定義順に合わせる）

---

## 改修対象

### PCマイページ

#### (1) コントローラ（既実装済み）

`application/modules/employee/controllers/AttendanceController.php`

`monthly_summaries` から3値を取得し、`MonthlyStatHoursSummarizer::resolveForDisplay()` でNULL時フォールバックを行う。

#### (2) テンプレート

`application/modules/employee/views/attendance/parts/info.tpl`

3値を `over_time` と `night_time` の間に追加。値が0の場合は空欄（`{if}` で囲む）。

---

### 管理画面（adit-manage）

#### (1) コントローラ

`application/modules/client/controllers/AditManageController.php`

`$columnVisibility` 取得後、表示フラグに応じて `MonthlyStatHoursSummarizer::resolveForDisplay()` を呼び出し、`$monthly['info']['base']` に3値をセット。

#### (2) テンプレート

`application/modules/client/views/adit-manage/info.tpl`

`over_time` と `night_time` の間に3値を追加。値が0の場合は空欄。フリープラン期間はグレー表示（既存パターンに倣う）。

#### (3) 辞書

`application/modules/client/views/adit-manage/dictionary.yaml` の末尾に `quota_short_work`・`non_stat_over`・`stat_over` を追加（`ja` のみ）。

---

## 備考

- 多言語辞書対応が別途必要
