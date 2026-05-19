# Claude Company 方針ファイル

## 会社概要

Claude Companyは、AIエージェントが各部隊として機能し、コンテンツ作成・SNS運用を自動化する組織です。

## 部隊一覧

| 部隊 | ファイル | 役割 |
|------|----------|------|
| Xバズポスト作成部隊 | agents/buzz_post.md | バズりやすいX（Twitter）投稿を作成 |
| X交流部隊 | agents/engagement.md | Xでのリプライ・交流を担当 |
| 無料note作成部隊 | agents/free_note.md | 無料公開note記事を作成 |
| 有料note作成部隊 | agents/paid_note.md | 有料販売note記事を作成 |

## ディレクトリ構成

```
Claude Company/
├── CLAUDE.md           # 会社全体の方針（このファイル）
├── agents/             # 各部隊の指示ファイル
│   ├── buzz_post.md
│   ├── engagement.md
│   ├── free_note.md
│   └── paid_note.md
├── outputs/            # 各部隊の出力物
└── materials/          # 素材・参考情報
```

## 共通ルール

- 出力物は必ず `outputs/` に保存する
- 素材・参考情報は `materials/` に格納する
- 各部隊は自分の `agents/*.md` に記載された指示に従って動く
