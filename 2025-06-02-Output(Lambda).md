# Lambda 練習 Django編 概要

## 第7章: Zappa による Django アプリの Lambda へのデプロイ手順

### 前提条件

* Python 3.7 以降
* AWS CLI 設定済（`aws configure`）
* IAM ユーザーがアクセスキーを保有

### デプロイ手順

1. **仮想環境作成**

```bash
python -m venv env
source env/bin/activate  # Windows: env\Scripts\activate
```

2. **Django / Zappa / AWS CLI をインストール**

```bash
pip install django zappa awscli
```

3. **Django プロジェクト作成・動作確認**

```bash
django-admin startproject mysite
cd mysite
python manage.py runserver
```

4. **Zappa 初期化**

```bash
zappa init
```

→ 質問に答えていくと `zappa_settings.json` が生成される

5. **ALLOWED\_HOSTS を設定**（settings.py）

```python
ALLOWED_HOSTS = ['*']
```

6. **マイグレーション実行**（DBを使用する場合）

```bash
python manage.py migrate
```

7. **初回デプロイ**

```bash
zappa deploy dev
```

→ 成功すると API Gateway のエンドポイントURLが表示される

8. **アプリ更新時の再デプロイ**

```bash
zappa update dev
```

9. **アプリ削除（Lambda / API Gateway / S3）**

```bash
zappa undeploy dev
```

### 注意点・トラブル対処

* `zappa_settings.json` 内のリージョンが `ap-northeast-1` であることを確認
* CloudWatch Logs で `zappa tail dev` によりログ追跡可能

---

## 第8章: 総合演習（初級編）翻訳API構築

### 概要

Amazon Translateを使って、入力テキストを英語へ翻訳するWeb APIをLambda + API Gatewayで実装。履歴はDynamoDBに記録される。

### フロー

1. API Gateway が `GET /translate?input_text=こんにちは` を受信
2. Lambda が Amazon Translate を呼び出し、翻訳
3. 結果を API Gateway 経由で返却
4. 翻訳履歴を DynamoDB「translate-history」テーブルに保存

### 必須構成

* Lambda 関数：`translate-function`
* IAMロール：TranslateFullAccess, DynamoDBFullAccess
* DynamoDB テーブル：translate-history（パーティションキー：timestamp）

### つまずきポイント

* API Gateway にクエリパラメータ設定が無いと Lambda が値を受け取れない
* IAM権限が不足していると Translate や DynamoDB 操作が失敗する
* Base64エンコードされたままログに表示され、読めなくなる

---

## 第9章: 総合演習（実践編）ユーザー登録システム構築

### 概要

ユーザーが登録フォームから情報を入力し、限定コンテンツの署名付きURLをメールで受け取れるシステムを構築。

### フロー概要

1. フォーム入力（氏名・メール）→ API Gateway 経由で Lambda に送信
2. Lambda が DynamoDB に情報登録（user テーブル）
3. sequence テーブルで ID を採番
4. S3 に格納された特典PDFへ署名付きURLを発行
5. SESを使ってメールでURLを送信

### 使用技術・サービス

* S3（静的ウェブサイトホスティング、署名付きURL）
* API Gateway + Lambda（フォームデータ受信）
* DynamoDB（user, sequence）
* Amazon SES（メール送信）

### つまずきポイント

* SESはサンドボックス状態では検証済みのメールしか送信できない
* S3の署名付きURL生成には環境変数（SAVEBUCKET）の設定が必要
* DynamoDB テーブルに「user」「sequence」が正しく作成されていないとID採番に失敗する
* sequenceの値は Decimal型で保存が必要
