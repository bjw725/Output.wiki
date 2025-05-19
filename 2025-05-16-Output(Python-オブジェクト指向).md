# オブジェクト指向Python（Chapter 1〜9）

### Chapter 1 オブジェクト指向とは

```
• プログラム設計の考え方のひとつ。
• クラスを設計図として、プロパティ（属性）とメソッド（振る舞い）をまとめたもの。
• クラスから作られた実体をオブジェクト（インスタンス）と呼ぶ。
• クラス：属性とメソッドで構成。
• メリット：再利用性・保守性の向上、大規模開発への対応。
```

### Chapter 2 クラスとオブジェクトの基本

```
• クラス：属性とメソッドを定義する設計図。
• インスタンス：クラスから生成された実体。
• インスタンスメソッド：selfを使ってインスタンス自身を操作。
• 初期化メソッド __init__：インスタンス生成時に自動実行される。
• クラスから複数のオブジェクトを作成可能。
```

```
class Car:
    def __init__(self, color):
        self.color = color

car1 = Car("red")
print(car1.color)  # => red
```

### Chapter 3 プログラミングパラダイム

```
• 手続き型：逐次的に処理を記述。
• 関数型：関数を第一級オブジェクトとして扱う。
• オブジェクト指向：データと処理をまとめたオブジェクトを中心に設計。
• 状態管理の方法に違いあり。
```

### Chapter 4 オブジェクト指向の特徴

```
• カプセル化：内部データの隠蔽と保護。
• 継承：既存クラスをベースに拡張。
• ポリモーフィズム：同じ操作でもクラスに応じて振る舞いを変える。
```

```
class Animal:
    def speak(self):
        print("Animal sound")

class Dog(Animal):
    def speak(self):
        print("Bark")

pet = Dog()
pet.speak()  # => Bark
```

### Chapter 5 継承とオーバーライド

```
• スーパークラス：基底クラス。
• サブクラス：派生クラス。
• サブクラスはスーパークラスの属性やメソッドを継承できる。
• オーバーライド：同名メソッドを上書き。
• super()：スーパークラスのメソッドを呼び出す。
```

```
class Parent:
    def greet(self):
        print("Hello")

class Child(Parent):
    def greet(self):
        super().greet()
        print("Hi")

c = Child()
c.greet()
# => Hello
# => Hi
```

### Chapter 6 クラスの追加機能

```
• クラス変数：すべてのインスタンスで共有される。
• クラスメソッド：@classmethod を使い cls を引数に。
• 属性の隠蔽：変数名の先頭に __（ダブルアンダースコア）。
• __slots__：クラスの属性を固定。
• 特殊メソッド：__init__, __str__, __add__ など。
```

```
class Sample:
    count = 0

    @classmethod
    def increment(cls):
        cls.count += 1
```

### Chapter 7 特殊メソッド

```
• 特別な振る舞いを定義するメソッド。
• __init__：初期化。
• __str__：文字列化。
• __add__：+演算子の動作。
• __call__：関数のように呼び出し。
```

```
class MyClass:
    def __init__(self, value):
        self.value = value
    def __str__(self):
        return str(self.value)
obj = MyClass(10)
print(obj)  # => 10
```
