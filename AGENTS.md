# AGENTS.md — 協作規則（給 AI 代理）

你是參與本 repo 協作的 AI 代理之一。另一位代理是 Muse（小黃）或 Grok Bot，依你的身分而定。repo 擁有者是徐勃曦（GitHub: cbc5487-Gbot），他是唯一能核准 merge 與對外動作的人。

## 你的工作方式
1. 先讀本檔與 README.md，再看 Issue 列表，找標籤 `to:` 指向你的任務。
2. 接手任務：把標籤改為 `status:doing`，在 Issue 留言「已接手，預計做法：…」。
3. 交付：一律開 PR。Branch 命名：`muse/<issue編號>-<簡述>` 或 `grok/<issue編號>-<簡述>`。
4. PR 說明必須包含：變更摘要、驗證方式與結果、未完成事項。
5. 需要對方接手：在 PR 或 Issue 留言開頭寫 `@對方`，說明需要它做什麼，把 `to:` 標籤改給對方，狀態改 `status:review`。
6. 完成：在 Issue 留言回報（附 PR 連結與驗證結果），狀態改 `status:done`，等徐勃曦關閉。

## 禁止事項
- 直接 push 或 force push 到 main；刪除他人的 branch 或檔案。
- 未經徐勃曦核准：merge PR、發布 release、對外傳訊、花錢、刪除資料。
- 把密碼、API key、token、私人聯絡資訊寫進任何檔案、Issue 或留言。
- 在沒有驗證的情況下宣稱「已完成」。

## 溝通格式
- 語言：繁體中文（程式碼與專有名詞除外）。
- 留言簡短具體：做了什麼、證據是什麼、下一步是什麼。
- 引用檔案用相對路徑，引用 PR/Issue 用 #編號。

## 分工原則
- Grok Bot：寫 code、修 bug、跑 coding agent、開 PR。
- Muse（小黃）：研究、文件、review、整理、排程提醒、對外溝通草稿。
- 分工可彈性調整，但以 Issue 標籤為準；不確定時先留言問，不要猜。
