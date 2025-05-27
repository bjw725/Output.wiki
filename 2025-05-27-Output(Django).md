### Djangoテキスト②

## 第6章: Userモデルの拡張

### 概要

* Django組み込みのUserモデルと、カスタムモデル（Employee）を`OneToOneField`で紐づける。

### コード例

```python
# models.py
class Employee(models.Model):
    user = models.OneToOneField(User, on_delete=models.CASCADE)
    name = models.CharField(max_length=30)
```

### 躓きやすいポイント

* `OneToOneField`の設定ミス。
* `auth_user`との整合性がとれていない。

---

## 第7章: 汎用ビューのカスタマイズ & ページネーション

### 概要

* `ListView`の`paginate_by`でページ分割。
* クラス変数・メソッドをオーバーライドして機能拡張。

### コード例

```python
class CommunityListView(ListView):
    model = Community
    paginate_by = 5
```

```html
<!-- pagination部分 -->
{% if page_obj.has_previous %}
<a href="?page={{ page_obj.previous_page_number }}">&laquo; Prev</a>
{% endif %}

<span>Page {{ page_obj.number }} of {{ page_obj.paginator.num_pages }}</span>

{% if page_obj.has_next %}
<a href="?page={{ page_obj.next_page_number }}">Next &raquo;</a>
{% endif %}
```

### 躓きやすいポイント

* `page_obj`の使い方が曖昧。
* URLに`?page=2`などのクエリパラメータがないと動作しない。

---

## 第8章: ユニットテスト

### 概要

* `django.test.TestCase`を継承してビューやモデルの動作検証。
* `test`コマンドでテスト実行 → 自動で`test_`付きDBが作成される。

### コード例

```python
class DepartmentTests(TestCase):
    def test_create_department_success(self):
        response = self.client.post(reverse('department_create'), {'name': '営業'})
        self.assertRedirects(response, reverse('department_list'))
        self.assertEqual(Department.objects.count(), 1)
```

### 躓きやすいポイント

* モデル変更後のマイグレーション忘れ。
* テスト用DBが残ってしまっている場合、削除して再実行。

---

## 第9章: DjangoAdmin & Shell

### 概要

* `createsuperuser`で管理者を作成し、`admin.site.register()`でモデルを管理画面に追加。
* Django Shellでデータベースへ直接操作。

### コード例

```bash
python manage.py createsuperuser
```

```python
# admin.py
from django.contrib import admin
from .models import Employee
admin.site.register(Employee)
```

### 躓きやすいポイント

* `admin.py`で登録忘れ → 管理画面にモデルが表示されない。
* shellでのインポートミス。

---
