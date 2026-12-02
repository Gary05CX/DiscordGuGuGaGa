# DiscordGuGuGaGa

咕咕嘎嘎是隻愛吃魚、愛撒嬌又有點調皮的小企鵝。提及或回覆牠就能聊天。具備「管理頻道」權限的成員可用 `/install` 開啟頻道的聊天記憶與自動回覆，或用 `/uninstall` 關閉。

- `/q` 會顯示「充Q幣嗎？」給執行指令的人。
- `/help` 查看使用方式，`/author` 取得作者網站，`/usage` 私下查詢模型 token 用量。
- 設定向量模型及白名單後，可用 `/remember` 或 Bot 私訊匯入參考資料。

此 repo 含咕咕嘎嘎的 Go／Disgo 程式、人設、設定和部署檔。一般及年齡限制頻道使用同一個小企鵝人設，年齡限制頻道會另外審查輸入及輸出。 [Go 程式入口](cmd/discord-bot/main.go)

## 開始使用

解壓 Go 發行包或從此 repo 建置。將 `.env.example` 複製為 `.env`，填入 `DISCORD_TOKEN`、`DISCORD_TEST_GUILD_ID` 和 `OPENROUTER_API_KEY`。API 位址及 `tencent/hy4-flash` 已預設，新安裝預設使用 DuckDB。 [OpenRouter 模型](https://openrouter.ai/tencent/hy4-flash)

```sh
cp .env.example .env
# 填好 .env 後再執行以下指令。
./bin/discord-bot config check
./bin/discord-bot commands deploy --scope guild --dry-run
./bin/discord-bot commands deploy --scope guild
./bin/discord-bot run
```

在測試伺服器執行 `/q`，以一般成員驗收私密回覆。Discord application 可使用 [圖示](icon.png) 和 [橫幅](banner.png)。

[安裝與設定](docs/configuration.md)涵蓋原始碼建置、發行包、指令及模型設定。[Ubuntu 部署](docs/ubuntu.md)包含 systemd 與資料庫設定。

`/catchup` 的模型稽核僅保存模型與用量等中繼資料，不保存摘要或模型輸入正文。


## License

Copyright (C) 2026 Gary05CX

This program is free software under the GNU General Public License v3.0 (SPDX: GPL-3.0-only). See [LICENSE](LICENSE) for the full terms.
