---
name: review-article
description: 記事の校正・レビューを実行する
user-invocable: true
---

指定された記事の校正・レビューを行います。

## 手順

1. 引数またはユーザー指示から対象の記事ファイルを特定する
   - 引数がない場合は `articles/` 内のファイル一覧を表示して選択してもらう

2. article-reviewerエージェントに記事レビューを委譲する

3. レビュー結果をユーザーに提示し、修正を適用するか確認する

引数: $ARGUMENTS（ファイル名やslugが渡される場合がある）
