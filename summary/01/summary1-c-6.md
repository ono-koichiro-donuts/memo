⏺ 確認できました。整理します。                                    
                                                         
  変更が必要な箇所：                                              
                                       
  1. App_GroupOverNightWork::getOver()                            
  agreed_hours を返却値に追加する（元クエリには存在するがマッピン 
  グから漏れている）                                              
  2. App_Summary_MonthlyStatHoursSummarizer                       
  フォールバック計算で $dailyNonStatOver                          
  を積算するとき、non_stat_over が NULL の日については            
  App_Summary_StatHoursSummarizer::calcNonStatOver()            
  で再計算する。                                                  
  ただし $row（logic_type / agreed_hours）は calcValues()
  内で既に取得しているため、再計算ロジックを resolveForDisplay()  
  に置くと getOver() が二重呼び出しになります。
  → $dailySummaries を calcValues()                               
  まで通す形に変更するのが自然ですが、SummaryModule.php /         
  GroupSummaryModule.php は int $dailyNonStatOver               
  を渡しているため、calcValues()                                  
  のシグネチャ変更は影響範囲が広いです。
  3. AditManageController.php                                   
  1-c-8 側の resolveForDisplay() 呼び出しに $summary
  日次データを渡す必要があります。                                
   
  ---                                                             
  シグネチャ変更の影響を避けるなら、calcValues() とは別に
  calcValuesFromDailies($employeeId, $year, $month, $work, $over, 
  $dailySummaries) を新設し、resolveForDisplay()                  
  はそちらを呼ぶ形が最もクリーンです。SummaryModule /             
  GroupSummaryModule は既存の calcValues() を使い続けます。
                                                                
  この方針で進めてよいでしょうか？
                                                                  

⏺ 確認結果をまとめます。                                          
                                                                  
  calcNonStatOver()                                               
  が必要とするフィールドと、$dailySummaries（SELECT d.*           
  で取得）に含まれるかどうかです：                                
                                                                  
  ┌─────────────────┬───────────────────────────────┐             
  │   フィールド    │    daily_summaries に存在     │             
  ├─────────────────┼───────────────────────────────┤             
  │ work            │ ✓                             │             
  ├─────────────────┼───────────────────────────────┤             
  │ over            │ ✓                             │
  ├─────────────────┼───────────────────────────────┤             
  │ holiday_type    │ ✓                             │
  ├─────────────────┼───────────────────────────────┤
  │ org_shift_start │ ✓                             │
  ├─────────────────┼───────────────────────────────┤
  │ org_shift_end   │ ✓                             │
  ├─────────────────┼───────────────────────────────┤             
  │ logic_type      │ ✗（group設定から実行時取得）  │
  ├─────────────────┼───────────────────────────────┤             
  │ agreed_hours    │ ✗（従業員設定から実行時取得） │
  └─────────────────┴───────────────────────────────┘             
                              
  logic_type と agreed_hours は daily_summaries                   
  のカラムではなく、self::$prop->getLogicType() / getAgreedHours()
   という実行時プロパティから取得するものです。$dailySummaries    
  には含まれていません。      
                                                                
  新ロジック（overwork_inside_law_proc ON）は work/over           
  のみで計算できますが、旧ロジックは agreed_hours
  が必要なため、$dailySummaries だけでは calcNonStatOver()        
  の再計算ができない形になっています。
                                                                
  この点をレビュワーに共有して方針を確認するのがよいかと思いますが
  、いかがでしょうか？



⏺ 調査結果をまとめます。                                          
                                                                  
  調査結果                                                        
                                                                  
  calcNonStatOver() の再計算に必要なデータの調達可否：            
                                                                  
  ┌─────────────────┬────────────┬─────────────────────────────┐  
  │   フィールド    │  調達可否  │           調達元            │  
  ├─────────────────┼────────────┼─────────────────────────────┤  
  │                 │            │ getOver() の戻り値 $row     │  
  │ logic_type      │ 可         │ に含まれる（calcColumns()   │
  │                 │            │ で既取得）                  │  
  ├─────────────────┼────────────┼─────────────────────────────┤  
  │ holiday_type    │ 可         │ daily_summaries に保存済み  │  
  ├─────────────────┼────────────┼─────────────────────────────┤  
  │ work            │ 可         │ daily_summaries に保存済み  │
  ├─────────────────┼────────────┼─────────────────────────────┤  
  │ over            │ 可         │ daily_summaries に保存済み  │
  ├─────────────────┼────────────┼─────────────────────────────┤
  │ org_shift_start │ 可         │ daily_summaries に保存済み  │
  ├─────────────────┼────────────┼─────────────────────────────┤  
  │ org_shift_end   │ 可         │ daily_summaries に保存済み  │
  ├─────────────────┼────────────┼─────────────────────────────┤  
  │                 │            │ getByEmployeeId()           │
  │ agreed_hours    │ 条件付き可 │ で取得可だが、getOver()     │  
  │                 │            │ の戻り値には含まれていない  │
  └─────────────────┴────────────┴─────────────────────────────┘  
                              
  agreed_hours は getByEmployeeId()                               
  の元クエリには存在しますが、getOver()
  がマッピングしていないため現状では取れません。                  
                              
  ただし agreed_hours                                             
  が必要なのは旧ロジック（overwork_inside_law_proc 
  OFF）のみです。新ロジックは work/over だけで計算できます。      
                              
  ---                                                           
  対応方針の選択肢
                  
  A. getOver() に agreed_hours を追加する
  - getOver() の戻り値に agreed_hours を追加し、calcColumns()     
  で渡すように変更                                                
  - calcNonStatOver() を日ごとに呼び出して合算                    
  - 追加DBクエリなし（getOver() は既呼び出し）                    
                                                                  
  B. agreed_hours は現在設定から別途取得する                      
  - getByEmployeeId() を追加で呼ぶ → 追加クエリ発生               
                                                                  
  C. 新ロジックのみ対応し、旧ロジックは0のまま受け入れる          
  - isNewLogic で分岐し、旧ロジックはフォールバックなし           
                                                                  
  ---                                                             
  1-c-6 と 1-c-8 いずれも同じ問題構造です。方針 A                 
  が追加クエリなしで最も筋がよいと思いますが、getOver()           
  の変更には影響範囲の確認が必要です。レビュワーと方針を合意してか
  ら実装するのがよいでしょうか？                                  
                              
