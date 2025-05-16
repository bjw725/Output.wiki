# Pythonスクリプト編（Chapter 1～9）
### Chapter 1 Pythonとは何か
	• Pythonは高水準のスクリプト言語で、タスクの自動化に優れる。
	• シェルスクリプトやバッチよりも表現力があり、標準ライブラリが豊富。
	• 「バッテリ同梱」：必要なものが最初から揃っている設計思想。
	• 組み込みライブラリと標準添付ライブラリに分かれており、必要に応じてimportして使用。

### Chapter 2 文字列操作の基本
	• 大文字・小文字変換：upper(), lower(), capitalize(), title()
	• 検索：find(), index(), count(), in演算子などで位置や有無を確認。
	• 書き換え・分割：replace(), split(), join(), strip(), splitlines()
	• 整形：center(), ljust(), rjust(), expandtabs()
	• チェック：isalnum(), isdigit(), isspace() などで文字列の属性を確認。
	• エスケープシーケンス：\n, \t, \\, \' など、特殊な文字の記述。
```
text = " Hello World "
print(text.strip().upper())  # => "HELLO WORLD"
```
### Chapter 3 正規表現ライブラリ
	• reモジュールで正規表現を使用。
	• 書き方は「関数スタイル」と「コンパイルスタイル」の2通り。
	• よく使う関数：match(), search(), findall(), finditer()
	• 文字列操作：split()（分割）、sub()（置換）
	• パターン指定：メタ文字（., *, [] など）、特殊シーケンス（\d, \w など）

```
import re
m = re.search(r'\d+', 'abc123xyz')
print(m.group())  # => "123"
```

### Chapter 4 ファイル操作
	• 読み込み：open(), read(), readline(), readlines()
	• 書き込み：open(..., 'w'), write()
	• 自動クローズ：with open(...) as f: でファイルを安全に扱える。
	• パス処理（os.path）：exists(), isfile(), split(), join(), splitext()
	• ファイル操作：rename(), remove(), chmod(), access()

```
with open('sample.txt', 'r') as f:
    content = f.read()
print(content)
```
### Chapter 5 ディレクトリ操作
	• 作成／削除：os.mkdir(), os.rmdir()
	• 現在位置や移動：getcwd(), chdir(), listdir()
	• パターンマッチ：glob.glob('*.txt')（ワイルドカードで検索）
	• ディレクトリツリー操作（shutil）：
	• コピー：copytree(), copyfile(), copy(), copy2()
	• 削除：rmtree()
	• 移動：move()

```
import os
import glob

os.mkdir('new_dir')
os.chdir('new_dir')
print(os.getcwd())
print(glob.glob('*.txt'))
```
### Chapter 6 モジュールとパッケージ
	• モジュール：Pythonファイル（.py）を他のスクリプトからインポートして再利用可能。
	• インポート方法：
	  1. import module：モジュール全体を読み込む。
	  2. from module import function：特定の関数だけ読み込む。
	• 名前空間の活用：モジュール名.関数名 でアクセス。
	• パッケージ：複数のモジュールをディレクトリ構成でまとめたもの。
	• インポート例：import package.module、from package.module import function
```
import math
print(math.sqrt(16))  # => 4.0

from datetime import date
print(date.today())
```

### Chapter 7 正規表現
	• reモジュールで文字列の複雑なパターンマッチが可能。
	• 主な関数：
	  1. re.match(): 先頭とマッチ
	  2. re.search(): 最初にマッチした箇所
	  3. re.findall(): 全てマッチした結果をリストで返す
	  4. re.finditer(): イテレータで順次マッチを返す
	• 文字列操作：
	  1. re.split()：パターンで分割
	  2. re.sub()：パターン部分を置換
	• よく使う記号（メタ文字）：
	  1. ., ^, $, *, +, ?, {m,n}, [abc], |, ()
	• 特殊シーケンス：
	  1. \d, \w, \s, \D, \W, \S, \A, \Z
```
import re
pattern = re.compile(r'\d+')
matches = pattern.findall('My number is 12345 and your number is 67890')
print(matches)  # => ['12345', '67890']
```

### Chapter 8 ファイルの読み書き
	• 読み込み：
	  1. read(): 全体を読み込む
	  2. readline(): 1行ずつ
	  3. readlines(): 行ごとのリスト
	• 書き込み：
	  1. open(filename, 'w'): 書き込み
	  2. open(filename, 'a'): 追記
	  3. write(): 書き込み
	• os.pathモジュール：
	  1. exists(), isfile(), isdir(), split(), join(), splitext()
	• ファイル操作関数：
	  1. rename(), remove(), chmod(), access()
```
with open('sample.txt', 'w') as f:
    f.write('Hello\nWorld')
```

### Chapter 9 ディレクトリとファイル操作（応用）
	• ディレクトリ作成・削除：
	  1. os.mkdir(), os.rmdir()
	• カレントディレクトリ操作：
	  1. os.getcwd(), os.chdir(), os.listdir()
	• globモジュール：ワイルドカードによるファイル探索
	  1. glob.glob('*.py')：.pyファイルをリスト取得
	• shutilモジュール：
	  1. copytree(), rmtree(), move(), copyfile(), copy(), copy2()
```
import os

os.mkdir('example')
os.chdir('example')
print(os.getcwd())
```
```
import shutil

shutil.copyfile('source.txt', 'destination.txt')
shutil.rmtree('old_folder')
```

