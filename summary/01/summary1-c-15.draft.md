# 1-c-15: 残業状況一覧（36協定）variable_flexの所定労働時間対応

## ステータス: 決定済み（2026-08-27 MTG）。**Option2で実装する**。未着手

管理番号: 1-c-15
ブランチ: `feature/#23964_add_monthly_legal_summary-1c_15_variable_flex_status`（未作成）

## MTG決定事項（2026-08-27）

- MTGでは、本ドキュメント作成時点でスコープ外だった類似画面「法定外労働状況一覧」も検討テーブルに追加された
  - 「残業状況一覧」（本ドキュメントの対象） → 対応する
  - 「法定外労働状況一覧」 → **調査・議論の結果、対応不要**（本ドキュメントの調査結果セクションに記載の通り、ヘルプページに元々「フレックス制・変形労働時間制は非対応」と明記されているため。追加調査でもこの結論が覆らず確定）
- 「残業状況一覧」の対応レベルは **Option2（月計算を踏襲。月のみ集計、日単位の集計は空欄）に決定**
  - Option3（所定過不足累計の表示）は**対応不要**（見送り）

## 経緯

QAコメント: https://github.com/d-o-n-u-t-s/Jobcan/pull/24222#issuecomment-5407640035

「残業状況一覧」の「所定労働時間」列が `変形労働（フレックス）` 設定時に `00:00` 固定になっている件（詳細調査結果は `[[summary1_pr24222_qa]]` 項目13参照）。

社内協議の結果、以下の方針が示された。

- 「法定外労働状況一覧」は対応不要（ヘルプページに元々「フレックス制・変形労働時間制は非対応」と明記されており、対応外ロジックは日計算相当の集計のまま特に問題ないため）
- 「残業状況一覧」は何らかの対処が必要。対応レベルは以下の3案（下に行くほど工数増）
  1. 「年計算」「年計算（フレックス）」と同じく「-」表示
  2. 「月計算」と同じく月のみ集計、日単位の集計は空欄
  3. 上記に加え所定過不足累計も集計して表示、日単位の過不足集計は空欄

本ドキュメントはOption2・3の実装プランと工数見積を、本日のMTGでの意思決定用にまとめたもの。Option1は「`checkWorkTimeOfLogicType()`のswitchに`variable_flex`を`year`/`year_flex`と同列に追加するだけ」のため、比較対象としては工数0.5日未満・機能後退という前提のみ記載する。

## 現状のコード構造（調査結果）

「残業状況一覧」は `over_time_display_monthly_summary` テーブルを使う独立したサブシステムで、summary1で1-cとして整備した `daily_summaries`/`monthly_summaries`系（出勤簿・PCマイページ・勤務データDL向け）とは完全に別経路。

- **日次計算の分岐**（`App_OverTimeDisplay_Component_EmployeeOverTimeSetting::createDailyCalculator()`）: `variable_flex`は`default`扱いで`DefaultLogicCalculator`（日次集計を行わない）が使われている。`week`/`month`/`year`/`year_flex`と同じ扱いであり、**Option2・3が求める「日単位は空欄」を既に満たしている**（この部分は変更不要）
- **月次計算の分岐**（同クラス`createMonthlyCalulator()`）: `variable_flex`は`default`扱いで`DefaultLogicCalculator`（週次集計の単純合算のみ、所定労働時間を一切考慮しない）が使われている
- **所定労働時間の文字列生成**（`App_OverTimeDisplayMonthlySummary_Search::checkWorkTimeOfLogicType()`）: `variable_flex`はswitchの`default`ケースに落ち、`logic_minutes`（`over_time_display_monthly_summary`には未設定のため常に0）を表示 → これが「00:00」固定の直接原因
- **月規定労働時間の算出ロジックは1-c-12で整備済み**: `App_Summary_GroupOverNightWork_Model::getVariableFlexLogicMinutes($year, $month, $monthlyWorkDays, $periodDays)`（月別基準時間設定・締め期間の実日数periodDays考慮）。`App_Summary_GroupOverNightWork_ModelFactory::create($logic, $year, $month)`（`$logic`は`group_over_night_work`テーブルの生レコード配列）で構築できる（`App_GroupOverNightWork::getVariableFlexQuotaMinutes()`が実例）
- 本サブシステムの`$employeeOverTimeSetting`（`App_OverTimeDisplay_Component_OverTimeSetting::getEmployeeOverTimeSetting()`経由）は、実体が`group_over_night_work`/`group_over_night_work_history`由来の行であり、上記`$logic`と同一形式のためそのまま流用できる見込み
- **締め期間の実日数(periodDays)**: `App_OverTimeDisplay_Component_CalculationTerm::getCalculationTerm($yearMonth)`で当該月度の開始・終了unixtimeが取得できる（既存の`MonthFlexCalculator`が同様の方法で利用中）。`(end - start) / 86400 + 1`で算出
- **所定労働日数(monthlyWorkDays)**: `App_OverTimeDisplayMonthlySummary_Component_FixedWorkDays::getFixedWorkDays()`で取得可能（既存の`MonthFlexCalculator`が利用中）
- DBスキーマ: `over_time_display_monthly_summary`には`month_flex_logic_minutes`・`month_flex_overs_and_unders`・`month_flex_current_overs_and_unders`といった、名称上は`month_flex`専用に見えるが実際は全logic_type共通で常に保存されるカラムが既に存在する（`MonthlyOverTimeCalculator`の`$monthlySummaryDefault`で全ロジック共通のデフォルト値として定義され、`Insert.php::createPoolData()`も無条件で保存）。**Option2・3ともに新規カラム追加は不要**、これらの既存カラムを再利用できる

## Option 2: 月計算を踏襲（月のみ集計、日単位は空欄）

### 実装方針（2026-08-27改訂: 新規Calculatorクラス不要と判明）

`MonthCalculator::calcMonthlyOverTimeSummary()`の中身は`logic_type`依存の処理を一切含まない。
`getMonthLogicMinutes($days)`が返す所定労働時間（`$logicMinutes`）の値だけがロジックタイプごとに異なり、
そこから先の残業計算式（法休を残業計算しない設定の分岐含む）は全ロジック共通。`variable_flex`が
`default`（0）に落ちて「00:00」固定になっているのが直接原因なので、**`MonthCalculator`自体は無改修のまま
流用でき、`EmployeeOverTimeSetting`側の分岐追加だけで対応できる**。

また`$overTimeMonthlySummary['days']`は暦日数ではなく「週次集計を積み上げた締め期間の実日数」
（`OverTimeDisplayWeeklySummary/Insert.php`の`dayOfWeekCount`由来）であり、1-c-12で導入した`periodDays`と
同一の値。追加の引数なしでそのまま`getVariableFlexLogicMinutes()`のperiodDaysとして使える。

1. `EmployeeOverTimeSetting::createMonthlyCalulator()`の`case 'month': case 'day_or_week_or_month':`に
   `case 'variable_flex':`を追加するだけ（同じ`new MonthCalculator($this)`を返す）。このメソッド内で
   `$yearMonth`と`$fixedWorkDays->getFixedWorkDays($this->employeeId, $yearMonth)`を`$this`にstashしておく
   （`createMonthlyCalulator()`は`calcMonthlyOverTimeSummary()`より必ず先に呼ばれるため、コンストラクタ変更は不要）
2. `EmployeeOverTimeSetting::getMonthLogicMinutes($days)`に`case 'variable_flex':`を追加。
   `App_Summary_GroupOverNightWork_ModelFactory::create($this->employeeOverTimeSetting, $year, $month)`で
   Modelを構築し、`getVariableFlexLogicMinutes($year, $month, $monthlyWorkDays, $days)`を呼ぶだけ
   （`$this->employeeOverTimeSetting`は元々`group_over_night_work`由来の行のためそのまま`$logic`として使える）
3. `OverTimeSetting.php::isMonthFlex()`（`needFixedWorkDaysEmployees`の判定、doc上は「残業計算に所定労働日数を
   必要とする従業員かどうか」）が`month_flex`のみを見ているため、`variable_flex`も対象に含める変更が必要
   （これをしないと`FixedWorkDays`コンポーネントがvariable_flex従業員分を事前取得しない）
4. `OverTimeDisplayMonthlySummary/Search.php::checkWorkTimeOfLogicType()`に`case 'variable_flex':`を追加。
   `MonthCalculator`は解決済みの所定労働時間をどのカラムにも保存しないため、表示側は
   `App_GroupOverNightWork::getVariableFlexQuotaMinutes()`と同じ組み立てパターン（Model構築→
   `getVariableFlexLogicMinutes()`呼び出し）を独立して行う
5. 日次側（`createDailyCalculator()`）は変更不要（既に`DefaultLogicCalculator`で日単位空欄）
6. `noDeemedMinuteLogics`（みなし残業「-」判定配列）は現状維持で問題ないか確認する（`variable_flex`の
   `is_deemed`設定は1-a-17で追加済みのため、既存ロジックがそのまま機能する想定。コード変更は不要とみて、
   テストで確認するに留める）

`MonthCalculator.php`・`MonthFlexCalculator.php`・`DefaultLogicCalculator.php`はいずれも無改修。

### 影響ファイル

- `application/kintai/App/OverTimeDisplay/Component/EmployeeOverTimeSetting.php`（分岐追加・stash追加）
- `application/kintai/App/OverTimeDisplay/Component/OverTimeSetting.php`（`isMonthFlex()`判定の対象拡大）
- `application/kintai/App/OverTimeDisplayMonthlySummary/Search.php`（表示分岐追加）
- テスト: `EmployeeOverTimeSettingTest`、`OverTimeSettingTest`、`SearchTest`相当（既存有無を要確認）

### 工数見積

| # | 作業内容 | 工数 |
|---|---|---|
| 1 | `EmployeeOverTimeSetting`分岐追加（`createMonthlyCalulator()`・`getMonthLogicMinutes()`） | 0.5〜1日 |
| 2 | `OverTimeSetting::isMonthFlex()`対象拡大 | 0.25日 |
| 3 | `Search.php::checkWorkTimeOfLogicType()`表示分岐追加 | 0.5日 |
| 4 | ユニットテスト追加（分岐・表示、新規クラスがない分テスト量も削減） | 0.5〜1日 |
| 5 | 動作確認（残業状況一覧画面、複数の月別基準時間設定パターン） | 0.5日 |
| | **合計** | **2〜2.5日** |

（当初案の新規`VariableFlexCalculator`クラス作成は不要と判明したため、3.5〜4日から下方修正）

## Option 3: Option2 + 所定過不足累計

### 追加実装方針

- `MonthFlexCalculator`の過不足計算部分（所定過不足計・所定過不足累計）を`VariableFlexCalculator`にも実装する
- ただし`MonthFlexCalculator`の`agreed_type`分岐ロジック（shift/day/week/month/year）は「月計算フレックス」の所定労働時間概念（1日の所定労働時間 × 所定労働日数）を前提にしており、variable_flexの「月別基準時間設定」（月単位で直接分単位を設定する仕組み）とは所定労働時間の単位系が異なるため、そのまま流用できない。variable_flex向けに「月規定労働時間（prescribedMinutes）を所定労働日数で按分する」等の新たな日割りロジックの設計が必要
- 所定過不足累計（当日までの経過分）の日割り計算は、1-a-13の按分計算ロジック（法定労働時間の総枠の案分、`summary1-a-13`関連実装参照）と同種の考え方を流用できる可能性があるが要精査
- DBスキーマは`month_flex_overs_and_unders`/`month_flex_current_overs_and_unders`列をOption2同様に流用可能（新規カラム不要）
- 画面表示側（残業状況一覧のテンプレート）で「所定過不足累計」列がvariable_flexでも表示されるよう、表示条件分岐の調査・修正が必要（現状`month_flex`限定表示になっている可能性があり未調査）

### 工数見積

| # | 作業内容 | 工数 |
|---|---|---|
| 1 | Option2の全項目 | 2〜2.5日 |
| 2 | 所定労働時間の日割りロジック設計・実装（按分方式の検討含む） | 1.5〜2日 |
| 3 | 所定過不足計・所定過不足累計の計算実装 | 1日 |
| 4 | 画面表示条件の調査・修正（テンプレート） | 0.5〜1日 |
| 5 | ユニットテスト追加（過不足計算・境界値） | 1〜1.5日 |
| 6 | 動作確認（月途中経過での累計確認等） | 0.5日 |
| | **合計** | **6.5〜8.5日** |

## 比較まとめ

| | Option1（「-」表示） | Option2（月計算踏襲） | Option3（Option2+過不足累計） |
|---|---|---|---|
| 工数目安 | 0.5日未満 | 2〜2.5日 | 6.5〜8.5日 |
| 得られる価値 | 「00:00」固定表示の解消のみ | 所定労働時間・月残業時間が正しく参照可能になる | Option2に加え月途中の所定過不足状況も可視化できる |
| リスク・懸念 | variable_flexクライアントは本画面で残業状況を追えなくなる（機能後退） | 所定労働時間の計算式が`MonthCalculator`と単位系がやや異なるため実装時に要精査 | 所定労働時間の単位系の違いにより日割りロジックの仕様検討が本体実装より重くなる可能性がある |

## 参考所感

工数対効果の観点ではOption2が妥当と考える。Option3は「所定過不足累計」の日割りロジックの仕様自体をあらためて詰める必要があり、実装着手前に追加の仕様検討フェーズが必要になる見込み。

最終決定は本日14:30のMTG後にこのドキュメントへ反映する。
