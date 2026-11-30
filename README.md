# 配信の試験（テンプレート）

<!-- codespaces-button:start -->
[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/daikinaruse/handson-student-trial10?quickstart=1)

ボタンを押してください。はじめてのときは、配られたキーを貼り付けて「Create new codespace」を、2回目からは「Resume this codespace」を押します。
<!-- codespaces-button:end -->

授業で使う開発環境（GitHub Codespaces）です。はじめ方は、配布された手順書を見てください。

## ファイル

| ファイル | 内容 |
| --- | --- |
| `index.html` | プレビューに表示されるページ。授業では、Claude Codeに指示してこのページを作り変えていきます |
| `START.md` | Codespaceを開いたときに表示される案内とキーの確認結果。Codespaceを開くたびに自動で作り直されます |

## 試験の内容

Knowvel から設定・教材・サーバーを後から届ける仕組みの試験です。`.devcontainer/knowvel.sh` が、起動・接続のたびに `asuparabacon100/handson-delivery-trial` を git で取ってきて、その `run.sh` を実行します。
