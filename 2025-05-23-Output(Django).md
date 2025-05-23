# Djangoテキスト 章ごとの要約

## Chapter 4: モデル

### 概要

* `models.py` にモデルクラスを定義し、`migrate` でDBに反映。
* クラスは `models.Model` を継承。
* モデル間のリレーションも記述可能（OneToOne、ForeignKey、ManyToMany）。

### コード例

```python
# models.py
from django.db import models

class User(models.Model):
    name = models.CharField(max_length=100)
    email = models.EmailField(unique=True)
    age = models.IntegerField(null=True)
```

```bash
# マイグレーションコマンド
python manage.py makemigrations
python manage.py migrate
```

### 躓きやすいポイント

* モデル定義後は毎回 `makemigrations` → `migrate`。
* `unique=True` や `null=True` の指定で予期せぬバリデーションエラーが起こることがある。

---

## Chapter 5: CRUD操作

### 概要

* Viewで `objects.all()` などを使い、データの取得・表示・登録・更新・削除を行う。
* テンプレートと連携して一覧・詳細・作成・編集・削除を実装。

### コード例

```python
# views.py
from django.shortcuts import render, redirect, get_object_or_404
from .models import User

# 一覧表示
def user_list(request):
    users = User.objects.all()
    return render(request, 'app/user_list.html', {'users': users})

# 詳細表示
def user_detail(request, pk):
    user = get_object_or_404(User, pk=pk)
    return render(request, 'app/user_detail.html', {'user': user})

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
* 詳細・編集の際は `get_object_or_404` を使って例外処理を忘れずに。

---

## Chapter 6: クラスベースビュー

### 概要

* 関数ベースよりも再利用性が高く、Djangoのベストプラクティス。
* `View` や `TemplateView`、`ListView`、`DetailView` などの汎用ビューを使うと実装が簡潔になる。

### コード例

```python
# views.py
from django.views.generic import View, TemplateView
from django.shortcuts import render

class HelloView(View):
    def get(self, request):
        return render(request, 'hello.html', {'msg': 'こんにちは'})

class IndexView(TemplateView):
    template_name = 'index.html'

    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['title'] = 'トップページ'
        return context
```

```python
# urls.py
from django.urls import path
from .views import HelloView, IndexView

urlpatterns = [
    path('hello/', HelloView.as_view(), name='hello'),
    path('', IndexView.as_view(), name='index'),
]
```

### 躓きやすいポイント

* `as_view()` を付け忘れると `TypeError` が発生。
* contextの追加には `get_context_data` をオーバーライドする。

---

## Chapter 7: フォーム

### 概要

* `forms.Form` を継承し、HTMLフォームのバリデーションと入力検証が可能。
* 自動型変換、エラーメッセージ表示、テンプレートとの連携が容易。
* バリデーションの拡張として `clean_<field>()` や `clean()` を使用。

### コード例

```python
# forms.py
from django import forms

class ContactForm(forms.Form):
    name = forms.CharField(max_length=50)
    email = forms.EmailField()
    message = forms.CharField(widget=forms.Textarea)

    def clean_name(self):
        data = self.cleaned_data['name']
        if len(data) < 3:
            raise forms.ValidationError('名前は3文字以上で入力してください')
        return data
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
  {{ form.as_table }}
  <button type="submit">送信</button>
</form>
```

### 躓きやすいポイント

* `csrf_token` が無いと送信時に403エラー。
* `form.is_valid()` を通さずにデータ処理を書くとエラーに。
* エラーメッセージのカスタマイズは `forms.ValidationError` を用いて行う。
