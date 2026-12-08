<a id="top"></a>

# 残業設定として変形労働（1か月変形）を追加する 実装仕様

管理No.10。ブランチ命名は `summary3-10`。

---

## 元資料

- `.memo/summary/10/design_notes.md`（このファイルと同ディレクトリ。制度理解・確認事項の整理・計算式・意思決定の経緯はすべてこちら）
- `.memo/summary/10/002482234.pdf`（厚生労働省リーフレット）
- `.memo/summary/10/summary3010_draft.pdf`（チーム調査資料）

**本ドキュメントの位置づけ:** `design_notes.md`は検討過程（なぜその結論に至ったか、却下案、実装コストの比較等）を残す作業ログ。本ドキュメントは**決定事項のみ**を整理した実装仕様書で、`summary4`/`summary5`の`implementation.md`に倣う。長谷川さん・鈴木さんとの具体的な仕様すり合わせのための**たたき台**であり、すり合わせの結果変更が入る可能性がある。

---

## 目次

0. [用語](#0-terms)
1. [凡例（変数一覧）](#1-glossary)
2. [DBスキーマ](#2-db)
3. [UI](#3-ui)
4. [集計処理フロー](#4-logic)
5. [勤務データDL・出勤簿等への出力](#5-output)

---

<a id="0-terms"></a>

## [0. 用語](#top)

「実労働時間」という語は、画面上の出力項目では休暇みなし労働時間を含む値を指す一方、管理No.02（休暇みなし労働時間）の仕様検討では実際に働いた時間を指して使われることがあり、意味が一定しない。また「実」の字から、休暇みなし労働時間を含む値を指すのは不自然でもある。

紛れを避けるため、本仕様では以下の用語を用い、本文で「実労働時間」「実際に働いた時間」等の語は使わない。

| 用語 | 意味 | 保存先 |
|---|---|---|
| `REAL_WORK` | 実際に働いた時間 | `daily_summaries.real_work` |
| `WORK` | 休暇みなし労働時間を含む労働時間 | `daily_summaries.work` |

- 出勤簿・勤務データDL などの出力項目「実労働時間」に出る値は `WORK` である。
- `real_work` が NULL の旧データの `REAL_WORK` は、`App_RealWorkFallback` で補う。
- `real_work` が NULL の旧データの休暇みなし時間は、`App_Summary_LegacyVacWorkCalculator` で補う（「[休暇]を残業時間に考慮」の休暇時間。旧システムに法定外残業時間計算用の設定がないため、法定外残業時間計算用にも同じ値を使う）。

---

<a id="1-glossary"></a>

## [1. 凡例（変数一覧）](#top)

- 期間接頭辞（`D`/`W`/`M`）をもつ記号は、それぞれ日次・週次・月次に属する変数であることを示す。
- 後続する種別記号にて種別を示す。
- 種別は修飾子により、法定内・法定外・シフト内の区分をうける場合がある。

**種別記号**

| 記号 | 意味 | 由来 |
|---|---|---|
| `S` | シフト時間 | Shift |
| `R` | `REAL_WORK` | REAL_WORK |
| `O` | 残業時間 | Overtime |
| `W` | 労働時間 | Working |
| `C` | 累計 | |
| `X` | 基準超過時間 | |
| `B` | 基準時間 | Border |
| `Q` | 総枠 | Quota |
| `V` | 休暇みなし時間 | Vacation |

**修飾子**（種別を修飾する区分）

| 記号 | 意味 | 由来 |
|---|---|---|
| `Le` | 法定外 | Legal + excess |
| `Lw` | 法定内 | Legal + within |
| `Sw` | シフト内 | Shift + within |


### 暦・設定・シフトのみから取得する固定値

| 記号 | 意味 | 解説 |
|---|---|---|
| `DS` | シフト時間（分） |  対象日に設定されたシフト時間計。<br>`App_AditLog_Summarizer::getShiftWorkTime()`（`AditLog/SummarizerTrait/TransactionQuery.php`）にて取得 |
| `T` | 日の残業基準時間（分） | グループ×スタッフ種別毎にUIにて指定。<br>`group_over_night_work.variable_month_over_threshold_minutes` |
| `WS` | 週の所定労働時間（分） | 対象週内の`DS`の計。月をまたぐ週で対象とする日の範囲は、[月をまたぐ週の扱い](#4-2-crossing-week)による。<br>`shift_daily_summaries`（`App_ShiftSchedule_Summarizer::refreshShiftSummaries()`で最新化）を集計して取得 |
| `WQ` | 週の法定労働時間の総枠（分） | 対象週の日数（1-7）により<a href="https://github.com/d-o-n-u-t-s/Jobcan/blob/develop/application/kintai/App/Summary/MonthlyStandardHoursSetting/Collection.php#L25-L63">マップ</a>から取得 |
| `MQ` | 月の法定労働時間の総枠（分） | 対象月の暦日数（28-31）により<a href="https://github.com/d-o-n-u-t-s/Jobcan/blob/develop/application/kintai/App/Summary/MonthlyStandardHoursSetting/Collection.php#L25-L63">マップ</a>から取得 |
| `WB` | 週基準時間（分） | ` max(WS, WQ)` |


### 勤怠実績から得られる値

| 記号 | 意味 | 由来・出力先 |
|---|---|---|
| `DR` | `REAL_WORK`（分） | `daily_summaries.real_work` |
| `DVO` | 残業時間計算用の休暇みなし時間（分） | `daily_summaries.deemed_leave_for_over` |
| `DVLeO` | 法定外残業時間計算用の休暇みなし時間（分） | `daily_summaries.deemed_leave_for_legal_over` |
| `DO` | 残業時間（分） | `daily_summaries.over` |
| `DLeW` | 日単位に算出した法定外労働時間（分） | `daily_extension_summaries.value`（`summary_type = DAILY_EXCESS_STAT_WORK_TIME`） |
| `WC` | 週累計（分。日々の`DR`+`DVLeO`−`DLeW`を積算したもの） | |
| `WX` | 週基準超過時間（分） | |
| `WLeW` | 週単位に算出した法定外労働時間（分） | |
| `MC` | 月累計（分。日々の`DR`+`DVLeO`−`DLeW`−`WLeW`を積算したもの） | |
| `MX` | 総枠超過時間（分） | |
| `MLeW` | 月単位に算出した法定外労働時間（分） | |
| `LeW` | 法定外労働時間計（分。`DLeW`+`WLeW`+`MLeW` = `DLeO`+`SwLeW`） | |
| `DLeO` | 法定外残業（分） | `daily_summaries.stat_over` |
| `DLwO` | 法定内残業（分） | `daily_summaries.non_stat_over` |
| `SwLeW` | 法定外労働時間（法定外残業時間を除く）（分） | `daily_extension_summaries.value`（`summary_type = WITHIN_SHIFT_EXCESS_STAT_WORK_TIME`） |

> `SwLeW`は、法定外労働時間のうち残業時間（`DO`）に含まれない部分（シフト時間内に生じた法定外労働時間）を指す。名称は「法定外労働時間（法定外残業時間を除く）」とする（旧仮称「シフト内法定外労働時間」）。記号`SwLeW`と定数名`WITHIN_SHIFT_EXCESS_STAT_WORK_TIME`は変更しない。

各記号の算出タイミング・処理内容は「[4. 集計処理フロー](#4-logic)」のフロー図を参照。

---

<a id="2-db"></a>

## [2. DBスキーマ](#top)

### 2-1. `logic_type`カラム (ENUM) への値追加

- 当該カラムのENUM値に  **`variable_month`**（変形労働（1か月単位）） を追加する。
- 対象は以下3テーブル
    | テーブル | 備考 |
    |---|---|
    | `group_over_night_work` | 残業設定本体 |
    | `group_over_night_work_history` | 残業設定の履歴 |
    | `over_time_display_monthly_summary` | 残業状況一覧の月次サマリー |

### 2-2. 新規カラムの追加

- 新規に以下のカラムを追加する
    | カラム名 | 型 | デフォルト | コメント |
    |---|---|---|---|
    | `variable_month_over_threshold_minutes` | int | 0 | 日の残業基準時間（分）<br>シフト時間と当該分数の大きい方を超える労働時間を残業時間とする |
    | `variable_month_week_start_by_closing` | boolean | false | 週の起算日の決定方法（true: 締日基準、false: 起算曜日） |
    | `variable_month_crossing_week_type` | enum('none', 'include_previous_month', 'prorate') | 'none' | 月をまたぐ週の扱い（none: 指定なし、include_previous_month: 前月を含める、prorate: 日割り計算） |
- 対象は以下2テーブル
    | テーブル | 備考 |
    |---|---|
    | `group_over_night_work` | 残業設定本体 |
    | `group_over_night_work_history` | 残業設定の履歴 |


### 2-3. EAV型テーブルの属性列に定数追加

- EAV型テーブルの属性管理モデル(`Kintai\Models\App\DailyExtensionSummary`)に次の属性定数を追加する
    | 定数名 | 値 | 意味 | 分類 |
    |---|---|---|---|
    | `WITHIN_SHIFT_EXCESS_STAT_WORK_TIME` | 19 | 法定外労働時間（法定外残業時間を除く）（`SwLeW`）。25%割増対象 | `DAILY_TYPES` |
    | `DAILY_EXCESS_STAT_WORK_TIME` | 20 | 日単位に算出した法定外労働時間（`DLeW`） | `DAILY_TYPES` |

- 対象テーブルとカラムは以下
    | テーブル | カラム |
    |---|---|
    | `daily_extension_summaries` | `summary_type` |

### 2-4. 既存カラム・定数の流用（新規追加不要）

**既存カラムへの書き込み**（他のlogic_typeと共用）:
- 残業時間（`DO`）→ `daily_summaries.over`
- 法定外残業（`DLeO`）→ `daily_summaries.stat_over`
- 法定内残業（`DLwO`）→ `daily_summaries.non_stat_over`

**既存定数の流用:**
- 分割残業時間（勤務データDL用）: 既存の分割残業時間定数（以下）をそのまま流用する。
    - `MONTH_OVER_UNDER_42`
    - `MONTH_OVER_BETWEEN_42_60`
    - `MONTH_OVER_UNDER_45`
    - `MONTH_OVER_BETWEEN_45_60`
    - `MONTH_OVER_OVER_60`

    ※ `variable_month`については、全て法定外残業ベースとなる（`use_divided_stat_over`によるトグルは用いない）

**永続化しない値:**
- 週/月単位に算出した法定外労働時間の内訳（`WLeW`・`MLeW`）: 出勤簿・マイページに内訳表示の必要がないことに加え、週次・月次の集計は同一の処理系（カリキュレーター）内で連続して行われるため、`DLeW`のように処理系をまたいで受け渡す必要がなく、永続化しなくても実装は複雑化しない
- 法定外労働時間（`LeW`。`= daily_summaries.stat_over + daily_extension_summaries.value`(`summary_type = WITHIN_SHIFT_EXCESS_STAT_WORK_TIME`)）: 既に保存済みの2値の単純合算であり独立した意味を持たないため、専用の`summary_type`は持たない。呼び出し側でヘルパーメソッド（`daily_summaries.stat_over + daily_extension_summaries.value`(`summary_type = WITHIN_SHIFT_EXCESS_STAT_WORK_TIME`)）により導出する。

---

<a id="3-ui"></a>

## [3. UI](#top)

### 3-1. 所定時間・残業・深夜設定画面(`client/over-work`)

![variable_month選択時の設定UI](screenshots/variable_month-ui.png)

|番号| 対象 | column |
|---|---|---|
| ① | 変形労働（1か月単位） |logic_type|
| ② | 日の残業基準時間設定 |variable_month_over_threshold_minutes|
| ③ | 週の起算日設定 |variable_month_week_start_by_closing|
| ④ | 月をまたぐ週の扱い |variable_month_crossing_week_type|

- ① ② ③ ④ ともtableは共通(group_over_night_work/group_over_night_work_history)
- ② の値は分単位で保存する（デフォルト0分）
- ③ がoffの場合は起算曜日を週の起算日とする（デフォルトoff）
- ④ はチェックボックスとする（ラベルは「月をまたぐ週は日割りで計算する」（仮）、デフォルトは未チェック）。計算方法は「[月をまたぐ週の扱い](#4-2-crossing-week)」を参照
    - 未チェック: 前月を含める（値: `include_previous_month`）。ツールチップで、未チェックの場合は「前月を含める」扱いになる旨を示す（文言は未決定）
    - チェック: 日割り計算（値: `prorate`）
- ③ により週の起算日を締日基準にした場合、月をまたぐ週の扱いは日割り計算一択になるため、④ には以下の制約を与える
    - ③ がonである場合は④ もonであること（offに変更させないためdisableする）
    - ③ がoffである場合には④ は自由に選択できること（enableする）
- ④ の値の送信
    - 値は、全logic_type共通の位置に置くhidden要素（初期値 `none`）で必ず送信する。④ のチェックボックス自体は送信しない（nameを持たない）
    - logic_typeがvariable_monthの場合は、submit時に④ のチェックボックスの状態（disableされている場合を含む）に応じて、hidden要素の値を`prorate`または`include_previous_month`にする
    - 保存処理は、送信値が`include_previous_month`・`prorate`の場合はその値を、それ以外（未送信・想定外の値）は`none`を保存する
- ④ の追加はスクリーンショットに未反映

### 3-2. スタッフ詳細画面::設定情報タブ(`client/edit-employee?employee_id=N`)

![variable_month選択時のスタッフ詳細UI](screenshots/edit-employee.png)

- `EditEmployeeController.php`の`switch ($overNightWork['logic_type'])`に`case 'variable_month':`を追加する
- `variable_flex`のケースを参考に、以下を`$logicMsg`として組み立てる
    - 日の残業基準時間（`variable_month_over_threshold_minutes`が0か否かで文言を出し分け）
    - 週の起算日（`variable_month_week_start_by_closing`がtrueの場合は「締日基準」、それ以外は「起算曜日」と表示）
    - 月をまたぐ週の扱い（`variable_month_crossing_week_type`が`prorate`の場合は「日割り計算」、それ以外は「前月を含める」と表示）
    - みなし残業（`is_deemed`がyesの場合のみ表示。既存パターン踏襲）
    - 法定休日は残業計算しない（`without_legalholiday_work`がyesの場合のみ表示。既存パターン踏襲）

---

<a id="4-logic"></a>

## [4. 集計処理フロー](#top)

### 4-1. 日次算出と永続化

| 記号 | 式 | 格納先 |
|---|---|---|
| `DO` | `= max(DR + DVO − max(DS, T), 0)` | `daily_summaries.over` |
| `DLeW` | `= max(DR + DVLeO − max(DS, 8), 0)` | `daily_extension_summaries.value`（`summary_type = DAILY_EXCESS_STAT_WORK_TIME`） |

### 4-2. 週次・月次累計と残業時間算出

<a id="4-2-crossing-week"></a>

#### 月をまたぐ週の扱い

月次の累計は、締め月度の日を対象に行う。週の区切り方と、月をまたぐ週の週次累計の扱いは、週の起算日設定と月をまたぐ週の扱いの設定で決まる。

- **締め日基準モード**（`variable_month_week_start_by_closing = yes`）: 週は常に締め月度の開始日から開始するため、月初の不完全週は発生しない。月末の端数週は締め月度の終了日で打ち切り、当月に属する日だけで1週とする。`variable_month_crossing_week_type`の設定によらず日割り計算となる。
- **起算曜日モード**（`variable_month_week_start_by_closing = no`）: 週は実際の起算曜日（ジョブカン基本設定）を基準に固定されるため、締め日が起算曜日に一致しない限り、月の最初と最後の週が月境界をまたぐ。この週は、`variable_month_crossing_week_type`に応じて次のように扱う。

| 項目 | 前月を含める（`include_previous_month`） | 日割り計算（`prorate`） |
|---|---|---|
| 月をまたぐ週 | 前後の締め月度にまたがる7日間を、そのまま1週とする（固定労働時間制と同じ扱い） | 前後の締め月度に分割し、それぞれの締め月度に属する日だけで1週とする |
| 月初の不完全週 | 前月側の日を含む7日間で1週とする。前月側の日は`WC`の積算にだけ使う | 当月に属する日だけで1週とする |
| 月末の不完全週 | 翌月側の日を含む7日間で1週とする。当月に属する日について、通常の週と同じく累計する | 当月に属する日だけで1週とする |
| `WQ`の算出に使う日数 | 7 | 1-7 |
| `WS` | 7日間の`DS`の計（前月側・翌月側の日を含む） | 1週として扱う日の`DS`の計 |
| 月次累計（`MC`） | 締め月度の日だけを累計する。`MQ`は締め月度の暦日数（28-31）で算出する | 同左 |

**前月を含める（`include_previous_month`）の補足**

- 月度をまたぐのは週次の累計だけで、月次の累計と月の総枠は締め月度の中で閉じる。
- 月初の不完全週は、日次ループの前に週次のアキュームレーターを整える。週初日から締め月度の前日までの前月側の日について、DBに保存済みの値で、前月の集計で計上済みの法定外労働時間（`LeW` = `DLeO` + `SwLeW`）を除いた労働時間（`DR` + `DVLeO` − (`DLeO` + `SwLeW`)）を`WC`に積算する。「前日の`WX`」は0とする。前月側の日は`MC`に加えず、`WLeW`・`MLeW`・`DLeO`・`DLwO`・`SwLeW`も算出・出力しない（前月の集計で出力済み）。
- 締め月度の初日以降は、通常の週と同じく「当日の`WX` − 前日の`WX`」を`WLeW`とする。前月側の日に生じた日・週・月の法定外労働時間は`WC`から除かれているため、当月で重ねて計上されることはない。
- 月末の不完全週に専用の処理はない。`WB`を翌月側の日を含む7日分で算出する点を除き、通常の週と同じく日ごとに累計する。翌月側の日は、翌月の集計で月初の不完全週として扱われる。
- `WS`の算出のため、`DS`は締め月度の初日を含む週の週初日から、締め月度の終了日を含む週の週末日までの範囲で取得する。
- 当月の計算は、前月側の日について前月の週次・月次の集計結果（`DLeO`・`SwLeW`）を用いる。前月が未集計の場合は、その時点の保存値で計算する。前月の集計結果が後から変わった場合、当月の月初の不完全週の結果に反映するには当月の再集計が必要になる。
- 翌月側の日のシフトが後から変更された場合、当月の月末の不完全週の結果に反映するには当月の再集計が必要になる。

**日割り計算（`prorate`）の補足**

- 前月・翌月側の日は参照・合算しない。厚生労働省リーフレットが示す、上限時間を暦日数で按分する方式に準拠する。

> 月をまたぐ週の扱いには、他に「不完全週に一律40時間枠を適用する」という方式もあり得るが、現時点では対応しない（要望があれば検討する）。

#### 週基準時間（`WB`）と月の総枠（`MQ`）の算出方法

`WB = max(WS, WQ)` は、週が切り替わるタイミングで1度だけ算出し、以降その週の間はこの値を使い続ける（日次ループの中で毎日算出し直すものではない）。

`WQ`の算出に使う日数（1-7）と、`MQ`の算出に使う日数（28-31）は、全く同じ式・テーブル（[`LEGAL_WORKING_HOURS_MAP`](https://github.com/d-o-n-u-t-s/Jobcan/blob/develop/application/kintai/App/Summary/MonthlyStandardHoursSetting/Collection.php#L25-L63)）を使い回しているだけで、「指定した日数分の法定労働時間の総枠」を求める汎用的な式である。そのため`WQ`には「1週として扱う日数」（[月をまたぐ週の扱い](#4-2-crossing-week)による）を、`MQ`には「締め月度の暦日数」をそのまま渡す。

#### 計算の流れ

`DR`・`DVLeO`と、4-1で確定した`DO`・`DLeW`を入力として、締め月度に属する日について、日次ループ内で以下の順に計算する（記号の意味は「[1. 凡例（変数一覧）](#1-glossary)」参照）。週初日には、上記`WB`の算出（`WS`・`WQ`を含む）もこのタイミングで行う。「前月を含める」で締め月度の初日が週の途中にある場合は、日次ループの前に、月初の不完全週の前月側の日で週次のアキュームレーターを整える。

<img src="diagrams/flow.svg" alt="週次・月次累計と残業時間算出のフロー" title="DLeO: 法定外残業
DLeW: 日単位の法定外労働時間
DLwO: 法定内残業
DO: 残業時間
DR: REAL_WORK
DVLeO: 法定外残業時間計算用の休暇みなし時間
LeW: 法定外労働時間（総計）
MC: 月累計
MLeW: 月単位の法定外労働時間
MQ: 月の総枠
MX: 総枠超過時間
SwLeW: 法定外労働時間（法定外残業時間を除く）
WB: 週基準時間
WC: 週累計
WLeW: 週単位の法定外労働時間
WQ: 週の総枠
WS: 週所定労働時間
WX: 週基準超過時間" >

（図にマウスカーソルを乗せると、記号の凡例がツールチップで表示されます）

---

<a id="5-output"></a>

## [5. 勤務データDL・出勤簿等への出力](#top)

| 名称 | 勤務データDL | 出勤簿 月次サマリ・日次項目 | マイページ 月次サマリ・日次項目 | 追加実装 |
|---|:---:|:---:|:---:|:---:|
| 法定外残業(`DLeO`) | | ○ | ○ | |
| 法定内残業(`DLwO`) | | ○ | ○ | |
| 法定外労働時間(`LeW`) | ○ | ○ | ○ | [5-1](#5-1) |
| 法定外労働時間（法定外残業時間を除く）(`SwLeW`) | ○ | △未定 | △未定 | [5-2](#5-2) |
| 分割残業時間の日毎配分 | ○ | | | [5-3](#5-3) |

> 「法定外残業」「法定内残業」の対応ロジック（`App_Summary_MonthlyStatHoursSummarizer::calcColumns()`）は`variable_flex`・`month_flex`の2つのみ除外するが、それ以外については動作する設計になっているため、追加実装は不要

<a id="5-1"></a>

### 5-1. 法定外労働時間の表示

1. 値は `daily_summaries.stat_over` + `daily_extension_summaries.value`(`summary_type` = `WITHIN_SHIFT_EXCESS_STAT_WORK_TIME`)

2. リテラル「法定外労働時間」については、新規キー`excess_stat_work_time`として以下に登録する（`quota_short_work`と同様の扱い）
    - `AditManageColumnVisibility.php`（デフォルト値登録）
    - `attendance-setting/edit-attendance.tpl`（出力項目編集画面のチェックボックス・ラベル・ツールチップ）
    - `attendance-setting/dictionary.yaml`・`adit-manage-column-visibility/dictionary.yaml`・`adit-manage/dictionary.yaml`・`employee/attendance/dictionary.yaml`（ラベル・説明文の訳語）
    - `adit-manage/info.tpl`・`employee/attendance/parts/info.tpl`（表示側）
    - `CsvSetting.php`・`Csv/WorkTable/Jobcan/Filter.php`・`csv-decimal-cast/dictionary.yaml`（CSV出力設定）
    - `AttendanceSettingController.php`・`AditManageController.php`・`CsvSettingController.php`・`ExcelSettingController.php`（各コントローラ側の受け渡し）


<a id="5-2"></a>

### 5-2. 法定外労働時間（法定外残業時間を除く）の表示

1. 値は`daily_extension_summaries.value`（`summary_type = WITHIN_SHIFT_EXCESS_STAT_WORK_TIME`）
2. リテラル「法定外労働時間（法定外残業時間を除く）」については、新規キー `within_shift_excess_stat_work_time` として「法定外労働時間」同様の要領で登録

<a id="5-3"></a>

### 5-3. 分割残業時間の日毎配分

1. 既存の「通常勤務形態」の内部ロジックをそのまま利用して値を得る
2. `App_Summary_ExtensionSummarizerMonthCalculator::calculate()` の呼び出しのみ以下のように変更する

    | 既存の呼び出し（残業時間全体ベース） | `variable_month`での呼び出し（法定外残業ベース） |
    |---|---|
    | `calculate($date, $over)` | `calculate($date, $DLeO)` |

    （但し、MONTH_OVER（未分割の残業時間総計）自体は書き込まない）

3. 出力については既存ロジックをそのまま用いる（追加実装なし）

### 5-4. その他の表示調整

- 以下のtips訳語への計算タイプ（【変形労働（1か月単位）】）の追加
    - `non_stat_over_explanation`
    - `non_stat_over_explanation_future`

---
