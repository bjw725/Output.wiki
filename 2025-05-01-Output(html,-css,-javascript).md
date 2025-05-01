# Webテクノロジー入門研修 (2025/05/01)

### 第1章 インターネットとWeb

インターネットの仕組み、ISP（プロバイダ）の役割、DNSの機能、URLやドメインの構造について学習。Webサイトへアクセスする基本的な流れ（ブラウザ→URL入力→DNS解決→HTTP通信）を理解した。

### 第2章 HTMLの基礎

HTMLの基本文法、構造（DOCTYPE宣言、headタグ、bodyタグ）、および主要タグ（p、h1〜h6、img、a、table、form、inputなど）を学習。HTMLがWebページの土台であり、構造を記述する言語であることを理解した。

### 第3章 CSSの基礎

CSSの書き方（インライン/内部/外部スタイルシート）、基本構文（セレクタ、プロパティ、値）、レイアウト制御（margin/padding/border）、文字装飾や背景色の指定など、Webページの見た目を整えるためのスタイル指定を学んだ。

### 第4章 レスポンシブWebデザイン

viewportタグ、メディアクエリの使い方、BootstrapなどのCSSフレームワークについて学び、画面サイズに応じてレイアウトを切り替えるレスポンシブデザインの基礎を習得した。

### コマンド/タグ/構文集

【HTML】基本構造とタグ例
```
<!DOCTYPE html>
<html>
  <head>
    <meta charset="UTF-8">
    <title>サンプル</title>
  </head>
  <body>
    <h1>見出し</h1>
    <p>これは段落です。</p>
    <a href="https://example.com">リンク</a>
    <img src="image.jpg" alt="画像" width="100" height="100">
  </body>
</html>
```

【CSS】スタイル指定の基本
```
/* 外部CSSの例 */
body {
  background-color: #f0f0f0;
  font-family: sans-serif;
}

h1 {
  color: red;
  text-align: center;
}

p {
  color: green;
  font-size: 14px;
  padding: 10px;
}
```
【JAVASCRIPT】入力された値を取得・表示
```
<!DOCTYPE html>
<html>
  <body>
    <input type="text" id="name" placeholder="名前を入力してください">
    <button onclick="greet()">挨拶</button>
    <p id="message"></p>

    <script>
      function greet() {
        let name = document.getElementById("name").value;
        document.getElementById("message").innerHTML = "こんにちは、" + name + "さん！";
      }
    </script>
  </body>
</html>
```