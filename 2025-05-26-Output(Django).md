### Djangoテキスト② 章ごとの要約と解説（コード例・躓きやすいポイント付き）

---

## 第1章: テンプレートの応用

### 概要

* Djangoテンプレートで使用されるフィルタ（`|`で連結）やテンプレートタグ（条件分岐・ループ）が紹介される。
* ベーステンプレート（親）を作成し、各画面（子テンプレート）に継承させることで共通部分の再利用が可能になる。
* エラー用テンプレート（403, 404, 500）も指定場所に設置するだけで有効になる。

### 例

```html
<!-- base.html -->
<!DOCTYPE html>
<html>
<head>{% block head %}{% endblock %}</head>
<body>
  {% block content %}{% endblock %}
</body>
</html>

<!-- top.html -->
{% extends "base.html" %}
{% block content %}
  <h1>トップページ</h1>
{% endblock %}
```

### 躓きやすいポイント

* `extends` タグを使う際のパスが間違っているとテンプレートが読み込めない。
* フィルタのチェーン順序や引数指定ミス。

---

## 第2章: モデルフォーム

### 概要

* `ModelForm`を利用することでモデルに紐づいたフォームを簡単に作成でき、フォーム、モデル、DBレベルでバリデーション可能。

### コード例

```python
# forms.py
class EmployeeCreateForm(forms.ModelForm):
    class Meta:
        model = Employee
        fields = ['name', 'email', 'birthday']
```

```python
# views.py
if request.method == "POST":
    form = EmployeeCreateForm(request.POST)
    if form.is_valid():
        form.save()
```

### 躓きやすいポイント

* `blank=True`, `null=True` の使い分け。
* フィールド追加忘れや、DBのunique制約との不整合。

---

## 第3章: 汎用ビュー（Generic Views）

### 概要

* `ListView`, `DetailView`, `CreateView`, `UpdateView`, `DeleteView`などを使って、最小限のコードでCRUDを実装。

### コード例

```python
# views.py
class DepartmentListView(ListView):
    model = Department

class DepartmentCreateView(CreateView):
    model = Department
    fields = ['name']
    success_url = reverse_lazy('department_list')
```

### 躓きやすいポイント

* デフォルトテンプレート名（例: `department_list.html`）の命名規則。
* URLconfで`<int:pk>`指定がないと`DetailView`などが機能しない。

---

## 第4章: 認証機能

### 概要

* Djangoの`auth`アプリケーションを活用してログイン・ログアウトを実現。
* サインアップは`CreateView + UserCreationForm`で自作が必要。

### コード例

```python
# views.py（サインアップ）
class SignUpView(CreateView):
    form_class = UserCreationForm
    template_name = 'accounts/signup.html'
    success_url = reverse_lazy('login')
```

```html
<!-- login.html -->
{% if user.is_authenticated %}
  ようこそ、{{ user.username }}さん
{% else %}
  <a href="{% url 'login' %}">ログイン</a>
{% endif %}
```

### 躓きやすいポイント

* `is_authenticated`の判定。
* `settings.py`の`LOGIN_REDIRECT_URL`やテンプレートパス未設定。

---

## 第5章: ロギングとフラッシュメッセージ

### 概要

* Djangoの`logging`設定をカスタマイズしてアプリの動作ログを出力。
* `messages`フレームワークを使って1回限りの通知メッセージを表示。

### コード例

```python
# ロギング設定（settings.py）
LOGGING = {
    'version': 1,
    'disable_existing_loggers': False,
    'handlers': {
        'console': {
            'class': 'logging.StreamHandler',
        },
    },
    'root': {
        'handlers': ['console'],
        'level': 'INFO',
    },
}
```

```python
# フラッシュメッセージ
messages.success(request, '登録が完了しました')
```

### 躓きやすいポイント

* ログが出力されない → `DEBUG = True`か確認。
* メッセージ出力後のリダイレクト忘れ。

---