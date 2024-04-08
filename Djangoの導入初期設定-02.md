
`my_project\urls.py`
```
from django.contrib import admin
from django.urls import path

urlpatterns = [
    path('admin/', admin.site.urls),
+    path("",frontpage)
]
```
`my_app\views.py`

```
+
def frontpage(request):
    return render(request, "my_project/frontpage.html")
```

`my_app\templates\frontpage.html`






