# PythonDB,Django 要約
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
