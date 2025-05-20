# PythonDB,Django 要約

## PythonDB
### 第4章 MongoDBの概要とインストール

* MongoDBはドキュメント指向のNoSQLデータベース。
* RDBと異なり、テーブルではなくコレクションを使う。
* ドキュメントはJSON形式のデータ。
* インストール方法（ローカル環境またはクラウドAtlasの利用）。

#### 躓きやすい点：

* MongoDB Compassで接続情報（ポート番号、認証）が合っていないと接続不可。

### 第5章 PyMongoによるMongoDB操作

* `pymongo`モジュールの導入：`pip install pymongo`
* データベース・コレクションの作成方法
* データの挿入（`insert_one`, `insert_many`）
* データの検索（`find_one`, `find`）
* データの更新（`update_one`, `update_many`）
* データの削除（`delete_one`, `delete_many`）

#### コード例：ドキュメントの挿入と検索

```python
from pymongo import MongoClient
client = MongoClient("mongodb://localhost:27017/")
db = client["sample_db"]
collection = db["users"]

collection.insert_one({"name": "Taro", "age": 30})
user = collection.find_one({"name": "Taro"})
print(user)
```

#### 躓きやすい点：

* `insert_one`に辞書型以外を渡すとエラー。
* `find()`の戻り値はイテレータで、ループ処理が必要。

---

### 第6章 MongoDBとJSONの関係

* ドキュメント構造はJSON互換。
* ネスト構造のデータ（入れ子のオブジェクト、配列など）も扱える。
* MongoDBはスキーマレスだが、アプリ側で整合性を意識する必要あり。

#### 躓きやすい点：

* JSONとPythonの辞書では型の扱いに微妙な違いがある（例：日付型）。

---

### 第7章 MongoDB Atlasの利用

* クラウド上でMongoDBを利用できる無料サービス
* アカウント作成、クラスターの作成、接続文字列の取得方法
* IPホワイトリスト設定やパスワード管理に注意

#### 躓きやすい点：

* 接続文字列に正しいパスワードやDB名がないと接続エラー。
* アクセス権限の設定ミスで読み書きできない。

---

### 第8章 MongoDBの実践演習

* ユーザー情報を使ったCRUD操作の演習問題
* CLIまたはGUI（MongoDB Compass）による確認
* Pythonコードで複数ドキュメント操作

---

## 躓きやすいポイントまとめ

1. `find()`の結果はリストではなくイテレータである点に注意。
2. MongoDB Atlasでの接続情報ミス（IP制限、ユーザー権限、接続文字列）。
3. JSON形式の整合性をアプリ側で担保する必要がある。
4. `update`時の演算子（例：`$set`, `$inc`）を忘れると意図しない挙動に。

---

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
