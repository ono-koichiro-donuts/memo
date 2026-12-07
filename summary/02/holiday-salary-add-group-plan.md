# `holiday_salary_add_group` セグメント単位化 開発プラン

## 背景・課題

### 旧設計

`holiday_salary_add_group`（概算給与・人件費の計算時の休暇時間加算先）は
`function_sight_settings` テーブルにクライアント単位で保存されていた。

`merge_work_*`（有休/特別休暇の労働時間加算フラグ）も同様にクライアント単位だったため、
加算先もクライアント単位で問題なく機能していた。

### 4-9 での変更（PR #25327）

`edit-function-sight`（時間計算オプション画面）から `merge_work_*` / `overwork_with_*` を削除し、
休暇みなし時間設定画面（`deemed-leave-hour-setting`）へのリンクに置き換えた。

これにより `merge_work_*` に相当する設定は `deemed_leave_hour_settings`（グループ×スタッフ種別×休暇種別）
へ移行したが、`holiday_salary_add_group` は `function_sight_settings` のままクライアント単位で残った。

### 生じている不整合

`deemed_leave_hour_settings` がセグメント（グループ×スタッフ種別）単位になったにもかかわらず、
`holiday_salary_add_group` だけクライアント単位のままのため、
**複数セグメントが存在するときに個別の加算先を設定できない**。

例:
| セグメント | 有休 work_time_calculation | 望ましい加算先 |
|---|---|---|
| グループA × 社員 | ON | メイングループに加算 |
| グループB × パート | ON | シフトのグループに加算 |

→ 現状は両セグメントで同じ `holiday_salary_add_group` 値が使われる。

### 現状の機能的影響

`SalaryWorkTimeStrategyFactory::build()` は `hasAddingHolidays()`（有休または特別休暇が1件でも ON）が
false のとき `holiday_salary_add_group` を参照しないため、
**みなし設定が未構成のクライアントへの悪影響はない**。

---

## 設計方針

### テーブル設計

専用テーブル `deemed_leave_hour_segment_settings` を新設する。

| カラム | 型 | 説明 |
|---|---|---|
| client_id | int | クライアントID |
| group_id | int | グループID |
| work_kind | int | スタッフ種別 |
| holiday_salary_add_group | int | 1: 全て加算 / 2: メイングループに加算 / 3: シフトのグループに加算 |

主キー: `(client_id, group_id, work_kind)`

---

## 実装工数

| # | 作業内容 | 工数 |
|---|---|---|
| 1 | DBマイグレーション: `deemed_leave_hour_segment_settings` 新設 | 0.5日 |
| 2 | 新Model作成: `Models_App_DeemedLeaveHourSegmentSetting`（CRUD + resolveSettings 連携） | 1日 |
| 3 | `DeemedLeaveHourSettingController`: 保存処理に `holiday_salary_add_group` を追加 | 0.5日 |
| 4 | みなし時間設定 UI: セグメント毎に3択追加、有休/特別休暇の `work_time_calculation=1` 時のみ活性化 | 1.5日 |
| 5 | `SalaryWorkTimeConfig::createFromDeemedSettings()`: グローバル参照 → 新Modelのセグメント値に切り替え | 0.5日 |
| 6 | `edit-function-sight` から `holiday_salary_add_group` 行を完全削除 | 0.5日 |
| 7 | 既存データ移行: `function_sight_settings` の既存値を新テーブルに移行するマイグレーション | 0.5〜1日 |
| 8 | テスト修正・追加（`SalaryWorkTimeConfig`・Controller・UI） | 1〜1.5日 |
| | **合計** | **6〜7日** |

---

## 関連ファイル

| ファイル | 役割 |
|---|---|
| `application/kintai/App/AditLog/SalaryWorkTimeConfig.php` | セグメント設定を読み込む（`createFromDeemedSettings`） |
| `application/kintai/App/AditLog/SalaryWorkTimeStrategyFactory.php` | `holiday_salary_add_group` に基づいて計算ストラテジを選択 |
| `application/kintai/App/AditLog/Summarizer.php` | `createFromDeemedSettings` → `build` の呼び出し元 |
| `application/kintai/App/SplitDaySummaries/Summary.php` | 同上 |
| `application/modules/client/controllers/DeemedLeaveHourSettingController.php` | 保存処理 |
| `application/modules/client/views/deemed-leave-hour-setting/index.tpl` | UI |
| `application/modules/client/views/edit-function-sight/index.tpl` | 削除対象 |