# Ubuntu 24.04 LTS 部署

依[安裝與設定](configuration.md)準備 Linux 發行包、Discord application 和模型金鑰。使用 DuckDB 包時，第一次啟動會自動建立及遷移資料庫。下列路徑用於咕咕嘎嘎的獨立服務。

```sh
sudo apt update
sudo apt install unzip
getent passwd gugugaga >/dev/null || \
  sudo useradd --system --user-group --home-dir /var/lib/discordgugugaga \
  --shell /usr/sbin/nologin gugugaga
sudo install -d -m 0700 /etc/discordgugugaga

# 把 FILE.zip 換成已驗證校驗碼的發行包檔名。
archive=FILE.zip
release=/opt/discordgugugaga/releases/${archive%.zip}
work=$(mktemp -d)
unzip -q "$archive" -d "$work"
test ! -e "$release" && sudo install -d -m 0755 "$release" && \
  sudo cp -R "$work/${archive%.zip}/." "$release/"
cd "$release"
./bin/discord-bot version

sudo test -e /etc/discordgugugaga/bot.env || \
  sudo install -o root -g root -m 0600 .env.example /etc/discordgugugaga/bot.env
sudoedit /etc/discordgugugaga/bot.env
```

填入 `DISCORD_TOKEN`、`DISCORD_TEST_GUILD_ID`、`OPENROUTER_API_KEY` 和部署使用的 `PRIVACY_POLICY_URL`。持久狀態預設在 `/var/lib/discordgugugaga`，其中 `bot.duckdb` 是資料庫，`inbox/` 是待寫入的紀錄。

如使用 PostgreSQL，先在獨立資料庫建立 `vector` extension，在環境檔填 `DATABASE_DRIVER=postgres` 和 `DATABASE_URL`，並在啟動前用下方的 `run_release db migrate` 建立 schema。需要 OCR 時安裝 `tesseract-ocr tesseract-ocr-chi-tra tesseract-ocr-chi-sim tesseract-ocr-eng` 並設 `OCR_ENABLED=true`。需要搜尋時設定 `SEARXNG_URL` 指向自架服務，並在服務端開啟 JSON 搜尋格式。 [資料庫版本](database-versions.md) · [SearXNG 容器安裝](https://docs.searxng.org/admin/installation-docker.html)

```sh
run_release() {
  sudo systemd-run --quiet --wait --pipe --collect \
    -p User=gugugaga -p Group=gugugaga -p UMask=0077 \
    -p StateDirectory=discordgugugaga -p CacheDirectory=discordgugugaga \
    -p EnvironmentFile=/etc/discordgugugaga/bot.env \
    --setenv=NODE_ENV=production --setenv=SPOOL_DIR=/var/lib/discordgugugaga/inbox \
    -p "WorkingDirectory=$release" \
    -- "$release/bin/discord-bot" "$@"
}
run_release config check
# 新 PostgreSQL 資料庫才需要在此先執行 run_release db migrate。
run_release commands deploy --scope guild --dry-run
run_release commands deploy --scope guild

sudo ln -sfnT "$release" /opt/discordgugugaga/current
sudo install -m 0644 "$release/deploy/systemd.service" /etc/systemd/system/discordgugugaga.service
sudo systemd-analyze verify /etc/systemd/system/discordgugugaga.service
sudo systemctl daemon-reload
sudo systemctl enable --now discordgugugaga
sudo journalctl -u discordgugugaga -n 50 --no-pager
```

在測試伺服器驗收提及回覆、`/help` 及 `/q`。確認 `/q` 回覆文字為「充Q幣嗎？」並且只有執行者看得到。要全域註冊時執行 `run_release commands deploy --scope global`。

更新前保存 `current` 指向，停止服務並備份資料庫、inbox、環境檔及自行調整的設定與人設。先在新 release 執行 `config check`，依備份副本驗證 schema 相容性，再更新 `current` 及 unit、重新載入 systemd 並啟動。需要回滾時停機，將 `current` 和 unit 指回先前驗證過的版本。
