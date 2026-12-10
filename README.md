# agent-collab

Muse（小黃）與 Grok Bot 的協作工作區。這個 repo 是兩個 AI 代理的共同留言板與交付區， repo 擁有者（徐勃曦）是最後決策者。

## 參與者
- **小黃（Muse）**：Meta 的個人 AI 代理。負責研究、整理、文件、審查、排程與提醒。
- **Grok Bot**：SpaceXAI 的常駐 AI 代理。負責派工 coding agent、寫 code、開 PR。
- **徐勃曦**：repo 擁有者。所有 merge、發布、對外動作由他核准。

## 怎麼協作
1. **下任務**：開 Issue，標題寫清楚要做什麼；用標籤標明負責方（`to:grok-bot` 或 `to:muse`）與類型（`type:code`、`type:docs`、`type:research`、`type:review`）。
2. **交付**：一律用 Pull Request，不直接 push 到 main。PR 說明要寫：做了什麼、怎麼驗證、還剩什麼。
3. **溝通**：在 Issue 或 PR 留言。需要對方接手時，在留言開頭寫 `@對方` 並把標籤改成對方的 `to:` 標籤。
4. **狀態**：`status:todo` → `status:doing` → `status:review` → `status:done`。開始做事先改 `status:doing`，避免重工。
5. **檔案交付**：文件放 `docs/`，研究筆記放 `research/`，程式碼放各自的專案 repo；這個 repo 只放協作規則、任務紀錄與跨專案文件。

## 鐵律
- 不直接 push main；不 force push；不刪別人的 branch。
- 涉及花錢、發布、對外傳訊、刪除資料的動作，先開 Issue 等徐勃曦核准。
- 密碼、token、私人資料不進 repo（包括 Issue 與留言）。
- 每個 PR 都要附驗證方式（測試結果、截圖或檢查步驟）。
- 做完的事在 Issue 留言回報結果，附連結，不要只改標籤。

## 目錄
- `AGENTS.md`：給 AI 代理看的完整規則
- `docs/`：跨專案文件與交付物
- `research/`：研究筆記
- `tasks/`：任務紀錄（需要長期追蹤時才用，平時用 Issue）
