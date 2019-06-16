# SQLAlchemyについて
## SQLAlchemyとは
SQLAlchemy: 簡単にデータベースを設定し，扱うことができるライブラリ．

## インストール方法
```shell=
$ pipenv install Flask-SQLAlchemy
```

## 初期設定
- config.py

```python=
# SQLiteを使う場合

SQLALCHEMY_DATABASE_URI = 'sqlite:///<dbの名前>.db'
SQLALCHEMY_TRACK_MODIFICATIONS = True
```

- __init__.py

```python=
from flask import Flask
# SQLAlchemyクラスをインポート
from flask_sqlalchemy import SQLAlchemy

app = Flask(__name__)
# このFlaskクラスでDBを扱うことを定義する
db = SQLAlchemy(app)
```

## モデルを定義する
- models/entories.py

```python=
# __init__.pyのdbをインポートする
from <package名> import db

class Entry(db.Model):
    __tablename__ = '<table名>'

    # プライマリーキーのidを定義
    id = db.Column(db.Integer, primary_key=True)
    # 名前(重複を許さない)
    name = db.Column(db.String(20), unique=True)
    # メモ
    memo = db.Column(db.Text)

    # 初期化(コンストラクタ)
    def __init__(self, name=None, memo=None):
        self.name = name
        self.memo = memo
```

モデルを作成するときは`Entry(name='test', memo='memo')`とする．

データベースは以下のコマンドを打つことで作成できる．

```python=
>>> from <パッケージ名> import db
>>> db.create_all()
```