# Waymark

**把「這件事我來教你」，變成團隊隨時用得上的一份指南。**

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文（香港）](README.zh-HK.md)

你知道工作應該怎樣做，但要寫清楚，往往沒那麼容易：哪些情況要作例外處理、甚麼時候要靠判斷、資深同事覺得理所當然的細節，都可能遺漏。

Waymark 陪你一次釐清一個關鍵問題，把這些經驗整理成可重用的標準作業程序（SOP）或 AI 代理執行指南。一個還未想完整的構思、一套現有流程、幾段零散筆記，都可以作為起點。不用先準備好整份需求文件。

它是適用於 **Codex、Cursor 和 Claude Code** 的 Agent Skill：一組供 AI 代理讀取的指引及範本檔案。

## 從身邊的一件事開始

- 「幫新同事熟習工作，不用每天重複問同樣的問題。」
- 「我們有留意競爭對手，但每個人對甚麼算重要消息，理解都不同。」
- 「一起說清楚哪些工作可以交給 AI，甚麼時候必須由人接手。」
- 「這件事我在就能做好，想讓交接也順暢一點。」

Waymark 適合需要重複執行的工作，例如日常監察、入職培訓、篩選、審批和人機協作。簡單的一次性任務，直接交給 AI 代理便可以；如果你也想留下一份可重用的指南，再用 Waymark。

## 用起來是怎樣的？

1. **先談你的實際情況。** Waymark 會使用相關現有文件，只有重要細節不足時，才追問參與的人、工具、時間安排和實際限制。
2. **一起想清楚難處。** 探索階段一次問一個問題，有幫助時會提供建議答案，也會溫和地指出可能出問題的假設。遇到尚未決定、而且確實涉及取捨的選擇，會比較可行方案。已有資料會直接使用，不會為了走流程重複提問。
3. **把界線說清楚。** 哪些情況要處理，哪些要排除，哪些需要人來判斷，都一起確認。不確定的地方會清楚列明。
4. **整理成用得上的文件。** 如果你已要求製作指南，資料足夠後 Waymark 就會寫好，不再重複詢問是否儲存。如果你只想討論，結果就留在對話裏。預設儲存在 `docs/SOPS/`，並維護索引，方便下次查閱。

成果可以是給人看的 SOP、供 AI 代理執行的指南、人機協作流程，或一份技能草稿。文件預設使用你的語言，也可以指定其他語言。只保留用得上的章節；如果你希望在關鍵事項尚未確定時先儲存草稿，文件會標明草稿狀態，並列出待確認問題。

## 安裝

下載或複製[本儲存庫](https://github.com/CUHK-Business-School-AI-Hub/waymark)，在下表選擇**一個**位置建立 `waymark` 資料夾，將 `SKILL.md`、`references/` 和 `assets/` 放進去。也可以加入 `agents/`，供 Codex 顯示技能資訊。不需要複製簡報或已產生的輸出檔案。

| 工具 | 只用於目前專案 | 用於本機各專案 |
| --- | --- | --- |
| Codex | `.agents/skills/waymark/` | `~/.agents/skills/waymark/` |
| Cursor | `.cursor/skills/waymark/` | `~/.cursor/skills/waymark/` |
| Claude Code | `.claude/skills/waymark/` | `~/.claude/skills/waymark/` |

專案路徑以你準備使用 Waymark 的專案為起點，`~` 代表使用者主目錄。安裝後，檔案路徑應以 `waymark/SKILL.md` 結尾。

以上路徑於 2026 年 9 月 12 日核對，參考 [Codex](https://learn.chatgpt.com/docs/build-skills)、[Cursor](https://cursor.com/docs/skills) 和 [Claude Code](https://code.claude.com/docs/en/skills) 官方文件。個人目錄的安裝適用於本機，遙距環境可能需要另外安裝。

## 試着說一句

安裝後，可以這樣告訴 AI 代理：

```text
請使用 waymark 技能，幫我們釐清每天留意競爭對手動態的流程。
先訪談我，幫我找出遺漏，再把商定的流程整理成 SOP，
放在 docs/SOPS/，使用香港繁體中文。
```

在 Codex CLI 或 IDE 擴充功能中可以用 `$waymark`，在 Claude Code 中可以用 `/waymark`，也可以透過工具的技能選單選擇。如果找不到它，檢查安裝路徑，再開啟新對話。

例如，對話可以這樣開始（以下是示意，並非實際執行紀錄）：

> **你：** 我們想每天看看競爭對手推出了甚麼，還有哪些客戶投訴。
>
> **Waymark：** 團隊收到每日摘要後，會用它做甚麼決定？我建議先把用途定為「挑出值得進一步了解的事情」，這樣較容易確定收錄範圍。
>
> **你：** 產品經理每天早上看一遍，選出需要跟進的內容。

接下來再逐步釐清消息來源、排除條件、分工和上報規則。最後的目錄可能是：

```text
docs/SOPS/
├── README.md
└── competitor-monitoring.md
```

指南會記錄商定的步驟、正反例、檢查方法、負責人和待確認問題。寫好指南後，如需定時監察或連接外部工具，仍需另外實施。

## 為甚麼做 Waymark？

Waymark 的靈感來自 Matt Pocock 的 [grill-me](https://github.com/mattpocock/skills/blob/main/skills/productivity/grill-me/SKILL.md)：在執行計劃之前，先透過追問把它想清楚。感謝 Matt 分享這個方法。

Waymark 把這種做法帶到日常業務中，特別關注未寫下來的經驗、納入與排除標準、人的職責，以及能讓下一位同事照着做的文件。專案獨立維護，使用時毋須安裝上游技能。

## 檔案裏有甚麼？

[SKILL.md](SKILL.md) 定義技能行為。[references/](references/) 包含問題庫、檢查標準和兼容性說明；[assets/](assets/) 提供文件範本。[agents/openai.yaml](agents/openai.yaml) 是可選的 Codex 介面資訊。

## 一起把它用得更好

有沒有一句特別管用的追問、一段不太順暢的訪談，或一次發現遺漏的交接？歡迎透過 [Issue](https://github.com/CUHK-Business-School-AI-Hub/waymark/issues) 分享，也可以參閱 [CONTRIBUTING.md](CONTRIBUTING.md)。分享例子前請移除私人資料；修改共通內容時，也請同步三種語言的 README。

採用 [MIT 授權條款](LICENSE)。
