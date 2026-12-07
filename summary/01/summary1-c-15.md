# 1-c-15: 残業状況一覧（36協定）variable_flexの所定労働時間対応

## ステータス: 実装完了・レビュー対応中（PR #25638・commit/push済み）

管理番号: 1-c-15
ブランチ: `feature/#23964_add_monthly_legal_summary-1c_15_variable_flex_status`
PR: https://github.com/d-o-n-u-t-s/Jobcan/pull/25638

過去の検討経緯（Option1〜3の比較・MTG決定までの記録）は `summary1-c-15.draft.md` を参照。本ドキュメントは決定後の実装内容のみを記載する。

## 対応範囲

「残業状況一覧」の「所定労働時間」列が、variable_flex（月別基準時間設定）クライアントで `00:00` 固定表示になっている不具合を修正する。

- 対象: 「残業状況一覧」のみ
- 対応レベル: 月計算（`month`/`day_or_week_or_month`）を踏襲する形とし、月のみ集計・日単位の集計は空欄のままとする。所定過不足累計の表示は対象外
- 「法定外労働状況一覧」は対応不要（ヘルプページに元々「フレックス制・変形労働時間制は非対応」と明記されており、対応外ロジックのままで問題ないため）

QAコメント: https://github.com/d-o-n-u-t-s/Jobcan/pull/24222#issuecomment-5407640035（詳細調査結果は `[[summary1_pr24222_qa]]` 項目13参照）

## 現状のコード構造（調査結果）

「残業状況一覧」は `over_time_display_monthly_summary` テーブルを使う独立したサブシステムで、summary1で1-cとして整備した `daily_summaries`/`monthly_summaries`系（出勤簿・PCマイページ・勤務データDL向け）とは完全に別経路。

- **日次計算の分岐**（`App_OverTimeDisplay_Component_EmployeeOverTimeSetting::createDailyCalculator()`）: `variable_flex`は`default`扱いで`DefaultLogicCalculator`（日次集計を行わない）が使われている。`week`/`month`/`year`/`year_flex`と同じ扱いであり、「日単位は空欄」を既に満たしていたため無改修
- **月次計算の分岐**（同クラス`createMonthlyCalulator()`）: `variable_flex`は`default`扱いで`DefaultLogicCalculator`（週次集計の単純合算のみ、所定労働時間を一切考慮しない）が使われていた
- **所定労働時間の文字列生成**（`App_OverTimeDisplayMonthlySummary_Search::checkWorkTimeOfLogicType()`）: `variable_flex`はswitchの`default`ケースに落ち、`logic_minutes`（`over_time_display_monthly_summary`には未設定のため常に0）を表示 → これが「00:00」固定の直接原因だった
- **月規定労働時間の算出ロジックは1-c-12で整備済み**: `App_Summary_GroupOverNightWork_Model::getVariableFlexLogicMinutes($year, $month, $monthlyWorkDays, $periodDays)`（月別基準時間設定・締め期間の実日数periodDays考慮）。`App_Summary_GroupOverNightWork_ModelFactory::create($logic, $year, $month)`（`$logic`は`group_over_night_work`テーブルの生レコード配列）で構築できる
- 本サブシステムの`$employeeOverTimeSetting`（`App_OverTimeDisplay_Component_OverTimeSetting::getEmployeeOverTimeSetting()`経由）は、実体が`group_over_night_work`/`group_over_night_work_history`由来の行であり、上記`$logic`と同一形式のためそのまま流用できる
- **締め期間の実日数(periodDays)**: `$overTimeMonthlySummary['days']`が、暦日数ではなく「週次集計を積み上げた締め期間の実日数」（`OverTimeDisplayWeeklySummary/Insert.php`の`dayOfWeekCount`由来）であり、1-c-12で導入した`periodDays`と同一の値。追加取得不要でそのまま使える
- **所定労働日数(monthlyWorkDays)**: `App_OverTimeDisplayMonthlySummary_Component_FixedWorkDays::getFixedWorkDays()`で取得可能（既存の`MonthFlexCalculator`が利用中）
- DBスキーマ: `over_time_display_monthly_summary`の`month_flex_logic_minutes`等は名称上`month_flex`専用に見えるが、実際は全logic_type共通で常に保存されるカラム。新規カラム追加は不要で、既存カラムを再利用する
- `MonthCalculator::calcMonthlyOverTimeSummary()`の中身は`logic_type`依存の処理を一切含まない。`getMonthLogicMinutes()`が返す所定労働時間の値だけがロジックタイプごとに異なり、そこから先の残業計算式は全ロジック共通。当初はこの`MonthCalculator`を流用する形で対応したが、レビューを経て`VariableFlexCalculator`という専用クラスに分離した（詳細は「実装内容」および「レビュー対応」参照）

## 実装内容

当初は`MonthCalculator`のコンストラクタと`getMonthLogicMinutes()`のシグネチャを拡張し、`$yearMonth`/`$monthlyWorkDays`を明示的な引数として渡す形（`MonthCalculator`をvariable_flexと共用する設計）で実装した（経緯は下記「設計変更の経緯」参照）。その後hasegawasnjのレビューで「optional変数の有無で動作を変えるなら、別クラスとして実装したほうが見通しが良い」との指摘を受け、**`App_OverTimeDisplayMonthlySummary_Component_Calculator_VariableFlexCalculator`という専用クラスに分離した。`MonthCalculator`は分離前の状態（コンストラクタ1引数のみ）に復元済み**（詳細は「レビュー対応」の該当項目を参照）。

### 1. `App_OverTimeDisplay_Component_EmployeeOverTimeSetting`

- `createMonthlyCalulator()`のtypoを`createMonthlyCalculator()`に修正（本件と無関係な既存の不具合だが、レビュー中に発覚したため合わせて修正。呼び出し元`Insert.php`も追従）
- `createMonthlyCalculator()`の`case 'variable_flex':`を追加。`$this`（employeeId込み）・`$yearMonth`・`$fixedWorkDays`を`VariableFlexCalculator`のコンストラクタに渡す（`month`/`day_or_week_or_month`は引き続き`MonthCalculator`を使う）
- `getMonthLogicMinutes($days)`を`getMonthLogicMinutes($days, $yearMonth = null, $monthlyWorkDays = null)`に変更（デフォルト値によりvariable_flex以外の既存呼び出しは無修正で動作）。`case 'variable_flex':`を追加し、新規private`getVariableFlexMonthLogicMinutes($periodDays, $yearMonth, $monthlyWorkDays)`を実装。`App_Summary_GroupOverNightWork_ModelFactory::create($this->employeeOverTimeSetting, $year, $month)`でModelを構築し、`getVariableFlexLogicMinutes($year, $month, $monthlyWorkDays, $periodDays)`を呼ぶ
  - **設計判断**: `App_GroupOverNightWork::getVariableFlexQuotaMinutes()`への委譲は行わず、`$this->employeeOverTimeSetting`（呼び出し時点でhistory考慮済みの設定行）をそのまま使う実装にした。`getVariableFlexQuotaMinutes()`は内部で常に「現在の」設定を再取得するため、過去月度の集計時に設定変更があった場合の履歴整合性が崩れる恐れがあるため

### 2. `App_OverTimeDisplayMonthlySummary_Component_Calculator_VariableFlexCalculator`（新規）

- `MonthCalculator`から`calcMonthlyOverTimeSummary()`の計算式部分をそのまま移植し、コンストラクタは`($employeeOverTimeSetting, $employeeId, $yearMonth, $fixedWorkDays)`の4引数を必須（variable_flex専用のためoptional化しない）にした
- `calcMonthlyOverTimeSummary()`内で`$monthlyWorkDays = $this->fixedWorkDays->getFixedWorkDays($this->employeeId, $this->yearMonth);`を無条件に算出し、`getMonthLogicMinutes($days, $this->yearMonth, $monthlyWorkDays)`に明示的に渡す
- `MonthCalculator`は元の1引数コンストラクタ・元の`getMonthLogicMinutes($days)`呼び出しに復元し、`month`/`day_or_week_or_month`/`day_or_week`専用のクラスに戻した（development branchと差分なし）

### 3. `App_OverTimeDisplayMonthlySummary_Component_Calculator_MonthlyOverTimeCalculator`（抽象親クラス）・`MonthFlexCalculator`

- `$fixedWorkDays`プロパティを`MonthFlexCalculator`のローカル`private`宣言から親クラス`MonthlyOverTimeCalculator`の`protected`宣言に引き上げ、`VariableFlexCalculator`と共有する形にした（`$employeeId`/`$yearMonth`等、他の注入依存は元々親クラス側にあったため、それに揃えた形。挙動に変更はない）

### 4. `App_OverTimeDisplay_Component_OverTimeSetting`

- `isMonthFlex()`を`needsFixedWorkDays()`にリネームし、`month_flex`に加えて`variable_flex`も対象に含めるよう変更（これをしないと`FixedWorkDays`コンポーネントがvariable_flex従業員分を事前取得しない）

### 5. `App_OverTimeDisplayMonthlySummary_Search`

- `checkWorkTimeOfLogicType()`に`case 'variable_flex':`を追加。`MonthCalculator`は解決済みの所定労働時間をどのカラムにも保存しないため、表示側で独立して算出する必要がある
  - こちらは表示専用処理であり、`over_time_display_monthly_summary`に対応する保存カラム（`month_flex_logic_minutes`のような履歴スナップショット）が存在しないため、`App_GroupOverNightWork::getVariableFlexQuotaMinutes()`（現在設定ベースで再計算するヘルパー）にそのまま委譲した

### 設計変更の経緯（stash方式 → 明示的引数渡し）

当初案は「`createMonthlyCalculator()`が`$yearMonth`/`$fixedWorkDays->getFixedWorkDays(...)`の結果を`EmployeeOverTimeSetting`自身のプロパティにstashしておき、後で`getMonthLogicMinutes()`がそれを読む」という設計だった。実装後のコードレビューで「関数呼び出し順序に依存した隠れた副作用であり、単体テストもしにくい」という指摘を受け、`MonthCalculator`が`$yearMonth`/`$fixedWorkDays`を（`MonthFlexCalculator`同様に）自身のプロパティとして保持し、`getMonthLogicMinutes()`に明示的な引数として渡す方式に変更した。これにより`EmployeeOverTimeSetting`自身の状態を書き換える副作用がなくなり、`getMonthLogicMinutes()`を`createMonthlyCalculator()`の事前呼び出しなしに単体テストできるようになった（後述のテスト参照）。

### 影響ファイル（クラス分離後・最終形）

- `application/kintai/App/OverTimeDisplay/Component/EmployeeOverTimeSetting.php`
- `application/kintai/App/OverTimeDisplay/Component/OverTimeSetting.php`
- `application/kintai/App/OverTimeDisplayMonthlySummary/Component/Calculator/VariableFlexCalculator.php`（新規）
- `application/kintai/App/OverTimeDisplayMonthlySummary/Component/Calculator/MonthCalculator.php`（分離前の状態に復元。developと差分なし）
- `application/kintai/App/OverTimeDisplayMonthlySummary/Component/Calculator/MonthFlexCalculator.php`（プロパティ宣言の移動のみ、ロジック変更なし）
- `application/kintai/App/OverTimeDisplayMonthlySummary/Component/Calculator/MonthlyOverTimeCalculator.php`（プロパティ追加のみ）
- `application/kintai/App/OverTimeDisplayMonthlySummary/Insert.php`（typo修正の呼び出し元追従のみ）
- `application/kintai/App/OverTimeDisplayMonthlySummary/Search.php`

## レビュー対応（PR #25638、初期実装コミット後）

### Copilotレビュー：N+1懸念（`ModelFactory`のキャッシュがインスタンス単位で効いていない）

`Search.php`（`getVariableFlexQuotaMinutes()`経由）・`EmployeeOverTimeSetting.php`（`getVariableFlexMonthLogicMinutes()`経由）のどちらも、呼び出しのたびに`new App_Summary_GroupOverNightWork_ModelFactory(...)`していたため、同クラスが本来持つ`(clientId, groupId, workKind, year, month)`キーのキャッシュが**インスタンスが使い捨てられる度にリセットされ、実質機能していなかった**（一覧画面で同一グループの複数従業員が並ぶ場合や、バッチ処理で複数従業員を処理する場合に`monthly_standard_hours_setting`へのSELECTが行数分発生）。

**対応**: `App_Summary_GroupOverNightWork_ModelFactory`の`private $cache` / `private $cacheByHistory`を`private static`に変更（`getCache()`/`setCache()`等の参照も`self::`に修正）。呼び出し元（`Search.php`・`EmployeeOverTimeSetting.php`）は無改修。

**「インスタンスをキャッシュする」方式を採らなかった理由**: `ModelFactory`のコンストラクタは意味のある依存（`Models_App_Summary_MonthlyStandardHoursSetting`等）を取るため、インスタンス自体をキャッシュする設計だと「2回目以降の呼び出しで渡した依存が黙って無視される」というSingleton+コンストラクタ引数のアンチパターンに陥る。実際、既存の`ModelFactoryTest.php`は`create()`/`createByHistory()`それぞれに別々のMockeryモックを渡しており、インスタンスキャッシュ方式だと一方のテストの古いモックが他方に漏れて失敗していたはず（データだけをstatic化する方式ではこの問題が起きないことをテスト実行で確認済み）。

- 影響ファイル: `application/kintai/App/Summary/GroupOverNightWork/ModelFactory.php`

### Copilotレビュー：`getMonthLogicMinutes()`のデフォルトnull引数が`variable_flex`で未検証のまま使われる懸念

`getMonthLogicMinutes($days, $yearMonth = null, $monthlyWorkDays = null)`は`public`かつ`variable_flex`用の2引数がデフォルト`null`のため、将来`variable_flex`設定の従業員に対し1引数で呼ばれると`$yearMonth`が`null`のまま`(int)(null/100)`等となり、`year=0, month=0`で`ModelFactory::create()`が呼ばれてしまう（誤ったモデル生成・上記static化したキャッシュへの汚染）懸念。現状の唯一の呼び出し元（`MonthCalculator::calcMonthlyOverTimeSummary()`）は必ず`$yearMonth`を渡しているため実害はないが、構造的な脆弱性として指摘を受けた。

**対応**: `EmployeeOverTimeSetting::getVariableFlexMonthLogicMinutes()`の冒頭に`$yearMonth === null`のガード節を追加（`\Kintai\Log::getLogger()->error()`でログ記録後`0`を返す）。`ModelFactory::create()`を呼ぶ前でreturnするため、上記static化したキャッシュに`[0][0]`のような汚染キーが書き込まれる経路自体が発生しない。同様に`logic_minutes_type=day`のとき`$monthlyWorkDays === null`のガードも追加（`isLogicMinutesTypeDay()`でこのタイプのときだけ判定、ログ記録後`0`を返す）。

- 影響ファイル: `application/kintai/App/OverTimeDisplay/Component/EmployeeOverTimeSetting.php`

### self-review：`needsFixedWorkDays()`が`variable_flex`を粗く判定していた点の精緻化

`OverTimeSetting::needsFixedWorkDays()`（旧`isMonthFlex()`）は`logic_type == 'month_flex' || logic_type == 'variable_flex'`という判定で、`variable_flex`のうち実際に所定労働日数を使う`logic_minutes_type=day`以外（`monthly`/`calendar`）の従業員も`FixedWorkDays`の事前取得対象に含めていた。

検討の結果、`logic_minutes_type`は`SELECT *`で既に取得済み（追加クエリ不要）かつ「必要条件であって十分条件ではない」（`day`型以外は所定労働日数を絶対に使わない）ため絞り込みは安全、と判断し対応した。

```php
private static function needsFixedWorkDays($overTimeSetting)
{
    if ($overTimeSetting['logic_type'] == 'month_flex') {
        return true;
    }
    return $overTimeSetting['logic_type'] == 'variable_flex'
        && $overTimeSetting['logic_minutes_type'] == App_Summary_GroupOverNightWork_Model::VALUE_LOGIC_MINUTES_TYPE_DAY;
}
```

（検討過程で「`Model`を組み立てて`isLogicMinutesTypeDay()`に委譲する」案も出たが、`Model`のコンストラクタが`monthly_standard_hours_setting`への追加クエリを要求するため不採用。配列の生キーを直接見る現在の形が正しい）

- 影響ファイル: `application/kintai/App/OverTimeDisplay/Component/OverTimeSetting.php`（ロジック変更）、`tests/application/kintai/App/OverTimeDisplay/Component/OverTimeSettingTest.php`・`OverTimeSettingTest/Fixture.php`（`logic_minutes_type`による否定ケース追加。フィクスチャ側は既存レコードにも`logic_minutes_type`キーを追加する必要があった＝DBUnitの`ArrayDataSet`が「テーブル配列の最初の行のキー」でカラムを決定し、後続行だけにキーを足しても無視される仕様のため）

### 人的レビュー（hasegawasnj、must）：週次集計から`variable_flex`が抜けていた不具合

残業状況一覧の集計は日計算→週計算→月計算の順に結果を受け渡すが、`App_OverTimeDisplayWeeklySummary_Insert::calcWeekOverTime()`のswitch文（`$overTimeSummaries[] = $overTimeSummary; return $overTimeSummaries;`する分岐）に`case 'variable_flex':`が無く、該当switchのどのcaseにもマッチしないため**`$overTimeSummary`が一度も配列に追加されないまま関数を抜け、月次計算に渡る週次集計値が空になる**という実質的なバグだった（`month`/`month_flex`等は元々この分岐に含まれていたが`variable_flex`だけ漏れていた）。

**対応**: 該当switchの`case 'month_flex': case 'month': case 'year': case 'year_flex':`の並びに`case 'variable_flex':`を追加。RED（修正前コードで新規テストが失敗すること）→GREEN（修正後に成功すること）を確認済み。

同レビューでは`EmployeeOverTimeSetting.php`内の日次Calculator分岐コメント（「week, month, year, year_flexは日計算は計算しないので、DefaultLogicを利用する」）に`variable_flex`が記載されていない点も指摘され、コメントに追記した（ロジック自体は元々`default`扱いで正しく動作済み）。

**調査の副産物**: 同じ`calcOverTimes()`内に、週次サマリーをDB保存するかどうかの別のswitch文があり、そちらにも`variable_flex`が無いことに気づいたが、こちらは`month`/`year`/`year_flex`も同様に除外されている**意図的な設計**（`over_time_display_weekly_summary`テーブルは一覧画面の「今週残業時間順」ソート専用で、週の概念を持たないロジックタイプは元々対象外）と確認し、修正不要と判断した。

- 影響ファイル: `application/kintai/App/OverTimeDisplayWeeklySummary/Insert.php`、`application/kintai/App/OverTimeDisplay/Component/EmployeeOverTimeSetting.php`（コメントのみ）、`tests/application/kintai/App/OverTimeDisplayWeeklySummary/InsertTest.php`（`normal_variable_flex`テストケース追加）

### 人的レビュー（hasegawasnj、nits）：`MonthCalculator`をvariable_flexと共用する設計をやめ、専用クラスに分離

`MonthCalculator`のコンストラクタに`$employeeId`/`$yearMonth`/`$fixedWorkDays`をoptional引数として追加し、`variable_flex`と`month`/`day_or_week_or_month`で挙動を切り替える設計にしていた点について、「optional変数の有無で動作を変えるなら、別クラスとして実装したほうが見通しが良さそうです」との指摘を受けた。

**対応**: `App_OverTimeDisplayMonthlySummary_Component_Calculator_VariableFlexCalculator`を新設し、`calcMonthlyOverTimeSummary()`の計算式本体（`MonthCalculator`と同一）をそのまま移植。コンストラクタの4引数は必須化（optional化しない）。`MonthCalculator`自体はコンストラクタ1引数のみの元の状態（developと同一）に復元し、`EmployeeOverTimeSetting::createMonthlyCalculator()`の`case 'variable_flex':`が`VariableFlexCalculator`を返すよう変更した。

- 影響ファイル: `application/kintai/App/OverTimeDisplayMonthlySummary/Component/Calculator/VariableFlexCalculator.php`（新規）、`MonthCalculator.php`（復元）、`application/kintai/App/OverTimeDisplay/Component/EmployeeOverTimeSetting.php`（`case 'variable_flex':`の参照先変更のみ）、`tests/.../Calculator/VariableFlexCalculatorTest.php`（新規、`MonthCalculatorTest.php`から該当テストを移設）、`tests/.../Calculator/MonthCalculatorTest.php`（該当テスト削除、復元）

## テスト

DBフィクスチャを避けテストダブルで分離する方針（既存`EmployeeOverTimeSettingTest`の方針を踏襲）と、`create()`がDB必須で避けられない箇所はフィクスチャを使う方針を使い分けた。

- `EmployeeOverTimeSettingTest.php`: `test_getMonthLogicMinutesForVariableFlex`（calendar/monthly/dayの3パターン）。`getMonthLogicMinutes($days, $yearMonth, $monthlyWorkDays)`を直接呼ぶだけで完結し、`createMonthlyCalculator()`の事前呼び出しも`FixedWorkDays`のモックも不要（明示的引数渡しに変更したことによる副次効果）。`Mockery::mock('overload:Models_App_Summary_MonthlyStandardHoursSetting')`でDB層を分離
- `OverTimeSettingTest.php` + `OverTimeSettingTest/Fixture.php`: `test_getNeedFixedWorkDaysEmployees`（month_flex/variable_flex(day型)/day/variable_flex(calendar型)の4従業員で判定を確認。calendar型は`logic_minutes_type`による絞り込みの否定ケース）。`OverTimeSetting::create()`がDB必須のためFixtureベース
- `VariableFlexCalculatorTest.php`（新規）: `test_calcMonthlyOverTimeSummary`。`VariableFlexCalculator`が`$fixedWorkDays`から所定労働日数を算出し`getMonthLogicMinutes()`に渡す経路そのものを検証（`createMonthlyCalculator()`経由でEnd-to-Endに確認。`createMonthlyCalculator()`の戻り値が`VariableFlexCalculator`のインスタンスであることも合わせて確認）。クラス分離前は`MonthCalculatorTest.php`にあったが移設した
- `SearchTest.php` + `SearchTest/Fixture.php`: `test_getMonthlyDisplayDataForVariableFlex`。`GroupOverNightWorkTest::test_getVariableFlexQuotaMinutes`と同一の20日締め・calendar型フィクスチャを流用し、`getVariableFlexQuotaMinutes()`を実際に実行して検証（`App_GroupOverNightWork`全体を`alias:`モックで差し替えると、同クラスの別箇所のクラス定数参照が壊れることが判明したため、この方式にした）
- `InsertTest.php`（`OverTimeDisplayWeeklySummary`）: `normal_variable_flex`を追加。`calcWeekOverTime()`が`variable_flex`のとき`$overTimeSummary`をそのまま（加工せず）返すことを検証。修正前コードに当てて空配列が返る（RED）ことを確認済み

関連6ファイル・計144件を実行、全GREEN。phpcs/phpmdも自分が追加・変更した行には新規指摘なし（既存の`createDailyCalculator()`複雑度警告のみ、対象外・変更前から存在）。

## クラス分離後の再検証（2026-09-01）

hasegawasnjの指摘を受けたクラス分離（`VariableFlexCalculator`新設・`MonthCalculator`復元）後、関連ファイルを再検証:

- `EmployeeOverTimeSettingTest.php`: 72件GREEN
- `OverTimeSettingTest.php`: 41件GREEN
- `MonthCalculatorTest.php`: 5件GREEN（該当テスト移設後、developと同一内容に復元）
- `VariableFlexCalculatorTest.php`（新規）: 1件GREEN
- `SearchTest.php`: 10件GREEN
- `InsertTest.php`（OverTimeDisplayWeeklySummary）: 15件GREEN

計144件、全GREEN。`make phpcs`/`make phpmd`ともに新規追加・変更ファイル（`VariableFlexCalculator.php`・`VariableFlexCalculatorTest.php`・`EmployeeOverTimeSetting.php`の変更行）に指摘なし。`MonthCalculator.php`はdevelopとの差分がゼロになったため、`make phpcs`の対象（コミット履歴上の差分ファイル）には残るが実質的な指摘事項は元々あった2件のみで対応不要。
