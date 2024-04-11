1の続きから
index.htmlの中身の編集とabout.htmlの作成

django_website/website/templates/index.html
```
<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>index.htmlですt</title>
</head>
<body>
    <h1>index.htmlです</h1>
</body>
</html>
```
django_website/website/templates/about.html
```
<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>about.htmlです</title>
</head>
<body>
    <h1>about.htmlです</h1>
</body>
</html>
```

views.pyにabout.htmlを追加
```
from django.views.generic import TemplateView

class IndexView(TemplateView):
    template_name = "index.html"

+ class AboutView(TemplateView):
+    template_name = "about.html"
```


