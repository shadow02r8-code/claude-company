# buzz-post

X（Twitter）でバズりやすい投稿文を作成するスキルです。

## 使い方

/claude-company:buzz-post [テーマや指示]

## 動作

1. agents/buzz_post.md の指示に従って投稿文を作成する
2. 作成した投稿文を outputs/buzz_post/YYYY-MM-DD_HH-MM.md に保存する

## ルール

- 投稿は140文字以内（日本語）
- ハッシュタグを2〜3個付ける
- 拡散されやすいフック（冒頭の一文）を意識する
