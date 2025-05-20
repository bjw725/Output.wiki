# PythonDB,Django 要約

##  PythonDBプログラム
### 第4章：モデルとマイグレーション
	•	モデルは models.py に定義し、DjangoのORMでDBと連携。
	•	makemigrations と migrate コマンドでテーブル作成。
	•	objects.all(), objects.get(), objects.filter() でレコード操作。
### 第5章：ルーティング（応用）
	•	re_path() による正規表現ルーティング、name 引数によるURLの逆引きが可能。
	•	404エラーなどのハンドリング方法やテンプレートのカスタマイズ例も紹介。
### 第6章：クラスベースビュー
	•	クラスベースビュー（CBV）では as_view() を使いビューとして扱う。
	•	TemplateView, View を継承し、get() や post() を定義。
### 第7章：フォームとバリデーション
	•	forms.py に Form クラスを作成。
	•	clean_<field>() や clean() メソッドで独自バリデーション実装。
	•	テンプレートでは {{ form }} や form.as_table で表示可能。

### 第8章：Webアプリの脆弱性と対策
	•	XSS、SQLインジェクション、CSRF攻撃などの概要とDjangoでの防止策を紹介。

## Django
### 第1章：Django概要とプロジェクト構成
	•	DjangoはPython製のWebフレームワークで、「MTV（Model, Template, View）」アーキテクチャを採用。
	•	短時間で高品質なWebアプリ開発が可能で、Instagramや日経電子版などでも使用実績あり。
	•	プロジェクトの作成は django-admin コマンドで行い、仮想環境構築・Djangoインストールも推奨。
	•	config/settings.py では、ホスト・言語・タイムゾーン・データベース接続情報などを設定。
### 第2章：アプリケーションとビュー
	•	Djangoではプロジェクトの中に複数のアプリを作成可能。
	•	アプリ登録は INSTALLED_APPS に追加。
	•	ビューはリクエストを処理する関数で、render() を使ってテンプレートを表示。
	•	URLルーティングは urls.py に path() 関数で定義し、ビューと対応付ける。
### 第3章：テンプレートと静的ファイル
	•	テンプレートは templates/アプリ名/ファイル.html に配置。
	•	{{ 変数 }} でビューから渡された値を表示。{% %} で制御構文（if, forなど）を使う。
	•	静的ファイル（CSS, JSなど）は static/アプリ名/ に配置し、テンプレート内で {% load static %} を使用。
	•	GET/POST リクエストの違いや、リクエストパラメータの取得方法も説明。