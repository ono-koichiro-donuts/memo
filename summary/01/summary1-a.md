# 1-a 全体の概念整理

## 背景・目的

variable_flex（変形労働フレックス）勤務形態における月次集計が未実装だった。
具体的には「月の残業時間」「法定外残業時間」が正しく計算・集計されていなかった。
1-a はその基盤整備フェーズ。

---

## 3層構造で捉える

### 層1: DBスキーマ・設定の新設

**monthly_standard_hours_setting テーブル新設**

これが全体の起点。月ごとの基準時間を「グループ/勤務種別/年/月」単位で管理する新テーブル。

- prescribed_hours: 月規定時間（所定時間）— AUTO(暦日数から算出) / MANUAL(手動指定)
- legal_working_hours: 法定労働時間の総枠 — AUTO(MAP参照) / MANUAL(手動指定)

履歴テーブル (_history) も同時新設。既存の group_over_night_work テーブルも拡張。

---

### 層2: ドメインモデル・ロジックの実装

```
MonthlyStandardHoursSetting_Collection  ← テーブルの月別データ集合
  └ LEGAL_WORKING_HOURS_MAP[暦日数] → 法定労働時間（分）  ← 1-a-13
  └ getLegalWorkingHours($year, $month, $periodDays, $enrolledDays)
  └ getPrescribedHours($year, $month, $periodDays, $enrolledDays)

GroupOverNightWork_Model  ← 所定時間・残業設定のモデル（既存を拡張）
  └ monthlyStandardHoursSettingCollection を内包
  └ getVariableFlexLogicMinutes() → 月規定時間（分）を返す

OvertimeCalculator  ← 月残業時間の計算
  └ variable_flex 判定 → prescribedHours と実績勤務時間の差分

LegalOvertimeCalculator  ← 法定外残業時間の計算
  └ 法定労働時間の総枠と残業時間から法定外/法定内に分類
```

---

### 層3: 集計エントリポイントの整備

```
MonthlyAdditionalSummarizer  ← 新設の月次集計クラス
  └ 既存の Monthly.php の集計結果を受け取り、追加集計を実施
  └ DailySummaries_EmployeeCollection（日次集計）を従業員単位で保持
  └ GroupOverNightWork_ModelFactory でモデル生成

WorkTable/AdditionalMonthlySummarizer  ← 勤務データDL向けの同等処理
  └ 打刻場所単位の集計処理（1-a-11）も含む
```

---

### UI（設定画面）

- 「所定時間・残業・深夜設定」画面に「月別基準時間設定」セクションを追加
- OverWorkController / index.tpl / monthly_standard_hours.tpl / variable_flex.tpl / over-work.js で構成
- CRUD: Command（書込）/ Query（読込）/ Backup（締め時の履歴保存）/ Parser（フォーム→ドメイン変換）

---

## 1-a サブタスクの対応関係

- 1-a-4:  テーブル新設 + 設定UI実装
- 1-a-9:  法定外残業時間の計算クラス統合
- 1-a-10: 名称・定数の不整合修正（prescribed_hours リネーム等）
- 1-a-11: 打刻場所単位の集計処理
- 1-a-13: 法定労働時間の総枠を計算式 → LEGAL_WORKING_HOURS_MAP（テーブル参照）に変更

---

## まとめ

一言で言うと：「変形労働フレックスの月次残業集計を正しく行うための、設定→計算→出力の全レイヤーの基盤整備」。

monthly_standard_hours_setting テーブルに月ごとの基準時間（所定・法定）を持たせ、
それを元に OvertimeCalculator / LegalOvertimeCalculator が残業時間を分類・計算し、
MonthlyAdditionalSummarizer が月次集計に反映する、という流れ。