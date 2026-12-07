<a id="top"></a>

# 休暇みなし時間設定 実装仕様

集計フェーズ1 - 4. 休暇みなし時間設定

---

## 目次

- [4-0. 仕様の骨子と残業時間の計算ルール](#4-0)
- [4-1. マイグレーション](#4-1)
- [4-2. Model 層](#4-2)
- [4-3. UI 画面新設](#4-3)
- [4-4. データコンバート SQL（廃止）](#4-4)
- [4-5. 日次サマリー集計への組み込み](#4-5)
- [4-6. 週次・月次サマリー集計への組み込み](#4-6)
- [4-6.5. group/virtual_daily_summaries へのカラム追加](#4-6-5)
- [4-7. 勤怠システムにおける実労働時間(real_work)参照切替](#4-7)
- [4-8. 給与システムにおける実労働時間(real_work)参照切替](#4-8)
- [4-9. 時間計算オプション設定UIの除去](#4-9)
- [4-10. 概算給与加算条件の案内表示](#4-10)
- [4-11. 残業時間の基準に work を使っていた箇所の修正（QA 指摘対応）](#4-11)

---

<a id="4-0"></a>

## [4-0. 仕様の骨子と残業時間の計算ルール](#top)

出典: 仕様書（`.memo/backup/summary4.pdf`）の「◆動作の変更方針」（6ページ）、「◆現在の集計」（8〜9ページ）、「◆改修方針」（9〜10ページ）、「◆改修後の計算結果」（10〜12ページ）、「◆改修後の主な相違点」（12〜13ページ）。

この節は、4-1 以降の各節が前提とする計算ルールをまとめる。各節の記述と食い違う場合は、この節を正とする。

### 骨子

1. 旧仕様では、`work` の成分が旧時間計算オプション（「[休暇]を労働時間に加算」）によって異なっていた。そのため、残業時間の計算の解釈が複雑になっていた。
2. 新仕様では、休暇を含まない実労働時間（`real_work`）と、休暇みなし時間（`deemed_leave_for_over`・`deemed_leave_for_legal_over`）を、それぞれ独立して得る。これにより解釈をはっきりさせる。
3. 旧仕様で集計されたデータ（`real_work` が NULL の行）には、これらの値が保存されていない。そこで、旧時間計算オプションから、これらにあたる値を導出するロジックを持ち、新仕様と互換の解釈ができるようにする。

### 旧仕様の評価（仕様書 8〜9ページ）

| パターン | [休暇]を労働時間に加算 | [休暇]を残業時間に考慮 | 仕様書の評価 |
|---|---|---|---|
| １ | OFF | OFF | 計算は正しい |
| ２ | ON | ON | 計算は正しい |
| ３ | ON | OFF | 日の残業時間は「実際に働いた時間」、週の労働時間は「実労働時間」（休暇を含む）を元に算出していて、矛盾がある。法定外残業時間が本来の値より多めに出ている |
| ４ | OFF | ON | 週の計算で組み合わせ休暇が考慮されていない。法定外残業時間が本来の値より少なめに出ている |

### 改修方針（仕様書 9〜10ページ）

- 休暇みなし時間設定の「労働時間計算」は、「[休暇]を労働時間に加算」と動作を一致させる。
- 「法定外残業時間」は、「実残業時間」と独立して計算する。
- 「実残業時間」と「法定外残業時間」の計算ベースは、「実際に働いた時間」に固定する。
- 「残業時間計算」は、実残業時間の計算で「勤務とする休暇時間」を足すかの判定に使う。
- 「法定外残業時間計算」は、法定外残業時間の計算で「勤務とする休暇時間」を足すかの判定に使う。
- 週計算・月計算でも使えるように、「実際に働いた時間」と「勤務とする休暇時間」を日次サマリーに保存する。
- 「勤務とする休暇時間」は、「残業時間計算」と「法定外残業時間計算」で異なるので、個別に集計する。

### 改修後の計算結果（仕様書 10〜12ページ）

| パターン | 労働時間計算 | 残業時間計算 | 法定外残業時間計算 | 仕様書の説明 |
|---|---|---|---|---|
| A | OFF | OFF | OFF | パターン１と一致する |
| B | ON | ON | ON | パターン２と一致する |
| C | ON | OFF | OFF | パターン３に近いが[週の実残業時間]が一致しない |
| D | OFF | ON | ON | パターン１と類似だが[実労働時間]の結果が異なる |
| E | ON | ON | OFF | パターン４と類似だが[実労働時間]が異なる |
| F | OFF | ON | OFF | パターン４とほぼ一致する。組み合わせ休暇があると、こちらは週の計算にも含まれる |
| G | ON | OFF | ON | 法定内残業時間の計算結果が意味のないものとなっている |
| H | OFF | OFF | ON | 法定内残業時間の計算結果が意味のないものとなっている |

旧時間計算オプションからの引き継ぎ（4-5「旧設定フォールバック（遅延マイグレーション）」、`Models_App_DeemedLeaveHourSetting::buildVacationTypeData()`）では、「[休暇]を労働時間に加算」が「労働時間計算」に、「[休暇]を残業時間に考慮」が「残業時間計算」と「法定外残業時間計算」の両方になる。そのため、旧仕様のパターン１〜４は、それぞれ A・B・C・D に引き継がれる。

> [!WARNING]
> 要確認: 仕様書がパターン４と「ほぼ一致する」としているのは、D ではなく F（「法定外残業時間計算」が OFF）である。一方、実装の引き継ぎではパターン４は D になる。仕様書は引き継ぎの対応を明記しておらず、どちらが意図どおりかは確認できていない。

### 改修後の主な相違点（仕様書 12〜13ページ）

- 「労働時間計算 ON・残業時間計算 OFF・法定外残業時間計算 OFF」（パターンC）では、週・月の残業時間計算に休暇みなし時間が含まれなくなる。結果として、旧仕様（パターン３）と集計結果が異なる。
- 組み合わせ休暇に含まれる休暇みなし時間が、週・月の残業時間計算に含まれるようになる。

### 残業時間の計算ルール

計算は、データが新仕様で集計されたか（`real_work` が NULL でないか）によらず、次の1つとする。

- 残業時間の基準 = 実際に働いた時間 + 残業時間計算用の休暇みなし時間
- 法定外残業時間の基準 = 実際に働いた時間 + 法定外残業時間計算用の休暇みなし時間

データによって異なるのは、値の取り方だけである。

| 値 | `real_work` が NULL でない行 | `real_work` が NULL の行（旧時間計算オプションから導出） |
|---|---|---|
| 実際に働いた時間 | `real_work` | `work` −「[休暇]を労働時間に加算」が ON の休暇時間 |
| 残業時間計算用の休暇みなし時間 | `deemed_leave_for_over` | 「[休暇]を残業時間に考慮」が ON の休暇時間 |
| 法定外残業時間計算用の休暇みなし時間 | `deemed_leave_for_legal_over` | 「[休暇]を残業時間に考慮」が ON の休暇時間 |

- `real_work` が NULL の行の導出は、引き継ぎの対応（「[休暇]を残業時間に考慮」→「残業時間計算」「法定外残業時間計算」）に従う。休暇みなし時間を足すかどうかは、「[休暇]を労働時間に加算」の ON・OFF に左右されない。引き継ぎの対応が見直された場合（上の「要確認」）は、この導出も合わせて見直す。
- 旧仕様の規則（「[休暇]を労働時間に加算」が ON なら、「[休暇]を残業時間に考慮」を 0 として扱う）を、休暇みなし時間の導出に使ってはいけない。この規則で導出すると、パターン２の行で休暇時間が残業時間の基準から抜け、パターンBとも旧仕様とも異なる結果になる。
- 判定は、休暇の種類（有休・代休・振休・特別休暇）ごとに、その種類の旧時間計算オプションで行う。

具体例（実際に働いた時間 5:30、有休 3:30 の、`real_work` が NULL の行）:

| [休暇]を労働時間に加算・[休暇]を残業時間に考慮 | `work` | 実際に働いた時間 | 残業時間計算用の休暇みなし時間 | 残業時間の基準 | 対応するパターン |
|---|---|---|---|---|---|
| OFF・OFF | 5:30 | 5:30 | 0:00 | 5:30 | A |
| ON・ON | 9:00 | 5:30 | 3:30 | 9:00 | B |
| ON・OFF | 9:00 | 5:30 | 0:00 | 5:30 | C |
| OFF・ON | 5:30 | 5:30 | 3:30 | 9:00 | D |

---

<a id="4-1"></a>

## [4-1. マイグレーション](#top)

branch: `feature/#24183_4_deemed_leave_hours-1_migration`

### 概要

休暇みなし時間設定テーブルの新設と、日次・週次・月次サマリーへの新カラム追加。

### 新設テーブル: deemed_leave_hour_settings

| カラム名 | 型 | 説明 |
|---|---|---|
| client_id | INT | 企業ID |
| group_id | INT | グループID（0 = 全て） |
| work_kind | INT | スタッフ種別（0 = 全て）。既存の group_over_night_work 等に倣い work_kind_id でなく work_kind |
| vacation_type | ENUM NOT NULL | `'paid'` / `'compensatory'` / `'substitute'` / `'special'` / `'special2'` … `'special30'`（計33種）。MySQL 内部では定義順整数で格納 → ORDER BY が定義順で効く。1番目の特別休暇は `'special'`、2番目以降は `'special2'`, `'special3'`… |
| work_time_calculation | TINYINT UNSIGNED DEFAULT 0 | 労働時間計算（0=OFF, 1=ON） |
| over_time_calculation | TINYINT UNSIGNED DEFAULT 0 | 残業時間計算（0=OFF, 1=ON） |
| legal_over_calculation | TINYINT UNSIGNED DEFAULT 0 | 法定外残業時間計算（0=OFF, 1=ON） |
| created_at | DATETIME | 作成日時 |
| updated_at | DATETIME | 更新日時 |

PRIMARY KEY: (client_id, group_id, work_kind, vacation_type)

### 追加カラム: daily_summaries（3カラム）

| カラム名 | 型 | 説明 |
|---|---|---|
| real_work | INT NULL DEFAULT NULL | 休暇を含まない実労働時間（分） |
| deemed_leave_for_over | INT NULL DEFAULT NULL | 残業時間計算用みなし休暇時間（分） |
| deemed_leave_for_legal_over | INT NULL DEFAULT NULL | 法定外残業時間計算用みなし休暇時間（分） |

### 追加カラム: weekly_summaries / monthly_summaries（1カラム）

| カラム名 | 型 | 説明 |
|---|---|---|
| real_work | INT NULL DEFAULT NULL | 休暇を含まない実労働時間（分） |

`deemed_leave_for_over` / `deemed_leave_for_legal_over` は週次・月次テーブルには追加しない。集計時に日次行から読み取り計算後に捨てる。

---

<a id="4-2"></a>

## [4-2. Model 層](#top)

branch: `feature/#24183_4_deemed_leave_hours-1_migration`

### 新設クラス: Models_App_DeemedLeaveHourSetting（インスタンスマップパターン）

#### 定数

| 定数 | 値 |
|---|---|
| VACATION_TYPE_PAID | `'paid'` |
| VACATION_TYPE_COMPENSATORY | `'compensatory'` |
| VACATION_TYPE_SUBSTITUTE | `'substitute'` |
| VACATION_TYPE_SPECIAL | `'special'` |
| FIXED_TYPES | `['paid', 'compensatory', 'substitute']` |

#### static メソッド

| メソッド | 説明 |
|---|---|
| getInstance($clientId) | clientId ごとのインスタンスを返す。コンストラクタは private |
| specialType($n) | 特別休暇番号 n（1〜30）から vacation_type 文字列を返す（1 → `'special'`、2〜30 → `'special2'` 〜 `'special30'`） |

#### インスタンスメソッド

| メソッド | 説明 |
|---|---|
| get($groupId, $workKind, $vacationType) | 指定の組み合わせの1行を取得。行なしは false |
| getByGroupWorkKind($groupId, $workKind) | 指定 group_id・work_kind の全 vacation_type 設定を vacation_type をキーにした配列で返す |
| upsert($groupId, $workKind, $vacationType, $data) | INSERT ON DUPLICATE KEY UPDATE で保存 |
| getAll() | クライアントの全設定取得。ORDER BY group_id, work_kind, vacation_type |
| deleteByGroupWorkKind($groupId, $workKind) | 指定 group_id・work_kind の全行を削除 |
| insertDefault($data) | 新規クライアント作成時の初期データ生成（group_id=0, work_kind=0、FIXED_TYPES の3タイプのみ） |
| resolveSettings($groupId, $workKind) | グループ階層を遡行しながら有効な設定を解決する。戻り値: `['settings' => vacation_type => row, 'group_id' => int, 'work_kind' => int]` |

### 新設ユーティリティクラス（4-3 で追加）

| クラス / メソッド | 説明 |
|---|---|
| App_GroupWorkKindResolver | グループ階層とスタッフ種別の優先候補ペアを列挙する generator ユーティリティ。インスタンスマップパターン。MAX_DEPTH = 5（Zendesk 仕様: グループ最大5階層） |
| App_GroupWorkKindResolver::candidates($groupId, $workKind) | [group_id, work_kind] のペアを優先順に yield する generator |
| Models_App_ClientGroup::getParentId($clientId, $groupId) | 既存クラスへのメソッド追加。client_group から親グループIDを取得（deleted=0 フィルタあり）。存在しない場合は null |

---

<a id="4-3"></a>

## [4-3. UI 画面新設](#top)

branch: `feature/#24183_4_deemed_leave_hours-3_ui`

### ファイル構成

| 種別 | パス |
|---|---|
| Controller | `application/modules/client/controllers/DeemedLeaveHourSettingController.php` |
| View (index) | `application/modules/client/views/deemed-leave-hour-setting/index.tpl` |
| View (dictionary) | `application/modules/client/views/deemed-leave-hour-setting/dictionary.yaml` |

URL: `/client/deemed-leave-hour-setting`

### Controller ロジック: indexAction()

| # | 処理 |
|---|---|
| 1 | App_Front::getCurrentCid() でクライアント ID 取得 |
| 2 | App_Group::getFullGroupNameWithKey($clientId, true) でグループ一覧取得（useDefault=true で「全て」を先頭に挿入） |
| 3 | App_WorkKind::getKindNameWithKey($clientId, true) でスタッフ種別一覧取得 |
| 4 | リクエストパラメータ group_id / work_kind を取得（未指定時は先頭を初期値） |
| 5 | getByGroupWorkKind($groupId, $workKind) で vacation_type => row の連想配列取得 |
| 6 | App_ClientHoliday::getHolidayTypes($clientId) で全タイプのフル名称を取得 |
| 7 | $has_own_data 判定。存在しない場合は resolveSettings() でグループ階層を遡行して有効設定を取得し parent_label を設定 |
| 8 | $has_own_data を Smarty にアサイン（削除ボタンの表示制御用） |
| 9 | Smarty にアサインして index.tpl を表示 |

### Controller ロジック: updateSaveAction()（POST）

| # | 処理 |
|---|---|
| 1 | CSRF トークン照合（$this->_validateToken()） |
| 2 | リクエストから group_id / work_kind を取得 |
| 3 | POST パラメータから vacation_type ごとの設定値を取得（例: work_time_calculation[paid]） |
| 4 | App_ClientHoliday::getHolidayTypes($clientId) のキーを列挙し、upsert() で保存 |
| 5 | App_ClientSettingLog::insertData() で設定変更ログを記録 |
| 6 | recalcSummaries() で日次サマリー再集計キック |
| 7 | finished = true をアサインして indexAction() を直接呼び出し（リダイレクトなし） |

### 設定値の参照優先順位（Lookup precedence）

resolveSettings($groupId, $workKind) が App_GroupWorkKindResolver::candidates() を用いて以下の順で評価する。

| 優先度 | 条件 |
|---|---|
| 1（最優先） | (group_id=X, work_kind=Y) |
| 2 | (group_id=X, work_kind=0)（workKind ≠ 0 の場合のみ） |
| 3 | (group_id=親X, work_kind=Y) |
| 4 | (group_id=親X, work_kind=0) |
| … | グループ階層を遡行（仕様上限5階層 = MAX_DEPTH） |
| N | (group_id=0, work_kind=Y) |
| N+1（デフォルト） | (group_id=0, work_kind=0) |
| 全レベル該当なし | migrateFromLegacy() で旧オプション設定から (0, 0) を生成（遅延マイグレーション） |

### 未解決点・要確認事項

| # | 事項 | 現状の想定 |
|---|---|---|
| 1 | グループ削除後の設定行の扱い | OverWork に倣い残す方針（要確認） |
| 2 | ACL の挿入順位 | 「所定時間・残業・深夜設定」直後が意味的に自然。実装時に確認 |
| 3 | holiday_time_base との関係 | 独立した設定のため menu_19 に残す |
| 4 | 再集計の非同期化 | 影響スタッフ多数の場合は要検討。4-5 実装時に判断 |

---

<a id="4-4"></a>

## [4-4. データコンバート SQL（廃止）](#top)

廃止。データ移行は 4-5 の遅延マイグレーション（Write-through）に置き換えた。4-5 集計時に deemed_leave_hour_settings に未設定クライアントを検出した際、admin_function_sight_setting を読み取って (group_id=0, work_kind=0) として一括 INSERT する。

---

<a id="4-5"></a>

## [4-5. 日次サマリー集計への組み込み](#top)

branch: `feature/#24183_4_deemed_leave_hours-5_daily_summary`

### 新設カラムの定義

| カラム | 算出式 |
|---|---|
| real_work | work − work_time_calculation ON の休暇時間合計 |
| deemed_leave_for_over | over_time_calculation ON の休暇時間合計 |
| deemed_leave_for_legal_over | legal_over_calculation ON の休暇時間合計 |

仮想モード・打刻グループ別集計時は NULL を保存する。

### 計算式の変更

| | 実労働時間（work） | 残業時間（over） |
|---|---|---|
| 旧 | real_work + merge_work_* ON の休暇時間 | max(0, work + vacWork − threshold) |
| 新 | real_work + work_time_calculation ON の休暇時間 | max(0, real_work + deemed_leave_for_over − threshold) |

### 実装内容

| 対象ファイル | 変更内容 |
|---|---|
| App/AditLog/SummarizerTrait/Treatment.php | calcMultipleVacationsTimes(): getFncOverworkWith* による $vacWork 計算ブロックを削除。addMultipleVacationsTimesToWork(): array $settings 追加。calcOverwork(): $work, $vacWork を $workExcludesPv, $deemedLeaveForOver に変更 |
| App/AditLog/Summarizer.php | resolveSettings() を常時実行・キャッシュ化。calcDeemedLeaveHours() 追加。stat_over 計算を $workExcludesPv + $deemedForLegal ベースに変更 |
| App/AditLog/SummarizerTrait/Control.php | queueDailySummaries() に $realWork, $deemedLeaveForOver, $deemedLeaveForLegalOver を追加。INSERT SQL に3カラム追加 |
| App/SplitDaySummaries/Summary.php | resolveSettings() への切り替え。calcVacationTime() から $vacWork を除去。calcOverwork() 呼び出しを $workExcludesPv, $deemedLeaveForOver に変更 |

### 旧設定フォールバック（遅延マイグレーション）

トリガー条件: 対象クライアントの deemed_leave_hour_settings に、上位を含む全レベルで一件も行が存在しない場合。

| function_id（admin_function_sight_setting） | vacation_type | カラム |
|---|---|---|
| merge_work_paidholiday | paid | work_time_calculation |
| merge_work_compensatory | compensatory | work_time_calculation |
| merge_work_substitute | substitute | work_time_calculation |
| merge_work_special 〜 merge_work_special30 | special 〜 special30 | work_time_calculation |
| overwork_with_paidholiday | paid | over_time_calculation |
| overwork_with_compensatory | compensatory | over_time_calculation |
| overwork_with_substitute | substitute | over_time_calculation |
| overwork_with_special 〜 overwork_with_special30 | special 〜 special30 | over_time_calculation |

INSERT 後は (group_id=0, work_kind=0) の行が存在するため、以降の集計ではフォールバックのトリガー条件を満たさなくなる（自己消滅）。

---

<a id="4-6"></a>

## [4-6. 週次・月次サマリー集計への組み込み](#top)

branch: `feature/#24183_4_deemed_leave_hours-6_weekly_monthly_summary`

### 変更ファイル一覧

| 対象ファイル | 変更内容 |
|---|---|
| App/Summary/WeeklySummarizer.php | 旧設定削除・新計算式適用・real_work 積み上げ保存 |
| App/Summary/Monthly.php | 同上（月次版）・$result['real_work'] を返す |
| App/Summary/Summary.php | $realWork プロパティ・getter/setter 追加 |
| App/SummaryModule.php | _summaryToMonthlyUpdateValues() に real_work 追加 |
| App/Summary/ExtensionSummarizer.php | 週次 stat_over 計算用に $workForStatOver（= real_work + deemed_leave_for_legal_over）を算出して weekCalculator に渡す |
| App/Summary/ExtensionSummarizerWeekCalculator.php | rsumForLegalOver 追加・performWeeklyCalculation() に $workForStatOver パラメータ追加・週次 stat_over 計算を rsumForLegalOver ベースに変更 |

### NULL フォールバック

- `real_work = null`（4-5 以前の行）→ `work` で代替
- `deemed_leave_for_legal_over = null`（4-5 以前の行 / group・virtual 行）→ 0 で代替

> [!WARNING]
> 改訂: 上の2行は、4-0「残業時間の計算ルール」と食い違う。4-5 以前の行（`real_work` が NULL の行）は、次のとおり旧時間計算オプションから導出する。
> - 実際に働いた時間: `work` −「[休暇]を労働時間に加算」が ON の休暇時間（`work` での代替は、加算 ON の行で過大になる。4-7「基本方針」を参照）
> - `deemed_leave_for_over`・`deemed_leave_for_legal_over` にあたる値: 「[休暇]を残業時間に考慮」が ON の休暇時間
>
> group・virtual 行の `deemed_*` については、4-6.5 を参照。

### テストファイル

| ファイル | 対応内容 |
|---|---|
| tests/.../Summary/WeeklySummarizerTest.php | real_work 保存の assertion 追加・新テストケース追加 |
| tests/.../Summary/MonthlyTest.php | real_work の assertion 追加・新テストケース追加 |
| tests/.../App/SummaryModuleTest.php | monthly_summaries の期待値に real_work を追加 |

---

<a id="4-6-5"></a>

## [4-6.5. group/virtual_daily_summaries へのカラム追加と集計組み込み](#top)

branch: `feature/#24183_4_deemed_leave_hours-6.5_add_group_virtual_cols`（仮）

### 背景

4-7 実装中に発覚した仕様漏れ。`daily_summaries` に追加した3カラムを `group_daily_summaries` と `virtual_daily_summaries` にも追加し、かつグループモード・仮想モードの集計にも組み込む必要がある。

**`group_daily_summaries` について:**
`group_daily_summaries.real_work` と `daily_summaries.real_work` は、対象が「全打刻場所合計」か「特定打刻場所のみ」かの違いであり、算出ロジックは同一。どちらも同じ `App_AditLog_Summarizer::refreshDailySummaries()` が `$groupId` の違いだけで呼ばれることで生成される（`group_daily_summaries` は per-employee per-group テーブルであり、グループ内全スタッフの集計ではない）。したがって同スタッフ・同日において `daily_summaries.real_work = SUM(group_daily_summaries.real_work)` が成立する。

**`virtual_daily_summaries` について:**
4-1 以前は `daily_summaries` にも `real_work` が存在しなかった。`real_work` が必要な箇所では旧時間計算オプション（`merge_work_*`）を用いて導出するロジックを使っていた。`virtual_daily_summaries` 用に同じロジックを別途用意せず `daily_summaries` 側の導出ロジックを借用していたのは、virtual が概算・プレビュー用途であり追加投資が不要だったため。

4-6.5 以降は Summarizer が virtual モードでも `real_work`（`$realWork`）を計算しているため、追加コストなく `virtual_daily_summaries` に書き込める。これにより `DailyEmployeeVirtualState.php` 等が `daily_summaries` を参照するという迂回路が不要になる。

**共通:**
現状は `$groupId != 0 || $virtualMode` の場合に人為的に `real_work = null` として捨てているが、この制限を完全に撤廃することで全モードで正しい値が書き込まれる。

### 対応が不要なテーブル

| テーブル | 理由 |
|---|---|
| `client_daily_summaries` | dirty管理専用。stored procedure でのみ書き込まれ、実労働時間と無関係 |
| `*shift*` 系テーブル | 対応不要と確認済み |

### virtual_daily_summaries が対応必要な理由

`DailyExtensionSummaries.php` が `$summaryMode` に応じてテーブル名を動的切り替えする:

```php
$tableName = 'daily_summaries';
if ($summaryMode == DailyExtensionSummary::SUMMARY_MODE_VIRTUAL) {
    $tableName = 'virtual_daily_summaries';
}
// SELECT * FROM $tableName → カラム構造が一致していないと処理が破綻
```

---

### 変更ファイル一覧

| ファイル | 変更内容 |
|---|---|
| マイグレーション | `group_daily_summaries` / `virtual_daily_summaries` に3カラム追加 |
| `App/AditLog/Summarizer.php` | NULL 制限を完全撤廃・`$workExcludesPv` を `$realWork` にリネーム |
| `App/AditLog/SummarizerTrait/Control.php` | INSERT データ配列への3カラム追加条件を無条件化 |
| `Models/App/DailySummaries.php` | INSERT SQL カラム追加条件を無条件化 |
| `App/DailyEmployeeVirtualState.php` | `daily_summaries.real_work` 借用を `virtual_daily_summaries.real_work` 直接参照に変更 |
（`App/Summary/Termly.php` および `App/WorkTable.php` は当初4-6.5スコープとして記載していたが、`real_work` の参照・利用は4-7のタスクであるため4-7へ移動）

---

### 追加カラム（マイグレーション）

| テーブル | カラム | 型 |
|---|---|---|
| `group_daily_summaries` | `real_work` | INT NULL DEFAULT NULL |
| `group_daily_summaries` | `deemed_leave_for_over` | INT NULL DEFAULT NULL |
| `group_daily_summaries` | `deemed_leave_for_legal_over` | INT NULL DEFAULT NULL |
| `virtual_daily_summaries` | `real_work` | INT NULL DEFAULT NULL |
| `virtual_daily_summaries` | `deemed_leave_for_over` | INT NULL DEFAULT NULL |
| `virtual_daily_summaries` | `deemed_leave_for_legal_over` | INT NULL DEFAULT NULL |

---

### `App/AditLog/Summarizer.php` — NULL 制限完全撤廃・変数リネーム

**現状（L935-940）:**
```php
$realWork = ($groupId == 0 && !$virtualMode) ? $workExcludesPv : null;
if ($groupId != 0 || $virtualMode) {
    $deemedLeaveForOver = null;
    $deemedLeaveForLegalOver = null;
}
```

**変更後:**

上記ブロックを削除し、`$workExcludesPv` を `$realWork` にリネームする（代入行自体が不要になる）。

```php
// 変更前（addMultipleVacationsTimesToWork の受け取り箇所）
list($work, $workExcludesPv, $workIsPvOnly) = self::addMultipleVacationsTimesToWork(...);

// 変更後
list($work, $realWork, $workIsPvOnly) = self::addMultipleVacationsTimesToWork(...);
```

`$workExcludesPv` を参照していた後続のすべての箇所（`calcOverwork`, `calcSaralies`, `calcLegalResttime`, `stat_over` 計算等）を `$realWork` に置き換える。`$deemedLeaveForOver` / `$deemedLeaveForLegalOver` への NULL 強制も撤廃し、全モードで計算値をそのまま保存する。

---

### `App/AditLog/SummarizerTrait/Control.php` / `Models/App/DailySummaries.php` — 3カラムを無条件化

`queueDailySummaries()` のデータ配列追加と `summaryInsert()` のカラムリストを、`!$virtualMode` 条件から無条件に変更する。全モード（通常・グループ・仮想）で3カラムが INSERT される。書き込み先テーブルはプレフィックスで決まるため、変更は各1箇所で全テーブルに反映される。

---

### `App/DailyEmployeeVirtualState.php` — `daily_summaries` 借用の解消

**現状:**
```php
$real = App::getDb()->fetchRow("SELECT * FROM daily_summaries WHERE ...");
if ($real !== false && $real['real_work'] !== null) {
    $work = (int)$real['real_work'];
} else {
    // 旧オプションベースの導出ロジック
}
```

virtual_daily_summaries に real_work が存在しなかったため、daily_summaries を参照して借用していた。

**変更後:**
```php
if ($summary !== false && $summary['real_work'] !== null) {
    $work = (int)$summary['real_work'];
} else {
    // 旧行（real_work IS NULL）用フォールバック
}
```

`$summary` は `virtual_daily_summaries` から取得済みの行。4-6.5 以降は virtual_daily_summaries.real_work に正しい値が書き込まれるため、daily_summaries を参照する必要がなくなる。旧行（4-6.5 リリース以前の行）は real_work = NULL のままのため、NULL 時は従来の旧オプションベースロジックにフォールバックする。

---

---

<a id="4-7"></a>

## [4-7. 勤怠システムにおける実労働時間(real_work)参照切替](#top)

branch: `feature/#24183_4_deemed_leave_hours-7_switch_real_work_ref`

### 基本方針

`real_work` は `INT NULL DEFAULT NULL` で追加されたため、4-5 以前に集計済みの行は `NULL` のまま残る。
`COALESCE(real_work, work)` のように `work` へ単純フォールバックするのは、`merge_work_*=1`（休暇時間が work に加算済み）の行で実労働時間を過大に計上するため不正確。

**分岐ルール:**
- `real_work IS NOT NULL` → そのまま使用
- `real_work IS NULL` → 旧 `merge_work_*` ベースの計算を PHP 側で適用

残業時間・法定外残業時間の基準に足す休暇みなし時間（`deemed_leave_for_over`・`deemed_leave_for_legal_over` にあたる値）も、`real_work IS NULL` の行では保存されていないため、旧 `overwork_with_*` から導出する。`merge_work_*` の ON・OFF には左右されない（4-0「残業時間の計算ルール」）。

closed 行は再集計されないため `real_work = NULL` のまま変わらず、フォールバックは恒久的に残る。
ただし実行コスト・転送コストへの影響は無視できるレベルであり、将来の除去も機械的・局所的（SELECT から `vacation_*` を外し、PHP 分岐の null ブロックを削除するのみ）。

<a id="type-table"></a>

### 変更方針の分類

| 区分 | 対象パターン | 方針 | 対象ファイル | 状況 |
|---|---|---|---|---|
| [Type A-1](#type-a-1) | 旧設定を SQL 内で計算して `work` 補正値を返していた箇所 | SQL を `real_work, work, vacation_type, vacation_time` の単純 SELECT に変更し、PHP 側で `real_work IS NOT NULL` 分岐計算に移行 | `CheckAgreementThirtysixModule.php`、`cli/setShiftHolidayTypeByWorks.php` | 完了 |
| [Type A-2](#type-a-2) | 旧設定を SQL WHERE 条件に埋め込んでいた箇所 | work 条件を粗いプリフィルタ（`work > 閾値`）に置き換え、PHP 側で正確にフィルタ | `Models/App/DailySummaries::getShortRestSummary()`、`Models/App/ClientHolidayLog::getSubstitutesWithoutPair()`、`Models/App/EmployeeHolidayworkApplied::getHolidayWorking()` | 完了 |
| [Type A-3](#type-a-3) | PHP コード上で旧設定を使って実労働時間を計算していた箇所 | `real_work IS NOT NULL` チェックを追加し、null 時は既存の旧設定ロジックをそのまま踏襲 | `App/DailyEmployeeVirtualState::getYmd()`、`App/WorkTime/Result/BaseResult.php` | 完了 |
| [Type B](#type-b) | 設定値そのものが必要な箇所（`real_work` フォールバック不要） | `DeemedLeaveHourSetting::getInstance($clientId)->resolveSettings($groupId, $workKind)` に切り替え | `App/ShiftSchedule.php`、`Models/App/Employees::updateByEmployeesHoliday()` | 完了 |
| [Type C](#type-c) | 集計済み `real_work` / `deemed_leave_for_over` を参照・表示する箇所 | 行ごとに `real_work IS NOT NULL` を確認。新行はカラムを直接使用（集計時点で per-segment 解決済みのため `resolveSettings()` 不要）。旧行は旧設定（`overwork_with_*`）へフォールバック。ただし `isLogicTypeYear()` パスの期間合算（Termly.php）は per-row CASE 式による `fallback_real_work` / `fallback_deemed_leave_for_over` カラムで対応（`SUM` の NULL 欠落問題を解消） | `OverTimeDisplayDailySummary/Component/EmployeeDailySummary.php`、`Models/App/DailySummaries::getByTermAndMultiEmployee()`、`Summary/Termly.php`、`Summary/Summary.php`、`SummaryModule.php`、`WorkTable.php` | 完了（Termly.php / WorkTable.php は修正中） |
| [デッドコード](#dead-code) | `getFncOverworkWith*` ゲッターの呼び出し元がなくなった一連の setter/getter 群 | `FncOverworkWith*` に関するプロパティ・setter・getter およびその呼び出し箇所を削除。`FncMergeWork*` は給与計算（4-8）で参照されているため残す | `SummarizerVars.php`、`Control.php`、`AbsenceTime.php` | 未着手 |

---

<a id="type-a-1"></a>

### [Type A-1 — SQL SELECT 値として使用](#type-table)

#### `App/CheckAgreementThirtysixModule.php`

**現行クエリ:**
```php
$merge_work_paidholiday  = (int)App_ClientAdmin::getFunctionSight('merge_work_paidholiday',  $clientId);
$merge_work_compensatory = (int)App_ClientAdmin::getFunctionSight('merge_work_compensatory', $clientId);
$merge_work_substitute   = (int)App_ClientAdmin::getFunctionSight('merge_work_substitute',   $clientId);
$sql = "select unix_time, case when ( {$merge_work_paidholiday}  = 1 and vacation_type = 'paid'         )"
    . "                         or ( {$merge_work_compensatory} = 1 and vacation_type = 'compensatory' )"
    . "                         or ( {$merge_work_substitute}   = 1 and vacation_type = 'substitute'   )";
for ($i = 1, $n = ''; $i <= App_ClientHoliday::$MAX_SPECIAL_HOLIDAYS; $n = ++$i) {
    $merge_work_special = (int)App_ClientAdmin::getFunctionSight("merge_work_special{$n}", $clientId);
    $sql .= " or ( {$merge_work_special} = 1 and vacation_type = 'special{$n}' )";
}
$sql .= "                            then cast(work as signed) - cast(vacation_time as signed)"
    . "                            else work end work"
    . "  from daily_summaries where client_id = ? and employee_id = ? and unix_time between ? and ?"
    . " order by unix_time";
$works = App::getDb()->fetchPairs($sql, [$clientId, $employeeId, $past, $futr]);
```

**変更後:**
```sql
SELECT unix_time, real_work, work, vacation_type, vacation_time
FROM daily_summaries
WHERE client_id = ? AND employee_id = ? AND unix_time BETWEEN ? AND ?
ORDER BY unix_time
```
```php
// $merge_work_* の getFunctionSight() 呼び出しは real_work IS NULL 行のためだけに残す
$works = [];
foreach (App::getDb()->query($sql, [...]) as $row) {
    if ($row['real_work'] !== null) {
        $w = (int)$row['real_work'];
    } else {
        $w = (int)$row['work'];
        if ($merge_work_paidholiday && $row['vacation_type'] === 'paid') {
            $w -= (int)$row['vacation_time'];
        }
        // compensatory / substitute / special* も同様
    }
    $works[$row['unix_time']] = $w;
}
```

#### `cli/backgroundProcess/setShiftHolidayTypeByWorks.php`

**現行クエリ:**
```php
$orgWorkQuery = "(CAST(work AS SIGNED)
    - (case when {$paidholiday}  && vacation_type = 'paid'         then CAST(vacation_time AS SIGNED) else 0 end)
    - (case when {$compensatory} && vacation_type = 'compensatory' then CAST(vacation_time AS SIGNED) else 0 end)
    - (case when {$substitute}   && vacation_type = 'substitute'   then CAST(vacation_time AS SIGNED) else 0 end)
    ...)";
// 土日それぞれのサブクエリ内で: IFNULL({$orgWorkQuery}, 0) work
// 外側の CASE で saturDay.work vs sunDay.work を比較
```

**変更後:**
土日2日分を `IN (?, ?)` で一括取得し、PHP で実労働時間を計算してから比較する。
```sql
SELECT unix_time, real_work, work, vacation_type, vacation_time
FROM daily_summaries
WHERE client_id = ? AND employee_id = ? AND unix_time IN (?, ?)
```
```php
// $paidholiday 等の getFunctionSight() 呼び出しは real_work IS NULL 行のためだけに残す
$dayWorks = [];
foreach (App::getDb()->query($sql, [...]) as $row) {
    if ($row['real_work'] !== null) {
        $dayWorks[$row['unix_time']] = (int)$row['real_work'];
    } else {
        $w = (int)$row['work'];
        // merge_work_* ベースの減算
        $dayWorks[$row['unix_time']] = max(0, $w);
    }
}
$saturWork = isset($dayWorks[$hasPairSaturdayUTime])        ? $dayWorks[$hasPairSaturdayUTime]            : 0;
$sunWork   = isset($dayWorks[$hasPairSaturdayUTime + $oneDay]) ? $dayWorks[$hasPairSaturdayUTime + $oneDay] : 0;
// 以降は旧コードの CASE 比較ロジックをそのまま PHP に移植
```

---

<a id="type-a-2"></a>

### [Type A-2 — SQL WHERE 条件として使用](#type-table)

#### `Models/App/DailySummaries.php` — `getShortRestSummary()`

**現行クエリ:**
```php
$paidholiday  = (int)App_ClientAdmin::getFunctionSight('merge_work_paidholiday',  $clientId);
$compensatory = (int)App_ClientAdmin::getFunctionSight('merge_work_compensatory', $clientId);
$substitute   = (int)App_ClientAdmin::getFunctionSight('merge_work_substitute',   $clientId);
$workWhere = "(CAST(work AS SIGNED)
    - (case when {$paidholiday}  && vacation_type = 'paid'         then CAST(vacation_time AS SIGNED) else 0 end)
    - (case when {$compensatory} && vacation_type = 'compensatory' then CAST(vacation_time AS SIGNED) else 0 end)
    - (case when {$substitute}   && vacation_type = 'substitute'   then CAST(vacation_time AS SIGNED) else 0 end)
    ...)";
$sql = "SELECT * FROM daily_summaries
         WHERE client_id = ?
           AND employee_id = ?
           AND unix_time BETWEEN ? AND ?
           AND {$workWhere} > ?
           AND rest < ?
         ORDER BY employee_id, unix_time";
```

**変更後:**
- `{$workWhere} > ?` を `CAST(work AS SIGNED) > ?` に置き換え（vacation 調整なしの粗いプリフィルタ）
  - `work ≥ real_work` が常に成立するため、`work ≤ 閾値` ならば `real_work ≤ 閾値` も成立 → 偽陰性なし
- `rest < ?` は残す
- `SELECT *` を以下の列指定に変更（`filterEach` 対象列 + PHP フィルタ用列）:
  `unix_time, employee_id, year, month, day, work, rest, night, over, shift_over, absence, late, leave, start, end, real_work, vacation_type, vacation_time`
- PHP 側で正確にフィルタ（`real_work IS NOT NULL` は `real_work > 閾値`、IS NULL は旧ロジック計算）

```php
// $paidholiday 等の getFunctionSight() 呼び出しは real_work IS NULL 行のためだけに残す
$result = [];
foreach (App::getDb()->query($sql, [...]) as $row) {
    $rw = $row['real_work'] !== null
        ? (int)$row['real_work']
        : /* merge_work_* ベースの PHP 計算 */;
    if ($rw > $work) {
        $result[] = $row;
    }
}
return $result;
```

#### `Models/App/ClientHolidayLog.php` — `getSubstitutesWithoutPair()`

**現行クエリ:**
```php
$orgWorkQuery = "(CAST(d.work AS SIGNED)
    - (case when {$paidholiday}  && d.vacation_type = 'paid'         then CAST(d.vacation_time AS SIGNED) else 0 end)
    - (case when {$compensatory} && d.vacation_type = 'compensatory' then CAST(d.vacation_time AS SIGNED) else 0 end)
    - (case when {$substitute}   && d.vacation_type = 'substitute'   then CAST(d.vacation_time AS SIGNED) else 0 end)
    ...)";
$sql = "SELECT d.unix_time, concat(d.year, '/', d.month, '/', d.day) AS ymd"
    . " FROM daily_summaries AS d"
    . " LEFT JOIN employee_holidaywork_applied AS hw"
    . " ON ( d.client_id = hw.client_id"
    . " AND d.employee_id = hw.employee_id"
    . " AND d.unix_time = hw.holidaywork_unix_time"
    . " AND hw.approved <> 0"
    . " AND hw.deleted = 0 )"
    . " WHERE d.client_id = {$clientId}"
    . " AND d.employee_id = {$employeeId}"
    . " AND ( ({$orgWorkQuery} > 0 AND d.holiday_type <> 0)"
    . "     OR hw.holidaywork_unix_time )"
    . " AND NOT EXISTS (SELECT 1 FROM work_holiday_balancesheet"
    . "                 WHERE client_id = {$clientId}"
    . "                 AND employee_id = {$employeeId}"
    . "                 AND work_unixtime = d.unix_time"
    . "                 AND used_days > 0)"
    // $compensatoryTermValue が truthy な場合のみ追加:
    // . " AND d.unix_time between {$substituteLimitFrom} and {$substituteLimit}"
    . " ORDER BY d.unix_time";
return App::getDb()->fetchPairs($sql);
```

**変更後:**
- `{$orgWorkQuery} > 0` を `CAST(d.work AS SIGNED) > 0` に置き換え（vacation 調整なしの粗いプリフィルタ）
  - `work ≥ real_work` が常に成立するため `work ≤ 0` ならば `real_work ≤ 0` も成立 → 偽陰性なし
- SELECT に `d.real_work, d.work, d.vacation_type, d.vacation_time, hw.holidaywork_unix_time` を追加
- PHP で `real_work IS NULL` 行を旧ロジックで正確に再評価し、実労働 = 0 の行を除外
- 戻り値は `fetchPairs` と同じ `[unix_time => ymd]` 形式を維持（呼び出し元の破壊を防ぐ）

```php
// $paidholiday 等の getFunctionSight() 呼び出しは real_work IS NULL 行のためだけに残す
$result = [];
foreach (App::getDb()->query($sql) as $row) {
    if ($row['real_work'] !== null) {
        if ((int)$row['real_work'] <= 0 && !$row['holidaywork_unix_time']) {
            continue;
        }
    } else {
        $rw = (int)$row['work'];
        // merge_work_* ベースの減算
        if ($rw <= 0 && !$row['holidaywork_unix_time']) {
            continue;
        }
    }
    $result[$row['unix_time']] = $row['ymd'];
}
return $result;
```

#### `Models/App/EmployeeHolidayworkApplied.php` — `getHolidayWorking()`

**現行クエリ:**
```php
$owSQL = "(CAST(d.work AS SIGNED)
    - (case when {$paidholiday}  && d.vacation_type = 'paid'         then CAST(d.vacation_time AS SIGNED) else 0 end)
    - (case when {$compensatory} && d.vacation_type = 'compensatory' then CAST(d.vacation_time AS SIGNED) else 0 end)
    - (case when {$substitute}   && d.vacation_type = 'substitute'   then CAST(d.vacation_time AS SIGNED) else 0 end)
    ...)";
$sql = "SELECT d.unix_time,
               hw.approval_id, hw.description,
               CASE WHEN hw.holiday_unix_time THEN 1 ELSE (gc.gave / 10) END give_days,
               gc.limit_unix_time,
               IFNULL(hw.holiday_type, hl.holiday_type) holiday_type,
               bs.holiday_unixtime, bs.used_days,
               hg.deleted give_deleted"
    . "  FROM daily_summaries d"
    . "       LEFT JOIN employee_holidaywork_applied hw ON (...)"
    . "       LEFT JOIN work_holiday_balancesheet bs ON (...)"
    . "       LEFT JOIN auto_give_compsubt gc ON (...)"
    . "       LEFT JOIN client_holiday_log hl ON (...)"
    . "       LEFT JOIN employee_holiday_give_log hg ON (...)"
    . " WHERE d.client_id = ?"
    . "   AND d.employee_id = ?"
    . "   AND d.unix_time BETWEEN ? AND ?"
    . "   AND ( ({$owSQL} > 0 AND d.holiday_type <> 0)"
    . "      OR hw.holidaywork_unix_time )"
    // $holidayType が指定された場合のみ追加:
    // . "   AND IFNULL(hw.holiday_type, hl.holiday_type) = ?"
    . " ORDER BY d.unix_time"
    // $page 指定時のみ追加:
    // . " LIMIT {$offset}, {$rowCount}"
    ;
```

**変更後:** `getSubstitutesWithoutPair()` と同じ方針。
- `{$owSQL} > 0` を `CAST(d.work AS SIGNED) > 0` に置き換え（vacation 調整なしの粗いプリフィルタ）
- SELECT に `d.real_work, d.work, d.vacation_type, d.vacation_time, hw.holidaywork_unix_time` を追加
- PHP で `real_work IS NULL` 行を旧ロジックで正確に再評価し、実労働 = 0 の行を除外

---

<a id="type-a-3"></a>

### [Type A-3 — PHP コードパターン](#type-table)

A-1/A-2 と同じ方針（`real_work IS NOT NULL` → 直接使用、NULL → 旧 `merge_work_*` ロジックでフォールバック）を、
PHP コード内で実労働時間を計算している箇所に適用する。

対象は以下 2 ファイルのみ。`aditRevision.php` は `getDailyStatesByEmployee()` への呼び出し元であり、
自身では実労働時間を計算しないため**対象外**。

---

#### `App/DailyEmployeeVirtualState.php` — `getYmd()`

`$real` は `SELECT * FROM daily_summaries` で取得済みであり、4-1 マイグレーション適用後は `real_work` を含む。
`$holidayOptions` の引数・内部構築ロジックはそのまま残す（`real_work = NULL` 行のフォールバックで使用）。

L63 の `$work` 取得ブロックを以下に置き換える:

```php
$work = @$summary['work'];
if ($real !== false && $real['real_work'] !== null) {
    $work = (int)$real['real_work'];
} else {
    // 既存の $holidayOptions ベース減算ロジック（旧 L64-77）をそのまま使う
    if (@$holidayOptions['paidholiday'] && @$real['vacation_type'] == 'paid') {
        $work -= @$real['vacation_time'];
    }
    if (@$holidayOptions['compensatory'] && @$real['vacation_type'] == 'compensatory') {
        $work -= @$real['vacation_time'];
    }
    if (@$holidayOptions['substitute'] && @$real['vacation_type'] == 'substitute') {
        $work -= @$real['vacation_time'];
    }
    for ($i = 1, $n = ''; $i <= App_ClientHoliday::$MAX_SPECIAL_HOLIDAYS; $n = ++$i) {
        if (@$holidayOptions["special{$n}"] && @$real['vacation_type'] == "special{$n}") {
            $work -= @$real['vacation_time'];
        }
    }
}
```

引数シグネチャは変更しない。`getDailyStatesByEmployee()` への影響もなし。

---

#### `App/WorkTime/Result/BaseResult.php`

**変更 1: `getAllDailySummaries()` の SELECT に `ds.real_work` を追加**

`ds.work` の直後に `ds.real_work,` を追加する（L368 付近）。
`getInitDatas()` および `calcMergeWorkMinutes()` 自体には変更しない。

**変更 2: `calcMergeWorkMinutes()` 第 1 呼び出し箇所（旧 L1749-1754）**

現行:
```php
$work = $sum['work'];
$mergeWorkMinutes = $this->calcMergeWorkMinutes($sum, $groupId, $workKind, $employeeId);
if ($mergeWorkMinutes !== false) {
    $work -= $mergeWorkMinutes;
}
```

変更後:
```php
$work = $sum['work'];
if ($sum['real_work'] !== null) {
    $work = (int)$sum['real_work'];
} else {
    $mergeWorkMinutes = $this->calcMergeWorkMinutes($sum, $groupId, $workKind, $employeeId);
    if ($mergeWorkMinutes !== false) {
        $work -= $mergeWorkMinutes;
    }
}
```

**変更 3: `calcMergeWorkMinutes()` 第 2 呼び出し箇所（旧 L1882-1885）**

現行:
```php
$work = $this->calcWorkTime($current, $previous, $next, $alert, $vacation_type, $employmentStatusMode);

$day_work_minutes = $current['day_work'];
$mergeWorkMinutes = $this->calcMergeWorkMinutes($current, $groupId, $workKind, $employeeId);
if ($mergeWorkMinutes !== false) {
    $work -= $mergeWorkMinutes;
}
```

変更後:
```php
$work = $this->calcWorkTime($current, $previous, $next, $alert, $vacation_type, $employmentStatusMode);

$day_work_minutes = $current['day_work'];
if ($current['real_work'] !== null) {
    $work = (int)$current['real_work'];
} else {
    $mergeWorkMinutes = $this->calcMergeWorkMinutes($current, $groupId, $workKind, $employeeId);
    if ($mergeWorkMinutes !== false) {
        $work -= $mergeWorkMinutes;
    }
}
```

---

<a id="type-b"></a>

### [Type B — 変更ファイル一覧](#type-table)

設定取得元を `admin_function_sight`（merge_work_* / overwork_with_*）から `deemed_leave_hour_settings`（resolveSettings）に置き換える。`real_work` のフォールバックは不要。

| ファイル | 変更内容 |
|---|---|
| App/ShiftSchedule.php | `getMonthlyTermShiftSummarizer()` 内の merge_work_* 取得を resolveSettings ベースに置き換え。詳細は下記。 |
| Models/App/Employees.php | `updateByEmployeesHoliday()` の merge_work_* → 事前クエリで対象 employee の group_id/work_kind を取得し `resolveSettings(groupId, workKind)` で work_time_calculation=1 の vacation_type を収集して IN 句を構築 |

---

#### App/ShiftSchedule.php 詳細設計（`getMonthlyTermShiftSummarizer`）

対象: L1214-1224（merge_work_* 取得）・L1262-1269（最適化ゲート）・L1468-1578（vacation 加算ループ）

**1. employee クエリ修正（L169-174）**
`App_Search_Employee` の取得カラムに `group_id` / `work_kind` を追加し、`(employee_id, group_id, work_kind)` のタプルで取得する。
L176 の単一 ID ルート（`$option->getEmployeeId()`）は取得後に employees テーブルを1行ルックアップして group_id/work_kind を補完する。

**2. 設定マップ構築（L1214-1224 の代替）**
チャンク（`$arrEmployeeIds`）内のユニークな (group_id, work_kind) ペアを収集し、ペアごとに `DeemedLeaveHourSetting::getInstance($clientId)->resolveSettings($groupId, $workKind)` を1回呼ぶ。
設定マップ `[(group_id, work_kind) => 解決済み設定]` を構築する（ペア数分のみ）。

**3. 最適化ゲート（L1262-1265 の代替）**
設定マップのいずれかのペアに `work_time_calculation=1` の vacation_type が存在するなら `refreshDailySummaries($clientId, $arrEmployeeIds, $from, $to)` を呼ぶ。
`$arrEmployeeIds` 全体を渡す（一部不要な employee が含まれても副作用なし）。
旧 merge_work_* ゲートとの OR は不要。ShiftSchedule の vacation 加算は表示目的であり `real_work` に依存しないため、新設定のみで完結する。

**4. vacation 加算ループ（L1468-1578 の代替）**
各 row の `$row['group_id']` / `$row['work_kind']` で設定マップをルックアップし、該当する vacation_type の `work_time_calculation=1` であれば vacation_time を `totalEmployee[employee_id]['definite']` および `total_date` に加算する。

---

### App/OverTimeDisplay/Component/AdminFunctionSightSetting.php（改修なし）

旧 `admin_function_sight` 設定のラッパークラスとして存続。改修不要。

---

<a id="type-c"></a>

### [Type C — 実労働時間フォールバックが必要な箇所](#type-table)

実労働時間（`real_work`）を必要とするロジックであり、旧データ（real_work IS NULL）では旧設定へのフォールバックが必要。TypeB の単純な設定取得元置き換えでは収まらない。

**共通設計方針:**
- 行ごとに `real_work` の有無を確認する
- `real_work IS NOT NULL`（新行）: 行に保存済みの `real_work` / `deemed_leave_for_over` をそのまま使う。`resolveSettings()` 呼び出し不要（保存時点で per-segment が解決済み）
- `real_work IS NULL`（旧行）: 旧設定（`admin_function_sight`、clientId 単位で一度読む）を使うフォールバック
  - 実労働時間は `merge_work_*` が ON の休暇時間を `work` から引き、休暇みなし時間は `overwork_with_*` が ON の休暇時間とする（4-0「残業時間の計算ルール」）。旧仕様の「`merge_work_*` が ON なら `overwork_with_*` を 0 とする」規則は使わない。

---

#### App/OverTimeDisplayDailySummary システム

**注意: ディレクトリは `App/OverTimeDisplay/` でなく `App/OverTimeDisplayDailySummary/` が正しい。**

残業状況一覧（`Client_OverTimeDisplayController`）。`OverTimeDisplayDailySummary/Component/DailySummaries` → `EmployeeDailySummary` の3メソッドが旧設定を参照している経路。

`AdminFunctionSightSetting` は clientId 単位のラッパーとして**存続・改修不要**。旧行フォールバックで引き続き使用する。

| ファイル | 変更内容 |
|---|---|
| `Models/App/DailySummaries::getByTermAndMultiEmployee()` | SELECT に `real_work, deemed_leave_for_over` を追加 **（実装済み）** |
| `App/OverTimeDisplayDailySummary/Component/EmployeeDailySummary.php` | 下記3メソッドに `real_work IS NOT NULL` 分岐を追加 **（実装済み）** |

**`EmployeeDailySummary` 3メソッドの分岐方針:**

| メソッド | 新行（real_work IS NOT NULL） | 旧行（real_work IS NULL） |
|---|---|---|
| `getSubstractVacationTimeWork()` | `real_work` をそのまま返す | 既存の `AdminFunctionSightSetting::isSubstractVacationTime()` ロジックを維持 |
| `getVacationWorkCountInOver()` | `deemed_leave_for_over ?? 0` を返す | 既存の `AdminFunctionSightSetting::isUseVacationWork()` ロジックを維持 |
| `getVacationWork()` | `deemed_leave_for_over ?? 0` を返す | 既存の `AdminFunctionSightSetting::isUseVacationWorkForWeeklyAndMonthly()` ロジックを維持 |

---

#### App/WorkTable.php

`_getFunctionSight()` の年次残業計算（`isLogicTypeYear()`）。現在の `merge_work ? 0 : overwork_with` → 新行は `real_work` + `deemed_leave_for_over`、旧行は旧設定フォールバック。

**実装経路（変更ファイル4点）:**

| ファイル | 変更内容 |
|---|---|
| `App/Summary/Termly.php` | `buildFallbackCaseExprs()` / `resolveOldVacationOptions()` メソッドを追加。非グループ分岐（`daily_summaries`）の SQL に `SUM(real_work)` / `SUM(deemed_leave_for_over)` / `SUM(fallback_real_work)` / `SUM(fallback_deemed_leave_for_over)` を追加。グループ分岐（`group_daily_summaries`）は `SUM(real_work)` / `SUM(fallback_real_work)` のみ追加（`deemed_*` はスタッフ単位の値が全グループ行に同値で入っているため期間 SUM が不正確となり不使用）。`_getTermlySummary()` で `setRealWork()` / `setFallbackRealWork()` は両モード共通でセット。`setDeemedLeaveForOver()` / `setFallbackDeemedLeaveForOver()` / `setHolidayTimes()` は非グループのみ。**（実装済み）** |
| `App/Summary/Summary.php` | `$deemedLeaveForOver` / `$fallbackRealWork` / `$fallbackDeemedLeaveForOver` プロパティと getter/setter を追加（`$realWork` と同パターン）。`$realWork` と `$deemedLeaveForOver` は週次・月次更新用、`$fallbackRealWork` と `$fallbackDeemedLeaveForOver` は WorkTable.php の期間合算用として分離保持する。 **（実装済み）** |
| `App/SummaryModule.php` | `getTermlySummary()` 戻り値に `'fallback_real_work'` / `'fallback_deemed_leave_for_over'` を追加（WorkTable.php から参照）。`_summaryToMonthlyUpdateValues()` に `'real_work'` / `'deemed_leave_for_over'` を追加（monthly_summaries 更新用。weekly_summaries・monthly_summaries にはカラムがあるが、group_monthly_summaries にはないため GroupSummaryModule 側の `_summaryToMonthlyUpdateValues()` には追加しない）。**（実装済み）** |
| `App/WorkTable.php` | `isLogicTypeYear()` 分岐で `$aditLogGroupId == 0`（スタッフ単位）と `$aditLogGroupId > 0`（打刻グループ別集計）を分ける。スタッフ単位: `$workBase = real_work + fallback_real_work + deemed_leave_for_over + fallback_deemed_leave_for_over`。打刻グループ別集計: `$workBase = $sum['work']`（みなし労働時間はスタッフ単位の概念であり打刻グループへの割り振りが概念的に不可能なため、`deemed_*` は使用しない）。**（実装済み）** |

---

<a id="dead-code"></a>

### [デッドコード削除](#type-table)

`getFncOverworkWith*` のゲッターに呼び出し元がないことを確認済み。`FncMergeWork*` 系は `Summarizer.php` / `SplitDaySummaries/Summary.php` から参照されており存続（4-8 スコープ）。

#### `App/AditLog/SummarizerVars.php`

| 対象 | 内容 |
|---|---|
| L42-45 | `private static $fncOverworkWithPaidholiday/Compensatory/Substitute/Special` プロパティ宣言4行 |
| L500-538 | `setFncOverworkWithPaidholiday/Compensatory/Substitute/Special` + 各 getter 計8メソッド |

#### `App/AditLog/SummarizerTrait/Control.php`

| 対象 | 内容 |
|---|---|
| L197-205 | `setFncOverworkWithPaidholiday/Compensatory/Substitute` 呼び出し3行 |
| L246 | `$overworkWithSpecial[$i] = ...` のループ内代入（`$mergeWorkSpecial` 側は残す） |
| L249 | `setFncOverworkWithSpecial($overworkWithSpecial)` 呼び出し1行 |

L243 の `$overworkWithSpecial = []` 初期化と L244-247 の for ループは `$mergeWorkSpecial` と共有しているため、`$overworkWithSpecial` 関連の行のみ除去する。

#### `App/AbsenceTime.php`

| 対象 | 内容 |
|---|---|
| L746-756 | `setFncOverworkWithCompensatory/Paidholiday/Substitute` 呼び出し3ブロック（コメント含む） |
| L778-780 | `setFncOverworkWithSpecial(...)` 呼び出し1ブロック（コメント含む） |

`setFncMergeWork*` 呼び出し（L734-744, L774-776）は 4-8 スコープのため残す。

#### テストファイル

| ファイル | 対象 | 内容 |
|---|---|---|
| `tests/.../App/AditLog/SummarizerVarsTest.php` | L375-414 | `FncOverworkWith*` 4メソッドのテスト（test_FncOverworkWithPaidholiday 等）を削除 |
| `tests/.../App/AbsenceTimeTest.php` | L81 | `setFncOverworkWithSpecial` 呼び出し行を削除 |
| `tests/.../App/AditLog/SummarizerTest.php` | L74, L2083-2086, L3327-3329, L3413, L3669 | `FncOverworkWith*` の setter/getter 呼び出しおよびアサーションを削除 |
| `tests/.../App/AditLog/SummarizerTrait/TransactionUpdateTest.php` | L1073 | `setFncOverworkWithSpecial` 呼び出し行を削除 |
| `tests/.../App/AditLog/SummarizerTrait/TreatmentTest.php` | L43, L50, L107〜 | `test_calcVacationTime` の `$fncOverworkWithSpecial` パラメータ・セットアップ行・プロバイダの該当列を削除 |

### スコープ外（4-8 以降）

| ファイル / 箇所 | 理由 |
|---|---|
| App/AditLog/SummarizerTrait/Control.php FncMergeWork* setter 群 | 給与計算用。Summarizer.php / SplitDaySummaries/Summary.php が参照 |
| App/AditLog/Summarizer.php | FncMergeWork* getter 参照箇所 |
| App/SplitDaySummaries/Summary.php | FncMergeWork* getter 参照箇所 |
| modules/client/controllers/ShiftScheduleCreateController.php L81-92 | 4-9 スコープ |
| modules/client/controllers/EditFunctionSightController.php | 4-9 スコープ |
| modules/admin/controllers/EditClientController.php | 4-9 スコープ |
| modules/signup/controllers/RegisterController.php | 4-9 スコープ |

---

<a id="4-8"></a>

## [4-8. 給与システムにおける実労働時間(real_work)参照切替](#top)

branch: `feature/#24183_4_deemed_leave_hours-8_payroll_ref`

### 概要

給与計算で `FncMergeWork*` 経由で `merge_work_*`（旧 `admin_function_sight` 設定）を参照している箇所を `DeemedLeaveHourSetting::resolveSettings()` ベースに切り替える。

### 変更の核心

現在 `$config`・`$calculator` はメインループ前に **1回だけ**構築されており、取得元は `admin_function_sight`（per-client）。

切り替え後は `resolveSettings($staffGroupId, $staffWorkKind)` が per-employee 設定を返すため、`$config`・`$calculator` を**スタッフ変化検知ブロック内で都度再構築する**構造に変える。

| ファイル | 現在の構築箇所 | 移動先 |
|---|---|---|
| `Summarizer.php` | L434–443（ループ前） | L981 `if ($targetEmployeeId !== $employeeId)` ブロック冒頭 |
| `SplitDaySummaries/Summary.php` | L179–187（ループ前） | L625 `if ($targetEmployeeId !== $employeeId)` ブロック冒頭 |

### 変更ファイル一覧

| ファイル | 変更内容 |
|---|---|
| `App/AditLog/Summarizer.php` | L434–443 の `$config`/`$calculator` 構築を削除し、スタッフ変化検知ブロック（L981）内に `resolveSettings()` ベースで再構築 |
| `App/SplitDaySummaries/Summary.php` | 同上（L179–187 → L625） |
| `App/AditLog/SalaryWorkTimeConfig.php` | `createFromDeemedSettings($clientId, $staffGroupId, $staffWorkKind)` static ファクトリメソッドを追加（両ファイルの構築ロジックを集約） |
| `App/AditLog/SummarizerTrait/Control.php` | L194–196 の `setFncMergeWorkPaidholiday/Compensatory/Substitute` 呼び出し3行、L234–238 の `$mergeWorkSpecial` ループ + `setFncMergeWorkSpecial` 1行を削除 |
| `App/AditLog/SummarizerVars.php` | L38–41 の `$fncMergeWork*` プロパティ4行、L456–493 の `setFncMergeWork*/getFncMergeWork*` 計8メソッドを削除 |
| `App/AbsenceTime.php` | 4-7 で「4-8 スコープ」として残していた `setFncMergeWorkCompensatory/Paidholiday/Substitute` 呼び出し3ブロック（コメント含む）および `setFncMergeWorkSpecial` 呼び出し1ブロック（コメント含む）を削除 |
| `tests/.../App/AditLog/SummarizerVarsTest.php` | `test_FncMergeWorkPaidholiday/Compensatory/Substitute/Special` 計4メソッドを削除 |
| `tests/.../App/AbsenceTimeTest.php` | `setFncMergeWorkSpecial(...)` 呼び出し行を削除 |
| `tests/.../App/AditLog/SummarizerTest.php` | L70-73（`setFncMergeWorkSpecial` 初期化）、L2081-2084（`getFncMergeWork*` getter アサーション）、L3328-3330（`getFncMergeWorkPaidholiday/Compensatory/Substitute` assertSame）、L3346-3379（`getFncMergeWorkSpecial` assertSame ブロック）を削除 |
| `tests/.../App/AditLog/SummarizerTrait/TransactionUpdateTest.php` | L857、L1074 の `setFncMergeWorkSpecial` 呼び出し行を削除 |

### `$config` 構築コード（変更後）

`Summarizer.php` / `SplitDaySummaries/Summary.php` のスタッフ変化検知ブロック内：

```php
$resolved = Models_App_DeemedLeaveHourSetting::getInstance($clientId)
    ->resolveSettings($staffGroupId, $staffWorkKind)['settings'];
$config = new App_AditLog_SalaryWorkTimeConfig();
$config->addingPaidHoliday  = isset($resolved['paid'])         ? (bool)$resolved['paid']['work_time_calculation']         : false;
$config->addingCompensatory = isset($resolved['compensatory']) ? (bool)$resolved['compensatory']['work_time_calculation'] : false;
$config->addingSubstitute   = isset($resolved['substitute'])   ? (bool)$resolved['substitute']['work_time_calculation']   : false;
for ($i = 1, $n = ''; $i <= App_ClientHoliday::$MAX_SPECIAL_HOLIDAYS; $n = ++$i) {
    $config->setAddingSpecialHoliday(
        $i,
        isset($resolved["special{$n}"]) ? (bool)$resolved["special{$n}"]['work_time_calculation'] : false
    );
}
$config->setHolidaySalaryAddGroup(App_ClientAdmin::getFunctionSight('holiday_salary_add_group', $clientId)); // 変更なし
$calculator = new App_AditLog_SalaryWorkTimeCalculator($config);
```

### 注意点

- `$config->setHolidaySalaryAddGroup(...)` は対象外（`holiday_salary_add_group` は今回スコープ外）
- `$calculator` は `$config` を内包するため、`$config` 再構築のたびに `new` が必要
- `SummarizerTest.php` の `$workTimeForSalary` 関連テストへの波及を実行時に確認する

### 備考

4-7 では `real_work IS NULL`（旧行）に対して行ごとのフォールバックが必要だったが、4-8 は設定テーブルの参照先切り替えであり構造が異なる。`resolveSettings()` は `deemed_leave_hour_settings` が未移行の場合に遅延マイグレーション（`migrateFromLegacy()`）を自動実行するため、呼び出し元は新旧クライアントを意識せず常に有効な設定を受け取れる。

---

<a id="4-9"></a>

## [4-9. 時間計算オプション設定UIの除去](#top)

branch: `feature/#24183_4_deemed_leave_hours-9_remove_option_ui`

### 概要

[基本情報設定]-[オプション設定]-[時間計算] の休暇時間設定UIを画面から削除し、関連する初期設定・変更判定処理を削除する。**DBデータ・計算ロジックは残す**（4-8 で給与計算が参照するため）。UIのみ除去。

### 実装内容

| 対象ファイル | 変更内容 |
|---|---|
| modules/client/controllers/EditFunctionSightController.php | 時間計算設定 UI を削除 |

---

<a id="4-10"></a>

## [4-10. 概算給与加算条件の案内表示](#top)

### 背景

4-9 で `edit-function-sight.js` の `holiday_salary_add_group` グレイアウト制御を削除した。
グレイアウトは「有休または特別休暇の `merge_work_*` が1つもONでなければ `holiday_salary_add_group` は意味をなさない」という情報をユーザーに伝えていたが、削除によりその案内が失われた。

代替として、`休暇みなし時間設定` 画面に「現在の設定で `holiday_salary_add_group` が有効かどうか」を示す案内行を追加する。

### 判定ロジック

`SalaryWorkTimeConfig::hasAddingHolidays()` の実装に準拠する。

```php
return $this->addingPaidHoliday || count($this->addingSpecialHolidayNumberSet) > 0;
```

すなわち、**有給（paid）または特別休暇（special1〜special30）** のいずれかで `work_time_calculation = '1'` であれば「現在有効」、そうでなければ「現在無効」とする。代休・振替は対象外。

### 変更ファイル一覧

| ファイル | 変更内容 |
|---|---|
| `application/modules/client/controllers/DeemedLeaveHourSettingController.php` | `$has_adding_holidays` を Smarty にアサイン |
| `application/modules/client/views/deemed-leave-hour-setting/index.tpl` | `top_data` テーブルに案内行を追加 |
| `application/modules/client/views/deemed-leave-hour-setting/dictionary.yaml` | 新規エントリ追加 |

---

### 1. DeemedLeaveHourSettingController.php

`$rowSettings` 取得後、Smarty アサイン群の末尾に追加する。

```php
$hasAddingHolidays = !empty($rowSettings['paid']['work_time_calculation'])
    && $rowSettings['paid']['work_time_calculation'] == '1';
if (!$hasAddingHolidays) {
    for ($i = 1, $n = ''; $i <= App_ClientHoliday::$MAX_SPECIAL_HOLIDAYS; $n = ++$i) {
        if (!empty($rowSettings["special{$n}"]['work_time_calculation'])
            && $rowSettings["special{$n}"]['work_time_calculation'] == '1'
        ) {
            $hasAddingHolidays = true;
            break;
        }
    }
}
```

Smarty アサイン:

```php
->assign('has_adding_holidays', $hasAddingHolidays)
```

---

### 2. deemed-leave-hour-setting/index.tpl

設定テーブル（`<table class="note left">`）の `</table>` 直後・保存ボタン（`{allowedif}`）の直前に追加する。

```smarty
<p class="dlhs-salary-add-note">
    {text id='salary_add_condition_prefix'}<a href="/client/edit-function-sight#menu_19" target="_blank">{text id='salary_add_group_name'}</a>{text id='salary_add_condition_suffix'}{if $has_adding_holidays}{text id='salary_add_condition_active'}{else}{text id='salary_add_condition_inactive'}{/if}
</p>
```

---

### 3. deemed-leave-hour-setting/dictionary.yaml

ファイル末尾に追加する。

```yaml
salary_add_condition_prefix:
  ja: '有休または特別休暇の「労働時間計算」が「計算する」である場合、'
salary_add_group_name:
  ja: '概算給与・人件費の計算時の休暇時間の加算条件'
salary_add_condition_suffix:
  ja: 'が適用されます'
salary_add_condition_active:
  ja: '（現在有効）'
salary_add_condition_inactive:
  ja: '（現在無効）'
```

---

<a id="4-11"></a>

## [4-11. 残業時間の基準に work を使っていた箇所の修正（QA 指摘対応）](#top)

### 背景

QA から、変形労働（フレックス）で次の現象が報告された。

- 「労働時間計算：計算する」のとき、「残業時間計算：計算しない」でも、休暇時間を含めて残業時間が計算される
- 「労働時間計算：計算しない」のとき、「残業時間計算：計算する」でも、休暇時間が含まれない

原因は、残業時間の基準に `work` を使っていること。`work` は「労働時間計算」の設定によって休暇時間を含むかが変わるため、4-0「残業時間の計算ルール」の基準（実際に働いた時間 + 休暇みなし時間）にならない。

### 対象箇所

| # | 機能 | 対象 | 修正内容 |
|---|---|---|---|
| (1) | 月次サマリー・勤務データDL の変形労働（フレックス）の残業時間・法定外残業時間 | `App_Summary_DailySummaries_EmployeeCollection`・`CollectionFactory`、`App_Summary_MonthlySummaries_OvertimeCalculator`・`LegalOvertimeCalculator`、生成箇所の `App_Summary_Monthly::create()`・`App_WorkTable` | スタッフ単位の行（`daily_summaries`）は 4-0 の基準にする。打刻グループ別の行（`group_daily_summaries`）は、`deemed_*` がスタッフ単位の参考値で合算できないため、`work` のままとする（4-7 Type C「App/WorkTable.php」の打刻グループ別集計と同じ扱い） |
| (2) | 出勤簿・マイページの変形労働（フレックス）の法定内・法定外残業時間（月次サマリーに保存値が無い月） | `App_Summary_MonthlyStatHoursSummarizer::resolveForDisplay()`・`resolveForDisplayFromAditManage()` | 保存値が無いときの計算を、保存時（`App_SummaryModule::_updateMonthlySummary()`）と同じ、法定外残業時間の基準にする |
| (3) | 残業状況一覧の週・月・休日の日の残業時間 | `App_OverTimeDisplayDailySummary`・`App_OverTimeDisplayWeeklySummary`・`App_OverTimeDisplayMonthlySummary` の計算クラス | 4-0 の基準にする。月計算（フレックス）の所定過不足は、労働時間と所定労働時間の比較なので `work` のままとする |

いずれも、`real_work` が NULL の行は 4-0「残業時間の計算ルール」に従って導出する。

### 対象外

- 打刻グループ別の行（`group_daily_summaries`）で、残業時間の基準をどうするか
- 残業状況一覧の時刻指定（`HourCalculator`）の休日の分岐で `work` を使っている点
