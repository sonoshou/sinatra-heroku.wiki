## 概要

オンラインIDEの「cloud9」を使用するときのTips。




## 導入

## 前提

- 開発予定の Git or Mercurial のURLが既にある。

## 手順

### プロジェクトの作成

- cloud9にログイン
- Create a new workspace
  - テンプレートは「blank」で作成。（rubyはrailsなので、選択しない。）
  - 「Clone from Git or Mercurial URL」に既に使用している Git or Mercurial のURLを入力

### 環境の構築

cloud9のターミナルから以下のコマンドを入力。

```
gem install bundler
bundle install --path vendor/bundle
```

### herokuの登録

cloud9のターミナルから以下のコマンドを入力。

```
heroku login
```

メールアドレスとパスワード名を入力してログイン。

```
git remote add heroku [heroku-repositry]
```

以上でherokuにPUSH可能となる。

### git commit 時のエディタを編集（オプション）

デフォルトは nano。
cloud9のエディタを使用したい場合は以下のコマンドをターミナルから入力。

```
git config --global core.editor 'c9 open --wait'
```