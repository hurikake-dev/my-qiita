---
title: 妻に捧げる、片手で使えるLINE駆動CMS
tags:
  - LINE
  - CMS
  - ClaudeCode
  - MCP
  - 個人開発
private: true
updated_at: '2026-12-09T11:08:53+09:00'
id: d11ce3bff64a060a41f1
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---
# はじめに

きっかけは、産休に入った妻(コンテンツマーケター)が  
育児に追われながらも"片手でブログが書ける"ように丁度いい仕組みが無いかな..っと思ったことでした。

そこで、LINEをインターフェースにしたCMSを考えてみました。

この記事では、その設計と、作ってみてわかったLINEならではの制約などをまとめます。

# 作ったもの

記事ができるまでの流れは、次の4工程です。


| 工程      | やること                 | 入口            | 主体         |
| ------- | -------------------- | ------------- | ---------- |
| 1. アイデア | 書きたいことを書き留める         | LINE / Claude | 人          |
| 2. 骨子   | 切り口を決め、骨子を作って直し、承認する | LINE / Claude | 生成はAI、判断は人 |
| 3. 素案   | 骨子から記事の素案を書き、細部を直す   | GitHubのPR     | 素案はAI、修正は人 |
| 4. 公開   | ビルドしてデプロイする          | PRのマージ        | 自動         |


LINEでのやり取りは、次のようになります。実際に使ってみたときの画面です。

## 書きたいことを送る

文章を送ると、アイデアとして登録するかを聞かれます。

<img width="320" alt="LINEで文章を送ると、記事のアイデアとして登録するかを確認される画面" src="https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/395295/f76ffbbc-ee7a-46f2-9ff2-51ec8ed88e29.jpeg">

## 体験や手元の記録を答える

登録すると、続けて体験や手元の記録を聞かれます。
答えると、骨子の作成が始まります。

<img width="320" alt="アイデアの登録後に体験や記録を聞かれ、答えると骨子の作成が始まる画面" src="https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/395295/f3c7c4d7-a608-4f31-b62d-5c451281ea34.jpeg">

## 骨子が届く

数分で骨子が届きます。
切り口、タイトル案、想定読者、アウトラインなどが入っています。

<img width="320" alt="切り口、タイトル案、想定読者、アウトラインが入った骨子が届いた画面" src="https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/395295/0e126cfe-2d3e-4da9-a98e-2bb424e57d83.jpeg">

## 承認するか、直すかを選ぶ

骨子の下には、ほかの切り口の案と、答えると良くなる質問が付いています。
ボタンで、承認、修正、切り口の変更を選べます。

<img width="320" alt="骨子の下に、ほかの切り口の案と補足の質問、承認や修正のボタンが並ぶ画面" src="https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/395295/c1a35c14-9911-4ae8-901b-72bf7e7eea6a.jpeg">

「承認する」を押したあとは、次のように進みます。

```text
ボット：骨子 v1 で素案を作成します。よろしいですか？
自分  ：［はい］
ボット：骨子 v1 を承認しました。素案の作成を開始します。
```

骨子を承認すると、AIが記事の素案を書いて、下書きのPRを作ります。
人が内容を確かめて直し、PRをマージすると公開されます。

# CMSを持たず、GitをCMSにする

管理画面のあるCMSは使っていません。  

記事はリポジトリの中のMDXファイルで、サイトは静的に生成しています。
データベースもありません。

そのかわりに、次の3つを組み合わせて「CMS」と呼んでいます。

- 記事の本文: リポジトリのMDX
- 記事を作る途中の記録: GitHubのIssue（1記事につき1 Issue）
- 骨子のルール: リポジトリに置いたテンプレートと切り口の一覧

管理画面でやっていた「入力する」「下書きを直す」は、AIとの会話に置き換わります。  

人に残るのは「何を書くかを決める」ことと「公開してよいかを判断する」ことです。

このうち、何を書くかを決めて骨子を承認するところまでは、LINEのボタンと短い文章で足ります。
  
素案の確認と公開の判断は、GitHubのPRの上で行います。

# 全体の構成

```mermaid
flowchart TB
  L[LINE]
  C[Claude<br/>MCP経由]
  subgraph GW[Gateway（Cloudflare Workers）]
    CORE[記事コア<br/>登録・骨子の検証・承認]
  end
  L --> CORE
  C --> CORE
  CORE --> ISSUE[GitHub Issue<br/>アイデア・回答・骨子の全バージョン]
  ISSUE -->|ラベル| ACT[GitHub Actions<br/>Claude Codeが骨子と素案を書く]
  ACT -->|署名つきで骨子を返す| CORE
  ACT --> PR[下書きのPR<br/>プレビュー]
  PR -->|人がマージ| SITE[静的サイト]
```

使っているものは次のとおりです。

- サイト: Astro（静的生成）とCloudflare Pages
- Gateway: Cloudflare Workersを1つと、KV
- 記録: GitHubのIssueとラベル
- 生成: GitHub Actionsの上で動かすClaude Code
- LINE: Messaging API

# 設計で意識したこと

## 1. LINEに状態を持たせない

LINEは入口の1つとして扱っています。記事の状態とルールは、LINE側に置いていません。

記事に関する操作（アイデアの登録、骨子の保存、承認など）は「記事コア」にまとめました。
LINEとMCPサーバーは、その上にかぶせた薄いアダプタです。

- 記録はすべてGitHubのIssueに残す。ステータスはラベルで表す
- 骨子の検証は記事コアで行う。どの入口から来た骨子にも同じ検証がかかる
- KVに置くのは「いま扱っている記事」のような、会話の一時的な状態だけ

こうしておくと、LINEで始めた記事の続きをClaudeで進められます。逆もできます。
長い骨子を練るときはClaude、移動中に思いついたことを書き留めるときはLINE、と使い分けられます。

Issueを見れば人も経緯を追えるので、仕組みが壊れても記録は残ります。

## 2. LLMをどこで動かすか

LINEはLLMを持っていないので、骨子はサーバー側で生成します。

生成にはClaude Codeを使っています。
ただ、Workersの上ではClaude Codeを動かせません。
素案の作成で、GitHub Actionsの上でClaude Codeを動かす仕組みを先に作っていました。

そこで、骨子の生成も同じくGitHub Actionsに任せました。

1. LINEで頼まれると、GatewayがIssueにラベルを付ける
2. ラベルをきっかけにワークフローが動き、Claude Codeが骨子を書く
3. ワークフローが、結果に署名してGatewayへ送る
4. Gatewayが署名を確かめ、骨子を検証して保存し、LINEに届ける

ワークフローは2つのジョブに分けています。


| ジョブ         | やること               | 持っているもの   |
| ----------- | ------------------ | --------- |
| 骨子を書く       | 利用者の文章を読んで、骨子を生成する | 読み取りの権限だけ |
| Gatewayに届ける | 結果に署名して送る          | 届け先の鍵     |


利用者が書いた文章を読むLLMのいる場所に、鍵を置かないためです。
生成のときは、コマンドの実行とWebへのアクセスを止めています。
書き込める場所も、gitに入らない一時ディレクトリだけにしました。

ワークフローを簡略化すると、次の形です。

```yaml
permissions: {} # ジョブごとに必要な権限だけを付ける

jobs:
  generate: # 骨子を書く。届け先の鍵は持たない
    permissions:
      contents: read
      issues: read
    steps:
      # 作ってよい状態かを記録から確かめ、指示のファイルを作る（省略）
      - name: 骨子を書く
        # Claudeの認証情報をenvで渡す（省略）
        run: |
          claude -p \
            --restricted \
            --tools "Read,Write,Edit" \
            --permission-mode dontAsk \
            --allowedTools "Read(tmp/outline/**)" "Edit(tmp/outline/**)" \
            < "$RUNNER_TEMP/outline-prompt.md"
      # 結果をartifactで次のジョブに渡す（省略）

  deliver: # Gatewayに届ける。生成はしない
    needs: generate
    if: always() # 生成が失敗しても、失敗したことを届ける
    permissions:
      contents: read
    steps:
      - name: 結果を届ける
        env:
          HOOK_SECRET: ${{ secrets.HOOK_SECRET }}
        run: node pipeline/cli.ts outline-callback --issue "$ISSUE"
```

ワークフローは、Issueやリポジトリに書き込みません。
誰の操作として保存するか、誰に知らせるかは、Gatewayが自分で覚えている依頼の記録から決めます。
ラベルを手で付けても、依頼の記録がなければ骨子は保存されません。

届けるときは、時刻と本文にHMACで署名します。
署名の関数はWeb Crypto APIだけで書き、送る側（Node.js）と受ける側（Workers）で同じものを使っています。

```ts
const MAX_SKEW_MS = 5 * 60 * 1000;

/** 署名と時刻を確かめる。本文を読み解く前に呼ぶ */
export async function verifyHook(
  secret: string,
  input: { timestamp: string | null; signature: string | null; body: string },
  nowMs: number,
): Promise<boolean> {
  if (!secret || !input.timestamp || !input.signature) return false;
  const sentAt = Number(input.timestamp);
  if (!Number.isFinite(sentAt) || Math.abs(nowMs - sentAt) > MAX_SKEW_MS) return false;
  if (!/^[0-9a-f]{64}$/.test(input.signature)) return false;
  const bytes = Uint8Array.from(input.signature.match(/../g) ?? [], (hex) => parseInt(hex, 16));
  const encoder = new TextEncoder();
  const key = await crypto.subtle.importKey(
    'raw',
    encoder.encode(secret),
    { name: 'HMAC', hash: 'SHA-256' },
    false,
    ['verify'],
  );
  return crypto.subtle.verify('HMAC', key, bytes, encoder.encode(`${input.timestamp}.${input.body}`));
}
```

Gatewayは、署名が正しくても、依頼の記録がなければ受け取りません。
記録は1回受け取ったら消すので、同じ結果が2回届いても、保存するのは1回です。

```ts
if (!signed) return reply(401, 'invalid signature');

const pending = await state.getOutlineRequest(issue);
if (!pending) return reply(409, 'no pending request for this issue');
await state.clearOutlineRequest(issue);
```

実際のLINEで試したところ、答えを送ってから骨子が保存されるまで約1分半でした。
大半はランナーの起動と依存パッケージのインストールです。

## 3. AIは下書きまで。承認はボタンだけ

AIに任せる範囲は、次のように決めました。

- **公開は人がPRをマージしたときだけ**。AIの権限は、下書きのPRを作るところまで
- **承認は「はい」のボタンが押されたときだけ**。文章の入力からは承認しない
- **一次情報がない骨子は保存できない**。体験や手元の記録を、最初に1つ聞く

ボタンには、記事の番号と骨子のバージョンを入れています。
押されたときに骨子が最新のままかを確かめ、古いボタンでは承認しません。

```ts
// 「はい」のボタン。記事の番号と骨子のバージョンを入れる
const yes = { label: 'はい', data: `a=approve-yes&i=${issue}&v=${version}` };

// 押されたとき。骨子が更新されていたら承認しない
if (record.outlines.at(-1)?.version !== version) {
  return reply('骨子が更新されています。最新の骨子を確かめてください。');
}
```

一次情報を必須にしたのは、AIに体験を創作させないためです。
聞く内容は決まっているので、この質問にLLMは使っていません。

# LINEならではの制約

作ってみて、LINEに合わせて設計を変えたところがいくつかありました。

## Webhookにはすぐ応答する

Webhookへの応答には、時間の制限があります。
そのため、署名を確かめたらすぐに200を返し、記事コアの操作と返信は応答のあとで行っています。

## 返信とプッシュを使い分ける

応答トークンでの返信は、1回だけ、受け取ってから短い時間しか使えません。
相手を指定して送るプッシュは、月ごとの通数の上限に数えられます。

そこで、すぐ返せるものは応答トークンで返しています。
プッシュを使うのは、骨子ができたときのような、あとから届ける知らせだけです。

## スレッドがないので「いま扱っている記事」を持つ

LINEにはスレッドがありません。
利用者ごとに「いま扱っている記事」を1つ覚えておき、ボットの発言の先頭には対象の記事を付けています。

質問のあとに届いた文章は、答えとして記録します。
ただし待つのは30分までで、過ぎたあとの文章は新しいアイデアとして扱います。

## 往復を増やさない

Claudeでは「切り口を3つ提案 → 選ぶ → 補足質問 → 骨子」の順に進めます。
LINEで同じ順にすると、約1分半の待ち時間が骨子の前にもう1回増えます。

そこでLINEでは、先に骨子を見せることにしました。
骨子の下に、ほかの切り口の案と、答えると良くなる質問を一緒に出します。
案のボタンを押すと、その切り口で骨子を組み立て直します。

ボタンの中身は、切り口の一覧にあるidから作ります。
LLMが書いた文字列は、見せるだけに使い、ボタンには入れません。

# この構成だからこそ困ったこと

データベースを持たず、GitHubのIssueとラベルで状態を管理したことで、いくつか困ったことがありました。

## Issueは誰でも書き込める

Issueを記録の置き場にすると、コメントを書ける人なら誰でも「記録」を書けてしまいます。

記事コアが書く記録は、先頭に目印のHTMLコメントを置いたコメントにしています。

```md
<!-- cms:outline {"version":2,"user":"owner"} -->
（このあとに、骨子のJSONと、人が読むためのMarkdownが続く）
```

読むときは、目印だけでなく、書き手も確かめます。

```ts
for (const comment of comments) {
  // 登録された利用者か、記事コアのボットが書いたものだけを記録として読む
  if (!trusted.has(comment.authorLogin.toLowerCase())) continue;
  // 本文の先頭にある目印だけを読む
  const marker = decodeMarker(comment.body);
  if (!marker) continue;
  // ...
}
```

ほかに、次の点にも気をつけました。

- 目印は、本文の先頭にあるものだけを読む。人が書いた文章の途中に同じ形の文字列があっても、記録として扱わない
- JSONの中の `<` `>` とバッククォートは `\uXXXX` に置き換える。データの中身で、目印やコードブロックが途中で閉じないようにするため
- 承認の記録は、承認した本人のアカウントか、記事コアのボットが書いたものだけを認める

## ラベルは誰でも付けられる

ワークフローの起動にはラベルを使っています。ただ、ラベルは手でも付けられます。
ラベルを信用すると、承認を飛ばして素案を作れてしまいます。

そこで、ラベルは起動のきっかけにだけ使っています。
実際に動いてよいかは、ワークフローが毎回、Issueの記録を読んで確かめます。

誰がラベルを付けるかにも注意が要りました。
LINEの利用者はGitHubのアカウントを持たないので、GatewayはGitHub Appとして書き込みます。

GitHubの仕様では、ワークフローの `GITHUB_TOKEN` で付けたラベルは、別のワークフローを起動しません。
GitHub Appのトークンで付けたラベルなら起動するので、この構成でもラベルをきっかけにできました。

## KVでは二度押しを防ぎきれない

実際に使っていて、「はい」のボタンが2回処理され、承認の記録が0.4秒差で2つ書かれたことがありました。

対策として、処理の前にKVへ印を付け、すでに印があれば承認を書かないようにしました。
ただ、KVは「読んでから書く」を一度に行えません。ほぼ同時の2回は、これでも防げないことがあります。

そこで、防ぐことよりも、2回書かれても困らないことを優先しました。
承認の記録が2つあっても承認は1回として読み、素案も1つしか作りません。

承認に失敗したときは、印を外します。
印が残って、押し直しても承認できなくなるのを避けるためです。

# まとめ

今回の取り組みをまとめると、次の6点です。

- LINEを入口に、片手で扱えるCMSを考えてみた
- 管理画面のあるCMSを持たず、GitとIssueとAIの組み合わせで代替した
- 状態とルールはLINEに持たせない (LINEはあくまでインターフェースの1つという位置付け)
- AIに任せるのは下書きまでで、承認と公開は人が行う
- 骨子の生成はGitHub Actionsの上のClaude Codeに任せ、結果は署名つきでGatewayに戻す
- Issueとラベルを状態の置き場にしたので、書き手の確認と、ラベルを信用しない作りが要る

# あとがき

最近のCMSの役割をAIに任せていく流れに身を任せつつ、  
AIと会話をしながら記事制作をするイメージで、  
普段から使いやすいチャットとしてLINEをインターフェースに採用してみました。

ただ、いきなり記事が作られるわけではありません。  
構成にこだわりのある人(コンテンツマーケターの妻)がこだわれるように、  
骨子の段階でPDCAを回し、承認が通ったものに対してページが作られるようなハーネス設計を考えてみました。

なお、これはプライベートでの個人制作で、業務での利用はしていません。

実際便利かはわからないですが、楽しく読んでいただければ幸いです。
読んでいただき、ありがとうございました。
