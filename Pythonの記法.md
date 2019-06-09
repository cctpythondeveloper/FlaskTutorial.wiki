# 記法について

## 数の扱い
数値において使える演算子は`+`(加算), `-`(減算), `*`(乗算), `/`(除算), `//`(除算小数切り捨て), `%`(除算余り), `**`(冪乗)である．

```python
>>> 2 + 2
4
>>> 50 - 5 * 6
20
>>> 8 / 5 # 除算はfloat型
1.6
>>> 17 // 3
5
>>> 17 % 3
2
>>> 5 ** 2
25
```

## 変数
変数は難しいことはなく，定義がいらない．
インタプリタが型推論を行うため，型の宣言も必要ない．

```python
>>> x = 10 # エラーにならない
>>> x = 10.2 # エラーにならない
```

## 文字列
`'`もしくは`"`で囲む．
`'`や`"`を表示するときは`\`でエスケープすることで出力可能．

`+`で文字列を結合でき，`*`で反復させることが可能．

また，スライスと呼ばれる配列のような使い方もできる．
記法は`a[始まりの位置:終わりの位置:増分]`である．

```python
>>> x = 'python'
>>> y = "python"
>>> z = "I love \"python\""
>>> x + y
pythonpython
>>> x[0] # 1文字目
p
>>> x[:3] # 3文字目まで
pyt
>>> x[3:] # 4文字目から
hon
>>> x[1:3] # 2文字目から3文字目まで
yt
>>> x[::2] # 一個飛ばし
pto
>>> x[-1] # 最後の一文字
n
>>> x[:-1] # 最後の文字まで
pytho
>>> len(x) # 文字列の長さ
6
```

## list
```python
>>> xs = [1, 2, 3, 4, 5]
>>> xs[0]
1
>>> xs[:]
[1, 2, 3, 4, 5]
>>> xs.append(6)
[1, 2, 3, 4, 5, 6]
>>> xs[2:5]
[3, 4, 5]
>>> len(xs)
6
>>> ys = [xs, xs] # 二重配列
[[1, 2, 3, 4, 5, 6], [1, 2, 3, 4, 5, 6]]
```

## if文
```python
if x < 0:
    print("xは負")
elif x == 0: # else ifのこと
    print("xは0")
else:
    print("xは正")
```

## for文
Javaの`for(int i=0;i<10;i++)`のような書き方はできない

```python
# リストを反復させる
xs = ['a', 'b', 'c']
for x in xs:
    print(x)
# a
# b
# c
# range関数を使う
range(5) # [0, 1, 2, 3, 4]
for i in range(5):
    print(i ** 2)
# 0, 1, 4, 9, 16 (実際は改行される)
# range関数のあれこれ
range(5, 10) # [5, 6, 7, 8, 9]
range(0, 10, 3) # [0, 3, 6, 9]
# 配列との組み合わせ
for i in range(len(xs)):
    print(i, xs[i])
# a, b, c(実際は改行される)
list(range(5)) # [0, 1, 2, 3, 4]

for i in range(10):
    if i % 3 == 0: # 3で割り切れるなら
        continue # 継続
    elif i % 3 == 1: # 3で割ると1余るなら
        pass # 何もしない
    else: # 3で割ると2余るなら
        break # for文を抜ける
else: # for文を抜けた後に実行される
    print(i) # 2
```

## 関数を定義
```python
def fib(n):
    a, b = 0, 1 # a, bに0, 1を一気に代入できる
    while a < n:
        print(a, end=' ') # 文末に改行ではなくスペースを表示
        a, b = b, a + b # aにbをbにa+bを代入
    print() # 改行を表示

>>> fib(2000) # 0 1 1 2 3 5 8 ...
>>> print(fib(2000)) # None returnがないのでNoneが返される(Nullみたいなもの)

>>> fib
<function fib at 10042ed0> # メモリ位置が表示される
>>> f = fib # fにfib関数を代入
>>> f(2000) # 0 1 1 2 3 5 8 ... fibと同じことができる

def fib2(n):
    result = []
    a, b = 0, 1
    while a < n:
        result.append(a)
        a, b = b, a + b
    return result

>>> f100 = fib2(100)
>>> print(f100) # [0, 1, 1, 2, 3, 5, 13, 21, 34, 55, 89]

def show(name, message="hello"):
    print(name, message)

>>> show("hoge") # hoge hello
>>> show("hoge", "fuga") # hoge fuga
>>> show(name="hoge", message="fuga") # hoge fuga
>>> show(message="fuga", name="hoge") # hoge fuga

def make_incrementor(n):
    return lambda x: x + n

>>> f = make_incrementor(42)
>>> f(0)
42
>>> f(1)
43

def f(a: str, b: str = "hello") -> str: # 文字列aと文字列bを引数にとる．文字列を返す
    return a + b

```