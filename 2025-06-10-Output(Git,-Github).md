## Chapter 1: Git概要

* Gitは無料のバージョン管理システム
* 変更履歴(コミット) をスナップショットとして保存
* コミットの場所をリポジトリと呼ぶ
* Gitの基本組織:

  * Working Directory
  * Staging Area
  * Repository
* ブランチ(分岐)を利用することで並行作業が可能

```
# Git 初期化
$ git init
```

## Chapter 2: GitHub概要

* Gitを基盤としたコード共有プラットフォーム
* リモートリポジトリ: GitHub上のリポジトリ
* プライベート/パブリックリポジトリの区別
* Push, Pull, Cloneなどの各種操作の意味

```
# GitHub上のリポジトリをローカルに複製
$ git clone https://github.com/ユーザー名/リポジトリ名.git
```

## Chapter 3: Gitの準備

* Gitのインストールと確認
* VSCodeのターミナル上でgitコマンドを実行
* ユーザ名/メールアドレスの設定

```
$ git config --global user.name "Your Name"
$ git config --global user.email "your.email@example.com"
```

## Chapter 4: Git基本コマンド

* git add: 変更をステージする
* git commit: コミットを作成
* git log: コミット履歴を確認
* git status: 現在状態を表示

```
$ git add .
$ git commit -m "初回コミット"
$ git log
$ git status
```

## Chapter 5: 変更の取り消し

* git restore: ステージ前までやワーキングディレクトリの変更を戻す
* git reset: コミット自体を削除
* git revert: コミットを打ち消す方法

```
$ git restore ファイル名
$ git reset --hard HEAD^     # 1つ前のコミットに戻す
$ git revert <commitID>      # 指定のコミットを打ち消す新しいコミットを作る
```

## Chapter 6: ブランチ

* git branch: ブランチ一覧
* git checkout: ブランチ切り替え
* git merge: ブランチを統合
* コンフリクト発生時の解決方法

```
$ git branch feature-branch
$ git checkout feature-branch
$ git merge main
```

## Chapter 7: GitHubの機能

* Issue: 課題管理
* Pull Request: ソースコードの受け入れ要請
* チーム開発を支援する構築

```
# GitHub上で行う操作が中心。PRはWeb UIから作成することが多い
```

## Chapter 8: GitHubの準備

* GitHubアカウントの作成
* SSH認証の設定
* 公開鍵をGitHubに登録

```
$ ssh-keygen -t rsa -b 4096 -C "your.email@example.com"
# id_rsa.pub の内容を GitHub に登録
```

## Chapter 9: GitHub操作

* git clone: リモートリポジトリをコピー
* git push: ローカルの変更をアップロード
* git fetch: 変更取得(反映はされない)
* git pull: 取得して反映(マージまで自動)
* コンフリクト発生時の解決方法

```
$ git clone git@github.com:user/repo.git
$ git add .
$ git commit -m "更新"
$ git push origin main

$ git fetch
$ git pull

# コンフリクト発生時:
$ git stash             # 変更を一時保存
$ git merge branchname  # 統合
$ git stash pop         # 一時保存の変更を適用
$ git push -f           # 強制上書き（注意して使用）
```
