# Djangoテキスト 章ごとの要約

## Chapter 3: テンプレート

### 概要

* HTMLファイルは `templates/アプリ名/` に配置。
* 変数は `{{ 変数名 }}`、制御構文は `{% %}` で記述。
* 静的ファイル（CSS/JS/画像など）は `static/アプリ名/` に配置。

### コード例

```html
<!-- templates/numapp/input_num.html -->
{% load static %}
<html>
  <head>
    <link rel="stylesheet" href="{% static 'numapp/style.css' %}">
  </head>
  <body>
    <form action="/numapp/printMsg/" method="post">
      {% csrf_token %}
      <input type="text" name="num">
      <input type="submit" value="送信">
    </form>
  </body>
</html>
```

### 躓きやすいポイント

* HTMLファイルはアプリ名と一致するサブフォルダを作る必要がある。
* staticファイルの参照には `{% load static %}` を忘れずに。

---

## Chapter 4: モデル

### 概要

* `models.py` にモデルクラスを定義し、`migrate` でDBに反映。
* クラスは `models.Model` を継承。

### コード例

```python
# models.py
from django.db import models

class User(models.Model):
    name = models.CharField(max_length=100)
    email = models.EmailField()
```

```bash
# マイグレーションコマンド
python manage.py makemigrations
python manage.py migrate
```

### 躓きやすいポイント

* モデルを変更したら毎回 `makemigrations` と `migrate` を実行する。
* モデル名の変更などには注意、マイグレーションがエラーになることも。

---

## Chapter 5: CRUD操作

### 概要

* Viewで `objects.all()` などを使い、データの取得・表示・登録・更新・削除を行う。

### コード例

```python
# views.py
from django.shortcuts import render, redirect
from .models import User

# 一覧表示
def user_list(request):
    users = User.objects.all()
    return render(request, 'app/user_list.html', {'users': users})

# 登録
def user_create(request):
    if request.method == 'POST':
        name = request.POST['name']
        email = request.POST['email']
        User.objects.create(name=name, email=email)
        return redirect('user_list')
    return render(request, 'app/user_form.html')
```

### 躓きやすいポイント

* URLconfの登録忘れ。
* テンプレートに指定した変数名とビューで渡す辞書のキーが一致しないとエラー。

---

## Chapter 6: クラスベースビュー

### 概要

* `View` や `TemplateView` などを使ってクラスベースでビューを記述。

### コード例

```python
# views.py
from django.views.generic import View
from django.shortcuts import render

class HelloView(View):
    def get(self, request):
        return render(request, 'hello.html', {'msg': 'こんにちは'})
```

```python
# urls.py
from django.urls import path
from .views import HelloView

urlpatterns = [
    path('hello/', HelloView.as_view(), name='hello'),
]
```

### 躓きやすいポイント

* `as_view()` を付け忘れるとルーティングエラーになる。
* GET/POSTメソッドの切り分けに注意。

---

## Chapter 7: フォーム

### 概要

* Djangoの `forms.Form` を継承し、バリデーション付きの入力フォームを作成。

### コード例

```python
# forms.py
from django import forms

class ContactForm(forms.Form):
    name = forms.CharField(max_length=50)
    email = forms.EmailField()
    message = forms.CharField(widget=forms.Textarea)
```

```python
# views.py
from .forms import ContactForm

def contact(request):
    if request.method == 'POST':
        form = ContactForm(request.POST)
        if form.is_valid():
            # データ処理
            return redirect('thanks')
    else:
        form = ContactForm()
    return render(request, 'contact.html', {'form': form})
```

```html
<!-- contact.html -->
<form method="post">
  {% csrf_token %}
  {{ form.as_p }}
  <button type="submit">送信</button>
</form>
```

### 躓きやすいポイント

* `form.is_valid()` を忘れるとバリデーションがスキップされる。
* CSRFトークンをテンプレートで忘れると403エラーになる。
