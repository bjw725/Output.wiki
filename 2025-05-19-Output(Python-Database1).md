# PythonDBプログラム 要約

## 第1章：Python による MySQL プログラム

### 環境準備

* Python3.7.9 のインストール（PATH設定を含む）
* MySQL 8.0.20 のインストール（Developer Default）
* 環境変数の設定（MySQL bin ディレクトリ）
* VSCode で仮想環境の作成（venv）
* VSCode 拡張機能で MySQL ツール接続確認

### 1.1 MySQL 接続プログラム

* `mysql.connector` を使って DB 接続
* `**config` で辞書の内容を展開（アンパック代入）
* try-except-else構文で例外処理

```python
import mysql.connector
config = {
    "host": "localhost",
    "user": "root",
    "password": "password"
}
try:
    conn = mysql.connector.connect(**config)
    print("Connection successful")
except:
    print("Connection failed")
```

**躓きやすいポイント**

* MySQLが起動していないと `connect()` 時に接続エラーになる。
* データベース名を指定して接続する場合、事前に `CREATE DATABASE` で作成しておかないと `Unknown database` エラーになる。

### 1.2 データベース作成

* `DROP DATABASE IF EXISTS sampledb`
* `CREATE DATABASE sampledb`
* `SHOW DATABASES` で確認
* カーソルから `fetchall()` で取得し、ループで出力

```python
cursor.execute("SHOW DATABASES")
for db in cursor.fetchall():
    print(db)
```

### 1.3 テーブル作成とデータ入力

* `memberlist` テーブルを作成
* INSERT 文で4件のデータを追加
* `SELECT * FROM memberlist` で確認
* 改良版では SQL 文をまとめて投入 + CSV からデータ読み込み
* `executemany()` を使用

```python
cursor.execute("""
CREATE TABLE memberlist (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name CHAR(20),
    gender CHAR(10),
    age INT
)""")
cursor.executemany("INSERT INTO memberlist (name, gender, age) VALUES (%s, %s, %s)",
                   [("Yamada", "Male", 28), ("Sato", "Female", 25)])
```

### 1.4 簡単な問い合わせ

* WHERE 句と ORDER BY 句を用いた SELECT 文を実行
* 年齢25歳以下の女性抽出 / 年齢順ソート

```python
cursor.execute("SELECT * FROM memberlist WHERE age <= 25 AND gender = 'Female' ORDER BY age")
for row in cursor.fetchall():
    print(row)
```

---

## 第2章：データベース設計の応用例

### 請求書モデルの設計

* 顧客が商品を注文 → ER図で関係性をモデル化
* 顧客・商品・受注の3つのエンティティ

### 概念設計と論理設計

* 顧客情報：顧客ID, 郵便番号, 住所, 電話番号, 顧客名
* 商品情報：商品ID, 商品名, 単価
* 受注情報：注文ID, 注文日, 顧客ID, 商品ID, 数量, 発送日

### テーブル定義書作成

* データ型や主キーを含む設計文書を明記

### SQL による実現（例題2.1）

* データベース `ecsiteinvoicedb` の作成
* `customer`, `goods`, `request` の3テーブルを作成し、データ投入
* `SELECT *` による全件表示

```sql
CREATE TABLE customer (
    id CHAR(4) PRIMARY KEY,
    name CHAR(20),
    address CHAR(60)
);

INSERT INTO customer VALUES ('C001', 'Tanaka', 'Tokyo');
SELECT * FROM customer;
```

### Python によるSQL実行（例題2.2）

* SQLファイルから読み込み
* `SELECT`, `SHOW` に対して `fetchall()` で出力

```python
with open("ecsite.sql", "r", encoding="utf-8") as f:
    for line in f:
        cursor.execute(line.strip())
        if line.startswith("SELECT"):
            for row in cursor.fetchall():
                print(row)
```

---

## 第3章：MongoDB の基礎

### NoSQLとMongoDBの違い

* NoSQLは非リレーショナル（スキーマレス、JSONベース）
* 高速な書き込み、拡張性、分散性が強み

### MongoDB の3層構造

* データベース → コレクション → ドキュメント
* JSON形式でデータ保存

### Mongoシェル操作

* `show dbs`, `use`, `db.createCollection()`, `db.collection.insert()`, `db.collection.drop()`
* ドキュメントの表示、更新、削除（`find()`, `update()`, `remove()`）

```javascript
use mydb
db.createCollection("books")
db.books.insert({title: "MongoDB Guide", price: 1200})
db.books.find()
```

**躓きやすいポイント**

* MongoDBの操作に使うコマンドはすべて小文字である必要がある。
* `insert()` では重複したキー（例：`_id`）を入れようとするとエラーになる。

### 検索演算子

* `{フィールド: 値}` 形式、`$gt`, `$lt`, `$and`, `$or`, `$ne` などによる条件指定
* フィールド指定による表示制御（`{field: 1/0}`）

```javascript
db.books.find({price: {$gt: 1000}}, {title: 1})
```

---