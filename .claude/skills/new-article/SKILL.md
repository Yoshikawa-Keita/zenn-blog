---
name: new-article
description: 新しいZenn記事のテンプレートを作成する
user-invocable: true
---

新しいZenn記事を作成します。

## 手順

1. ユーザーから以下を確認（未指定の場合のみ質問）:
   - 記事のテーマ・タイトル
   - type: tech or idea（デフォルト: tech）
   - topics（最大5つ）
   - published: true or false（デフォルト: false）

2. slugをタイトルから英語のkebab-caseで生成（12〜50文字）

3. `npx zenn new:article --slug <slug>` でファイルを作成

4. 生成されたファイルのfrontmatterを更新:
   - title, emoji, type, topics, published を設定
   - emojiは記事内容に合ったものを選ぶ

5. 記事の骨子を以下の構成で作成:
   ```
   ## はじめに
   （導入・背景・動機）

   ## 本題の見出し
   （技術的な内容）

   ## まとめ
   （要点の整理）
   ```

引数: $ARGUMENTS（テーマやタイトルが渡される場合がある）
