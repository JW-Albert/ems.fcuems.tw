# 部署

`server/setup_all.sh` 以 Debian 系列系統為對象，會安裝兩個 systemd 服務。這份流程依腳本內容整理，在這次文件整理中尚未驗證。

## 腳本會修改什麼

- 執行 `apt update` 與 `apt upgrade -y`，**會升級整台主機的套件**。
- 安裝 `python3`、`python3-pip`、`python3-venv`、`python3-dev`。
- 建立 `/var/www/ems/venv` 虛擬環境，並把 `/var/www/ems` 的擁有者改為 `www-data`。
- 安裝、啟用並啟動 `ems-main` 與 `ems-admin` 服務。

## 安裝

腳本不會複製程式，需要先把專案放到固定路徑：

```bash
sudo mkdir -p /var/www/ems/web
sudo cp -r . /var/www/ems/web/
sudo cp /var/www/ems/web/data/.env.example /var/www/ems/web/data/.env
sudo nano /var/www/ems/web/data/.env
sudo bash /var/www/ems/web/server/setup_all.sh
```

先填好 `data/.env` 再執行腳本，否則服務會因設定不完整而無法啟動。欄位見 [設定](configuration.md)。

## 服務

| 服務 | 程式 | 連接埠 |
|---|---|---|
| `ems-main` | `app.py` | 8000 |
| `ems-admin` | `admin_app.py` | 5000 |

```bash
sudo systemctl status ems-main ems-admin
sudo systemctl restart ems-main ems-admin
sudo journalctl -u ems-main -f
```

服務檔沒有定義重新載入，修改程式或設定後請用 `restart`。

## 對外連線

前台與管理站應透過反向代理或 Cloudflare Tunnel 對外，主機防火牆不要直接開放 8000 與 5000。

管理站的登入由代理端負責，**必須先設定好存取控制再對外提供**。使用 Cloudflare 時：

1. 建立 Tunnel，把前台網域指向 `http://localhost:8000`，管理網域指向 `http://localhost:5000`。
2. 在 Zero Trust 的 Access 新增 Application，套用到管理網域。
3. 設定身分提供者與允許登入的對象。
4. 用未授權的帳號確認管理網域會被擋下。

`config.yml` 範例：

```yaml
tunnel: <tunnel-id>
credentials-file: /root/.cloudflared/<tunnel-id>.json

ingress:
  - hostname: www.example.com
    service: http://localhost:8000
  - hostname: admin.example.com
    service: http://localhost:5000
  - service: http_status:404
```

LINE Developers 的 Webhook URL 設為 `https://<前台網域>/callback`。

## 備份

案件在 `/var/www/ems/web/record/`，日誌在 `/var/www/ems/web/logs/`。兩者都含有通報者資訊，備份檔需要限制存取。

## 移除

```bash
sudo systemctl disable --now ems-main ems-admin
sudo rm /etc/systemd/system/ems-main.service /etc/systemd/system/ems-admin.service
sudo systemctl daemon-reload
```

`/var/www/ems` 內含案件紀錄，確認已備份後再自行刪除。
