## 現状
- 7d859eb803 から revert 後、仕様書準拠の計算式で再実装完了（May9-2026）
- テスト4件全パス済み（test_calculateSuccess, test_calculateBeginWeekLegal, test_calculateStatOverSpec, test_calculateFail）

## 方針変更
実装方針につき、これまで認識外の仕様が提示された。
機能的には現状でも問題ない認識ではあるが、当該仕様を完全に踏襲する必要があるため、根本的な実装変更が必要になった。

## 提示された「通常勤務形態」の計算仕様

- 「.memo/1-c.pdf 「フレックス出力項目の計算式一覧 >> 日次サマリーの計算式 >> 通常勤務形態」参照
- 法定内残業時間, 法定外残業時間ともに、当該シートの計算式を完全にトレースする

## レビュワーからの補足コメント

> 他の計算タイプと違って法定外残業を先に計算する方式なので、日単位の計算部分から改修する必要があると思っています。
> 具体的には、この部分の改修になるかと。
> https://github.com/d-o-n-u-t-s/Jobcan/blob/b678eb3126975f98749a528ceadba80bde55d465/application/kintai/App/AditLog/Summarizer.php#L1094-L1103
>
> あと、その結果をdaily_exntension_summaryに保存して、そのデータをもとにExtensionSummarizerWeekCalculator.phpで週の計算をすれば良いかと思います。


------
(May8-2026: claunde-code)

⏺ 重要な発見がありました。AditLog/ExtensionSummarizer.php
  が「日次集計時に daily_extension_summaries             
  に保存する」ルートです。summarize() メソッドが $summary->daily
  に値をセットして batchSaveDaily() で保存しています。  
                                                                  
  続けて ExtensionSummarizerItem と保存スキーマを確認します。     
                                                                  
  Searched for 3 patterns, read 2 files (ctrl+o to expand)        
                                                                  
⏺ 全体像が把握できました。実装方針をまとめます。                
                                                                  
  ---                                                             
  根本的な問題と対応方針                                          
                                                                  
  問題の本質（2点）                                               
                                                                  
  問題①: daily_extension_summaries に日次 nonStatOver             
  が保存されていない                                              
                                                                  
  AditLog/Summarizer.php                                          
    → daily_summaries.non_stat_over（日次のみ）を保存             
    → AditLog/ExtensionSummarizer.summarize()                     
  でdaily_extension_summaries に保存                              
        → ExtensionSummarizerItem に nonStatOver/statOver がない  
        → daily_extension_summaries には保存されない              
                                                                
  Summary/ExtensionSummarizer.php                                 
    → $extensionSummary->daily->nonStatOver = 0（未設定）
    → daily_summaries.non_stat_over = 0 +                         
  weekly_non_stat（日次分が抜ける）                               
                                                                  
  問題②: WeekCalculator の nonStatConsumed 計算が不正確           
                                                                
  現行: nonStatConsumed = prevZsum + prevPsum（prevPsum = Σover =
  日次残業全体）                                                  
  正しくは: nonStatConsumed = prevZsum + prevNonStatPsum（=
  Σdaily_non_stat_over のみ）                                     
  → 日次 stat_over（8h超え分）が法定内ゾーンを誤って消費しているこ
  とになる                                                        
                              
  ---                                                             
  変更対象ファイル（8本）     
                                                                  
  ① Models/App/DailyExtensionSummary.php
                                                                  
  - DAILY_NON_STAT_OVER = 16、DAILY_STAT_OVER = 17 定数を追加     
  - DAILY_TYPES 配列に追加                                        
                                                                  
  ② Models/App/DailyExtensionSummaryDaily.php                   
                                                                  
  - getValue() / setValue() に新 summary_type のケースを追加      
                                                                
  ③ App/AditLog/ExtensionSummarizerItem.php                       
                              
  - $nonStatOver・$statOver フィールドを追加                      
                              
  ④ App/AditLog/Summarizer.php（L1094-1103 周辺）                 
   
  - 通常勤務形態向けに法定外 stat_over                            
  を先に計算するよう式の順序変更
  - 算出した値を $item->nonStatOver・$item->statOver              
  にセット（その後 $extensionSummarizer->summarize() が呼ばれる） 
                                                                
  ⑤ App/AditLog/ExtensionSummarizer.php                           
                              
  - summarize() 内で $summary->daily->nonStatOver =               
  $item->nonStatOver・->statOver = $item->statOver をセット
  - batchSaveDaily() 経由で daily_extension_summaries に保存される
                                                                  
  ⑥ App/Summary/ExtensionSummarizerWeekCalculator.php           
                                                                  
  - $nonStatPsum フィールドを追加（$psum は z[n]                  
  計算用のまま残す）                                            
  - calculate() に $dailyNonStatOver パラメータ追加               
  - init() で $nonStatPsum = 0
  - nonStatConsumed = prevZsum + prevNonStatPsum（prevPsum →      
  prevNonStatPsum）                                               
                                                                  
  ⑦ App/Summary/ExtensionSummarizer.php                           
                                                                
  - calculateEmployee() 内で $weekCalculator->calculate() に      
  $extensionSummary->daily->nonStatOver（=
  DBに保存された日次値）を渡す                                    
  - 保存条件の修正：$over の変化に加え stat_over / non_stat_over
  の変化も保存トリガーにする（MUST対応）                          
   
  ⑧ tests/.../ExtensionSummarizerWeekCalculatorTest.php           
                              
  - calculate() シグネチャ変更に伴うテスト更新                    
  - 日次 stat_over が存在するケース用テストデータ追加
                                                                  
  ---                                                             
  この方針でよろしいでしょうか？ご確認いただければ実装に入ります。

------
(May8-2026: ono.koichiro)

❯ このプランで仕様に記載された以下の法定外残業時間計算ロジックは  
  完全に踏襲されているといえますか？                              
                                                                  
  日の法定外残業：                                                
  - max([勤務時間]－[法定外労働時間の基準時間], 0)                
  週の法定外残業：                                                
  - 週の初めから集計日までに発生した[労働時間]を[週の労働時間]に  
  集計                                                            
  - 週の初めから集計日前日までに発生した[法定外残業]を[前日までに 
  超過した時間]に集計、集計日が週の初めなら0                      
  - max([週の労働時間]－[週の法定外労働時間の基準時間]－[前日まで 
  に超過した時間],0)                                              
  法定外残業：                                                    
  - max([日の法定外残業], [週の法定外残業])                       

------
(May8-2026: claunde-code)

⏺ 踏襲されていません。 根本的な差異が2点あります。    
                                                               
  ---                                  
  現在のプランとの乖離           
                                                                  
  差異①：stat_over の合成方式          
                                                                  
  ┌────────┬──────────────────────┬───────────────────────────┐   
  │        │        仕様書        │      現プランの実装       │   
  ├────────┼──────────────────────┼───────────────────────────┤   
  │ 合成式 │ max(日の法定外,      │ daily_stat +              │   
  │        │ 週の法定外)          │ weekly_stat（加算）       │   
  └────────┴──────────────────────┴───────────────────────────┘   
   
  差異②：週の法定外残業の計算式                                   
                              
  ┌────────────┬──────────────────────────┬───────────────────┐   
  │            │          仕様書          │ 現実装（z[n]方式  │
  │            │                          │        ）         │   
  ├────────────┼──────────────────────────┼───────────────────┤
  │ 式         │ max(rsum - basisWeek -   │ max(ssum - psum - │ 
  │            │ prevStatSum, 0)          │  zsum, 0)         │   
  ├────────────┼──────────────────────────┼───────────────────┤
  │ prevStatSu │ 前日までの法定外残業の累 │ 相当なし          │   
  │ m          │ 積                       │                   │
  └────────────┴──────────────────────────┴───────────────────┘   
                              
  ---                                                           
  具体的な乖離の検証（basisWeek=35h, 日基準7h, 10h/day × 5日）
                                                                  
  ┌─────┬─────┬─────┬──────┬─────────┬────────┬──────┬────────┐
  │     │     │ dai │ prev │ weekly_ │ stat_o │ z[n] │ stat_o │   
  │ 日  │ rsu │ ly_ │ Stat │ stat（  │ ver（  │ （現 │ ver（  │
  │     │  m  │ sta │ Sum  │ 仕様）  │ 仕様） │ 行） │ 現行） │   
  │     │     │  t  │      │         │        │      │        │
  ├─────┼─────┼─────┼──────┼─────────┼────────┼──────┼────────┤ 
  │ 1   │ 10h │ 2h  │ 0    │ 0       │ 2h     │ 0    │ 2h     │
  ├─────┼─────┼─────┼──────┼─────────┼────────┼──────┼────────┤
  │ 2   │ 20h │ 2h  │ 2    │ 0       │ 2h     │ 0    │ 2h     │   
  ├─────┼─────┼─────┼──────┼─────────┼────────┼──────┼────────┤
  │ 3   │ 30h │ 2h  │ 4    │ 0       │ 2h     │ 0    │ 2h     │   
  ├─────┼─────┼─────┼──────┼─────────┼────────┼──────┼────────┤   
  │     │     │     │      │ max(40- │        │      │        │ 
  │ 4   │ 40h │ 2h  │ 6    │ 35-6,0) │ 2h     │ 0    │ 2h     │   
  │     │     │     │      │ =0      │        │      │        │
  ├─────┼─────┼─────┼──────┼─────────┼────────┼──────┼────────┤   
  │     │     │     │      │ max(50- │ max(2, │      │        │
  │ 5   │ 50h │ 2h  │ 8    │ 35-8,0) │ 7)=7h  │ 0    │ 2h     │   
  │     │     │     │      │ =7h     │        │      │        │
  └─────┴─────┴─────┴──────┴─────────┴────────┴──────┴────────┘   
                              
  5日目に7h vs 2h という大きな乖離が発生します。                  
   
  ---                                                             
  修正が必要な箇所            
                                                                
  現プランの方針変更点：
                                                                  
  ⑥ ExtensionSummarizerWeekCalculator.php（大幅変更）             
                                                                  
  q[n]・s[n]・z[n]・ssum・psum・zsum                              
  の方式を廃棄し、仕様書の式に置き換える：                      
                                                                  
  rsum += work                
  weekly_stat = max(rsum - basisWeek - prevStatSum, 0)          
  stat_over   = max(daily_stat, weekly_stat)
  weekOver    = max(stat_over - daily_over, 0)
  prevStatSum += stat_over

  必要な入力：work、daily_over（現行）＋ daily_stat（新規追加）   
   
  ⑦ ExtensionSummarizer.php（L297-298 の合成方式変更）            
                              
  // Before（現行・加算）                                         
  $dailySummary['stat_over'] = $extensionSummary->daily->statOver
  + $weekCalculator->weekly->statOver;                          

  // After（仕様書・max）
  $stat_over = max($extensionSummary->daily->statOver,
  $weekCalculator->weekly->statOver);                             
  $over_adjusted = $dailyOver + $weekCalculator->weekly->weekOver;
  $dailySummary['stat_over']     = $stat_over;                    
  $dailySummary['non_stat_over'] = max($over_adjusted -           
  $stat_over, 0);                                               
                                                                  
  ---                         
  この修正を加えた上で改めて進めてよいですか？                  

