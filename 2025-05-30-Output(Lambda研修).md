# Lambda研修(2025/05/30)

## 1. Lambdaとは

AWS Lambdaは、サーバーを意識せずにコードを実行できるFaaS（Function as a Service）のサービスです。
主な特徴：

* サーバー管理不要（インフラ管理をAWSが代行）
* イベント駆動型（API、S3、DynamoDBなどのイベントに反応）
* 必要なときに自動実行（スケーラブル）
* 小さな単機能処理に最適

### 躓きやすいポイント：

* Lambdaは長時間処理や状態を持つアプリには不向き。
* タイムアウト（デフォルト3秒、最大15分）を超えると強制終了。

---

## 2. Lambda関数を作ってみよう

Lambda関数は数行のコードから作成でき、Python, Node.js, Javaなど複数言語に対応しています。

作成手順：

1. AWS管理コンソールで「Lambda」選択
2. 「関数の作成」ボタンを押す
3. ランタイムと関数名を選択し作成
4. コンソール上で直接コードを書いて保存・テスト可能

例：Pythonの関数

```python
import json

def lambda_handler(event, context):
    return {
        'statusCode': 200,
        'body': json.dumps('Hello from Lambda!')
    }
```

### 躓きやすいポイント：

* handler（エントリーポイント）の指定ミス（例：`lambda_function.lambda_handler`）
* 実行ロールの設定が不十分だとリソースアクセスに失敗する

---

## 3. 実行環境とイベント

Lambdaはさまざまなイベントをトリガーとして実行されます。イベントには以下が含まれます：

* S3のファイルアップロード
* DynamoDBのデータ更新
* CloudWatchのスケジュール（cron）
* API Gateway からのリクエスト

Lambdaのコードは、**event** と **context** という2つの引数をとります。

* `event`: 実行トリガーに関する情報（APIリクエスト、ファイル情報など）
* `context`: 実行環境に関する情報（メモリ、タイムアウト時間など）

### 躓きやすいポイント：

* eventオブジェクトの中身はトリガーの種類によって構造が異なるため、事前に確認が必要
* contextは使わない場合も多いが、活用すればログやトレースに役立つ

---

## 4. API Gatewayとの連携

API Gatewayは、HTTPリクエストをLambda関数に渡すためのゲートウェイです。

連携手順：

1. API GatewayでREST APIを作成
2. 新しいメソッド（GET/POST）を作成し、統合タイプにLambda関数を指定
3. デプロイしてURLを取得
4. そのURLにアクセスするとLambdaが起動

例：リクエストに応じた応答

```python
def lambda_handler(event, context):
    name = event['queryStringParameters']['name']
    return {
        'statusCode': 200,
        'body': f'Hello, {name}'
    }
```

### 躓きやすいポイント：

* CORS設定を忘れるとフロントエンドと連携できない
* API Gatewayのデプロイを忘れるとURLに反映されない

---

## 5. DynamoDB

DynamoDBはAWSのNoSQLデータベースです。Lambdaから直接操作が可能です。

操作には `boto3` ライブラリを使用します。

例：アイテムの追加

```python
import boto3

dynamodb = boto3.resource('dynamodb')
table = dynamodb.Table('MyTable')

def lambda_handler(event, context):
    table.put_item(
        Item={
            'id': '001',
            'name': 'Sample Item'
        }
    )
    return {'statusCode': 200, 'body': 'Item added'}
```

### 躓きやすいポイント：

* IAMロールにDynamoDBアクセス権限を忘れず付与（`dynamodb:PutItem`, `dynamodb:GetItem` など）
* テーブル名やキーのミスに注意（テーブルが存在しない、キーが違うなど）
