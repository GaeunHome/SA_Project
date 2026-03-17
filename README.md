# 臺灣碳治郎

[![HTML](https://img.shields.io/badge/HTML-5-E34F26)](https://developer.mozilla.org/docs/Web/HTML)
[![CSS](https://img.shields.io/badge/CSS-3-1572B6)](https://developer.mozilla.org/docs/Web/CSS)
[![Python](https://img.shields.io/badge/Python-3-3776AB)](https://www.python.org/)
[![Django](https://img.shields.io/badge/Django-Framework-092E20)](https://www.djangoproject.com/)

111學年度第1學期 [MI133G]「系統分析與設計」 - 期末專案「台灣碳治郎」

## 團隊成員

| 角色 | 成員 |
|------|------|
| **組長** | 侯文家 |
| **組員** | 劉建昱、黃昱睿、王永宗、王之軍 |

## 技術堆疊

| 類別 | 技術 |
|------|------|
| **前端** | HTML, CSS, JavaScript, Bootstrap |
| **後端** | Python, Django |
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
├── manage.py               # Django 管理指令
├── demo/                   # Django 專案設定
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── myapp/                  # 主要 App
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── views.py
│   └── migrations/
├── templates/              # 模板
├── static/                 # 靜態資源
├── .gitignore
└── README.md
```

## 快速開始

```bash
pip install django djangorestframework
python manage.py migrate
python manage.py runserver
```
