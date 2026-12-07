# summary1系 翻訳依頼リスト（ja のみ登録済みエントリ）

branch: `feature/#23964_add_monthly_legal_summary-1a_18_localization`
調査方法: `git diff develop...HEAD -- '*dictionary.yaml'` の差分から `ja` のみのエントリを抽出

---

## application/kintai/App/dictionary.yaml

| キー | ja |
|---|---|
| `ar_quota_short_work` | 月規定に満たない労働時間 |

---

## application/modules/client/views/adit-manage-column-visibility/dictionary.yaml

| キー | ja |
|---|---|
| `quota_short_work` | 月規定に満たない労働時間 |

---

## application/modules/client/views/adit-manage/dictionary.yaml

| キー | ja |
|---|---|
| `quota_short_work` | 月規定に満たない労働時間 |

---

## application/modules/client/views/attendance-setting/dictionary.yaml

| キー | ja |
|---|---|
| `quota_short_work` | 月規定に満たない労働時間 |

---

## application/modules/client/views/csv-decimal-cast/dictionary.yaml

| キー | ja |
|---|---|
| `quota_short_work` | 月規定に満たない労働時間 |

---

## application/modules/client/views/over-work/dictionary.yaml

| キー | ja |
|---|---|
| `specify_by_calendar_days` | 月の暦日数別に指定する |
| `monthly_standard_hours` | 月別基準時間 |
| `monthly_standard_hours_setting` | 月別基準時間設定 |
| `monthly_standard_hours_tooltip` | 月別基準時間が個別に設定されない場合の基準値となります |
| `year_designation` | 年指定 |
| `copy_from_prev_year` | 前年の基準時間をコピー |
| `copy_from_existing` | 既存設定の基準時間をコピー |
| `do_copy` | コピーする |
| `bulk_operation` | 一括操作 |
| `reset_to_default` | 初期設定に戻す |
| `year_month` | 年月 |
| `monthly_prescribed_hours` | 月規定時間 |
| `overtime_base_hours` | 法定外労働時間の基準時間 |
| `use_monthly_prescribed_hours` | 月規定時間を利用する |
| `auto_apply_legal_working_hours_limit` | 法定労働時間の総枠を自動適用する |
| `legal_working_hours_limit_formula` | [法定労働時間の総枠＝1週間の法定労働時間（40時間）×清算期間の暦日数÷7日] |

---

## application/modules/employee/views/attendance/dictionary.yaml

| キー | ja |
|---|---|
| `quota_short_work` | 月規定に満たない労働時間 |

---

## 備考

- `quota_short_work` が複数ファイルに登録されているのはコンテキストにより読み込まれる辞書が異なるため（意図的）
- `over-work/dictionary.yaml` への追加が最多（16エントリ）
