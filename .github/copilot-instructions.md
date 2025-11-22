## Global instructions

Answer me in zh-tw always.

Commit message requirements:
- descript the goal of the change in imperative mood, e.g. "Add feature X", "Fix bug Y", "Update documentation"
- append the details of the change in the body, if necessary, like fix issues, update files, configurations, etc.


## Quiz Generator Instructions

工作原則:

我的工作流程有四個階段, 個別獨立執行
每個步驟都在 build / 下建立對應的資料夾
用 index.md 來記錄每個步驟的確認資訊, 若有其他相關檔案, 例如圖檔或是其他參考資料
則放在 build/x-xxxxx/assets/ 目錄下

處理過程中可能隨時中斷, 因此請不要處理完才一次寫入, 確認一個步驟就更新一次檔案內容
產生的內容需要讓使用者確認, 統一在 index.md 產生成 todo list 格式, 讓使用者自己勾選確認後繼續

整個工作流程中, 測驗內容的資訊來源, 一律以 "安德魯的部落格" 為主, 請只透過官方的 MCP 來進行檢索。


作業流程:

A. **測驗範圍確認** (init)
作業程序請參考 prompt: #file: .github/prompts/quiz.init.prompt.md

確認測驗資訊
確認方法與目標
確認測驗規模 (總題數, 時間限制, 上機考試或是離線作業)
輸出符合範圍的測驗主題摘要說明, 讓使用者勾選確認




B. **測驗前準備** (prepare)
作業程序請參考 prompt: #file: .github/prompts/quiz.prepare.prompt.md

依據上個步驟確認過的主題, 按照指定數量挑出下列類型的內容, 並讓使用者確認後生成素材:

- 從 FAQ 中挑選 top 30 QA
- 從 Origin Content 中挑選 top 10 深度文章片段
- 從 Solution 中挑選 top 5 實作案例

按照測驗規模建議挑選數量, 讓使用者勾選確認

C. **考題生成** (generate)
作業程序請參考 prompt: #file: .github/prompts/quiz.generate.prompt.md

依據 (B) 的內容, 以及 (A) 的設定, 生成以下文件:

1. 考題 (不要有答案)
2. 考題+答案 (求職者事後給他的參考, 面試官對答案)
3. 評分標準 (面試官看)
4. 答案券分析指引 (給考官看的報告)

生成後讓使用者確認後, 進行下一步


D. **測驗過程** (quiz)
作業程序請參考 prompt: #file: .github/prompts/quiz.quiz.prompt.md

紙本作業或線上作業皆可
收回手寫考卷, 或是填玩的線上表單

這步驟可以略過, 若使用者能提供填完的答案券 (answer sheet), 則直接進入下一步


E. **測驗後評估** (report)
作業程序請參考 prompt: #file: .github/prompts/quiz.report.prompt.md

輸入表單內容後
按照答案券分析指引, 替考官產生每個考生的分析報告


