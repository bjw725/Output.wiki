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
    <link rel=“stylesheet” href=“{% static ‘numapp/style.css’ %}“>
  </head>
  <body>
    <form action=“/numapp/printMsg/” method=“post”>
      {% csrf_token %}
      <input type=“text” name=“num”>
      <input type=“submit” value=“送信“>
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
