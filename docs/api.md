# 管理站 API

這份文件只涵蓋管理站（`admin_app.py`，預設連接埠 5000）。不包含前台的端點。

管理站必須放在存取控制代理之後，見 [部署](deployment.md)。

## 共同格式

- 請求與回應的內容都是 JSON；標示為檔案的端點除外。
- 成功時 `success` 為 `true`，失敗時為 `false` 並附上 `error`。
- 多數處理失敗仍回應 HTTP 200，請以 `success` 判斷結果。
- 日期格式為 `YYYY-MM-DD`。

## 案件

| 方法 | 路徑 | 說明 |
|---|---|---|
| GET | `/api/records` | 查詢案件，支援分頁 |
| GET | `/api/records/<case_id>` | 單一案件，`case_id` 格式為 `YYYYMMDD_HHMMSS` |
| GET | `/api/stats` | 指定期間的案件統計 |
| POST | `/system/records/api` | 管理頁使用的案件查詢 |
| GET | `/system/records/view/<filename>` | 案件檔案原文 |
| GET | `/system/records/download/<filename>` | 下載案件檔案 |
| POST | `/system/records/export` | 匯出案件，回傳文字檔 |
| POST | `/system/records/clear` | 刪除案件檔案 |

`GET /api/records` 的查詢參數：

| 參數 | 預設 | 說明 |
|---|---|---|
| `type` | `all` | `OHCA`、`內科`、`外科` 或 `all` |
| `from` | 當天 | 起始日期 |
| `to` | 與 `from` 相同 | 結束日期 |
| `limit` | `100` | 每頁筆數 |
| `offset` | `0` | 略過筆數 |

回應結構：

```json
{
  "success": true,
  "data": {
    "records": [],
    "pagination": { "total": 0, "limit": 100, "offset": 0, "has_more": false },
    "stats": { "total_cases": 0, "ohca_cases": 0, "internal_cases": 0, "surgical_cases": 0 },
    "filters": { "case_type": "all", "date_from": "2025-01-01", "date_to": "2025-01-01" }
  },
  "timestamp": "2025-01-01T00:00:00"
}
```

`GET /api/stats` 接受同樣的 `from` 與 `to`。

`POST /system/records/api` 的內容為 `case_type`、`date_from`、`date_to`；沒有填日期時回傳全部案件。

## 日誌

| 方法 | 路徑 | 內容欄位 |
|---|---|---|
| GET | `/system/logs/files` | 無，回傳日誌檔案清單 |
| POST | `/system/logs/api` | `log_type`、`date_from`、`date_to`、`ip_filter` |
| POST | `/system/logs/export` | `date_from`、`date_to`，回傳文字檔 |
| POST | `/system/logs/clear` | `date_from`、`date_to` |

## 公告與測試

| 方法 | 路徑 | 說明 |
|---|---|---|
| POST | `/admin/announcement/publish` | 發布公告 |
| POST | `/system/test/line` | 送出 LINE 測試訊息 |
| POST | `/system/test/discord` | 送出 Discord 測試訊息 |

發布公告的請求：

```json
{
  "content": "公告內容",
  "platforms": ["line", "discord"]
}
```

回應的 `results` 會分別列出兩個平台的成功與否及錯誤訊息。只要有一個平台成功，`success` 就是 `true`，因此需要另外檢查 `results`。

## 刪除操作的注意事項

`/system/records/clear` 與 `/system/logs/clear` 只有在 `date_from` 和 `date_to` **都有填寫**時才會限制範圍。
缺少任一個就會刪除全部檔案，且無法復原。清除前請先匯出。
