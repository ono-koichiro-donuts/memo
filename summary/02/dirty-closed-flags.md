# dirty / closed フラグ変遷 — daily_summaries & group_closing_properties

## 1. フラグ定義

### daily_summaries.dirty

| 値 | 意味 |
|---|---|
| 1 | 再計算が必要。現在のサマリー値は陳腐化している可能性がある。 |
| 0 | 計算済み。現時点の源泉データ（打刻・申請）を正確に反映している。 |

テーブルに格納される二値フラグ。

### group_closing_properties.closed

| 値 | 意味 |
|---|---|
| 1 | 締め済み。以後の訂正で dirty が立たなくなる（変更ロック）。 |
| 0 | 未締め。訂正・申請変更により dirty が立ちうる。 |

テーブルに格納される二値フラグ（グループ × スタッフ種別 × 日付の粒度）。

`getEmployeeClosingStatus()` が返す 0/1/2 は計算値。2 = そのスタッフが属する全グループで closed=1 が揃った状態。

---

## 2. 通常フロー（締め処理なし）— dirty 状態遷移

打刻・申請が入力されると `setDirtyForceIfOpen` で dirty=1 が立ち、日次更新（`refreshDailySummaries`）が完了すると dirty が書き直される。過去日の通常勤務は dirty=0 で確定し、本日・退出未確定・欠勤は dirty=1 のまま維持される。

```mermaid
stateDiagram-v2
    direction LR

    D0 : dirty = 0\n（計算済み）
    D1 : dirty = 1\n（再計算待ち）

    [*] --> D0 : 初回日次更新完了\n（過去日・通常勤務）
    D0 --> D1 : 打刻・申請変更\nsetDirtyForceIfOpen\n※ closed=0 のときのみ有効
    D1 --> D0 : 日次更新完了\n（過去日・通常勤務）
    D1 --> D1 : 日次更新完了\n（本日 / 退出未確定 / 欠勤 / 仮計算）
```

### checkDirty() の判定ロジック（日次更新時）

| 条件 | dirty の書き込み値 |
|---|---|
| 対象日 ≧ 本日 | 1（まだ打刻が来るかもしれない） |
| 自動退出設定あり・出勤済みだが未退出 | 1 |
| 欠勤 | 1 |
| 仮計算（virtualMode） | 1 |
| 上記以外の過去日（通常勤務） | 0 |
| 全グループ締め済み（closed=2 相当） | 0（checkDirty 呼ばれず 0 で確定） |

---

## 3. 締め処理フロー — dirty と closed の連携

締め処理は (1)変更ロック（closed=1）と (2)最終再計算の強制（dirty=1）を同時に行う二段構えの設計。再計算完了後に dirty=0 へ収束し、以後の訂正では dirty が立たなくなる。

```mermaid
flowchart TD
    A["締め前\ndirty = 0 or 1\nclosed = 0"]
    B["締め処理実行\nClosingController::closesAction()"]
    C["① close()\ngroup_closing_properties.closed → 1\n変更ロック開始"]
    D["② kickupSummariesDirty.php\nsetDirtyForceMulti()\ndaily_summaries.dirty → 1（無条件・強制）\nmonthly_summaries.dirty → 1（無条件・強制）"]
    E["中間状態\ndirty = 1 / closed = 1"]
    F{"訂正・申請変更\n試みる？"}
    G["setDirtyForceIfOpen\n→ closed = 1 を検知して除外\n→ dirty は立たない（ロック有効）"]
    H["再計算実行\ngetMonthlySummary() / calcMonthlySummary()"]
    I["全グループ closed = 1 を確認\n→ checkDirty() を呼ばず\n→ dirty = 0 で確定書き込み"]
    J["最終状態\ndirty = 0 / closed = 1"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F -->|Yes| G
    G --> E
    F -->|No| H
    H --> I
    I --> J
```

---

## 4. 状態変遷まとめ

### 通常フロー（締めなし）

| フェーズ | dirty | closed | 備考 |
|---|---|---|---|
| 初期（レコードなし） | — | 0 | |
| 打刻・申請入力 | 1 | 0 | setDirtyForceIfOpen |
| 日次更新完了（過去日・通常） | 0 | 0 | checkDirty() → 0 |
| 日次更新完了（本日・退出未確定・欠勤） | 1 | 0 | checkDirty() → 1 のまま |
| 訂正・申請変更 | 1 | 0 | setDirtyForceIfOpen（open なので有効） |

### 締め処理フロー

| フェーズ | dirty | closed（テーブル値） | getEmployeeClosingStatus（計算値） | 備考 |
|---|---|---|---|---|
| 締め前 | 0 or 1 | 0 | 0 | |
| 締め処理実行直後 | 1（強制） | 1 | 2 | 訂正は以後 dirty に影響しない |
| 再計算完了後（最終） | 0 | 1 | 2 | 正常な最終状態 |

---

## 5. setDirtyForce* メソッド比較

| メソッド | closed=1 の行 | 使用場面 |
|---|---|---|
| setDirtyForceMulti | 立てる（無条件） | 締め処理専用。締め済みでも強制的に dirty=1 にする。 |
| setDirtyForceIfOpen | 立てない（除外） | 通常の訂正・設定変更時。締め済み行は変更しない。 |

> kickupSummariesDirty.php のコメント：
> 「このバッチは締め済みであってもフラグを立てるので、締め処理画面以外からコールしてはならない」