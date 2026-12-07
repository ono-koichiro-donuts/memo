# 1-c-7: CSVダウンロード端数処理設定に quota_short_work を追加

## 概要

`App_CsvSetting.php` の端数処理対象項目定義に `quota_short_work`（月規定不足時間）を追加する。

---

## 改修対象

**`application/kintai/App/CsvSetting.php`**

### (1) `$TIME_COLUMNS` への追加

時間値（分単位）として端数処理の対象となる項目一覧。`over` の直後に追加。

```php
'quota_short_work',
```

### (2) `$COLUMNS` への追加

CSV出力項目として端数処理設定の対象となる項目一覧。`over` の直後に追加。

```php
'quota_short_work',
```

---

## 備考

- `overwork_inside_law`（法定内残業）・`overwork_outside_law`（法定外残業）は既存項目として定義済みのため追加不要
- `quota_short_work` のみ新規追加
- 多言語辞書対応が別途必要
