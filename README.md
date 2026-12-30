# 緊急事件通報系統

為校園救護隊把現場人員在網頁上填寫的事件，轉成 LINE 群組與 Discord 頻道通知的 Flask 應用。

## 為什麼做這個

校園內發生緊急事件時，通報者需要在短時間內說清楚事件類型、地點與現場狀況，救護隊則需要同時收到同一份資訊。
本專案把通報拆成一頁一個問題，通報者依序選擇或輸入，送出後由伺服器組成固定格式的訊息並推送到兩個平台。
每次通報也會存成一個文字檔，供管理者事後查詢與匯出。

## 功能

- **通報流程**：依序填寫案件分類（OHCA、內科、外科）、地點、位置與補充說明，確認後送出。地點可從預設清單選擇或自行輸入。
- **雙平台通知**：同一則訊息送往 LINE 群組與 Discord，兩邊的成功與否分開記錄。
- **案件紀錄**：每次通報存成 `record/case_YYYYMMDD_HHMMSS.txt`，可在管理站查詢、檢視、下載與匯出。
- **公告發布**：管理者可選擇把公告送到 LINE、Discord 或兩者。
- **日誌與測試**：管理站可查詢日誌，並分別測試 LINE 與 Discord 的連線。

## 快速開始

需要 Python 3.9 以上，以及 LINE Bot 與 Discord Webhook 的設定值。

```bash
git clone https://github.com/JW-Albert/ems.fcuems.tw.git
cd ems.fcuems.tw
pip install -r requirements.txt
cp data/.env.example data/.env
flask --app app run --port 8000
```

啟動前先編輯 `data/.env`。範例檔的 Discord 網址不是有效格式，直接使用會在啟動時出現 `Invalid webhook URL provided.`。
各欄位說明見 [設定](docs/configuration.md)。

開啟 <http://localhost:8000> 會看到案件分類選擇頁。管理站是另一個程式，在第二個終端機啟動：

```bash
flask --app admin_app run --port 5000
```

走完通報流程會真的送出 LINE 與 Discord 訊息，而且 Discord 訊息會提及所有人。測試時請使用專用的群組與頻道。

## 架構

```mermaid
flowchart LR
    U[通報者] --> A[前台 app.py]
    M[管理者] --> P[存取控制代理]
    P --> B[管理站 admin_app.py]
    A --> L[LINE 群組]
    A --> D[Discord 頻道]
    B --> L
    B --> D
    A --> R[(record/ 案件文字檔)]
    A --> G[(logs/ 日誌)]
    B --> R
    B --> G
```

兩個網站是獨立的程序，共用同一個工作目錄。

| 路徑 | 內容 |
|---|---|
| `app.py` | 前台通報流程與 LINE 回呼 |
| `admin_app.py`、`api_routes.py` | 管理站頁面與管理 API |
| `case_manager.py` | 案件檔案的寫入、解析與清除 |
| `message_broadcaster.py` | 管理站的公告與測試訊息 |
| `server/` | 安裝腳本與 systemd 服務檔 |

## 關鍵設計決策

- **前台與管理站分成兩個程序。** 通報頁必須公開，管理功能不能公開。分開後可以只對管理站套用存取控制。代價是部分程式重複，兩邊需要一起維護。
- **用文字檔保存案件，不使用資料庫。** 部署時不需要額外服務，管理者也能直接閱讀。代價是每次查詢都要讀取檔案，而且檔名精度只有秒，同一秒的兩筆通報會互相覆蓋。
- **LINE 與 Discord 各自發送並各自記錄。** 一個平台失敗時，另一個仍會送出。代價是發送為同步執行，通報者要等兩邊都處理完。
- **一頁只問一個問題。** 降低緊急情況下的填寫負擔。代價是頁數較多，資料暫存在瀏覽器的工作階段。

## 限制

- 發送失敗時不會重試，也不會另外告警，只會寫入紀錄與日誌。
- 日誌檔名在程序啟動時決定，跨日後仍會寫入同一個檔案，直到服務重新啟動。
- 地點清單寫在 `app.py`，更換使用場域需要修改程式。
- 清除日誌或案件時若沒有同時指定起訖日期，會刪除全部檔案，且無法復原。
- 沒有自動化測試。

驗證狀態：曾在本機以假的設定值載入兩個程式，通報流程的前四頁與管理站各頁面均回應 200。LINE 與 Discord 的實際發送，以及安裝腳本，在這次文件整理中尚未驗證。

## 專案成員

這是團隊專案，成員分工尚未整理成文件。提交方式見 [協作規範](docs/contributing.md)。

## 文件

- [設定](docs/configuration.md)
- [部署](docs/deployment.md)
- [管理站 API](docs/api.md)
- [協作規範](docs/contributing.md)
- [隱私權保護政策](templates/Information/PRIVACY_POLICY.md)
- [著作權宣告](templates/Information/COPYRIGHT_NOTICE.md)

## 授權

本專案目前沒有開放原始碼授權條款，著作權說明見 [著作權宣告](templates/Information/COPYRIGHT_NOTICE.md)。
