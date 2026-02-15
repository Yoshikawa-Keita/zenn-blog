---
paths:
  - "articles/**/*.md"
---

# 記事執筆ルール

- 記事は日本語で書く
- frontmatterの必須フィールド: title, emoji, type, topics, published
- type は "tech" または "idea" のみ
- topics は最大5つまで
- slug（ファイル名）は半角英数字とハイフン・アンダースコアのみ、12〜50文字
- 下書きの場合は `published: false` にする
- 見出しは `##` から始める（`#` は使わない、Zennがtitleを `#` として扱うため）
