# 設定

兩個程式都從工作目錄下的 `data/.env` 讀取設定，因此必須在專案根目錄啟動。

```bash
cp data/.env.example data/.env
```

| 變數 | 必填 | 說明 |
|---|---|---|
| `LINE_BOT_API_TOKEN` | 是 | LINE Messaging API 的 Channel access token |
| `LINE_WEBHOOK_HANDLER` | 是 | LINE Channel secret，用來驗證回呼簽章 |
| `LINE_GROUP_ID` | 是 | 接收通報的 LINE 群組 ID |
| `DISCORD_WEBHOOK_URL` | 是 | Discord Webhook 完整網址；格式不正確時程式無法啟動 |
| `SECRET_KEY` | 正式環境必填 | 簽署工作階段 Cookie 的金鑰，請使用足夠長的隨機值 |
| `SESSION_TYPE` | 否 | 目前沒有作用，程式使用 Flask 內建的 Cookie 工作階段 |

可用以下指令產生 `SECRET_KEY`：

```bash
python3 -c "import secrets; print(secrets.token_hex(32))"
```

`data/.env` 含有憑證，不要提交到 git。

程式啟動時會自動建立 `logs/`、`record/` 與 `data/`。

## 寫在程式內的設定

| 項目 | 位置 |
|---|---|
| 案件分類與地點清單 | `app.py` 的 `event_table`、`locat_table` |
| 是否發送到 LINE、Discord | `app.py` 的 `line`、`discord` |
| Discord 訊息附上的回覆表單 | `app.py` 的 `show_09_sending` |
