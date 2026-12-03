# 臺灣碳治郎

[![HTML](https://img.shields.io/badge/HTML-5-E34F26)](https://developer.mozilla.org/docs/Web/HTML)
[![CSS](https://img.shields.io/badge/CSS-3-1572B6)](https://developer.mozilla.org/docs/Web/CSS)
[![Python](https://img.shields.io/badge/Python-3-3776AB)](https://www.python.org/)
[![Django](https://img.shields.io/badge/Django-Framework-092E20)](https://www.djangoproject.com/)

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

```bash
pip install -r requirements.txt
cd src
python manage.py migrate
python manage.py runserver
```

- 登入頁（`/`）會向 SA_CC 客戶中心取得 LINE 登入網址；SA_CC 與本系統當時都透過 ngrok 對外，網址寫在 `src/myapp/views.py` 的 `SACCngrok`、`serverngrok` 與 `src/demo/settings.py` 的 `CSRF_TRUSTED_ORIGINS`。這些 ngrok 網址已失效，需自行架設 SA_CC 並更新網址後才能登入。
- ngrok 執行檔不放在專案內，請至 [ngrok 官網](https://ngrok.com/download) 下載後執行 `ngrok http 8000`。
- 商品、階級等資料需透過 Django Admin（`/admin/`，先執行 `python manage.py createsuperuser`）自行新增；圖片欄位填 `src/static/img/` 內的檔名。
