## virtualenvのインストール

```
pip install virtualenv
```

## 仮想環境構築
```
virtualenv myproject
```
### 仮想環境に移動
```
cd myproject
```

## 仮想環境に入る

### mac
```
source Scripts/activate
```
## ubuntu
```
source bin/activate
```

### windows

```
Scripts\activate
```

## Djangoのインストール

```
pip install django
```

## プロジェクトの作成
```
django-admin startproject my_project
```
### 作ったmy_project(プロジェクト)に移動
```
cd my_project
```
## アプリケーションの作成
```
python manage.py startapp my_app
```
## サーバーの起動
```
python manage.py runserver
```

## setting.pyにアプリを追加
`my-project\my_project\my_project\settings.py`
33行目付近
```
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
  +  "my_app" //ここに作成したアプリケーションを追加
]
```
### 言語の変更
107行目付近
```
- LANGUAGE_CODE = 'en-us'
+ LANGUAGE_CODE = 'ja'
```
### タイムゾーンの変更
109行目付近
```
- TIME_ZONE = 'UTC'
+ TIME_ZONE = 'Asia/Tokyo'
```






