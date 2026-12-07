---
title: はじめてのAmplifyStudio
tags:
  - amplify
  - Figma
  - AmplifyStudio
private: false
updated_at: '2021-12-05T12:55:50+09:00'
id: a2689aea8da1a6e6f5cd
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

## 初めに

AmplifyStudioを利用して
Reactコンポーネントを生成するまでの
一連の流れをメモしておこうと思います。


## AmplifyStudioとは

デザインツールである`Figma`を`Amplify`で作成したアプリケーションに
接続できるサービス。

`AmplifyStudio`が、`Figma`で作成したデザインを
Reactコンポーネントに変換し、
`Amplify`で作成したアプリケーション側で利用可能にしてくれるという、
ノーコード / ローコードサービスです。

参考：[Introducing AWS Amplify Studio](https://aws.amazon.com/jp/about-aws/whats-new/2021/12/aws-amplify-studio/)

## 全体の流れ

1. Amplifyのアプリケーションを作成
2. AmplifyStudioを有効化
3. AmplifyStudioにログイン
4. FigmaのファイルをAmplifyStudioに読み込む
5. Amplifyアプリケーション側でpullしてReactコンポーネントを生成


## 1. Amplifyのアプリケーションを作成

まずは、ReactをベースとしたAmplifyのアプリケーションを作成します。
今回は、詳細は割愛させていただきます。

[Amplifyチュートリアル](https://docs.amplify.aws/start/getting-started/installation/q/integration/react/)などを参考にしてみてください。

## 2. AmplifyStudioを有効化

次に1で作成したAmplifyアプリケーションの設定にある
AmplifyStudioを有効化します。

### 手順

Amplifyアプリの設定 > AmplifyStudioの設定

![スクリーンショット 2021-12-05 12.09.53.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/395295/dd62f264-bd60-9bc5-bfc3-ca84b93234aa.png)

## 3. AmplifyStudioにログイン

AmplifyStudioの認証は、AWSの認証とは
別で管理されているので、
今回作業をするためのアカウントを発行します。

AWSアカウントを必要としないデザイナーやマーケター
でもアクセスしやすい環境を作れそうです。

### 手順

AmplifyStudioの設定の、
"ユーザーを招待"から自身のメールアドレスを登録。
(権限は個人開発ならとりあえず`Full access`を選択)

一時パスワードが送られてくるので、
メールアドレスと一時パスワードでパスワードを再設定しつつログインする。

![スクリーンショット 2021-12-05 12.13.00.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/395295/6c8c78fd-3e41-eab3-0ede-33f62a60147b.png)

## 4. FigmaのファイルをAmplifyStudioに読み込む

AmplifyStudioにログインが出来たら、
いよいよAmplifyStudioにFigmaのファイルを読み込ませます。

### 手順

4-1. 利用するFigmaのファイルURLをコピー

![スクリーンショット 2021-12-05 12.19.41.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/395295/f395c440-43d3-20bc-8f1f-0aca0c67a1a5.png)

4-2.
Design > UI Library > Get Startedをクリック > 4-1のURLを貼り付ける

 ![スクリーンショット 2021-12-05 12.24.58.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/395295/f60be9cf-8b14-cc9e-76e5-7e2485caac5d.png)


[参考](https://docs.amplify.aws/console/uibuilder/figmatocode/#step-1-set-up-figma-file)


## 5. Amplifyアプリケーション側でpullしてReactコンポーネントを生成

最後にAmplifyアプリケーションで
AmplifyStudio上にあるコンポーネントを
Reactコンポーネントとしてコードにpullします。

### 手順

※npmの場合

- `npm install -g @aws-amplify/cli`
- `amplify pull --appId {アプリケーションID} --envName {環境名}`

AmplifyのアプリケーションIDと環境名は自分の環境に合わせて変更してください。

例）
アプリケーションID：`hoge_123`
環境名: `dev`

`amplify pull --appId hoge_123 --envName dev`

[参考](https://docs.amplify.aws/console/uibuilder/figmatocode/#step-3-pull-ui-components-code-in-your-project)


## 最後に

お疲れ様でした。

AmplifyStudioを利用した
Reactコンポーネント生成ができましたでしょうか。

この記事が何かの助けになれれば幸いです。

良きAmplifyライフを。


