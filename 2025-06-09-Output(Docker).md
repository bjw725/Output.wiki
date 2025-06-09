
</html>
</body>
<!--StartFragment--><html><head></head><body><h3>Chapter 1: Docker概要</h3>
<body>
<html>
<h4>▶ Dockerとは</h4>
<ul>
<li>
<p>コンテナの作成、管理を行うためのソフトウェア</p>
</li>
<li>
<p>コンテナ: アプリの実行環境を分離して保持</p>
</li>
</ul>
<h4>▶ サーバー仮想化の問題点</h4>
<ul>
<li>
<p>各仮想マシンに個別OSのインストールが必要</p>
</li>
<li>
<p>起動時間やリソース消費が大きい</p>
</li>
</ul>
<h4>▶ コンテナのメリット</h4>
<ul>
<li>
<p>起動が高速 / リソース利用効率向上</p>
</li>
<li>
<p>開発現場の一調性を保てる</p>
</li>
<li>
<p>Immutable Infrastructure の実現</p>
</li>
</ul>
<h4>▶ Dockerの構成要素</h4>
<ul>
<li>
<p>Dockerサーバー (コンテナを管理)</p>
</li>
<li>
<p>Dockerクライアント (指示を送る)</p>
</li>
<li>
<p>Docker Engine / Docker Host / Docker イメージ / レジストリ</p>
</li>
</ul>

<hr>
<h3>Chapter 2: コンテナ・イメージの作成と管理</h3>
<h4>▶ レジストリ / リポジトリ / イメージ</h4>
<ul>
<li>
<p>レジストリ: イメージの保管元 (DockerHub など)</p>
</li>
<li>
<p>リポジトリ: 特定アプリやOSのイメージを組織</p>
</li>
<li>
<p>イメージ: コンテナの元データ</p>
</li>
</ul>
<h4>▶ DockerHub とは</h4>
<ul>
<li>
<p>Docker社が運営する公式レジストリ</p>
</li>
<li>
<p>個人アカウントを作成すれば自作イメージの保管も可</p>
</li>
</ul>
<h4>▶ コマンド例</h4>
<pre><code class="language-bash"># イメージ検索
$ docker search centos
# イメージのダウンロード
$ docker image pull centos:7
# ローカルのイメージ一覧
$ docker image ls
# コンテナ作成
$ docker container run -it --name mycentos centos:7 /bin/bash
</code></pre>
<h4>▶ 躓きやすいポイント</h4>
<ul>
<li>
<p>レジストリ、リポジトリ、イメージの区別</p>
</li>
<li>
<p>イメージを保管するタグの使い方 (latestは最新以外の報告も)</p>
</li>
</ul>
<hr>
<h3>Chapter 3: Dockerfile</h3>
<h4>▶ Dockerfileとは</h4>
<ul>
<li>
<p>イメージ作成の自動化スクリプト</p>
</li>
<li>
<p>docker image build コマンドで作成</p>
</li>
</ul>
<h4>▶ Dockerfile 例</h4>
<pre>
<code class="language-Dockerfile"># 基本イメージ
FROM almalinux:8
# 情報を追加
LABEL maintainer="you@example.com"
# 中で実行されるコマンド
RUN dnf install -y httpd
# ポートを通知
EXPOSE 80
# 起動時に実行されるコマンド
CMD ["/usr/sbin/httpd", "-D", "FOREGROUND"]
</code>
</pre>
<h4>▶ 主要なDockerfile命令</h4>

命令 | 内容
-- | --
FROM | 基本イメージ指定
LABEL | メタデータ追加
RUN | イメージ作成時の命令
CMD | コンテナ起動時命令
ENTRYPOINT | 定定の命令起動
EXPOSE | ポート通知


<h4>▶ 躓きやすいポイント</h4>
<ul>
<li>
<p>CMD は build 時には実行されず、コンテナ起動時に実行</p>
</li>
<li>
<p>ENTRYPOINT と CMD の使い分け</p>
</li>
<li>
<p>Dockerfile はスペルミストーリーとして使うこと</p>
</li>
</ul>
<hr>

