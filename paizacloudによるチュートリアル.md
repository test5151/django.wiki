[Pythonでウェブサービスを作ろう！ 初心者向けdjangoチュートリアル #1](https://youtu.be/nS41IkL13QE?si=8s9TZJjHZiECsgoZ)

[paizacloud開発環境](https://paiza.cloud/ja/)
## Djangoプロジェクトの初めかた
![tempsnip](https://github.com/test5151/django/assets/125321818/5e58538d-1434-4294-95ac-99edb03a061f)
### django_websiteというプロジェクトを作成
```
django-admin startproject django_website
```
### プロジェクトに移動
```
 cd django_website
```
### プロジェクトを起動
```
python manage.py runserver
```
django_website/django_website/settings.py
28行目付近
```
- ALLOWED_HOSTS = [""]
+ ALLOWED_HOSTS = ["*"]
```
以上でdjangoの初期ページが表示
## アプリの追加
![pai11](https://github.com/test5151/django/assets/125321818/8c37161a-b910-4e0f-9ed4-071ec69e25ef)

## アプリの作成
```
python manage.py startapp website
```
### 作成したらsetting.pyに必ずアプリを追加する
33行目付近
```
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
+    'website',
]
```
## WEBページの追加
![page](https://github.com/test5151/django/assets/125321818/879fe595-d281-4bf8-92e1-bc235f7ee094)

### templatesフォルダの作成
django_website/website/templates
### index.htmlの作成
django_website/website/templates/index.html
```
<h1>Hello Django</h1>
```
### views.pyにビューを追加
django_website/website/views.py

`TemplateView`
この場合はクラスを定義 class
`HttpResponse`
この場合は関数を定義　def
二つの異なる方法があるがここではTemplateViewを利用する

```
from django.views.generic import TemplateView

class IndexView(TemplateView): 
    template_name = "index.html"
```
## url.pyでビューとURLを結びつける
urls.pyを作成
django_website/website/urls.py

`from .views import IndexViews　//同じ階層の viewsのIndexViewsをimport 同じ階層なのでviewsを.viewsとするのがポイント`

```
from django.urls import path

from .views import IndexView
urlpatterns = [
    path("", IndexView.as_view()),
]
```
## プロジェクトにアプリのurls.pyをインクルード
django_website/django_website/urls.py
**注意　アプリではなくプロジェクトのurl.py**
```
from django.contrib import admin
- from django.urls import path
+ from django.urls import include,path

urlpatterns = [
    path('admin/', admin.site.urls),
 +  path("", include("website.urls")),
]
```







