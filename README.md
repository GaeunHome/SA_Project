# 臺灣碳治郎

[![HTML](https://img.shields.io/badge/HTML-5-E34F26)](https://developer.mozilla.org/docs/Web/HTML)
[![CSS](https://img.shields.io/badge/CSS-3-1572B6)](https://developer.mozilla.org/docs/Web/CSS)
[![Python](https://img.shields.io/badge/Python-3-3776AB)](https://www.python.org/)
[![Django](https://img.shields.io/badge/Django-Framework-092E20)](https://www.djangoproject.com/)

111學年度第1學期「系統分析與設計」（MI133G）期末專案。使用者透過環保行為累積碳權點數，以點數升級階級並兌換商品，碳權的收支都記錄在碳權存摺中。

## 團隊成員

| 角色 | 成員 |
|------|------|
| **組長** | 侯文家 |
| **組員** | 劉建昱、黃昱睿、王永宗、王之軍 |

## 技術堆疊

| 類別 | 技術 |
|------|------|
| **前端** | HTML、CSS、JavaScript、Bootstrap |
| **後端** | Python、Django |
| **API** | Django REST Framework |

## 核心功能

### 階級

- 達到一定碳權點數可升級，並顯示階級圖片於首頁。
- 部分商品需達到對應等級才可兌換。

### 碳權存摺

- 使用者可通過此頁面查看碳權使用紀錄。

### 傳值

- AI 智慧洗或其他系統可透過 REST API Framework 傳值進入本系統，並且顯示在碳權存摺。

## 引用

本專案在 LINE 登入與註冊採用「[SA_CC 客戶中心](https://github.com/hank1224/SA_ClientCenter)」系統來驗證身份。

## 系統設計

### 架構

```
                 LINE Login
                     ▲
                     │
使用者 ──▶ 臺灣碳治郎（Django）◀──── SA_CC 客戶中心（REST API，提供 LINE 登入與會員資料）
              │   ▲
              │   └──── AI 智慧洗等外部系統（POST /api/myapp/ 傳入交易資料）
              ▼
           SQLite（會員、碳權交易、商品、階級）
```

### 登入流程

1. 進入登入頁時建立一筆 `LOGIN` 紀錄（隨機 UUID），向 SA_CC 取得 state，組成 LINE 授權網址。
2. 使用者完成 LINE 登入後，SA_CC 帶著 UUID 導回 `/api2/`，本系統再向 SA_CC 取得 LINE 使用者 ID 與 access code。
3. 第一次登入自動建立會員並贈送 100 點；之後以 session 維持登入狀態（30 分鐘）。
4. 會員頁每次載入都會向 SA_CC 驗證 access code，並取得 LINE 大頭貼與名稱。

### 功能與頁面

| 網址 | 功能 |
|------|------|
| `/member/` | 會員首頁：碳權點數、目前階級與距離下一階級的點數 |
| `/passbook/` | 碳權存摺：點數收支紀錄 |
| `/productlist/`、`/daily/`、`/travel/` | 兌換商城（全部、食、行），`/products/` 為商品詳情 |
| `/buy/` | 兌換：檢查點數是否足夠，扣點並建立交易紀錄 |
| `/qrcode/` | 兌換券：狀態依「可使用 → 使用中 → 正在使用中 → 結束」切換；「使用中」顯示「請掃描條碼」，「正在使用中」可按「查看時間」進入倒數頁面 |
| `/change/`、`/doing/`、`/end/` | 切換兌換券狀態（POST）：`/change/` 可使用 → 使用中、`/doing/` 使用中 → 正在使用中、`/end/` 正在使用中 → 結束 |
| `/check/` | 正在使用中的兌換券（POST）：顯示使用時間的倒數與條碼，按「完成掃描」結束 |
| `/ranklist/` | 排行榜與階級說明 |
| `/memberset/`、`/modify/` | 會員設定：修改暱稱（`/modify/` 接收表單 POST） |
| `/question/`、`/service/` | 意見回報、客服 |
| `/api/myapp/` | REST API（Django REST Framework `ModelViewSet`），接收 AI 智慧洗的交易資料 |

### 階級規則

| 階級 | 碳權點數 |
|------|----------|
| 環保黃金鬥士 | 10,000 以下 |
| 環保白金鬥士 | 10,000 以上 |
| 環保鑽石鬥士 | 20,000 以上 |
| 環保大師 | 50,000 以上 |

商品設有點數門檻（`productlimit`），點數未達門檻時無法進入該商品的兌換頁。

### 資料模型

| Model | 說明 |
|-------|------|
| `member` | 會員（LINE 使用者 ID、名稱、碳權點數、access code） |
| `transaction` | 碳權交易與兌換紀錄（商品、點數、餘額、使用次數、兌換券狀態） |
| `product` | 兌換商品（名稱、圖片、所需點數、點數門檻、分類） |
| `rankinfo` | 階級名稱、圖片與門檻 |
| `AIwash` | 外部系統傳入的交易資料 |
| `LOGIN` | 登入流程暫存（UUID、state、access code） |
| `question` | 意見回報 |

## 專案結構

```
SA_Project/
├── src/
│   ├── manage.py           # Django 管理指令
│   ├── demo/               # Django 專案設定
│   │   ├── settings.py
│   │   ├── urls.py
│   │   └── wsgi.py
│   ├── myapp/              # 主要 App
│   │   ├── admin.py
│   │   ├── apps.py
│   │   ├── models.py
│   │   ├── serializers.py  # REST API 序列化
│   │   ├── views.py
│   │   └── migrations/
│   ├── templates/          # 模板
│   └── static/             # 靜態資源
├── requirements.txt
├── .gitignore
└── README.md
```

## 快速開始

需要 Python 3.10 以上（Django 5.2 的要求）。

```bash
pip install -r requirements.txt
cd src
python manage.py migrate
python manage.py runserver
```

- 登入頁（`/`）會向 SA_CC 客戶中心取得 LINE 登入網址。SA_CC 與本系統透過 ngrok 對外，網址設定在 `src/myapp/views.py` 的 `SACCngrok`、`serverngrok` 與 `src/demo/settings.py` 的 `CSRF_TRUSTED_ORIGINS`，執行前請改成自己的網址。
- SA_CC 的 API Token 從環境變數 `SA_CC_TOKEN` 讀取，執行前請先設定（例如 `export SA_CC_TOKEN=<你的 Token>`），沒有設定時登入頁、會員頁與排行榜會出錯。
- ngrok 請至 [ngrok 官網](https://ngrok.com/download) 下載，再執行 `ngrok http 8000`。
- 商品、階級等資料請由 Django Admin（`/admin/`，先執行 `python manage.py createsuperuser`）新增，圖片欄位填 `src/static/img/` 內的檔名。
- 階級（`rankinfo`）的名稱必須剛好是「環保黃金鬥士」「環保白金鬥士」「環保鑽石鬥士」「環保大師」，會員頁與排行榜依這四個名稱查詢，缺少或名稱不同會出錯。
- `src/demo/settings.py` 是開發用設定：`SECRET_KEY` 會先讀環境變數 `DJANGO_SECRET_KEY`，沒有設定才用內建的開發用值。部署到正式環境時要設定 `DJANGO_SECRET_KEY`，並把 `DEBUG` 改成 `False`、`ALLOWED_HOSTS` 改成實際的網域。
