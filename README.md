# django-url-shortener-silk

整合 Django、Django Ninja 與 django-silk 的短網址服務及效能分析練習。

## 專案導覽與使用方式

`mysite/urlshorter/` 提供短網址建立、清單與重新導向，`api.py` 提供 Ninja API，專案路由包含 Silk 分析頁面。

原始碼設定記錄 Django 4.2.16。儲存庫目前沒有鎖定完整相依版本，以下依 import 提供本機準備方式，套件相容性仍需驗證。

```powershell
python -m pip install "Django==4.2.16" django-ninja django-silk
cd mysite
python manage.py migrate
python manage.py runserver
```

進入首頁建立短網址，`/short-urls/` 查看清單，`/silk/` 查看請求分析。專案同時定義 `/api/` 與捕捉短碼的路由，若 API 文件頁面被導向短碼檢索，需檢查 `mysite/urls.py` 的路由順序。

## 既有專案說明

# django_silk_practice

## 文件依據

本文件依公開主分支的目錄、既有文件與可讀取原始碼整理。上述指令與操作流程尚待實際環境驗證。

[GitHub 專案](https://github.com/southdog0311/django-url-shortener-silk)
