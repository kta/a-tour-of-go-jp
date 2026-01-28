# Go website (日本語翻訳プロジェクト)

[![Go Reference](https://pkg.go.dev/badge/golang.org/x/website.svg)](https://pkg.go.dev/golang.org/x/website)

**Note: これは golang.org/x/website の日本語化プロジェクトです。**

このリポジトリは、go.dev および golang.org ウェブサイトのコンテンツと配信プログラムを保持しています。

コンテンツは \_content/ (go.dev) と tour/ (go.dev/tour) にあります。
サーバーコードは cmd/ と internal/ にあります。

ローカルでのコンテンツ変更をプレビューするために、go.dev+golang.org 統合サーバーを実行するには、以下を使用します:

    go run ./cmd/golangorg

サポートプログラムである cmd/admingolangorg と cmd/googlegolangorg は、
admin.golang.org と google.golang.org のためのサーバーです。
（これらは \_content/ ディレクトリを使用しません。）

各コマンドディレクトリには、デプロイメントを説明する独自の README.md があります。

## JS/TS/CSS Formatting

このリポジトリでは、JS および TS ファイルのフォーマットに [eslint](https://eslint.org/) を使用し、
CSS ファイルのフォーマットに [stylelint](https://stylelint.io/) を使用しています。

以下も参照してください:

- [CSS](https://go.dev/wiki/CSSStyleGuide)
- [JavaScript](https://google.github.io/styleguide/jsguide.html)
- [TypeScript](https://google.github.io/styleguide/tsguide.html)

変更を送信する前に、すべての JS、TS、CSS コードをフォーマッターにかけることが推奨されます。
ただし、これは CI によって強制される厳格な要件ではありません。

### npm 依存関係のインストール:

1. [docker](https://docs.docker.com/get-docker/) をインストールします
2. リポジトリのルートに .gitignore ファイルを作成します
3. .gitignore と node_modules を .gitignore に追加します
4. `./npm install` を実行します

### ESlint の実行

    ./npx eslint [options] [file] [dir]

### Stylelint の実行

    ./npx stylelint [input] [options]

## TypeScript サポート

_content から配信される TypeScript ファイルは JavaScript に変換されます。
html テンプレート内で .ts ファイルをモジュールコードとして参照してください。

  `<script type="module" src="/ts/filename.ts">`

[jest](https://jestjs.io/) テストフレームワークを使用して、TypeScript コードのユニットテストを作成してください。

### Jest の実行

    ./npx jest [TestPathPattern]

## デプロイ

CL がレビューされ送信されるたびに、コードは App Engine にデプロイされます。
詳細は [cmd/golangorg/README.md](cmd/golangorg/README.md#deploying-to-go_dev-and-golang_org) を参照してください。

## 問題の報告 / パッチの送信

このリポジトリはコード変更に Gerrit を使用しています。
このリポジトリへの変更を送信する方法については、https://go.dev/doc/contribute を参照してください。

git リポジトリは https://go.googlesource.com/website です。

website リポジトリの主要な課題トラッカーは https://go.dev/issues にあります。
件名に "x/website:" というプレフィックスを付けることで、見つけやすくなります。
