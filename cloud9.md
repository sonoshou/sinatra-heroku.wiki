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

```
gem install bundler
bundle install --path vendor/bundle
```