# JavaScript入門研修（第5章～第9章）
### 第5章 関数
	• 関数宣言と関数式（無名関数）を学習。
	• アロー関数で短く記述可能。引数1つなら括弧省略、処理1行なら{}とreturnも省略可能。
	• コールバック関数：関数を引数として渡すことで、任意のタイミングで処理実行。
	• 定期実行：setInterval()で一定時間ごとに処理を繰り返す。
```
const add = (x, y) => x + y;
const printCount = () => { count += 1; root.innerHTML = count; };
setInterval(printCount, 1000);
```

### 第6章 オブジェクト
	•　オブジェクトはオブジェクトは{}で定義し、キーと値のペアで構成。
	•　オブジェクトの値には関数や配列も設定可能。
	•　プロパティの追加・取得・更新が可能（obj.key または obj["key"]）。
	•　スプレッド構文でオブジェクトを展開・結合できる。
```
const me = { name: '太郎', height: 170 };
root.innerHTML += me.name + ', ' + me.height;
```

### 第7章 配列と繰り返し
	•　配列は複数のデータを一括管理でき、要素は0から始まる。
	•　基本操作：push, pop, length, インデックスアクセス。
	•　for / while / do…while / for…of / for…in などのループを習得。
	•　配列の分割代入・スプレッド構文を使った効率的な操作を学んだ。
```
const scores = [80, 90, 70];
for (const score of scores) {
  root.innerHTML += `点数: ${score}<br>`;
}
```

### 第8章 モジュール
	•　複数のJSファイルに分けて整理し、再利用可能なモジュールを作成。
	•　**exportとimport**により、関数や変数を他ファイルから読み込み/書き出し。
	•　<script type="module"> を使ってHTMLから読み込み。
	•　export default で1つの代表値を指定できる。
```
// bmi.js
export function calculateBmi(height, weight) { return weight / ((height/100)**2); }
// app.js
import { calculateBmi } from './bmi.js';
```

### 第9章 DOM操作（Webページの操作）
	•　DOM（Document Object Model）はHTML構造をJSで操作する仕組み。
	•　document.getElementById() で要素取得し、innerHTML などで内容変更。
	•　windowオブジェクト：ブラウザ全体の管理、alert()やconsoleなどの親。
	•　documentオブジェクト：ページの状態や構造を管理。
```
const root = document.getElementById('root');
root.innerHTML = 'こんにちは！';
```