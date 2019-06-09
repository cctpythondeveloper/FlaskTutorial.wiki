# Flaskとは

FlaskとはPythonでWebアプリケーションが作成できるフレームワークである．

Armin Ronacher氏によって開発され，2010年に一般公開された．
Flaskは標準で提供する機能が最小限なため，マイクロフレームワークと呼ばれている．
> Flask, web development one drop at a time

Armin Ronacher氏はFlaskについてこう述べている．(参考: [Opening the Flask](http://mitsuhiko.pocoo.org/flask-pycon-2011.pdf))

> 「It started as a Joke」
> 「The story starts with an April Fool's Joke...」

最初はエイプリルフールの冗談で作られたのだが，有名になってしまったため本格的なアプリケーションになったのだという．

## PythonのWebフレームワーク

PythonでWebアプリケーションを作成できるフレームワークは主に以下の4つである．

1. Flask(44.6k)
2. Django(42k)
3. Tornado(17.8k)
4. Bottle(6.2k)

*) 数字が小さいほど使っている人数が多い(参考: GitHubのスター数 2019/6/9現在)

Flaskが一番スター数が多く，注目されているといえる．(断定はできない)
FlaskはDjangoに比べて簡単に書ける，かつ理解がしやすいという点でよく名前が上がる．

## PythonでWebアプリケーションを書く意味とは…

そもそもなぜPythonでWebアプリケーションを書く必要があるのだろうか．

PythonのWebアプリケーション(Djangoなどを含めて)が普及していない理由としては主に以下の3つである．
1. 国内でPythonista(Pythonを使う人)が少ない
2. 国内ではRubyが普及しており，`Ruby on Rails`の普及率が高い，かつ使いやすい
3. Python自体があまり多くのリクエストを捌くことを得意としない

この理由がありながらもPythonでWebアプリケーションを作成する大きなメリットがある．
それはPythonを使っているということである．
Pythonは機械学習やバッチ処理，統計処理や科学技術計算など応用，適用できる範囲が広い．
すなわち，PythonでWebアプリケーションを作成するということは，それらのプログラムをそのまま利用できるのである．

## Flaskの特徴
Flaskの特徴を以下に記述する．

- シンプルさに主眼をおいたフレームワーク
- 依存しているライブラリは`Jinja2`とWSGIフレームワークの`Werkzeug`
- Djangoと比べて…
  - 高速に動作する
  - 2倍以上のリクエストを捌くことができる
  - RESTful構造

## RESTfulとは
RESTfulとは，Webアプリケーションの設計思想の1つであり，クライアント側がサービスのAPIの構造を知らなくても直感的にアクセスができるようにすべきだとする発想である．URLそのものがアプリケーションの構造を反映し，意味を持つ．

- RESTfulでない例
  - ユーザの情報を取得
    - `http://www.sample.com/123`
  - 画像の情報を取得
    - `http://www.sample.com/234`
- RESTfulの例
  - ユーザの情報を取得
    - `http://www.sample.com/user/123`
  - 画像の情報を取得
    - `http://www.sample.com/image/234`

上記のように，RESTfulの場合，ユーザ情報を扱う場合と画像を扱う場合にURLから直感的に判別が可能である．