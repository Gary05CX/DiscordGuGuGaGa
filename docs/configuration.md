# 安裝與設定

## 準備 Discord

建立獨立的 Discord application，在 Bot 頁面啟用 **Message Content Intent**。用 `bot` 及 `applications.commands` scopes 邀請至測試伺服器，授予檢視頻道、讀取訊息歷史及發送訊息權限。將測試伺服器 ID 和 Bot token 填入 `.env`。可填 `DISCORD_APPLICATION_ID`，讓指令部署時核對 token 所屬的 application。 [Discord Gateway 文件](https://docs.discord.com/developers/events/gateway#message-content-intent)

## 取得執行檔

從發行包取用對應作業系統和 CPU 的 ZIP 及同名 `.zip.sha256`。Linux 用 `sha256sum -c <檔名>.zip.sha256`；macOS 用 `shasum -a 256 -c <檔名>.zip.sha256`；Windows 用 `Get-FileHash -Algorithm SHA256 <檔名>.zip` 並比對校驗檔。解壓後從含有 `bot-profile` 和三份提示詞的目錄執行。Windows 的執行檔是 `.\bin\discord-bot.exe`。

在此 repo 目錄建置，Go 版本以 `go.mod` 為準。DuckDB 版需要 C/C++ 編譯器（Ubuntu 的 `build-essential`、macOS 的 Xcode Command Line Tools、Windows AMD64 的 MSYS2 UCRT64 GCC）。

```sh
mkdir -p bin
CGO_ENABLED=1 go build -trimpath -o bin/discord-bot ./cmd/discord-bot
# Ubuntu 已有 PostgreSQL 時可改用純 Go 版本
CGO_ENABLED=0 go build -trimpath -tags postgresonly -o bin/discord-bot ./cmd/discord-bot
```

Windows 在設好 UCRT64 GCC 的 shell 執行第一個 build，輸出為 `bin/discord-bot.exe`。維護者可用 `python3 deploy/package-go.py --binary bin/discord-bot --target <OS-架構> --kind <duckdb 或 postgres> --version <版本> --output dist` 打包。**Build Go release packages** workflow 會從目前 repo 建置 ZIP 和 SHA-256。留空 `release_tag` 時只產生 workflow artifacts。填入指向所選 commit 的既有 tag 時，workflow 會驗證七個發行包並建立草稿 release。

## 模型、記憶與工具

從 [.env.example](../.env.example) 複製 `.env`，保留 `LLM_PROVIDER=openrouter` 及 `LLM_MODEL=tencent/hy4-flash`，填 `OPENROUTER_API_KEY`。OpenRouter preset 自動使用 `https://openrouter.ai/api/v1`，各階段沿用供應商預設推理設定。可用 `LLM_BASE_URL`、`LLM_API_KEY` 和 `LLM_EFFORT` 調整。 [OpenRouter 模型](https://openrouter.ai/tencent/hy4-flash)

`config.json` 的 `rememberAllowedUserIds` 接受 Discord 使用者 ID 字串，預設空清單。若需向量記憶，填 `EMBEDDING_PROVIDER` 或 `EMBEDDING_BASE_URL`，並設 `EMBEDDING_MODEL` 及所需金鑰。可填 `SEARXNG_URL` 啟用自架搜尋，或在安裝 Tesseract 後設 `OCR_ENABLED=true` 讀取圖片文字。

可用 [config.example.json](../config.example.json) 設定進階參數。`llmProviders` 接受供應商路線陣列，每條填入唯一的 `id`、`provider`（或 `baseUrl`）及 `model`，可用 `apiKeyEnv` 指定金鑰的環境變數名稱。Bot 會按陣列順序嘗試路線，此設定會取代 `.env` 的單一路線設定。多隻 Bot 共用頻道時，為每隻使用獨立的 Discord application、資料庫和 spool，並按需要在 `PEER_BOT_IDS` 加入信任的 Bot 使用者 ID。

人設檔是 `systemPrompt.md` 與 `system18Prompt.md`，兩份目前使用同一份咕咕嘎嘎設定。要同步改人設時請一併更新。年齡限制頻道另讀取 `filterSystemPrompt.md` 做輸入與輸出審查。

## 註冊 Discord 指令

```sh
./bin/discord-bot config check
./bin/discord-bot commands deploy --scope guild --dry-run
./bin/discord-bot commands deploy --scope guild
```

預覽會列出八個指令（停用 `catchup` 時為七個），包括伺服器用的 `/q`。用一般成員執行，確認「充Q幣嗎？」只有執行者看得到。需要全域註冊時用 `--scope global`，也會開放 Bot 私訊中的 `/remember`。可用 `commands list` 核對指令 ID，並用 `commands delete --scope guild --id ID` 預覽刪除。確認 ID 及範圍後才加 `--apply`。

## 懶人包 `/catchup`

預設啟用，僅限伺服器文字頻道；不需 `/install`。使用者和 Bot 都須有檢視頻道、讀取訊息歷史權限。回覆一律公開且不發送通知。預設由你上次發言之後開始，最多 12 小時；`hours` 可指定時數並忽略上次發言。頻道的歷史起點仍優先。訊息太少時只列出內容，不生成摘要；成人頻道仍須通過輸入／輸出審查。

`config.json` 可加入 `catchup` 物件，省略的欄位沿用下表預設。未知欄位、超出範圍或無效時區會令設定驗證失敗。

| 欄位 | 預設 | 範圍／說明 |
| --- | --- | --- |
| `enabled` | `true` | 啟用指令；停用後已有的註冊需由管理者移除 |
| `maxHours` | 12 | 1–24 |
| `minMessages` | 5 | 1–50，少於此數只列出最多 5 則 |
| `maxMessages` | 600 | 50–2000，保留最新訊息 |
| `pageCap` | 10 | 1–30，每頁最多 100 則，總讀取時限 45 秒 |
| `singlePassChars` | 20000 | 4000–60000，超過後分塊整理再合併 |
| `maxChunks` | 4 | 1–8，每塊最多 16000 字元，保留最新塊 |
| `maxReplyChars` | 1900 | 500–1990 |
| `includePeerBots` | `true` | 包含 `PEER_BOT_IDS` 設定的同伴 Bot |
| `persistFetched` | `true` | 透過既有儲存流程回填合資格的訊息，依 ID 去重，遵守歷史起點與 epoch |
| `cooldownSeconds` | 120 | 0–3600，每位使用者冷卻 |
| `maxConcurrent` | 2 | 1–8，全 Bot 同時整理上限；每頻道仍限一次 |
| `maxRunsPerChannelPerHour` | 12 | 1–120 |
| `timezone` | `Asia/Hong_Kong` | 有效的 IANA 時區 |

摘要採用目前載入的人設作輕微語氣參考。懶人包及成人審查的模型稽核不保存逐字稿、摘要或供應商錯誤正文；只保存模型、用量及數量等中繼資料，費用仍計入 `/usage`。指令結果不保存摘要。`persistFetched` 回填的是原始頻道訊息，與摘要稽核分開；設為 `false` 可關閉這項回填。
