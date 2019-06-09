# Pipenvとは
Pythonで開発するときにプロジェクトごとのパッケージ管理や仮想環境の構築を簡単に自動で行ってくれるツール．
使わないと損．

## インストール
```shell
pip install pipenv
```

## 使い方
```shell
# 仮想環境の構築
$ pipenv --three # python3で構築するという意味
$ pipenv --two # python2で構築する．使うな！
# 仮想環境にログイン
$ pipenv shell
# もしくは
$ source bin/activate
# ライブラリのインストール
$ pipenv install flask
# ログアウト
$ exit
$ deactivate
# Pipenvのパッケージをすべてインストール
$ pipenv install
```