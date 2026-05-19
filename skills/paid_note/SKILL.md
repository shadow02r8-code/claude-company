# paid-note

有料販売するnote記事を作成するスキルです。

## 使い方

/claude-company:paid-note [テーマや指示]

## 動作

1. agents/paid_note.md の指示に従って有料note記事を作成する
2. 作成した記事を outputs/paid_note/YYYY-MM-DD_タイトル.md に保存する

## ルール

- 読者が「お金を払ってよかった」と感じる具体性を持たせる
- 有料部分の前に無料で読める冒頭を設ける
