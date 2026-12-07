# my-qiita

[Qiita CLI](https://github.com/increments/qiita-cli) で自分の Qiita 記事を管理するリポジトリです。

## セットアップ

```sh
npm install          # 依存の導入と Git フック (lefthook) の登録
npm run qiita:login  # Qiita のアクセストークンを登録（初回のみ）
npm run pull         # Qiita 上の既存記事を public/ に取り込む
```

アクセストークンは <https://qiita.com/settings/tokens/new?read_qiita=1&write_qiita=1> で発行します（スコープは `read_qiita` と `write_qiita`）。
トークンは `~/.config/qiita-cli/` に保存され、このリポジトリには入りません。

初回の取り込みでは次の点に注意してください。

- 過去記事は lint の指摘が多く出るため、取り込みのコミットだけ `LEFTHOOK=0 git commit ...` でフックを飛ばします
- 過去記事へ一括で `--fix` をかけません（公開済み記事が書き換わります）
- `qiita.config.json` の `includePrivate` が `false` の間は、限定共有記事は取り込まれません
- 記事が 1 件もない状態では `npm run lint` はエラーになります

## 記事を書く

| コマンド | 内容 |
| --- | --- |
| `npm run new -- 記事ファイル名` | `public/記事ファイル名.md` を新規作成 |
| `npm run preview` | <http://localhost:8888> でプレビュー |
| `npm run lint` | textlint と markdownlint で全記事をチェック |
| `npm run lint:fix -- public/記事.md` | 指定した記事だけ textlint で自動修正 |
| `npm run pull` | Qiita 側の変更を取り込む |
| `npm run qiita:publish -- 記事ファイル名` | 手元から 1 記事を投稿・更新 |

記事は `public/` 配下の Markdown です。先頭の frontmatter でタイトルやタグを指定します。

- `private: true` で限定共有記事になります
- `ignorePublish: true` を付けた記事は投稿・更新の対象から外れます（下書き向け）
- `id` と `updated_at` は Qiita CLI が書き込むので手で編集しません

## 公開の流れ

**`main` ブランチに push すると、GitHub Actions (`.github/workflows/publish.yml`) が `public/` の記事を Qiita に投稿・更新します。**

事前に GitHub リポジトリの Secrets に `QIITA_TOKEN` を登録してください。

```sh
gh secret set QIITA_TOKEN
```

公開後は Actions が `id` と `updated_at` を書き込んだコミットを push し返すので、次の作業前に `git pull` します。

書きかけの記事を push したいときは、ブランチを分けるか `ignorePublish: true` を付けます。

## 文章チェック

- **textlint**: 日本語の技術文書向けルール（`preset-ja-technical-writing`、`preset-ja-spacing`、`preset-ai-writing`）。設定は `.textlintrc.json`
- **markdownlint**: Markdown の書式チェック。設定は `.markdownlint-cli2.jsonc`
- **lefthook**: コミット時、ステージされた `public/**/*.md` だけを上の 2 つでチェックします（自動修正はしません）

特定の箇所だけ textlint を止めたいときは、コメントで囲みます。

```md
<!-- textlint-disable -->
チェックしたくない文章
<!-- textlint-enable -->
```
