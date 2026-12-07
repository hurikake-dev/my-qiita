# my-qiita

Qiita CLI で Qiita 記事を管理するリポジトリ。記事は `public/*.md`。

## 注意

- `main` への push で `.github/workflows/publish.yml` が走り、`public/` の記事が Qiita に公開・更新される。push と `qiita publish` はユーザーの明示的な指示があるときだけ行う。
- 下書きやサンプルを `public/` に置くときは frontmatter に `ignorePublish: true` を付ける。
- frontmatter の `id` と `updated_at` は Qiita CLI が管理する。手で書き換えない。
- `textlint --fix` などの自動修正を `public/` 全体にかけない。公開済み記事が意図せず書き換わる。対象ファイルを指定する。

## コマンド

- `npm run new -- <name>`: 記事の新規作成
- `npm run preview`: プレビュー (localhost:8888)
- `npm run lint`: textlint と markdownlint
- `npm run pull`: Qiita 側の記事を取り込み

## 記法

Qiita 独自の Markdown 記法が使える（`:::note info|warn|alert`、```` ```lang:filename ````、`<details>`、脚注）。文体はです・ます調。
