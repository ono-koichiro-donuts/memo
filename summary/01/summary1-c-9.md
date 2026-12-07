# 1-c-9: 勤務データDLに法定内外残業・月規定不足を追加

## 概要

勤務データダウンロード（CSV）に以下を追加する。

- 「月規定に満たない労働時間」（`quota_short_work`）の出力項目追加（`monthly_summaries` から取得）
- `overwork_inside_law`・`overwork_outside_law` は現行ロジックのまま維持
- `stat_over`・`non_stat_over` は出勤簿・PCマイページ表示用であり、勤務データDLには用いない
- 端数処理は `App_CsvSetting` のオプション設定に従う

---

## 仕様

### (1) 出力フォーマット

「月規定に満たない労働時間」を勤務データDLの出力項目として追加する。

- 集計粒度は **期間合計** および **期間合計+両方**（1日単位での出力は不可）

### (2) 取得元

`quota_short_work` は `monthly_summaries` テーブルの集計済み値を参照する。

- NULLの場合は `MonthlyStatHoursSummarizer::resolveForDisplay()` でリアルタイム計算にフォールバック
- `overwork_inside_law`・`overwork_outside_law`（法定内/外残業）は **現行ロジックのまま維持**する
  - 将来的には `stat_over`・`non_stat_over` に寄せる方針だが、まず現行値との差異を確認するため今回は変更しない

---

## 改修対象

### (1) `WorkTable.php`

`calcSum()` メソッドにおける月次集計値の組み立て処理。

- `$sum['quota_short_work']` を `monthly_summaries` から取得する

### (2) `Filter.php`（2箇所）

出力フィルタリング処理の2箇所に `quota_short_work` を追加する。

### (3) 端数処理

`App_CsvSetting` の `$COLUMNS`・`$TIME_COLUMNS` に追加済みの `quota_short_work` に対し、端数処理オプション設定を適用する。

---

## 備考

- `overwork_inside_law`・`overwork_outside_law` は今回変更しない（現行ロジック維持）
- 多言語辞書対応が別途必要


feature/#23964_add_monthly_legal_summary-1c_9_work_dl_quota_short_work
